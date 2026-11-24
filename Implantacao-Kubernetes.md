# Implantação em Kubernetes (produção)

Forma recomendada para produção. Os manifests (Kustomize) ficam em [`deploy/k8s`](https://github.com/diovanibmotta/plantao365/tree/main/deploy/k8s). Para desenvolvimento e testes, use [[Implantacao-Docker-Compose]].

## O que é criado

| Recurso | Arquivo | Observação |
| --- | --- | --- |
| Namespace `plantao365` | `namespace.yaml` | |
| ConfigMap `plantao365-config` | `configmap.yaml` | variáveis não sensíveis (`APP_BASE_URL`, `OIDC_*`, `MANAGER_EMAILS`, SMTP) |
| Secret `plantao365-secret` | `secret.example.yaml` (modelo) | `DATABASE_URL`, `OIDC_CLIENT_SECRET`, master key, SMTP; criado fora do Git |
| API: Deployment, Service, PDB | `api.yaml` | 2 réplicas, porta 3000, probes em `/health` |
| Web: Deployment, Service, PDB | `web.yaml` | nginx, 2 réplicas, probes em `/healthz`; repassa `/api` e `/auth` à API |
| Ingress | `ingress.yaml` | termina TLS; ajuste host, classe e issuer |
| Job `plantao365-migrate` | `migrate-job.yaml` | aplica as migrações |

O PostgreSQL **não** faz parte dos manifests: use um serviço gerenciado ou um operador (ex.: CloudNativePG) e informe a conexão em `DATABASE_URL`.

## Pré-requisitos

- Cluster Kubernetes com Ingress controller e, de preferência, cert-manager.
- PostgreSQL 17 acessível pelo cluster, com banco e usuário criados.
- Domínio com DNS apontando para o Ingress.
- Imagens no registry: API em `ghcr.io/diovanibmotta/plantao365-api` (publicada a cada release); **web** ainda não é publicada, então construa e envie para seu registry:

  ```bash
  docker build -f apps/web/Dockerfile -t registry.suaempresa.com/plantao365-web:X.Y.Z .
  docker push registry.suaempresa.com/plantao365-web:X.Y.Z
  ```

## Passo a passo

1. Ajuste `configmap.yaml`: `APP_BASE_URL`, `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_REDIRECT_URI` (`<URL pública>/auth/callback`), `MANAGER_EMAILS` e SMTP. Veja [[Configuracao]] e [[SSO-Entra-ID]].
2. Ajuste `ingress.yaml` (host, `ingressClassName`, issuer do cert-manager) e `images` em `kustomization.yaml` (nome e tag das imagens).
3. Crie o namespace e o Secret (senha do banco com caracteres especiais: URL-encode):

   ```bash
   kubectl apply -f deploy/k8s/namespace.yaml
   kubectl -n plantao365 create secret generic plantao365-secret \
     --from-literal=DATABASE_URL='postgres://USUARIO:SENHA@HOST:5432/plantao360' \
     --from-literal=OIDC_CLIENT_SECRET='...'
   ```

   Opcionalmente inclua `MASTER_USERNAME`, `MASTER_PASSWORD` ([[Primeiro-Acesso]]) e `SMTP_USER`/`SMTP_PASSWORD`. Em ambientes gerenciados prefira External Secrets, Sealed Secrets ou Vault.

4. Aplique e aguarde a migração:

   ```bash
   kubectl delete job plantao365-migrate -n plantao365 --ignore-not-found
   kubectl apply -k deploy/k8s
   kubectl -n plantao365 wait --for=condition=complete job/plantao365-migrate --timeout=300s
   ```

5. Confira:

   ```bash
   kubectl -n plantao365 get pods,ingress
   curl -f https://plantao.suaempresa.com/healthz
   ```

## Atualização

Altere as tags em `kustomization.yaml` e repita o passo 4. O Job de migração é imutável, por isso o `delete` antes do `apply`. O `apply` cria o Job junto com os Deployments (rolling update): se uma migração for incompatível com a versão anterior da API, reduza a API a 0 réplicas (`kubectl -n plantao365 scale deploy/plantao365-api --replicas=0`) antes de aplicar.

## HTTPS e cookie de sessão

Em `NODE_ENV=production` o cookie de sessão é `Secure`: o Ingress precisa terminar TLS e `APP_BASE_URL` deve usar `https://`.

## Backup

Responsabilidade do serviço de PostgreSQL (snapshots do provedor ou backup do operador). Para dump manual: `pg_dump` a partir de um pod ou máquina com acesso ao banco.

## Operação

```bash
kubectl -n plantao365 logs deploy/plantao365-api -f
kubectl -n plantao365 rollout restart deploy/plantao365-api
kubectl -n plantao365 logs job/plantao365-migrate
```

Problemas comuns: veja [[Solucao-de-Problemas]].
