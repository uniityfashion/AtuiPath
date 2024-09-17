# txhyperautomate-uipath

## Overview

This TxHyperAutomate-Utilities Library project provides reusable activities and methods to streamline key automation tasks such as database connectivity, email notifications, file handling, report generation, and integration with Azure and Jira for defect management. The library can be easily integrated into various UiPath workflows to enhance automation efficiency.

## Features

1. **Database Connectivity**  
   - Methods to connect to SQL databases and retrieve data.
   - Supports execution of SQL queries and fetching results in a structured format.

2. **Email Automation**  
   - Send automated emails with attachments (e.g., reports, files).
   - Configurable email content, recipients, and attachment handling.

3. **File Operations**  
   - Read and write data to Excel and JSON files.
   - Support for structured data handling, creating reports, and maintaining data logs.

4. **HTML Report Generation**  
   - Automatically generate detailed HTML reports.
   - Customizable report templates for various use cases (e.g., test reports, defect summaries).

5. **Azure and Jira Integration**  
   - Methods to connect to Azure DevOps and Jira for defect tracking and management.
   - Capabilities to log defects, update statuses, and fetch defect-related data.

## Prerequisites

- UiPath Studio (2021 or later)
- Database: SQL Server (or compatible DBMS)
- Email Client (Outlook, SMTP, etc.)
- Excel Application installed
- Access to Azure DevOps and Jira accounts

## Installation

1. Clone the repository from GitHub:  

2. Open the project in UiPath Studio.

3. Ensure all necessary packages are installed and updated from the **Manage Packages** section in UiPath Studio.


## Usage

### Database Operations
- Use the `ConnectToDatabase` activity to establish a connection to the database.
- Execute SQL queries using the `ExecuteQuery` activity to retrieve or manipulate data.

### Email Automation
- Use the `SendEmailWithAttachment` activity to send automated emails with dynamic content and reports attached.

### Excel & JSON File Operations
- For reading from or writing data to Excel, utilize the `ReadFromExcel` and `WriteToExcel` activities.
- Similarly, the `ReadFromJson` and `WriteToJson` activities handle JSON file operations.

### HTML Report Generation
- Call the `GenerateHtmlReport` activity to create customized HTML reports for different use cases.

### Azure and Jira Integration
- Utilize the `ConnectToAzure` and `ConnectToJira` activities to automate defect logging and updates.

## Configuration

- **Database Connection**: Update the connection string in the config file or directly in the workflow for your SQL Server instance.
- **Email Settings**: Configure the SMTP settings or Outlook parameters for email automation.
- **Azure/Jira Credentials**: Store your Azure DevOps and Jira credentials securely and configure the API endpoints.

## Contributing

Feel free to submit issues, fork the repository, and make pull requests. For significant changes, please open a discussion first.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

This structure will give you a clear, concise README to guide other users or developers who want to work with your UiPath library project. Let me know if you need any adjustments!

