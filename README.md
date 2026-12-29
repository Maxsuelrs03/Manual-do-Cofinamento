# Página de vendas do Manual Visual do Confinamento

Arquivos prontos (estáticos) do site manualdoconfinamento.online.

- Publicação: a Vercel (projeto `manual-visual-do-confinamento`) publica sozinha cada commit na branch `main`.
- O código-fonte (React + Vite) fica no projeto de trabalho; aqui só entra o resultado do build.
- Botão de compra: link da oferta na Greenn com o tema "Manual do Confinamento" e os 3 order bumps.
  As UTMs, fbclid, src e sck da página seguem para o checkout.
- Não remover a meta `facebook-domain-verification` do `index.html` (verificação do domínio na Meta).
- Rastreio: Pixel da Meta oficial (1597184742455488) no `<head>` do index.html, com PageView, ViewContent e InitiateCheckout (clique no botão de compra). A compra (Purchase) é registrada pela Greenn, com o mesmo pixel configurado no produto. Não colar outro código do pixel na página (duplica os eventos). A Deu ROI foi removida em dez/2026.
  e é ela que carrega o pixel da Meta. Não colar outro código do pixel na página (duplica os eventos).
