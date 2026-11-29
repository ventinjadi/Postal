# Postal
PWA pessoal de experiências e viagens. Login por e-mail e senha no Supabase; tabela postal_state isolada por usuário com RLS. 
## Google Drive
1. Ative Google Drive API no projeto Google Cloud.
2. Crie OAuth Client ID de aplicativo Web e autorize a origem https://ventinjadi.github.io (sem /Postal).
3. Se o app estiver em teste, inclua o próprio e-mail como test user. Copie somente o Client ID para Configurações > Google Drive no Postal e autorize.
4. O app usa Google Identity Services com escopo drive.file. O token é mantido somente na memória e expira; reconecte quando solicitado.
Fotos originais e anexos (PDF/imagem, até 20 MB por arquivo) são enviados ao Drive privado, organizados em Postal/ano/categoria/experiência. IDs são sincronizados pelo Supabase; fotos podem ser armazenadas em cache local para visualização offline. Remover uma referência não apaga o arquivo do Drive. Se cancelar um formulário após upload, os arquivos já enviados ficam preservados no Drive. Para migrar fotos legadas, conecte o Drive e use Migrar fotos antigas nas configurações. Exporte um backup antes; fotos antigas já comprimidas não recuperam a resolução original. Backup JSON após migração contém referências, não os arquivos binários do Drive.
Publicação GitHub Pages: main / root.
