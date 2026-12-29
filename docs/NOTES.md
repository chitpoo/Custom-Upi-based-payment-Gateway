# Notes

- The gateway is a Spring Boot 3.2 app on Java 17 that serves the API and dashboard on port 8080.
- Start MySQL with docker compose up -d; the container is named upi-mysql.
- Stop the Docker database with docker compose down; data stays in the mysql_data volume.
- The database is called paymentgateway and is created automatically on first run.
- Database credentials are set in src/main/resources/application.properties.
