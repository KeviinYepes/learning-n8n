# Section 4: Optional - Google Cloud - Loading Workflows

This section covers the technical configuration needed to connect n8n with Google services using Google Cloud.

## Topics Covered

- Introduction.
- Key topics.
- Demonstration.
- Downloading and loading `.json` files.
- Creating a Google Cloud project.
- Initial configuration.
- Consent screen.
- Scopes for Google Sheets and Google Drive.
- Scopes for Gmail.
- Google Cloud quiz.

## Section Goal

The goal is to prepare Google Cloud so n8n can connect to services such as:

- Google Sheets.
- Google Drive.
- Gmail.

You also learn how to load workflows using `.json` files.

## n8n JSON Files

n8n allows you to export and import workflows as `.json` files.

This is useful for:

- Sharing workflows.
- Saving backups.
- Loading course exercises.
- Moving workflows between installations.

### Import a Workflow

General process:

1. Download the exercise `.json` file.
2. Open n8n.
3. Go to the import workflow option.
4. Select the `.json` file.
5. Review the loaded nodes.
6. Configure credentials if the workflow needs them.

### Export a Workflow

General process:

1. Open the workflow in n8n.
2. Use the export option.
3. Save the `.json` file.

## Google Cloud

Google Cloud is used to create a project and enable access to Google services from external applications such as n8n.

## Create a Project

General steps:

1. Go to Google Cloud Console.
2. Create a new project.
3. Assign a clear name.
4. Select the created project.
5. Configure the required APIs.

## OAuth Consent Screen

The OAuth consent screen defines how the application appears when it asks a Google account for permissions.

In this part, you configure data such as:

- Application name.
- Support email.
- User type.
- Developer contact information.

During practice or learning, the project is usually kept in testing mode.

## Scopes

Scopes are specific permissions that an application requests to access Google resources.

Examples:

- Read spreadsheets.
- Modify spreadsheets.
- Access Google Drive files.
- Send emails with Gmail.

It is a good practice to request only the scopes needed for the workflow.

## Scopes for Google Sheets and Google Drive

To work with Google Sheets from n8n, you may need to enable permissions related to:

- Reading sheets.
- Writing to sheets.
- Accessing Drive files if the spreadsheet is managed through Google Drive.

Related services:

- Google Sheets API.
- Google Drive API.

## Scopes for Gmail

To send emails from n8n using Gmail, you must configure Gmail-related permissions.

Use in the workflow:

- Send an email with the grouped result.
- Use an authorized account.
- Allow n8n to execute the send action.

Related service:

- Gmail API.

## OAuth Credentials

OAuth credentials connect n8n with Google securely.

Usually, you need:

- Client ID.
- Client Secret.
- n8n Redirect URI.

The Redirect URI must match the URL that n8n shows when creating the credential.

## Recommendations

- Use clear names for projects and credentials.
- Check that the required APIs are enabled.
- Copy the Redirect URI exactly.
- Keep credentials private.
- Do not share files that contain secrets.
- Test each credential before running the full workflow.

## Relation to the Section 3 Workflow

Section 3 uses Google Sheets and Gmail. For those nodes to work correctly, n8n needs Google Cloud permissions and OAuth credentials.

In summary:

```text
Google Cloud configures permissions
OAuth credentials authorize the connection
n8n uses those credentials in the nodes
```

## Summary

This section prepares the technical Google Cloud setup so n8n workflows can read and update spreadsheets, access files, and send emails from Gmail.
