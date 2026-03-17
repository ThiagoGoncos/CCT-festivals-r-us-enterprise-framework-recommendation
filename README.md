# Festivals R Us – Enterprise Framework Recommendation

## Project Overview

This project was developed as part of the **Commercial Solutions Design module** at **CCT College Dublin**.

The objective of this assignment was to analyse and compare different **enterprise backend frameworks** and recommend the most suitable architecture for a fictional ticketing platform called **Festivals R Us**.

The company requires a **fast, scalable and secure system** capable of managing ticket sales for multiple events across Ireland. The system must handle large numbers of users, operate across multiple device types, and process personal data and payments securely.

This project focuses on **research, framework evaluation, and architectural recommendation**, rather than implementing a full software system.

---

## Project Objectives

The purpose of this assignment was to:

- Compare multiple enterprise backend frameworks
- Analyse their architecture and capabilities
- Evaluate their scalability and performance
- Identify advantages and limitations
- Recommend the most suitable framework for the business scenario
- Discuss ethical and legal considerations when handling personal data and payments

The final deliverable was a **research-based poster presentation** summarising the analysis and the recommended solution.

---

## Frameworks Analysed

Three widely used backend frameworks were analysed in this project.

### NestJS

NestJS is a backend framework based on **Node.js and TypeScript**.

It uses a **modular architecture**, allowing applications to be structured into independent modules responsible for different features.

Advantages include:

- Strong support for REST APIs
- Excellent scalability
- High performance for applications with many concurrent users
- Clean and organised code structure

However, NestJS requires developers to configure certain tools manually, such as authentication, security middleware, and payment integrations.

---

### Django

Django is a **Python-based web framework** known for its rapid development capabilities and built-in features.

Advantages include:

- Built-in authentication and admin system
- Strong security features
- Good support for handling user data

However, Django is traditionally designed for **full web applications**, rather than API-first systems. For API development it typically requires **Django REST Framework**, which may introduce additional complexity.

---

### Ruby on Rails

Ruby on Rails is a popular framework designed to speed up web application development.

Advantages include:

- Rapid development
- Large ecosystem of plugins (gems)
- Built-in security practices

However, Rails applications may face **performance challenges under very high traffic loads**, which can be an important consideration for large ticket sales platforms.

---

## Recommended Solution – NestJS

After analysing the frameworks, **NestJS was selected as the most suitable solution** for the Festivals R Us system.

Key reasons include:

- High scalability for large numbers of users
- Modular architecture that improves maintainability
- Strong support for REST API systems
- Flexibility to support future system expansion

NestJS is particularly suitable for applications that must support **high traffic peaks**, such as ticket sales when events open to the public.

---

## Proposed Architecture

The recommended system architecture is a **Modular REST API architecture**.

In this approach:

- The backend is divided into feature-based modules
- Each module handles its own logic and routes
- Different applications (mobile, web, admin panel) communicate through a shared REST API

This architecture offers several advantages:

- Clear separation of responsibilities
- Easier scalability
- Better maintainability
- Flexibility to convert modules into microservices in the future

---

## Ethical and Legal Considerations

Since the system processes personal data and payments, the project also analysed important ethical and legal requirements.

### GDPR Compliance

The system must comply with the **General Data Protection Regulation (GDPR)**.

This includes:

- Allowing users to request deletion of their data
- Allowing users to export their personal data
- Clearly informing users how their data is used
- Protecting personal information through secure storage

---

### PCI-DSS Compliance

Because the system processes payments, it must follow **PCI-DSS standards**.

To reduce risk, the system should:

- Avoid storing credit card information directly
- Use secure third-party payment providers such as **Stripe**

---

### Security by Design

Security should be integrated into the architecture from the beginning.

Key measures include:

- Enforcing HTTPS communication
- Implementing input validation
- Using security middleware such as Helmet
- Configuring CORS protection

---

## Project Deliverable

The final deliverable of this assignment was a **poster presentation** summarising the research and framework recommendation.

The poster includes:

- Framework comparison
- Architectural recommendation
- Security considerations
- Legal compliance analysis

This type of deliverable focuses on **technical evaluation and design decisions rather than system implementation**.

---

## Learning Outcomes

This project demonstrates several important enterprise software design skills:

- Framework comparison and evaluation
- System architecture planning
- Backend technology analysis
- Understanding legal and ethical requirements in software systems
- Communicating technical recommendations through research and presentation

These skills are important when designing large-scale enterprise systems.

---

## Author 

This project was developed by **Thiago Goncalves da Costa** as part of the **Bachelor of Science in Computing and Information Technology** at **CCT College Dublin**.

During my studies, I used the institutional GitHub account associated with my student email:

2022161@student.cct.ie

Since institutional accounts and student emails may be deactivated after graduation, this repository was migrated to my personal GitHub account:

https://github.com/ThiagoGoncos

This ensures long-term preservation of the project, commit history, and academic work completed during the degree program.