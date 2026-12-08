# Guia do gestor

Fluxo típico: cadastrar equipe e feriados, registrar férias, gerar o rascunho, revisar, publicar e acompanhar o saldo.

## 1. Equipes

Menu **Gestão > Equipes**. Cada equipe tem membros, escalas e horários próprios. A lista mostra nome, gestores e dashboard, com busca por equipe ou gestor e filtro **Com ou sem dashboard**. Gestores veem as equipes em que participam; o acesso master vê todas.

![Equipes](images/teams.png)

A equipe em que você está trabalhando aparece marcada como **Em exibição**. Para trocar, use o seletor **Equipe** no rodapé do menu lateral.

### Criar, editar e excluir

Clique **Nova equipe** ou **Editar**:

- **Nome da equipe** (obrigatório, sem repetir).
- **URL do dashboard** (opcional, começando com `http://` ou `https://`): vira o link **Abrir dashboard** na lista.
- **Ícone** (opcional): clique de novo no ícone escolhido para voltar à inicial do nome.

Quem cria a equipe passa a ser gestor dela (exceto o acesso master). Em **Excluir**, a equipe e os vínculos dos membros deixam de existir, sem desfazer. A **Equipe principal** e equipes que já têm escalas não podem ser excluídas.

![Editar equipe](images/teams-edit.png)

### Membros da equipe

Abra por **Membros** na lista ou **Gerenciar membros** no formulário.

- **Vincular membro**: escolha uma pessoa já cadastrada em **Membros**, defina o **Papel** (qualquer papel cadastrado, ver [[Papeis-e-Permissoes]]), a **Data de ingresso** (escalas de datas anteriores não a consideram) e se **Participa do rodízio**, e clique **Vincular**. O vínculo é um **convite**: a pessoa só entra na equipe depois de aceitar.
- **Convite**: a lista mostra **Aceito**, **Pendente** ou **Recusado** e permite filtrar por papel, rodízio e convite; **Reenviar convite** reenvia o e-mail enquanto não foi aceito.
- **Editar**: abre o formulário do vínculo (papel, ingresso e rodízio) com **Salvar**; vale só para esta equipe.
- **Perfil**: mostra e-mail, crachá, telefone, preferências e exceções futuras da pessoa.
- **Desvincular**: tira a pessoa da equipe. Não é permitido se ela tiver plantões nas escalas da equipe.
- O último gestor ativo da equipe não pode ser desvinculado nem rebaixado.

![Membros da equipe](images/teams-members.png)

![Vincular membro](images/team-member-form.png)

## 2. Membros

Menu **Gestão > Membros**. Lista nome, e-mail e situação, com busca e filtros por situação, acesso e equipe.

![Membros](images/members.png)

- **Novo membro**: informe nome e e-mail e, se quiser, vincule às equipes (ver [[Primeiro-Acesso]]). O formulário mostra o link de acesso para enviar à pessoa.
- **Papel** (por equipe): qualquer papel cadastrado (de fábrica, Gestor e Membro).
- **Rodízio** (por equipe): desmarque para quem não entra na escala (ex.: gestor).
- **Editar > Desativar**: a pessoa deixa de entrar em novas escalas e perde o acesso; o histórico é mantido. Se houver plantões futuros publicados, o sistema os lista.

![Novo membro](images/members-new.png)

## 3. Feriados

Menu **Feriados**. Os feriados nacionais já vêm cadastrados; acrescente estaduais e municipais com **Novo feriado**. Feriado conta como plantão de 24h.

![Feriados](images/holidays.png)

Ao criar, editar ou excluir um feriado, o sistema avisa se há escalas afetadas e oferece **Recalcular horas** dos plantões publicados.

![Novo feriado](images/holidays-new.png)

## 4. Férias

Menu **Férias > Novas férias**. Tipos:

- **Individual**: o membro não entra no rodízio no período.
- **Coletiva**: ninguém tem plantão (0h).

![Férias](images/vacations.png)

![Novas férias](images/vacations-new.png)

## 5. Gerar e publicar a escala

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
7. **Publicar escala** torna o rascunho oficial e dispara os avisos por e-mail. Se houver dias sem responsável, o sistema pede confirmação. **Descartar rascunho** exclui o rascunho. Quem tem a permissão `schedule:delete` também vê **Excluir escala** numa escala publicada: pede confirmação, remove todos os plantões e avisa os plugins (sem volta). Em escala publicada, cada alteração exige motivo e o membro é notificado.

![Rascunho no editor](images/schedule-admin-editor.png)

![Confirmação de exclusão de escala publicada](images/schedule-delete-confirm.png)

Escala publicada fica visível para todos em **Calendário**.

![Calendário publicado](images/schedule.png)

Para gerar o relatório ou exportar os dados de uma escala, veja [[Relatorio-PDF-e-CSV]].

## 6. Trocas

Menu **Trocas**. A aba **Aprovação** lista pedidos entre membros já aceitos pela outra parte, aguardando o gestor: **Aprovar** ou **Rejeitar** (com motivo opcional). **Histórico** mostra os encerrados.

![Trocas](images/swaps.png)

## 7. Saldo de horas

Menu **Saldo**, com abas **Meu saldo**, **Equipe** e **Ajustes**. Mostra previsto x realizado por mês e acumulado do ano, com detalhe por plantão. Em **Ajustes** o gestor lança correções com justificativa.

![Saldo da equipe](images/balance-team.png)

## 8. Parâmetros

Menu **Configuração > Parâmetros**. Regras aplicadas às próximas escalas geradas (escalas já geradas não mudam), com **Editar** em cada linha:

- **Mesma pessoa em dias seguidos**: permitido ou não; não permitido, a geração evita a repetição, inclusive em relação ao último plantão publicado, mas atribui mesmo assim se não houver outro membro disponível.
- **Considerar convites pendentes na escala**: se quem ainda não aceitou o convite da equipe entra no rodízio (recusados nunca entram).
- **Retenção do histórico de auditoria**: dias de guarda dos registros (de 1 a 365; padrão 90); os mais antigos são excluídos de forma definitiva.

![Parâmetros](images/settings.png)

## Auditoria

Menu **Auditoria**. Trilha imutável das ações do gestor (criação de usuários, feriados, geração e publicação de escala, login master), com filtros por período, tipo de entidade e ator. **Detalhes** mostra o que mudou. Registros mais antigos que a retenção (padrão 90 dias, em **Parâmetros**) são excluídos.

![Auditoria](images/audit.png)
