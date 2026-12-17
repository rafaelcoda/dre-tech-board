# DRE Tecnologia · Grupo Ricci

Dashboard de custos de tecnologia com análise de variação (volume × preço × pontual) e validação de provisão por fornecedor.

- Front-end estático (HTML + supabase-js + Chart.js), publicado no Netlify.
- Dados: Supabase `gestao-dre-tech` (RLS ativo; acesso por login com e-mail liberado em `app_allowed_emails`).
- Abas: Visão geral · Variação · Provisão · Configurações (itens, preços, quantidades por mês, limites de alerta).

## Liberar um usuário
1. Criar o usuário em Supabase → Authentication → Users.
2. `insert into app_allowed_emails (email) values ('nome@empresa.com.br');`

## Deploy
Netlify publica a raiz do repositório (`netlify.toml`). Não há build.
