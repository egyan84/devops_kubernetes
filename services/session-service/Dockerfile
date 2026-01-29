FROM eclipse-temurin:8-jre-alpine
COPY target/*.jar app.jar
COPY wait-for-it.sh /wait-for-it.sh
RUN chmod +x /wait-for-it.sh
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
