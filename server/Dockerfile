# Jitsi Meet API on Coolify (port 3000; JWT_SECRET and DB_* come from Coolify).
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev --no-audit --no-fund
COPY . .
ENV NODE_ENV=production PORT=3000
EXPOSE 3000
USER node
CMD ["node", "app.js"]
