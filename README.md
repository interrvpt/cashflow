# Cashflow

Aplicativo pessoal de conferência de recebimentos. Separa o status da plataforma do crédito real no banco, permite conciliar um crédito com vários saques e acompanha os valores originais na moeda de origem.

## Acessar
Abra [Cashflow](https://interrvpt.github.io/cashflow/). Esta versão usa GitHub Pages, branch main, raiz do repositório.

Os arquivos prontos para publicação estão na raiz. O arquivo `source.zip` contém o projeto completo para desenvolvimento e manutenção. Não publique nenhum histórico, arquivo de backup nem extrato bancário.

## Usar

- No primeiro acesso, crie uma senha de pelo menos 4 caracteres. Guarde-a: não existe recuperação de senha.
- Para incluir um histórico existente, use **Importar histórico** e selecione o JSON privado. Confira os lançamentos e os créditos antes de importar.
- Registre novos recebimentos das plataformas e créditos do banco manualmente. Um crédito com vínculo provável deve ser conferido antes de ser marcado como confirmado.
- Use **Exportar backup** regularmente. O arquivo exportado é JSON legível, sem criptografia; mantenha-o em local privado e não o envie ao GitHub.
- Os dados ficam criptografados no IndexedDB do navegador, não no GitHub. Não há sincronização entre dispositivos ou perfis. Limpar dados do site ou remover o navegador pode apagar seus registros.
- Após a primeira visita online e instalação bem-sucedida do service worker, o aplicativo também pode abrir offline. O navegador pode limpar o cache; mantenha um backup.
- O endereço público contém apenas o app, sem seus registros financeiros. Não compartilhe seu backup ou sua senha.

## Desenvolvimento

Node.js 22.12+ ou 24+. Execute `npm install`, `npm run dev` e abra o endereço localhost indicado. `npm run typecheck`, `npm test` e `npm run build` validam e geram a pasta `docs/`.

A criptografia local requer HTTPS ou localhost. O código não utiliza API externa nem ChatGPT. Não há garantia de proteção contra extensões maliciosas, malware ou alterações no código servido pelo host.
