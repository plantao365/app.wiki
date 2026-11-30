# Plugins: arquitetura

> Disponível a partir da versão **2.0.0**. Contrato do kernel: `KERNEL_API_VERSION` **2.0.0**.

Um plugin adiciona telas, menus, tabelas, endpoints, assinantes de evento, jobs e ajustes de regra sem alterar o core, e é instalado com a aplicação no ar (hot install).

- [[Plugins-Guia-do-Autor]]: criar, empacotar, assinar e instalar um plugin.
- [[Plugins-Contrato]]: `PluginContext`, hooks, front, identidade visual e versionamento.
- [[Plugins-Operacao]]: instalação, chaves, configuração do servidor, API de administração, réplicas e solução de problemas.

Premissas: plugins são **código confiável**, sem sandbox (rodam no processo da API, com acesso ao banco), e cada instância tem o seu conjunto de plugins. A assinatura obrigatória garante a origem do pacote, não limita o que ele faz.

> **Qualquer gestor** instala plugins e cadastra chaves de publicadores, inclusive o gestor de uma única equipe, e a instalação vale para a instância inteira. Na prática, todo gestor pode executar código no servidor.

## O que fica no core

Escala, trocas, saldo, férias, feriados, equipes e auditoria. Funcionalidade opcional ou de um cliente vai como plugin, em repositório próprio. Se faltar um ponto de extensão, ele entra no kernel e a funcionalidade continua sendo plugin.

## Componentes

```mermaid
flowchart LR
  subgraph autor[Repositório do plugin]
    CLI[plantao-plugin<br/>build, pack, sign] --> PKG[pacote .p365 + .sig]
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
| Chaves confiáveis | `apps/api/src/plugins/keys.ts` | chaves de publicadores cadastradas na tela |
| Dispatcher | `apps/api/src/plugins/router.ts` | encaminha `/api/extensions/<id>/...` para o router do plugin ativo; senão, 404 `plugin_not_found` |
| Fan-out de eventos | `events/consumer.ts` + `plugins/deliveries.ts` | uma entrega por plugin assinante, com tentativas próprias |
| Assets | `apps/api/src/plugins/assets.ts` | serve o front do plugin ativo na mesma origem do app |
| `plugin-sdk` | `packages/plugin-sdk` | contrato do servidor, formato do pacote, lint de estilo e CLI |
| `web-sdk` | `packages/web-sdk` | tokens CSS, componentes e contrato do front |
| Kernel web | `apps/web/src/plugins` | carrega os remotes e monta rotas, menu e slots, com isolamento de erro |

## Pacote assinado

O pacote `<id>-<versão>.p365` é um JSON compactado com gzip contendo o formato, o manifesto e os arquivos em base64 (`server/`, `web/`, `migrations/`). Limites: 10 MB compactado e 50 MB descompactado.

A assinatura (`.p365.sig`) é **Ed25519** sobre os bytes do pacote. A API aceita o pacote se uma destas chaves validar a assinatura: as cadastradas em **Configuração › Plugins › Chaves** ou as de `PLUGIN_PUBLIC_KEYS`. Sem nenhuma, a instalação é recusada. A conferência acontece só no install: remover uma chave não afeta plugins já instalados.

## Instalação

Nesta versão a instalação é só manual: **Instalar de arquivo**, que avisa do risco e pede confirmação, ou a CLI, que não pede. A tela **Configuração › Plugins** tem as abas **Instalados** e **Chaves**.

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
  A->>A: confere sha256, assinatura, id e versão
  A-->>G: instalado (falta habilitar)
```

A API só baixa pacotes da mesma origem do índice, sem seguir redirecionamento e com limite de tamanho.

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
| **install** | confere assinatura, formato, lint de estilo e compatibilidade com o kernel; grava o pacote no banco. Plugin já habilitado recebe a nova versão na hora |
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
- Tabelas do kernel: `plugins`, `plugin_packages` e `plugin_event_deliveries` (migração `0024_plugins`) e `plugin_trusted_keys` (`0025_plugin_trusted_keys`).

## Diferenças em relação à ADR e ao plano original

A [ADR 0001](https://github.com/plantao365/app/blob/main/docs/adr/0001-microkernel-plugins.md) registra a decisão. O que foi entregue difere nestes pontos; vale esta wiki:

| Planejado | Entregue |
| --- | --- |
| pacote `.tgz` | `.p365` (JSON + gzip) |
| rotas do plugin em `/api/plugins/<id>` | `/api/extensions/<id>`; `/api/plugins` é a administração |
| tabela `domain_event_deliveries` e coluna `schema_migrations.scope` | `plugin_event_deliveries`; escopo como prefixo no nome da migração |
| notificações do core como assinante `core.notifications` | os handlers do core seguem como antes; o fan-out vale para plugins |
| `JobScheduler` único e lembretes como plugin interno | jobs do core iniciados em `index.ts`; só os de plugin passam pelo kernel |
| `permissions` e `slots` no manifesto, checagem de peer deps no install | `permissions` existem no manifesto ([[Papeis-e-Permissoes]]); `slots` ficam no front (`definePluginWeb`); sem checagem de peer deps no install |
| administração por gestor com `canManagePlugins` | qualquer gestor, sem flag (e o token de instalação, só para instalar) |
| plugin com erro repetido vira `failed` | só falha de ativação |
| slots `member.form.sections` e `dashboard.widgets` | quatro slots: `home`, `schedule.toolbar`, `my-schedule.aside`, `profile.sections` |

## Release 2.0.0

A arquitetura de plugins muda contratos internos, por isso a versão é **major**. O contrato do kernel (`KERNEL_API_VERSION`) tem numeração própria, independente da versão do app: veja [[Plugins-Contrato]].
