# Plugins: contrato

Contrato do kernel **2.0.0** (vindo do 1.x: [[Plugins-Migracao-do-SDK]]), nos pacotes `@plantao365/plugin-sdk` (servidor) e `@plantao365/web-sdk` (front). Visão geral em [[Plugins]].

## Manifesto (`plantao365.plugin.json`)

| Campo | Descrição |
| --- | --- |
| `id` | minúsculas, números e hífen, começando por letra (2 a 40 caracteres); reservados: `catalog`, `keys`, `manifest`, `store`, `upload` |
| `name`, `version`, `description` | nome exibido, semver e descrição (até 500 caracteres) |
| `kernelApi` | faixa aceita, sempre `^MAJOR.MINOR.PATCH` |
| `permissions` | permissões que o plugin oferece ao cadastro de papéis: `[{ resource, action, label, description }]`; o kernel publica `<id>.<resource>:<action>`. Declarar não concede acesso: só o Admin as recebe, o resto é configurado nos papéis ([[Papeis-e-Permissoes]]) |
| `guestReadPaths` | rotas do plugin que o convidado pode ler (GET/HEAD), ex.: `/contacts/:id`; até 20 |
| `settingsSchema` | objeto plano com campos `string`, `number`, `integer` ou `boolean`; aceita `title`, `description`, `enum`, `default`, `minimum`, `maximum`, `maxLength`, `format: email\|uri` e `required` |
| `server`, `web`, `styleCheck` | acrescentados pela CLI no build |

## Servidor: `definePlugin({ setup(ctx), teardown? })`

| `ctx` | Uso |
| --- | --- |
| `id`, `version`, `schema`, `settings` | identificação, schema `plugin_<id>` e configuração salva |
| `router` | rotas em `/api/extensions/<id>/...` |
| `auth.requireAuth()`, `auth.requirePermission(...)` | permissão declarada no manifesto (`<id>.recurso:ação`); 401 sem sessão, 403 sem ela |
| `db`, `withSchema(fn)` | SQL com `postgres.js`; `withSchema` abre transação com `search_path` no schema do plugin |
| `logger` | logger com `pluginId` e `pluginVersion` |
| `audit(tx, entry)` | grava no `audit_log`; a ação recebe o prefixo `<id>.` |
| `events.publish(tx, name, payload, opts?)` | publica `<id>.<name>` na transação |
| `events.subscribe(type, handler)` | assina evento do core ou de outro plugin (um handler por tipo) |
| `enqueueEmail(tx, email)` | e-mail pela outbox, no layout do core; o plugin envia só texto |
| `jobs.register({ name, intervalMs, run })` | job periódico (mínimo 1 s), sem sobreposição |
| `hooks.rotation.prepare(hook)` | ajustes na geração da escala |
| `hooks.swaps.beforeAction(hook)` | veto de ações de troca |
| `scheduleImpact.run(tx, trigger, opts?)` | regra core de impacto em escala publicada |

### Rotas

A requisição chega depois de sessão, CSRF, bloqueio de convidado e equipe ativa; `c.get('user')` e `c.get('teamId')` estão disponíveis.

> **Autorização é por rota.** `user` pode ser nulo: toda rota precisa de `ctx.auth.requireAuth()` ou `ctx.auth.requirePermission(...)`.

Erro não tratado responde 500 `plugin_error`. Ação de gestor que altera dados grava `ctx.audit` na mesma transação.

### Eventos

Eventos do core disponíveis:

`schedule.generated`, `schedule.published`, `schedule.impact`, `shift.changed`, `shifts.recalculated`, `swap.requested`, `swap.accepted`, `swap.declined`, `swap.cancelled`, `swap.approved`, `swap.rejected`, `unavailability.conflict`, `balance.adjusted`, `team.member_added`, `team.member_updated`, `team.member_removed`, `user.invited`, `user.activated`, `user.deactivated`.

- Cada plugin assinante ganha a própria entrega: a falha de um não reprocessa os outros.
- O handler roda na transação que marca a entrega como processada. Efeitos fora do banco precisam ser idempotentes.
- Erro: até 5 tentativas, com espera a partir de 30 s dobrando até 30 min; depois a entrega fica `failed`.
- A entrega é criada para os plugins **ativos quando o evento é processado**. Eventos processados com o plugin desabilitado não são entregues depois; entregas já criadas aguardam o plugin voltar.

### Hooks

- **`rotation.prepare`**: assíncrono, recebe `{ teamId, from, to, memberIds }`, carrega os dados e devolve `{ eligible?, penalty? }`, funções puras e síncronas. `eligible` retornando `false` é regra rígida; `penalty` é branda (2 equivale a uma preferência violada).
- **`swaps.beforeAction`**: recebe a ação (accept, decline, cancel, approve, reject), a troca e o autor. Devolver uma mensagem em pt-BR bloqueia com 422 `swap_blocked`; o primeiro veto vence.
- Cada hook roda em savepoint com limite de 5 s. Se falhar, é ignorado e registrado no log: a geração e a troca continuam. Não dependa de um hook para uma regra que nunca pode ser violada.

### Impacto em escala publicada

Toda mutação do plugin que pode invalidar plantões publicados chama `ctx.scheduleImpact.run(tx, { actorId, teamId, dates, removed? }, { confirmed })` dentro da transação (`teamId: null` vale para todas as equipes).

Havendo impacto sem `confirmed`, a chamada lança erro e a API responde 409; o front reenvia com `?confirmImpact=true`. Repasse esse parâmetro em `confirmed` e devolva o retorno como `scheduleImpact` na resposta.

## Front: `definePluginWeb({ routes, nav, slots })`

| Contribuição | Descrição |
| --- | --- |
| `routes` | `{ path, component, permission? }`, servidas em `/ext/<id>/<path>`; permissão padrão: `plugin:use` |
| `nav` | `{ label, path?, icon?, group, permission? }`; grupo `schedule` ou `admin`; `icon` são dados `d` de paths SVG 24x24 em traço |
| `slots` | `home` (a partir do kernel `1.2.0`), `schedule.toolbar`, `my-schedule.aside`, `profile.sections` |

O conteúdo de `home` aparece abaixo da marca do app na tela inicial (`/home`), para todos os papéis; use `<Can>` para restringir.

Serviços: `api` (cliente HTTP com CSRF, equipe ativa, toasts e confirmação de impacto), `pluginApi(id)` para montar o caminho `/api/extensions/<id>/...`, `toast`, `usePermissions`/`<Can>` e `useActiveTeam`.

`react`, `react-dom`, `react-router` e o `web-sdk` são compartilhados com o app como singletons do Module Federation: o plugin precisa de versões compatíveis com as do app. Uma falha no plugin mostra mensagem no lugar dele, sem derrubar a tela.

## Identidade visual (obrigatória)

Um plugin instalado precisa parecer nativo.

- **Componentes** do `web-sdk`: `PluginPage`, `PageHeader`, `FilterBar` (com `normalizeSearch`), `EmptyState`, `FormPage`, `FormSection`, `FormActions`, `Breadcrumb`, `ConfirmDialog`, `InfoDialog`, `Pagination`; tabelas com `ui-table-wrap` / `ui-table`.
- **Padrão de telas** do app: listagem somente leitura e formulário em rota própria; excluir só com confirmação.
- **Tokens**: só os semânticos (`--bg`, `--surface`, `--text`, `--muted`, `--accent`, `--danger`...); propriedades próprias com prefixo `--plg-`.
- **E-mails** só por `ctx.enqueueEmail`.

O lint de estilo reprova no build e o kernel confere de novo no install:

- seletor fora do escopo `.plg-<id>` (inclui `body`, `:root`, tag solta e classe do host);
- `!important`;
- cor fixa (hex, `rgb()`, `oklch()`...);
- redefinição de token;
- `@import`, `@font-face` e `url()` remoto.

Pacote com front sem `styleCheck: "passed"` é recusado. Checklist completo no [README do web-sdk](https://github.com/plantao365/app/blob/main/packages/web-sdk/README.md).

## Versionamento (`KERNEL_API_VERSION`)

O kernel instala o plugin se o **major** for igual e o kernel for **igual ou mais novo** que o pedido. Kernel `1.2.0` aceita `^1.0.0`, `^1.1.0` e `^1.2.0`; recusa `^1.3.0` e `^2.0.0`. A checagem acontece no install; após atualizar o app com mudança de major do kernel, instale versões novas dos plugins.

| Mudança | Exemplos |
| --- | --- |
| patch | correção sem mudar o contrato |
| minor | só adição compatível: campo em `ctx`, slot, evento, campo opcional no manifesto, campo novo no payload de evento |
| major | remover ou mudar assinatura em `ctx`, mudar payload de evento do core, campo obrigatório novo no manifesto, formato do pacote |

Ao mudar o contrato, atualize juntos: `KERNEL_API_VERSION` (`apps/api/src/plugins/types.ts`), o comentário de versão do `plugin-sdk`, o `kernelApi` do template da CLI e o do plugin de referência.
