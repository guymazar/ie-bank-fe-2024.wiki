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

**Developments in Technology**: It is expected that there will be no significant disruptions in the technology stack utilized, which includes Node.js, Python, Flask, SQLAlchemy, and SQLite. Future technological updates must be compatible with the existing system to prevent delays or extensive code refactoring.

**Availability of Azure Services**: There will be consistent access to the necessary hardware (developer laptops, testing environments) and software (development tools, testing suites), which will be maintained throughout the project’s duration.
### Constraints
Standard Constraints: 
The resources will be deployed on Microsoft Azure, which requires compliance with Azure’s deployment schemas and best practices for cloud-native applications. GitHub Actions will be responsible for deploying to the Azure Cloud, adhering to a specific format.

Time Constraints & Budget Constraints: 
The project is scheduled for delivery by October 14th at 11:59 PM. Additionally, we are using the B1-tier on Azure which is approximately $7.59 per month. This tier provides 1 virtual CPU and 1 GiB of memory and is suitable for burstable workloads. Prices can vary slightly depending on the specific Azure region we choose.

Required Tools
The project utilizes various technologies, depending on the specific components of the application being developed.

	•	Backend: The backend is developed using Python, specifically the Flask framework, alongside a SQLAlchemy and SQLite database for persistent data storage.
	•	Frontend: The frontend is built with Vue.js, which is used to create the web pages served to users and manage requests to the backend.
	•	Infrastructure: Bicep technologies are employed to deploy the necessary resources to Azure.

In addition to these technologies, we use GitHub to store all the code developed for the application and GitHub Actions to automate resource creation and deployment to Azure. As previously mentioned, Azure will serve as the cloud platform hosting our resources.

## General System Description

### System Context
The IE Bank application is designed to operate as an interconnected system rather than a standalone entity, leveraging various resources from different sources. The architecture allows for interaction with multiple systems, including a SQLAlchemy and SQLite database and the Azure Cloud Platform for resource management.

Components:

	•	Frontend: Developed using Vue.js, this component facilitates user interaction with various services within the application.
	•	Backend: Built with Python, primarily utilizing Flask, the backend manages API calls initiated by the frontend and exposes various RESTful APIs to communicate with the database.
	•	Database: A SLQAlchemy and SQLite database serves as the persistent data storage solution.
	•	Azure Cloud Platform: This platform hosts our resources and provides valuable insights into their performance.
	•	GitHub: GitHub serves as a repository for all our code and enables automated deployment through workflows.
### Infrastructure Architecture design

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

## Non-functional requirements

### Security

### Availability and reliability

### Recoverability

### Business Continuity

### Cost management

### System maintenance and support

## Software modelling

### Use Case and Sequential model

### Entity relationship diagram

### Data flow diagram

## Software Quality Assurance (SQA) requirements

### Test plan
The testing plan aligns with the application’s development requirements, with the primary goal of ensuring quality and reliability across the newly designed features. The project employs two main testing approaches: Unit tests and Functional tests.

•	Unit Tests: These focus on testing the individual attributes within the Account class to verify their correctness and functionality.

•	Functional Tests: These tests evaluate the system’s various routes, ensuring that they return the appropriate status codes when executed as expected.

These tests run automatically during the backend workflow execution, ensuring the system can reliably retrieve, store, and update information under normal conditions.
