FROM node:22-alpine

WORKDIR /app

COPY docker/backend/app/package.json docker/backend/app/package-lock.json ./
RUN npm ci --omit=dev

COPY docker/backend/app/ ./
RUN mkdir -p /app/uploads

EXPOSE 5000

CMD ["npm", "start"]
