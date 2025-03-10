## **Deployment**
- Run locally using:
```bash
mvn spring-boot:run
```
- Dockerize the service:
```dockerfile
FROM openjdk:17
COPY target/user-service.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```
- Deploy on cloud (AWS, GCP, or Azure).