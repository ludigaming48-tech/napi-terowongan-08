# 08_napi_terowongan — "Narapidana yang Menggali Terowongan ke Bank"

Animated short (YouTube Shorts / TikTok / Reels), 9:16, 1080×1920 @30 fps, bahasa Indonesia.
Dibangun dengan `animated-shorts-kit` v2.3 (Remotion + Three.js, factory spec).

## Cerita (fiksi)

Raka menggali terowongan delapan belas meter dari selnya, tapi bukan menuju
kebebasan. Terowongan itu tembus ke brankas bank di seberang jalan. Wulan, teller
bank, menghitung dua miliar rupiah di brankas itu. Tapi Raka tetap terkunci di
penjara, dan uang itu tak bisa dibelanjakan. Raka merangkak pulang membawa karung
uang, dan Joko hanya menatapnya. "Selamat! Kau napi pertama yang membobol masuk."
Tiap malam, Darma berpatroli di koridor, tapi selalu melewatkan sel dua puluh
empat. Suatu pagi, Darma menggeledah seluruh blok — membalik kasur Raka, dan tidak
ada apa-apa. Bersih! Ternyata, Darma sendiri yang memberi Raka sekop itu. Tiap
pagi, uang itu keluar lewat kotak makan siang para sipir. Setengah untuk mereka,
setengah untuk Raka, saat ia bebas nanti.

- Episode: `08_napi_terowongan` · tema: penjara (dunia BARU ke-4 kit) · gaya: bongkar · look: `mixed`
- Durasi: 57,1 dtk (perkiraan spec) · 117 kata · 2,05 kata/dtk · 10 shot
- Tokoh baru: Raka (napi), Darma (sipir), Wulan (teller bank), Joko (napi)
- Palet: abu-abu penjara + cokelat tanah terowongan + emas brankas
- Angka jangkar: 18 meter · Rp2 miliar · sel 24 · 50 : 50
- Fiksi: adaptasi fiksi dari acuan #22 Ricks Clips "The Prisoner Who Tunneled Into a Bank" — bukan klaim kejadian nyata.

## Status

- `factory.py lint` — **OK, 0 FAIL, 0 warning**
- `factory.py build` — **OK**
- `factory.py check` (gates logika + framing) — **PASS, hard=0, waived=0, warnings=0**
- Stills DRAFT 540p ditinjau lokal (19 file, lihat `code/out/` — tidak ikut di-push)
- **Voice: ADA (varian D).** Speed 102, 57,42 dtk, −14,05 LUFS / TP −1,50 / LRA 1,90.
  Timeline nyata dari Whisper (117 kata, `words.json` disejajarkan ke naskah).
  `factory/episodes/08_napi_terowongan/voice.wav` + `words.json` sudah di repo;
  render GH kini dengan narasi.

## Render di GitHub Actions (satu-satunya jalur render)

1. Buka tab **Actions** → workflow **"Render 08_napi_terowongan"** → **Run workflow**.
2. Pilih `look`: `lite` (default), `full`, atau `both`.
3. MP4 1080×1920 (CRF 16, yuv420p) + contact sheet diunduh dari **Artifacts**.

JANGAN trigger render sebelum kata "gas" dari L. Workflow hanya jalan via
`workflow_dispatch` — tidak ada trigger otomatis dari push.

## Lokal (opsional, untuk cek saja)

```bash
npm install
python3 factory/factory.py lint 08_napi_terowongan
python3 factory/factory.py build 08_napi_terowongan
python3 factory/factory.py check 08_napi_terowongan   # harus PASS sebelum render
```

Satu spec JSON adalah satu-satunya yang diedit: `factory/episodes/08_napi_terowongan.json`.
Folder `src/videos/08_napi_terowongan/` adalah hasil kompilasi — jangan edit langsung.
Detail audit 19 dimensi + poin tambahan 20–25: `src/videos/08_napi_terowongan/BRIEF.md`.
Lembar shot per gambar: `src/videos/08_napi_terowongan/VISUALISASI.md`.
