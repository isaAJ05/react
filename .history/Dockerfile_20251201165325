FROM node:18-slim AS build
WORKDIR /app
COPY package.json package.json
COPY public ./public
COPY src ./src
RUN node -v && npm -v && npm install --production=false && npm run build

FROM node:18-slim
WORKDIR /app
RUN npm install -g serve@14.1.2
COPY --from=build /app/build ./build
EXPOSE 80
CMD ["serve", "-s", "build", "-l", "80"]
