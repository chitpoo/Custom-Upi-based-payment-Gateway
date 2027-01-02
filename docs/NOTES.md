# Notes

- The gateway is a Spring Boot 3.2 app on Java 17 that serves the API and dashboard on port 8080.
- Start MySQL with docker compose up -d; the container is named upi-mysql.
- Stop the Docker database with docker compose down; data stays in the mysql_data volume.
- The database is called paymentgateway and is created automatically on first run.
- Database credentials are set in src/main/resources/application.properties.
- Set META_API_KEY before running; the key needs access to the muse-spark-1.3 model.
- Run the app with mvn spring-boot:run and open http://localhost:8080.
- The dashboard is plain HTML, CSS and JS in src/main/resources/static, with no build step.
- Each order gets a unique 1-99 paise add-on, so the amount itself identifies the order.
- Money is stored as BigDecimal with scale 2, never as floating point.
- Unpaid orders expire after 5 minutes and free their amount for reuse.
- ExpiryService is the scheduler that marks unpaid orders EXPIRED.
- QrService generates the UPI QR code PNG with ZXing.
