# Papéis e permissões

O acesso ao Plantão365 é decidido por **permissões** (`recurso:ação`, por exemplo `holiday:create`), agrupadas em **papéis**. A API nega por padrão: quem não recebeu a permissão não vê a tela nem consegue chamar a rota. O catálogo vem do código e é atualizado sozinho quando o sistema sobe; ninguém cadastra permissão à mão. Matriz completa de cada papel no [repositório](https://github.com/plantao365/app/blob/main/docs/permissions.md).

## Papéis de fábrica

| Papel | Tipo | Regra |
| --- | --- | --- |
| Admin | sistema | Todas as permissões, inclusive as de plugins. Não pode ser editado nem excluído. |
| Convidado | sistema | Mínimo, somente leitura: calendário da escala publicada, feriados e horários. Vale para quem não tem papel. Não pode ser excluído. |
| Gestor | comum | O acesso do gestor das versões anteriores: escala, equipes, membros, feriados, férias, saldo, auditoria e plugins. |
| Membro | comum | O acesso do membro anterior: Plantão, Calendário, Trocas, Saldo, Perfil e plugins. |

Gestor e Membro podem ser editados ou excluídos como qualquer papel cadastrado. O usuário master tem o papel Admin.

## Onde o papel vale

O papel é **por equipe**: o vínculo de uma pessoa com a equipe carrega o papel dela naquela equipe (Gestor numa, Membro noutra). Admin, ou quem não tem equipe, recebe o papel direto no cadastro do usuário (papel global). As permissões de quem tem os dois são somadas. Mudou um papel? Vale na requisição seguinte; quem estiver com a tela aberta vê a mudança ao recarregar.

## Cadastrar um papel

Menu **Configuração > Papéis** (só quem tem `role:view`; por padrão o Admin).

1. **Novo papel**, informe nome e descrição.
2. Marque as permissões: ação a ação ou o recurso inteiro. As seções separam o core e cada plugin instalado.
3. **Salvar**. Um papel em uso não pode ser excluído: troque o papel de quem o usa antes.

**Configuração > Permissões** mostra o catálogo (recurso, ação, descrição, origem) e quais papéis concedem cada permissão, com busca e filtros.

![Matriz de permissões por papel](images/permissions-matrix.png)

![Acesso de plugins ao core](images/permissions-core-access.png)

## Atribuir um papel

Menu **Gestão > Equipes**, **Membros** da equipe: ao vincular uma pessoa, escolha o papel (o vínculo é um convite que ela aceita); para mudar depois, use **Editar** na linha do membro e **Salvar** (vale só naquela equipe). Quem tem esse papel passa a ver só o que ele permite: o menu esconde o que não é permitido e a API recusa a chamada com 403.

## Convidado

Quem entra pelo SSO sem convite e sem vínculo com equipe **não tem papel e entra como Convidado**. Um gestor pode vinculá-lo a uma equipe depois, e ele passa a ter o papel do vínculo. O Admin pode ampliar ou reduzir o Convidado como qualquer papel.

## Permissões de plugins

Um plugin declara as permissões que oferece e elas aparecem no catálogo com origem "Plugin <id>", por exemplo `emergency-contacts.contact:view`.

- **Declarar não concede acesso.** Só o Admin recebe automaticamente; para o resto, marque a permissão no papel (em **Configuração > Papéis**).
- Para usar as telas de um plugin o papel precisa de `plugin:use` **e** da permissão do plugin.
- **Instalar ou atualizar** sincroniza o catálogo: a permissão que a versão nova deixou de declarar sai dos papéis.
- **Desabilitar** inativa as permissões (ninguém as recebe); os vínculos dos papéis ficam. **Desinstalar** mantém os vínculos para uma reinstalação; a remoção com `purge` apaga catálogo e vínculos.

## Atualizando de uma versão anterior

A migração converte o acesso sem ação manual:

| Antes | Depois |
| --- | --- |
| gestor ou membro de uma equipe | papel Gestor ou Membro naquele vínculo |
| gestor ou membro sem equipe | papel global Gestor ou Membro |
| convidado | sem papel: Convidado |
| usuário master | Admin |

Cada pessoa mantém o acesso que tinha; o que é novo é poder criar papéis. Reverter a migração perde os papéis personalizados (quem os tinha cai no menor acesso): veja o repositório antes de reverter. Plugins feitos para o contrato 1.x precisam de versão nova: [[Plugins-Migracao-do-SDK]].

## Regras e cuidados

- Não é possível desativar o último Admin ativo.
- `MANAGER_EMAILS` recebe o papel Gestor; quem cria uma equipe entra nela como Gestor.
- Regras por registro seguem valendo além da permissão: só o destinatário responde uma troca, só quem pediu a cancela.
- Dar `plugin:install` a um papel permite executar código no servidor: conceda só a quem você confia.
