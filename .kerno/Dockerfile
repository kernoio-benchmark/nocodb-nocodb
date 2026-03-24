# Multi-stage Dockerfile for NocoDB
# Stage 1: Builder
FROM node:22.12.0-bookworm-slim AS builder

# Install system dependencies required for building native modules
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    python3 \
    make \
    g++ \
    git \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Install pnpm globally
RUN npm install -g pnpm@9

# Set working directory
WORKDIR /app

# Copy package files for dependency installation
COPY package.json pnpm-lock.yaml .npmrc ./
COPY pnpm-workspace.yaml* ./

# Copy all packages directory to get all package.json files
COPY packages ./packages
COPY tests ./tests

# Install dependencies using frozen lockfile
RUN pnpm install --frozen-lockfile

# Copy remaining source code
COPY . .

# Run bootstrap to build all packages
RUN pnpm run bootstrap

# Stage 2: Production
FROM node:22.12.0-bookworm-slim AS production

# Install curl for healthchecks and runtime dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    curl \
    ca-certificates && \
    rm -rf /var/lib/apt/lists/*

# Install pnpm globally
RUN npm install -g pnpm@9

# Create non-root user
RUN groupadd -r nocodb && useradd -r -g nocodb -m -d /home/nocodb nocodb

# Set working directory
WORKDIR /app

# Copy built artifacts and node_modules from builder
COPY --chown=nocodb:nocodb --from=builder /app/package.json /app/pnpm-lock.yaml /app/.npmrc ./
COPY --chown=nocodb:nocodb --from=builder /app/pnpm-workspace.yaml* ./
COPY --chown=nocodb:nocodb --from=builder /app/packages ./packages
COPY --chown=nocodb:nocodb --from=builder /app/node_modules ./node_modules

# Switch to non-root user
USER nocodb

# Expose default port (adjust based on application configuration)
EXPOSE 8080

# Set environment to production
ENV NODE_ENV=production

# Start the backend application
CMD ["pnpm", "run", "start:backend"]
