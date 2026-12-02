ARG NODE_VERSION=24.22.1
ARG BUN_VERSION=1.3.14

# stage 1: install dependencies

FROM node:${NODE_VERSION}-slim AS build

WORKDIR /repo

RUN npm install -g pnpm@11.25.0

COPY .npmrc pnpm-lock.yaml pnpm-workspace.yaml ./
RUN pnpm fetch --prod

COPY . .

RUN pnpm install --offline --frozen-lockfile --prod --filter api...
RUN pnpm deploy --filter api --prod --legacy /out/api

# stage 2: runtime

FROM oven/bun:${BUN_VERSION}

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=5030

COPY --from=build --chown=bun:bun /out/api /app

USER bun
EXPOSE 5030

CMD ["bun", "run", "src/index.ts"]