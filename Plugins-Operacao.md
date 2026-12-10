# Plugins: operação

Para quem administra a instância. Visão geral em [[Plugins]].

> Plugin executa código no servidor, com acesso ao banco, e o app **não verifica assinatura nem origem** do pacote. Quem tem `plugin:install` (de fábrica, Admin e Gestor) instala. Revise quem tem essa permissão, instale só pacotes de quem você conhece e proteja o token de instalação.

## Instalar um plugin

Nesta versão a instalação é **só manual**; a loja está desligada até a v3.

1. Em **Configuração › Plugins › Instalar de arquivo**, envie o `.p365` (até 10 MB) e clique **Revisar**. Não há `.sig` nem cadastro de chaves.
2. Na revisão, confira a **Compatibilidade** (versão do app e do kernel; pacote incompatível não instala), marque em **Acesso aos recursos do core** só o que você autoriza e veja as **Permissões oferecidas**. Marque **Habilitar após instalar** para ativar na mesma operação e confirme em **Aceito o risco, instalar**. Pela linha de comando, `plantao-plugin install ... --accept-risk` (veja [[Plugins-Guia-do-Autor]]) não mostra a revisão: sem `--grant-all`, nenhum acesso ao core é autorizado.
3. Na tela do plugin, ajuste a configuração e, se ainda não estiver, marque **Habilitado**. Menu e telas atualizam na aba que fez a ação; outras abas e usuários precisam recarregar a página.

![Revisão do pacote antes de instalar](images/plugin-upload-review.png)

![Confirmação do risco](images/plugin-upload-risk.png)

Para atualizar, use **Atualizar** na listagem (mesma revisão; a versão precisa ser maior que a instalada, senão 409 `not_newer`) ou instale o pacote novo pela CLI. Um plugin habilitado recebe a versão na hora. Sem lista de acessos, o que já foi autorizado e a nova versão ainda pede é mantido, e o que ela deixou de pedir é revogado.

## Loja (desligada até a v3)

A loja não aparece na tela, e a API responde `store_disabled` ao catálogo mesmo com `PLUGIN_CATALOG_URL` preenchida ([#73](https://github.com/plantao365/app/issues/73)). A segurança de instalação, loja e publicação é tratada em [#88](https://github.com/plantao365/app/issues/88).

`keygen`, `sign` e `catalog` da CLI servem só à loja, que o app 2.0.0 não consulta (e ele não verifica assinatura). A CLI já gera o índice que a loja vai consumir:

```sh
npx plantao-plugin keygen --out ~/.plantao365
npx plantao-plugin sign <id>-<versão>.p365 --key ~/.plantao365/plugin-signing.pem
npx plantao-plugin catalog <id>-<versão>.p365 --dir loja --repository https://github.com/<dono>/<repo>
```

O comando copia o pacote para `loja/packages/<id>/<versão>/` e atualiza `loja/catalog.json`. Quando a loja voltar, qualquer endereço HTTPS que sirva essa pasta funcionará como loja própria.

- Uma versão publicada não muda de conteúdo: publique um número novo.
- Para atualizar um índice já publicado, baixe o `catalog.json` atual antes de rodar o comando.
- Sirva o índice com cache curto; os pacotes podem ter cache longo.
- Para retirar uma versão, remova-a do `catalog.json`. Quem já instalou continua com ela.

## Variáveis da API

Todas são opcionais.

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `ENCRYPTION_KEY` | vazio | chave de criptografia de segredos para `ctx.crypto` (`1:<base64 de 32 bytes>`). Vazio: plugins que guardam credenciais ficam indisponíveis (ver [[Configuracao]]) |
| `PLUGIN_INSTALL_TOKEN` | vazio | token da CLI, mínimo de 32 caracteres. Vazio: só um gestor logado instala |
| `PLUGINS_DIR` | `<tmp>/plantao365-plugins` | cache local dos pacotes extraídos; precisa permitir escrita. A fonte é o banco |

## Implantação

Os arquivos Compose e os manifestos Kubernetes do repositório já trazem as variáveis, o roteamento de `/plugins-assets` no Ingress e o limite de 16 MB para a instalação (nginx e ingress-nginx). O corpo da instalação (base64) chega a 15 MB; acima disso a API responde 413 `payload_too_large`. Confira o que fica fora deles:

- com front em CDN, encaminhe `/plugins-assets/*` para a API, como `/api/*` e `/auth/*`; sem isso as telas dos plugins não carregam;
- proxy próprio na frente da API precisa aceitar corpo de até 16 MB em `/api`.

## API de administração

Mutações exigem o cabeçalho `X-Requested-With`.

A permissão de cada rota é a que a API exige (o Gestor de fábrica tem todas as de `plugin:*`).

| Método e caminho | Permissão | Efeito |
| --- | --- | --- |
| `GET /api/plugins/manifest` | `plugin:use` | plugins ativos, usado pelo front |
| `GET /api/plugins` | `plugin:view` | lista com status, erro e configuração |
| `GET /api/plugins/:id` | `plugin:view` | detalhe |
| `GET /api/plugins/core-access` | `plugin:view` ou `role:view` | acessos ao core por plugin (telas Plugins e Permissões) |
| `POST /api/plugins/inspect` | `plugin:install` | revisão prévia, sem gravar; corpo `{ "archive": "<base64>" }` |
| `POST /api/plugins` | `plugin:install` ou `Authorization: Bearer <PLUGIN_INSTALL_TOKEN>` | instala; corpo `{ "archive": "<base64>", "acceptRisk": true, "grants": ["schedule:read"] }` (`grants` opcional) |
| `POST /api/plugins/:id/update` | `plugin:install` | atualiza para uma versão maior; mesmo corpo |
| `POST /api/plugins/:id/enable` | `plugin:enable` | habilita |
| `POST /api/plugins/:id/disable` | `plugin:enable` | desabilita |
| `PUT /api/plugins/:id/settings` | `plugin:edit` | corpo `{ "settings": { ... } }` |
| `DELETE /api/plugins/:id` | `plugin:delete` | remove, mantendo os dados |
| `DELETE /api/plugins/:id?purge=true` | `plugin:delete` | remove **e apaga os dados**, sem volta |
| `GET /api/plugins/catalog` | `plugin:view` | loja desligada: responde 503 `store_disabled` |
| `POST /api/plugins/catalog/:id/install` | `plugin:install` | loja desligada: responde 503 `store_disabled` |

Todas as mudanças são auditadas (`plugin.install`, `plugin.enable`, `plugin.disable`, `plugin.settings`, `plugin.uninstall`); instalação por token aparece sem autor. A configuração dos plugins fica em texto no banco, visível a qualquer gestor e registrada na auditoria: não guarde segredos nela.

| Erro | HTTP | Causa |
| --- | --- | --- |
| `invalid_body` | 400 | corpo sem `archive` em base64 ou sem `acceptRisk: true` |
| `invalid_package` | 400 | pacote ilegível, grande demais ou reprovado no lint de estilo |
| `payload_too_large` | 413 | corpo acima de 15 MB |
| `incompatible_kernel` | 422 | `kernelApi` incompatível |
| `incompatible_app` | 422 | fora da faixa `plantao365` do manifesto |
| `invalid_grants` | 400 | acesso autorizado que o plugin não pede |
| `version_conflict` | 409 | mesma versão com outro conteúdo |
| `not_newer` | 409 | atualização com versão não maior que a instalada |
| `activation_failed` | 422 | migração, import ou `setup` falhou |
| `invalid_settings` | 422 | configuração fora do `settingsSchema` |
| `plugin_not_found` | 404 | plugin ou versão inexistente ou, nas rotas do plugin, inativo |
| `store_disabled` | 503 | loja desligada nesta versão |

## Deploy e réplicas

- Os pacotes ficam no banco; cada réplica extrai o seu em `PLUGINS_DIR`. Um pod novo recria o cache no boot.
- Mudanças feitas em uma réplica chegam às outras por `LISTEN/NOTIFY plugins_changed`. Se uma réplica perder o aviso (queda da conexão com o banco, por exemplo), reinicie-a.
- Uma réplica que falha ao recarregar apenas registra no log; o status no banco continua o da réplica de origem.
- Migrações de plugin rodam uma vez entre réplicas (advisory lock).
- Backup do banco cobre pacotes, configurações e os schemas `plugin_<id>`.

### Memória em atualizações

O Node não descarrega módulos: cada atualização sem reinício retém memória, aproximadamente o tamanho do bundle do servidor. Depois de várias atualizações, faça um reinício (no Kubernetes, `kubectl rollout restart deployment/plantao365-api -n plantao365`).

## Solução de problemas

**Plugin `failed`**: veja a mensagem na tela do plugin e os logs com o campo `pluginId`. Instale um pacote corrigido, se preciso, e habilite de novo.

**Telas do plugin não aparecem**: confira se está habilitado, recarregue a página e veja o console do navegador; `/plugins-assets/...` deve responder 200 com JavaScript, não o HTML do app.

**Eventos não processados**:

```sql
select d.plugin_id, e.type, d.status, d.attempts, d.next_attempt_at, d.last_error
from plugin_event_deliveries d
join domain_events e on e.id = d.event_id
where d.status <> 'processed'
order by e.seq desc
limit 50;
```

- `pending` com o plugin desabilitado: é processada quando ele voltar.
- `failed`: esgotou 5 tentativas. Depois de corrigir a causa, reenfileire (confira antes que o handler tolera repetição):

```sql
update plugin_event_deliveries
set status = 'pending', attempts = 0, next_attempt_at = now()
where plugin_id = '<id>' and status = 'failed';
```

**Hook sem efeito** (escala ou troca): hooks que falham ou passam de 5 s são ignorados; procure `Falha no hook` nos logs.
