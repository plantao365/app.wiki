# Guia do gestor

Fluxo típico: cadastrar equipe e feriados, registrar férias, gerar o rascunho, revisar, publicar e acompanhar o saldo.

## 1. Membros

Menu **Gestão > Membros**. Lista nome, e-mail e situação, com busca e filtros por situação, acesso e equipe.

![Membros](images/members.png)

- **Novo membro**: informe nome e e-mail (é o convite; ver [[Primeiro-Acesso]]) e, se quiser, vincule às equipes.
- **Papel** (por equipe): Gestor ou Membro.
- **Rodízio** (por equipe): desmarque para quem não entra na escala (ex.: gestor).
- **Editar > Desativar**: a pessoa deixa de entrar em novas escalas e perde o acesso; o histórico é mantido. Se houver plantões futuros publicados, o sistema os lista.

![Novo membro](images/members-new.png)

## 2. Feriados

Menu **Feriados**. Os feriados nacionais já vêm cadastrados; acrescente estaduais e municipais com **Novo feriado**. Feriado conta como plantão de 24h.

![Feriados](images/holidays.png)

Ao criar, editar ou excluir um feriado, o sistema avisa se há escalas afetadas e oferece **Recalcular horas** dos plantões publicados.

![Novo feriado](images/holidays-new.png)

## 3. Férias

Menu **Férias > Novas férias**. Tipos:

- **Individual**: o membro não entra no rodízio no período.
- **Coletiva**: ninguém tem plantão (0h).

![Férias](images/vacations.png)

![Novas férias](images/vacations-new.png)

## 4. Gerar e publicar a escala

Menu **Escala**, com as abas **Escalas**, **Horários dos plantões**, **Exceções** e **Jornada de trabalho**. Em cada aba há uma listagem; **Novo …** e **Editar** abrem o formulário.

1. **Horários dos plantões**: início e fim por dia da semana e feriado. Vale para os próximos rascunhos.

![Horários dos plantões](images/shift-times.png)

2. **Exceções**: datas especiais (ex.: 24/12 e 31/12) com horário ou jornada fora do padrão.
3. **Jornada de trabalho**: períodos em que todo o time está trabalhando (ex.: 08:00–12:00 e 13:30–18:00), sem sobreposição. Aparece sombreada nas visões **Semana** e **Dia** do **Calendário**.

![Jornada de trabalho](images/work-hours.png)

4. Na aba **Escalas**, clique **Gerar escala**, informe *De* e *Até* e clique **Gerar rascunho**. O rodízio é determinístico e equilibrado pela disponibilidade de cada membro (férias, exceções e preferências são respeitadas). Só rascunhos bloqueiam nova geração sobreposta. Detalhes e fluxogramas em [[Geracao-da-Escala]].

![Gerar escala](images/schedule-generate.png)

5. A listagem permite filtrar por situação (Rascunho/Publicada) e por data; **Abrir** mostra a escala. A coluna **Status** sinaliza conflitos.

![Lista de escalas](images/schedule-admin-draft.png)

6. No editor, cada linha é um dia: troque o **Responsável** quando necessário.
7. **Publicar escala** torna o rascunho oficial e dispara os avisos por e-mail. Se houver dias sem responsável, o sistema pede confirmação. **Descartar rascunho** exclui (só rascunho pode ser excluído). Em escala publicada, cada alteração exige motivo e o membro é notificado.

![Rascunho no editor](images/schedule-admin-editor.png)

Escala publicada fica visível para todos em **Calendário**.

![Calendário publicado](images/schedule.png)

Para gerar o relatório ou exportar os dados de uma escala, veja [[Relatorio-PDF-e-CSV]].

## 5. Trocas

Menu **Trocas**. A aba **Aprovação** lista pedidos entre membros já aceitos pela outra parte, aguardando o gestor: **Aprovar** ou **Rejeitar** (com motivo opcional). **Histórico** mostra os encerrados.

![Trocas](images/swaps.png)

## 6. Saldo de horas

Menu **Saldo**, com abas **Meu saldo**, **Equipe** e **Ajustes**. Mostra previsto x realizado por mês e acumulado do ano, com detalhe por plantão. Em **Ajustes** o gestor lança correções com justificativa.

![Saldo da equipe](images/balance-team.png)

## Auditoria

Menu **Auditoria**. Trilha imutável das ações do gestor (criação de usuários, feriados, geração e publicação de escala, login master), com filtros por período, tipo de entidade e ator. **Detalhes** mostra o que mudou.

![Auditoria](images/audit.png)
