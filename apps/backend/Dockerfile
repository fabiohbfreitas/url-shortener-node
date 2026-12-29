FROM node:24-bookworm-slim AS base
WORKDIR /app
RUN corepack enable

FROM base AS deps
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY apps/backend/package.json ./apps/backend/package.json
RUN pnpm install --frozen-lockfile --filter @url-shortener/backend...

FROM deps AS build
COPY apps/backend/tsconfig.json ./apps/backend/tsconfig.json
COPY apps/backend/src ./apps/backend/src
RUN pnpm --filter @url-shortener/backend build && pnpm --filter @url-shortener/backend deploy --prod /prod/backend

FROM gcr.io/distroless/nodejs24-debian12 AS runtime
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /prod/backend/package.json ./
COPY --from=build /prod/backend/node_modules ./node_modules
COPY --from=build /prod/backend/dist ./dist
EXPOSE 3000
CMD ["dist/server.js"]
