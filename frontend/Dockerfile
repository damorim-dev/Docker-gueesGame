ARG NODE_VERSION=18
ARG NGINX_VERSION=1.27

# ---------- Etapa 1: obter o código original do jogo (git clone) ----------
FROM alpine:3.20 AS source
RUN apk add --no-cache git
ARG GAME_REPO=https://github.com/fams/guess_game.git
ARG GAME_REF=main
RUN git clone --depth 1 --branch "${GAME_REF}" "${GAME_REPO}" /src

# ---------- Etapa 2: build do React com Node ----------
FROM node:${NODE_VERSION}-alpine AS build

# URL do backend: gravada no bundle em tempo de build
ARG REACT_APP_BACKEND_URL=/api
ENV REACT_APP_BACKEND_URL=${REACT_APP_BACKEND_URL}
# Evita baixar o binário do Cypress (só usado em testes e-2-e)
ENV CYPRESS_INSTALL_BINARY=0

WORKDIR /build
COPY --from=source /src/frontend/ ./
RUN npm ci --no-audit --no-fund
RUN npm run build

# ---------- Etapa 3: NGINX (proxy reverso + arquivos estáticos) ----------
FROM nginx:${NGINX_VERSION}-alpine
RUN rm -f /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /build/build /usr/share/nginx/html
EXPOSE 80
