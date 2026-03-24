
UNIVERSITY LAB EQUIPMENT TRACKER

Overview
The University Lab Equipment Tracker is a lightweight, console-based Java application designed to solve the common problem of inefficient, paper-based inventory management in university laboratories. It allows lab assistants to seamlessly track hardware, testing components, and tools borrowed by students in real-time.

By replacing manual logs with a relational database, this system ensures accountability, prevents equipment loss, and maintains an accurate history of all lab assets.

Features
- Live Inventory Viewing: Instantly query the database to see all currently available equipment.
- Secure Checkout System: Assign equipment to specific students using a transactional database operation (ensuring data integrity).
- Automated Returns: Return equipment to the lab, automatically updating its status and logging the return timestamp.
- Audit Logging: Maintains a complete, timestamped history of who borrowed what and when.

Tech Stack
- Language: Java (JDK 17 or higher)
- Database: MySQL 8.0 or higher
- Database Connectivity: JDBC (MySQL Connector/J)
- Environment: Visual Studio Code (Console Application)

Prerequisites
Before running this project, ensure you have the following installed:
1. Java Development Kit (JDK)
2. MySQL Server & MySQL Workbench
3. VS Code with the Extension Pack for Java

Setup & Installation

1. Database Configuration
- Open MySQL Workbench and connect to your local server.
- Open the provided init.sql file in a new query tab.
- Execute the script to automatically generate the LabTracker database, the required tables (Equipment, Students, Borrow_Log), and insert sample data.

2. Project Configuration
- Clone or download this repository and open the folder in VS Code.
- Ensure you have the mysql-connector-j jar file inside a folder named lib in the root directory.
- In VS Code, navigate to Java Projects (in the bottom-left explorer), expand Referenced Libraries, and click the + icon to add the jar file from your lib folder.
- Open DatabaseConnection.java and update the USER and PASSWORD variables to match your local MySQL credentials.

3. Running the Application
- Open LabTracker.java in VS Code and execute the main method. The application will connect to the database and launch the interactive console menu.

How It Works (Database Transactions)
This project utilizes SQL Transactions during the checkout and return processes. This ensures that updating an item's status (e.g., from Available to Borrowed) and inserting the event into the audit log occur simultaneously. If either operation fails, the entire transaction is rolled back, preventing data corruption.
