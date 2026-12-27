FROM node:18.19.1-bullseye-slim

WORKDIR /app

ADD threetier-frontend-1.0.0.tgz .

WORKDIR /app/package

RUN npm install

EXPOSE 3000

CMD ["npm","start"]
