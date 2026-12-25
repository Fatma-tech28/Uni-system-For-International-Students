# UML diagrams report

This report covers eight diagrams used to describe software systems. Each section gives the purpose of the diagram, its main elements, its notation, and a small Mermaid example. All eight examples describe the same imaginary system, an online library where members search for books, borrow them, and return them. Using one system throughout makes it easier to see what each diagram shows that the others do not.

Two of the eight are not formal UML diagram types. The context diagram comes from structured analysis and the C4 model, and "dependency diagram" is a common name for a package or component diagram that shows only dependencies. Both are used alongside UML, so they are included here.

## 1. Context diagram

### Purpose

A context diagram shows the whole system as a single box and the outside parties it talks to. It answers one question: where does the system end and what does it exchange with the world? It is usually the first diagram drawn, and non-technical stakeholders can read it.

### Main elements

The system sits in the center and is not broken down. Around it are external entities: people, other systems, and devices. Arrows between them carry the data or requests that move across the system boundary.

### Notation

| Symbol | Meaning |
| :--- | :--- |
| Circle or box in the center | The system under study |
| Rectangle at the edge | An external entity (user, external system) |
| Labeled arrow | A data flow, with the label naming the data and the arrowhead showing direction |

### Example

```mermaid
flowchart LR
    Member[Member]
    Librarian[Librarian]
    Pay[Payment gateway]
    Mail[Email service]
    Sys((Library system))

    Member -->|search, borrow, return| Sys
    Sys -->|due-date notices| Member
    Librarian -->|catalog updates| Sys
    Sys -->|fine payment request| Pay
    Pay -->|payment result| Sys
    Sys -->|reminder emails| Mail
```

## 2. Component diagram

### Purpose

A component diagram shows the system as a set of replaceable parts and how they connect. It is used to plan the high-level architecture, to decide which team owns what, and to check that parts can be built and deployed separately.

### Main elements

A component is a modular unit that hides its internals behind interfaces. A provided interface lists what the component offers. A required interface lists what it needs from others. Connectors join a required interface to a provided one. Ports and sub-components can be added when more detail is needed.

### Notation

| Symbol | Meaning |
| :--- | :--- |
| Rectangle with the stereotype `«component»` or a small component icon | A component |
| Circle on a stick (lollipop) | Provided interface |
| Half circle (socket) | Required interface |
| Lollipop fitted into a socket | A connector between two components |
| Small square on the border | A port |

Mermaid has no dedicated component syntax, so the example below uses a flowchart. The edge labels name the interfaces that the lollipop and socket symbols would show.

### Example

```mermaid
flowchart LR
    subgraph Client
        UI[Web UI]
    end
    subgraph Backend
        API[API gateway]
        LS[Loan service]
        CS[Catalog service]
        NS[Notification service]
    end
    DB[(Database)]

    UI -->|REST| API
    API -->|ILoans| LS
    API -->|ICatalog| CS
    LS -->|IBookLookup| CS
    LS -->|INotify| NS
    CS --> DB
    LS --> DB
```

## 3. Class diagram

### Purpose

A class diagram describes the static structure of a system: which classes exist, what data and operations they have, and how they relate. It is the main input for writing object-oriented code and for designing database tables.

### Main elements

Classes hold attributes and operations. Relationships connect them, and each end of a relationship can carry a multiplicity such as 1 or 0..*. Abstract classes and interfaces mark places where behavior is shared or left open.

### Notation

A class is a box with three compartments: name, attributes, operations. Visibility prefixes are `+` public, `-` private, `#` protected, and `~` package.

| Line | Relationship |
| :--- | :--- |
| Plain line or open arrow | Association |
| Hollow diamond at the whole | Aggregation (parts can exist alone) |
| Filled diamond at the whole | Composition (parts die with the whole) |
| Hollow triangle, solid line | Inheritance |
| Hollow triangle, dashed line | Realization of an interface |
| Dashed open arrow | Dependency |

### Example

```mermaid
classDiagram
    class User {
        <<abstract>>
        -int id
        -String name
        +login() bool
    }
    class Member {
        +borrow(Book book) Loan
    }
    class Librarian {
        +addBook(Book book) void
    }
    class Book {
        -String isbn
        -String title
        +isAvailable() bool
    }
    class Loan {
        -Date dueDate
        +close() void
    }

    User <|-- Member
    User <|-- Librarian
    Member "1" --> "0..*" Loan : makes
    Loan "*" --> "1" Book : covers
```

## 4. Sequence diagram

### Purpose

A sequence diagram shows how objects or components exchange messages over time for one scenario, such as a single borrow request. It is useful for checking the order of calls, finding missing responses, and agreeing on an API before coding.

### Main elements

Participants are laid out left to right. Each has a lifeline running down the page. Messages are arrows between lifelines, read from top to bottom. Combined fragments wrap messages that happen conditionally or repeatedly.

### Notation

| Symbol | Meaning |
| :--- | :--- |
| Box or stick figure at the top | A participant or actor |
| Dashed vertical line | Lifeline |
| Thin rectangle on a lifeline | Activation, the period when the participant is working |
| Solid arrow with filled head | Synchronous call |
| Solid arrow with open head | Asynchronous message |
| Dashed arrow | Return message |
| Frame labeled `alt`, `opt`, `loop`, or `par` | Combined fragment: alternatives, optional, repeat, parallel |

### Example

```mermaid
sequenceDiagram
    actor M as Member
    participant UI as Web UI
    participant LS as Loan service
    participant DB as Database

    M->>UI: Press Borrow
    UI->>LS: borrow(bookId)
    LS->>DB: check availability
    DB-->>LS: available or not
    alt book is available
        LS->>DB: create loan
        LS-->>UI: loan confirmed
        UI-->>M: show due date
    else book is taken
        LS-->>UI: rejected
        UI-->>M: offer reservation
    end
```

## 5. Activity diagram

### Purpose

An activity diagram models a workflow: the steps of a process, the decisions in it, and the steps that can run in parallel. It is used for business processes, algorithms, and use case flows. Unlike a sequence diagram, it does not care which object performs each step unless swimlanes are added.

### Main elements

Actions are the steps. Control flow arrows connect them. Decision and merge nodes handle branching. Fork and join bars start and end parallel paths. Swimlanes assign steps to people or systems.

### Notation

| Symbol | Meaning |
| :--- | :--- |
| Filled black circle | Initial node |
| Circle with a dot inside | Final node |
| Rounded rectangle | Action |
| Diamond | Decision (several outgoing guards) or merge |
| Thick horizontal or vertical bar | Fork (split) or join (synchronize) |
| Arrow | Control flow |

### Example

```mermaid
flowchart TD
    Start([Start]) --> Search[Search for a book]
    Search --> Avail{Book available?}
    Avail -->|yes| Borrow[Borrow the book]
    Avail -->|no| Reserve[Place a reservation]
    Reserve --> Wait[Wait for notification]
    Wait --> Borrow
    Borrow --> Read[Read the book]
    Read --> Return[Return the book]
    Return --> End([End])
```

## 6. State diagram

### Purpose

A state diagram (also called a state machine diagram) describes the states one object can be in and the events that move it from one state to another. It suits objects whose behavior depends on their history, such as orders, documents, connections, or library copies.

### Main elements

States, transitions, an initial state, and optional final states. A transition can carry an event, a guard condition, and an action. A state can contain nested states, and can list entry, exit, and do actions.

### Notation

A transition label is written `event [guard] / action`.

| Symbol | Meaning |
| :--- | :--- |
| Filled black circle | Initial state |
| Rounded rectangle | A state |
| Arrow with a label | A transition |
| Circle with a dot inside | Final state |
| Rounded rectangle containing others | Composite state |

### Example

```mermaid
stateDiagram-v2
    [*] --> Available
    Available --> Borrowed : borrow
    Borrowed --> Available : return
    Borrowed --> Overdue : due date passes
    Overdue --> Available : return and pay fine
    Overdue --> Lost : 90 days without return
    Lost --> [*]
```

## 7. Use case diagram

### Purpose

A use case diagram lists what a system does from the point of view of the people and systems that use it. It is drawn early, during requirements work, and is meant to be understood by customers as well as developers. It shows what the system offers, not how it does it.

### Main elements

Actors are roles outside the system. Use cases are goals the system helps an actor reach. The system boundary is a rectangle around the use cases. Associations link actors to the use cases they take part in.

### Notation

| Symbol | Meaning |
| :--- | :--- |
| Stick figure | Actor |
| Oval | Use case |
| Rectangle around ovals | System boundary |
| Solid line | Association between actor and use case |
| Dashed arrow labeled `«include»` | The base use case always runs the included one |
| Dashed arrow labeled `«extend»` | The extending use case adds behavior only under some condition |
| Hollow triangle arrow | Generalization between actors or between use cases |

Mermaid has no use case syntax, so the example draws actors as rectangles and use cases as ovals.

### Example

```mermaid
flowchart LR
    Member[Member]
    Librarian[Librarian]

    subgraph Library system
        UC1([Search books])
        UC2([Borrow book])
        UC3([Return book])
        UC4([Manage catalog])
        UC5([Pay fine])
        UC6([Check availability])
    end

    Member --- UC1
    Member --- UC2
    Member --- UC3
    Member --- UC5
    Librarian --- UC4
    Librarian --- UC3
    UC2 -.->|include| UC6
    UC5 -.->|extend| UC3
```

## 8. Dependency diagram

### Purpose

A dependency diagram shows which parts of a system rely on which others, so that the effect of a change can be predicted. If package A depends on package B, a change in B may break A. The diagram is used to keep layers clean, spot circular dependencies, and plan build order.

### Main elements

The nodes are packages, modules, or components. The edges are dependencies, pointing from the client (the part that needs something) to the supplier (the part that provides it). Good designs have arrows that run in one direction, usually from the interface layer down toward the domain model.

### Notation

| Symbol | Meaning |
| :--- | :--- |
| Folder-shaped box | Package |
| Dashed arrow with open head | Dependency, drawn from client to supplier |
| Stereotype such as `«use»`, `«import»`, `«access»` | The kind of dependency |

### Example

```mermaid
flowchart TD
    ui[presentation] -.->|uses| svc[services]
    svc -.->|uses| dom[domain model]
    svc -.->|uses| repo[repositories]
    svc -.->|uses| mail[email client]
    repo -.->|uses| dom
    repo -.->|uses| drv[database driver]
```

## Choosing a diagram

| Question | Diagram |
| :--- | :--- |
| What is in and out of scope? | Context |
| What are the deployable parts? | Component |
| What data and classes exist? | Class |
| In what order do they talk? | Sequence |
| What are the steps and decisions in a process? | Activity |
| What life cycle does one object follow? | State |
| What can each user do? | Use case |
| What breaks if this part changes? | Dependency |
