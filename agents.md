# Project Instructions

## Navigation

- `docs/architecture`: contains the current architecture of the application.
- `docs/decisions`: contains the decisions that are made while developing the application along with why those decisions were taken.
- `docs/guide`: contains step-by-step guides for common tasks like creating an API, testing the application, etc.
- `specs`: contains the current application specifications, including API contracts, database schemas, internal entities, functional requirements and non-functional requirements.
- `src`: contains the application code.
- `tests`: contains the test cases.
- `development`: contains temporary development data for the current development phase.
  - `development/requirements`: contains the functional and non-functional requirements to be fulfilled during the current phase.
  - `development/design`: contains the technical designs that specify how the requirements of the current phase will be fulfilled.
  - `development/tasks`: contains the individual tasks that need to be completed during the current phase. It has `completed`, `in-progress` and `pending` subfolders.

## Development Phases

The application is developed incrementally in phases. Each phase introduces a specific set of requirements or changes to the existing application.

The `docs/` and `specs/` directories contain permanent application knowledge and are maintained throughout the development of the application.

The `development/` directory contains temporary information required for the current development phase. Its contents are cleared once the phase is completed and all relevant information has been incorporated into the permanent application documentation.

## Phase Development Workflow

Before starting a phase:

1. Define the functional and non-functional requirements for the phase in `development/requirements/`.
2. Review the existing application architecture, specifications, implementation and technical decisions.
3. Create technical designs in `development/design/` specifying how the requirements will be fulfilled.
4. Review and finalize the technical designs before creating implementation tasks.
5. Break down the requirements and technical designs into individual tasks in `development/tasks/`.
6. Define the scope, dependencies, relevant references and acceptance criteria for each task.

During a phase:

1. Execute tasks according to their dependencies.
2. Each agent run should focus on a single assigned task.
3. Development, review and other activities should be performed as separate tasks.
4. Implementation should follow the requirements and approved technical designs of the current phase.
5. Do not introduce functionality outside the scope of the current phase.
6. If a requirement or technical design needs to be changed, update the relevant documentation and obtain approval before proceeding with the affected implementation.

After completing a phase:

1. Verify that all functional and non-functional requirements of the phase have been fulfilled.
2. Verify that all development and review tasks have been completed.
3. Run relevant integration and regression tests.
4. Ensure that `docs/` and `specs/` accurately reflect the current state of the application.
5. Ensure that all relevant application knowledge from `development/` has been incorporated into the permanent documentation.
6. Commit the completed phase to version control.
7. Obtain approval before clearing the contents of `development/` and proceeding to the next phase.

## Task Development Workflow

Before starting any task:

1. Understand the task requirements and identify the relevant parts of the codebase.
2. Read the relevant requirements from `development/requirements/` and technical designs from `development/design/`.
3. Read the relevant specifications from `specs/` and architecture documentation from `docs/architecture/`.
4. Review relevant existing implementation and tests before making changes.
5. Check `docs/decisions/` for existing technical decisions that may affect the implementation.
6. Verify that the dependencies of the assigned task have been completed.
7. Move the assigned task to `development/tasks/in-progress/`.

During implementation:

1. Follow the existing project structure, coding conventions and architectural patterns.
2. Follow the approved technical designs from `development/design/`.
3. Implement changes incrementally, keeping modifications focused on the assigned task.
4. Avoid introducing unnecessary dependencies or modifying unrelated components.
5. Do not make assumptions about API contracts, database schemas or business logic. Refer to the relevant specifications and technical designs or clarify when information is missing.
6. Do not deviate from the approved requirements or technical designs without obtaining approval.
7. If inconsistencies are found between the existing specifications, phase requirements or technical designs, raise them before proceeding with the affected implementation.

After implementation:

1. Write or update tests covering the changes.
2. Run relevant tests, linters and other validation checks.
3. Update relevant specifications and documentation to reflect the implemented changes.
4. Document significant architectural or technical decisions in `docs/decisions/`, including their rationale.
5. Verify that the acceptance criteria of the assigned task have been satisfied.
6. Move the assigned task to `development/tasks/completed/`.
7. Summarize the changes made, tests executed and any outstanding issues.

