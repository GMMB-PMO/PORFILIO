[README.md](https://github.com/user-attachments/files/35757912/README.md)
# Gestão de Saídas | Portfólio

Aplicação web para consulta e gestão do calendário de saídas e atividades do portfólio.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub.
2. Envie os arquivos desta pasta para a raiz do repositório (`index.html`, `README.md` e `.nojekyll`).
3. No repositório, acesse **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois salve.
6. Aguarde a publicação e abra o endereço informado pelo GitHub Pages.

## Dependência externa

A aplicação carrega o ExcelJS 4.4.0 por CDN (`cdn.jsdelivr.net`). A exportação e os recursos que dependem dessa biblioteca exigem conexão com a internet.

## Armazenamento e histórico

As importações, versões e dados locais são armazenados no navegador por meio de `localStorage` e `IndexedDB`. O GitHub Pages hospeda os arquivos estáticos, mas não sincroniza automaticamente esse histórico entre navegadores ou computadores. Limpar os dados do navegador pode apagar o histórico local.

## Observação de segurança

A senha de exclusão configurada na interface é uma proteção básica no lado do cliente. Como o código é público no repositório, ela pode ser encontrada por quem inspecionar os arquivos. Não use essa senha como mecanismo de segurança para dados sensíveis.
