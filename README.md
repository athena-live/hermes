# Hermes CRM

Hermes is a fast, lightweight CRM for managing customers, conversations, deals, and follow-ups. This README captures the current product spec and MVP scope.

## Purpose

Build a CRM (Customer Relationship Management) system to store customers, track interactions, manage deals, and automate follow-ups.

## Core Objects (Data Models)

### User
- id
- name
- email (login)
- role (admin, agent)
- status (active/inactive)

### Customer (Contact / Account)
- id
- name
- email
- phone
- company
- tags
- source (website, referral, import, manual)
- owner (user)
- created_at / updated_at

### Lead
- id
- customer_id
- status (new, contacted, qualified, lost, won)
- pipeline_stage
- score (optional)
- owner
- created_at

### Deal (Opportunity)
- id
- customer_id
- title
- value
- stage (pipeline)
- probability
- expected_close_date
- owner
- status (open/won/lost)

### Activity (Interaction)
- id
- type (call, email, meeting, note)
- customer_id
- deal_id (optional)
- content
- created_by
- created_at

### Task (Follow-Up)
- id
- title
- related_to (customer/deal)
- due_date
- priority
- status (open/done)
- assigned_to

## Core Features (MVP)

### Contact Management
- Create / edit / delete customers
- Search & filter
- Tagging
- Assign owner

### Lead Management
- Convert lead → customer
- Status tracking
- Basic pipeline view (list or kanban)

### Deal Pipeline
- Visual pipeline (stages)
- Drag-and-drop stage changes
- Deal value tracking

### Activity Logging
- Notes
- Calls (manual log)
- Emails (manual or synced later)
- Timeline per customer

### Tasks & Reminders
- Follow-ups
- Due dates
- Assigned users
- Basic notifications

## Permissions & Roles

### Admin
- Manage users
- View all data
- Configure pipelines

### Agent
- Manage own customers
- View assigned deals
- Log activities

## Basic UI Screens
- Login
- Dashboard (KPIs: leads, deals, tasks)
- Customers list
- Customer detail (timeline view)
- Deals pipeline
- Tasks list
- Settings (users, pipelines)

## Non-Functional Requirements
- Secure authentication
- Role-based access
- Fast search
- Audit timestamps
- Export (CSV)

## Optional v1.1 Enhancements
- Email integration
- Web forms → leads
- AI follow-up suggestions
- Analytics (conversion rates)
- API access

## Tech-Agnostic Architecture (Simple)
- Backend: REST API
- Database: relational (customers ↔ deals ↔ activities)
- Frontend: web app
- Auth: email/password
