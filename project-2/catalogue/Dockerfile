FROM node:24.23.0
WORKDIR /app
COPY package.json /app
COPY server.js /app
RUN npm install
ENV MONGO_URL=mongodb://mongodb:27017/catalogue
EXPOSE 8080
CMD ["node", "server.js"]