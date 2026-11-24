# Implantação (self-hosted)

O Plantão365 tem três formas de implantação. Escolha pela necessidade e siga o guia da forma escolhida.

| Forma | O que sobe | Indicada para | Guia |
| --- | --- | --- | --- |
| **Básica** | uma imagem com API + front, sem CDN | a maioria das instalações em produção | [[Implantacao-Imagem-Unica]] |
| **Enterprise** | imagem da API + front estático em CDN | alto volume, cache de borda, usuários distribuídos | [[Implantacao-Kubernetes]] |
| **Desenvolvimento** | PostgreSQL, API e web (nginx) em uma máquina | desenvolvimento e testes, sem alta disponibilidade | [[Implantacao-Docker-Compose]] |

> **Produção:** nas formas Básica e Enterprise a recomendação é implantar com os **manifests Kubernetes** do repositório (`deploy/k8s`, Kustomize). `docker run` e Docker Compose ficam para ambientes simples ou de homologação.

## Como escolher

```
Vai para produção?
├─ não ─────────────────────────────► Desenvolvimento (Docker Compose)
└─ sim
    ├─ quer simplicidade, sem CDN ──► Básica (imagem única)
    └─ precisa de CDN/cache de borda ► Enterprise (API + front em CDN)
```

## Comparativo

| | Básica | Enterprise | Desenvolvimento |
| --- | --- | --- | --- |
| Imagem | `ghcr.io/diovanibmotta/plantao365` | `ghcr.io/diovanibmotta/plantao365-api` + build do front | build local (API e web) |
| Front servido por | a própria API (Node) | CDN | nginx do compose |
| CDN | não | sim | não |
| Kubernetes (recomendado em produção) | `kubectl apply -k deploy/k8s/single` | `kubectl apply -k deploy/k8s` | não se aplica |
| Alternativas sem Kubernetes | `docker run` ou Docker Compose (`docker-compose.single.yml`) | não há | Docker Compose (`docker-compose.yml`) |
| Domínio | um só (API e front juntos) | mesmo domínio via roteamento no CDN, ou subdomínios do mesmo site | `localhost` |
| Alta disponibilidade | sim, com réplicas no cluster | sim, com réplicas no cluster | não |
| Complexidade | baixa | média/alta | baixa |

## Implantação Básica (imagem única)

Uma única imagem contém a API e o front buildado. A API serve a SPA e as rotas `/api`, `/auth` e `/health` na porta `3000`, no mesmo domínio. Não precisa de CDN, nginx nem roteamento de caminhos.

- Produção: Kubernetes com `deploy/k8s/single`.
- Sem cluster: `docker run` ou Docker Compose, atrás de um proxy com TLS.
- Limitação: o front é servido por Node, sem cache de borda.

Guia completo: [[Implantacao-Imagem-Unica]].

## Implantação Enterprise (API + CDN)

A API roda no cluster Kubernetes e o front (`apps/web/dist`) é publicado em um CDN, que serve a SPA e encaminha `/api/*` e `/auth/*` para o Ingress da API. O PostgreSQL é externo ao cluster (gerenciado ou operador).

- Produção: Kubernetes com `deploy/k8s` (Deployment, Service, Ingress, PDB e Job de migração).
- Alternativa: front e API em subdomínios do mesmo site, com `VITE_API_BASE_URL` e `CORS_ALLOWED_ORIGINS`.

Guia completo: [[Implantacao-Kubernetes]].

## Implantação de Desenvolvimento (Docker Compose)

Sobe PostgreSQL, API e web em uma única máquina. **Somente desenvolvimento e testes**: não oferece alta disponibilidade e não é recomendada para produção.

Guia completo: [[Implantacao-Docker-Compose]].

## Depois de implantar

Qualquer que seja a forma escolhida, os passos seguintes são os mesmos:

1. [[Configuracao]]: variáveis de ambiente.
2. [[SSO-Entra-ID]]: registrar o app no Microsoft Entra ID.
3. [[Primeiro-Acesso]]: master key, gestores iniciais, convites e convidados.
4. [[Solucao-de-Problemas]]
