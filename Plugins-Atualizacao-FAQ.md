# Plugins: FAQ de atualização do app

Para quem opera uma instalação self-hosted com plugins (como `splunk-on-call-plugin` e `emergency-contacts-plugin`) e precisa atualizar a imagem do Plantão365. Visão geral em [[Plugins]]; operação em [[Plugins-Operacao]]; passos de atualização por forma de implantação em [[Implantacao-Docker-Compose]], [[Implantacao-Imagem-Unica]] e [[Implantacao-Kubernetes]].

## Resumo

- Atualizar a imagem **não apaga plugins nem os dados deles**, desde que o banco (volume do Postgres) seja mantido.
- O plugin não vive no contêiner: o pacote, o registro e os dados ficam no PostgreSQL.
- O que pode dar errado é a **compatibilidade de kernel** entre o app novo e o plugin, e perder o volume do banco por engano.

## Onde cada coisa fica

| Item | Onde fica | Sobrevive à troca de imagem? |
| --- | --- | --- |
| Pacote do plugin | tabela `plugin_packages` | Sim |
| Plugin instalado: versão, status, configuração | tabela `plugins` | Sim |
| Dados do plugin | schema `plugin_<id>` | Sim |
| Permissões e acessos ao core do plugin | tabelas do core | Sim |
| Código extraído para execução | `PLUGINS_DIR` (padrão `<tmp>/plantao365-plugins`) | Não, mas é só cache |
| Telas (web) do plugin | servidas pela API em `/plugins-assets/` a partir do pacote | Sim, vêm do banco |

No boot, a API extrai de novo cada plugin a partir do banco e aplica as migrações pendentes dele. Perder o diretório de extração não perde nada.

## Perguntas frequentes

### Preciso reinstalar os plugins depois de atualizar a imagem?

Não. Eles continuam instalados e com o mesmo status, porque o registro e o pacote estão no banco.

### Os dados dos plugins são perdidos?

Não, enquanto o banco for mantido. Eles ficam no schema `plugin_<id>`.

### Quando eu perderia plugins e dados?

- Ao rodar `docker compose down -v` (remove os volumes).
- Ao subir a versão nova apontando para um banco vazio ou outro volume.
- Ao remover um plugin com `purge=true` (`DELETE /api/plugins/:id?purge=true`), que apaga o schema dele. A remoção sem `purge` mantém os dados.

### Um plugin pode parar de funcionar depois da atualização?

Sim, por incompatibilidade de kernel. O plugin declara no manifesto o `kernelApi` que exige (por exemplo `^2.1.0`) e cada versão do app tem a sua versão de kernel (`KERNEL_API_VERSION`).

- Mudança de **major** do kernel pode deixar o plugin incompatível.
- Um plugin que falha ao carregar fica com status `failed`, com a mensagem na tela dele. Os dados continuam intactos.
- Para voltar, instale uma versão do plugin compatível com o kernel novo (atualizar é instalar o pacote da versão nova, ou o botão **Atualizar** na listagem). Depois, habilite.
- Um plugin com falha não derruba o app nem o boot.

Antes de atualizar, confira o `kernelApi` de cada plugin no manifesto (`plantao365.plugin.json`) contra a versão de kernel da release de destino (hoje `2.5.0` na main) e, se o manifesto declarar `plantao365`, a faixa de versões do app. Veja [[Plugins-Contrato]].

### O plugin com falha afeta o resto do sistema?

Não. Hooks rodam isolados e com timeout; erro em hook, job, rota ou evento é registrado no log e não muda o status do plugin. Só a falha ao ativar (migração, import ou `setup`) deixa o plugin `failed`, sem afetar o core.

### Preciso apontar `PLUGINS_DIR` para um volume?

Não, para persistir. É só cache de extração. Um volume apenas evita extrair de novo no boot.

### E com várias réplicas da API?

Cada réplica extrai o seu cache a partir do banco e as mudanças chegam por `LISTEN/NOTIFY`. Detalhes em [[Plugins-Operacao]] (Deploy e réplicas).

### As migrações dos plugins rodam sozinhas?

As migrações de cada plugin rodam quando o plugin é carregado (install, enable ou boot), no schema dele, uma vez entre réplicas. As migrações do app são aplicadas pela própria API ao subir (`AUTO_MIGRATE`, padrão `true`, com lock entre réplicas); o passo `migrate.js up` do seu tipo de implantação continua valendo para rodá-las à parte.

## Procedimento recomendado

1. **Backup do banco** (cobre plugins e dados):

   ```bash
   docker compose exec db pg_dump -U plantao360 plantao360 > backup.sql
   ```

   Ajuste usuário e banco se alterou `POSTGRES_USER` e `POSTGRES_DB`. Em Kubernetes, use o backup do serviço de PostgreSQL.

2. **Compatibilidade:** compare o `kernelApi` de cada plugin com o kernel da release de destino.

3. **Atualize**, sem remover volumes (exemplo Compose; outros tipos em [[Implantacao-Imagem-Unica]] e [[Implantacao-Kubernetes]]):

   ```bash
   git pull
   docker compose build
   docker compose up -d
   ```

   A API aplica as migrações pendentes ao subir. Para rodá-las antes, ou com `AUTO_MIGRATE=false`, use `docker compose run --rm api node dist/migrate.js up`.

4. **Verifique:** `/health` da API responde, e na tela de plugins cada plugin está `enabled`. Se algum estiver `failed`, leia a mensagem e instale a versão compatível.

5. **Rollback:** volte a tag anterior da imagem. Se a versão nova aplicou migrações do core, restaure o backup do passo 1 antes de subir a versão antiga.

## Observação

Atualizações de plugin sem reinício acumulam memória na API. Depois de várias, reinicie (veja "Memória em atualizações" em [[Plugins-Operacao]]).
