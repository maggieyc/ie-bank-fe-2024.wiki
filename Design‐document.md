# Introduction

The upgrade to IE Bank Corp's website is being developed to add additional functionality and improve the user experience.
Specifically, the new features include:
1. A homepage at the root URL of the website.
2. An additional field ("country") in the account creation page. This will allow the user to specify the country associated with their bank account.

# Assumptions and Constraints

## Assumptions

* The necessary hardware and software platforms (e.g., servers, operating systems, development tools) will be available and functional.
* Hardware, testing environments, and third-party services needed for the project will be available
* The website will comply with current financial and data protection regulations
* Existing technologies and frameworks will remain compatible throughout the project

## Constraints

* Programming language: Vue.js
* The system must comply with GDPR and financial industry standards for data protection.
* The software must meet internal standards for deployment and monitoring using Azure.
* The project must be completed within the timeline defined by the IT director, including new features and the UAT deployment.
* The project must operate within the predefined budget, covering development, infrastructure, and Azure services.
* The backend must be developed in Python using Flask and SQLAlchemy.
* The frontend must be developed using Node.js.
* Development Tools:
** GitHub must be used for version control with GitHub Flow as the branching strategy.
** Azure must be used for hosting and monitoring, with Azure Application Insights required for application monitoring.
** A valid Azure Service Principal is required to access Azure resources.
* The application must implement secure coding practices and meet the organization's security standards, including encryption and secure authentication mechanisms.
* The software must comply with all relevant banking regulations, including data protection laws (e.g., GDPR) for managing customer data.
These points outline the clear constraints on the design and development of the software.

# General System Description
## System Context
1. Frontend
* Function: Is the user interface and manages any actions and interactions. Communicates with backend to create and manage bank accounts
* Interface: REST API
2. Backend
* Function: Handles business logic and manages communication to frontend and database.
* Interface: REST API, SQLAlchemy ORM
3. Database
* Function: Stores the account data of IE Bank Corp.
* Interface: SQLAlchemy

## Infrastructure Architecture Design


## Environments Design
1. Local Development Environment: The purpose of this environment is for developers to program locally. The local environment uses Flask, SQLAlchemy and SQLite.

2. Cloud Development Environment: This environment is used for cloud-based development and testing. The components of this environment include....

3. UAT Environment: Used by business analysts and users to test if the features work as expected. ....

## Release strategy
Version Control:
* Use GitHub Flow for branch-based development. All changes are made through feature branches, merged into the main branch after code review.
*Continuous Integration (CI): Code is automatically tested using unit and functional tests for the backend before it is deployed.
* Deployment:
Local Environment: Deployed via local testing tools (e.g., Flask, SQLite).
Cloud and UAT Environments: Use Azure Pipelines to deploy code from GitHub to Azure App Service and Azure Database.
* Monitoring:
Use Azure Application Insights to monitor the app’s performance and logs in all environments.

# Functional Requirements
1. Create account
2. Edit Account
3. Delete Account
4. Country Feature
5. Currency type
6. Account Name
7. Display Account
8. Performance?
9. Error handling?
10. .....

# Non-Functional Requirements
## Security
1. Data Encryption
https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security

2. Network Security
Private access: You can deploy your server into an Azure virtual network. Azure virtual networks help provide private and secure network communication. Resources in a virtual network can communicate through private IP addresses. For more information, see the [networking overview for Azure Database for PostgreSQL - Flexible Server](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-networking).

3. Backups

4.

5.

## Availability and Reliability

## Recoverability

## Business Continuity

## Cost Management

## System Maintenance and Support
