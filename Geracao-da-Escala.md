# Geração da escala

Como o Plantão365 monta o rascunho da escala: quais cadastros entram, em que ordem são aplicados e como o responsável de cada dia é escolhido. Para o passo a passo na tela, veja [[Guia-do-Gestor]].

Resumo:

1. Primeiro o sistema aplica **férias coletivas**, **férias e exceções dos membros**: cada dia fica com a lista de quem pode assumir.
2. Depois calcula o **horário e as horas** de cada dia (feriado, dia da semana, exceção de horário).
3. Só então **distribui** os plantões, começando pelos dias com menos gente disponível e equilibrando as horas.
4. O resultado é um **rascunho**: o gestor revisa, ajusta e publica.

## Visão geral

```mermaid
flowchart LR
    A["Cadastros<br/>equipe, feriados, férias,<br/>exceções, horários"] --> B["Gerar rascunho<br/>(De / Até)"]
    B --> C["Revisar e ajustar<br/>no editor"]
    C --> D{"Publicar?"}
    D -- "Descartar" --> X["Rascunho excluído"]
    D -- "Publicar" --> E["Escala publicada<br/>+ e-mails"]
    E --> F["Mudança posterior em<br/>férias, feriado ou horário"]
    F --> G["Aviso de impacto<br/>ao gestor"]
    G --> C
```

## O que entra na geração

Tudo é lido da **equipe selecionada** no momento da geração. Alterações feitas depois não mudam o rascunho já gerado (gere de novo ou ajuste no editor).

| Cadastro | Onde fica | Efeito na geração |
| --- | --- | --- |
| Membros da equipe | **Membros** | Só entra quem está **ativo**, com **Rodízio** marcado, já ingressou na equipe e aceitou o convite (convite pendente só entra se o parâmetro **Considerar convites pendentes na escala** estiver em Sim; recusado nunca entra). |
| Parâmetros da equipe | **Configuração > Parâmetros** | **Mesma pessoa em dias seguidos**: em Não, a geração evita repetir a pessoa em dias seguidos (inclusive em relação ao último plantão publicado), salvo se não houver outro disponível. |
| Férias coletivas | **Férias** (tipo férias coletivas) | Dia sem plantão: 0h, sem responsável. Valem para a equipe (ou todas, nas antigas sem equipe). |
| Férias e exceções do membro | **Férias** (gestor) ou **Perfil > Exceções** (membro) | Regra rígida: o membro **nunca** é escalado nesses dias. Vale para todos os tipos (férias, folga, outro). |
| Feriados | **Feriados** | O dia vira feriado: usa o horário de feriado e conta como plantão especial. |
| Horário por tipo de dia | **Escala > Horários dos plantões** | Horário padrão de dia útil, fim de semana e feriado. |
| Horário por dia da semana | **Escala > Horários dos plantões** | Substitui o padrão naquele dia da semana (segunda a domingo). Não vale em feriado. |
| Exceção de horário | **Escala > Exceções** | Horário próprio numa data (ex.: véspera de feriado). Vence todos os outros horários. |
| Preferências do membro | **Perfil** | Dias da semana a evitar e máximo de plantões seguidos. Regras **brandas**: atendidas quando o equilíbrio permite. |
| Histórico | Escalas publicadas e ajustes de saldo | Quem já fez mais horas (ou mais fins de semana/feriados) recebe menos. |

A **Jornada de trabalho** (períodos do expediente) não entra no cálculo do plantão: ela só aparece no calendário.

## Tipo de dia e horário do plantão

Cada dia do período é classificado e recebe um horário. A classificação segue esta precedência:

```mermaid
flowchart TD
    A["Data do período"] --> B{"Férias coletivas<br/>da equipe?"}
    B -- "Sim" --> V["Férias coletivas<br/>0h, sem plantão"]
    B -- "Não" --> C{"Feriado?"}
    C -- "Sim" --> H["Feriado"]
    C -- "Não" --> D{"Sábado ou<br/>domingo?"}
    D -- "Sim" --> W["Fim de semana"]
    D -- "Não" --> U["Dia útil"]
```

Com o tipo definido, o horário do plantão é escolhido assim:

```mermaid
flowchart TD
    A["Tipo do dia"] --> B{"Exceção de horário<br/>na data?"}
    B -- "Sim" --> E["Horário da exceção"]
    B -- "Não" --> C{"É feriado?"}
    C -- "Sim" --> F["Horário de feriado"]
    C -- "Não" --> D{"Horário cadastrado<br/>para o dia da semana?"}
    D -- "Sim" --> S["Horário do dia da semana"]
    D -- "Não" --> P["Horário padrão do tipo<br/>(dia útil ou fim de semana)"]
```

- Horas do plantão = fim − início. Se o fim é menor ou igual ao início, o plantão termina no dia seguinte (início igual ao fim = 24h).
- O plantão pertence à **data de início**, inclusive nas horas do saldo do mês.
- Fuso `America/Sao_Paulo`.
- Padrão sem cadastro: dia útil 18h–08h (14h); fim de semana e feriado 08h–08h (24h).

## Geração do rascunho

```mermaid
flowchart TD
    S(["Gestor: Gerar rascunho<br/>De / Até"]) --> V{"Período válido?<br/>De ≤ Até, até 366 dias"}
    V -- "Não" --> E400["Erro de validação"]
    V -- "Sim" --> L["Trava gerações simultâneas"]
    L --> O{"Sobrepõe rascunho<br/>da equipe?"}
    O -- "Sim" --> E409["Recusa: já existe rascunho<br/>no período"]
    O -- "Não" --> R["Lê cadastros: membros, feriados,<br/>férias coletivas, férias e exceções,<br/>horários, preferências e histórico"]
    R --> F1["Fase 1: elegíveis de cada dia<br/>(aplica férias e exceções)"]
    F1 --> F2["Fase 2: ordena os dias<br/>menos elegíveis primeiro"]
    F2 --> F3["Fase 3: escolhe o responsável<br/>de cada dia nessa ordem"]
    F3 --> G["Grava rascunho e plantões"]
    G --> AU["Auditoria schedule.generate<br/>+ evento schedule.generated"]
    AU --> RES(["Relatório: dias sem responsável,<br/>preferências não atendidas, resumo"])
```

Só **rascunhos** bloqueiam uma nova geração sobreposta. A sobreposição com escala **publicada** é verificada na publicação.

### Fase 1: aplicar férias e exceções

Antes de distribuir qualquer plantão, o sistema monta para cada dia a lista de elegíveis:

- dia de **férias coletivas**: ninguém (dia sem plantão, não é pendência);
- demais dias: membros ativos, no rodízio e **sem férias ou exceção** na data.

Dia útil, fim de semana ou feriado **sem nenhum elegível** fica sem responsável e aparece em **dias sem responsável** no relatório.

### Fase 2: dias mais restritos primeiro

Os dias são distribuídos começando pelos que têm **menos elegíveis** (empate pela data). Sem férias nem exceções no período, todos os dias têm os mesmos elegíveis e a ordem é a cronológica.

Por que isso importa: quando quase todos estão de férias, quem sobra é obrigado a assumir esses dias. Atribuindo esses dias primeiro, as horas forçadas já entram na conta dessa pessoa, e o restante do período compensa.

Exemplo, 3 membros num mês de 30 dias, A e B de férias nos últimos 9 dias:

| Ordem de distribuição | C (ficou) | A | B |
| --- | --- | --- | --- |
| Cronológica (antes da v1.29.1) | 18 plantões, 302h | 6 plantões, 94h | 6 plantões, 104h |
| Dias restritos primeiro (atual) | 13 plantões, 212h | 9 plantões, 156h | 8 plantões, 132h |

### Fase 3: escolha do responsável

```mermaid
flowchart TD
    D["Próximo dia da ordem"] --> C["Para cada elegível:<br/>calcula a pontuação"]
    C --> P1["Carga de horas após assumir<br/>(histórico + já alocado + horas do dia)<br/>÷ dias disponíveis no período"]
    P1 --> P2{"Fim de semana<br/>ou feriado?"}
    P2 -- "Sim" --> P3["Soma a carga de plantões especiais<br/>(histórico + alocados) na mesma divisão"]
    P2 -- "Não" --> P4
    P3 --> P4{"Fere preferência?<br/>dia a evitar ou seguidos"}
    P4 -- "Sim" --> P5["Penalidade: equivale a<br/>2 plantões a mais"]
    P4 -- "Não" --> M
    P5 --> M["Menor pontuação vence<br/>(empate: id do membro)"]
    M --> A["Atribui o dia e atualiza a carga"]
    A --> V{"Preferência ferida?"}
    V -- "Sim" --> R["Registra no relatório"]
    V -- "Não" --> D
    R --> D
```

- **Dias disponíveis**: dias do período, fora férias coletivas, sem férias ou exceção do membro. Quem tem poucos dias disponíveis (membro novo, voltando de férias longas) tem carga por dia alta e não absorve sozinho a compensação do histórico.
- **Histórico**: horas realizadas em escalas publicadas (plantões já encerrados) mais ajustes de saldo, e quantidade de plantões de fim de semana/feriado encerrados, sempre antes do início do período.
- **Plantões seguidos**: conta os plantões colados à data, antes e depois, incluindo os últimos 14 dias da escala publicada **da mesma equipe** antes do período.
- A geração é **determinística**: os mesmos dados sempre geram a mesma escala, independente da ordem de cadastro dos membros.

### Relatório da geração

| Item | Significado |
| --- | --- |
| Dias sem responsável | Dias com plantão e nenhum elegível. Ajuste no editor ou confirme na publicação. |
| Preferências não atendidas | Dia e membro em que o equilíbrio exigiu ferir um dia a evitar ou o máximo de seguidos. |
| Resumo por membro | Horas, plantões e plantões de fim de semana/feriado alocados no período. |

## Revisão e publicação

```mermaid
flowchart TD
    R["Rascunho"] --> E["Editor: troca responsável<br/>(avisos: inativo, fora do rodízio,<br/>exceção na data, férias coletivas)"]
    E --> P(["Publicar"])
    P --> O{"Sobrepõe escala<br/>publicada da equipe?"}
    O -- "Sim" --> X["Recusa"]
    O -- "Não" --> U{"Há dias sem<br/>responsável?"}
    U -- "Sim, sem confirmação" --> C["Pede confirmação"]
    C --> P
    U -- "Não ou confirmado" --> OK["Publica: grava responsável e horas<br/>originais, auditoria e e-mails"]
```

O editor só **avisa** conflitos (o gestor decide). Ao publicar, o responsável e as horas de cada plantão ficam registrados como originais, base do previsto x realizado no **Saldo**.

## Depois de publicar: impacto em escala publicada

Alterações que podem invalidar plantões publicados verificam o impacto na hora de salvar:

- férias ou exceção de membro;
- férias coletivas;
- feriado (com opção de recalcular as datas afetadas);
- horários dos plantões (tipo de dia e dia da semana);
- exceções de horário.

Quando há plantões afetados, a tela pede confirmação, mostra o aviso e os gestores da equipe recebem e-mail. Na lista **Escala > Escalas**, cada escala mostra os conflitos atuais: plantões com responsável indisponível e plantões com horário desatualizado em relação aos cadastros.

## Dúvidas comuns

**Gerei e um dia ficou sem responsável.** Todos os elegíveis tinham férias ou exceção naquela data. Revise as férias ou escolha alguém no editor (o editor avisa a exceção, mas permite).

**Mudei um horário e o rascunho não mudou.** O rascunho guarda o horário da geração. Descarte e gere de novo, ou ajuste no editor.

**Alguém ficou com muito mais horas.** Confira os dias disponíveis: quem tem menos dias livres recebe proporcionalmente menos, e quem ficou sozinho durante as férias dos outros assume esses dias. O histórico de horas (inclusive ajustes de saldo) também pesa.

**A preferência de um membro não foi atendida.** Preferências são brandas: só são feridas quando não há alternativa equilibrada, e aparecem no relatório.
