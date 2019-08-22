### Project Management Flow

Use Case 
- Logged in user creates a new project, uploads 1 CSV file
- User navigates to the Projects page [no project is present]
- User creates new project [name: TestProject, description: TestDescription]

Logic
Project Creation:
 - { name, description } object is sent to the server through the /projects api
 - an UUID is assigned to the project and a new row is stored in the Projects Database & Table
 - a new Database file is created with the {uuid}.db 
 - for the new database the necessary tables are created: sources, columns, meta

