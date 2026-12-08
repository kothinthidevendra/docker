FROM node:24
WORKDIR /app
COPY package.json /app
COPY server.js /app
RUN npm install
EXPOSE 8080
RUN mvn clean package
RUN mv target/shipping.jar shipping.jar
CMD ["java", "-jar", "shipping.jar"]