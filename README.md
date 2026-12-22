# Editor de PDF

Edite o texto de um PDF direto no navegador: abra o arquivo, clique no trecho, reescreva e baixe a versão nova. O arquivo fica no navegador. Se algum trecho só puder ser coberto, o editor avisa ao salvar. Não use a ferramenta para ocultar informações sigilosas.

**No ar:** https://yuyukiin.github.io/editor-pdf/

## Como funciona

1. O [PDF.js](https://mozilla.github.io/pdf.js/) desenha cada página num `<canvas>` e extrai os trechos de texto com posição, tamanho e fonte.
2. Os trechos da mesma linha são unidos e viram blocos clicáveis por cima da página. A prévia ajusta a resolução ao tamanho da página e ao número de folhas. A cor de fundo e a do texto são amostradas dos pixels da própria página.
3. Ao baixar, `apagar.js` percorre o content stream de cada página editada acompanhando a matriz de texto, calcula a posição de cada glifo e troca os que caem num trecho editado por um deslocamento do mesmo tamanho dentro de um `TJ`. O texto antigo some do arquivo e o resto da linha fica exatamente no lugar.
4. O [pdf-lib](https://pdf-lib.js.org/) escreve o texto novo em Helvetica, Times ou Courier, pela família mais próxima da original (negrito e itálico incluídos).
5. O PDF gerado é relido com o PDF.js. Se em algum trecho ainda sobrar texto antigo (por exemplo, dentro de um Form XObject reaproveitado em várias páginas), ele é coberto com a cor do fundo e o usuário é avisado.

## Rodar localmente

Arquivo estático, sem build:

```bash
python -m http.server 8080
# http://localhost:8080
```

## Limites

- PDFs escaneados são imagens e não têm texto para editar.
- Texto dentro de Form XObjects não é apagado, só coberto, e o editor avisa quando isso acontece.
- Caracteres fora das fontes padrão do PDF viram `?`.

## Estrutura

- `index.html`: interface e lógica do editor.
- `apagar.js`: remoção do texto original direto no content stream da página.
- `vendor/`: PDF.js 3.11.174 (Apache 2.0) e pdf-lib 1.17.1 (MIT), servidos localmente.
- `assets/`: fontes Fraunces, Instrument Sans, JetBrains Mono e Caveat (todas OFL, via Google Fonts) e o favicon.

## Visual

Inspirado em revisão de provas de gráfica: papel com grão, caneta vermelha que risca e reescreve, carimbo de "aprovado" no download e uma mesa de corte verde como área de trabalho.
