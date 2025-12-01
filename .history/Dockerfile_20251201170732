FROM node:18-slim AS build
WORKDIR /app

# Copiar archivos de dependencias primero para aprovechar cache de Docker
COPY package*.json ./

# Usar npm ci si existe package-lock.json, si no cae back a npm install
RUN if [ -f package-lock.json ]; then npm ci --silent; else npm install --silent; fi

# Copiar el resto del código y construir
COPY public ./public
COPY src ./src
RUN npm run build

FROM node:18-slim
WORKDIR /app
RUN npm install -g serve@14.1.2
COPY --from=build /app/build ./build
EXPOSE 80
CMD ["serve", "-s", "build", "-l", "80"]
