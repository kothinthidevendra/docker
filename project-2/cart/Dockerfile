FROM node:24.23.0
WORKDIR /app
COPY package*.json /app/
COPY server.js /app/
RUN npm install
EXPOSE 8080
# ENV REDIS_HOST="redis" \
#     CATALOGUE_HOST="catalogue" \
#     CATALOGUE_PORT="8080"
CMD ["node", "server.js"]
