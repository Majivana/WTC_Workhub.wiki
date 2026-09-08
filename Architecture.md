# Architecture

The MVP uses a modular monolith because it is appropriate for a solo project with a short
delivery window. Modules communicate through application services and domain rules rather than
directly sharing controller logic.

See the PlantUML sources in the repository PlantUML specifications in the main repository:

- `class-diagram.puml`
- `erd.puml`
- `submission-activity.puml`
- `attendance-sequence.puml`
- `deployment.puml`
