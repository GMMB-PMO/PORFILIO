[README.md](https://github.com/user-attachments/files/35828376/README.md)
# Gestão de Saídas | Portfólio

Aplicação estática para acompanhamento mensal da programação de saídas de campo e comparação de versões de planilhas Excel.

## Publicação no GitHub Pages

1. Envie `index.html`, `README.md` e `.nojekyll` para a raiz do repositório existente.
2. Em **Settings → Pages**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`.
3. Após o deploy, atualize o navegador com `Ctrl + F5`.

## Destaques de alterações

- Novas saídas: destaque verde na data em que foram incluídas.
- Saídas removidas/canceladas: destaque vermelho na data que deixou de constar na nova versão.
- O histórico exibe a coluna **Data impactada**; em remanejamentos, mostra a data anterior e a nova.

## Armazenamento

Esta versão é uma aplicação estática. Histórico, snapshots e arquivos Excel originais ficam no armazenamento local do navegador (localStorage/IndexedDB), não sincronizados entre dispositivos pelo GitHub Pages.
