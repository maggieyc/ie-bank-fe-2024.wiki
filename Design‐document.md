# Introduction

This upgrade to IE Bank Corp's website is being developed to add additional functionality and improve the user experience.
Specifically, the new features include:
1. A homepage at the root URL of the website.
2. An additional field ("country") in the account creation page, that will allow the user to specify the country associated with their bank account.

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

## Infrastructure Architecture Design
![IMG_BE5C7F894F67-1](https://github.com/user-attachments/assets/6d71fbcd-8abb-43a0-bf98-9ded846f65ca)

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
FR1. Create Account: When the user clicks "Create Account," a popup will appear displaying the fields: "Account Name," "Currency," "Account Type," "Email," and "Country." The user can enter the required information for each field. If the information is valid, the account will be created once they click "Submit."

FR2. Edit Account: If the user clicks on the edit button for an account, a popup will appear, allowing the user to edit the "Account Name" and "Email". If the information is valid, the account will be updated once they click "Submit."

FR3. Account Name Verification: If the user tries to create or edit an account with an empty account name, an error message will appear after they click "Submit," and the account will not be created or updated.

FR4. Currency Verification: If the user tries to create an account with a currency that is not "€" or "$", an error message will appear after they click "Submit," and the account will not be created or updated.

FR5. Account Type Verification: If the user tries to create an account without selecting an account type, an error message will appear after they click "Submit," and the account will not be created or updated.

FR6. Country Verification: If the user does not enter a country, an error message will appear after they click "Submit," and the account will not be created.

FR7. Email Verification: If the user enters an email that is not in a valid format (containing an "@" and "."), an error message will appear after they click "Submit," and the account will not be created or updated.

FR8. Account Status: By default, all new accounts created are Active.

FR9. Account Balance: By default, all new accounts created have a balance of 0.

FR10. Account Number: All accounts have a unique account number, generated upon creation.

FR11. Delete Account Confirmation: If the user clicks "Delete" on an account, a popup will appear asking if the user is sure they want to delete the account.

FR12. Delete Account: If the user clicks "Delete" on an account and confirms by clicking "Yes" on the popup, the account will be deleted from the accounts list. Otherwise, no there will be no changes to the accounts.

FR13. Display Account: After creating, editing, and deleting accounts, the list of accounts is updated on the accounts page. The list will show the "Account Name", "Account Number", "Account Balance", "Account Currency", "Account Status" and "Actions" for each account.

FR14. Accounts Details: Clicking on an account in the Accounts list, will open a popup giving the more information about the specific account.

FR15. Homepage: The user will see a Homepage at the root URL of the app. The homepage will display the name of the bank.

FR16. Link to Accounts Page: Once the user clicks on the button "Go to Accounts" located on the homepage, the user will be redirected to the accounts page.

FR17. Back to Homepage: Once the user clicks on the button "Back to Homepage" located on the accounts page, the user will be redirected to the homepage.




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

# Software Modelling
## Use case and Sequential Models
![IMG_1425](https://github.com/user-attachments/assets/7e1079e0-c40e-495a-bd91-7e278de8af5d)
![IMG_1424](https://github.com/user-attachments/assets/2fed7bb4-2aaa-4f1d-a4af-8db5ef655555)
![IMG_1423](https://github.com/user-attachments/assets/af834ab6-c302-4feb-b112-127307c89b03)

## Entity Relationship Diagram
![IMG_1426](https://github.com/user-attachments/assets/af4458c7-1212-47cd-a3b9-a36a07bf0108)

## Data Flow Diagram
![IMG_1427](https://github.com/user-attachments/assets/be65f68e-a5d9-497f-a8be-0ceade4d71de)

