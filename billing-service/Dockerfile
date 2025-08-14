# Build stage
FROM maven:3.9.9-eclipse-temurin-21 AS builder
WORKDIR /app

COPY pom.xml .

# Pre-download dependencies to speed up later builds
RUN mvn dependency:go-offline -B

# Copy source code after dependencies are cached
COPY src ./src

# Build the application (runs tests too by default)
RUN mvn clean package

# Runtime stage
FROM openjdk:21-jdk as runner
WORKDIR /app

# Copy the jar file built in the previous stage
COPY --from=builder ./app/target/billing-service-0.0.1-SNAPSHOT.jar ./app.jar

EXPOSE 4001
EXPOSE 9001
# Run the application
ENTRYPOINT ["java", "-jar", "app.jar"]
