# Cashflow

Aplicativo pessoal de conferência de recebimentos. Separa o status da plataforma do crédito real no banco, permite conciliar um crédito com vários saques e acompanha os valores originais na moeda de origem.

## Publicar gratuitamente no GitHub Pages

1. Crie um repositório público com o nome `cashflow`. **Publique apenas o código deste projeto; nunca o histórico, extrato ou backup.**
2. Envie o conteúdo deste projeto para a raiz do repositório (`docs/`, `src/`, `public/` etc.). Não envie `node_modules/`.
3. Em Settings → Pages → Build and deployment, selecione **Deploy from a branch**, branch `main`, pasta `/docs` e clique em Save.
4. Aguarde a publicação e abra o endereço exibido pelo GitHub Pages.

A pasta `docs/` contém a versão compilada pronta para publicar.

## Usar
- Na primeira visita, crie uma conta privada (preferencialmente o e-mail associado à organização Supabase), confirme o e-mail se solicitado e entre.
- Escolha um PIN de no mínimo 4 caracteres. Se já houver um cofre local no navegador, selecione **Vincular e abrir** com o PIN existente: a cópia original local será preservada.
- No celular, entre com a mesma conta e desbloqueie com o mesmo PIN. Os dados só são sincronizados após vincular o cofre.
- Os dados enviados ao Supabase são registros criptografados, isolados por usuário com Row Level Security. A senha da conta e o PIN são independentes; um PIN curto tem menor resistência a tentativas de adivinhação caso o arquivo criptografado seja obtido.
- Alterações sincronizadas exigem internet. Com uma sessão válida e uma cópia local, a consulta pode funcionar offline. O modo apenas local continua independente e permite registros offline.
- Exporte backups periodicamente. São arquivos JSON não criptografados, mantenha-os privados.
- Nunca envie o histórico ou backups ao GitHub.

## Desenvolvimento

Node.js 22.12+ ou 24+. Execute `npm install`, `npm run dev` e abra o endereço localhost indicado. `npm run typecheck`, `npm test` e `npm run build` validam e geram a pasta `docs/`.

A criptografia local requer HTTPS ou localhost. O código não utiliza API externa nem ChatGPT. Não há garantia de proteção contra extensões maliciosas, malware ou alterações no código servido pelo host.

### Configuração do Supabase
Aplique `supabase/migrations/001_cashflow_vaults.sql`, habilite o provedor de e-mail e configure o URL do site e o redirect permitido para o endereço do Cashflow. Crie um arquivo `.env.local` com `VITE_SUPABASE_URL` e `VITE_SUPABASE_PUBLISHABLE_KEY`. Use apenas a chave publicável, nunca a secret/service_role. Com as variáveis vazias o app usa o modo local.

