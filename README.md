# Valor HSE — mensagem de fim de ano

Página estática responsiva, feita apenas com HTML e CSS, sem frameworks, bibliotecas, fontes externas ou serviços de CDN.

## Estrutura do projeto

```text
.
├── index.html
├── styles.css
├── README.md
└── arquivos/
    ├── antonio_andre2a.jpg
    ├── download.png
    ├── faviconV2.png
    └── mensagem-fim-de-ano.mp3
```

## Arquivos de mídia

- `arquivos/download.png` — logo horizontal da Valor HSE usada na página.
- `arquivos/antonio_andre2a.jpg` — foto do Eng. Antonio André da Costa, exibida em formato circular.
- `arquivos/mensagem-fim-de-ano.mp3` — mensagem reproduzida no player e disponibilizada pelo link alternativo.
- `arquivos/faviconV2.png` — símbolo reduzido da marca; não é necessário para a página.

Mantenha os nomes, extensões e a pasta `arquivos/` como estão. A página referencia esses arquivos diretamente e não os move nem renomeia.

## Visualizar localmente

Abra `index.html` em um navegador atualizado para conferir a página. Para testar também o áudio, inicie um servidor HTTP local na pasta do projeto — por exemplo, com `python -m http.server 8000` — e acesse `http://localhost:8000`. Alguns navegadores restringem o carregamento de mídia ao abrir a página diretamente por `file://`. O player não inicia automaticamente; pressione o controle de reprodução para ouvir a gravação.

## Publicar no GitHub Pages

1. Adicione `index.html`, `styles.css`, `README.md` e a pasta `arquivos/` com seus arquivos originais à raiz do repositório.
2. Envie as alterações para o GitHub.
3. No repositório, abra **Settings → Pages**.
4. Em **Build and deployment**, selecione **Deploy from a branch**.
5. Escolha a branch publicada e a pasta `/(root)`; clique em **Save**.
6. Aguarde a publicação e abra o endereço informado pelo GitHub Pages.

Os caminhos da logo, da foto e do áudio são relativos, então a página também funciona quando publicada dentro de um subcaminho de repositório no GitHub Pages.
