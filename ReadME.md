# Odoo Project-Based Helpdesk System

This project demonstrates a simple Helpdesk Ticket Management System built with **Odoo 17 Community Edition**.  
It allows users to create, assign, and track support tickets using the **Project Management** module.

---

## Overview

- **Platform:** Odoo 17 (Community)
- **Database:** PostgreSQL 15
- **Environment:** Windows 10 + Docker Desktop (WSL2)
- **Access:** http://localhost:8069

---

## Setup Summary

1. Installed PostgreSQL and Odoo containers via Docker.
2. Created a database named `helpdesk_db`.
3. Installed **Project Management** and **Discuss** modules.
4. Created a project named **IT Helpdesk** with workflow stages:

5. Added three users:
- **Admin** – System Manager  
- **Ahmed** – Support Agent  
- **User1** – Client / Ticket Creator

---

## Workflow

- Users submit support tickets as **tasks** within the IT Helpdesk project.  
- Agents manage and update ticket statuses using the Kanban board.  
- Progress and communication are logged in each task.  
- Reports are available under:
