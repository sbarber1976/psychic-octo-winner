# BJJ Training Records

This project is designed to help practitioners of Brazilian Jiu-Jitsu (BJJ) track their training sessions. It consists of a backend API and a frontend application that allows users to enter and view their training records.

## Project Structure

- **backend/**: Contains the server-side application.
  - **src/**: Source code for the backend.
    - **controllers/**: Contains the logic for handling requests related to training sessions.
    - **models/**: Defines the data structure for training sessions.
    - **routes/**: Sets up the API routes for session management.
    - **services/**: Contains business logic for managing training sessions.
  - **package.json**: Lists dependencies and scripts for the backend.
  - **tsconfig.json**: TypeScript configuration for the backend.

- **frontend/**: Contains the client-side application.
  - **src/**: Source code for the frontend.
    - **components/**: Contains React components for entering and displaying training sessions.
    - **types/**: Defines TypeScript interfaces for session data.
  - **package.json**: Lists dependencies and scripts for the frontend.
  - **tsconfig.json**: TypeScript configuration for the frontend.

- **db/**: Contains database migration and schema files.
  - **migrations/**: SQL scripts for database migrations.
  - **schema.sql**: Initial database schema definition.

- **.gitignore**: Specifies files and directories to be ignored by version control.

## Setup Instructions

1. **Clone the repository**:
   ```
   git clone <repository-url>
   cd bjj-training-records
   ```

2. **Backend Setup**:
   - Navigate to the backend directory:
     ```
     cd backend
     ```
   - Install dependencies:
     ```
     npm install
     ```
   - Run the backend server:
     ```
     npm start
     ```

3. **Frontend Setup**:
   - Navigate to the frontend directory:
     ```
     cd ../frontend
     ```
   - Install dependencies:
     ```
     npm install
     ```
   - Run the frontend application:
     ```
     npm start
     ```

## Usage

- Use the frontend application to enter new training sessions and view existing records.
- The backend API handles the data storage and retrieval for the training sessions.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request for any improvements or features you would like to add.