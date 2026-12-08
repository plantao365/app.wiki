# Solução de problemas

| Sintoma | Causa provável | Ação |
| --- | --- | --- |
| Web responde `502 Bad Gateway` | API não subiu | `kubectl -n plantao365 logs deploy/plantao365-api` ou `docker compose logs api` |
| API encerra com "obrigatória em produção" | faltam `OIDC_*` (ou `MANAGER_EMAILS`/master key) em `NODE_ENV=production` | preencha o que o log lista; ver [[Configuracao]] |
| `docker compose` falha com "defina POSTGRES_PASSWORD" | `.env` sem a senha | defina `POSTGRES_PASSWORD` e `APP_BASE_URL` |
| Login funciona e a sessão cai logo | cookie `Secure` em HTTP | use HTTPS, ou `COOKIE_SECURE=false` só em teste |
| `403 {"error":"csrf"}` em chamadas diretas à API | falta o header | envie `X-Requested-With: plantao360` em POST/PATCH/DELETE |
| `AADSTS50011` (redirect_uri) | URI diferente do registrado no Entra ID | iguale `OIDC_REDIRECT_URI` ao registro; ver [[SSO-Entra-ID]] |
| Usuário entra mas só vê o calendário | entrou sem convite (`guest`) | cadastre-o em Membros |
| Tela de login diz "SSO não configurado" (e `/auth/login` dá 503) | sem `OIDC_*` fora de produção | entre pelo **Acesso master** ou preencha `OIDC_*`; ver [[SSO-Entra-ID]] |
| Login master responde 429 | 5 falhas em 15 min | aguarde a janela esvaziar |
| E-mails não chegam | sem `SMTP_HOST` (só log) ou SMTP incorreto | configure SMTP; veja `docker compose logs api` |
| Erro de tabela inexistente | migrações não aplicadas (`AUTO_MIGRATE=false` ou falha na subida: o log traz "falha ao aplicar migrações") | corrija a causa e reinicie a API, ou reaplique o Job `plantao365-migrate` (Kubernetes) ou `docker compose run --rm api node dist/migrate.js up` |

## Comandos úteis

Kubernetes:

```bash
kubectl -n plantao365 get pods
kubectl -n plantao365 logs -f deploy/plantao365-api
kubectl -n plantao365 logs job/plantao365-migrate
```

Docker Compose (desenvolvimento):

```bash
docker compose ps
docker compose logs -f api
docker compose run --rm api node dist/migrate.js status
docker compose run --rm api node dist/migrate.js down 1   # reverte 1 migração
```
