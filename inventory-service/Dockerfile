FROM eclipse-temurin:17-jre
EXPOSE 8082
ADD target/*.jar app.jar
ENTRYPOINT ["java","-jar","/app.jar"]