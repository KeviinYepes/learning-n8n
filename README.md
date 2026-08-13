# n8n Course

Personal notes from the n8n course, organized by section.

## Current Progress

- [Section 1: Introduction](./Section1.md)
- [Section 2: n8n Fundamentals and Installation](./Section2.md)
- [Section 3: Introduction to n8n - My First Workflow](./Section3.md)
- [Section 4: Optional - Google Cloud - Loading Workflows](./Section4.md)

## Progress Summary

So far, the course has covered:

- What n8n is and what it is used for.
- Different ways to use n8n: web, local installation, and Docker.
- The main n8n interface.
- Creating a first automation workflow.
- Using nodes such as Google Sheets, HTTP Request, Edit Fields, Filter, Aggregate, and Gmail.
- Loading `.json` workflow files.
- Basic Google Cloud setup to connect Google services with n8n.

## Workflow Practiced

The practical workflow gets information from Google Sheets, filters incomplete records, requests external data through HTTP, transforms the information, updates the spreadsheet, groups the results, and sends an email with Gmail.

```text
Schedule Trigger
  -> Google Sheets
  -> Filter
  -> HTTP Request
  -> Edit Fields
  -> Google Sheets Update
  -> Aggregate
  -> Gmail
```

## Purpose of These Notes

These README files work as a quick study guide to review concepts, commands, configurations, and the purpose of each course section without needing to rewatch every lesson.
