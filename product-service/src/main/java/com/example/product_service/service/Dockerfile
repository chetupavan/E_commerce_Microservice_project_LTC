FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 5002   # change for each service

ENTRYPOINT ["java","-jar","app.jar"]
