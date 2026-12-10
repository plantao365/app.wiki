# Plugins: guia do autor

Passo a passo para criar um plugin. Referência completa em [[Plugins-Contrato]]; exemplo real em [emergency-contacts-plugin](https://github.com/plantao365/emergency-contacts-plugin) (tabela própria, listagem e formulário, item de menu, slot no perfil, assinante de evento e job).

## 1. Pré-requisitos

- Node 22 ou superior.
- Acesso ao GitHub Packages, onde `plugin-sdk` e `web-sdk` são publicados a cada release. Crie um `.npmrc` com um token com `read:packages` (não versione o token):

```ini
@plantao365:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```

- Uma instância do Plantão365 2.0.0 ou superior; para instalar pela CLI ela precisa de `PLUGIN_INSTALL_TOKEN` (veja [[Plugins-Operacao]]).

## 2. Criar o projeto

```sh
npm install -D @plantao365/plugin-sdk
npx plantao-plugin create meu-plugin
cd meu-plugin
npm install
```

| Arquivo | Papel |
| --- | --- |
| `plantao365.plugin.json` | manifesto |
| `server/index.ts` | `definePlugin({ setup(ctx) { ... } })` |
| `web/index.tsx` | `definePluginWeb({ routes, nav, slots })` |
| `web/styles.css` | estilos sob `.plg-<id>` |
| `web/vite.config.ts` | remote Module Federation |
| `migrations/NNNN_nome.up.sql` / `.down.sql` | tabelas no schema `plugin_<id>` |

## 3. Servidor

```ts
import { definePlugin } from '@plantao365/plugin-sdk';

export default definePlugin({
  setup(ctx) {
    ctx.router.get('/notes', ctx.auth.requireAuth(), async (c) => {
      const notes = await ctx.withSchema((tx) => tx`select id, body from notes order by id`);
      return c.json({ notes });
    });
  },
});
```

- Toda rota declara `requireAuth` ou `requirePermission('<id>.recurso:ação')`; as permissões ficam no manifesto (`permissions`). Vindo do SDK 1.x? Veja [[Plugins-Migracao-do-SDK]].
- `hono` e `postgres` ficam fora do bundle e o pacote é instalado sem `node_modules`: importe deles apenas tipos (`import type`) e use o que vem no `ctx`.
- Nunca edite uma migração já publicada.
- Mutação que afeta a escala chama `ctx.scheduleImpact.run`.
- Para ler dados do core (plantões publicados, membros), declare `requires` no manifesto (`schedule:read`, `members:read`, `members:email`, `crypto:encrypt`, `crypto:decrypt`): o administrador autoriza cada acesso na instalação e, sem ele, `ctx.core.schedule` e `ctx.core.members` não existem e `ctx.crypto.encrypt`/`decrypt` lançam `crypto_not_granted`. Para limitar a versão do app, use `plantao365` (ex.: `">=2.0.0 <3.0.0"`). Detalhes em [[Plugins-Contrato]].

## 4. Front

```tsx
import { definePluginWeb, PluginPage } from '@plantao365/web-sdk';
import './styles.css';

function Home() {
  return (
    <PluginPage title="Notas" description="Notas da equipe.">
      <p className="greeting">Olá</p>
    </PluginPage>
  );
}

export default definePluginWeb({
  routes: [{ path: '', component: Home }],
  nav: [{ label: 'Notas', group: 'schedule', icon: ['M12 3v18', 'M3 12h18'] }],
});
```

Não altere o `root` absoluto nem a lista `shared` do `web/vite.config.ts`: sem eles o plugin carrega uma cópia própria do React e os hooks quebram. Siga as regras de identidade visual de [[Plugins-Contrato]].

## 5. Build e pacote

```sh
npx plantao-plugin build                                   # servidor, front e lint de estilo
npx plantao-plugin pack                                    # meu-plugin-0.1.0.p365
```

O app 2.0.0 **não verifica assinatura** de pacote e não tem chaves confiáveis. `keygen`, `sign` e `catalog` da CLI servem só à loja, desligada até a v3.

## 6. Instalar e habilitar

```sh
npx plantao-plugin install meu-plugin-0.1.0.p365 --url https://plantao.exemplo --token "$PLANTAO365_PLUGIN_TOKEN" --accept-risk
```

O `install` envia só o `.p365`, usa o `PLUGIN_INSTALL_TOKEN` do servidor e exige `--accept-risk`; `--grant-all` autoriza os acessos ao core pedidos em `requires` (sem ele, nenhum é autorizado). Sem token, um gestor envia o `.p365` em **Instalar de arquivo**, que mostra a revisão (compatibilidade, acessos ao core e permissões), pede o aceite do risco e permite **Habilitar após instalar**. Depois, abra o plugin em **Configuração › Plugins**, configure e, se ainda não estiver, marque **Habilitado**. Menu e telas atualizam na aba que fez a ação; outras abas e usuários (e quem instalou pela CLI) precisam recarregar a página.

## 7. Atualizar

Suba a `version` no manifesto, repita build, pack e install. Com o plugin habilitado, a nova versão entra na hora, sem reiniciar a API. Se ela falhar ao ativar, o plugin fica `failed`: instale um pacote corrigido e habilite de novo.

## 8. Distribuir

A loja está desligada até a v3 ([#73](https://github.com/plantao365/app/issues/73)). Entregue o `.p365` a quem administra a instância, que instala manualmente (veja [[Plugins-Operacao]]).

## Checklist de publicação

- [ ] `kernelApi` (e, se usar, `plantao365`) compatível com a instância.
- [ ] Acessos ao core só os necessários em `requires`, cada um com `reason`.
- [ ] Rotas com permissão declarada (e no manifesto) e auditoria nas mutações.
- [ ] Migrações com `up` e `down`.
- [ ] Handlers de evento tolerantes a nova tentativa.
- [ ] Telas conferidas nos temas claro e escuro, em desktop e mobile.
- [ ] `version` nova a cada pacote publicado.
