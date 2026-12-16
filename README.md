# Basquete Monte Sião
Base inicial React + Vite + Supabase.

1. Instale Node.js LTS.
2. Copie `.env.example` para `.env.local` (a chave fornecida é pública, nunca use service_role).
3. Execute `npm install` e `npm run dev` no terminal da pasta.
4. Abra o endereço indicado pelo Vite. Configure o Site URL e os Redirect URLs no Supabase Auth para o endereço usado antes de testar confirmação e recuperação de senha.

Inclui login, cadastro, recuperação de senha e lista de jogadores. Ranking, avaliações, edição de perfil, sorteio, partidas e painel admin ainda serão implementados. Não testado contra o Supabase real.
