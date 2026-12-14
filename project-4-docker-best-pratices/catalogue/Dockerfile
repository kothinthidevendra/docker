FROM node:24.23.0-alpine3.24
WORKDIR /app
COPY package.json ./
COPY server.js ./
RUN npm install
EXPOSE 8080
ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
CMD ["node", "server.js"]

