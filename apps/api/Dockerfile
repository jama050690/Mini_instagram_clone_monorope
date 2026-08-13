FROM node:22-bookworm-slim AS builder
WORKDIR /app

COPY . .
RUN npm ci
RUN npm run prisma:generate -w apps/api
RUN npm run build -w apps/api
RUN npm prune --omit=dev

FROM node:22-bookworm-slim AS runtime
WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder /app/node_modules node_modules
COPY --from=builder /app/apps/api/dist apps/api/dist
COPY --from=builder /app/apps/api/package.json apps/api/package.json
COPY --from=builder /app/apps/api/prisma apps/api/prisma

EXPOSE 3101
CMD ["node", "apps/api/dist/src/main"]
