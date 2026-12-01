# Gerar o PDF do portfólio

1. Na raiz do repositório: `python3 -m http.server 8765`
2. Em outro terminal: `node tools/gerar-pdf.js` (precisa do Playwright com Chromium). Gera um PDF por página em `/tmp/claude-0/s/pdf-NN.pdf`.
3. Juntar na ordem (ex.: `pypdf`) e salvar como `mvp-portfolio-2026.pdf`.

O script força os elementos animados a aparecerem, troca o fundo com blur por gradiente fixo e reduz as imagens ao tamanho em que aparecem, para o PDF ficar em ~12 MB.

## PDF de 6 páginas (dez/2026)
Desde 01/12/2026 o `mvp-portfolio-2026.pdf` sai de `tools/pdf/portfolio-pdf.html`, um desenho próprio para A4 (não é cópia do site). Para gerar: sirva a raiz do repositório (`python3 -m http.server 8765`), abra `http://localhost:8765/tools/pdf/portfolio-pdf.html` no Playwright e use `page.pdf({ preferCSSPageSize: true, printBackground: true })`. Diferença em relação ao site: o PDF conta 10 sistemas no ar (o app André Fraga saiu das lojas).
