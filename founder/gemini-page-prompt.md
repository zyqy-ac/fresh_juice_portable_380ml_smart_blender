# Prompt Gemini — perbaiki landing page Fresh Juice 380 (final)

Upload `fresh_juice_portable_380ml_smart_blender.html` dari Download, lalu tempel prompt ini.

---

Kamu editor frontend. File yang kamu terima adalah landing page produk "FRESH JUICE — Portable 380ML Smart Blender": satu file HTML self-contained, semua gambar base64, pakai Tailwind CDN + three.js + lucide CDN.

Jangan ubah desain, warna, font, layout, atau animasi. Perbaiki 7 hal ini saja:

1. Hapus semua teks internal dropship: kalimat "Contoh tampilan checkout produk dropshipping…", "harga referensi grosir dari listing supplier: US$12.60–$13.69/set (20+ set)", dan kode promo FRESH10. Ganti dengan copy jualan jujur berbahasa Inggris: garansi, ongkir, waktu kirim.

2. Jalur order ke Shopify (bukan WhatsApp): buat fungsi JS `shopifyUrl(variantId, qty)` yang mengembalikan `https://TOKO.myshopify.com/cart/${variantId}:${qty}`. Semua tombol Beli / checkout di cart memanggil fungsi itu. Pakai placeholder `TOKO` dan `VARIANT_ID` dengan komentar HTML `<!-- ganti TOKO dan VARIANT_ID -->`. Petakan varian: 3 warna × bundle (single/duo/trio) ke placeholder `VARIANT_ID_<WARNA>_<BUNDLE>`. Cart lokal boleh tetap untuk ringkasan, tapi tombol checkout harus membuka URL Shopify.

3. Bahasa Inggris + USD untuk seluruh halaman: Rp299.000 → $39.00; Rp429.000 → $59.00 (harga coret); free shipping Rp500.000 → ganti "$75+ free shipping" atau hapus. Label konsisten Inggris: TAS → CART, KAPASITAS → CAPACITY, AKSI → lihat/shop, dst.

4. Head/SEO: tambah `<meta name="description">` ≤155 karakter (English, sebut $39 dan fitur), tag Open Graph + Twitter card (title, description, url), `<link rel="canonical" href="https://juzxcozy.netlify.app/">`, dan satu `<h1>` di hero: "Fresh Juice Anywhere — 380ml Portable Blender". CTA primer "Buy Now — $39" harus terlihat di layar pertama (fold) tanpa scroll.

5. Blok kejujuran teknis (wajib, boleh sebagai FAQ singkat): "Designed for protein shakes, matcha and soft fruit — not for crushing large ice cubes."; "Motor base: wipe clean only, do not submerge."; "Ships in 12–20 business days." Jangan ada klaim ice crusher, dishwasher safe, atau 15–20 blends per charge.

6. Visual: shape pink di hero jangan menutupi navbar; teks "JUICE" outline jangan terpotong di mobile/tablet.

7. Perf: `loading="lazy"` untuk semua `<img>` non-hero, alt deskriptif bahasa Inggris, konversi gambar base64 ke WebP jika memungkinkan, dan lazy-load three.js di bawah fold.

Batasan: hasil tetap SATU file HTML self-contained, semua gambar base64, tidak ada file eksternal baru selain CDN yang sudah ada. Jangan hapus fitur 3D studio, slider explode, pilihan warna, bundle, cart. Harga konsisten: $39.00 (coret $59.00).

Output: kirim ulang SELURUH file HTML lengkap (bukan potongan, tanpa penjelasan), lalu daftar singkat 7 poin apa yang kamu ubah.
