# Guia: app web em Docker (empacotar para validar)

Como colocar um **protótipo web** (ou um software web que ainda está sendo validado) em contêineres, para outras pessoas usarem em um servidor. Complementa o `guias/app-web.md`, que traz a stack. O Docker **não vem pronto** no protótipo: crie estes arquivos quando a pessoa pedir para publicá-lo.

> **Em uma frase:** dois contêineres, um proxy com HTTPS e senha que serve a interface e um com a API e o banco em um volume, para validar com poucas pessoas e **só com dados fictícios**.

### O que isto é, e o que não é

| Serve para | Não serve para |
| :--- | :--- |
| Mostrar o protótipo para quem vai validar, em um servidor ou na rede interna | Produção |
| Poucas pessoas usando, com dados fictícios | Dados reais de pessoas, clientes ou usuários |
| Uma senha única na porta de entrada | Login: a aplicação continua sem saber quem é quem |

Publicar com login, papéis ou dados reais é uma decisão à parte, num pitch próprio (ver `guias/app-web.md`, "O que valida e o que não valida").

### Antes de começar

- **Onde vai rodar?** O servidor permite contêineres? É Linux? Quem opera (publica, atualiza e faz a cópia dos dados)?
- **Quem acessa?** Só este computador, a rede interna ou a internet. Na dúvida, o menos aberto.
- **O que precisa sobreviver?** O banco e qualquer arquivo que a aplicação grave. Tudo o mais é refeito a cada build.

### As decisões que fazem funcionar

| Decisão | Por quê |
| :--- | :--- |
| **Imagem em etapas** | Uma etapa compila a interface; as imagens finais só levam o que roda |
| **O que a API usa fica em `dependencies`** | `npm ci --omit=dev` não instala as `devDependencies`. Se a API roda com `tsx`, o `tsx` é dependência de execução, assim como tudo o que o servidor importa |
| **Proxy na frente** | Serve a interface pronta, encaminha `/api`, cuida do HTTPS e pede a senha. O Vite é só do desenvolvimento |
| **A API não publica porta** | Só o proxy alcança a API, pela rede dos contêineres |
| **Endereço e nomes aceitos por variável** | A API local recusa o que não é `localhost`. O padrão continua assim; o contêiner abre o necessário |
| **Volume para os dados** | Sem ele, recriar o contêiner apaga o banco |
| **Lista do que entra na imagem** | O `.dockerignore` libera só o necessário: `apoio/`, bancos, `.env` e gravações ficam de fora |
| **Segredo só em tempo de execução** | A senha vem do ambiente do terminal ou de um gerenciador de segredos, nunca de um arquivo |

### 1. Ajustar a API

Em `server/index.ts`, o endereço de escuta passa a vir do ambiente:

- `const host = process.env.HOST ?? "127.0.0.1";`

Na função que confere o cabeçalho `Host` (em `server/app.ts`), acrescente os nomes configurados aos três locais:

- `const extras = (process.env.HOSTS_PERMITIDOS ?? "").split(",").map((h) => h.trim().toLowerCase()).filter(Boolean);`
- o nome é aceito se estiver na lista local **ou** em `extras`.

Se a API confere o cabeçalho `Origin`, aceite também `https://`, porque atrás do proxy o navegador chama por HTTPS. Escreva um teste para os dois casos: o padrão recusa um nome de fora, e o nome configurado passa.

### 2. Os arquivos

Todos dentro da pasta do protótipo (`prototipo/`). Se o código usa arquivos de fora dela, o contexto do build precisa ser uma pasta acima, e os caminhos mudam junto.

**`Dockerfile`** (o bloco abaixo, em um arquivo):

    FROM node:26.15.1-slim AS build
    WORKDIR /app
    COPY package.json package-lock.json ./
    RUN npm ci
    COPY . .
    RUN npx vite build

    FROM node:26.15.1-slim AS api
    ENV NODE_ENV=production HOST=0.0.0.0 DB_PATH=/data/app.db
    WORKDIR /app
    COPY package.json package-lock.json ./
    RUN npm ci --omit=dev
    COPY tsconfig.json ./
    COPY server ./server
    COPY src ./src
    RUN mkdir /data && chown node:node /data
    USER node
    EXPOSE 3001
    HEALTHCHECK --interval=30s --timeout=5s --start-period=10s CMD node -e "fetch('http://127.0.0.1:3001/').then(()=>process.exit(0),()=>process.exit(1))"
    CMD ["node", "--import", "tsx", "server/index.ts"]

    FROM caddy:2-alpine AS proxy
    COPY deploy/Caddyfile /etc/caddy/Caddyfile
    COPY --from=build /app/dist /srv

- A versão do Node é **exemplo**: use a que o protótipo declara em `engines`, sempre uma versão em suporte e sem falha de segurança conhecida.
- A interface é compilada com `npx vite build`, e não com `npm run build`: o `build` confere os tokens com `tools/`, que não está na imagem. Rode `npm run build` no seu computador antes.
- O *healthcheck* acima só confere se a API responde. Se houver uma rota de leitura, use-a.

**`.dockerignore`**:

    **
    !package.json
    !package-lock.json
    !tsconfig.json
    !index.html
    !vite.config.ts
    !deploy
    !server
    !src
    **/*.db*
    **/.env*

**`compose.yaml`**:

    services:
      api:
        build: { context: ., target: api }
        environment:
          HOSTS_PERMITIDOS: ${APP_HOST:-localhost}
        volumes:
          - dados:/data
        restart: unless-stopped

      proxy:
        build: { context: ., target: proxy }
        environment:
          APP_HOST: ${APP_HOST:-localhost}
          APP_TLS: ${APP_TLS:-internal}
          APP_USER: ${APP_USER:?defina APP_USER}
          APP_PASSWORD_HASH: ${APP_PASSWORD_HASH:?defina APP_PASSWORD_HASH}
        ports:
          - "${BIND_ADDRESS:-127.0.0.1}:${HTTPS_PORT:-8443}:443"
        volumes:
          - caddy:/data
        depends_on:
          api:
            condition: service_healthy
        restart: unless-stopped

    volumes:
      dados:
      caddy:

**`deploy/Caddyfile`**:

    https://{$APP_HOST} {
        tls {$APP_TLS}

        basic_auth {
            {$APP_USER} {$APP_PASSWORD_HASH}
        }

        encode gzip
        header X-Content-Type-Options nosniff

        handle /api/* {
            reverse_proxy api:3001
        }

        handle {
            root * /srv
            try_files {path} /index.html
            file_server
        }
    }

Se a aplicação recebe arquivos, limite o tamanho no `handle /api/*` com `request_body { max_size ... }`, um pouco acima do limite da API.

### 3. Subir

Gere o *hash* da senha (o comando pergunta a senha, sem mostrá-la):

    docker run --rm -it caddy:2-alpine caddy hash-password

Defina as variáveis no terminal, com o *hash* entre **aspas simples** (ele tem `$`), e suba:

    export APP_USER=equipe
    export APP_PASSWORD_HASH='cole-aqui-o-hash'
    docker compose up -d --build

| Variável | O que é | Padrão |
| :--- | :--- | :--- |
| `APP_HOST` | O nome ou endereço pelo qual o servidor é chamado | `localhost` |
| `BIND_ADDRESS` | Onde o proxy escuta; `0.0.0.0` abre para a rede | `127.0.0.1` |
| `HTTPS_PORT` | A porta do HTTPS | `8443` |
| `APP_TLS` | `internal` (certificado próprio, que o navegador pede para aceitar) ou um e-mail, para um certificado Let's Encrypt em servidor público | `internal` |

- Parar: `docker compose down`. **`docker compose down -v` apaga também os dados.**
- Cópia dos dados: `docker compose cp api:/data ./copia-dados`, guardada fora do repositório.

### 4. Conferir antes de entregar

- [ ] Sem senha, a tela e a API respondem 401; com senha errada também.
- [ ] Com a senha, a tela abre e uma ação que grava funciona.
- [ ] Uma chamada vinda de outra origem é recusada, se a API confere a origem.
- [ ] Depois de `docker compose restart`, os dados continuam lá.
- [ ] A imagem da API não tem `apoio/`, banco local, `.env` nem gravações.
- [ ] O README do protótipo diz como subir, como parar, como copiar os dados e o que **não** está protegido.

### Fontes

- `guias/app-web.md` e `guias/app-seguranca.md`
- Docker, builds em etapas: https://docs.docker.com/build/building/multi-stage/
- Caddy, `basic_auth`: https://caddyserver.com/docs/caddyfile/directives/basic_auth
