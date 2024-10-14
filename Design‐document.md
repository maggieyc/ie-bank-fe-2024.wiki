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
Programming languages: 
* The frontend will be developed using Vue.js and Node.js
* The backend will be developed in Python using Flask and SQLAlchemy.

Development Tools:
* GitHub must be used for version control with GitHub Flow as the branching strategy.
* Azure must be used for hosting and monitoring

Hardware:
* The solution will utilize Azure PostgreSQL Flexible Server with the Burstable Standard_B1ms tier, which includes a maximum of 1 vCore, 2 GiB of memory, and 640 max IOPS. 
* The Azure App Service Plan for Linux must use the Basic Service Plan B1, which has 1 vCore and 1.75 GiB of memory.

Schedule:
*Deployment of the initial version of the application to the UAT environment by October 14, 2024.

* Budget:
**Azure PostgreSQL Flexible Server (Burstable Standard_B1ms) and Azure App Service Plan (Basic B1) costs must not exceed $25.55 per month.

# General System Description

## Infrastructure Architecture Design
![IMG_BE5C7F894F67-1](https://github.com/user-attachments/assets/6d71fbcd-8abb-43a0-bf98-9ded846f65ca)

## Environments Design
1. Local Development Environment:Allows developers build, test, and debug locally. Facilitating rapid iteration and testing of new features before deployment. The local environment uses Flask, SQLAlchemy and SQLite.
2. Cloud Development Environment: The cloud development environment replicates the production environment in Azure, allowing for testing and integration of the application in a cloud setting. This environment is used for staging and preparing the application for deployment to production.
3. UAT Environment: The UAT environment is where end users validate the application to ensure it meets business requirements and is ready for production. It simulates the production environment as closely as possible.

## Release strategy
Version Control:
* GitHub Flow/Github Feature Branching: All changes are made through feature branches, merged into the main branch after code review.
Continuous Integration (CI): 
* Code is automatically tested using unit and functional tests for the backend during the build phase.
* The pytest framework will be used to validate new code and ensure existing features remain intact.
Deployment:
* The deployment process follows a sequence from Local to Cloud to User Acceptance Testing (UAT).
* Cloud and UAT Environments will be deployed using Azure Pipelines and Github Actions.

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

# Software Modelling
## Use case and Sequential Models
![IMG_1425](https://github.com/user-attachments/assets/7e1079e0-c40e-495a-bd91-7e278de8af5d)
![IMG_1424](https://github.com/user-attachments/assets/2fed7bb4-2aaa-4f1d-a4af-8db5ef655555)
![IMG_1423](https://github.com/user-attachments/assets/af834ab6-c302-4feb-b112-127307c89b03)

## Entity Relationship Diagram
![IMG_1426](https://github.com/user-attachments/assets/af4458c7-1212-47cd-a3b9-a36a07bf0108)

## Data Flow Diagram
![IMG_1427](https://github.com/user-attachments/assets/be65f68e-a5d9-497f-a8be-0ceade4d71de)

#Software Quality Assurance (SQA) requirements
## Test plan
Tools:
* Testing Framework: Pytest
* Database: In-memory SQLite for isolated testing.
Test Plan Overview
* Functional Tests
1. test_hello_world(client)
2. test_skull(client)
3. test_get_accounts(client)
4. test_dummy_wrong_path()
5. test_create_account(client)
6. test_get_accounts(client)
7. test_get_single_account(client)
8. test_update_account(client)
9. test_delete_account(client)

* Unit Tests
1. test_create_account()
2. test_currency()
3. test_empty_name()
4. test_default_values()
5. test_account_creation_missing_required_fields()
6. test_duplicate_account_number(test_client)
