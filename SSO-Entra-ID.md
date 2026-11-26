# SSO com Microsoft Entra ID

O login corporativo usa OpenID Connect com o Microsoft Entra ID. Entra quem tem o e-mail pré-cadastrado; quem não tem vira [[convidado|Primeiro-Acesso]] (somente leitura).

## Registrar o aplicativo

1. Portal Azure: **Microsoft Entra ID > Registros de aplicativo > Novo registro**.
2. Tipo de conta: **apenas este diretório** (locatário único).
3. **URI de redirecionamento**, plataforma **Web**: `https://<seu-dominio>/auth/callback` (mesmo valor de `OIDC_REDIRECT_URI`). Para testes locais: `http://localhost:8080/auth/callback` (compose) ou `http://localhost:5173/auth/callback` (`npm run dev`).
4. **Certificados e segredos**: crie um segredo do cliente e use o valor em `OIDC_CLIENT_SECRET`.
5. **Visão geral**: copie o ID do aplicativo (`OIDC_CLIENT_ID`) e o ID do diretório (locatário).

## Variáveis

```env
OIDC_ISSUER=https://login.microsoftonline.com/<tenant-id>/v2.0
OIDC_CLIENT_ID=<application-id>
OIDC_CLIENT_SECRET=<client-secret>
OIDC_REDIRECT_URI=https://plantao.suaempresa.com/auth/callback
```

## Permissões

Escopos solicitados: `openid`, `profile`, `email` e `User.Read` (Microsoft Graph). `User.Read` baixa a foto do usuário a cada login, exibida no menu e na escala. Em **Permissões de API**, confirme **Microsoft Graph > User.Read (delegada)**; sem ela, ou sem foto no diretório, aparecem as iniciais.

## Validação

1. Abra a URL pública: a tela de login mostra **Entrar com Microsoft**.
2. Entre com um e-mail pré-cadastrado em **Membros** ou listado em `MANAGER_EMAILS`.

![Tela de login com SSO e acesso master](images/login-master.png)

Problemas comuns: [[Solucao-de-Problemas]].
