# Gazebo $\leftrightarrow$ Bevy External Rendering Architecture

| Metadata           | Details                                                                                          |
| :----------------- | :----------------------------------------------------------------------------------------------- |
| **Status**         | Proposed                                                                                         |
| **Objective**      | Decouple rendering from Gazebo physics to enable Bevy-based visualization and sensor simulation. |
| **Core Stack**     | **Gazebo** (C++), **Bevy** (Rust), **Zenoh** (IPC/SHM), **FlatBuffers** (Serialization).         |
| **Target Latency** | \< 16ms (60 FPS)                                                                                 |

---

## 1. Executive Summary

This document defines the architecture for moving the rendering workload out of
the Gazebo simulation process into a dedicated external process running the Bevy
game engine. This allows us to utilize Bevy's modern ECS and WGPU rendering
pipeline while keeping the physics simulation stable in Gazebo (gz-sim).

The system uses **Zenoh** middleware over **Shared Memory** with **FlatBuffers**
for high-performance, zero-copy communication. Bevy acts as a "Thin Client" for
visualization and a "Render Farm" for sensors, while Gazebo retains authority
over simulation and physics.

## 2. High-Level Architecture

The system follows a strict **Producer-Consumer** model for simulation state,
and a **Bidirectional** model for interaction and sensor data.

```mermaid
graph TD
    subgraph GZ ["Process A: Gazebo (C++)"]
        GzSystem[System Plugin]
        GUI["GUI (QT)"]
        SensorsSystem["SensorsSystem"]
    end

    Buffer[Ring Buffer / SHM Segment]

    subgraph BV ["Process B: Bevy (Rust)"]
        BevyECS[Bevy ECS World]
    end

    GzSystem -->|"Update state (via Zenoh & FlatBuffers)"| Buffer
    Buffer -->|"Read state (via Zenoh)"| BevyECS
    BevyECS -->|"Draw and copy to SHM"| Buffer

    Buffer --> GUI
    Buffer --> SensorsSystem
```

### Detailed Architecture (with SHM Buffer hidden)

```mermaid
graph TD
    subgraph GZ ["Process A: Gazebo (C++)"]
        Physics[Physics Engine]
        GzSystem[System Plugin]
        ZenohPub[Zenoh Publisher]
        GzInput[Input Handler]
        GUI["GUI (QT)"]
        SensorsSystem["SensorsSystem"]
    end

    subgraph BV ["Process B: Bevy (Rust)"]
        ZenohSub[Zenoh Subscriber]
        Deserializer[FlatBuffers View]
        BevyECS[Bevy ECS World]
        GPU[WGPU Renderer]
        BevyInput[Input Raycaster]
    end


    Physics -->|"Update Poses"| GzSystem
    GzSystem -->|"Write (Zero Copy)"| ZenohPub
    ZenohPub -->|"DMA/Map"| ZenohSub
    ZenohSub -->|"Read Pointers"| Deserializer
    Deserializer -->|"Sync"| BevyECS
    BevyECS -->|"Draw"| GPU

    GUI --> |"Capture 2D mouse input" | BevyInput
    BevyInput -->|"Input State"| GzInput
    GzInput -->|"Apply Force"| Physics

    GPU --> |"Copy to SHM, Display on screen"| GUI
    GPU --> |"Publish sensor data"| SensorsSystem
```

### 2.1 Core Technologies

- **Communication:** **Zenoh** with shared memory enabled.
- **Serialization:** **FlatBuffers**. Enables reading data directly from the
  shared memory buffer without parsing/decoding (Zero-Copy).
- **Asset Strategy:** **Raw Geometry Streaming**. Gazebo extracts
  vertices/indices from loaded meshes and streams them to Bevy. Bevy requires no
  asset loaders or file path resolution.

---

## 3. Architectural Rationale

### 3.1 Why Zenoh + FlatBuffers?

- **Alternatives Considered:** gz-transport, Protobuf, Raw Shared Memory
  (POSIX).
- **Decision:**
- - We chose FlatBuffers because it does not require a parsing step. Bevy can
    read updated state information directly from the shared memory segment via
    pointer arithmetic, reducing latency to near zero.
  - We chose **Zenoh** because it provides a cross-platform Shared Memory
    transport out-of-the-box.

### 3.2 Why Raw Geometry Streaming?

- **Alternatives Considered:** Sending file paths (`model://URI`), sharing disk
  volumes.
- **Decision:** Gazebo loads the mesh and streams the raw vertices/indices to
  Bevy.
- **Reasoning:** This solves the "Asset Path Hell" problem. Bevy does not need
  to resolve Gazebo resource paths or parse mesh files (e.g. `.dae`, `.gltf`
  files) the same way Gazebo does.

### 3.3 Why Render Passes for Sensors?

- **Alternatives Considered:** Screen capture, GPU Readback from Main Camera.
- **Decision:** Spawn dedicated "Headless Cameras" with custom Render Phases.
- **Reasoning:** Sensors often require non-visual data (Depth32F, Semantic
  Segmentation IDs). A standard RGB screen capture cannot provide this. Custom
  render phases allow us to swap shaders (e.g., "Render everything as its Entity
  ID") without affecting the main user visualization.

---

## 4. Data Protocols (Schemas)

The interface is strictly defined by four FlatBuffers schema files. These act as
the contract between the C++ (Gazebo) and Rust (Bevy) processes. We prioritize
**Batching** and **Extensibility**.

### 4.1 Scene & Lifecycle (`protocol/scene.fbs`)

This is the primary channel. It handles the "Existence" and "Pose" of objects.
It uses a **Union-based Pattern** to multiplex different types of actions into a
single high-performance stream.

#### Sequence of Events

```mermaid
sequenceDiagram
    participant G as Gazebo
    participant B as Bevy

    Note over G, B: 1. Asset Definition (One-Time)
    G->>B: Action: MeshData (ID=5, Verts=[...])
    B->>B: Upload to GPU -> Store Handle #5

    Note over G, B: 2. Spawning (Lifecycle)
    G->>B: Action: SpawnOp (Entity=100, Mesh=5, Pose=P0)
    B->>B: ECS Spawn(Entity 100, Mesh Handle #5)

    Note over G, B: 3. Update Loop (60Hz)
    loop Every 16ms
        G->>B: Batch [TransformUpdate(100, P1), TransformUpdate(101, P2)...]
        B->>B: Apply Transforms
    end

    Note over G, B: 4. Cleanup
    G->>B: Action: DespawnOp (Entity=100)
    B->>B: ECS Despawn(Entity 100)
```

#### Action Descriptions

- **`MeshData`**: A heavy payload containing raw vertices, indices, and normals.
  - _Frequency:_ Sent **once** per unique mesh type (e.g., once for
    "coke_can.dae" even if 50 cans are spawned).
  - _Handling:_ Bevy uploads this to the GPU immediately and stores the
    `Handle<Mesh>` in a HashMap keyed by `mesh_id`.
- **`TextureData`**: A heavy payload containing image textures.
  - _Frequency:_ Sent **once** per unique image.
  - _Handling:_ Bevy uploads this to the GPU immediately and stores the
    `Handle<Texture>` in a HashMap keyed by `texture_id`.
- **`SpawnOp`**: Instructions to create a visible object.
  - _Payload:_ `entity_id` (Gazebo ID), `mesh_id` (Reference to previously sent
    data), `initial_pose`.
    <!-- TODO(azeey): How do we handle UV Maps -->
    <!-- TODO(azeey): How do we spawn/despawn lights -->
  - _Handling:_ Bevy looks up `mesh_id`. If missing, it ignores the spawn (or
    logs a warning). If found, it spawns a PBR entity.
- **`TransformUpdate`**: The lightweight, high-frequency pose synchronization.
  - _Payload:_ `entity_id`, `position` (Vec3), `rotation` (Quat).
  - _Optimization:_ Gazebo should only send updates for entities that moved this
    frame (dirty flag).
- **`DespawnOp`**: Cleanup instruction.
  - _Handling:_ Bevy recursively removes the entity and its children.

#### Schema Definition

```protobuf
// Basic Types
struct Vec2 { x:float; y:float;}
struct Vec3 { x:float; y:float; z:float; }
struct Quat { x:float; y:float; z:float; w:float; }

// --- Geometry Payload ---
table MeshData {
    mesh_id: uint64;
    vertices: [float];      // Flat array [x1,y1,z1...]
    indices: [uint32];      // Triangle indices
    normals: [float];
}

// --- Texture Payload ---
table TextureData {
    texture_id: uint64;
    width: uint32;
    height: uint32;
    format: uint8;          // e.g. 0=RGBA8, 1=R8
    pixels: [ubyte];
}

// --- Lifecycle Commands ---
table SpawnOp {
    entity_id: uint64;
    mesh_id: uint64;        // Refers to MeshData
    initial_pose: Pose;
}

table DespawnOp {
    entity_id: uint64;
}

enum MosueState{
    MOUSE_UP
    MOUSE_DOWN
    MOUSE_HOVER
}

table MouseOp {
    pos: Vect2;
    state: MouseState
}

// --- High-Freq Updates ---
table TransformUpdate {
    entity_id: uint64;
    pose: Pose;
}

// --- Master Union ---
union Action { MeshData, TextureData, SpawnOp, DespawnOp, TransformUpdate, VisualUpdate, MouseOp }

table GameEvent {
    action: Action;
    timestamp: double;
}

table FrameBatch {
    events: [GameEvent];
}

root_type FrameBatch;
```

### 4.2 Visual Attributes (`protocol/visuals.fbs`)

This protocol handles the _look_ (Material) of objects. It is designed to be
**Forward Compatible**.

#### Extensibility Strategy

We use a "Bag of Attributes" pattern (Union of Tables).

- **Current Features:** Color, Wireframe, Transparency.
- **Future Features:** If we add `Roughness` later, we simply add
  `AttrRoughness` to the Union. Old Bevy clients will encounter an unknown Union
  type and simply **skip** it, continuing to render the object with default
  roughness. This allows Gazebo to be upgraded independently of the Viewer.

#### Schema Definition

```protobuf
struct Color { r:float; g:float; b:float; a:float; }

table AttrColor { color: Color; }
table AttrWireframe { enabled: bool; color: Color; }
table AttrTransparency { alpha: float; }
table AttrPbr {
    base_color_factor: Color;
    base_color_texture: uint64; // Refers to TextureData
    metallic_factor: float;
    roughness_factor: float;
    metallic_roughness_texture: uint64;
    normal_texture: uint64;
    occlusion_texture: uint64;
    emissive_texture: uint64;
    emissive_factor: Color;
}

union VisualAttribute { AttrColor, AttrWireframe, AttrTransparency, AttrPbr }

table VisualUpdate {
    entity_id: uint64;
    attributes: [VisualAttribute];
}
```

### 4.3 Input Protocol (`protocol/input.fbs`)

Decouples physics from input. Bevy performs raycasting and reports world-space
coordinates. Gazebo interprets these as interactions.

```protobuf
table InputState {
    cursor_world_pos: Vec3;
    cursor_world_normal: Vec3;
    hovered_entity_id: uint64;
    left_mouse_down: bool;
    modifiers: uint8;
}
root_type InputState;
```

### 4.4 Sensor Protocol (`protocol/sensor.fbs`)

Configures "Virtual Sensors" (Render Passes) in Bevy and streams pixel data
back.

```protobuf
enum SensorType : byte { RGB = 0, Depth = 1, Segmentation = 2 }

table SensorConfig {
    sensor_id: uint64;
    type: SensorType;
    resolution: [uint32];
    fov: float;
}

table SensorBuffer {
    sensor_id: uint64;
    timestamp: double;
    width: uint32;
    height: uint32;
    format: uint8;
    data: [ubyte];
}
```

---

## 4. Component Design & Implementation

### 4.1 Gazebo (C++) - The Simulation Host

- **Mesh Extractor:** A System Plugin that reads `gz::common::Mesh`, flattens
  submeshes, and extracts raw vertices/indices. Sends `MeshData` once per unique
  mesh.
- **State Tracker:** Maintains `std::set<uint64_t>` of sent meshes and entities.
  Detects new entities in the ECM and issues `SpawnOp`.
- **Interaction State Machine:**
  - **Idle:** Updates internal "Hovered Entity".
  - **Mouse:** Sends 2D mouse input via `MouseOp` .
  - **Snapshotting:** Re-sends `SpawnOp` for all entities if a `RequestSnapshot`
    message is received (handling late-joining Bevy clients).

### 4.2 Bevy (Rust) - The Visualization Client

- **Mesh Builder:** Receives `MeshData` (vertices/indices) and creates
  `bevy::Mesh` assets at runtime. No file loading.
- **Entity Syncer:** Applies `TransformUpdate` to Bevy entities. Interpolates
  between frames if needed for smoothness.
- **Input Raycaster:**
  - **Hovering:** Raycasts against scene geometry.
  - **Dragging:** Raycasts against an invisible "Drag Plane" (parallel to
    camera) at the object's depth to ensure valid coordinates even when the
    mouse slips off the object.
- **Sensor Render Farm:** Spawns headless cameras for requested sensors.
  - **RGB:** Standard PBR pass.
  - **Segmentation:** Custom Render Phase using a shader that outputs
    `SegmentationId` as color.
  - **Lidar:** Compute Shader that samples a Cube Map depth buffer to simulate
    laser rays.

---

## 5. Implementation Roadmap

### Phase 0: The Control Group (Ogre C++)

**Goal:** Prove the IPC architecture works without involving Rust/Bevy initially
to isolate variables. This acts as a "Control Group" to verify latency and
bandwidth.

- **Step A: The "Blind" Producer (Gazebo C++ Plugin)**
  - **Task:** Write a Gazebo System plugin that extracts the pose of a single
    object (e.g., a simple box) and writes it to a Shared Memory buffer.
  - **Output:** A shared memory buffer containing `struct { float x, y, z; }`
    (or a minimal FlatBuffer).
  - **Validation:** Use `hexdump` or a Python script to verify the memory
    changes as the simulation runs.

- **Step B: The "Hello World" Consumer (Standalone C++ App)**
  - **Task:** Write a tiny C++ application linking against `gz-rendering` (Ogre
    backend).
  - **Logic:** Initialize a scene with a Camera and a **Single Red Box**. In the
    render loop, read `x, y, z` from shared memory and apply it to the Red Box
    node.
  - **Constraint:** **Do not** attempt to support SDF loading, meshes, or lights
    yet. Focus purely on the pipeline.

- **Step C: The Round Trip**
  - **Task:** Modify the Consumer to capture the rendered frame and write the
    pixel buffer back to a second shared memory segment.
  - **Task:** Update the Gazebo Plugin to read this pixel buffer and display it
    in a simple Qt overlay.
  - **Rationale:** This proves the bidirectional high-bandwidth channel (images)
    works before we introduce the complexity of WGPU/Rust.

### Phase 1: The Geometry Pipeline (Priority)

**Goal:** Visualize Gazebo simulation in Bevy with raw mesh streaming.

- **Shared:** Define `scene.fbs` (Hybrid Schema).
- **Gazebo:** Implement Mesh Extractor (flatten submeshes) and `MeshData`
  publisher.
- **Bevy:** Implement Mesh Builder (create `bevy::Mesh` from raw buffers).
- **Gazebo:** Implement `TransformUpdate` publisher.
- **Bevy:** Implement `TransformSync` system.

### Phase 2: Dynamic Lifecycle & Visuals

**Goal:** Handle runtime spawning/despawning and visual properties.

- **Gazebo:** Implement Entity Tracker (new vs. existing detection).
- **Gazebo:** Implement `SpawnOp` and `DespawnOp`.
- **Bevy:** Implement Mesh Registry (`MeshID -> Handle<Mesh>`).
- **Shared:** Implement `visuals.fbs`.
- **Bevy:** Implement Visual Attribute applicator (Color, Wireframe).

### Phase 3: Interaction Loop

**Goal:** Enable mouse interaction (Click & Drag).

- **Shared:** Define `input.fbs`.
- **Bevy:** Implement Input Raycaster (Scene & Drag Plane).
- **Gazebo:** Implement Interaction State Machine & Spring Force logic.

### Phase 4: Sensors (The "Render Farm")

**Goal:** Stream camera/lidar data back to Gazebo/ROS.

- **Shared:** Define `sensor.fbs`.
- **Bevy:** Implement Headless Cameras & Custom Render Phases (Segmentation).
- **Bevy:** Implement Compute Shader for Lidar (Cube Map reduction).

---

## 6. Risks & Mitigations

| Risk                     | Impact                                                | Mitigation                                                                 |
| :----------------------- | :---------------------------------------------------- | :------------------------------------------------------------------------- |
| **Bandwidth Saturation** | Spawning complex robots (50MB+) chokes IPC.           | Use **Zero-Copy** (Zenoh SHM). Split `MeshData` (one-time) from `SpawnOp`. |
| **Coordinate Mismatch**  | Gazebo (Z-up) vs. Bevy (Y-up) causes rotation issues. | Bevy handles conversion on receipt. Protocol sends raw Gazebo coordinates. |
| **Late Joiners**         | Bevy starts after Gazebo and misses `SpawnOp`.        | Implement **Snapshot Request**: Bevy asks for full state on connect.       |
| **Input Latency**        | 3-step loop (Qt->Bevy->Gazebo->Bevy) feels laggy.     | Acceptable for simulation. Spring interaction hides latency naturally.     |
