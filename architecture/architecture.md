# Architecture

# The Twelve-Factor App
* https://12factor.net/

| #    | Factor              | Description                                                      |
| ---- | ------------------- | ---------------------------------------------------------------- |
| I    | Codebase            | One codebase tracked in revision control, many deploys           |
| II   | Dependencies        | Explicitly declare and isolate dependencies                      |
| III  | Config              | Store config in the environment                                  |
| IV   | Backing services    | Treat backing services as attached resources                     |
| V    | Build, release, run | Strictly separate build and run stages                           |
| VI   | Processes           | Execute the app as one or more stateless processes               |
| VII  | Port binding        | Export services via port binding                                 |
| VIII | Concurrency         | Scale out via the process model                                  |
| IX   | Disposability       | Maximize robustness with fast startup and graceful shutdown      |
| X    | Dev/prod parity     | Keep development, staging, and production as similar as possible |
| XI   | Logs                | Treat logs as event streams                                      |
| XII  | Admin processes     | Run admin/management tasks as one-off processes                  |


> [The Fifteen-Factor App](https://domenicoluciani.com/2021/10/30/15-factor-app.html)
>
>- [Beyond the Twelve-Factor App](https://www.oreilly.com/library/view/beyond-the-twelve-factor/9781492042631/) by Kevin Hoffman
>
>13. API First 
    - We should define the service contract first to help our consumers understand what to send and receive, defining a common contract.  
    - This approach enables consumers and service developers to work in parallel. 
    - It helps avoid bottlenecks and facilitates the virtualization of the APIs so the consumers can run the tests against the mocks.
>14. Telemetry 
    - Monitoring our microservices, containers, and env help us to scale, self-heal and manage alerts for end-users and platform operators. 
    - We can use machine learning towards those metrics to derive future business strategies. 
    - We can observe the application’s performance, stream of events and data, health checks, when the application starts, scales, and so on.
>15. Authentication 
    - Make sure all security policies are in place. Developers tend to underestimate the importance that security has. 
    - APIs should be secured using OAuth, RBAC, etc. 
    - Web content should be exposed externally on HTTPS 
    - MFA 
    - Database protection

Mentioned Resources
- Tornado: [https://www.tornadoweb.org/en/stable/](https://www.tornadoweb.org/en/stable/)

[Tornado](https://www.tornadoweb.org/) is a Python web framework and asynchronous networking library, originally developed at [FriendFeed](https://en.wikipedia.org/wiki/FriendFeed). By using non-blocking network I/O, Tornado can scale to tens of thousands of open connections, making it ideal for [long polling](https://en.wikipedia.org/wiki/Push_technology#Long_polling), [WebSockets](https://en.wikipedia.org/wiki/WebSocket), and other applications that require a long-lived connection to each user.

- Jetty: [https://eclipse.dev/jetty/](https://eclipse.dev/jetty/)

Jetty provides a web server and servlet container, additionally providing support for HTTP/2, WebSocket, OSGi, JMX, JNDI, JAAS and many other integrations. These components are open source and are freely available for commercial use and distribution.

Jetty is used in a wide variety of projects and products, both in development and production. Jetty has long been loved by developers due to its long history of being easily embedded in devices, tools, frameworks, application servers, and modern cloud services.

# Real World applications

* [Bitly](https://en.wikipedia.org/wiki/Bitly): Bitly is a URL shortening service and a link management platform.
* [Amazon S3](https://en.wikipedia.org/wiki/Amazon_S3): Amazon Simple Storage Service (S3) is a service offered by Amazon Web Services (AWS) that provides object storage through a web service interface.
* [How YouTube Supported 2.49 Billion Users With MySQL (Scaling with Vitess)](https://medium.com/system-design-mastery-series/how-youtube-supported-2-49-billion-users-with-mysql-scaling-with-vitess-1bb7438892d7)
* [How Meta Serverless Handles 11.5 Million Function Calls per Second](https://newsletter.systemdesign.one/p/serverless-architecture)
* [Apache Kafka](https://en.wikipedia.org/wiki/Apache_Kafka): Apache Kafka is a distributed event store and stream-processing platform.
* [Slack Architecture](https://systemdesign.one/slack-architecture/)
* [How Stripe Prevents Double Payment Using Idempotent API](https://newsletter.systemdesign.one/p/idempotent-api)
* [Design A Stock Exchange System](https://www.systemdesignhandbook.com/guides/design-a-stock-exchange-system/)
* [Twitter Timeline Architecture](https://medium.com/@tnale/twitter-timeline-architecture-e1c299646dc7)
* [Reddit vote system implementation](https://share.google/aimode/KwZAYgZgAJj8zoqi2)
* [The Architecture of a Match: How Tinder Finds Users Nearby](https://medium.com/@rajanjoshi68/the-architecture-of-a-match-how-tinder-finds-users-nearby-00f054eb7961)
* [How Uber Finds Nearby Drivers at 1 Million Requests per Second](https://newsletter.systemdesign.one/p/how-does-uber-find-nearby-drivers)
* [Design a Collaborative Editing System like Google Docs](https://systemdesignschool.io/problems/google-doc/solution)
* [Spotify Design System and Backend Architecture: Building a Scalable Music Platform](https://www.systemdesignhandbook.com/guides/spotify-design-system/)
* [How WhatsApp Handles 40 Billion Messages Per Day](https://blog.bytebytego.com/p/how-whatsapp-handles-40-billion-messages)
* [Elasticity, Scalability & High Availability in AWS Cloud Architecture](https://medium.com/@ismailkovvuru/elasticity-scalability-high-availability-in-aws-cloud-architecture-22dce7301271)
* [How ChatGPT System Design Works: A Complete Guide](https://www.systemdesignhandbook.com/guides/how-chatgpt-system-design/)

# 85 Software Architecture interview questions
* https://devinterview.io/questions/software-architecture-and-system-design/software-architecture-interview-questions/

Software Architecture Fundamentals/软件架构基础
- 1.What is the difference between software architecture and software design?
- 2.Explain separation of concerns in software architecture.
- 3.Define a system quality attribute and its importance in software architecture.
- 4.Describe the concept of a software architectural pattern.
- 5.What is the layered architectural pattern?
- 6.What are the elements of a good software architecture?
- 7.Define “modularity” in software architecture.
- 8.Discuss the concepts of coupling and cohesion.
- 9.What is the principle of least knowledge (Law of Demeter) in architecture?
- 10.How are cross-cutting concerns addressed in software architecture?

Design Patterns and Principles/设计模式和原则
- 11.Describe the Model-View-Controller (MVC) architectural pattern.
- 12.Explain the Publish-Subscribe pattern and its applications.
- 13.Define Microservices architecture and contrast it with Monolithic architecture.
- 14.What are the SOLID principles of object-oriented design?
- 15.When should the Singleton pattern be applied and what are its drawbacks?
- 16.Define the Repository pattern and its use cases.
- 17.Describe the Service-Oriented Architecture (SOA) pattern and its components.
- 18.Explain the Decorator pattern with an example.
- 19.What is the Command pattern and its implementation?
- 20.When would you use the Adapter pattern?

Scalability and Performance Considerations/可扩展性和性能考虑
- 21.What strategies can be used to scale a software application?
- 22.Describe load balancing and its significance in software architecture.
- 23.Explain the concept of a stateless architecture.
- 24.How does caching improve system performance?
- 25.What practices are vital for designing high availability systems?
- 26.Detail the trade-offs in the CAP theorem.
- 27.How would you prevent single points of failure in software architecture?
- 28.Describe the role of a Content Delivery Network (CDN) in an architecture.
- 29.Discuss techniques for optimizing database performance architecturally.
- 30.Explain database replication and failover in your architecture.

Cloud Computing and DevOps/云计算和DevOps
- 31.How does cloud computing influence software architecture design?
- 32.Define Infrastructure as Code (IaC) and its relationship to architecture.
- 33.Describe microservices in cloud-native design.
- 34.Explain containerization and its architectural benefits.
- 35.Discuss the role of CI/CD in architectural design.
- 36.How do serverless architectures operate and their benefits?
- 37.What is feature toggling and how does it support DevOps practices?
- 38.How would you incorporate monitoring and logging in a cloud-based architecture?
- 39.What is blue-green deployment and its role in minimizing downtime?
- 40.Describe approaches for achieving multi-tenancy in the cloud.

Data Management and Integration/数据管理和集成
- 41.Discuss the concept and role of a data lake.
- 42.Compare ETL and ELT processes.
- 43.How is big data processing handled in software architecture?
- 44.Describe the role of message brokers in system integration.
- 45.Explain the significance of an API Gateway.
- 46.How is Event Sourcing applied in architecture?
- 47.Discuss strategies for managing database schema migrations.
- 48.Best practices for data consistency in distributed systems?
- 49.How to integrate third-party services securely into your architecture?
- 50.When choosing between SQL and NoSQL databases, what are the considerations?

Reliability, Maintenance, and Evolution/可靠性, 可维护性和演化
- 51.Explain fault tolerance and its incorporation into software architecture.
- 52.What architectural practices facilitate maintainability and evolution?
- 53.Why is documentation crucial for software architecture maintenance?
- 54.How do you manage technical debt within a software architecture?
- 55.Discuss the importance of automated testing for architectural resilience.
- 56.Define “refactoring” in the context of software architecture.
- 57.What is graceful degradation in system design?
- 58.How do you plan for backward compatibility when evolving architecture?
- 59.Define feature deprecation and its architectural considerations.
- 60.Discuss architectural strategies for effective debugging.

Mobile and IoT Architecture/移动和IoT架构
- 61.Discuss considerations for mobile application architecture.
- 62.How does IoT architecture differ from traditional architectures?
- 63.Define edge computing in the context of IoT.
- 64.How do you manage data synchronization between mobile devices and servers?
- 65.Address battery life and resource constraints in mobile/IoT architectures.

Communication and Networking/通信和网络
- 66.Explain RESTful API design principles.
- 67.Considerations for designing a GraphQL API?
- 68.Describe WebSocket communication and when it’s preferred.
- 69.What is long-polling and how is it supported architecturally?
- 70.How can network latency impact architecture and how is it mitigated?

Architecture Analysis and Evaluation/架构分析和评估
- 71.How do you assess the quality of a software architecture?
- 72.Describe the Architecture Tradeoff Analysis Method (ATAM).
- 73.What are architectural fitness functions?
- 74.Conducting performance analysis on software architectures: methodologies?
- 75.Define a risk-driven architectural approach and its application.

Emerging Technologies and Future Trends/新兴技术和未来趋势
- 76.What role does AI play in modern software architecture?
- 77.How can blockchain technology be integrated into software architectures?
- 78.Potential impact of quantum computing on future architectures?
- 79.Architectural changes to support AR and VR applications?
- 80.Discuss 5G technology and its effect on software architectures.

Collaboration and Team Dynamics/合作和团队动态
- 81.How do you communicate architecture decisions to non-technical stakeholders?
- 82.How do you define the architect’s role within an agile development team?
- 83.How do you handle conflicting architectural decisions among team members?
- 84.What is the importance and usage of architecture decision records (ADRs)?
- 85.How do you ensure team-wide comprehension and adherence to the defined software architecture?


## See Also
* [The System Design Primer](https://github.com/donnemartin/system-design-primer): Learn how to design large-scale systems. Prep for the system design interview. Includes Anki flashcards.
* [System Design Patterns](https://github.com/Sairyss/system-design-patterns#workflow-engines): Resources related to distributed systems, system design, microservices, scalability and performance, etc.
* [System Design Handbook](https://www.systemdesignhandbook.com/)
* [The System Design Newsletter](https://systemdesign.one/)
* [ByteByteGo Newsletter](https://blog.bytebytego.com/)
