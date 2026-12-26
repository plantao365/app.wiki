# Configuração

Toda a configuração é por variáveis de ambiente. Em Kubernetes, use o ConfigMap e o Secret de `deploy/k8s`; com Docker Compose (desenvolvimento), defina no `.env` (modelo: `.env.example`).

## Variáveis da API

| Variável | Obrigatória | Padrão | Descrição |
| --- | --- | --- | --- |
| `NODE_ENV` | não | `development` | `development`, `test` ou `production` |
| `PORT` | não | `3000` | porta da API |
| `LOG_LEVEL` | não | `info` | `fatal`, `error`, `warn`, `info`, `debug`, `trace`, `silent` |
| `APP_BASE_URL` | compose: sim | `http://localhost:5173` | URL pública do web (redirecionamentos e links dos e-mails) |
| `DATABASE_URL` | sim | - | `postgres://usuario:senha@host:5432/banco` (no compose é montada a partir de `POSTGRES_*`) |
| `MANAGER_EMAILS` | produção¹ | vazio | gestores iniciais, separados por vírgula |
| `MASTER_USERNAME` / `MASTER_PASSWORD` | não¹ | vazio | master key: usuário e senha (12+ caracteres) |
| `SESSION_TTL_SECONDS` | não | `28800` | duração da sessão (mínimo 60) |
| `AUTO_MIGRATE` | não | `true` | a API aplica as migrações pendentes ao subir, com lock entre réplicas; `false` desliga (rode `node dist/migrate.js up` à parte) |
| `WEB_DIST_DIR` | não | vazio | pasta do build do front servida pela API (imagem única; já definida na imagem). Ver [[Implantacao-Imagem-Unica]] |
| `COOKIE_SECURE` | não | produção: `true` | atributo Secure do cookie de sessão |
| `CORS_ALLOWED_ORIGINS` | não | vazio | origens do front em outro domínio que a API (mesmo site), separadas por vírgula; habilita CORS com credenciais. Ver [[Implantacao-Kubernetes]] |
| `MCP_ENABLED` | não | `false` | liga o servidor MCP em `/mcp` ([[MCP-Instalacao-e-Arquitetura]]; em revisão) |
| `MCP_PUBLIC_URL` | não | vazio | origem pública de `/mcp` quando a API não está em `APP_BASE_URL` |
| `OIDC_ISSUER` | produção | - | `https://login.microsoftonline.com/<tenant-id>/v2.0` |
| `OIDC_CLIENT_ID` | produção | - | ID do aplicativo no Entra ID |
| `OIDC_CLIENT_SECRET` | produção | - | segredo do cliente |
| `OIDC_REDIRECT_URI` | produção | - | `<URL pública>/auth/callback` |
| `SMTP_HOST` | não | - | habilita o envio de e-mails |
| `SMTP_PORT` | não | `587` | porta SMTP |
| `SMTP_SECURE` | não | `false` | `true` para TLS implícito (porta 465) |
| `SMTP_USER` / `SMTP_PASSWORD` | não | - | credenciais SMTP |
| `SMTP_FROM` | com `SMTP_HOST` | - | remetente |
| `PLUGIN_INSTALL_TOKEN` | não | vazio | token da CLI de plugins (mínimo 32 caracteres); vazio: só quem tem `plugin:install` instala pela tela. Ver [[Plugins-Operacao]] |
| `PLUGINS_DIR` | não | `<tmp>/plantao365-plugins` | cache local dos pacotes de plugin extraídos (o original fica no banco) |
| `ENCRYPTION_KEY` | não² | - | chave mestra de criptografia de segredos (core e plugins), `1:<base64 de 32 bytes>[,2:...]` |
| `DOCS_URL` | não | `https://github.com/plantao365/app/wiki` | endereço da documentação usado nos avisos de recurso não configurado |

¹ Em produção é preciso `MANAGER_EMAILS` **ou** a master key.

² Sem `ENCRYPTION_KEY` a API sobe, mas plugins que guardam credenciais (ex.: Splunk On-Call) ficam indisponíveis. Veja [Criptografia de segredos](#criptografia-de-segredos).

## Somente no compose

`POSTGRES_USER` (padrão `plantao360`), `POSTGRES_PASSWORD` (**obrigatória**), `POSTGRES_DB` (padrão `plantao360`) e `WEB_PORT` (padrão `8080`).

## Criptografia de segredos

`ENCRYPTION_KEY` é a chave mestra usada pelo core e por todos os plugins para cifrar segredos em repouso (AES-256-GCM, envelope DEK/KEK). Os plugins não têm chave própria e não leem a chave: usam `ctx.crypto` do core ([[Plugins-Contrato]]).

- **Gerar:** `echo "1:$(openssl rand -base64 32)"`. O formato é `<versão>:<base64 de 32 bytes>`.
- **Guardar:** como secret do ambiente (`.env` fora do repositório, Secret do Kubernetes). Nunca no repositório nem no banco.
- **Rotação:** acrescente uma versão maior mantendo a antiga (`1:<antiga>,2:<nova>`). Novos valores usam a maior versão; os antigos continuam legíveis. Remova a antiga só depois de regravar os segredos.
- **Perda da chave:** os segredos cifrados ficam irrecuperáveis. Faça backup da chave separado do backup do banco.
- **Sem a chave:** a API registra aviso na subida; plugins que dependem dela respondem 503 `encryption_unavailable`.

## Pontos de atenção

- **SSO é obrigatório em produção.** Com `NODE_ENV=production` a API não sobe sem as quatro variáveis `OIDC_*` (o log lista as ausentes), mesmo usando só a master key. Para testes sem Entra ID, use `NODE_ENV=development` ou preencha valores fictícios.
- **Sem SSO fora de produção.** Sem as variáveis `OIDC_*` o SSO fica desabilitado: `/auth/login` responde 503 e a tela de login mostra o aviso "SSO não configurado" com o formulário de **Acesso master** já aberto (exige `MASTER_USERNAME`/`MASTER_PASSWORD`).
- **Cookie Secure**: em produção o cookie só trafega por HTTPS. Para teste em HTTP local, `COOKIE_SECURE=false`.
- **Senha do banco** com caracteres especiais deve ser URL-encoded, pois compõe a `DATABASE_URL`.
- **SMTP**: sem `SMTP_HOST`, os e-mails apenas aparecem no log. Os envios passam por uma fila (`email_outbox`) com retentativas; nunca são enviados direto na requisição.
- **Proxy**: o nginx do web repassa `/api` e `/auth` para a API (`API_UPSTREAM`, padrão `http://api:3000`). Healthchecks: API `/health`, web `/healthz`.

**Variável de build do front:** `VITE_API_BASE_URL` (opcional, ex.: `https://api.suaempresa.com`). Vazia, o front chama `/api` e `/auth` no mesmo domínio.
