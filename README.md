# PhishScope

Analyzer URL phishing **rule-based**, jalan 100% di browser (tanpa backend, tanpa request ke URL target). Fokus brand Indonesia: BCA, BRI, BNI, Mandiri, Shopee, Tokopedia, Gojek, DANA, JNE, J&T, BPJS, dll.

## Cara pakai
Buka `index.html`, tempel satu URL per baris (maks 200), klik **Analisis**. Hasil bisa diekspor ke JSON/CSV (URL otomatis di-defang).

## Yang dideteksi
- Typosquatting (Levenshtein) dan homoglyph (`paypa1`, `rn`→`m`, Cyrillic)
- Punycode/IDN + campuran aksara (homograph attack)
- Brand di subdomain/path pada domain non-resmi
- Kredensial `@`, IP (termasuk yang disamarkan), port aneh
- TLD berisiko, subdomain berlapis, hosting gratis, URL shortener
- Kata jebakan (login, verifikasi, klaim, undian, OTP, resi)
- Unduhan `.apk`/executable, ekstensi ganda, redirect param, percent-encoding aneh
- Skor 0-100 + penjelasan tiap temuan

## Batasan (jujur)
Heuristik, bukan vonis. Tidak cek umur domain, redirect chain, reputasi, atau isi halaman (browser kena CORS). Daftar domain resmi ada di konstanta `BRANDS`, tambah sendiri lewat PR.

## Roadmap
- Backend Python kecil: WHOIS/umur domain, redirect chain, cek sertifikat
- Unit test untuk fungsi `analyze()`
- Ekstensi browser

## Disclaimer
Untuk penggunaan defensif dan edukasi. Jangan dipakai untuk membuat atau menyempurnakan phishing.
