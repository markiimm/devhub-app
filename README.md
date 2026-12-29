# devHub

Hub pessoal para devs guardarem anotações, snippets, erros resolvidos e ideias, organizados por projeto. Em desenvolvimento.

## O que tem

- **Dashboard** com contadores e mapa de atividade
- **Dev Brain** para comandos, conceitos e anotações
- **Vaults** de código, erros, ideias e ferramentas
- **Project Lab** com tarefas, problemas e atualizações de cada projeto
- Perfil público com dados do GitHub, feed e biblioteca de snippets
- Plano Pro opcional pela Stripe

## Stack

Next.js 14 (App Router) · TypeScript · Tailwind CSS · Supabase · Stripe

## Rodar

1. Crie um projeto no Supabase e rode `supabase/schema.sql` no SQL Editor.
2. Copie `.env.local.example` para `.env.local` e use a URL e a chave do **seu** projeto.
3. `npm install` e `npm run dev`.

Sem as chaves da Stripe, a página de planos mostra "em breve" e o resto funciona.
