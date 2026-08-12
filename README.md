 
# Flask App with MySQL Docker Setup

This is a simple Flask app that interacts with a MySQL database. The app allows users to submit messages, which are then stored in the database and displayed on the frontend.

## Prerequisites

Before you begin, make sure you have the following installed:

- Docker
- Git (optional, for cloning the repository)

## Setup

1. Clone this repository (if you haven't already):

   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Navigate to the project directory:

   ```bash
   cd your-repo-name
   ```

3. Configure your Amazon RDS MySQL settings in `docker-compose.yml`:

   ```yaml
   environment:
     MYSQL_HOST: <your-rds-endpoint>
     MYSQL_USER: <your-rds-username>
     MYSQL_PASSWORD: <your-rds-password>
     MYSQL_DB: devops
   ```

4. Optionally create a `.env` file with the same values if you prefer not to store them directly in `docker-compose.yml`.

## Usage

1. Start the Flask app using Docker Compose:

   ```bash
   docker-compose up --build
   ```

2. Access the app in your browser:

   - Frontend: http://localhost:5000

3. The app will connect to Amazon RDS and save submitted messages in the `devops` database.

## Cleaning Up

To stop and remove the Docker containers, use:

```bash
docker-compose down
```

## Notes

- Make sure to replace placeholders (e.g., `your_username`, `your_password`, `your_database`) with your actual MySQL configuration.

- This is a basic setup for demonstration purposes. In a production environment, you should follow best practices for security and performance.

- Be cautious when executing SQL queries directly. Validate and sanitize user inputs to prevent vulnerabilities like SQL injection.

- If you encounter issues, check Docker logs and error messages for troubleshooting.

```

