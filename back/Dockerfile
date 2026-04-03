# Etapa 1: Build
FROM node:20-alpine AS builder

WORKDIR /app

# Instalar dependencias
COPY package*.json ./
RUN npm install

# Copiar el resto del código y compilar TypeScript
COPY tsconfig.json ./
COPY src/ ./src/
RUN npm run build

# Etapa 2: Producción
FROM node:20-alpine

WORKDIR /app

# Copiar solo el build y el package.json
COPY --from=builder /app/dist ./dist
COPY package*.json ./

# Instalar solo las dependencias de producción
RUN npm install --production

# Exponer el puerto
EXPOSE 3000

# Variable de entorno por defecto
ENV PORT=3000

# Comando para ejecutar la app
CMD ["node", "dist/index.js"]
