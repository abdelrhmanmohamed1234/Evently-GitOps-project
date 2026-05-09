FROM oven/bun:1.2 AS builder

WORKDIR /app

# Copy root workspace files
COPY package.json bun.lock turbo.json ./

# Copy applications
COPY apps ./apps

# Install dependencies
RUN bun install

# Move to backend
WORKDIR /app/apps/backend

# Build backend
RUN bun run build


FROM node:22-alpine

WORKDIR /app

COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/apps/backend/dist ./dist
COPY --from=builder /app/apps/backend/package.json ./package.json

EXPOSE 3000

CMD ["node", "./dist/src/index.js"]


