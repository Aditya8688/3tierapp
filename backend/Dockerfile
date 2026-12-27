FROM eclipse-temurin:21.0.13.1_2-jre-alpine-3.24

ENV path /var/lib/jenkins/workspace/back-3tier/backend/target

WORKDIR /app

COPY /target/backend-1.0.0.jar app.jar

CMD ["java","-jar","app.jar"]
