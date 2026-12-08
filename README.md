# Математик анализ. II дэвтэр (В. А. Зорич) — Quarto Book

В. А. Зорич — *Математический анализ. Часть II* (9-р хэвлэл, МЦНМО, 2019) сурах бичгийн монгол хэл дээрх Quarto цахим номын эх.

## Хөрвүүлэх

```bash
quarto preview
quarto render --to html
```

## GitHub Pages дээр хэвлэх

`.github/workflows/publish.yml` нь `main` branch рүү push хийх бүрд Quarto номыг HTML хэлбэрээр хөрвүүлж GitHub Pages дээр автоматаар нийтэлнэ. GitHub repository-ийн **Settings → Pages → Build and deployment → Source** хэсгийг **GitHub Actions** болгон тохируулна уу.
