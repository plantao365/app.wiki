# Implantação em produção (Kubernetes + CDN)

> Implantação **Enterprise**. Compare as formas em [[Implantacao]].

Para produção com front em CDN. Se preferir não configurar CDN, use a [[Implantacao-Imagem-Unica]] (API + front na mesma imagem). Para desenvolvimento e testes, use [[Implantacao-Docker-Compose]].

A implantação tem duas partes:

| Parte | Onde roda | Como |
| --- | --- | --- |
| **API** | cluster Kubernetes | manifests Kustomize em [`deploy/k8s`](https://github.com/plantao365/app/tree/main/deploy/k8s) |
| **Frontend** (SPA) | CDN (de sua preferência) | arquivos estáticos de `apps/web/dist` |
| **PostgreSQL** | fora dos manifests | serviço gerenciado ou operador (ex.: CloudNativePG) |

```
usuário ──► CDN (https://plantao.suaempresa.com)
              ├─ /*          ──► arquivos estáticos (bucket/storage)
              └─ /api/*, /auth/*, /plugins-assets/* ──► Ingress ──► Service ──► API (pods) ──► PostgreSQL
```

> **Padrão: mesmo domínio.** O front chama a API por URLs relativas (`/api`, `/auth`) e a sessão usa cookie `Secure`. Por isso o CDN serve a SPA **e** encaminha `/api/*`, `/auth/*` e `/plugins-assets/*` (front dos plugins, servido pela API) para a API no mesmo domínio público. `APP_BASE_URL` e `OIDC_REDIRECT_URI` usam esse domínio. Se não for possível rotear no CDN, há a opção de [API em outro domínio](#alternativa-api-em-outro-domínio) (subdomínio do mesmo site).

## 1. API no Kubernetes

### O que é criado

| Recurso | Arquivo | Observação |
| --- | --- | --- |
| Namespace `plantao365` | `namespace.yaml` | |
| ConfigMap `plantao365-config` | `configmap.yaml` | variáveis não sensíveis (`APP_BASE_URL`, `OIDC_*`, `MANAGER_EMAILS`, SMTP) |
| Secret `plantao365-secret` | `secret.example.yaml` (modelo) | `DATABASE_URL`, `OIDC_CLIENT_SECRET`, master key, SMTP, `ENCRYPTION_KEY` e `PLUGIN_INSTALL_TOKEN` (opcional); criado fora do Git |
| Deployment, Service e PDB da API | `api.yaml` | 2 réplicas, porta 3000, probes em `/health` |
| Ingress | `ingress.yaml` | expõe `/api`, `/auth`, `/plugins-assets` e `/health` no **host de origem** (ex.: `origin-plantao.suaempresa.com`) |
| Job `plantao365-migrate` | `migrate-job.yaml` | aplica as migrações (a API também as aplica ao subir, salvo `AUTO_MIGRATE=false`) |

### Pré-requisitos

- Cluster Kubernetes com Ingress controller e cert-manager (ou certificado TLS próprio para o host de origem).
- PostgreSQL 17 acessível pelo cluster, com banco e usuário criados.
- Imagem da API: [`ghcr.io/plantao365/app-api`](https://github.com/plantao365/app/pkgs/container/app-api) (publicada a cada release). A imagem única, com API + front, está em [`ghcr.io/plantao365/app`](https://github.com/plantao365/app/pkgs/container/app) ([[Implantacao-Imagem-Unica]]).
- Um CDN (seção 2) e um domínio público apontando para ele.

### Passo a passo

1. Ajuste `configmap.yaml`: `APP_BASE_URL` (domínio **público**, do CDN), `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_REDIRECT_URI` (`<URL pública>/auth/callback`), `MANAGER_EMAILS` e SMTP. Veja [[Configuracao]] e [[SSO-Entra-ID]].
2. Ajuste `ingress.yaml` (host de origem, `ingressClassName`, issuer do cert-manager) e a tag da imagem em `kustomization.yaml`.
3. Crie o namespace e o Secret (senha do banco com caracteres especiais: URL-encode):

   ```bash
   kubectl apply -f deploy/k8s/namespace.yaml
   kubectl -n plantao365 create secret generic plantao365-secret \
     --from-literal=DATABASE_URL='postgres://USUARIO:SENHA@HOST:5432/plantao360' \
     --from-literal=OIDC_CLIENT_SECRET='...'
   ```

   Opcionalmente inclua `MASTER_USERNAME`, `MASTER_PASSWORD` ([[Primeiro-Acesso]]), `SMTP_USER`/`SMTP_PASSWORD` e `ENCRYPTION_KEY` (`--from-literal=ENCRYPTION_KEY="1:$(openssl rand -base64 32)"`), obrigatória para plugins que guardam credenciais, como o Splunk On-Call. Guarde a chave fora do cluster: perdê-la torna os segredos cifrados irrecuperáveis ([[Configuracao]]). Em ambientes gerenciados prefira External Secrets, Sealed Secrets ou Vault.

4. Aplique e aguarde a migração:

   ```bash
   kubectl delete job plantao365-migrate -n plantao365 --ignore-not-found
   kubectl apply -k deploy/k8s
   kubectl -n plantao365 wait --for=condition=complete job/plantao365-migrate --timeout=300s
   ```

5. Confira a origem (aponte o DNS do host de origem para o Ingress):

   ```bash
   kubectl -n plantao365 get pods,ingress
   curl -f https://origin-plantao.suaempresa.com/health
   ```

## 2. Frontend no CDN

### Build

```bash
npm ci
npm run build -w @plantao365/shared
npm run build -w @plantao365/web      # saída: apps/web/dist
```

No padrão (mesmo domínio) não há variável de build: o mesmo `dist` serve qualquer ambiente, pois a API é acessada por caminho relativo. Só `VITE_API_BASE_URL` (API em outro domínio) amarra o build a uma API.

### Requisitos que o CDN precisa cumprir

| Requisito | Detalhe |
| --- | --- |
| Roteamento por caminho | `/api/*`, `/auth/*` e `/plugins-assets/*` vão para a origem da API (host do Ingress); o restante vai para o armazenamento estático |
| Sem cache em `/api/*` e `/auth/*` | cache desabilitado; encaminhar **todos** os métodos (GET, POST, PATCH, DELETE), **cookies** e o header `X-Requested-With` (CSRF) |
| Fallback da SPA | caminho inexistente (404/403) responde `/index.html` com status 200 (rotas como `/my-schedule`, `/schedule` são do React Router) |
| Cache | `/assets/*`: `public, max-age=31536000, immutable` (nomes com hash). `index.html` e `site.webmanifest`: `no-cache` |
| Content-Type | `site.webmanifest` como `application/manifest+json` |
| Cabeçalhos de segurança | `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin` (o nginx do compose já os envia) |
| HTTPS | TLS no domínio público; cookie de sessão é `Secure` em produção |

### Exemplo A: AWS (S3 + CloudFront)

1. Bucket privado (acesso só pelo CloudFront via Origin Access Control):

   ```bash
   aws s3api create-bucket --bucket plantao365-web-prd --region us-east-1
   aws s3api put-public-access-block --bucket plantao365-web-prd \
     --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
   ```

2. Distribuição CloudFront com **duas origens** e **quatro comportamentos**:

   | Origem | Tipo |
   | --- | --- |
   | `s3-web` | bucket `plantao365-web-prd` com OAC |
   | `api` | domínio personalizado `origin-plantao.suaempresa.com` (HTTPS) |

   | Comportamento (path pattern) | Origem | Política de cache | Origin request policy | Métodos |
   | --- | --- | --- | --- | --- |
   | `/api/*` | `api` | `CachingDisabled` | `AllViewer` (repassa cookies e headers) | todos |
   | `/auth/*` | `api` | `CachingDisabled` | `AllViewer` | todos |
| `/plugins-assets/*` | `api` | `CachingDisabled` | `AllViewer` | GET, HEAD |
   | `Default (*)` | `s3-web` | `CachingOptimized` | nenhuma | GET, HEAD |

   Em **Custom error responses**: códigos `403` e `404` respondem `/index.html` com HTTP `200` (fallback da SPA). Associe o certificado ACM (us-east-1) e o domínio `plantao.suaempresa.com`. Para os cabeçalhos de segurança, anexe uma *response headers policy* (a gerenciada `SecurityHeadersPolicy` cobre `nosniff` e `X-Frame-Options`).

   > Com `AllViewer`, o header `Host` repassado à origem é o do domínio público. Se o Ingress rotear por host de origem, use a política `AllViewerExceptHostHeader`.

3. Publicar (a cada release):

   ```bash
   aws s3 sync apps/web/dist s3://plantao365-web-prd --delete \
     --exclude index.html --exclude site.webmanifest \
     --cache-control "public,max-age=31536000,immutable"
   aws s3 cp apps/web/dist/index.html s3://plantao365-web-prd/index.html \
     --cache-control "no-cache" --content-type "text/html"
   aws s3 cp apps/web/dist/site.webmanifest s3://plantao365-web-prd/site.webmanifest \
     --cache-control "no-cache" --content-type "application/manifest+json"
   aws cloudfront create-invalidation --distribution-id <ID> --paths "/index.html" "/site.webmanifest"
   ```

   O `--delete` remove arquivos antigos, mas os assets têm hash no nome; para rollback, mantenha o `dist` da versão anterior.

### Exemplo B: Azure (Storage static website + Front Door)

1. Conta de armazenamento com site estático e fallback da SPA:

   ```bash
   az storage account create -n plantao365webprd -g rg-plantao365 --sku Standard_LRS --allow-blob-public-access false
   az storage blob service-properties update --account-name plantao365webprd \
     --static-website --index-document index.html --404-document index.html
   ```

2. Front Door (Standard/Premium) com dois origin groups e rotas:

   | Rota | Origin group | Cache |
   | --- | --- | --- |
   | `/api/*`, `/auth/*`, `/plugins-assets/*` | `origin-plantao.suaempresa.com` (API) | desabilitado; todos os métodos HTTP; encaminha cookies |
   | `/*` | endpoint do site estático (`plantao365webprd.z6.web.core.windows.net`) | habilitado, compressão ligada |

   Associe o domínio personalizado `plantao.suaempresa.com` com certificado gerenciado e adicione um *rule set* para `X-Content-Type-Options`, `X-Frame-Options` e `Referrer-Policy`.

3. Publicar:

   ```bash
   az storage blob upload-batch -s apps/web/dist -d '$web' --account-name plantao365webprd \
     --overwrite --content-cache-control "public,max-age=31536000,immutable"
   az storage blob update -c '$web' -n index.html --account-name plantao365webprd --content-cache-control "no-cache"
   az storage blob update -c '$web' -n site.webmanifest --account-name plantao365webprd \
     --content-cache-control "no-cache" --content-type "application/manifest+json"
   az afd endpoint purge -g rg-plantao365 --profile-name fd-plantao365 --endpoint-name plantao365 \
     --content-paths "/index.html" "/site.webmanifest"
   ```

### Outros CDNs

Qualquer CDN que cumpra a tabela de requisitos serve (Cloudflare, Fastly, Google Cloud CDN etc.). O ponto crítico é sempre o mesmo: rotear `/api/*`, `/auth/*` e `/plugins-assets/*` para a API (sem cache em `/api` e `/auth`) e manter tudo no mesmo domínio.

### Exemplo de publicação no CI (GitHub Actions)

```yaml
- uses: actions/setup-node@v4
  with: { node-version: 22, cache: npm }
- run: npm ci
- run: npm run build -w @plantao365/shared && npm run build -w @plantao365/web
- uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}   # OIDC, sem chave de acesso fixa
    aws-region: us-east-1
- run: |
    aws s3 sync apps/web/dist s3://plantao365-web-prd --delete --exclude index.html --exclude site.webmanifest --cache-control "public,max-age=31536000,immutable"
    aws s3 cp apps/web/dist/index.html s3://plantao365-web-prd/index.html --cache-control no-cache --content-type text/html
    aws s3 cp apps/web/dist/site.webmanifest s3://plantao365-web-prd/site.webmanifest --cache-control no-cache --content-type application/manifest+json
    aws cloudfront create-invalidation --distribution-id ${{ vars.CLOUDFRONT_DISTRIBUTION_ID }} --paths /index.html /site.webmanifest
```

### Alternativa: API em outro domínio

Se o CDN não puder rotear `/api/*`, `/auth/*` e `/plugins-assets/*` para a API, sirva o front e a API em **subdomínios do mesmo site** (ex.: `plantao.suaempresa.com` e `api.suaempresa.com`) e o front chama a API diretamente:

| Onde | Configuração |
| --- | --- |
| Build do front | `VITE_API_BASE_URL=https://api.suaempresa.com npm run build -w @plantao365/web` |
| API (ConfigMap) | `APP_BASE_URL=https://plantao.suaempresa.com` (domínio do front) |
| API (ConfigMap) | `CORS_ALLOWED_ORIGINS=https://plantao.suaempresa.com` |
| API (ConfigMap) | `OIDC_REDIRECT_URI=https://api.suaempresa.com/auth/callback` |
| Entra ID | URI de redirecionamento `https://api.suaempresa.com/auth/callback` ([[SSO-Entra-ID]]) |
| Ingress | host `api.suaempresa.com` (público, com TLS) no lugar do host de origem |
| CDN | só arquivos estáticos e fallback da SPA; sem comportamentos para `/api` e `/auth` |

Pontos de atenção:

- **Mesmo site é obrigatório.** O cookie de sessão é `SameSite=Lax`: o navegador só o envia nas chamadas entre origens se front e API forem do mesmo domínio registrável. Domínios totalmente distintos não são suportados.
- `VITE_API_BASE_URL` é definido **no build**: o `dist` fica amarrado àquela API. Gere um build por ambiente.
- O login SSO é uma navegação para `https://api.suaempresa.com/auth/login`; a API grava o cookie e redireciona de volta para `APP_BASE_URL`.
- Sem `CORS_ALLOWED_ORIGINS` a API não emite cabeçalhos CORS e o navegador bloqueia as chamadas.

## 3. Validação final

```bash
curl -fI https://plantao.suaempresa.com/                  # 200, SPA via CDN
curl -fI https://plantao.suaempresa.com/my-schedule       # 200 (fallback da SPA)
curl -f  https://origin-plantao.suaempresa.com/health     # API direto na origem
```

Abra a tela de login e entre pelo SSO (ou pelo acesso master, em [[Primeiro-Acesso]]). Se a sessão cair logo após o login, o CDN não está repassando cookies para `/auth/*` e `/api/*`.

## Atualização

- **Frontend:** build, `sync` para o armazenamento e invalidação de `index.html`/`site.webmanifest`.
- **API:** altere a tag em `kustomization.yaml` e repita o passo 4. O Job de migração é imutável, por isso o `delete` antes do `apply` (a API também aplica as migrações pendentes ao subir, com lock entre réplicas). O `apply` cria o Job junto com o Deployment (rolling update): se uma migração for incompatível com a versão anterior da API, reduza a API a 0 réplicas (`kubectl -n plantao365 scale deploy/plantao365-api --replicas=0`) antes de aplicar.
- Publique API e frontend na mesma versão (release).

## Backup

Responsabilidade do serviço de PostgreSQL (snapshots do provedor ou backup do operador). Para dump manual: `pg_dump` a partir de um pod ou máquina com acesso ao banco.

## Operação

```bash
kubectl -n plantao365 logs deploy/plantao365-api -f
kubectl -n plantao365 rollout restart deploy/plantao365-api
kubectl -n plantao365 logs job/plantao365-migrate
```

Problemas comuns: veja [[Solucao-de-Problemas]].
