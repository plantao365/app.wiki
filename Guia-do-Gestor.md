# Guia do gestor

Fluxo típico: cadastrar equipe e feriados, registrar férias, gerar o rascunho, revisar, publicar e acompanhar o saldo.

## 1. Equipe

Menu **Gestão > Equipe**. Lista nome, e-mail, papel, participação no rodízio e status.

![Equipe](images/members.png)

- **Pré-cadastrar membro**: informe nome e e-mail (é o convite; ver [[Primeiro-Acesso]]).
- **Papel**: Gestor, Membro ou Convidado.
- **Rodízio**: desmarque para quem não entra na escala (ex.: gestor).
- **Desativar**: remove o usuário do rodízio. Se houver plantões futuros, o sistema avisa.

![Pré-cadastro](images/members-new.png)

## 2. Feriados

Menu **Feriados**. Os feriados nacionais já vêm cadastrados; acrescente estaduais e municipais com **Novo feriado**. Feriado conta como plantão de 24h.

![Feriados](images/holidays.png)

Ao criar, editar ou remover um feriado, o sistema avisa se há escalas afetadas e permite recalcular.

![Novo feriado](images/holidays-new.png)

## 3. Férias

Menu **Férias > Novas férias**. Tipos:

- **Individual**: o membro não entra no rodízio no período.
- **Coletiva**: ninguém tem plantão (0h).

![Novas férias](images/vacations-new.png)

## 4. Gerar e publicar a escala

Menu **Escala**.

1. **Horário dos plantões**: ajuste início e fim por tipo de dia (dia útil, fim de semana, feriado) e clique **Salvar horários**.
2. **Jornada de trabalho**: defina os períodos em que todo o time está trabalhando (ex.: 08:00–12:00 e 13:30–18:00). Use **Adicionar período** / **Remover período** (até 6, em ordem e sem sobreposição) e clique **Salvar jornada**. Ela aparece sombreada nas visões **Semana** e **Dia** do **Calendário**, só em dias úteis sem feriado nem férias coletivas. Padrão: 08:00–12:00 e 13:30–18:00.

![Horário dos plantões e jornada de trabalho](images/work-hours.png)

3. **Gerar escala**: informe *De* e *Até* e clique **Gerar rascunho**. O rodízio é determinístico e equilibrado pela disponibilidade de cada membro (exceções e preferências são respeitadas). Só rascunhos bloqueiam nova geração sobreposta. Detalhes e fluxogramas em [[Geracao-da-Escala]].
4. **Pesquisar escalas**: filtre por situação (Rascunho/Publicada) e por data; **Alterar** abre o editor.

![Escala: lista e gerar](images/schedule-admin-draft.png)

5. No editor, o calendário mostra quem está em cada dia. Troque o responsável de um dia quando necessário.
6. **Publicar escala** torna o rascunho oficial e dispara os avisos por e-mail. Se houver dias sem responsável, o sistema pede confirmação. **Descartar rascunho** exclui (só rascunho pode ser excluído).

![Rascunho no editor](images/schedule-admin-editor.png)

Escala publicada fica visível para todos em **Calendário**.

![Calendário publicado](images/schedule.png)

## 5. Trocas

Menu **Trocas**. A aba **Aprovação** lista pedidos entre membros já aceitos pela outra parte, aguardando o gestor: **Aprovar** ou **Rejeitar** (com motivo opcional). **Histórico** mostra os encerrados.

![Trocas](images/swaps.png)

## 6. Saldo de horas

Menu **Saldo**, com abas **Meu saldo**, **Equipe** e **Ajustes**. Mostra previsto x realizado por mês e acumulado do ano, com detalhe por plantão. Em **Ajustes** o gestor lança correções com justificativa.

![Saldo da equipe](images/balance-team.png)

## Auditoria

Menu **Auditoria**. Trilha imutável das ações do gestor (criação de usuários, feriados, geração e publicação de escala, login master), com filtros por período, tipo de entidade e ator. **Detalhes** mostra o que mudou.

![Auditoria](images/audit.png)
