FROM node:20-alpine AS build
WORKDIR /app
RUN apk add --no-cache openssl
COPY package*.json ./
RUN npm ci || npm install
COPY . .
# Compile the seed (and the product types it imports) to plain JS so the runtime image needs no dev dependencies.
RUN npm run build \
 && npx tsc prisma/seed.ts --outDir seed-dist --rootDir . --module commonjs --target ES2021 \
      --esModuleInterop --skipLibCheck

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
# Commit SHA passed by CD (build-args), reported by /api/health so the smoke test knows the new version is live.
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
RUN apk add --no-cache openssl
COPY package*.json ./
RUN npm ci --omit=dev || npm install --omit=dev
COPY prisma ./prisma
RUN npx prisma generate
COPY --from=build /app/dist ./dist
COPY --from=build /app/seed-dist ./seed-dist
EXPOSE 4000
# Migrations run on every start: migrate deploy only applies new migrations.
# The seed upserts by product id (no duplicates) but resets stock and prices,
# so production sets RUN_SEED=false to skip it.
ENV RUN_SEED=true
CMD ["sh", "-c", "npx prisma migrate deploy && if [ \"$RUN_SEED\" != false ]; then node seed-dist/prisma/seed.js; fi && node dist/main"]
