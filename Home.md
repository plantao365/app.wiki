<p align="center"><img src="images/logo.png" width="96" alt="Plantão365" /></p>

<h1 align="center">Plantão365</h1>

Gestão de escala de plantão (sobreaviso): rodízio automático com revisão do gestor, preferências e exceções dos membros, saldo de horas previsto x realizado e avisos por e-mail.

![Calendário da equipe](images/schedule.png)

## Implantação (self-hosted)

1. [[Implantacao]]: escolha a forma de implantação (básica, enterprise ou desenvolvimento).
2. [[Configuracao]]: todas as variáveis de ambiente.
3. [[SSO-Entra-ID]]: registrar o app no Microsoft Entra ID.
4. [[Primeiro-Acesso]]: master key, gestores iniciais, convites e convidados.
5. [[Solucao-de-Problemas]]

## Guia de uso

- [[Guia-do-Gestor]]: equipes, membros, feriados, férias, geração e publicação da escala, saldo e auditoria.
- [[Guia-do-Membro]]: minha escala, calendário, trocas, saldo e preferências.
- [[Papeis-e-Permissoes]]: papéis, permissões, como atribuir e o que o Convidado vê.
- [[Geracao-da-Escala]]: como o rodízio aplica férias, exceções e horários e escolhe o responsável de cada dia.

## Assistentes de IA (MCP)

- [[MCP-Guia-de-Uso]]: consultar a escala pelo ChatGPT ou Claude Code.
- [[MCP-Instalacao-e-Arquitetura]]: ligar o servidor, rotas, segurança e ferramentas.

## Plugins (a partir da 2.0.0)

- [[Plugins]]: arquitetura, ciclo de vida e pacote.
- [[Plugins-Guia-do-Autor]]: criar, empacotar e instalar um plugin.
- [[Plugins-Contrato]]: `PluginContext`, eventos, front, identidade visual e versionamento (kernel 2.5.0).
- [[Plugins-Migracao-do-SDK]]: do contrato 1.x (papéis) para o 2.0 (permissões).
- [[Plugins-Operacao]]: instalação, configuração, API de administração, réplicas e solução de problemas.
- [[Plugins-Atualizacao-FAQ]]: o que acontece com os plugins ao atualizar a imagem do app.

## Regras de turno

| Dia              | Turno        | Horas |
| ---------------- | ------------ | ----- |
| Dia útil         | 18h às 08h   | 14h   |
| Fim de semana    | 08h às 08h   | 24h   |
| Feriado          | 08h às 08h   | 24h   |
| Férias coletivas | sem plantão  | 0h    |

Fuso `America/Sao_Paulo`. O gestor ajusta os horários em **Escala > Horários dos plantões**.

## Links

- [Repositório](https://github.com/plantao365/app)
- [Releases](https://github.com/plantao365/app/releases)
- Imagem única (API + front): [ghcr.io/plantao365/app](https://github.com/plantao365/app/pkgs/container/app)
- Imagem da API: [ghcr.io/plantao365/app-api](https://github.com/plantao365/app/pkgs/container/app-api)
