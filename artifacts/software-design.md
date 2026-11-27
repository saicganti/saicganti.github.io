---
layout: page
title: Artifact 1 - Software Design & Engineering
---

# SubTrack: Recurring Subscription Tracker
**Enhancement Category:** Software Design and Engineering  
**Technologies Used:** [e.g., Node.js, Express, Angular, MongoDB / Java Spring Boot]

### Repository & Live Links
* **[View Original Code (Before Enhancements)](https://github.com/saicganti/SubTrack.git)**
* **[View Enhanced Code (After Enhancements)](https://github.com/saicganti/SubTrackSpringBoot.git)**

---


## Artifact Narrative

### 1. Artifact Description
The artifact proposed for enhancement is SubTrack, a full-stack web application for subscription management. The application was originally developed by me to help users track recurring bills, amount of subscriptions and approaching renewal dates. The application was originally developed with a C# and.NET backend, and in this capstone project it will be fully refactored and updated to an enterprise-grade Java 17 and Spring Boot application. It will use Spring Data JPA for persistence, Flyway for automated DB migrations, and PostgreSQL for data storage. It will be packaged using a multi-stage Docker setup for easy deployment to AWS cloud environments such as ECS.

### 2. Justification & Skills Demonstrated
I chose this artifact for my ePortfolio because it reflects my core competencies as a software engineer, including backend architecture design, object-relational mapping, database lifecycle management, and containerization. Specifically, the project demonstrates how to: migrate legacy architectures into modern ecosystems, implement clean service-layer design patterns and handle robust database state with version-controlled SQL scripts in lieu of manual interventions. The artifact greatly improved by moving from.NET to Java Spring Boot, creating a structured Maven build pipeline, using automated schema management through Flyway migration scripts (V1__create_schema.sql), optimizing repository query methods, and containerizing the application for reliable deployment across development and cloud environments.


The enhancements to SubTrack are directly aligned with the planned learning outcomes for Module One. Specifically, the project demonstrates the ability to design and evaluate computing solutions that address real-world problems using sound algorithmic principles, software engineering best practices, and modern standards. The work demonstrates a solid mastery of cutting-edge tools and techniques that provide real-world value by successfully translating data logic, and architecting a secure, containerized deployment pipeline. Right now, I have met two of the course outcomes, and plan to meet the others by the end of this project.

### 3. Reflection on the Enhancement Process
Overall, the modification and improvement of the project helped me gain insight into cross-paradigm software development and modern cloud deployment practices. This project presented me with several technical issues to solve. Technical conversions such as .NET to Springboot and EF Core to Hibernate are not always easy, especially considering the fact that Java is much older and relies on patching frameworks a lot. I also have some issues connecting to the database, which I hope to fix before the final edit. This project has taught me how important it is to debug systematically, plan your architecture and use version control when deploying database changes.
