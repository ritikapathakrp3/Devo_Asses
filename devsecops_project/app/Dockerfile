# Stage 1 - Build
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

# Stage 2 - Runtime (distroless)
FROM gcr.io/distroless/nodejs18-debian11
WORKDIR /app
COPY --from=builder /app .
# Distroless images require an explicit user; 'nonroot' is used in this demo image
USER nonroot
EXPOSE 3000
CMD ["server.js"]
