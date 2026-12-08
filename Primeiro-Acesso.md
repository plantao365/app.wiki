# Primeiro acesso: master key, convites e convidados

## Master key

Acesso de bootstrap para o primeiro login, antes de o SSO estar pronto ou de existirem gestores. É também o único login em desenvolvimento sem SSO (não existe mais IdP simulado).

1. Gere uma senha aleatória e guarde em um cofre:

   ```bash
   echo "sk-$(openssl rand -hex 24)"
   ```

   No PowerShell:

   ```powershell
   "sk-" + -join ((1..24) | ForEach-Object { '{0:x2}' -f (Get-Random -Max 256) })
   ```

   O prefixo `sk-` é só convenção (a mesma da master key do LiteLLM); a API exige apenas 12+ caracteres.

2. Defina (os dois, ou nenhum) `MASTER_USERNAME` e `MASTER_PASSWORD` (12+ caracteres): no Secret `plantao365-secret` (Kubernetes) ou no `.env` (compose).
3. Reinicie a API (`kubectl -n plantao365 rollout restart deploy/plantao365-api` ou `docker compose up -d`).
4. Na tela de login, abra **Acesso master**, informe usuário e senha e clique em **Entrar como master**.

![Acesso master](images/login-master.png)

Regras:

- O usuário master é gestor, fica **fora do rodízio** e não aparece em Membros.
- Ações ficam na auditoria (`master.login` e demais).
- Após **5 falhas em 15 minutos** o login master é bloqueado (HTTP 429) até a janela esvaziar.
- Remover as variáveis desativa o acesso e encerra as sessões master. Recomendado após cadastrar os gestores reais.
- Use senha forte e HTTPS; não reutilize senhas.

## Gestores iniciais

A cada subida a API cria como gestores os e-mails de `MANAGER_EMAILS` que ainda não existem (usuários existentes não mudam). Os demais são cadastrados por um gestor em **Membros**. Em produção é preciso `MANAGER_EMAILS` ou a master key.

## Convite

Cadastrar um usuário em **Membros > Novo membro** cria o acesso: ele entra via SSO (o cadastro é associado pelo e-mail) e a marca "Aguardando primeiro acesso" some quando ele entra. Vincular a pessoa a uma equipe é um **convite** com papel, ingresso e rodízio: ela recebe um e-mail (ou o link copiado pelo gestor), entra e **aceita ou recusa** em **Convites**; só depois de aceitar passa a fazer parte da equipe.

![Membros](images/members.png)

## Convidado

Quem entra via SSO **sem convite** e sem vínculo com equipe não tem papel e entra como **Convidado**: só lê o calendário da escala publicada, os feriados e os horários; qualquer outra rota ou alteração responde 403. Um gestor pode vinculá-lo a uma equipe depois.

## Papéis e permissões

O acesso é por permissão, agrupada em papéis: Admin (o usuário master), Convidado, Gestor e Membro de fábrica, mais os que o Admin cadastrar em **Configuração > Papéis**. O papel é por equipe. Detalhes, matriz e passo a passo em [[Papeis-e-Permissoes]].

| Papel | Acessa |
| --- | --- |
| Admin | tudo, inclusive papéis e plugins |
| Gestor | Escala, Equipes, Membros, Feriados, Férias, Auditoria e Plugins, além das telas de membro |
| Membro | Plantão, Calendário, Trocas, Saldo, Perfil |
| Convidado | somente Calendário (escala publicada) e feriados |
