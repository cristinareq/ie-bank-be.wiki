# ### # 1.0 Introduction Product Description: 

We developped new features and deployed the web application into an User Acceptance Testing environment (UAT) so that the company’s IT department can test the application before releasing it to production.

We upgraded the software to add new functionalities:
1.	The web application shows a home page when they enter to the root URL of the current web site.
2.	The web application allows the user to add a new field into bank accounts data: country. The users are able to submit the account country when they are creating a new account

In addition to this, we addressed the technical debt that there was on the project:
1.	Write Unit tests and Functional tests for the backend api code.
2.	Set GitHub flow as the branch-based workflow strategy
3.	Use Azure Application Insights to enable monitoring of the application
4.	Deploy the User Acceptance Testing (UAT) environment. This environment mimics the Production Environment and is used to test the application before releasing to production.

With this software project, the IT department will be able to test the application before releasing to production, the users will be able to access the accounts page via a home page, and add, edit or delete accounts from the bank accounts page. They will also be able to add information about the country the bank account is from, and the currency.


# 2.0 Team Members 
Cristina Requena: helping IT department develop a more advanced version of their software.
# 3.0 Assumptions, Constraints, Schedule and Design 
## 3.1 Assumptions 
Assumptions relevant to the success of our project include:
•	Availability of the required hardware and software platforms, including modern web servers and database systems.
•	Steady technological advancements to support our software's functionality.
•	Access to qualified personnel for software development.
•	Availability of necessary equipment for development and testing.
## 3.2 Constraints 
The project operates under certain constraints that influence its design and development:
•	Adherence to industry standards, including web development standards and database management systems.
•	A predefined project schedule with milestones.
•	A budget allocation for the project's development and maintenance.
•	Mandatory use of version control systems and integrated development environments.
•	Strict compliance with security protocols to safeguard sensitive data.
•	Adherence to relevant policy and regulatory frameworks, particularly data protection and privacy laws.

Schedule:

•	The project schedule is divided into phases: Requirements Analysis, System Design, Implementation, Testing, Deployment, and Maintenance.
•	Key milestones include the completion of the initial software design, successful testing, and the final deployment.
# 4.0 General System Description
The IE BANK CORP is divided into three main repositories:
IE BACKEND: The backend serves as the core engine responsible for handling data processing, logic, and communication with the frontend and database components. It encompasses various files and components, each playing a vital role in ensuring the functionality and reliability of our system.
IE FRONTEND: The frontend is the user-facing part of our bank account management system. It's responsible for presenting data to users and facilitating interactions with the system.
IE INFRASTRUCTURE: The infrastructure component is responsible for provisioning and managing the underlying resources and services required to run our bank account management system.
## 4.1 System Context
The IE BANK system operates within its own context and is not a component of a larger software package. Each of the three main repositories (IE BACKEND, IE FRONTEND, and IE INFRASTRUCTURE) collaborates to provide a comprehensive banking system for users.
## 4.2 System Environments and Modes
Development Environments:
•	Local Development Environment: Used by individual developers for coding, testing, and debugging on their local machines.
•	Development Environment: Azure serves as the host for the Development Environment, allowing integration and testing of code enhancements.
User Acceptance Testing (UAT) Environment:
•	UAT Environment: A dedicated environment for quality assurance and acceptance testing. It plays a critical role in ensuring that code enhancements are rigorously validated before being merged into the main branch.
Production Environment:
•	The Production Environment is the live environment where the application is accessed by end-users, providing full-scale banking services.
System Modes:
•	Various system modes include recovery, standby, outage, and debug. These modes facilitate system operation and maintenance.
## 4.3 User Characteristics
Our banking system caters to a diverse set of users, and their characteristics have a significant effect on the specific requirements of the software. Key factors include:
•	Input Display and User Interface: The system must offer user-friendly interfaces for users to interact with.
•	Operator Control Requirements: Administrators and support personnel require access to specific controls and functionalities.
•	User Operations and Practices: User behaviors, such as account creation, currency selection, and account deletion, influence system design.
## 4.4 Operational Scenarios
Operational scenarios describe how the system may be used in various modes without detailing the specific design. Examples of operational scenarios include normal operation, disaster mode, and recovery procedures.
## 4.5 Standards, Procedures, and Processes Used in this Project
The project adheres to a set of standards, procedures, and processes to ensure efficient development and deployment including:
•	GitHub Workflow: A defined GitHub Actions workflow for both frontend and backend repositories, automating tasks such as building, testing, and deployment.
•	Testing Standards: Testing procedures and standards to maintain software quality.
•	Branching Strategy: An organized branching strategy to develop new functionalities and enhancements.
•	API Interface Standards: Well-documented API interfaces for seamless communication between frontend and backend components
•	Azure Resource Management: Leveraging Azure Resource Manager templates (Bicep) to define and provision infrastructure.
•	Continuous Integration/Continuous Deployment (CI/CD): GitHub Actions streamline code deployment. 
•	Version Control: Utilizing Git and GitHub for effective version control.
•	Security and Compliance Standards: Implementation of security and compliance standards for data protection and regulatory requirements.
These elements collectively ensure the successful development, deployment, and maintenance of the IE BANK CORP system.
# 5.0 Functional Requirements 
In this section, we outline the functional requirements of our web application. Each requirement is uniquely identified for traceability and is described in general terms.
## # 5.1 Home Page Display 
•	The web application must display a home page when users enter the website.
## 5.2 Add name, currency and country fields to Bank Account Information
•	The web application must allow and obligate users to insert the name, currency and country when creating a new bank account.
## 5.3	View Bank Account Details 
•	Description: Users should be able to view the details of their bank accounts, including the account name, country, account number, account balance, account currency and account status.
## 5.4	 Edit Bank Account Information 
•	Users must be able to modify account details, including the name and country fields.
## 5.5 Delete Bank Account 
•	Users will be able to delete their accounts.
## 5.6 User Account Creation 
The system must allow users to create accounts by providing their name, selecting their preferred currency (euros or dollars), and country.

# 6. Interface Requirements 
## 6.1 User Interfaces
### 6.1.1 Home Page Interface :
The welcome page serves as the primary interface for users, offering them a direct connection to the accounts and the skull pages.
### 6.1.2 Account Creation Interface: 
•	When users create a new bank account, they interact with an easy to use interface that allows you to setup an account by entering 3 values including name, currency (€ or $), and country.
### 6.1.3 Account Details Viewing Interface: 
Users can review their bank account details including: account name, country, account number, account balance, account currency and account status.
### 6.1.4 Account Editing Interface: 
Users interact with this interface to edit bank account information, including the name and country fields. 
### 6.1.5 Account Deletion Interface: 
This interface allows users to delete their bank account with one security measure being the system prompting them to confirm the deletion.
## 6.2 Hardware Interfaces
### 6.2.1 Database: 
The software communicates with a database system that uses database connectors and query mechanisms to Create, Read, Update, and Delete account data in the database.
## 6.3 Software Interfaces
### 6.3.1 Backend API Interaction: 
The frontend communicates with the backend through RESTful API endpoints to execute actions like account creation, modification, and deletion. Specifically, the frontend sends HTTP requests to specific API endpoints, including data in JSON format, and receives responses for processing. 

# 7.0 Non-Functional / Operational Requirements
In this section, we outline the non-functional and operational requirements that are essential for the system's security, availability, reliability, recoverability, business continuity, maintenance, and support. These requirements encompass aspects related to performance, capacity, scalability, technical reviews, audits, and walk-through.
## 7.1 Security, Availability, Reliability, Recoverability, and Business Continuity

Security: We emphasize the necessity for robust authentication and authorization mechanisms, data encryption, and protection against common web vulnerabilities.
Availability: The goal is to maintain a high level of availability, with minimized downtime for maintenance or updates, along with failover mechanisms and disaster recovery plans.
Reliability: We stress the importance of meeting high-performance metrics, scalability, and load balancing strategies to ensure system reliability.
Recoverability and Business Continuity: The focus here is on the regular backup and recovery of data and configurations, immediate alerting, escalation procedures, and disaster recovery plans.

## 7.2 Maintenance and Support

The system maintenance and support includes user assistance, monitoring, version control, documentation, and service level agreements (SLAs) with cloud services.

## 7.3 Performance, Capacity, and Scalability

We define requirements for system performance, capacity, and scalability. These include specifications related to concurrency handling, responsiveness and page load times, and API response times.The user must be able to navigate between the pages easily; create, update and delete their accounts easily; and have everything be saved fast and safely. There will be no limit in the number of accounts that can be created or for the number of concurrent user requests for scalability purposes.
8.4 Technical Reviews, Audits, and Walk-Through
A structured approach to technical reviews and audits is crucial for maintaining software quality:
•	Review Meetings Schedule: Define a schedule for review meetings and specify the types of reviews conducted at each stage of development.
•	Review Descriptions: Document the purpose and scope of each review, including code reviews, design reviews, and architecture reviews.
•	Pass/Fail Criteria: Clearly define the criteria for determining the success or failure of each review, ensuring that identified issues are addressed appropriately.

## 7.4 Technical Reviews, Audits, and Walk-Through

The final part of this section highlights the need for a structured approach to technical reviews and audits. We Will have weekly and monthly review meetings with review descriptions to ensure that any issue is identified and adressed systematically.
# 8.0 Software Modeling 
## 8.1 Use Case and Sequential model 
Use Case Model
Within the system, we define various use cases that represent the interactions between users and the IE Bank application. These use cases outline the functional aspects of the system, illustrating user actions and corresponding system responses. Here are the main use cases:
### Use Case 1: User Account Creation Actor: 
User Description: Enables users to create a new bank account. Preconditions: User is not logged in. Postconditions: User successfully creates a new bank account.
-	Use Case 1: Name Selection: Permits users to input their account name during the account creation process. Preconditions: User is in the account creation process. Postconditions: User's selected name is saved.
-	Use Case 2: Currency Selection: Allows users to select their preferred currency during the account creation process. Preconditions: User is in the account creation process. Postconditions: User's selected currency is saved.
-	Use Case 3: Country Selection: Permits users to choose their country during the account creation process. Preconditions: User is in the account creation process. Postconditions: User's selected country is saved.
### Use Case 2: Account Deletion Actor: 
User Description: Allows users to initiate the account deletion process. Preconditions: User is logged in. Postconditions: User's account is marked for deletion.
### Use Case 3: Editing Account Information Actor: 
User Description: Enables users to edit their account name. Preconditions: User is logged in. Postconditions: User's account information is updated.

### Sequential Model for User Account Creation:
1.	User navigates to the IE Bank website.
2.	User clicks on the "Create Account" button.
3.	The system presents a registration form with fields for the user's name, currency selection, and country selection.
4.	User enters their name, selects their preferred currency (euros or dollars), chooses their country, and submits the registration form.
5.	The system validates the provided information, creates a new user account, and sends a confirmation message to the user.
6.	User receives a notification that their account is successfully created.

### Sequential Model for User Account Deletion:
1.	User logs in to the IE Bank website.
2.	User navigates to their account and selects the option to delete their account.
3.	The system marks the user's account for deletion, sends a confirmation message to the user, and notifies the user that their account is marked for deletion.

### Sequential Model for Editing User Account Information:
1.	User logs in to the IE Bank website.
2.	User navigates to their account and selects the option to edit their account information.
3.	The system presents a form with a field for changing the account name.
4.	User enters the new account name, submits the form.
5.	The system validates the provided information, updates the account name, and sends a confirmation message to the user.
6.	User receives a notification that their account information has been updated.

## 8.2 Class model 
The Account class is the most important class we will be using in this project.
Account Class Attributes:
•	name: User-provided name.
•	account_number: System-generated account number.
•	balance: Default balance (initially 0).
•	currency: User-selectable currency.
•	country: User-selectable country.
•	status: Account status managed by the system.
•	created_at: Date and time of account creation.
Methods:
•	get_accounts(): Retrieves a list of all accounts.
•	get_account(id): Retrieves a specific account by ID.
•	update_account(id): Updates the user's name.
•	delete_account(id): Deletes a specific account by ID.
# 9. SQA Requirements 
In this section, we dive into the SQA requirements, encompassing essential aspects such as quality planning, test planning, documentation, and the delivery process.
## 9.1. Quality Plan
Quality Plan:
1.	Introduction and Objectives:
	Overview, purpose, and quality objectives.
2.	Testing Approach and Tools:
	Test strategies and testing tools.
3.	Change Control and Configuration Management:
	Managing scope changes and version tracking.
4.	Release Control and Defect Tracking:
	Criteria for releases and issue resolution.
5.	Usability, Performance, and Security Testing:
	Evaluating user-friendliness, efficiency, and security.
6.	Documentation Plan and Delivery:
	Documentation types, schedule, and software delivery.
7.	Maintenance, Compliance, and Conclusion:
	Post-release support, compliance with standards, and a summary of key points.
## 9.2. Test Plan
The Test Plan is a comprehensive approach to ensure the quality, functionality, and reliability of the bank account management system. We define the various testing phases, including:
•	Unit Testing: To verify individual component correctness.
•	Functional Testing: To validate that the software meets specified requirements.
•	Integration Testing: To assess interactions between different system components.
•	User Acceptance Testing (UAT): To validate real-world usage scenarios by business analysts and users. We also provide insight into the test environments where testing will be conducted:
•	Development Environment: For local development.
•	Staging Environment: For integration testing.
•	User Acceptance Testing (UAT) Environment: To mimic the production environment for UAT.
## 9.3. SDLC: Software Development Lifecycle
We adopt a structured Software Development Lifecycle (SDLC) to ensure efficient and high-quality software development. Central to our SDLC is the Git Feature Workflow, enhancing code quality, collaboration, and release management.

## 9.4 Test Plan
In the process of developing and deploying the IE Bank application, a comprehensive set of tests has been designed to ensure its functionality, reliability, and security. We categorize our testing approach into two key areas: Unit Tests and Functional Tests.
## 9.5 Unit Tests:
1.	Create Account: This test validates the correct creation of an account, ensuring the accuracy of data input and generating unique account numbers.
Functional Tests:
2.	Dummy Wrong Path: This test examines the application's response to a non-existent page request and verifies proper handling.
3.	Create Account: Ensures that account creation requests are processed accurately, with valid responses.
4.	Get Account: Evaluates the application's ability to retrieve specific account pages and provides valid responses.
5.	Update Account: This test verifies the application's ability to update account information, ensuring a successful response.
6.	Delete Account: Examines the application's handling of account deletion requests and ensures valid responses.
Collectively, these tests validate the core functionalities of the IE Bank application, ensuring an efficient operation, seamless user experience, and data integrity and security.

