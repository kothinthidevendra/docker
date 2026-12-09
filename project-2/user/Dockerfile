FROM node:24.23.0
WORKDIR /app
COPY package.json /app
COPY server.js /app
RUN npm install
EXPOSE 8080
# ENV REDIS_URL="redis://redis:6379" \
#     MONGO_URL="mongodb://mongodb:27017/users"
CMD ["node", "server.js"]