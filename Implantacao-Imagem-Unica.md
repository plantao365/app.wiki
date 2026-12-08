# Implantação com imagem única (API + front)

> Implantação **Básica**. Compare as formas em [[Implantacao]].

Opção mais simples para produção: **uma imagem** contém a API e o front buildado. A API serve a SPA e as rotas `/api`, `/auth` e `/health` na mesma porta (`3000`), no mesmo domínio. Não precisa de CDN, nginx nem roteamento de caminhos.

Quando usar:

| Cenário | Opção |
| --- | --- |
| Quer subir rápido, sem configurar CDN | **Imagem única** (esta página) |
| Alto volume, cache global ou front desacoplado da API | [[Implantacao-Kubernetes]] (API no cluster + front em CDN) |
| Desenvolvimento local | [[Implantacao-Docker-Compose]] |

```
usuário ──► proxy/balanceador com TLS (https://plantao.suaempresa.com)
              └─ tudo ──► contêiner plantao365 :3000
                           ├─ /api, /auth, /health ──► API ──► PostgreSQL
                           └─ demais caminhos ───────► SPA (arquivos estáticos)
```

## Imagens publicadas

A cada release o CI publica no GitHub Container Registry:

| Pacote | Conteúdo | Tags | Link |
| --- | --- | --- | --- |
| `ghcr.io/plantao365/app` | **imagem única**: API + front (esta página) | `X.Y.Z`, `X.Y`, `latest` | [plantao365/app/pkgs/container/app](https://github.com/plantao365/app/pkgs/container/app) |
| `ghcr.io/plantao365/app-api` | somente API (front em CDN, ver [[Implantacao-Kubernetes]]) | `X.Y.Z`, `X.Y`, `latest` | [plantao365/app/pkgs/container/app-api](https://github.com/plantao365/app/pkgs/container/app-api) |

Versões e histórico de tags: página de cada pacote acima e [Releases](https://github.com/plantao365/app/releases). Em produção, fixe uma versão (`X.Y.Z`) em vez de `latest`.

```bash
docker pull ghcr.io/plantao365/app:2.0.0
```

## Imagem

- Construída pelo `Dockerfile` da raiz do repositório.
- Build local, a partir da raiz do repositório: `docker build -t plantao365 .`
- O front fica em `/repo/web` (variável `WEB_DIST_DIR`, já definida na imagem). Arquivos em `/assets/` têm cache de 1 ano; `index.html` não é cacheado; rotas do React Router caem em `index.html`.
- A imagem **não** inclui PostgreSQL nem TLS.

## Pré-requisitos

- PostgreSQL 17 acessível, com banco e usuário criados.
- Domínio com HTTPS (proxy reverso ou balanceador com TLS): o cookie de sessão é `Secure` em produção e `APP_BASE_URL` deve usar `https://`.
- Variáveis de ambiente da API: veja [[Configuracao]] e [[SSO-Entra-ID]]. Para o primeiro acesso, [[Primeiro-Acesso]].

## Opção A: `docker run`

```bash
# 1. migrações (opcional: a API também as aplica ao subir, salvo AUTO_MIGRATE=false)
docker run --rm --env-file .env ghcr.io/plantao365/app:latest node dist/migrate.js up

# 2. aplicação
docker run -d --name plantao365 --restart unless-stopped \
  --env-file .env -p 8080:3000 ghcr.io/plantao365/app:latest
```

Aponte o proxy (nginx, Caddy, Traefik, ALB...) para a porta 8080 do host. Verificação: `curl -f http://localhost:8080/health`.

Exemplo de proxy com Caddy (TLS automático):

```
plantao.suaempresa.com {
  reverse_proxy localhost:8080
}
```

## Opção B: Docker Compose (PostgreSQL + imagem única)

```bash
cp .env.example .env     # defina POSTGRES_PASSWORD, APP_BASE_URL, MANAGER_EMAILS e OIDC_*
docker compose -f docker-compose.single.yml build
docker compose -f docker-compose.single.yml up -d       # a API aplica as migrações pendentes ao subir
```

Para rodar as migrações à parte: `docker compose -f docker-compose.single.yml run --rm app node dist/migrate.js up`.

A aplicação responde em `http://localhost:8080` (`WEB_PORT`). Serve para ambientes simples ou de homologação; em produção, prefira PostgreSQL gerenciado e um proxy com TLS na frente.

## Opção C: Kubernetes

Os mesmos manifests da API ([[Implantacao-Kubernetes]], seção 1) com uma variante que troca a imagem e expõe o Ingress no domínio público, sem CDN:

1. Ajuste o ConfigMap e crie o Secret como na seção 1 da página [[Implantacao-Kubernetes]] (`APP_BASE_URL` e `OIDC_REDIRECT_URI` no domínio público).
2. Em `deploy/k8s/single/kustomization.yaml`, ajuste o host (`plantao.suaempresa.com`) e a tag da imagem.
3. Aplique:

   ```bash
   kubectl apply -f deploy/k8s/namespace.yaml
   # crie o Secret plantao365-secret (veja deploy/k8s/secret.example.yaml)
   kubectl delete job plantao365-migrate -n plantao365 --ignore-not-found
   kubectl apply -k deploy/k8s/single
   kubectl -n plantao365 wait --for=condition=complete job/plantao365-migrate --timeout=300s
   kubectl -n plantao365 get pods,ingress
   ```

O Ingress passa a rotear `/` para o Service da API, que também serve o front. Valide: `curl -fI https://plantao.suaempresa.com/` (200) e `https://plantao.suaempresa.com/my-schedule` (200, fallback da SPA).

## Atualização

Troque a tag da imagem e reinicie (a API aplica as migrações pendentes ao subir; `migrate.js up` serve para rodá-las à parte): `docker pull` + recriar o contêiner (docker), `build` + `up -d` (compose) ou altere a tag em `kustomization.yaml` e repita o passo de aplicação (Kubernetes). API e front sempre andam juntos, na mesma versão.

## Limitações

- O front é servido por Node (sem cache de borda). Para tráfego alto ou usuários geograficamente distantes, use CDN na frente da própria imagem ou a opção [[Implantacao-Kubernetes]].
- Qualquer CDN/proxy na frente deve repassar cookies e o header `X-Requested-With`, e não cachear `/api` e `/auth`.

Problemas comuns: veja [[Solucao-de-Problemas]].
