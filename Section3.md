# Section 3: Introduction to n8n - My First Workflow

In this section, you build the first complete workflow using n8n.

## Topics Covered

- Introduction.
- Demonstration.
- Key topics.
- General overview of the user interface.
- Workflow interface.
- Google Sheets node.
- HTTP Request node.
- Edit Fields node.
- Updating Google Sheets.
- Filter node.
- Gmail node.
- Aggregate node.
- JSON file with the final exercise.
- Introduction quiz for the first workflow.

## Workflow Goal

The workflow automates a process using Pokemon data:

1. Read IDs from a Google Sheets spreadsheet.
2. Filter Pokemon that still have incomplete information.
3. Request external information using an HTTP API.
4. Extract and organize the important fields.
5. Update the spreadsheet.
6. Group the results.
7. Send an email with the final result.

## General Workflow Structure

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

## Nodes Used

### Schedule Trigger

Starts the workflow on a schedule.

It is used when you want an automation to run at a specific interval, for example:

- Every hour.
- Every day.
- Once a week.
- On a specific date and time.

The exercise also shows a **Click** node, which is useful for running the workflow manually during testing.

### Google Sheets

The Google Sheets node lets you read information from a spreadsheet.

In this workflow, it is used to get the Pokemon IDs.

Main uses:

- Read rows.
- Get existing data.
- Use that data as input for the next nodes.

### Filter

The Filter node allows only the items that match a condition to continue.

In this exercise, it is used to select only Pokemon records with incomplete data.

Example logic:

```text
If the record does not have all required fields,
then continue to the next node.
```

This avoids requesting or updating data that is already complete.

### HTTP Request

The HTTP Request node lets you connect to external APIs.

In this workflow, it is used to fetch Pokemon information from an API.

Important concepts:

- **GET**: method used to request information.
- **URL**: endpoint address.
- **JSON response**: common API response format.

Conceptual example:

```text
https://pokeapi.co/api/v2/pokemon/{id}
```

### Edit Fields

The Edit Fields node is used to edit, add, rename, or transform fields.

In the workflow, it extracts the important Pokemon information and prepares it to be saved.

It can be used to:

- Create new fields.
- Rename properties.
- Select only certain pieces of data.
- Prepare the structure expected by Google Sheets.

### Google Sheets Update

This node updates the spreadsheet with the information obtained from the API.

In the exercise, it completes the missing information for each Pokemon.

Main uses:

- Find an existing row.
- Update specific fields.
- Keep the spreadsheet synchronized with external data.

### Aggregate

The Aggregate node lets you combine or group items.

In this workflow, it is used before sending the email, so the processed information becomes one grouped result.

This is useful because the Gmail node should send one consolidated summary instead of one separate email per record.

### Gmail

The Gmail node lets n8n send emails.

In the workflow, it sends a final email with the grouped information.

Main uses:

- Send reports.
- Notify results.
- Confirm that an automation has finished.

## Step-by-Step Workflow

### 1. Start the Workflow

The workflow starts with a scheduled or manual trigger.

### 2. Read Data from Google Sheets

n8n gets the list of Pokemon IDs from a spreadsheet.

### 3. Filter Incomplete Data

The Filter node checks which records need to be updated.

### 4. Request the API

The HTTP Request node asks for the information of each Pokemon.

### 5. Transform the Data

Edit Fields selects and organizes the required fields.

### 6. Update Google Sheets

The spreadsheet is updated with the new information.

### 7. Group Results

Aggregate combines the processed results.

### 8. Send Email

Gmail sends an email with the final summary.

## Main Lessons

- A workflow can combine several tools into one automation.
- Data moves from node to node.
- It is important to filter before making external requests.
- APIs usually return information in JSON format.
- Before saving or sending data, it is useful to transform it.
- Aggregate helps when you want to produce one final result.

## Summary

This section shows the first real n8n workflow: read data, filter it, request an API, transform information, update a spreadsheet, and send an automatic email.
