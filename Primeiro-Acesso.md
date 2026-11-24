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

- O usuário master é gestor, fica **fora do rodízio** e não aparece em Equipe.
- Ações ficam na auditoria (`master.login` e demais).
- Após **5 falhas em 15 minutos** o login master é bloqueado (HTTP 429) até a janela esvaziar.
- Remover as variáveis desativa o acesso e encerra as sessões master. Recomendado após cadastrar os gestores reais.
- Use senha forte e HTTPS; não reutilize senhas.

## Gestores iniciais

A cada subida a API cria como gestores os e-mails de `MANAGER_EMAILS` que ainda não existem (usuários existentes não mudam). Os demais são cadastrados por um gestor em **Equipe**. Em produção é preciso `MANAGER_EMAILS` ou a master key.

## Convite

Cadastrar um usuário em **Equipe > Pré-cadastrar membro** é o convite: ele entra via SSO com o papel atribuído e recebe um e-mail. A marca "Aguardando primeiro acesso" some quando ele entra.

![Equipe](images/members.png)

## Convidado (guest)

Quem entra via SSO **sem convite** vira `guest`: só lê o calendário da escala publicada e os feriados; qualquer outra rota ou alteração responde 403. Um gestor pode convidá-lo depois (promove o mesmo usuário) ou rebaixar alguém para convidado em Equipe.

## Papéis

| Papel | Acessa |
| --- | --- |
| `manager` (gestor) | tudo: Escala, Equipe, Feriados, Férias, Auditoria, além das telas de membro |
| `member` (membro) | Minha escala, Calendário, Trocas, Saldo, Perfil |
| `guest` (convidado) | somente Calendário (escala publicada) e feriados |
