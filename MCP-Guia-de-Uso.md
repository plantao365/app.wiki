# MCP: guia de uso

Consulte a escala do Plantão365 conversando com um assistente de IA (ChatGPT, Claude Code e outros clientes [MCP](https://modelcontextprotocol.io)).

> **Disponibilidade:** release candidate `2.17.0-rc.1`, ainda sem versão final. Precisa estar ligado pela pessoa que administra a instalação ([[MCP-Instalacao-e-Arquitetura]]). As telas abaixo são de um ambiente de teste.

## O que dá para fazer

Só **consulta**. O assistente não cria, altera nem apaga nada.

Exemplos de perguntas:

- "Quem está de plantão neste fim de semana?"
- "Quais são os meus próximos plantões?"
- "Que feriados há no próximo ano?"
- "Qual o meu saldo de horas?"
- "Há trocas pendentes comigo?"

O assistente vê o mesmo que você veria na tela: suas equipes e seu papel valem também aqui.

## Conectar

Tenha em mãos o endereço do servidor: `https://<endereço do Plantão365>/mcp`.

### Claude Code

```powershell
claude mcp add --transport http plantao365 https://plantao.suaempresa.com/mcp
```

Depois, dentro do Claude Code, digite `/mcp`, escolha `plantao365` e autentique. O navegador abre a tela de autorização.

### ChatGPT

Adicione um conector (app) MCP personalizado com a URL `https://plantao.suaempresa.com/mcp` e autenticação **OAuth**. Pode ser preciso ativar o modo de desenvolvedor, e a disponibilidade depende do seu plano e do administrador do workspace. Os nomes dos menus mudam: siga a [documentação da OpenAI](https://platform.openai.com/docs/mcp). *Este passo ainda não foi validado com uma conta ChatGPT real.*

## Autorizar

1. Se não houver sessão, você entra no Plantão365 como de costume.
2. A tela **Autorizar acesso** mostra o nome do assistente e para onde você volta.
3. **Autorizar** ou **Negar**.

![Tela Autorizar acesso, com o assistente Claude Code pedindo consulta somente leitura](images/mcp-consentimento.png)

Autorize só se foi você que iniciou a conexão. O pedido expira em 10 minutos.

Cada pessoa autoriza o próprio acesso: não existe senha, chave ou token para copiar ou compartilhar.

## Ver e revogar acessos

**Perfil → Assistentes de IA → Revogar acesso.** O efeito é imediato. A aba aparece quando o MCP está ligado na instalação.

> A aba própria chega na release candidate seguinte à `2.17.0-rc.1`; na rc.1 a lista fica na aba **Perfil**, abaixo dos dados pessoais, e só aparece com conexão ativa.

![Aba Assistentes de IA do perfil, com o botão Revogar acesso](images/mcp-perfil-assistentes.png)

Sem uso por 30 dias, a conexão expira e é preciso autorizar de novo.

> Limitação: quem não pode editar o perfil (ex.: Convidado) não vê essa seção. Nesse caso, remova o conector no próprio assistente ou peça a desativação do acesso a quem administra.

## Privacidade

- O que você pergunta e as respostas do Plantão365 (nomes, datas, saldo, férias) **vão para o provedor do assistente**. Confira a política da sua empresa.
- E-mail, telefone, matrícula e foto são removidos das respostas.
- Exceção: um plugin pode declarar que envia e-mail e telefone (ex.: contatos de emergência). Quem administra vê esse aviso e pode desligar o MCP do plugin.

## Para quem administra: plugins

Plugins podem oferecer consultas próprias ao assistente (é opcional para o plugin). Cada plugin é ligado e desligado no MCP separadamente.

### 1. Conferir na instalação

Em **Plugins → Instalar de arquivo → Revisar**, a seção **Ferramentas para assistentes de IA** avisa quando o plugin envia e-mail e telefone. Clique em **Ver N ferramentas** para ver o que ele vai publicar.

![Revisão de instalação com a lista de ferramentas recolhida](images/mcp-instalar-revisao.png)

Lista aberta:

![Revisão de instalação com a lista de ferramentas aberta](images/mcp-instalar-revisao-aberta.png)

> A lista recolhível chega na release candidate seguinte à `2.17.0-rc.1`; na rc.1 ela aparece sempre aberta.

### 2. Ver a situação

A lista de plugins tem a coluna **MCP**: **Ativo**, **Desativado** ou "—" (plugin sem consultas).

![Lista de plugins com a coluna MCP ativa nos dois plugins](images/mcp-plugins-lista.png)

### 3. Ligar ou desligar

Em **Plugins → Editar**, seção **Assistentes de IA (MCP)**, marque ou desmarque **Disponível via MCP** e clique em **Salvar**. Vem ligado por padrão, não desabilita o plugin e fica registrado na auditoria.

![Edição do plugin Contatos de emergência](images/mcp-plugin-editar.png)

Ligado:

![Seção MCP com Disponível via MCP marcado](images/mcp-secao-ativo.png)

Desligado:

![Seção MCP do Splunk On-Call com Disponível via MCP desmarcado](images/mcp-secao-desligado.png)

![Edição do plugin Splunk On-Call antes de salvar](images/mcp-plugin-desligar.png)

Depois de salvar, o plugin continua **Habilitado** e o MCP aparece **Desativado**:

![Lista de plugins com o MCP do Splunk On-Call desativado](images/mcp-plugins-lista-desligado.png)

### Quem pode usar

Cada consulta de plugin exige uma permissão do plugin, que de fábrica só o papel **Admin** tem. Para liberar a outras pessoas, ajuste os [[Papeis-e-Permissoes]].

## Problemas comuns

| Sintoma | O que verificar |
| --- | --- |
| Assistente não conecta | endereço termina em `/mcp`, com `https`; MCP ligado na instalação |
| "Pedido de autorização expirado ou inválido" | passou de 10 minutos ou já foi usado: inicie a conexão de novo pelo assistente |
| Falta uma consulta na lista | seu papel não tem a permissão, ou o MCP do plugin está desligado |
| Mostra a equipe errada | peça citando a equipe: "plantões da equipe X" |
| Parou de funcionar | acesso revogado, conta inativa ou 30 dias sem uso: autorize de novo |

Detalhes técnicos: [[MCP-Instalacao-e-Arquitetura]].
