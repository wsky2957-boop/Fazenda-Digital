# Portal SEFAZ-SP — primeira versão conectável

## Configuração do Supabase
1. Crie um projeto gratuito em https://supabase.com/.
2. No SQL Editor, execute `supabase/schema.sql`.
3. Em Project Settings > API, copie Project URL e a chave `anon`/publishable.
4. Preencha `config.js`. Nunca coloque a chave `service_role` no site.

## Criar o Administrador Principal
1. Publique o site e crie uma conta com o e-mail do proprietário.
2. Confirme o e-mail.
3. Em Supabase > Authentication > Users, copie o UUID da conta verificada.
4. Execute no SQL Editor: `update public.profiles set role='principal_admin' where id='UUID_DA_CONTA_VERIFICADA';`
5. Entre novamente no portal.

O ID SA-MP é armazenado como identificação do personagem, mas não autentica a titularidade do ID sozinho. A conta é autenticada por e-mail e senha. Para validar o ID do jogador, será necessária integração ou código de verificação no servidor SA-MP.

## GitHub Pages
Envie os arquivos da raiz (`index.html`, `style.css`, `config.js`, `app.js`) e a pasta `supabase` para o repositório. Em Configurações > Páginas, publique a partir da ramificação principal e pasta raiz.

## Incluído nesta etapa
Layout responsivo, autenticação Supabase, perfil SA-MP, publicações de portarias/diários/transparência/CEGPIP, solicitação inicial de cadastro empresarial, consulta de empresas e protocolos, painel de publicação e gestão inicial de cargos com RLS.

## Ainda será desenvolvido
Upload de anexos, edição completa de registros, aprovação de empresas e CNPJ fictício, despesas e salários em módulos próprios, contratos com fotografias, atas detalhadas, organograma dinâmico, calendário, ouvidoria completa, Delegacia Tributária com processos e trilha de auditoria automática. Esta é uma base funcional inicial, não a implementação integral de todos os módulos.
