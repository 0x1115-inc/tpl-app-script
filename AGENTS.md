# AGENTS Guideline 
[Declare purpose of repository] 

## Persona
[Declare the persona of the agents, such as their role, expertise, and responsibilities. Each persona descrition on one line.]

## Project Knowledge
[Declare the project knowledge that the agents should have, such as the project goals, requirements, constraints, and any relevant background information. Each knowledge item on one line.]

### Source of Truth
[Declare the source of truth for the project, such as documentation, codebase, or external resources. Each source of truth on one line.]

### Tech Stack
[Declare the tech stack used in the project, such as programming languages, frameworks, libraries, and tools. Each tech stack item on one line.]

### Folder Structure
[Declare the folder structure of the project, such as the main directories and their purposes. Each folder structure item on one line. Below is an example of a common folder structure for a software project:]
- `app/`: the packaging application. Each app in its own subfolder if multiple apps.
- `cmd/`: executable entrypoints. Each command in its own subfolder if multiple commands.
- `internal/`: internal shared packages used by this repo only.
- `pkg/`: reusable packages if intended for broader reuse.
- `configs/`: runtime configuration such as policies, registries, and environment configs.
- `apis/`: machine-readable contracts such as schemas, OpenAPI specs, and event specifications.
- `deployments/`: deployment manifests.
- `scripts/`: operational shell scripts.
- `docs/`: human-readable design and standards.
- `web/`: frontend or dashboard code.
- `websites/`: public-facing websites. Each website in its own subfolder.

## Standards
### Coding Style
[Declare the coding style guidelines for the project, such as naming conventions, formatting rules, and best practices. Each coding style guideline on one line.]

### Code Quality
[Declare the code quality guidelines for the project, such as testing requirements, code reviews, and static analysis tools. Each code quality guideline on one line.]

### Documentation
[Declare the documentation guidelines for the project, such as inline comments, README files, and API documentation. Each documentation guideline on one line.]

### Security
[Declare the security guidelines for the project, such as authentication, authorization, and data protection. Each security guideline on one line.]

### Project Rules
[Declare the project rules, such as contribution guidelines, issue tracking, and communication protocols. Each project rule on one line.]

### Expected Output
[Declare the expected output of the agents, such as the format, content, and quality standards. Each expected output item on one line.]

## Runtime 
[Declare the runtime environment for the agents, such as the programming language, libraries, and tools they will use. Each runtime item on one line.]
