# Editor de PDF

Edite o texto de um PDF direto no navegador: abra o arquivo, clique no trecho, reescreva e baixe a versão nova. Nada é enviado para servidor.

**No ar:** https://yuyukiin.github.io/editor-pdf/

## Como funciona

1. O [PDF.js](https://mozilla.github.io/pdf.js/) desenha cada página num `<canvas>` e extrai os trechos de texto com posição, tamanho e fonte.
2. Os trechos da mesma linha são unidos e viram blocos clicáveis por cima da página. A cor de fundo e a do texto são amostradas dos pixels da própria página.
3. Ao baixar, o [pdf-lib](https://pdf-lib.js.org/) cobre o texto antigo com um retângulo da cor do fundo e escreve o novo em Helvetica, Times ou Courier, pela família mais próxima da original (negrito e itálico incluídos).

## Rodar localmente

Arquivo estático, sem build:

```bash
python -m http.server 8080
# http://localhost:8080
```

## Limites

- PDFs escaneados são imagens e não têm texto para editar.
- O texto antigo fica coberto, não apagado: quem copiar o texto do PDF ainda pode encontrar o original.
- Caracteres fora das fontes padrão do PDF viram `?`.

## Estrutura

- `index.html`: interface e lógica do editor.
- `vendor/`: PDF.js 3.11.174 (Apache 2.0) e pdf-lib 1.17.1 (MIT), servidos localmente.
- `assets/`: fontes Fraunces, Instrument Sans, JetBrains Mono e Caveat (todas OFL, via Google Fonts) e o favicon.

## Visual

Inspirado em revisão de provas de gráfica: papel com grão, caneta vermelha que risca e reescreve, carimbo de "aprovado" no download e uma mesa de corte verde como área de trabalho.
