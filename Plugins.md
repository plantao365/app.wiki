# Plugins: arquitetura

> Disponível a partir da versão **2.0.0**. Contrato do kernel: `KERNEL_API_VERSION` **2.5.0** (histórico de versões em [[Plugins-Contrato]]).

Um plugin adiciona telas, menus, tabelas, endpoints, assinantes de evento, jobs e ajustes de regra sem alterar o core, e é instalado com a aplicação no ar (hot install).

- [[Plugins-Guia-do-Autor]]: criar, empacotar e instalar um plugin.
- [[Plugins-Contrato]]: `PluginContext`, hooks, front, identidade visual e versionamento.
- [[Plugins-Operacao]]: instalação, configuração do servidor, API de administração, réplicas e solução de problemas.

Premissas: plugins são **código confiável**, sem sandbox (rodam no processo da API, com acesso ao banco), e cada instância tem o seu conjunto de plugins. O app **não verifica assinatura** de pacote nem mantém chaves de publicadores: a barreira é o aceite explícito do risco na instalação.

> **Quem tem `plugin:install`** (de fábrica, Admin e Gestor, inclusive o gestor de uma única equipe) instala plugins, e a instalação vale para a instância inteira. Na prática, esse papel pode executar código no servidor: conceda só a quem você confia.

## O que fica no core

Escala, trocas, saldo, férias, feriados, equipes e auditoria. Funcionalidade opcional ou de um cliente vai como plugin, em repositório próprio. Se faltar um ponto de extensão, ele entra no kernel e a funcionalidade continua sendo plugin.

## Componentes

```mermaid
flowchart LR
  subgraph autor[Repositório do plugin]
    CLI[plantao-plugin<br/>build, pack, install] --> PKG[pacote .p365]
  end
  PKG -->|POST /api/plugins| REG

  subgraph api[API]
    REG[PluginRegistry] --> DISP["dispatcher<br/>/api/extensions/&lt;id&gt;"]
    REG --> HOOKS[hooks de escala e trocas]
    REG --> JOBS[jobs do plugin]
    EVT[worker de eventos do core] -->|fan-out| DEL[worker de entregas]
    ASSETS["/plugins-assets"]
  end

  subgraph db[PostgreSQL]
    TAB[(plugins, plugin_packages,<br/>plugin_event_deliveries)]
    SCH[(schema plugin_&lt;id&gt;)]
  end

  REG --- TAB
  REG -->|migrações| SCH
  DEL --- TAB

  subgraph web[Front]
    HOST[PluginProvider] -->|Module Federation| REMOTE[remote do plugin:<br/>rotas, menu, slots]
  end
  HOST -->|GET /api/plugins/manifest| REG
  REMOTE --> ASSETS
```

| Peça | Onde | Papel |
| --- | --- | --- |
| `PluginRegistry` | `apps/api/src/plugins/registry.ts` | instala, ativa, desativa e remove; guarda em memória o que cada plugin registrou |
| Loja | `apps/api/src/plugins/store.ts` | lê o catálogo e baixa a versão escolhida (desligada até a v3) |
| Acesso ao core | `apps/api/src/plugins/core-access.ts` | escopos de `ctx.core` (`requires` do manifesto) autorizados na instalação |
| Dispatcher | `apps/api/src/plugins/router.ts` | encaminha `/api/extensions/<id>/...` para o router do plugin ativo; senão, 404 `plugin_not_found` |
| Fan-out de eventos | `events/consumer.ts` + `plugins/deliveries.ts` | uma entrega por plugin assinante, com tentativas próprias |
| Assets | `apps/api/src/plugins/assets.ts` | serve o front do plugin ativo na mesma origem do app |
| `plugin-sdk` | `packages/plugin-sdk` | contrato do servidor, formato do pacote, lint de estilo e CLI |
| `web-sdk` | `packages/web-sdk` | tokens CSS, componentes e contrato do front |
| Kernel web | `apps/web/src/plugins` | carrega os remotes e monta rotas, menu e slots, com isolamento de erro |

## Pacote

O pacote `<id>-<versão>.p365` é um JSON compactado com gzip contendo o formato, o manifesto e os arquivos em base64 (`server/`, `web/`, `migrations/`). Limites: 10 MB compactado e 50 MB descompactado.

Não há assinatura (`.sig`) nem chaves confiáveis: o pacote é aceito se o formato, o lint de estilo e a compatibilidade (`kernelApi` e, se declarada, a faixa `plantao365`) passarem. Assinatura e restrição de papel ficam para o milestone "Marketplace de plugins" ([#88](https://github.com/plantao365/app/issues/88)).

## Instalação

Nesta versão a instalação é só manual. Em **Configuração › Plugins › Instalar de arquivo** o gestor envia o `.p365` e vê uma **revisão** antes de instalar (`POST /api/plugins/inspect`, que não grava nada): compatibilidade com o app e o kernel, os acessos ao core que o plugin pede (cada um é marcado ou não) e as permissões que ele oferece aos papéis. Depois confirma o aceite do risco. Pela CLI, `--accept-risk` é obrigatório e `--grant-all` autoriza todos os acessos pedidos em `requires`; pela API, `acceptRisk: true`.

## Loja (desligada até a v3)

A loja não aparece na tela e o catálogo da API responde `store_disabled` ([#73](https://github.com/plantao365/app/issues/73); segurança em [#88](https://github.com/plantao365/app/issues/88)). O desenho abaixo já está no código, para quando ela for religada: uma loja estática, um `catalog.json` com os pacotes ao lado, servido por HTTPS.

```mermaid
sequenceDiagram
  participant G as Gestor
  participant A as API
  participant L as Loja
  G->>A: abre a aba Loja
  A->>L: GET catalog.json (cache de 5 min)
  G->>A: instala plugin e versão
  A->>L: baixa o pacote
  A->>A: confere sha256, id e versão
  A-->>G: instalado (falta habilitar)
```

A API só baixa pacotes da mesma origem do índice, sem seguir redirecionamento e com limite de tamanho. Antes de religar a loja é preciso repor a verificação de assinatura no install, que hoje o kernel não faz.

## Ciclo de vida

```mermaid
stateDiagram-v2
  [*] --> installed: install
  installed --> enabled: enable
  enabled --> disabled: disable
  disabled --> enabled: enable
  installed --> failed: falha ao ativar
  disabled --> failed: falha ao ativar
  enabled --> failed: falha em upgrade, configuração ou boot
  failed --> enabled: enable com sucesso
  failed --> disabled: disable
```

| Operação | O que acontece |
| --- | --- |
| **install** | confere formato, lint de estilo e compatibilidade com o kernel e com o app; grava o pacote e os acessos ao core autorizados. Plugin já habilitado recebe a nova versão na hora |
| **enable** | extrai o pacote em `PLUGINS_DIR`, aplica as migrações no schema `plugin_<id>`, importa o servidor, executa `setup` (limite de 10 s) e inicia os jobs |
| **disable** | tira rotas, hooks e assinaturas, para os jobs e chama `teardown` |
| **configuração** | valida contra o `settingsSchema` e reativa o plugin ativo |
| **uninstall** | desativa e apaga o registro, os pacotes e as entregas. O schema do plugin é **mantido** |
| **uninstall com purge** | também faz `drop schema ... cascade` e apaga o histórico de migrações do plugin (os `down.sql` não são executados). Não há como desfazer |

Reinstalar a mesma versão só é aceito com conteúdo idêntico (`version_conflict` caso contrário). Instalar um pacote de uma versão anterior volta para ela, mas **não** reverte migrações.

### Falhas

- Falha ao ativar (instalação de plugin habilitado, enable, configuração ou boot) deixa o plugin `failed`, com a mensagem em `error`. O core continua no ar.
- No boot só os plugins `enabled` são carregados; um `failed` precisa ser habilitado de novo.
- Erro em hook, job, rota ou evento é registrado no log e **não** muda o status do plugin.

## Dados

- Cada plugin cria tabelas no schema `plugin_<id>` (hífens viram `_`), pelas migrações do pacote.
- As migrações aparecem em `schema_migrations` com o prefixo `plugin:<id>/`.
- Tabelas do kernel: `plugins`, `plugin_packages` e `plugin_event_deliveries` (migração `0024_plugins`) e `plugin_core_grants` (`0028_plugin_core_grants`, acessos ao core autorizados). A tabela `plugin_trusted_keys` (`0025`) segue no esquema, sem uso, reservada ao marketplace.

## Diferenças em relação à ADR e ao plano original

A [ADR 0001](https://github.com/plantao365/app/blob/main/docs/adr/0001-microkernel-plugins.md) registra a decisão. O que foi entregue difere nestes pontos; vale esta wiki:

| Planejado | Entregue |
| --- | --- |
| pacote `.tgz` | `.p365` (JSON + gzip), sem assinatura |
| rotas do plugin em `/api/plugins/<id>` | `/api/extensions/<id>`; `/api/plugins` é a administração |
| tabela `domain_event_deliveries` e coluna `schema_migrations.scope` | `plugin_event_deliveries`; escopo como prefixo no nome da migração |
| notificações do core como assinante `core.notifications` | os handlers do core seguem como antes; o fan-out vale para plugins |
| `JobScheduler` único e lembretes como plugin interno | jobs do core iniciados em `index.ts`; só os de plugin passam pelo kernel |
| `permissions` e `slots` no manifesto, checagem de peer deps no install | `permissions` existem no manifesto ([[Papeis-e-Permissoes]]); `slots` ficam no front (`definePluginWeb`); sem checagem de peer deps no install |
| administração por gestor com `canManagePlugins` | permissões `plugin:view`, `plugin:install`, `plugin:enable`, `plugin:edit` e `plugin:delete` ([[Papeis-e-Permissoes]]); o token de instalação vale só para instalar |
| plugin com erro repetido vira `failed` | só falha de ativação |
| slots `member.form.sections` e `dashboard.widgets` | quatro slots: `home`, `schedule.toolbar`, `my-schedule.aside`, `profile.sections` |

## Release 2.0.0

A arquitetura de plugins muda contratos internos, por isso a versão é **major**. O contrato do kernel (`KERNEL_API_VERSION`) tem numeração própria, independente da versão do app (hoje 2.5.0): veja [[Plugins-Contrato]].

O core publica `@plantao365/plugin-sdk` e `@plantao365/web-sdk` no GitHub Packages a cada release. O plugin de referência é o [emergency-contacts-plugin](https://github.com/plantao365/emergency-contacts-plugin).
