# Nota HPP

Kalkulator **Harga Pokok Produksi (HPP)** untuk usaha masakan — warung, katering, frozen food. Mobile-first, satu file, tanpa backend.

## Cara pakai

1. Tulis resep & hasil porsi per sekali masak
2. Catat tiap bahan: harga belanja, isi per beli (mis. 1000 gram), dan takaran yang dipakai
3. Tambah biaya lain (gas, kemasan, upah) — bisa per masak atau per porsi
4. Nota HPP keisi otomatis, plus saran harga jual berdasarkan target food cost
5. Simpan resep — data tersimpan di localStorage browser (draft juga auto-simpan)
6. **Backup**: "Ekspor (.json)" menyimpan semua resep ke satu file; "Impor dari file" mengembalikannya — cara pindah HP tanpa kehilangan data
7. **Bagikan / Cetak** — ringkasan HPP bisa dikirim via WhatsApp/share atau dicetak jadi nota kertas
8. **PWA**: di HP buka menu browser → "Tambahkan ke layar utama"; jalan seperti app dan tetap bisa dibuka saat offline

## Metode

- **Bahan**: harga belanja aktual × takaran (per sekali masak, otomatis dibagi porsi)
- **Minyak dipakai ulang**: klik "↻ dipakai ulang" — isi takaran di wajan ÷ berapa kali pakai sebelum ganti
- **Gas / air / tagihan bulanan**: mode "beli ÷ pakai" (harga ÷ tahan berapa masak)
- **Listrik**: mode "listrik" — daya (W) × lama masak (jam) ÷ 1000 × tarif/kWh (default Rp 1.445)
- **Kemasan / upah**: mode "per porsi"

## Contoh angka

Resep contoh "Risoles Mayo" (20 porsi): bahan Rp 84.300 (termasuk minyak wajan 2 L dipakai 2× = Rp 19.000/masak) + gas Rp 21.000 habis 12 masak (= Rp 1.750/masak) + kemasan Rp 1.000/porsi → HPP **±Rp 5.303/porsi**, harga jual di food cost 35% → **Rp 15.500** (pembulatan Rp 500), laba ±Rp 10.198/porsi.

Contoh kedua "Es Pisang Ijo" (20 porsi): pisang per sisir, santan sachetan, SKM per kaleng, sirup, es batu — bahan Rp 88.940 + gas Rp 1.750/masak + kemasan Rp 1.500/porsi → HPP **±Rp 6.035/porsi**, food cost target 40% → jual **Rp 15.500**, laba ±Rp 9.466/porsi.

## Jalan lokal

```sh
python3 -m http.server 8080
# buka http://localhost:8080
```

Atau buka `index.html` langsung — semua logika ada di satu file.

## Deploy

Statis murni — tinggal serve `index.html` (Dokploy static / nginx / GitHub Pages).
