FROM node:18.19.1-bullseye-slim

ENV path /var/lib/jenkins/workspace/front-3tier/frontend/

WORKDIR /app

ADD $path/threetier-frontend-1.0.0.tgz .

EXPOSE 3000

CMD ["npm","start"]
