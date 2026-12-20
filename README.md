# Contagem do salão

Aplicativo web para contar as pessoas sentadas em um salão, com mapa das cadeiras em 2D e 3D.

**Abrir:** https://bascowave.github.io/alcance-contagem/

- Toque ou arraste nas cadeiras para marcar, ou informe a quantidade por fileira.
- Ajuste o número de cadeiras de cada fileira.
- Some quem está em pé, a equipe e as crianças.
- Salve a contagem no histórico ou copie o resumo.

Não há login nem servidor: os dados ficam no `localStorage` do navegador de quem usa.

Tudo está em `index.html`, sem etapa de build. O 3D usa Three.js, carregado de uma CDN.
