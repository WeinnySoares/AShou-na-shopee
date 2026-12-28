# AShôu! Achadinhos da Giih (Astro + GitHub Pages + Google Sheets)

Landing page em **Astro.js** para publicar achadinhos, promoções e cupons da Shopee, Mercado Livre e Amazon a partir de uma **Planilha do Google** publicada como CSV.

## Como publicar no GitHub Pages
1. Extraia o ZIP e envie os arquivos para o repositório `WeinnySoares/AShou-na-shopee` (branch `main`).
2. Se quiser usar a logo enviada, salve-a em `public/logo-ashou.jpg`.
3. Na planilha do Google, use os cabeçalhos na linha 1:
   `title,store,category,badge,qualityNote,oldPrice,price,image,url`
4. Vá em **Arquivo → Compartilhar → Publicar na Web**, escolha **Valores separados por vírgula (.csv)** e copie o link.
5. Cole o link em `SHEET_CSV_URL` dentro de `src/components/ProductGrid.astro` e faça commit.
6. No GitHub, vá em **Settings → Pages → Source** e selecione **GitHub Actions**.
