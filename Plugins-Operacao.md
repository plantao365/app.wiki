# Plugins: operação

Para quem administra a instância. Visão geral em [[Plugins]].

> Plugin executa código no servidor, com acesso ao banco, e **qualquer gestor** pode instalar e cadastrar chaves. Revise quem tem o papel de gestor, confie apenas em chaves de quem você conhece e proteja o token de instalação.

## Usar a loja

1. Em **Configuração › Plugins › Chaves**, cadastre a chave pública do publicador (a da loja oficial já vem no app, quando publicada).
2. Em **Loja**, abra o plugin, escolha a versão e clique em **Instalar**. Versões incompatíveis com o kernel ficam indisponíveis.
3. Na tela do plugin, ajuste a configuração e marque **Habilitado**. Quem já está com o app aberto precisa recarregar a página.

Atualizar é instalar a versão nova pela Loja: um plugin habilitado a recebe na hora. Para um pacote fora da loja, use **Instalados › Instalar de arquivo** com o `.p365` e o `.sig` (até 10 MB).

## Loja própria

Qualquer endereço HTTPS que sirva a pasta gerada pela CLI funciona:

```sh
npx plantao-plugin sign <id>-<versão>.p365 --key plugin-signing.pem
npx plantao-plugin catalog <id>-<versão>.p365 --dir loja --repository https://github.com/<dono>/<repo>
```

O comando copia o pacote para `loja/packages/<id>/<versão>/` e atualiza `loja/catalog.json`. Publique a pasta, aponte `PLUGIN_CATALOG_URL` para o `catalog.json` e cadastre a chave pública nas instâncias.

- Uma versão publicada não muda de conteúdo: publique um número novo.
- Para atualizar um índice já publicado, baixe o `catalog.json` atual antes de rodar o comando.
- Sirva o índice com cache curto; os pacotes podem ter cache longo.
- Para retirar uma versão, remova-a do `catalog.json`. Quem já instalou continua com ela.

## Variáveis da API

Todas são opcionais.

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `PLUGIN_CATALOG_URL` | loja oficial | índice da loja; `off` desliga |
| `PLUGIN_PUBLIC_KEYS` | vazio | chaves públicas Ed25519 confiáveis além da loja oficial e das cadastradas na tela, separadas por vírgula. Chave de outro tipo impede a API de subir |
| `PLUGIN_INSTALL_TOKEN` | vazio | token da CLI, mínimo de 32 caracteres. Vazio: só um gestor logado instala |
| `PLUGINS_DIR` | `<tmp>/plantao365-plugins` | cache local dos pacotes extraídos; precisa permitir escrita. A fonte é o banco |

## Implantação

Os arquivos Compose e os manifestos Kubernetes do repositório já trazem as variáveis, o roteamento de `/plugins-assets` no Ingress e o limite de 16 MB para a instalação (nginx e ingress-nginx). Confira o que fica fora deles:

- com front em CDN, encaminhe `/plugins-assets/*` para a API, como `/api/*` e `/auth/*`; sem isso as telas dos plugins não carregam;
- proxy próprio na frente da API precisa aceitar corpo de até 16 MB em `/api`;
- a API precisa acessar por HTTPS o endereço da loja; sem internet, use `PLUGIN_CATALOG_URL=off` e instale de arquivo.

## API de administração

Mutações exigem o cabeçalho `X-Requested-With`.

| Método e caminho | Quem | Efeito |
| --- | --- | --- |
| `GET /api/plugins/manifest` | usuário autenticado | plugins ativos, usado pelo front |
| `GET /api/plugins` | gestor | lista com status, erro e configuração |
| `GET /api/plugins/:id` | gestor | detalhe |
| `POST /api/plugins` | gestor ou `Authorization: Bearer <PLUGIN_INSTALL_TOKEN>` | instala; corpo `{ "archive": "<base64>", "signature": "<base64>" }` |
| `POST /api/plugins/:id/enable` | gestor | habilita |
| `POST /api/plugins/:id/disable` | gestor | desabilita |
| `PUT /api/plugins/:id/settings` | gestor | corpo `{ "settings": { ... } }` |
| `DELETE /api/plugins/:id` | gestor | remove, mantendo os dados |
| `DELETE /api/plugins/:id?purge=true` | gestor | remove **e apaga os dados**, sem volta |
| `GET /api/plugins/catalog` | gestor | plugins da loja, com versão instalada e atualização |
| `POST /api/plugins/catalog/:id/install` | gestor | instala da loja; corpo `{ "version": "1.0.0" }` |
| `GET /api/plugins/keys` | gestor | chaves cadastradas |
| `POST /api/plugins/keys` | gestor | cadastra; corpo `{ "name": "...", "publicKey": "<base64>" }` |
| `PUT /api/plugins/keys/:keyId` | gestor | renomeia; corpo `{ "name": "..." }` |
| `DELETE /api/plugins/keys/:keyId` | gestor | remove a chave |

Todas as mudanças são auditadas (`plugin.install`, `plugin.enable`, `plugin.disable`, `plugin.settings`, `plugin.uninstall`, `plugin.key.add`, `plugin.key.rename`, `plugin.key.remove`); instalação por token aparece sem autor. A configuração dos plugins fica em texto no banco, visível a qualquer gestor e registrada na auditoria: não guarde segredos nela.

| Erro | HTTP | Causa |
| --- | --- | --- |
| `plugins_disabled` | 503 | nenhuma chave confiável |
| `invalid_signature` | 422 | nenhuma chave confiável valida o pacote |
| `invalid_package` | 400 | pacote ilegível, grande demais, reprovado no lint de estilo ou diferente do catálogo |
| `incompatible_kernel` | 422 | `kernelApi` incompatível |
| `version_conflict` | 409 | mesma versão com outro conteúdo |
| `activation_failed` | 422 | migração, import ou `setup` falhou |
| `invalid_settings` | 422 | configuração fora do `settingsSchema` |
| `plugin_not_found` | 404 | plugin ou versão inexistente ou, nas rotas do plugin, inativo |
| `store_disabled` | 503 | loja não configurada |
| `store_unavailable` | 502 | catálogo ou pacote inacessível, ou índice inválido |
| `invalid_key` | 422 | não é uma chave pública Ed25519 |
| `key_conflict` | 409 | chave já cadastrada |
| `key_not_found` | 404 | chave inexistente |

## Deploy e réplicas

- Os pacotes ficam no banco; cada réplica extrai o seu em `PLUGINS_DIR`. Um pod novo recria o cache no boot.
- Mudanças feitas em uma réplica chegam às outras por `LISTEN/NOTIFY plugins_changed`. Se uma réplica perder o aviso (queda da conexão com o banco, por exemplo), reinicie-a.
- Uma réplica que falha ao recarregar apenas registra no log; o status no banco continua o da réplica de origem.
- Migrações de plugin rodam uma vez entre réplicas (advisory lock).
- Backup do banco cobre pacotes, configurações e os schemas `plugin_<id>`.

### Memória em atualizações

O Node não descarrega módulos: cada atualização sem reinício retém memória, aproximadamente o tamanho do bundle do servidor. Depois de várias atualizações, faça um reinício (no Kubernetes, `kubectl rollout restart deployment/plantao365-api -n plantao365`).

## Solução de problemas

**Loja indisponível**: confira `PLUGIN_CATALOG_URL` e o acesso da API ao endereço. Redirecionamentos não são seguidos, e o índice fica em cache por 5 minutos.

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
