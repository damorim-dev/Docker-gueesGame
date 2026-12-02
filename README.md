# Guess Game com Docker Compose

Neste trabalho coloquei o jogo de adivinhação
([fams/guess_game](https://github.com/fams/guess_game)) para rodar em contêineres com Docker Compose.
Não mexi no código do jogo: o build do Docker baixa o código direto do GitHub e só cuida da
infraestrutura.

## Como rodar

1. Instale o Docker (com Docker Compose) e deixe a porta 80 livre.
2. Na pasta do projeto, execute:

   ```bash
   docker compose up -d --build
   ```
3. Abra no navegador:

   ### **http://localhost**

O primeiro build demora alguns minutos, porque baixa as imagens e o código do jogo.
Não precisa criar nenhum arquivo de configuração.

Para parar: `docker compose down` (os dados do banco são mantidos).

## O que tem no projeto

```
├── docker-compose.yml        # liga todos os serviços
├── backend/Dockerfile        # monta o contêiner do backend (Flask)
├── frontend/Dockerfile       # monta o frontend (React) servido pelo NGINX
├── frontend/nginx.conf       # configuração do NGINX
└── .env.example              # versões das imagens (opcional)
```

## Como o sistema funciona

```
Navegador → NGINX → backend 1 ┐
                    backend 2 ├→ Banco de dados (Postgres) → volume
                    backend 3 ┘
```

O navegador conversa só com o NGINX. Ele entrega a tela do jogo e repassa os pedidos de dados
para um dos três backends. Os backends guardam e consultam tudo no Postgres.

## Decisões de design

**Por que esses serviços?** Cada peça faz uma coisa só: o NGINX recebe os acessos, o backend
cuida das regras do jogo e o Postgres guarda os dados. Separar assim facilita testar, trocar e
atualizar cada parte sem afetar as outras.

**Por que o NGINX na frente de tudo?** Ele é a "porta de entrada" do sistema. O usuário
acessa um único endereço, sem precisar saber quantos backends existem nem onde estão. Isso
também protege o sistema, porque os backends e o banco não ficam expostos diretamente.

**Por que balancear a carga, e por que round robin?** Com um só backend, se ele cair ou ficar
sobrecarregado, o jogo para. Com três cópias iguais, o trabalho é dividido e o sistema continua
funcionando se uma delas falhar. Para dividir, usei o **round robin**, que funciona como
distribuir cartas: o 1º pedido vai para o backend 1, o 2º para o backend 2, o 3º para o backend 3,
e o 4º volta para o backend 1, e assim por diante. Escolhi porque é simples de entender e de
manter, e é justo quando todas as cópias são iguais e os pedidos do jogo são parecidos e rápidos.
Existem estratégias mais elaboradas, como enviar sempre para o backend menos ocupado, mas para
este jogo elas trariam complexidade sem ganho real. Se um backend sair do ar, o NGINX deixa
de enviar pedidos para ele e usa os outros.

**Por que um volume para o banco?** Um contêiner é descartável: se ele for apagado ou
recriado, tudo que estava dentro some. O volume é um espaço de armazenamento separado, ligado
ao banco, então os dados sobrevivem a reinícios e atualizações do contêiner.

**Por que duas redes?** Para isolar. Uma rede liga o NGINX aos backends e outra liga os
backends ao banco. Assim o NGINX nunca fala com o banco, e o banco não aparece para fora do
Docker: só os backends conseguem acessá-lo.

**E se algum contêiner falhar?** Todos estão configurados para reiniciar sozinhos. O backend
também espera o banco estar pronto antes de começar, para não subir com erro.

**Por que as versões ficam em variáveis?** Para atualizar uma peça basta trocar um número,
sem editar os Dockerfiles. Veja a próxima seção.

## O que o build faz por mim

Os passos que o README do jogo pede manualmente são feitos automaticamente nos Dockerfiles:

| Passo manual | No Docker |
|---|---|
| Clonar o repositório | O Dockerfile baixa o código do GitHub |
| Instalar dependências Python | Instaladas no build do backend |
| Configurar as variáveis do banco | Definidas no Dockerfile e no compose |
| Rodar o backend | O contêiner inicia o backend sozinho |
| Instalar Node 18 e as dependências | Imagem do Node 18 + instalação no build |
| Apontar o frontend para o backend | Configurado no build do frontend |

## Como atualizar um componente

Cada componente tem sua versão em uma variável. Para mudar, copie o arquivo de exemplo,
edite a versão e refaça o build:

```bash
cp .env.example .env
docker compose up -d --build
```

| Componente | Variável |
|---|---|
| Backend (Python) | `PYTHON_VERSION` |
| Frontend (Node, só no build) | `NODE_VERSION` |
| NGINX | `NGINX_VERSION` |
| Banco (Postgres) | `POSTGRES_VERSION` |
| Código do jogo (branch ou tag) | `GAME_REF` |

Para atualizar só uma peça, por exemplo o backend: `docker compose up -d --build backend`.

Atenção: trocar a versão principal do Postgres (por exemplo de 16 para 17) com dados já
salvos exige exportar e importar os dados, porque o formato muda.

## Como testar

**O jogo funciona?** Abra http://localhost, vá em *Maker*, crie um jogo e anote o código.
Depois vá em *Breaker* e tente adivinhar.
