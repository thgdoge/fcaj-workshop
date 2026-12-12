---
title = "Event 1: AWS Cloud & AI Day Hanoi - Watch Party: Ho Chi Minh City"
date: 2026-09-29
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: AWS Cloud & AI Day Hanoi – Watch Party: Ho Chi Minh City (*GenAI-Powered App-DB Modernization* Session)

### Event Objectives

- Share industry best practices for architecting modern, cloud-native applications.
- Introduce Domain-Driven Design (DDD) principles alongside Event-Driven Architecture patterns.
- Provide practical criteria for choosing the right AWS compute model for different workloads.
- Showcase generative AI tools that accelerate and streamline the software development lifecycle (SDLC).

### Speakers

- **Jignesh Shah** – Director, Open Source Databases
- **Erica Liu** – Sr. GTM Specialist, AppMod
- **Fabrianne Effendi** – Associate Specialist Solutions Architect, Serverless, Amazon Web Services

### Key Highlights

#### Challenges of Legacy Application Architectures

- **Slow release cycles:** Monolithic dependencies delay feature delivery, leading to missed market opportunities and lost revenue.
- **Operational inefficiency:** Tightly coupled components reduce engineering productivity and drive up maintenance overhead.
- **Security and compliance gaps:** Outdated systems struggle to meet modern security standards, increasing breach risks and reputational damage.

#### Transitioning to Modern Microservices Architecture

Refactoring legacy systems into modular architectures where each business capability operates as an **independent service** communicating asynchronously via **events**, anchored by three technical pillars:

- **Queue Management:** Decouple producers and consumers to absorb traffic spikes and handle asynchronous tasks reliably.
- **Caching Strategy:** Minimize database load and accelerate response latency for frequently accessed data.
- **Message Handling:** Enable flexible, fault-tolerant routing and communication across distributed services.

#### Domain-Driven Design (DDD)

- **Four-step modeling workflow:** Identify domain events $\rightarrow$ arrange events along a chronological timeline $\rightarrow$ identify actors and triggers $\rightarrow$ define clear bounded contexts.
- **Bookstore case study:** Practical walkthrough demonstrating how DDD decomposes a real-world business domain into manageable services.
- **Context mapping:** Seven integration patterns governing how separate bounded contexts interact and share data cleanly.

#### Event-Driven Architecture

- **Three core integration patterns:** Publish/Subscribe, Point-to-Point, and Event Streaming.
- **Architectural advantages:** Promotes loose coupling between services, independent horizontal scalability, and stronger system resilience.
- **Synchronous vs. asynchronous trade-offs:** Evaluating latency, consistency, and failure-isolation compromises when choosing interaction models.

#### Compute Evolution

- **Shared Responsibility progression:** Moving up the abstraction stack from **Amazon EC2 $\rightarrow$ Amazon ECS $\rightarrow$ AWS Fargate $\rightarrow$ AWS Lambda** to reduce infrastructure management overhead.
- **Serverless value proposition:** Eliminates server provisioning and patching, scales automatically with demand, and aligns billing strictly with actual execution.
- **Functions vs. Containers:** Decision criteria based on execution duration, runtime customization, cold-start sensitivity, and traffic patterns.

#### Amazon Q Developer

- **End-to-end SDLC assistance:** AI-powered support spanning architecture planning, code generation, testing, debugging, and ongoing maintenance.
- **Automated code transformation:** Accelerates runtime upgrades such as Java version migrations and .NET modernization.
- **AWS Transform agents:** Streamlines complex legacy migration workloads across VMware, Mainframe, and .NET environments.

### Key Takeaways

#### Design Mindset

- **Business-first approach:** Architecture decisions should always start from core business domains and workflows rather than chasing technology trends.
- **Ubiquitous language:** Establishing a shared vocabulary bridges communication gaps between business stakeholders and engineering teams.
- **Bounded contexts:** Defining explicit domain boundaries keeps complexity manageable as large systems evolve.

#### Technical Architecture

- **Event storming:** A collaborative workshop technique for mapping complex business processes directly into domain events.
- **Event-driven communication:** Replacing brittle chains of synchronous API calls with asynchronous event flows improves fault tolerance.
- **Integration pattern selection:** Knowing when to apply synchronous requests, asynchronous queues, pub/sub topics, or data streams.
- **Compute spectrum evaluation:** Matching workloads intentionally across virtual machines, containers, and serverless functions.

#### Modernization Strategy

- **Phased transformation:** Modernizing incrementally along a clear roadmap avoids the operational risks of a "big-bang" rewrite.
- **7Rs migration framework:** Selecting tailored modernization paths (such as Refactor, Replatform, or Rehost) based on each application's business value and technical state.
- **ROI-driven execution:** Measuring modernization success through both infrastructure cost optimization and faster business agility.

### Applying to Work

- **Introduce DDD practices:** Facilitate event storming sessions with team members to clarify domain workflows before writing code.
- **Refine service boundaries:** Use bounded contexts to structure modular components cleanly in ongoing cloud projects.
- **Adopt event-driven decoupling:** Replace blocking synchronous calls with asynchronous messaging where workflows benefit from buffering and retries.
- **Leverage serverless compute:** Prototype and deploy suitable event-driven workloads using **AWS Lambda** (such as automated processing pipelines).
- **Integrate Amazon Q Developer:** Incorporate AI-assisted coding and refactoring into daily development workflows to improve engineering velocity.

### Event Experience

Participating in the **AWS Cloud & AI Day Hanoi – Watch Party: Ho Chi Minh City** (featuring the *GenAI-Powered App-DB Modernization* session) provided a comprehensive perspective on modernizing legacy applications and databases with cloud-native architectures and AI tooling.

#### Insights from AWS Specialists
- AWS leaders and solutions architects shared battle-tested **best practices** for modern application design.
- Real-world walkthroughs clarified how **Domain-Driven Design (DDD)** and **Event-Driven Architecture** scale effectively in production systems.

#### Practical Architectural Exposure
- Following the **event storming** walkthrough helped me visualize how business workflows translate directly into domain events.
- Gained clearer mental models for decomposing **microservices** and establishing **bounded contexts** to contain system complexity.
- Deepened my understanding of trade-offs between **synchronous and asynchronous communication** across **pub/sub, point-to-point, and streaming** patterns.

#### Exploring AI-Assisted Development
- Explored how **Amazon Q Developer** supports every stage of the software lifecycle from initial design to maintenance.
- Saw how automated **code transformation** and serverless execution with **AWS Lambda** reduce boilerplate effort and speed up delivery.

#### Community Exchange and Perspectives
- Watching and discussing the sessions alongside peers in Ho Chi Minh City reinforced the importance of cultivating a **ubiquitous language** between product and engineering roles.
- Practical case studies underscored why a **business-first mindset** outperforms technology-driven over-engineering.

#### Core Lessons Learned
- Combining DDD with event-driven patterns minimizes **tight coupling** while enhancing **scalability** and **resilience**.
- Successful modernization requires a **phased roadmap** backed by clear **ROI metrics** rather than rushing full-system rewrites.
- Integrating AI tools like **Amazon Q Developer** into daily engineering workflows delivers measurable gains in developer productivity.

### Some Event Photos
![](/images/photo.JPEG)

![](/images/photo2.jpg)

> Overall, the event not only strengthened my technical foundation in serverless and event-driven design, but also reshaped how I think about domain modeling, incremental modernization, and cross-functional collaboration.