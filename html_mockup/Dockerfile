FROM node:lts-alpine
LABEL authors="Willian Sanchez"
WORKDIR /app

RUN npm install -g live-server
COPY . .

RUN chown -R node:node /app


# Not root user for security
USER node
# Expose the port that live-server will run on
EXPOSE 8080

CMD ["live-server", "--host=0.0.0", "--port=8080", "--no-browser", "--watch=./app"]