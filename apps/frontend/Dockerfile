FROM oven/bun:1.2 AS builder

WORKDIR /app

# Copy monorepo files
COPY package.json bun.lock turbo.json ./

# Copy apps
COPY apps ./apps

# Install dependencies
RUN bun install

# Build backend FIRST
WORKDIR /app/apps/backend
RUN bun run build

# Build frontend
WORKDIR /app/apps/frontend
RUN bun run build


FROM nginx:alpine

COPY --from=builder /app/apps/frontend/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

