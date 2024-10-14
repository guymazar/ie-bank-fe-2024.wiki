## Introduction
This document serves as the Software Requirements Specification (SRS) for the IE Bank Application system. It addresses the lack of prior documentation for the system and introduces new features as requested. The existing system is unable to securely store user information for persistence, provide a welcoming homepage for users, or scale according to demand.

Key Features Added:

	•	Homepage: A welcoming page that greets users each time the application is launched, providing easy access to various components of the application.
	•	Country Field: This feature enables segmentation of customers based on their country, allowing for better data insights and more comprehensive information about users.
	•	User Acceptance Testing (UAT) Environment: A testing environment that replicates the production setup, facilitating the evaluation of new features before they are deployed to the live environment.
	•	Monitoring with Azure Monitor and Application Insights: These tools enhance our ability to monitor the different components of the website, providing clearer insights into their performance.
	•	GitHub Actions: This implementation enables a more automated, branch-based workflow, resulting in improved code management and increased productivity.

In summary, this project aims to enhance the IE Bank System by making it more reliable, easier to manage, introducing new features, optimising workflows, and resolving any existing issues.

## Assumptions and Constrains

### Assumptions
**Availability of Hardware/Software Platform**: It is presumed that the required cloud infrastructure, specifically Azure, will be accessible to facilitate the development, testing, and deployment environments, including the User Acceptance Testing (UAT) environment.

**Developments in Technology**: It is expected that there will be no significant disruptions in the technology stack utilised, which includes Node.js, Python, Flask, PostgreSQL. Future technological updates must be compatible with the existing system to prevent delays or extensive code refactoring.

**Availability of Azure Services**: There will be consistent access to the necessary hardware (developer laptops, testing environments) and software (development tools, testing suites), which will be maintained throughout the project’s duration.

### Constraints
Standard Constraints: 
The resources will be deployed on Microsoft Azure, which requires compliance with Azure’s deployment schemas and best practices for cloud-native applications. GitHub Actions will be responsible for deploying to the Azure Cloud, adhering to a specific format.

Time Constraints & Budget Constraints: 
The project is scheduled for delivery by October 14th at 11:59 PM. Additionally, we are using the B1-tier on Azure which is approximately $7.59 per month. This tier provides 1 virtual CPU and 1 GiB of memory and is suitable for burstable workloads. Prices can vary slightly depending on the specific Azure region we choose.

Required Tools
The project utilizes various technologies, depending on the specific components of the application being developed.

	•	Backend: The backend is developed using Python, specifically the Flask framework, alongside PostgreSQL database for persistent data storage.
	•	Frontend: The frontend is built with Vue.js, which is used to create the web pages served to users and manage requests to the backend.
	•	Infrastructure: Bicep technologies are employed to deploy the necessary resources to Azure.

In addition to these technologies, we use GitHub to store all the code developed for the application and GitHub Actions to automate resource creation and deployment to Azure. As previously mentioned, Azure will serve as the cloud platform hosting our resources.

## General System Description

### System Context
The IE Bank application is designed to operate as an interconnected system rather than a standalone entity, leveraging various resources from different sources. The architecture allows for interaction with multiple systems, including a PostgreSQL database and the Azure Cloud Platform for resource management.

Components:

	•	Frontend: Developed using Vue.js, this component facilitates user interaction with various services within the application.
	•	Backend: Built with Python, primarily utilizing Flask, the backend manages API calls initiated by the frontend and exposes various RESTful APIs to communicate with the database.
	•	Database: A PostgreSQL database serves as the persistent data storage solution.
	•	Azure Cloud Platform: This platform hosts our resources and provides valuable insights into their performance.
	•	GitHub: GitHub serves as a repository for all our code and enables automated deployment through workflows.
### Infrastructure Architecture design

<img width="778" alt="Screenshot 2024-10-14 at 18 39 28" src="https://github.com/user-attachments/assets/52f20769-25a6-4c9a-a82e-e908a8a9f131">

### Environments design

* Local Environment: The purpose its for developing different features locally.

* Development Environment: The purpose is to deploy code to cloud in a restricted size.

* User Acceptance Environment: The purpose is to test the application on a production-like level without it reaching actual users. One of the key differentiators is that it uses more powerful Azure resources than the Development Environment.

### Release strategy
The application follows a CI/CD (Continuous Integration / Continuous Deployment) model, fully utilizing GitHub Actions. This process ensures that the most up-to-date resources are automatically deployed to the Azure cloud, as any code changes pushed to the repository will trigger an update of the Azure resources. The release strategy is structured around three key stages:

	1.	Development Phase: During this phase, new features are developed on separate branches. Developers create these branches and submit their changes through pull requests.
	2.	Code Review: For the changes to move forward, a verified user must approve the pull request. Additionally, the code undergoes a series of automated tests to ensure quality and correctness.
	3.	Deployment: Once changes are merged into the main branch, the CI/CD workflows automatically deploy them to the Azure Cloud.

## Functional requirements

FR-1: User Registration

	•	The system allows users to create a new account by providing a name, currency, and country field.

FR-2: User Query by UID

	•	Users can query the system to retrieve details of a specific user account using the UID.

FR-3: User Update by UID

	•	The system allows users to update specific account details (name, currency, country) using the UID.

FR-4: User Deletion by UID

	•	Users can delete an account from the system by providing the corresponding UID.

FR-5: Home Page Greeting

	•	A home page greets users upon accessing the website.

FR-6: Account Creation Validation

	•	The system validates that name, currency, and country fields are filled in during account creation, with only $ and € as acceptable currency values.

FR-7: Account Edit Validation

	•	When editing account details, the system enforces that the user name must have a minimum length of one character.

FR-8: Country Field Requirement

	•	The system mandates that each account contains a valid country field, which cannot contain numeric characters.

FR-9: Supported HTTP Requests

	•	The system processes only GET, POST, PUT, and DELETE requests to perform account-related operations.

FR-10: Error Handling on Failed Requests

	•	The system provides appropriate error messages when a user operation fails, such as invalid input or missing fields.

FR-11: Display Account Information

	•	Upon query, the system returns and displays the account’s information (name, balance, country, currency).

FR-12: Query All Accounts

	•	Users can retrieve a list of all accounts within the system.

FR-13: RESTful API Interaction

	•	The system exposes RESTful API endpoints for account management operations (create, read, update, delete) which interact with the PostgreSQL database.

FR-14: Web User Interface for Account Management

	•	Users can interact with a web-based UI, built using Vue and styled with CSS, to manage account information.

FR-15: Error Message Display

	•	Error messages are displayed to users whenever there is a validation or processing issue during operations.

FR-16: Database Operations for CRUD

	•	The system relies on PostgreSQL for handling create, read, update, and delete operations for account data.

FR-17: API Call Validation

	•	All backend API calls require proper input validation (e.g., account fields) to ensure correct interactions with the database.

FR-18: Azure Cloud Integration

	•	The system is hosted on Azure Cloud, and all resources are managed through Azure’s CLI or portal.

FR-19: GitHub for Version Control and CI/CD

	•	The system’s codebase is managed in GitHub, and continuous integration and deployment (CI/CD) pipelines are handled via GitHub Actions workflows.

FR-20: Account Information Export

	•	Users can export account information and transaction data for external review or audits.

<img width="1027" alt="Screenshot 2024-10-13 at 13 42 26" src="https://github.com/user-attachments/assets/95d1aa32-eb7a-41c2-8b39-03a0f9e08145">

## Non-functional requirements
### Security

Access Control and Authentication
	•	Requirement: The application must implement strict access control measures to ensure that only authorised users can access sensitive data and perform critical operations.

Data Encryption
	•	Requirement: All sensitive data must be encrypted both at rest and in transit to protect against unauthorised access and data breaches.

Vulnerability Management and Patch Management
	•	Requirement: The application and its underlying infrastructure must be regularly scanned for vulnerabilities, and a structured patch management process must be in place to address identified vulnerabilities promptly.

Incident Response and Logging
	•	Requirement: The application must have a documented incident response plan to address security incidents effectively, and logging mechanisms should be implemented to track security-related events.

Environment-Specific Security Policies
	•	Requirement: Security policies must be tailored for each environment (development, testing, staging, production) to ensure that appropriate security controls are applied based on the risk profile of that environment.

### Availability and reliability
System Uptime Requirement
	•	Availability Requirement: The application must maintain an uptime of 99.9% or higher during operational hours, This means that in a given month, the total downtime should not exceed approximately 43.2 minutes.

Scheduled Maintenance Windows
	•	Availability Requirement: Scheduled maintenance must occur outside of peak operational hours to minimise impact on users, such as midnight to 4 AM

Incident Response and Recovery Time
	•	Reliability Requirement: The application must have an established incident response plan that guarantees a maximum recovery time objective (RTO) of one hour in the event of a system failure.

Monitoring and Alerting Mechanisms
	•	Reliability Requirement: The application must implement comprehensive monitoring and alerting systems to detect failures and performance issues in real time.

Regular Performance Testing
	•	Reliability Requirement: The application must undergo regular performance and load testing to ensure it can handle expected user loads without failure. Testing should be performed at least quarterly

### Recoverability

Data Backup Frequency
	•	Requirement: The system must implement automated data backups at least every 24 hours.

Recovery Point Objective (RPO)
	•	Requirement: The system must have a defined Recovery Point Objective (RPO) of no more than 4 hours.

Recovery Time Objective (RTO)
	•	Requirement: The system must have a Recovery Time Objective (RTO) of no longer than 1 hour.

Disaster Recovery Plan Documentation
	•	Requirement: The organisation must maintain an up-to-date Disaster Recovery Plan (DRP) that is reviewed and tested at least annually.

Failover Mechanisms
	•	Requirement: The system must implement automated failover mechanisms to alternate resources or systems in the event of a failure.

### Business Continuity

Business Impact Analysis (BIA)
	•	Requirement: The organisation must conduct a Business Impact Analysis (BIA) at least annually to identify critical business functions and their dependencies.

Continuity of Operations Plan (COOP)
	•	Requirement: The organisation must develop and maintain a Continuity of Operations Plan (COOP) that outlines procedures for maintaining essential functions during a disaster.

Training and Awareness Programs
	•	Requirement: The organisation must implement training and awareness programs for all employees on business continuity procedures and roles in the event of a disaster.

Emergency Communication System
	•	Requirement: The organisation must establish a robust emergency communication system that allows for rapid dissemination of information to all employees during a disaster.

Regular Testing and Review of Plans
	•	Requirement: The organisation must conduct regular testing and review of its business continuity plans at least twice a year.

### Cost management

Budget Allocation and Tracking
	•	Requirement: The system must provide functionality for detailed budget allocation and tracking of all project expenses in real-time.

Cost Estimation Accuracy
	•	Requirement: The system must facilitate accurate cost estimation by utilising historical data and analytical tools.

Change Control Procedures
	•	Requirement: The system must implement change control procedures for managing project scope changes that impact costs.

Cost Performance Metrics
	•	Requirement: The system must provide tools for calculating and reporting cost performance metrics, such as Cost Performance Index (CPI) and Earned Value Management (EVM).

Forecasting and Reporting
	•	Requirement: The system must support forecasting capabilities to project future costs based on current spending trends and planned activities.

### System maintenance and support

Regular Updates: As new requirements are developed, the system will undergo periodic maintenance across its various repositories to ensure functionality and compatibility among the application’s components.

Monitoring: Utilising Azure Application Insights and Azure Monitor will enable real-time monitoring of the application. This will notify users based on predefined thresholds concerning various factors, such as website traffic.

Support: The system must provide a user-friendly support interface that allows end users to easily submit support requests and access assistance.

Maintenance: The system must have a defined regular maintenance schedule to perform updates, patches, and system optimizations.

Documentation: Comprehensive documentation will be created and maintained to offer clear instructions for developers working in external environments, as well as to address functionality issues.

## Software modelling

### Use Case and Sequential model
Access to the Home Page:

<img width="410" alt="Screenshot 2024-10-13 at 13 50 56" src="https://github.com/user-attachments/assets/cc417790-e8c6-41b4-a79c-ed5d4b959048">

Add New Account:

<img width="415" alt="Screenshot 2024-10-13 at 13 51 47" src="https://github.com/user-attachments/assets/a8b4ab00-4a22-4118-a0ed-59112a17b9e7">

Editing an Account’s Name:

<img width="415" alt="Screenshot 2024-10-13 at 13 52 07" src="https://github.com/user-attachments/assets/0b627c45-5403-4b3e-acdb-ef0186780057">


### Entity relationship diagram

<img width="400" alt="Screenshot 2024-10-14 at 14 26 17" src="https://github.com/user-attachments/assets/2e34a878-f89a-49d9-8857-e64a29981142">


### Data flow diagram

<img width="779" alt="Screenshot 2024-10-14 at 18 11 01" src="https://github.com/user-attachments/assets/5fb638cd-1a37-428e-9a5d-3490f781e67c">

## Software Quality Assurance (SQA) requirements

### Test plan
The testing plan aligns with the application’s development requirements, with the primary goal of ensuring quality and reliability across the newly designed features. The project employs two main testing approaches: Unit tests and Functional tests.

•	Unit Tests: These focus on testing the individual attributes within the Account class to verify their correctness and functionality.

•	Functional Tests: These tests evaluate the system’s various routes, ensuring that they return the appropriate status codes when executed as expected.

These tests run automatically during the backend workflow execution, ensuring the system can reliably retrieve, store, and update information under normal conditions.

Functional Tests

	1.	Test: test_get_accounts
	•	Purpose: To verify that the application can successfully return a list of accounts when the /accounts endpoint is accessed via a GET request.
	•	Description: This test sends a GET request to the /accounts endpoint and expects a response with a status code of 200, indicating that the request was successful and the resource is available.
	•	Validation: The test asserts that the response status code is 200.

	2.	Test: test_dummy_wrong_path
	•	Purpose: To ensure that accessing an invalid endpoint returns a 404 error.
	•	Description: This test attempts to access an undefined route /wrong_path. It uses the Flask test client to send a GET request to this invalid path and expects the application to respond with a 404 status code, indicating that the resource was not found.
	•	Validation: The test asserts that the response status code is 404.

	3.	Test: test_create_account
	•	Purpose: To validate that a new account can be created successfully through the /accounts endpoint using a POST request.
	•	Description: This test sends a POST request to the /accounts endpoint with a JSON payload containing the account details (name, currency, and country). It expects a successful response indicating that the account has been created.
	•	Validation: The test checks that the response status code is 200.

	4.	Test: test_account_balance_update
	•	Purpose: To confirm that the balance of an account can be updated correctly.
	•	Description: This test instantiates an Account object and assigns a value to its balance attribute. It checks whether the balance reflects the new value.
	•	Validation: The test asserts that the balance of the account is updated to 250.0.

	5.	Test: test_invalid_country
	•	Purpose: To ensure that the system properly validates the country field when creating a new account.
	•	Description: This test sends a POST request to the /accounts endpoint with a JSON payload that contains an invalid country (including numbers). It expects the system to respond with a status code of 400, indicating a bad request due to invalid input.
	•	Validation: The test checks that the response status code is 400 and that the response data includes a specific error message about the invalid country.

Unit Tests

	1.	Test: test_create_account
	•	Purpose: To verify that the Account model correctly initializes its fields when a new account is created.
	•	Description: This test creates a new instance of the Account class with specified attributes. It checks if the attributes (name, currency, country, account_number, balance, status) are correctly assigned upon instantiation.
	•	Validation: The test asserts that the name, currency, and country match the input values, that an account_number is generated, that the balance is initialized to 0.0, and that the status is set to ‘Active’.

	2.	Test: test_account_number_uniqueness
	•	Purpose: To ensure that account numbers are unique for different accounts.
	•	Description: This test creates two accounts with different names. It checks that their account numbers are not equal, thus verifying the uniqueness constraint for account numbers.
	•	Validation: The test asserts that account1.account_number is not equal to account2.account_number.

	3.	Test: test_status_value
	•	Purpose: To validate that the account status can only be one of the predefined valid states.
	•	Description: This test creates an Account object and checks that its status attribute is among the valid values (‘Active’, ‘Inactive’, ‘Closed’).
	•	Validation: The test asserts that the account’s status is one of the allowed values.

You can find the testing directory [here](https://github.com/guymazar/ie-bank-be-2024/tree/main/tests)

