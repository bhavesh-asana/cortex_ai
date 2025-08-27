# Cortex AI - Employee Information System

## Project Overview
Cortex AI is a Django-based application for storing and managing employee information, including personal details, education, experience, and current work data (department, employee ID, manager).

## GenAI Chatbot Frontend
Instead of static forms, the frontend features a GenAI chatbot that interactively collects employee data, providing a modern and user-friendly experience.

## Features
- Employee profile management: Create, update, and view comprehensive employee records including personal details, contact information, and profile photo.
- Education tracking: Add multiple education entries per employee, including degree, institution, year, and specialization.
- Experience tracking: Record previous job roles, companies, durations, and responsibilities for each employee.
- Department and manager assignment: Assign employees to departments and managers, with easy lookup and reporting.
- RESTful API for integration: Expose secure endpoints for CRUD operations, enabling integration with other systems or frontend clients.
- GenAI chatbot for data entry: Conversational interface for collecting employee data, validating inputs, and guiding users through the process interactively.
- Search and filter: Quickly search and filter employees by name, department, manager, or other attributes.
- Admin dashboard: Manage employee records, departments, and managers with Django admin.
- Secure authentication: User login and permissions for data protection.
- Audit and history: Track changes to employee records for compliance and review.

## Setup Instructions
1. Clone the repository
2. Install dependencies:
   ```sh
   pip install -r requirements.txt
   ```
3. Create a `.env` file and set your Django secret key:
   ```
   DJANGO_SECRET_KEY=your-secret-key
   ```
4. Run migrations:
   ```sh
   python manage.py migrate
   ```
5. Start the development server:
   ```sh
   python manage.py runserver
   ```