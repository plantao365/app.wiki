# Plugins: migração do SDK 1.x para 2.0

O kernel 2.0.0 troca **papel** por **permissão**. Plugin com `kernelApi` `^1.x` é recusado no install, com mensagem pedindo uma versão nova. Visão geral em [[Plugins]]; contrato em [[Plugins-Contrato]]; como o administrador concede as permissões em [[Papeis-e-Permissoes]].

## O que mudou

| 1.x | 2.0 |
| --- | --- |
| `ctx.auth.requireRole('member')` ou `'manager'` | `ctx.auth.requirePermission('<id>.recurso:ação')` |
| `c.get('user').role` | `c.get('user').permissions` (efetivas na equipe ativa) |
| `role` em rotas e menu do front | `permission` (padrão `plugin:use`) |
| `useRole()` | `usePermissions().can(...)` e `<Can permission="...">` |
| manifesto sem permissões | `permissions: [{ resource, action, label, description }]` |

## Passo a passo

1. Suba `kernelApi` para `^2.0.0` e a `version` do plugin; atualize `@plantao365/plugin-sdk` e `@plantao365/web-sdk` para `^2`.
2. Declare as permissões no manifesto. O kernel prefixa com o id: `contact:view` de `emergency-contacts` vira `emergency-contacts.contact:view`. `resource` e `action` em kebab-case, sem par repetido.
3. Servidor: troque `requireRole` por `requirePermission`. Só vale permissão declarada pelo próprio plugin: outra chave faz o `setup` falhar. Para decisões dentro do handler, leia `c.get('user').permissions`.
4. Front: troque `role` por `permission` em `routes` e `nav`; troque `useRole` por `usePermissions`/`<Can>`.
5. Convidado: `guestReadPaths` continua liberando leitura (GET/HEAD) a quem não tem `plugin:use`; a rota ainda exige a permissão do plugin, que o Admin concede ao papel Convidado se for o caso.
6. `npx plantao-plugin build`, `pack` e `install`.

```ts
// 1.x
router.get('/contacts', auth.requireRole('member'), handler);

// 2.0
router.get('/contacts', auth.requirePermission('meu-plugin.contact:view'), handler);
```

```tsx
// 1.x
{ path: 'new', component: ContactForm, role: 'manager' }

// 2.0
{ path: 'new', component: ContactForm, permission: 'meu-plugin.contact:create' }
```

## Depois de instalar

Declarar não concede acesso: só o Admin recebe as permissões novas. Em **Configuração > Papéis**, marque-as nos papéis que devem usá-las. Para reproduzir o comportamento do 1.x, conceda aos papéis Gestor e Membro o que antes era de gestor e de membro. Atualizar o plugin remove dos papéis as permissões que a versão nova deixou de declarar.
