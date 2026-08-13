# Section 2: n8n Fundamentals and Installation

This section explains the basic concepts of n8n and the main options for getting started.

## Topics Covered

- Section introduction.
- Key topics.
- What n8n is.
- Using n8n on the web.
- Local installation for technical users.
- Docker installation for technical users.
- Recommendation for following the course.

## What Is n8n?

n8n is a workflow automation platform. It allows you to connect applications, APIs, databases, and services to create automated processes.

An n8n workflow is usually made of:

- A trigger.
- One or more nodes that process information.
- Connections between nodes.
- Data that moves from one step to another.

## Ways to Use n8n

### n8n on the Web

The web option lets you use n8n from the browser without installing it locally.

Advantages:

- It is faster to start.
- It does not require Docker or Node.js setup.
- It is comfortable for practice.
- It lets you focus on learning the tool.

### Local n8n

The local option lets you run n8n directly on your computer.

Common command:

```powershell
npx n8n
```

Then open:

```text
http://localhost:5678
```

This option is useful for learning, testing nodes, and creating workflows without depending on an external environment.

### n8n with Docker

Docker lets you run n8n inside a container. This is a cleaner option and closer to a real deployment environment.

Base command:

```powershell
docker volume create n8n_data

docker run -it --rm `
  --name n8n `
  -p 5678:5678 `
  -v n8n_data:/home/node/.n8n `
  docker.n8n.io/n8nio/n8n
```

Then open:

```text
http://localhost:5678
```

## Important Concepts

### Workflow

A workflow is a complete automation. It represents a sequence of steps that n8n runs to complete a task.

Example:

```text
Receive data -> Process data -> Save data -> Send notification
```

### Node

A node is a specific action inside a workflow.

Examples:

- Read a Google Sheets spreadsheet.
- Make an HTTP request.
- Filter records.
- Send an email.
- Transform fields.

### Trigger

A trigger is the node that starts the workflow.

Examples:

- Manual execution.
- Scheduled execution.
- Webhook.
- New record in an app.

### Credentials

Credentials allow n8n to securely connect to external services such as Google Sheets, Gmail, Slack, or private APIs.

## Course Recommendation

To follow the course with less friction, it is convenient to start with the web option or a simple local installation. Docker is excellent for practicing a more technical setup, but it can add extra steps if the main goal is to learn nodes and automation logic.

## Summary

In this section, you learned what n8n is, how it can be executed, and the minimum concepts needed to start building automations.
