# Plugins: operação

Para quem administra a instância. Visão geral em [[Plugins]].

> Plugin executa código no servidor, com acesso ao banco. Confie apenas em chaves de quem você conhece e proteja a master key e o token de instalação.

## Variáveis da API

| Variável | Padrão | Descrição |
| --- | --- | --- |
| `PLUGIN_PUBLIC_KEYS` | vazio | chaves públicas Ed25519 aceitas (saída do `keygen`), separadas por vírgula. Vazio: instalação desativada. Chave de outro tipo impede a API de subir |
| `PLUGIN_INSTALL_TOKEN` | vazio | token da CLI, mínimo de 32 caracteres. Vazio: só a master key instala |
| `PLUGINS_DIR` | `<tmp>/plantao365-plugins` | cache local dos pacotes extraídos; precisa permitir escrita. A fonte é o banco |

A administração pela tela exige a master key (`MASTER_USERNAME` / `MASTER_PASSWORD`, veja [[Configuracao]]).

## Ajustes de implantação

Os manifestos e arquivos Compose do repositório **não trazem estes itens**; acrescente-os antes de usar plugins.

### Docker Compose

Os arquivos Compose listam as variáveis uma a uma, então definir só no `.env` não basta. Crie um override (para a imagem única o serviço é `app`; no outro arquivo é `api`):

```yaml
# docker-compose.plugins.yml
services:
  app:
    environment:
      PLUGIN_PUBLIC_KEYS: ${PLUGIN_PUBLIC_KEYS:-}
      PLUGIN_INSTALL_TOKEN: ${PLUGIN_INSTALL_TOKEN:-}
```

```sh
docker compose -f docker-compose.single.yml -f docker-compose.plugins.yml up -d
```

### Kubernetes

- `PLUGIN_PUBLIC_KEYS` no ConfigMap e `PLUGIN_INSTALL_TOKEN` no Secret.
- Com front em CDN, o caminho **`/plugins-assets`** precisa chegar à API: acrescente-o no Ingress (ao lado de `/api` e `/auth`) e encaminhe `/plugins-assets/*` no CDN. Sem isso as telas dos plugins não carregam. Na imagem única nada muda.

### Tamanho do upload

A API aceita requisições de instalação de até 15 MB, mas o nginx limita a 1 MB por padrão. Ajuste o proxy que estiver na frente, ou a instalação responde 413:

- nginx do front: `client_max_body_size 15m;` no `location /api/`;
- ingress-nginx: anotação `nginx.ingress.kubernetes.io/proxy-body-size: 15m`.

## API de administração

Mutações exigem o cabeçalho `X-Requested-With`.

| Método e caminho | Quem | Efeito |
| --- | --- | --- |
| `GET /api/plugins/manifest` | usuário autenticado | plugins ativos, usado pelo front |
| `GET /api/plugins` | gestor | lista com status, erro e configuração |
| `GET /api/plugins/:id` | gestor | detalhe |
| `POST /api/plugins` | master key ou `Authorization: Bearer <PLUGIN_INSTALL_TOKEN>` | instala; corpo `{ "archive": "<base64>", "signature": "<base64>" }` |
| `POST /api/plugins/:id/enable` | master key | habilita |
| `POST /api/plugins/:id/disable` | master key | desabilita |
| `PUT /api/plugins/:id/settings` | master key | corpo `{ "settings": { ... } }` |
| `DELETE /api/plugins/:id` | master key | remove, mantendo os dados |
| `DELETE /api/plugins/:id?purge=true` | master key | remove **e apaga os dados**, sem volta |

Todas as mudanças são auditadas (`plugin.install`, `plugin.enable`, `plugin.disable`, `plugin.settings`, `plugin.uninstall`); instalação por token aparece sem autor. A configuração dos plugins fica em texto no banco, visível a qualquer gestor e registrada na auditoria: não guarde segredos nela.

Pela tela **Gestão › Plugins** dá para habilitar, desabilitar, configurar e remover. A instalação é feita pela CLI ou pela API.

| Erro | HTTP | Causa |
| --- | --- | --- |
| `plugins_disabled` | 503 | `PLUGIN_PUBLIC_KEYS` vazio |
| `invalid_signature` | 422 | nenhuma chave configurada valida o pacote |
| `invalid_package` | 400 | pacote ilegível, grande demais ou reprovado no lint de estilo |
| `incompatible_kernel` | 422 | `kernelApi` incompatível |
| `version_conflict` | 409 | mesma versão com outro conteúdo |
| `activation_failed` | 422 | migração, import ou `setup` falhou |
| `invalid_settings` | 422 | configuração fora do `settingsSchema` |
| `plugin_not_found` | 404 | plugin inexistente ou, nas rotas do plugin, inativo |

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
