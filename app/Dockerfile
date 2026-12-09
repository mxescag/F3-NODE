FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --omit=dev
# TODO: copiar server.js al directorio de trabajo
# TODO: copiar public al directorio public de la imagen
ENV PORT=3000
EXPOSE 3000
CMD ["npm", "start"]