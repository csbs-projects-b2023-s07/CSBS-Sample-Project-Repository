# Architecture

## Purpose

This folder contains the project's architecture diagrams and technical design documentation. A reader should be able to understand how the system is built before opening the source code.

> [!IMPORTANT]
> [`architecture.mmd`](architecture.mmd) is an **illustrative sample**. It must be replaced with the actual architecture of your project.

## What to Place Here

- The main system architecture diagram
- Database, data flow, sequence, or deployment diagrams
- Circuit diagrams, wiring diagrams, and hardware block diagrams
- Model or data pipeline diagrams
- Written design documents and API descriptions
- Editable source files of diagrams made in a drawing tool

## Naming Conventions

Use lowercase words separated by hyphens, and name the file after what it shows. When you export an image from a drawing tool, keep the editable file under the same name.

## Examples of Acceptable Content

- `architecture.mmd`
- `database-schema.png`
- `login-sequence.mmd`
- `circuit-diagram.pdf`
- `design-decisions.md`

## Editing the Mermaid Diagram

Mermaid creates diagrams from text, and GitHub displays them automatically.

1. Open `architecture.mmd` in a text editor, or paste its contents into the [Mermaid Live Editor](https://mermaid.live/).
2. Replace the sample components with your own.
3. Save the file, and copy the diagram into the `mermaid` block in the [main README](../../README.md#project-architecture).

| Syntax | Meaning |
|---|---|
| `A[Label]` | Rectangle, for a component |
| `A([Label])` | Rounded shape, for a user or a start point |
| `A[(Label)]` | Cylinder, for a database or storage |
| `A --> B` | A sends to or uses B |
| `A -->\|text\| B` | Connection with a label |
| `A -.-> B` | Optional connection |

Mermaid is recommended but not compulsory. A clear exported image is also acceptable.

## Adapting the Diagram

| Project type | Components to consider showing |
|---|---|
| Web or mobile | Client, server, API, database, authentication |
| AI or data science | Data source, preprocessing, training, evaluation, prediction |
| IoT | Sensors, controller, network, gateway, cloud, dashboard |
| Cybersecurity | Data collection, detection, response, trust boundaries |
| Cloud | Services, network, storage, deployment environment |
| Blockchain | Client, wallet, smart contracts, network, off-chain storage |

## Component Description

| Component | Responsibility | Technology | Communicates with |
|---|---|---|---|
| [COMPONENT_NAME] | [WHAT_IT_DOES] | [TECHNOLOGY] | [OTHER_COMPONENTS] |

## Design Decisions

| Decision | Reason | Alternatives considered |
|---|---|---|
| [DECISION] | [WHY_IT_WAS_CHOSEN] | [OTHER_OPTIONS] |
