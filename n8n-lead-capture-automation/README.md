# Automated Lead Capture & Qualification System

## Overview

An end-to-end lead management automation built with n8n that automatically receives, validates, cleans, classifies, stores, and responds to website/contact-form leads.

The workflow is designed to reduce manual lead-processing work and handle both valid and invalid submissions automatically.

## Note

Note: The workflow JSON is not included in this repository because the automation uses connected credentials and environment-specific configuration.

## Problem

Manually processing website leads can involve repetitive tasks such as:

- Checking whether submitted information is valid
- Cleaning contact information
- Categorizing enquiries
- Checking for duplicate leads
- Updating existing records
- Sending acknowledgement emails
- Handling invalid submissions

This automation handles these steps automatically.

## Solution

The system receives lead information through an n8n Webhook and processes it through a series of validation, transformation, classification, database, and notification steps.

### Workflow

```text
Webhook
   ↓
Validation
   ↓
Data Transformation
   ↓
Interest Classification
   ↓
Duplicate Detection
   ↓
Create / Update Lead
   ↓
Email Notification
```

Invalid submissions are routed to a separate invalid-lead handling path.

Other or unrecognized interests are handled through a separate fallback path.

## Features

- Webhook-based lead capture
- Name, email, and phone validation
- Input cleaning and normalization
- Lowercase and whitespace normalization for email addresses
- Interest-based classification
- Support for:
  - AI Automation
  - Web Development
  - Data Analytics
  - Other
- Duplicate lead detection
- Existing lead update instead of creating unnecessary duplicates
- Preservation of the original `created_at` timestamp when updating a lead
- Separate handling for Other enquiries
- Invalid lead logging
- Automated Gmail acknowledgement emails
- Retry configuration for Google Sheets operations
- Production webhook support

## Tech Stack

- n8n
- Webhooks
- Google Sheets
- Gmail
- OAuth
- JSON
- n8n Expressions

## Validation & Edge Cases

The workflow was tested against multiple real-world scenarios, including:

- Invalid email addresses
- Invalid phone numbers
- Empty or whitespace-only names
- Missing required fields
- Missing or empty interest
- Unknown interest values
- Duplicate email addresses
- Uppercase email addresses
- Leading/trailing whitespace in email addresses
- Existing lead updates
- Preservation of `created_at` during updates
- Duplicate invalid submissions
- Rapid duplicate production requests

The workflow successfully prevented duplicate records during rapid repeated submissions.

## Example Input

```json
{
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "phone": "9876543210",
  "company": "ABC Technologies",
  "interest": "AI Automation"
}
```

## Project Outcome

Built a reusable lead-processing automation that reduces manual data entry and handling by automatically validating, classifying, storing, updating, and responding to incoming leads.

The project also demonstrates practical use of webhooks, API-style data handling, conditional logic, expressions, Google Sheets integration, OAuth authentication, and automated email communication.
