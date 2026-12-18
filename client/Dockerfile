# Jitsi Meet web app on Coolify: Vite build (VITE_API_URL from .env.production) served by nginx on port 80.
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci --no-audit --no-fund
COPY . .
RUN npm run build

FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
# Coolify waits for this before it sends traffic to a new release, and keeps the old one if it never passes.
HEALTHCHECK --interval=5m --timeout=10s --start-period=30s --start-interval=3s \
  CMD wget -q --spider http://127.0.0.1/ || exit 1
