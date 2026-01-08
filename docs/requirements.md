# Requirements Matrix

## Integration: Inter-process Communication
- Status: approved
- Spec: Use the Tauri framework to bridge the Rust-based MetricDaemon with the React frontend, utilizing asynchronous event emitters for real-time telemetry streaming and JSON-RPC for command execution.

## UI/UX: Visual Engine and Aesthetics
- Status: approved
- Spec: The TacticalMapRenderer will employ a Three.js canvas in the React layer using flat-shaded low-poly 3D models and billboarded sprites to achieve the Mega Man Legends RTS aesthetic at a consistent 60fps.

## Infrastructure: Codespace Portability
- Status: approved
- Spec: The utility will include an environment-aware bootstrap module that detects GitHub Codespaces headers to automatically configure secure port-forwarding and proxying for the NeuralBridge API endpoints.

## Intelligence: Inference Abstraction Layer
- Status: approved
- Spec: NeuralBridge will implement a unified Rust trait system that allows hot-swapping between local HuggingFace inference via the candle crate and remote provider APIs like Claude and OpenCode via authenticated REST requests.

## Monitoring: Runtime Health Hooks
- Status: approved
- Spec: The MetricDaemon will utilize the bollard crate to interface with the Docker/Containerd socket, capturing CPU, Memory, and log streams for the agent swarm and surfacing them as RTS 'unit stats' in the UI.

## Data: Metric Persistence
- Status: approved
- Spec: Implement a circular SQLite buffer via the rusqlite crate to store the most recent 100,000 swarm events, allowing for historical 'replay' and status recovery after utility restarts.

## UX: Navigation and Command Flow
- Status: approved
- Spec: CommandOverlay will utilize a nested state machine for menu navigation, mimicking RTS keyboard-driven controls (WASD/Number Keys) to allow rapid switching between different agent terminal views.