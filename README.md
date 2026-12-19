# WSC Data Editor Pro — site para Google Chrome

Este projeto é um **site estático**. Não é aplicativo Android, não gera APK e não precisa ser instalado.

## Publicar/atualizar pelo GitHub Pages

1. Baixe e extraia este ZIP.
2. Abra o repositório `wsc-data-editor-pro` no GitHub.
3. Entre na pasta principal do repositório (raiz).
4. Envie o arquivo `index.html` e `README.md` (e `.nojekyll`, se aparecer).
5. Confirme a substituição dos arquivos existentes e faça o commit.
6. Aguarde o GitHub Pages publicar e abra o endereço do site no Google Chrome.
7. Se aparecer a versão antiga, atualize a página ou abra uma aba anônima.

## Conteúdo deste pacote

- `index.html` — site desta versão, com os editores visuais existentes e a ferramenta de extração/recompactação de ZIP.
- `.nojekyll` — configuração simples para publicação estática no GitHub Pages.

## Limitações importantes desta versão

- A extração é para arquivos ZIP; não inclui RAR ou 7Z.
- O extrator lista e permite baixar os arquivos extraídos e recompactá-los. Ainda não importa automaticamente todos os formatos internos de um Data Pack WSC para os formulários do editor.
- O editor visual gera `pack.yaml` e `my-steps.yaml` a partir das etapas criadas pelo usuário. Ainda não é um editor universal que reconhece e reescreve automaticamente todo o conteúdo de qualquer Data Pack.
- A validação, certificação e publicação oficial do pacote precisam ser feitas no fluxo oficial do DataPackStudio.

## Privacidade e armazenamento

Os dados do projeto são guardados localmente no navegador. Exporte cópias regularmente. Limpar os dados do Chrome pode apagar projetos locais.
