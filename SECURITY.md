# Security Policy

This security policy outlines best practices for handling data security, managing credentials, and reporting vulnerabilities in the **Power BI Sales Performance Dashboard** project.

## Reporting a Vulnerability

If you discover any security vulnerability in this repository, please do not open a public issue. Instead, report it by:
- Sending an email to the repository owner/maintainer (specify email or contact method).
- Providing details on the vulnerability, steps to reproduce, and potential impact.

We will acknowledge receipt of your report within 48 hours and provide a timeline for resolution.

## Power BI & Data Source Security

Power BI files (`.pbix`) and datasets often connect to enterprise data sources. To keep your deployment secure, please observe the following guidelines:

### 1. Hardcoded Credentials
- **Avoid storing credentials in queries:** Never hardcode usernames, passwords, or API keys directly in the Power Query (M) code.
- **Use Parameterized Connections:** Use Power BI parameters to configure server names and database names so connection details can be changed without editing queries.
- **Configure Credentials Separately:** When publishing to the Power BI Service, enter credentials securely via the dataset settings or using an On-Premises Data Gateway.

### 2. Handling the Sales Dataset (`Dataset.xlsx`)
- The `Dataset.xlsx` file included in this repository contains mock/sample sales data.
- **Do not replace this Excel file with real production/proprietary customer data** unless the repository is marked as private and meets your organization's data compliance standards (e.g., GDPR, HIPAA).
- If you use real data locally, ensure the file path is added to `.gitignore` or that the file is not committed.

### 3. File Security and Sharing
- A `.pbix` file contains a cached copy of the imported data. Anyone with access to the `.pbix` file can view all imported data and query structures.
- Do not email or distribute `.pbix` files containing sensitive data to unauthorized individuals. Use Power BI Service workspaces with Row-Level Security (RLS) to manage access instead.

## Safe Repository Configurations

To prevent accidental leaks, we recommend applying the following Git security configurations:

```bash
# Verify objects on transfer (helps protect against repository corruption/malicious commits)
git config --local transfer.fsckObjects true
git config --local fetch.fsckObjects true
git config --local receive.fsckObjects true

# Prevent pushing secrets using pre-commit hooks (like Gitleaks or git-secrets)
# Refer to the README.md for local environment setup instructions.
```
