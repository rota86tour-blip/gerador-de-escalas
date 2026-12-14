# Gerador de Escalas

Aplicação privada em React + Vite + Supabase. Banco configurado no projeto `axuljlelaewtuqajebgo`.

## Rodar no computador
1. Instale Node.js LTS: https://nodejs.org
2. Extraia esta pasta.
3. Abra o terminal nesta pasta e execute `npm install`.
4. Execute `npm run dev -- --host 0.0.0.0`.
5. Abra o endereço local mostrado no terminal.

## Publicação
O projeto pode ser publicado no GitHub Pages via GitHub Actions, Vercel ou Netlify. Configure o build com `npm run build` e diretório `dist`.

## Segurança / login
O frontend usa apenas a chave publishable do Supabase. O banco tem RLS habilitado e só permite que o usuário autenticado veja e altere os próprios registros. Desative novos cadastros em Authentication > Sign In / Providers > Email > Allow new users to sign up. Crie seu usuário em Authentication > Users > Add user.

## Limites desta primeira versão
O gerador implementa ciclos 5x2, 6x1, 4x2, 12x36, 12x24 e personalizado, com ajuste manual por dia. Ainda não faz validação trabalhista completa, regras de convenções coletivas, feriados ou cálculo de intervalos intrajornada. Confira as escalas antes de uso oficial.

## Publicar pelo GitHub Pages
1. Crie um repositório chamado exatamente `gerador-de-escalas`.
2. Envie todos os arquivos desta pasta para a branch `main`.
3. No GitHub, abra Settings > Pages e escolha **GitHub Actions** como fonte.
4. Acesse a aba Actions e aguarde o workflow **Publicar Gerador de Escalas** terminar.
5. O endereço ficará no formato `https://SEU-USUARIO.github.io/gerador-de-escalas/`.

A página publicada exige login do Supabase; os registros permanecem protegidos por RLS.
