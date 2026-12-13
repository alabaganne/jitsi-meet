# Jitsi Meet API on Coolify (port 3000; JWT_SECRET and DB_* come from Coolify).
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev --no-audit --no-fund
COPY . .
ENV NODE_ENV=production PORT=3000
EXPOSE 3000
USER node
# Coolify waits for this before it sends traffic to a new release, and keeps the old one if it never passes.
HEALTHCHECK --interval=1h --timeout=10s --start-period=30s --start-interval=3s \
  CMD ["node", "-e", "fetch('http://127.0.0.1:3000/').then(r => process.exit(r.ok ? 0 : 1), () => process.exit(1))"]
CMD ["node", "app.js"]
