# Website portfolio Mohamad Fahmi

Website statik (HTML + CSS), tiada build. Fail utama:

- `index.html`: semua kandungan
- `style.css`: reka bentuk
- `favicon.svg`: ikon tab

Lihat secara lokal: buka `index.html` terus dalam browser.

## Deploy ke Cloudflare Pages (sekali sahaja)

1. Log masuk dashboard Cloudflare, kemudian pergi ke **Workers & Pages → Create → Pages → Connect to Git**.
2. Sambungkan akaun GitHub dan pilih repo `mfahminoh/website`.
3. Tetapan build:
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: *(kosongkan)*
   - Build output directory: `/`
4. Klik **Save and Deploy**. Website akan keluar di `<nama-projek>.pages.dev`.

Selepas ini, setiap push ke `main` akan deploy secara automatik.

## Sambung domain sendiri

1. Kalau domain belum ada dalam Cloudflare: **Add a domain**, kemudian tukar nameserver di tempat anda beli domain ke dua nameserver yang Cloudflare beri. Biasanya siap dalam beberapa minit, kadang-kadang sampai 24 jam.
2. Dalam projek Pages: **Custom domains → Set up a custom domain**, masukkan `domainanda.com`, dan ulang untuk `www.domainanda.com`.
3. Cloudflare akan cipta rekod DNS dan sijil HTTPS secara automatik.
