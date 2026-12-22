# Urna · Igreja Verbo da Vida – Marcolândia/PI

| Endereço | O que é |
|---|---|
| `/` | Urna dos liderados (3 melhores líderes) — mesmo link de sempre |
| `/voluntarios/` | Urna dos líderes (3 melhores voluntários) |
| `/painel/` | Painel de apuração (login de administrador) |

Os votos ficam no **Firebase (Firestore)**, não mais no Jotform.

## Configurar o Firebase (uma vez, ~10 min)
1. Entre em https://console.firebase.google.com → **Adicionar projeto** (ex.: `urna-verbo`).
2. **Criar > Firestore Database** → criar banco → local `southamerica-east1 (São Paulo)` → modo produção.
3. Aba **Regras** do Firestore → apague tudo, cole o conteúdo de `firestore.rules` → **Publicar**.
4. **Criar > Authentication** → Começar → **E-mail/senha** → ativar. Aba **Usuários** → **Adicionar usuário** (seu e-mail e uma senha): é o login do painel.
5. Authentication > **Configurações > Domínios autorizados** → adicionar `verbothe.github.io`.
6. **Configurações do projeto (engrenagem) > Seus apps > </> Web** → registrar app → copie o `firebaseConfig` e cole em `firebase-config.js`.
7. Suba os arquivos para o GitHub (repositório `UrnaAvaliacao`), esperando ~1 min.

## Levar os votos já feitos (do Jotform) para o Firebase
Abra `/painel/`, entre, aba **Dados → Levar votos do Jotform**. Escolha as planilhas, uma por vez (liderados; voluntários 1; voluntários 2). Cada pessoa vira um registro e não consegue votar de novo.

## Liberar alguém para votar de novo
No painel, aba Registros → Excluir → "apagar definitivamente". No celular da pessoa, abra o link com `?liberar=verbo21`.

## Painel dentro do app VerboMarcolândia
Em Perfil → Acessos da urna, o administrador do app escolhe quem vê o painel (leitura ou administrador). O app abre `/painel/?app=1` com um token do Firebase para administradores (as regras do Firestore conferem o `nivel`). Quem tem leitura não entra no Firebase: recebe os votos pelo app, sem nomes e fora de ordem. "Configurar o painel" no app publica as regras e mantém o login antigo do painel como administrador.
