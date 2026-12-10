# Implantação com Docker Compose (desenvolvimento)

> Implantação de **Desenvolvimento**. Compare as formas em [[Implantacao]].

> **Somente desenvolvimento e testes.** Roda tudo em uma única máquina, sem alta disponibilidade. Para produção use [[Implantacao-Kubernetes]].

Guia para subir o Plantão365 localmente com PostgreSQL, API e web.

## Pré-requisitos

- Docker Engine 24+ e Docker Compose v2.
- Acesso de rede do servidor ao SMTP (opcional) e ao `login.microsoftonline.com` (SSO).

## Passo a passo

1. Clone o repositório e entre na pasta:

   ```bash
   git clone https://github.com/plantao365/app.git
   cd app
   ```

2. Crie o `.env` a partir do exemplo:

   ```bash
   cp .env.example .env
   ```

3. Preencha, no mínimo (detalhes em [[Configuracao]]):

   | Variável            | Valor                                                     |
   | ------------------- | --------------------------------------------------------- |
   | `POSTGRES_PASSWORD` | senha forte do banco (URL-encode se tiver caracteres especiais) |
   | `APP_BASE_URL`      | URL pública, ex.: `https://plantao.suaempresa.com`        |
   | `MANAGER_EMAILS`    | e-mails dos gestores iniciais, separados por vírgula      |
   | `MASTER_USERNAME` / `MASTER_PASSWORD` | acesso master para o primeiro login (ver [[Primeiro-Acesso]]) |
   | `OIDC_*`            | dados do SSO (ver [[SSO-Entra-ID]])                       |
   | `ENCRYPTION_KEY`    | chave de criptografia de segredos, necessária para plugins que guardam credenciais, como o Splunk On-Call. Gere com `echo "1:$(openssl rand -base64 32)"` (ver [[Configuracao]]) |

4. Construa as imagens:

   ```bash
   docker compose build
   ```

5. Migrações: a API aplica as pendentes ao subir (`AUTO_MIGRATE`, padrão `true`). Para rodá-las antes, ou com `AUTO_MIGRATE=false`:

   ```bash
   docker compose run --rm api node dist/migrate.js up
   ```

6. Suba os serviços:

   ```bash
   docker compose up -d
   ```

7. Confira:

   ```bash
   docker compose ps
   curl -f http://localhost:8080/healthz      # web
   ```

   A aplicação responde em `http://localhost:8080` (`WEB_PORT`).

![Tela de login](images/login.png)

## Serviços

| Serviço | Imagem                       | Observação                                           |
| ------- | ---------------------------- | ---------------------------------------------------- |
| `db`    | `postgres:17-alpine`         | dados no volume `db-data`                            |
| `api`   | build de `apps/api/Dockerfile` | porta interna 3000, healthcheck em `/health`       |
| `web`   | build de `apps/web/Dockerfile` | nginx; serve a SPA e repassa `/api` e `/auth` à API |

## HTTPS e cookie de sessão

Em `NODE_ENV=production` o cookie de sessão é `Secure`. Publique o web atrás de HTTPS e use `APP_BASE_URL` com `https://`. Para testar em HTTP local com `NODE_ENV=production`, defina `COOKIE_SECURE=false`.

## Atualização

```bash
git pull
docker compose build
docker compose up -d
```

A API aplica as migrações pendentes ao subir; para rodá-las à parte, use `docker compose run --rm api node dist/migrate.js up` antes do `up -d`.

Para ver o estado das migrações: `docker compose run --rm api node dist/migrate.js status`.

## Backup

Os dados ficam no volume `db-data`. Faça dump periódico:

```bash
docker compose exec db pg_dump -U plantao360 plantao360 > backup.sql
```

Guarde também a `ENCRYPTION_KEY`, em local separado do dump: sem ela, os segredos cifrados dos plugins não podem ser recuperados.

## Imagem publicada

A cada release a imagem da API é publicada em [`ghcr.io/plantao365/app-api`](https://github.com/plantao365/app/pkgs/container/app-api) (tags `X.Y.Z`, `X.Y`, `latest`). O web (nginx) é construído localmente pelo compose. Para subir tudo em uma imagem só, veja [[Implantacao-Imagem-Unica]] ([`ghcr.io/plantao365/app`](https://github.com/plantao365/app/pkgs/container/app)).

Problemas comuns: veja [[Solucao-de-Problemas]].
