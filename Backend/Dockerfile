FROM maven:3.8.4-openjdk-17

WORKDIR /app

COPY pom.xml .

RUN mvn dependency:go-offline

COPY . .

RUN mvn package -DskipTests

FROM eclipse-temurin:17

COPY --from=0 /app/target/*.jar app.jar

EXPOSE 7004

CMD ["java", "-jar", "app.jar"]