FROM node:24.23.0
WORKDIR /app
EXPOSE 8080
COPY package.json ./
COPY *.js ./
RUN npm install
CMD ["node", "server.js"] 