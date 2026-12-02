ARG PYTHON_VERSION=3.12

# ---------- Etapa 1: obter o código original do jogo (git clone) ----------
FROM alpine:3.20 AS source
RUN apk add --no-cache git
ARG GAME_REPO=https://github.com/fams/guess_game.git
ARG GAME_REF=main
RUN git clone --depth 1 --branch "${GAME_REF}" "${GAME_REPO}" /src

# ---------- Etapa 2: imagem final do backend ----------
FROM python:${PYTHON_VERSION}-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

# Configuração do banco (Postgres), conforme start-backend.sh do jogo.
# Os valores são sobrescritos pelo docker-compose.yml.
ENV FLASK_APP=run.py \
    FLASK_DB_TYPE=postgres \
    FLASK_DB_HOST=db \
    FLASK_DB_PORT=5432 \
    FLASK_DB_USER=postgres \
    FLASK_DB_NAME=postgres \
    FLASK_DB_PASSWORD=secretpass

WORKDIR /srv

# Dependências do jogo (+ gunicorn, instalado aqui para não alterar o requirements.txt)
COPY --from=source /src/requirements.txt .
RUN pip install -r requirements.txt gunicorn

# Código do jogo, sem modificações
COPY --from=source /src/guess ./guess
COPY --from=source /src/repository ./repository
COPY --from=source /src/run.py .

RUN useradd --create-home appuser
USER appuser

EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--access-logfile", "-", "run:app"]
