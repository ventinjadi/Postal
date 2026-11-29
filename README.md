# Postal
PWA pessoal de experiências e viagens. Login por e-mail e senha no Supabase, dados isolados por RLS.
## Google Drive
Ative Google Drive API; no OAuth Web Client adicione a origem https://ventinjadi.github.io e o URI de redirecionamento https://xnqhbicvmjzqxzqnatqp.supabase.co/functions/v1/postal-drive.
Configure os segredos POSTAL_GOOGLE_CLIENT_ID, POSTAL_GOOGLE_CLIENT_SECRET e POSTAL_DRIVE_ENCRYPTION_KEY (aleatório, pelo menos 32 caracteres) nas Edge Functions do Supabase. Nunca coloque esses segredos no GitHub ou no frontend. Não troque a chave de criptografia sem migrar as credenciais. A função postal-drive valida a sessão Supabase, usa state de uso único e PKCE, armazena refresh tokens criptografados e retorna tokens de acesso temporários somente ao usuário autenticado. O callback público valida o state; as tabelas de credenciais não são acessíveis ao cliente.
Conecte uma vez em Configurações. A renovação automática funciona enquanto a autorização Google permanecer válida. Em modo Testing, refresh tokens de apps externos com drive.file expiram em sete dias; use In production para evitar essa expiração específica.
Fotos originais e anexos (PDF/imagem, até 20 MB por arquivo) vão ao Drive privado em Postal/ano/categoria/experiência. O Supabase guarda referências; fotos podem ficar em cache local. Arquivos removidos do Postal permanecem no Drive. Use Migrar fotos antigas após conectar. Backups JSON contêm referências e não os binários já enviados.
Publicação: GitHub Pages, main / root.
