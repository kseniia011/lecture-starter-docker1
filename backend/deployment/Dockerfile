# ==========================================
# ЕТАП 1: Збірка бекенду (TypeScript -> JavaScript)
# ==========================================
FROM node:20-alpine AS builder

# Робоча директорія всередині контейнера
WORKDIR /app

# Файли залежностей копіюємо окремо, щоб кешувати шар з npm ci
COPY package*.json ./
RUN npm ci

# Копіюємо решту файлів бекенду та компілюємо проект у папку build
COPY . .
RUN npm run build

# ==========================================
# ЕТАП 2: Фінальний образ для запуску
# ==========================================
FROM node:20-alpine

WORKDIR /app
ENV NODE_ENV=production

# Встановлюємо лише production-залежності
COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

# Переносимо скомпільований код з першого етапу
COPY --from=builder /app/build ./build

# Запускаємо від непривілейованого користувача
USER node

# Порт бекенд-сервера (HTTP_PORT за замовчуванням)
EXPOSE 4001

CMD ["node", "build/index.js"]
