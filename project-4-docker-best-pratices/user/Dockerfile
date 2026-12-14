FROM node:24
WORKDIR /app
COPY package*.json ./
COPY server.js ./
RUN npm install
EXPOSE 8080
ENV REDIS_URL="redis://redis:6379"
ENV MONGO_URL="mongodb://mongodb:27017/users"
CMD ["node", "server.js"]