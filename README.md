<p align="center">
  <img src="assets/logo-stacked.svg" alt="Coinple" width="160">
</p>

<h1 align="center">Coinple</h1>

<p align="center">
  Gestão de finanças partilhada para casais.<br>
  <a href="https://jehnabarro.github.io/Coinple/"><strong>Abrir a app</strong></a>
</p>

<p align="center">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white">
  <img alt="Claude API" src="https://img.shields.io/badge/IA-Claude_API-D97757?logo=anthropic&logoColor=white">
  <img alt="GitHub Pages" src="https://img.shields.io/badge/deploy-GitHub_Pages-222222?logo=githubpages&logoColor=white">
  <img alt="Versão" src="https://img.shields.io/badge/vers%C3%A3o-1.7.1-f7a8a3">
</p>

---

## Sobre

**Coinple** (*Coin* + *Couple*) junta as finanças de duas pessoas num só espaço. Cada pessoa entra com a sua conta Google, o casal regista despesas e orçamentos, e os dados ficam sincronizados em tempo real nos dois telemóveis.

<!-- Capturas de ecrã: guarde as imagens em docs/ e descomente as linhas abaixo.
<p align="center">
  <img src="docs/inicio.png" alt="Ecrã inicial" width="240">
  <img src="docs/despesa.png" alt="Nova despesa" width="240">
  <img src="docs/eventos.png" alt="Eventos" width="240">
</p>
-->

## Funcionalidades

- **Espaço do casal:** uma pessoa cria o espaço e recebe um código de convite; a outra entra com esse código.
- **Despesas:** valor, descrição, data, quem pagou e categoria, com filtros, edição e remoção.
- **Orçamentos mensais:** valor total do mês e valores por categoria.
- **Eventos:** viagens ou ocasiões com emoji, orçamento próprio, datas e categorias. Cada despesa pode ficar ligada a um evento.
- **Painel e relatório:** estado do orçamento e despesas recentes.
- **Leitura de recibos com IA:** fotografa um recibo e o Claude preenche o valor, o estabelecimento, a data e a categoria sugerida.
- **Sincronização em tempo real** entre os dois dispositivos.
- **Exportação para Excel** como cópia de segurança local.
- **Atalho no telemóvel:** pode ser adicionada ao ecrã principal como uma app.

## Stack

| Camada | Tecnologia |
| --- | --- |
| Front-end | HTML, CSS e JavaScript, sem framework nem passo de build |
| Autenticação | Supabase Auth com Google OAuth |
| Base de dados | Supabase (PostgreSQL) com Row Level Security, funções RPC e Realtime |
| IA | API do Claude (Anthropic), com envio de imagem |
| Exportação | SheetJS |
| Alojamento | GitHub Pages |
| Desenvolvimento | Claude Code |

## Arquitetura

A app corre inteiramente no browser e fala diretamente com o Supabase e com a API do Claude, sem servidor próprio.

```mermaid
flowchart LR
    U["Browser / telemóvel"] -->|"Login com Google"| A["Supabase Auth"]
    U -->|"Consultas e RPC"| D[("Supabase PostgreSQL + RLS")]
    D -->|"Realtime: alterações do casal"| U
    U -->|"Foto do recibo"| C["API do Claude"]
```

- **Isolamento por casal:** todas as tabelas têm Row Level Security. Cada utilizador só vê as linhas do seu casal, através da função `my_couple_id()`, que lê o `couple_id` do perfil autenticado.
- **Perfil automático:** o trigger `on_auth_user_created` cria o perfil (nome, email e foto da conta Google) no primeiro login.
- **Tempo real:** a app subscreve alterações em `expenses`, `budgets`, `monthly_budgets` e `profiles`, filtradas pelo `couple_id`.

## Modelo de dados

| Tabela | Conteúdo |
| --- | --- |
| `couples` | Espaço do casal e código de convite |
| `profiles` | Utilizador (nome, email, foto) ligado ao casal |
| `monthly_budgets` | Orçamento total por mês (`YYYY-MM`) |
| `budgets` | Orçamento por categoria e mês |
| `couple_events` | Eventos com orçamento, datas e categorias |
| `expenses` | Despesas, com quem pagou e evento opcional |

O esquema completo, com as políticas de segurança, está em [`supabase-schema.sql`](supabase-schema.sql).

## Estrutura do projeto

```
Coinple/
├── index.html
├── manifest.json
├── supabase-schema.sql
├── assets/                  # logótipos e ícones
├── css/parts/
│   ├── base.css
│   ├── components.css
│   └── screens.css
└── js/
    ├── app.js
    ├── core/
    │   ├── config.js        # URL e chave pública do Supabase, versão da app
    │   ├── auth.js          # login com Google via Supabase
    │   ├── db.js            # acesso aos dados, RPC e Realtime
    │   ├── ai.js            # leitura de recibos com o Claude
    │   ├── state.js
    │   ├── utils.js
    │   └── navigation.js
    ├── components/
    │   └── components.js
    └── features/
        ├── auth-flow.js
        ├── dashboard.js
        ├── expenses.js
        ├── budgets.js
        ├── events.js
        └── profile.js
```

## Correr localmente

### 1. Supabase

1. Crie um projeto em [supabase.com](https://supabase.com).
2. No **SQL Editor**, execute o ficheiro `supabase-schema.sql`.
3. Ative o Realtime nas tabelas que a app subscreve:

   ```sql
   alter publication supabase_realtime
     add table public.expenses, public.budgets, public.monthly_budgets, public.profiles;
   ```

4. Copie o **Project URL** e a **anon key** das definições de API do projeto para `js/core/config.js` (`SUPABASE_URL` e `SUPABASE_ANON_KEY`).

### 2. Login com Google

1. No [Google Cloud Console](https://console.cloud.google.com/), crie uma credencial **OAuth Client ID** do tipo **Web application**.
2. Em **Authorized redirect URIs**, adicione `https://<id-do-projeto>.supabase.co/auth/v1/callback`.
3. No Supabase, em **Authentication → Providers → Google**, ative o provider e cole o Client ID e o Client Secret.
4. Em **Authentication → URL Configuration**, adicione `http://localhost:3457` e o URL de produção aos **Redirect URLs**.

### 3. Servidor local

```bash
npx serve -l 3457 .
```

Abra [http://localhost:3457](http://localhost:3457).

### 4. Leitura de recibos (opcional)

Nas **Definições** da app, cole uma chave da API da Anthropic. A chave fica guardada apenas no `localStorage` do browser.

## Segurança e privacidade

- A `anon key` em `config.js` é pública por natureza: o acesso aos dados é controlado pelas políticas de Row Level Security, não pela chave.
- Cada casal só consegue ler e escrever os seus próprios dados.
- A chave da Anthropic nunca é enviada para o Supabase. Fica no browser de quem a introduziu e é usada apenas nos pedidos à API do Claude.

## Próximos passos

- Mover a chamada à API do Claude para uma Supabase Edge Function, para que a chave deixe de ficar no browser.
- Adicionar um service worker para uso offline.
- Adicionar testes automáticos.

## Autora

Projeto pessoal de **Jéssica Nabarro de Aguiar**, desenvolvido com o Claude Code como ferramenta de programação assistida por IA.

[GitHub](https://github.com/JehNabarro) · [Portfólio](https://nabarro.site.je)
