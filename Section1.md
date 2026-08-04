# What Is n8n?

**n8n** is pronounced **n-eight-n**.

n8n is a workflow automation platform that allows you to connect different applications, services, and systems so they can work together automatically.

## Main Features

- It is a workflow automation platform.
- It is **low-code / no-code**, but it can also be extended with code.
- It allows you to connect **APIs**, databases, and **SaaS** tools (*Software as a Service*).
- It can run **on-premise** or in the cloud.
- It is **open source**, which means its code is publicly available.

## What Does SaaS Mean?

A **SaaS** tool is software that you use over the internet, usually through a browser, without having to install or maintain it on your own computer.

Examples of SaaS tools:

- Google Workspace
- Notion
- Slack
- Canva
- Shopify
- n8n Cloud

## What Is n8n Used For?

n8n is used to create automations between tools. For example:

- Automatically save form data into a spreadsheet.
- Send a Slack notification when a new email arrives.
- Connect an API with a database.
- Create automated processes for sales, marketing, support, or administrative tasks.

## n8n Use Cases

n8n can be used in many areas because it allows you to connect applications and automate repetitive processes.

### Administrative Task Automation

- Send automatic emails when a form is completed.
- Create reminders or tasks in tools like Trello, Notion, Asana, or Google Calendar.
- Save email attachments to Google Drive, Dropbox, or OneDrive.
- Generate automatic reports and send them by email or Slack.

### Sales and CRM

- Register new leads from a web form into a CRM.
- Send automatic follow-up messages to new leads.
- Notify the sales team when a new opportunity arrives.
- Sync contacts between tools like HubSpot, Airtable, Google Sheets, or databases.

### Marketing

- Automatically publish content on social media.
- Save campaign responses into a spreadsheet.
- Send personalized emails based on user behavior.
- Connect forms, landing pages, newsletters, and analytics tools.

### Customer Support

- Automatically create tickets when a support email arrives.
- Send alerts to Slack or Discord when a customer reports an issue.
- Classify requests based on keywords.
- Automatically answer frequently asked questions using AI integrations.

### API Integration

- Get data from an external API.
- Send information from one application to another.
- Transform data before saving it into a database.
- Create workflows that connect systems that do not have a direct integration.

### Databases and Data Handling

- Read, insert, or update database records.
- Move data between Google Sheets, Airtable, PostgreSQL, MySQL, or other tools.
- Clean, transform, and organize information automatically.
- Create scheduled backups or data synchronizations.

### AI Automations

- Summarize emails, documents, or messages.
- Classify messages based on intent or priority.
- Generate automatic responses.
- Analyze data and create reports with the help of AI models.

### DevOps and Monitoring

- Send alerts when a service fails.
- Run scheduled tasks.
- Monitor APIs, servers, or applications.
- Create notification workflows for errors, logs, or deployments.

## Simple Example of an n8n Workflow

A basic workflow could look like this:

1. A user fills out a form.
2. n8n receives the information.
3. n8n saves the data into Google Sheets.
4. n8n sends a notification to Slack.
5. n8n sends a confirmation email to the user.

This type of workflow avoids doing the process manually and reduces errors.

## How to Run n8n Locally from the Terminal

To run n8n locally, you can use **npm** or **npx**. This option is useful for practicing, learning, and testing automations on your computer.

### Requirements

- Install **Node.js**.
- Install **npm**, which usually comes included with Node.js.
- Use a terminal such as **PowerShell**, **CMD**, or the VS Code terminal.

### Quick Option with npx

With `npx`, you can run n8n without installing it globally:

```powershell
npx n8n
```

Then open your browser at:

```text
http://localhost:5678
```

### Installing n8n with npm

You can also install n8n globally:

```powershell
npm install n8n -g
```

Then start it with:

```powershell
n8n start
```

And open it in your browser at:

```text
http://localhost:5678
```

### Important Notes

- While the terminal is running n8n, the service is active.
- If you close the terminal or press `Ctrl + C`, n8n stops.
- This method is good for local practice.
- For more stable projects or production environments, Docker is usually a better option.

## How to Install and Run n8n with Docker

Docker allows you to run n8n inside a container. This helps keep the installation cleaner, isolated, and easier to move between computers or servers.

### Requirements

- Install **Docker Desktop**.
- Open Docker Desktop before running the commands.
- Use a terminal such as PowerShell, CMD, or the VS Code terminal.

### Create a Volume to Store Data

This volume keeps workflows, credentials, and settings even if the container stops:

```powershell
docker volume create n8n_data
```

### Run n8n with Docker

```powershell
docker run -it --rm `
  --name n8n `
  -p 5678:5678 `
  -v n8n_data:/home/node/.n8n `
  docker.n8n.io/n8nio/n8n
```

Then open your browser at:

```text
http://localhost:5678
```

### What Does This Command Mean?

- `docker run`: creates and runs a container.
- `--name n8n`: gives the container the name `n8n`.
- `-p 5678:5678`: connects your local port `5678` to n8n's internal port.
- `-v n8n_data:/home/node/.n8n`: stores n8n data in a Docker volume.
- `docker.n8n.io/n8nio/n8n`: is the official n8n Docker image.

### Important Notes About Docker

- If you press `Ctrl + C`, the container stops.
- The `--rm` parameter removes the container when it stops, but the data stays saved in the `n8n_data` volume.
- To start n8n again, run the `docker run` command again.
- Docker is a recommended option for self-hosting because it keeps n8n in an isolated environment.

In summary, **n8n helps save time by automating repetitive tasks and connecting tools that would normally work separately**.
