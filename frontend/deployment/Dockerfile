# ==========================================
# ЕТАП 1: Збірка фронтенду (Builder Stage)
# ==========================================
FROM node:20-alpine AS builder

WORKDIR /app

# Файли залежностей копіюємо окремо, щоб кешувати шар з npm ci
COPY package*.json ./
RUN npm ci

# Копіюємо решту файлів фронтенду та запускаємо збірку
COPY . .
RUN npm run build

# ==========================================
# ЕТАП 2: Фінальний образ із веб-сервером Nginx
# ==========================================
FROM nginx:alpine

# Vite у цьому проекті збирає файли в папку build (див. vite.config.ts)
COPY --from=builder /app/build /usr/share/nginx/html

# Порт для веб-трафіку
EXPOSE 80

# Запускаємо Nginx на передньому плані
CMD ["nginx", "-g", "daemon off;"]
