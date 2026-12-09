# FSM Simulator (Clone)

Simulator visual langkah demi langkah untuk **DFA, NFA, dan ε-NFA** — tugas project Teori Bahasa dan Otomata.
Referensi: https://ivanzuzak.info/noam/webapps/fsm_simulator/

Dibuat dengan HTML + CSS + JavaScript murni (tanpa library, tanpa build step). Seluruh aplikasi ada di satu file: `index.html`.

## Fitur

1. **Panel input definisi mesin** (teks formal): himpunan state, state awal, state akhir, alfabet, dan transisi.
2. **Diagram interaktif (SVG)**: state = lingkaran, state akhir = lingkaran ganda, state awal = panah masuk, transisi = panah berlabel (label digabung bila satu pasangan state punya beberapa simbol). Node bisa di-*drag*.
3. **Simulator string**: Start / Reset, Step Forward, Step Backward, Run All.
   State aktif disorot (kuning saat berjalan, hijau jika **ACCEPTED**, merah jika **REJECTED**), transisi yang baru dilalui disorot oranye, plus pita string dan log tiap langkah.
4. Mendukung nondeterminisme (himpunan state aktif) dan transisi ε (ε-closure). Jenis mesin (DFA / DFA parsial / NFA / ε-NFA) terdeteksi otomatis.

## Format input

```
Q  : q0, q1, q2
q0 : q0
F  : q2
Σ  : a, b

q0, a -> q1          # satu tujuan
q0, a -> q0, q1      # NFA: beberapa tujuan
q1, ε -> q2          # transisi epsilon (juga: eps / epsilon / lambda)
```

## Menjalankan lokal

Buka `index.html` di browser, atau:

```bash
python3 -m http.server 8000   # lalu buka http://localhost:8000
```

## Deploy

**GitHub Pages**
1. Buat repo baru, push `index.html` dan `README.md`.
2. Settings → Pages → Source: *Deploy from a branch* → branch `main`, folder `/ (root)` → Save.
3. Situs aktif di `https://<username>.github.io/<nama-repo>/`.

**Netlify**: drag-and-drop folder proyek ke https://app.netlify.com/drop, atau hubungkan repo GitHub (build command kosong, publish directory `.`).

**Vercel**: Import repo GitHub di https://vercel.com/new, Framework Preset *Other*, tanpa build command.
