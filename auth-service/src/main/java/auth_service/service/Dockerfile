FROM eclipse-temurin:17-jdk-alpine

WORKDIR /app

COPY target/*.jar app.jar

EXPOSE 5001   # change for each service

ENTRYPOINT ["java","-jar","app.jar"]
