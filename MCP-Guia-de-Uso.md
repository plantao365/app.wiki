# MCP: guia de uso

Consulte a escala do Plantão365 conversando com um assistente de IA (ChatGPT, Claude Code e outros clientes [MCP](https://modelcontextprotocol.io)).

> **Disponibilidade:** funcionalidade em revisão, ainda sem release. Vale a partir da versão que a incluir e precisa estar ligada pela pessoa que administra a instalação ([[MCP-Instalacao-e-Arquitetura]]).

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

Autorize só se foi você que iniciou a conexão. O pedido expira em 10 minutos.

Cada pessoa autoriza o próprio acesso: não existe senha, chave ou token para copiar ou compartilhar.

## Ver e revogar acessos

**Perfil → Assistentes conectados → Revogar acesso.** O efeito é imediato. A seção só aparece quando há conexão ativa.

Sem uso por 30 dias, a conexão expira e é preciso autorizar de novo.

> Limitação: quem não pode editar o perfil (ex.: Convidado) não vê essa seção. Nesse caso, remova o conector no próprio assistente ou peça a desativação do acesso a quem administra.

## Privacidade

- O que você pergunta e as respostas do Plantão365 (nomes, datas, saldo, férias) **vão para o provedor do assistente**. Confira a política da sua empresa.
- E-mail, telefone, matrícula e foto são removidos das respostas.
- Exceção: um plugin pode declarar que envia e-mail e telefone (ex.: contatos de emergência). Quem administra vê esse aviso e pode desligar o MCP do plugin.

## Para quem administra: plugins

Plugins podem oferecer consultas próprias ao assistente (é opcional para o plugin).

Em **Plugins → Editar**, seção **Assistentes de IA (MCP)**, marque ou desmarque **Disponível via MCP**. Vem ligado por padrão, não desabilita o plugin e fica registrado na auditoria. A lista de plugins mostra a situação na coluna **MCP**.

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
