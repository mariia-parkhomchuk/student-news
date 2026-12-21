# Stage 1: Build the application using Maven and JDK 27.
FROM maven:3.10-eclipse-temurin-27 AS build

WORKDIR /app

# Copy the Maven descriptor first to cache dependencies.
COPY pom.xml .
RUN mvn -B -q dependency:go-offline

# Copy source code and build the executable JAR.
COPY src ./src
RUN mvn -B -q clean package -DskipTests

# Stage 2: Run the application using a smaller JRE image.
FROM eclipse-temurin:27-jre-alpine

WORKDIR /app

# Create a non-root user and a writable directory for uploaded avatars.
RUN addgroup -S -g 10001 app \
    && adduser -S -u 10001 -G app app \
    && mkdir -p /data/avatars \
    && chown -R app:app /data/avatars

COPY --from=build /app/target/avatar-service.jar /app/avatar-service.jar

USER 10001:10001

EXPOSE 8090

ENTRYPOINT ["java", "-jar", "/app/avatar-service.jar"]