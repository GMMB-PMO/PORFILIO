# Gestão de Saídas | Portfólio

Aplicação web estática para visualização mensal da programação de saídas de campo e atividades por projeto.

## Arquivos

- `index.html` — aplicação completa (HTML, CSS e JavaScript).
- `README.md` — este guia.
- `.gitignore` — arquivos locais que não devem ser enviados ao Git.

## Como publicar pelo GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `gestao-saidas-portfolio`).
2. Envie os arquivos deste pacote para a raiz do repositório. O arquivo principal deve continuar com o nome `index.html`.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Aguarde a publicação. O GitHub exibirá o endereço do site na mesma página de Pages.

## Observações importantes

- Esta versão é uma aplicação estática: o GitHub Pages hospeda os arquivos, mas não fornece banco de dados compartilhado nem autenticação.
- Os dados locais do navegador ficam armazenados no próprio dispositivo/navegador e não são sincronizados automaticamente entre usuários.
- A leitura de planilhas `.xlsx` depende da biblioteca ExcelJS carregada por CDN; portanto, é necessária conexão com a internet durante a importação.
- Para uso colaborativo com histórico centralizado de versões, será necessário integrar um backend/banco de dados e autenticação.

## Desenvolvimento local

Basta abrir `index.html` em um navegador moderno. Para testar importação de planilhas, mantenha conexão com a internet para carregar a biblioteca externa.
