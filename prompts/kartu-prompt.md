# Kartu Prompt — Vibe Analytics

Salin–tempel prompt di bawah ke agent (Antigravity `agy`, Claude Code, Copilot) yang dijalankan **di folder repo ini**. Ganti bagian `[dalam kurung]`.

> 💡 Hemat kuota: peserta cukup memakai agent di **Sesi 6** (2–4 prompt). Sesi 3–5 = menonton demo speaker.

---

## Sesi 3–5 — Demo speaker

Cukup menonton. Prompt yang dipakai speaker ditampilkan di layar.

---

## Sesi 6 — Hands-on Dashboard (PESERTA)

**Langkah 0 — matikan setelan training dulu (1 menit)**

| Tool | Di mana |
|---|---|
| Antigravity | Settings → matikan **Telemetry** |
| Claude | Settings → Privacy → matikan **Help improve Claude** |
| Copilot | github.com → Settings → Copilot → **Privacy** |

**Langkah 1: baca studi kasus, pilih persona**

Buka [`studi-kasus.pdf`](../studi-kasus.pdf) di root repo (situasi, profil Kopi Kawi, data, definisi KPI, dan tugas untuk rapat). Pilih 1 persona: **Owner**, **Marketing**, atau **Operasional**.

**Langkah 2: isi formulir, buat dashboard (1 prompt)**

Isi dulu 3 bagian `[dalam kurung]`, baru kirim. Contoh pertanyaan bisnis dan keputusan ada di tabel persona `studi-kasus.pdf`; boleh pakai kata-katamu sendiri.
```
Pakai skill dashboard-builder.
Persona: [Owner / Marketing / Operasional]
Pertanyaan bisnis yang ingin dijawab dashboard ini: [...]
Keputusan yang akan saya usulkan di rapat: [...]
Buat dashboard yang membantu menjawab pertanyaan itu: 3 KPI card, 2 grafik, 1 tabel,
1 filter. Simpan di folder dashboard/ dan jelaskan singkat kenapa memilih isi tersebut.
```
Contoh isian (Marketing): *Pertanyaan bisnis:* produk apa yang penjualannya naik beberapa bulan terakhir? *Keputusan:* produk mana yang dipromosikan di awal 2027.

Buka file `dashboard/dashboard-[persona].html` dengan double-click.

**Langkah 3: iterasi ke arah pertanyaanmu (pilih 1–2)**
```
Dashboard ini belum menjawab "[pertanyaanmu]". Ubah 1 grafik atau tabel supaya
pertanyaan itu terjawab lebih jelas.
```
```
Tambahkan filter [bulan / cabang / kategori / kanal] supaya saya bisa membandingkan
[apa yang ingin dibandingkan].
```

**Opsional: ganti gaya tampilan** (setelah pertanyaanmu terjawab dan kuota masih ada)
```
Ubah tampilan dashboard/dashboard-[persona].html: [mis. tema terang, aksen biru, minimalis].
Saya mengizinkan perubahan di luar CONFIG, tapi hanya CSS dan warna grafik.
Jangan ubah data, rumus, atau mesin hitungnya.
```
Setelah itu, pastikan angka di KPI card masih sama seperti sebelumnya.

**Jalur cadangan**

| Kondisi | Lakukan |
|---|---|
| Antigravity error 403 / kuota habis / usia < 18 | **Claude web**: unggah `skills-zip/dashboard-builder.zip` (Settings → Capabilities → Skills), lalu di chat baru unggah `checkpoints/clean_data.csv` dan kirim prompt di bawah |
| Tidak ada AI sama sekali | Buka `dashboard/contoh-owner.html` di text editor, ubah blok `CONFIG` sendiri (daftar pilihan ada di `.agents/skills/dashboard-builder/SKILL.md`) |

Prompt Claude web:
```
Pakai skill dashboard-builder dengan file clean_data.csv yang saya unggah.
Persona: [Owner / Marketing / Operasional]
Pertanyaan bisnis yang ingin dijawab dashboard ini: [...]
Keputusan yang akan saya usulkan di rapat: [...]
Buat dashboard yang membantu menjawab pertanyaan itu: 3 KPI card, 2 grafik, 1 tabel,
1 filter. Jadikan 1 file HTML mandiri yang bisa saya unduh.
```

---

## Sesi 7 — Insight & Storytelling

```
Dari dashboard/dashboard-[persona].html, buat draf cerita untuk [persona] dengan pola
What → So What → Now What (maks. 2 kalimat per bagian). Validasi setiap angka dengan
skill kpi-validator, lalu isi bagian "cerita" di CONFIG dashboard.
Di jawabanmu, tandai setiap kalimat sebagai FAKTA (ada di data) atau DUGAAN (tidak ada
di data). Jangan tulis labelnya di dashboard.
```
- **FAKTA**: cek angkanya memang ada di dashboard.
- **DUGAAN**: ubah kalimatnya supaya tidak terdengar pasti, mis. "pelanggan pergi karena antre" menjadi "perlu dicek apakah ada antrean".

Tugasmu: cek apakah klaimnya benar-benar didukung angka. AI membuat draf, **kamu yang bertanggung jawab**.

---

## Bonus (peserta mahir) — buat Skill sendiri

```
Bantu saya membuat Skill baru di .agents/skills/[nama-skill]/SKILL.md untuk
[tugas berulang, mis. "laporan mingguan per cabang dalam format WhatsApp"].
Frontmatter: name dan description (kapan skill dipakai). Isi: langkah-langkah,
definisi yang wajib dipakai, dan contoh output. Lalu uji dengan 1 prompt.
```
Di Antigravity: `/skills reload` lalu `/skills` untuk memastikan Skill terbaca.
