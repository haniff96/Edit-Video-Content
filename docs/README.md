# Jawi ⇄ Rumi

Aplikasi web percuma (boleh dipasang di telefon Android) untuk:

- 📷 Ambil gambar buku teks Jawi → tukar ke tulisan Rumi
- ⌨️ Taip / tampal Jawi → Rumi, atau Rumi → Jawi

Semua proses berlaku dalam telefon sendiri (tiada akaun, tiada log masuk, tiada server).
Selepas dibuka sekali, boleh digunakan tanpa internet.

## Bagaimana ia berfungsi
- Bacaan gambar: [Tesseract.js](https://github.com/naptha/tesseract.js) dengan model `script/Arabic` (tessdata_fast).
- Tukaran: kamus ~90,000 perkataan yang dibina daripada set data selari
  [mesolitica/rumi-jawi-instructions](https://huggingface.co/datasets/mesolitica/rumi-jawi-instructions),
  ditambah pembetulan kesilapan OCR (titik huruf ڤ/ف/ق, ڠ/غ, ڬ/ك, چ/ج), pemisahan imbuhan, dan peraturan ejaan untuk perkataan yang tiada dalam kamus.

Hasil tidak 100% tepat — perkataan bergaris merah/jingga perlu disemak.
