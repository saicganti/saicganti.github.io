---
layout: page
title: Artifact 3 - Databases
---

# Travlr Gateways App
**Enhancement Category:** Database

### Repository & Live Links
* **[View Original Code (Before Enhancements)](https://github.com/saicganti/cs465-fullstack-saicganti/tree/original)**
* **[View Enhanced Code (After Enhancements)](https://github.com/saicganti/cs465-fullstack-saicganti/tree/enhanced)**

---


## Artifact Narrative

### 1. Artifact Description
The artifact is the Travlr Gateways full-stack travel booking web application, built using HTML, CSS, JavaScript, Node.js with Express, Angular, and a NoSQL MongoDB database. It was originally created during the CS 465 Full Stack Development course to provide travel package listings and management functionality.

### 2. Justification & Skills Demonstrated
Use of this artifact in the ePortfolio shows that there is the capability for full-stack web development and database engineering in both the front-end and back-end layers of an application. Examples of such components are Mongoose schema model, Express route controllers (tripsList, tripsFindByCode, tripsAddTrip, and tripsUpdateTrip), and MongoDB data queries which show practical design of back-end APIs and database interactions. Instead of using only CRUD functionality in the artifact, this has been enhanced through index backed query optimization, input validation, error handling, and recommendation/data mining query path to ensure that we do not scan collections un-indexed.


The proposed improvement is consistent with the objectives chosen for this class in Module One, which include analyzing computing solutions by using algorithm tradeoffs and leveraging sound database and software engineering practices to provide real value. Along with these objectives, incorporating proper input validation and handling errors via structured error responses through the controller endpoints adds defensive reliability and avoids leaking internal errors due to invalid input or unhandled failure conditions.



### 3. Reflection on the Enhancement Process
In implementing the above solution and building on it, there was a realization of the need to validate edge cases, such as when the query array is empty, when there is bad input, and when the code after the return function is unreachable. One of the biggest obstacles in altering the code is to ensure consistency with the current schema and controller endpoints. This was especially the case since it was such a large, multi-layered, complex application, written in a language known to be prone to many type safety and other issues.
