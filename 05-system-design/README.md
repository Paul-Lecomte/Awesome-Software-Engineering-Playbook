# System Design

This category covers the principles, patterns, and practices of designing large-scale distributed systems — from caching and load balancing to microservices, event streaming, and database architecture. Resources include foundational books, university courses, real-world case studies, and modern AI/ML system design.

## Contents

- [Books](#books)
- [University Courses](#university-courses)
- [GitHub Repositories](#github-repositories)
- [Articles & Essays](#articles--essays)
- [Case Studies](#case-studies)
- [AI/ML System Design](#aiml-system-design)

## Books

### System Design Fundamentals

- [System Design Interview – An Insider's Guide (Alex Xu)](https://www.amazon.com/System-Design-Interview-insiders-Second/dp/B08CMF2CQF) — The most popular system design interview preparation book, covering real-world system design problems with detailed solutions. Includes diagrams and step-by-step approaches. *(Book · Intermediate · Paid)*
  - Free Notes (Chinese): [Quant-Books-Notes](https://github.com/junfanz1/Quant-Books-Notes/blob/main/System%20Design/Notes%20on%20System%20Design.pdf)

- [Designing Data-Intensive Applications](https://dataintensive.net/) — Martin Kleppmann's definitive guide to reliable, scalable, and maintainable systems. Covers data models, storage engines, replication, partitioning, and consistency. Considered essential reading for backend engineers. *(Book · Advanced · Paid)*
  - Free online version: [DDIA PDF](https://github.com/VnDivyanshu/DDIA/blob/master/Data%20Intensive%20Applications.pdf) (unofficial)

- [System Design Primer (Donne Martin)](https://github.com/donnemartin/system-design-primer) — Open-source GitHub repository with comprehensive system design concepts, examples, and interview questions. One of the most starred educational repos on GitHub. *(Book · Intermediate · Free)*

- [Building Microservices](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/) — Sam Newman's guide to designing and deploying microservices architectures, including decomposition strategies, testing, and deployment patterns. *(Book · Advanced · Paid)*

- [Microservices Patterns](https://microservices.io/patterns/microservices.html) — Chris Richardson's comprehensive catalog of microservices architectural patterns with practical implementation guidance. *(Book · Advanced · Paid)*
  - Pattern catalog: [microservices.io](https://microservices.io/patterns/)

### Advanced Topics

- [Designing Distributed Systems](https://www.oreilly.com/library/view/designing-distributed-systems/9781492047674/) — Brendan Burns et al.'s guide to building distributed systems using Kubernetes and cloud-native patterns. *(Book · Advanced · Paid)*

- [Database Internals](https://www.oreilly.com/library/view/database-internals/9781492040330/) — Alex Petrov's deep dive into how databases work internally, covering storage engines, transactions, and distributed databases. *(Book · Advanced · Paid)*

- [Release It!](https://pragprog.com/product/release-it-3/release-it-3-design-and-deploy-production-systems) — Michael Nygard's classic on building production-ready systems with stability patterns, circuit breakers, and fault tolerance. *(Book · Intermediate · Paid)*

## University Courses

### MIT OpenCourseWare

- [MIT 6.5840J/6.8240J: Distributed Systems](https://pdos.csail.mit.edu/archive/6.824-2022/) — Graduate-level course on distributed systems concepts, including RPC, consensus, and fault tolerance. Taught by MIT PDOS group. *(Course · Advanced · Free)*

- [MIT 6.033: Computer System Engineering](https://ocw.mit.edu/courses/6-033-computer-system-engineering-spring-2018/) — Covers system organization, concurrency, and distributed systems principles. *(Course · Intermediate · Free)*

### Stanford & Berkeley

- [Stanford CS 244B: Advanced Topics in Networking](https://web.stanford.edu/class/cs244/) — Course covering modern networking topics including datacenter networks and distributed systems. *(Course · Advanced · Free)*

- [Berkeley CS 262A: Distributed Systems](https://cs262a.cs.berkeley.edu/) — Research seminar on distributed systems topics. *(Course · Advanced · Free)*

### Coursera & Educative

- [Grokking the System Design Interview (Educative)](https://www.educative.io/courses/grokking-the-system-design-interview) — Interactive course covering common system design interview questions with detailed solutions. Part of Educative's Grokking series. *(Course · Intermediate · Paid)*
  - Free Notes: [CS-Online-Course-Notes](https://github.com/junfanz1/CS-Online-Course-Notes/blob/main/Grokking%20the%20System%20Design%20Interview/Grokking%20the%20System%20Design%20Interview.pdf)

- [Modern System Design (Educative)](https://www.educative.io/courses/grokking-modern-system-design-interview) — Focuses on modern system design challenges including recommendation systems, chat applications, and location-based services. *(Course · Intermediate · Paid)*

## GitHub Repositories

### Educational Resources

- [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) — The definitive open-source system design study guide. Covers core concepts, example designs, and interview preparation. 250k+ stars. *(GitHub Repository · Intermediate · Free)*

- [mtdracar/system-design-resources](https://github.com/mtdracar/system-design-resources) — Curated list of system design resources including books, courses, and articles. *(GitHub Repository · Intermediate · Free)*

- [ByteByteGo](https://github.com/Bytedance-Bytedance/ByteByteGo) — Official resources from ByteByteGo (Alex Xu's company), including code examples and diagrams. *(GitHub Repository · Intermediate · Free)*

### Implementation Examples

- [mit-pdos/spawn](https://github.com/mit-pdos/spawn) — Simple framework for building distributed applications in Go. *(GitHub Repository · Advanced · Free)*

- [ardalis/CleanArchitecture](https://github.com/ardalis/CleanArchitecture) — Template for clean architecture in .NET with system design considerations. *(GitHub Repository · Advanced · Free)*

## Articles & Essays

### Core Concepts

- [CAP Theorem](https://en.wikipedia.org/wiki/CAP_theorem) — Explains the fundamental tradeoff between Consistency, Availability, and Partition tolerance in distributed systems. *(Article · Intermediate · Free)*

- [PACELC Theorem](https://aperiso.com/pacelc-theorem/) — Extension of CAP theorem that considers latency vs consistency tradeoffs. *(Article · Advanced · Free)*

- [The Twelve-Factor App](https://12factor.net/) — Methodology for building software-as-a-service apps with best practices for scalability and maintainability. *(Article · Intermediate · Free)*

### Blog Posts & Guides

- [High Performance Browser Networking](https://hpbn.co/) — Ilya Grigorik's comprehensive guide to web performance and networking. *(Article · Intermediate · Free)*

- [System Design Primer](https://github.com/donnemartin/system-design-primer) — GitHub guide covering system design fundamentals. *(Article · Intermediate · Free)*

- [The Amazon Builders' Library](https://aws.amazon.com/builders-library/) — Collection of engineering blog posts from AWS teams about building reliable systems. *(Article · Advanced · Free)*

## Case Studies

### Real-World Architectures

- [How Discord Scaled Its Backend](https://discord.com/blog/how-discord-scaled-erlang-to-5-000-000-concurrent-users) — Detailed article on Discord's migration from Erlang to Elixir for handling millions of concurrent users. *(Case Study · Advanced · Free)*

- [Netflix Technology Blog](https://netflixtechblog.com/) — Engineering blog covering Netflix's distributed system architecture, microservices, and chaos engineering. *(Case Study · Advanced · Free)*

- [Uber Engineering Blog](https://eng.uber.com/) — Articles about Uber's real-time marketplace platform, geospatial indexing, and distributed systems challenges. *(Case Study · Advanced · Free)*

- [Stripe Engineering Blog](https://stripe.com/blog/engineering) — Technical articles about Stripe's payment processing infrastructure and reliability practices. *(Case Study · Advanced · Free)*

- [Cloudflare Blog](https://blog.cloudflare.com/) — Deep technical dives into Cloudflare's edge computing, DDoS protection, and global network architecture. *(Case Study · Advanced · Free)*

## AI/ML System Design

### Books & Courses

- [Machine Learning System Design Interview](https://www.amazon.com/Machine-Learning-System-Design-Interview/dp/1736049127) — Ali Aminian and Alex Xu's guide to designing ML systems for interviews and production. *(Book · Advanced · Paid)*
  - Free Notes: [AI-LLM-ML-CS-Quant-Review](https://github.com/junfanz1/AI-LLM-ML-CS-Quant-Review/blob/main/System%20Design/ML%20System%20Design%20Interview.md)

- [Generative AI System Design Interview](https://www.amazon.com/Generative-AI-System-Design-Interview/dp/1736049143) — Covers LLM deployment, RAG systems, and vector databases for GenAI applications. *(Book · Advanced · Paid)*
  - Free Notes: [AI-LLM-ML-CS-Quant-Review](https://github.com/junfanz1/AI-LLM-ML-CS-Quant-Review/blob/main/System%20Design/GenAI%20System%20Design%20Interview.md)

### Articles

- [The Architecture of Open Source AI Systems](https://huyenchip.com/2023-04-11/system-design-for-machine-learning-part-1.html) — Series by Chip Huyen covering ML system design patterns. *(Article · Advanced · Free)*

- [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107958/) — Chip Huyen's O'Reilly book on production ML systems. *(Article · Advanced · Paid)*

- [What Every Engineer Should Know About LLMs](https://docs.llmstxt.cloud/) — Practical guide to working with large language models in production. *(Article · Intermediate · Free)*

---

**Learning Path Suggestion**: Start with *System Design Primer* for free foundation → Read *Designing Data-Intensive Applications* for depth → Study real case studies from Netflix/Uber/Discord → Practice with Educative courses or *System Design Interview* book.