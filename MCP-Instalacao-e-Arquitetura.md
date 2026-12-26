# MCP: instalação e arquitetura

Guia técnico do servidor MCP do Plantão365. Uso no dia a dia: [[MCP-Guia-de-Uso]].

> **Disponibilidade:** release candidate `2.17.0-rc.1` (imagens `ghcr.io/plantao365/app` e `app-api`), ainda sem versão final. Decisões: `docs/adr/0002-mcp-server.md` no repositório. Plugins exigem kernel **2.11.0**.

## Instalação

### Pré-requisitos

- Instalação publicada em **HTTPS** (obrigatório para o ChatGPT, que também precisa alcançá-la pela internet).
- `APP_BASE_URL` com a URL pública real: é o *issuer* do OAuth e a origem de `/mcp`.

### Variáveis

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `MCP_ENABLED` | `false` | liga `/mcp` e o OAuth |
| `MCP_PUBLIC_URL` | vazio | origem pública de `/mcp`, só quando a API **não** responde em `APP_BASE_URL` |

As tabelas são criadas pelas migrações ao subir a API (`AUTO_MIGRATE`).

### Docker Compose (básico ou imagem única)

No `.env`:

```bash
MCP_ENABLED=true
```

```bash
docker compose build && docker compose up -d
```

Imagem única: acrescente `-f docker-compose.single.yml`.

### Kubernetes

Em `deploy/k8s/configmap.yaml`, `MCP_ENABLED: "true"`, e aplique os manifests. O `ingress.yaml` já roteia os caminhos abaixo para a API.

### Proxy ou CDN próprios

Encaminhe à **API**, sem cache e preservando o header `Authorization`:

| Caminho | Uso |
| --- | --- |
| `/mcp` | servidor MCP |
| `/oauth/authorize`, `/oauth/register`, `/oauth/token` | OAuth |
| `/.well-known/oauth-*` | metadados |

`/oauth/consent` é tela do **front** e não deve ir para a API. Em instalação com CDN, inclua esses caminhos nas regras da CDN, além do Ingress.

### Verificar

```bash
curl https://plantao.suaempresa.com/.well-known/oauth-protected-resource/mcp
curl -i -X POST https://plantao.suaempresa.com/mcp
```

A primeira devolve JSON com `resource` igual a `https://plantao.suaempresa.com/mcp`. A segunda devolve **401** com o header `WWW-Authenticate`. HTML na resposta indica que o caminho está caindo no front.

### Desligar

`MCP_ENABLED=false` remove `/mcp` e o OAuth. As concessões ficam no banco e voltam a valer se religar, até expirarem.

## Arquitetura

```mermaid
sequenceDiagram
  participant C as Cliente MCP
  participant A as API (/mcp e OAuth)
  participant W as Front (consentimento)
  C->>A: POST /mcp sem token
  A-->>C: 401 + resource_metadata
  C->>A: metadados e POST /oauth/register
  C->>A: GET /oauth/authorize (PKCE S256)
  A-->>W: redireciona para /oauth/consent
  W->>A: POST /api/oauth/requests/:id (sessão e CSRF)
  A-->>C: código no redirect_uri
  C->>A: POST /oauth/token
  C->>A: POST /mcp com Bearer
  A->>A: GET interno na rota REST como o usuário
  A-->>C: resposta sem dados pessoais
```

- MCP **stateless** sobre HTTP (SDK `@modelcontextprotocol/server`): qualquer réplica atende, sem sessão fixa.
- Cada ferramenta despacha um `GET` para a rota REST já existente, com o usuário do token. A autorização continua sendo a da rota; `tools/list` só mostra o que o usuário tem permissão de usar.
- A API é o próprio *authorization server* (OAuth 2.1): cliente público, PKCE S256 obrigatório, registro dinâmico (RFC 7591), sem segredo de cliente.

### Segurança

| Item | Valor |
| --- | --- |
| Escopo | `plantao:read` |
| Código de autorização | 60 s, uso único |
| Pedido de consentimento | 10 min |
| Token de acesso | 1 h |
| Refresh token | 30 dias, com rotação; reuso revoga a concessão |
| Armazenamento | somente hash dos tokens |
| `redirect_uri` | `https`, ou `http` em loopback; comparação exata (porta livre em loopback) |
| Registro dinâmico | até 60 por hora por réplica; sem uso em 1 dia, é descartado |
| Corpo | 64 KiB em `/mcp`, 16 KiB no OAuth |
| `Origin` | navegador de origem não permitida recebe 403 |

- Tokens valem só para `/mcp` (audiência) e não servem na API REST. **Tokens de API** (contas de serviço) não valem em `/mcp` nem aprovam consentimento.
- Usuário desativado perde o acesso na requisição seguinte. Quem administra não revoga conexões alheias: desative o usuário ou desligue o MCP.
- Auditoria: `oauth.grant`, `oauth.revoke`, `plugin.mcp_enable`, `plugin.mcp_disable`. Cada chamada de ferramenta gera o log `mcp tool call` (usuário e ferramenta, sem argumentos).

### Ferramentas do core

| Ferramenta | Argumentos | Permissão |
| --- | --- | --- |
| `list_teams` | | `team:view` |
| `list_shifts` | `from`, `to` | `schedule:view` |
| `my_shifts` | `from`, `to` | `schedule:view-own` |
| `list_schedules` | | `schedule:view` |
| `get_schedule` | `scheduleId` | `schedule:view` |
| `list_holidays` | `year` | `holiday:view` |
| `list_unavailabilities` | | `unavailability:view-own` ou `view-team` |
| `my_balance` | `year` | `balance:view-own` |
| `team_balance` | `year` | `balance:view-team` |
| `list_swaps` | | `swap:view-own` ou `view-team` |

Todas aceitam `teamId`; sem ele, vale a equipe padrão do usuário. Datas em `AAAA-MM-DD`.

## Ferramentas de plugin

Opcional. O plugin só declara no manifesto rotas `GET` que já tem:

```json
"mcpTools": [
  {
    "name": "list_contacts",
    "description": "Contatos de emergência da equipe.",
    "path": "/contacts",
    "permission": { "resource": "contact", "action": "view" },
    "sharesContactData": true
  }
]
```

- Nome publicado: `<id do plugin>_<name>`; cada `:param` do `path` vira argumento.
- `permission` precisa constar em `permissions`; a rota continua fazendo a própria checagem.
- `sharesContactData: true` mantém e-mail e telefone. Matrícula e foto nunca saem.
- Não exige subir o `kernelApi`: apps anteriores ignoram o campo.
- Liga e desliga por plugin em **Plugins → Editar** (`PUT /api/plugins/:id/mcp`, permissão `plugin:enable`).

Telas de instalação e do liga e desliga: [[MCP-Guia-de-Uso]].

![Seção MCP na edição de um plugin](images/mcp-secao-ativo.png)

Contrato completo: [[Plugins-Contrato]] e `docs/plugins.md`.

## Limitações atuais

- Somente leitura.
- Sem Client ID Metadata Documents; só registro dinâmico.
- Fluxo com o ChatGPT ainda não validado com conta real.
