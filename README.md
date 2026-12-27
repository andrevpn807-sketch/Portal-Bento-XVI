# Portal Pe. André Ratzinger

Projeto inicial em Next.js, preparado para publicação na Vercel. Identidade visual: Vaticano clássico, dourado, branco, vinho e tons de marfim.

## Requisitos
- Node.js 20 ou superior
- Conta gratuita no Supabase
- Conta na Vercel

## Executar localmente
1. Extraia o ZIP.
2. No terminal, dentro da pasta do projeto, execute `npm install`.
3. Copie `.env.example` para `.env.local`.
4. Preencha `NEXT_PUBLIC_SUPABASE_URL` e `NEXT_PUBLIC_SUPABASE_ANON_KEY` com os dados do projeto Supabase.
5. Execute `npm run dev` e abra `http://localhost:3000`.

## Configurar painel administrativo
1. Crie um projeto no Supabase.
2. Em Authentication, crie o usuário administrador (não compartilhe a senha).
3. No SQL Editor, execute o conteúdo de `supabase/schema.sql`.
4. Copie o UUID desse usuário na tabela Authentication > Users.
5. Execute no SQL Editor: `insert into public.admins (user_id) values ('UUID_DO_USUARIO');`
6. Configure as variáveis de ambiente no projeto local e na Vercel.

O painel fica em `/admin`. O login fica em `/admin/login`. Apenas usuários cujo UUID esteja na tabela `admins` podem acessar o painel e criar publicações. As políticas RLS do banco também protegem os dados.

## Publicar na Vercel
1. Envie esta pasta para um repositório GitHub.
2. Na Vercel, escolha **Add New > Project** e importe o repositório.
3. Adicione as duas variáveis de ambiente do Supabase.
4. Clique em **Deploy**.

A Vercel fornecerá um endereço `*.vercel.app`.

## Observações
- Este é um projeto inicial funcional para evoluir. O formulário de publicação grava texto e título no Supabase; upload de imagens e editor visual podem ser adicionados em uma próxima etapa.
- As páginas de conteúdo têm estrutura inicial e textos de apresentação, ainda sem integração automática com calendário litúrgico ou feed de notícias.
- Não coloque senhas ou chaves secretas no código. A chave `anon`/publishable do Supabase é própria para uso no cliente quando as políticas RLS estão configuradas corretamente.
