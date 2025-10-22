#Etapa 1: Constricción de los recursos
FROM node:20 AS build

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

#Etapa 2: Construccón de la imagen
From nginx:alpine

COPY --from=build /app/dist /user/share/nginx/html

EXPOSE 80

# nginx -g dameon off; funciona para levantar el nginx
CMD ["nginx", "-g", "daemon off;"]  