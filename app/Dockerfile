FROM node:24-slim AS deps
WORKDIR /app
COPY app/package.json app/package-lock.json ./
RUN npm ci

FROM node:24-slim AS builder
ARG VERSION
ENV NEXT_PUBLIC_APP_VERSION=$VERSION
WORKDIR /app
COPY app ./
COPY --from=deps /app/node_modules ./node_modules
RUN npm run build

FROM node:24-slim AS runner
WORKDIR /app
ENV HOSTNAME=0.0.0.0
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
