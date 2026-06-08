#docker run -d -p 80:80 --name spring-server -v %cd$:/app eclipse-temurin:17-jdk java -jar 
#/app/demo.jar

FROM eclipse-temurin:17-jdk

WORKDIR /app

COPY demo.jar .

EXPOSE 8080

CMD ["java", "-jar", "demo.jar"]