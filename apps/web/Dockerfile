ARG NODE_VERSION=24.22.1

FROM node:${NODE_VERSION}-slim AS build

WORKDIR /repo

RUN npm install -g pnpm@11.25.0

# Copy dependency manifests
COPY .npmrc pnpm-lock.yaml pnpm-workspace.yaml ./

RUN pnpm fetch

# Copy project source
COPY . .
RUN pnpm install --offline --frozen-lockfile --filter web...
RUN pnpm --filter web build
RUN pnpm deploy --filter web --prod --legacy /out/web

RUN cp -a apps/web/.next /out/web/.next


FROM node:${NODE_VERSION}-slim AS runtime

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=5000
ENV HOSTNAME=0.0.0.0

RUN npm install -g pnpm@11.25.0

# Copy production application
COPY --from=build /out/web ./

# Ensure runtime user can access and write application files
RUN chown -R node:node /app

# Run as non-root user
USER node

EXPOSE 5000

# Start Next.js
CMD ["pnpm", "start", "--hostname", "0.0.0.0", "--port", "5000"]
