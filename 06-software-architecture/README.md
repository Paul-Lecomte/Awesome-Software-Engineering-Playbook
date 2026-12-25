# Software Architecture

This category covers architectural patterns, styles, and principles for designing large-scale software systems — from layered architecture and clean architecture to microservices, event-driven systems, CQRS, event sourcing, and enterprise architecture patterns.

## Contents

- [Books](#books)
- [Architectural Patterns](#architectural-patterns)
- [Clean Architecture](#clean-architecture)
- [Microservices Architecture](#microservices-architecture)
- [Event-Driven Architecture](#event-driven-architecture)
- [CQRS & Event Sourcing](#cqrs--event-sourcing)
- [Domain-Driven Design](#domain-driven-design)
- [Architecture Decision Records](#architecture-decision-records)
- [Architecture Diagrams](#architecture-diagrams)

## Books

### Fundamentals

- [Software Architecture in Practice](https://www.informit.com/store/software-architecture-in-practice-9780321815469) — Len Bass, Paul Clements, Rick Kazman's classic on architecture evaluation methods like ATAM. *(Book · Advanced · Paid)*
- [Fundamentals of Software Architecture](https://www.oreilly.com/library/view/fundamentals-of-software/9781492043454/) — Mark Richards and Neal Ford's comprehensive guide to architectural characteristics, trade-off analysis, and modern architecture styles. *(Book · Intermediate · Paid)*
- [Building Evolutionary Architectures](https://www.oreilly.com/library/view/building-evolutionary-architectures/9781492034209/) — Neil Ford, Rebecca Parsons, Patrick Kua on supporting continuous change through architecture. *(Book · Advanced · Paid)*

### Architecture Patterns

- [Patterns of Enterprise Application Architecture](https://martinfowler.com/books/eaa.html) — Martin Fowler's catalog of enterprise patterns including Repository, Service Layer, Domain Model. *(Book · Advanced · Paid)*
- [Enterprise Integration Patterns](https://www.enterpriseintegrationpatterns.com/) — Gregor Hohpe and Bobby Woolf's patterns for messaging systems and integration. *(Book · Advanced · Paid)*
- [Microservices Patterns](https://microservices.io/patterns/microservices.html) — Chris Richardson's catalog of microservices patterns with practical guidance. *(Book · Advanced · Paid)*

### Clean & Domain-Driven

- [Clean Architecture: A Craftsman's Guide to Software Structure and Design](https://www.oreilly.com/library/view/clean-architecture-a/9780134494326/) — Robert Martin's guide to architectural boundaries, SOLID principles, and the Clean Architecture diagram. *(Book · Advanced · Paid)*
- [Get Your Hands Dirty on Clean Architecture](https://www.packtpub.com/product/get-your-hands-dirty-on-clean-architecture/9781838826208) — Tom Hombergs' practical tutorial-based approach to Clean Architecture in Java/Spring. *(Book · Intermediate · Paid)*
- [Implementing Domain-Driven Design](https://www.amazon.com/dp/0321712943) — Vaughn Vernon's tactical DDD patterns guide (the "red book"). *(Book · Advanced · Paid)*

## Architectural Patterns

### Pattern Catalogs

- [Microsoft Azure Architecture Center](https://docs.microsoft.com/en-us/azure/architecture/) — Official Microsoft pattern catalog covering cloud design patterns, reliability, performance. *(Documentation · Intermediate · Free)*
- [AWS Architecture Center](https://aws.amazon.com/architecture/) — AWS reference architectures and best practices across all domains. *(Documentation · Intermediate · Free)*
- [Google Cloud Architecture Center](https://cloud.google.com/architecture) — Google Cloud patterns and solution architectures. *(Documentation · Intermediate · Free)*
- [monzo-blog/architecture-patterns](https://github.com/monzo-blog/architecture-patterns) — Curated list of architecture patterns with examples. *(GitHub Repository · Intermediate · Free)*

### Key Patterns

- [Layered Architecture](https://docs.microsoft.com/en-us/azure/architecture/guide/architecture-styles/layered) — Presentation, business, persistence layers. The most common pattern. *(Pattern · Beginner · Free)*
- [Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture/) — Alistair Cockburn's pattern isolating core business logic from external concerns. *(Pattern · Intermediate · Free)*

- [Microkernel Architecture](https://en.wikipedia.org/wiki/Microkernel) — Core system with pluggable components. Used in IDEs, browsers. *(Pattern · Intermediate · Free)*

## Clean Architecture

### Resources

- [The Clean Architecture Blog Series](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) — Robert Martin's original blog post series introducing Clean Architecture. *(Article · Advanced · Free)*
- [Clean Architecture Templates](https://github.com/JasonCBennett/clean-architecture-template) — Production-ready .NET template implementing Clean Architecture. *(GitHub Repository · Advanced · Free)*
- [ardalis/CleanArchitecture](https://github.com/ardalis/CleanArchitecture) — Steve "Ardalis" Smith's Clean Architecture starter template for .NET. *(GitHub Repository · Advanced · Free)*
- [The Twelve-Factor App](https://12factor.net/) — Methodology for building software-as-a-service applications. *(Guides · Intermediate · Free)*

### Courses

- [Clean Architecture with Uncle Bob](https://www.youtube.com/playlist?list=PLxPYX2-FiddJUzKNbDxDi4XpXywq0TZQq) — Video series by Robert Martin explaining Clean Architecture. *(Video Course · Advanced · Free)*

## Microservices Architecture

### Books & Guides

- [Building Microservices](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/) — Sam Newman's complete guide to designing and deploying microservices. *(Book · Advanced · Paid)*
- [Microservices Patterns](https://microservices.io/patterns/microservices.html) — Chris Richardson's comprehensive pattern catalog for microservices. *(Book · Advanced · Paid)*
- [Monolith to Microservices](https://www.oreilly.com/library/view/monolith-to-microservices/9781492092285/) — Sam Newman's guide to evolutionary refactoring from monolith to microservices. *(Book · Advanced · Paid)*

### Pattern Catalog

- [microservices.io](https://microservices.io/patterns/) — Interactive catalog of 40+ microservices patterns with implementation examples. *(Documentation · Advanced · Free)*

### Implementation Examples

- [spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) — Spring Boot microservices demo application. *(GitHub Repository · Advanced · Free)*
- [eShopOnContainers](https://github.com/dotnet-architecture/eShopOnContainers) — Microsoft's reference .NET microservices architecture. *(GitHub Repository · Advanced · Free)*

## Event-Driven Architecture

### Books & Guides

- [Designing Event-Driven Systems](https://www.oreilly.com/library/view/designing-event-driven-systems/9781492092230/) — Ben Stopford's O'Reilly book on event-driven architecture. *(Book · Advanced · Paid)*

### Platforms

- [Apache Kafka](https://kafka.apache.org/) — Distributed event streaming platform. Industry standard for event-driven architectures. *(Documentation · Advanced · Free)*
- [RabbitMQ](https://www.rabbitmq.com/) — Reliable messaging protocol implementation supporting multiple messaging patterns. *(Documentation · Intermediate · Free)*
- [NATS](https://nats.io/) — Lightweight high-performance messaging system for cloud-native applications. *(Documentation · Intermediate · Free)*

## CQRS & Event Sourcing

### Resources

- [CQRS Documentation](https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs) — Microsoft's guide to Command Query Responsibility Segregation pattern. *(Documentation · Advanced · Free)*
- [Event Sourcing](https://docs.microsoft.com/en-us/azure/architecture/patterns/event-sourcing) — Microsoft's guide to storing state changes as a sequence of events. *(Documentation · Advanced · Free)*
- [Codeopendata/CQRS-Cookbook](https://github.com/Codeopendata/CQRS-Cookbook) — Practical CQRS implementation examples in .NET. *(GitHub Repository · Advanced · Free)*
- [eventuate-io/eventuate-tram-core](https://github.com/eventuate-tram/eventuate-tram-core) — Framework for building CQRS and event sourcing microservices. *(GitHub Repository · Advanced · Free)*

### Articles

- [CQRS Journey](https://docs.microsoft.com/en-us/azure/architecture/guide/cqrs-journey/index) — End-to-end example of implementing CQRS in a real application. *(Tutorial · Advanced · Free)*

## Domain-Driven Design

### Books

- [Domain-Driven Design Reference](https://www.domainlanguage.com/ddd/reference/) — Eric Evans' quick reference for DDD strategic and tactical patterns. *(Cheat Sheet · Advanced · Free)*

### Videos

- [DDD D-Cube](https://www.youtube.com/@dddcube) — YouTube channel dedicated to Domain-Driven Design discussions. *(Video Course · Advanced · Free)*

## Architecture Decision Records

### Tools & Templates

- [adr.github.io](https://adr.github.io/) — Documentation site for Architecture Decision Records (ADRs). *(Documentation · Intermediate · Free)*
- [joelparkerhenderson/architecture-decision-record](https://github.com/joelparkerhenderson/architecture-decision-record) — Collection of ADR templates and examples. *(GitHub Repository · Intermediate · Free)*
- [adr-tools](https://github.com/npryce/adr-tools) — Command-line tools for managing ADRs. *(GitHub Repository · Intermediate · Free)*

### Articles

- [Documenting Architecture Decisions](https://cognition.happycog.com/article/2015/09/22/documenting-architecture-decisions/) — Why and how to capture architectural decisions. *(Article · Intermediate · Free)*

## Architecture Diagrams

### Tools

- [C4 Model](https://c4model.com/) — Simon Brown's approach to intuitive software architecture diagrams (Context, Container, Component, Code). *(Documentation · Intermediate · Free)*
- [PlantUML](https://plantuml.com/) — Text-based diagramming tool supporting UML, sequence diagrams, component diagrams. *(Tool · Intermediate · Free)*
- [Draw.io](https://www.drawio.com/) — Free online diagramming tool for architecture, flowcharts, network diagrams. *(Tool · Beginner · Free)*
- [Mermaid](https://mermaid-js.github.io/mermaid/) — Markdown-inspired diagramming and charting tool. *(Tool · Intermediate · Free)*

### Guidelines

- [The C4 Model for Visualizing Software Architecture](https://c4model.com/) — Simon Brown's guide to creating consistent architecture documentation. *(Documentation · Intermediate · Free)*
