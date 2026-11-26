# Relatório PDF e exportação CSV da escala

Disponível para gestores a partir da versão **1.29**. Funciona com escala em **Rascunho** ou **Publicada**. Os arquivos são gerados no próprio navegador, a partir da escala exibida.

## Onde fica

1. Menu **Gestão > Escala**, aba **Escalas**.
2. Clique **Abrir** na escala desejada.
3. No topo, à direita: **Relatório PDF** e **Exportar CSV**.

![Botões de relatório e exportação](images/schedule-export.png)

## Relatório PDF

Clique **Relatório PDF**. O botão mostra **Gerando PDF…** e o navegador baixa o arquivo (A4), sem tela intermediária.

O relatório contém:

- **Cabeçalho**: situação da escala (e data de publicação ou geração), equipe, período, gestor (quem gerou a escala; sem esse nome, os gestores da equipe) e cobertura (dias com responsável / dias que exigem plantão).
- **Plantões**: data, dia, matrícula, responsável, horário e horas. Fins de semana em cinza, feriados em amarelo e **Sem responsável** em vermelho. Férias coletivas aparecem sem horário nem horas.
- **Totalização por membro**: plantões, fins de semana e feriados, horas e participação (%), com total geral.
- **Rodapé**: data de emissão, período e número da página.

A coluna **Matrícula** só aparece se algum membro da escala tiver matrícula/crachá no perfil.

![Relatório PDF: plantões](images/schedule-pdf-1.png)

![Relatório PDF: totalização por membro](images/schedule-pdf-2.png)

## Exportação CSV

1. Clique **Exportar CSV**.
2. Em **Campos**, marque as colunas desejadas e use as setas **↑ ↓** para ordená-las. O número à esquerda é a posição da coluna. **Marcar todos** seleciona tudo; **Restaurar padrão** volta à seleção e ordem iniciais.
3. Confira a **Prévia** (primeiras 5 linhas e nome do arquivo).
4. Clique **Baixar CSV**. O sistema volta para a escala.

![Exportar CSV](images/schedule-csv.png)

| Campo | Marcado por padrão |
| --- | --- |
| Data | sim |
| Dia da semana | sim |
| Tipo do dia | sim |
| Responsável | sim |
| Matrícula | não |
| Início | sim |
| Fim | sim |
| Horas | sim |
| Equipe | não |
| Status da escala | não |

Sem nenhum campo marcado, o download fica bloqueado. A seleção não é salva: cada exportação começa no padrão.

### Formato do arquivo

- Separador ponto e vírgula (`;`) e codificação UTF-8 com BOM: abre direto no Excel em pt-BR.
- Uma linha de cabeçalho e uma linha por dia da escala.
- Datas em `dd/mm/aaaa`, horários em `HH:MM`.
- Férias coletivas: **Início**, **Fim** e **Horas** vazios.

## Nome dos arquivos

`escala-<equipe>-<data inicial>_<data final>.pdf` (ou `.csv`), por exemplo `escala-infraestrutura-2026-12-01_2026-12-30.pdf`.

## Problemas

Se aparecer **Não foi possível gerar o PDF da escala.**, recarregue a página (o gerador de PDF é baixado só no primeiro uso) e tente novamente.
