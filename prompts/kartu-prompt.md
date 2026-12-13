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

**Langkah 1 — pilih persona**

| Persona | Pertanyaan besarnya |
|---|---|
| **Owner** | Cabang & bulan mana yang paling menguntungkan? Margin aman? |
| **Marketing** | Produk apa yang naik/turun? Produk baru laku? Promo apa yang masuk akal? |
| **Operasional** | Jam & hari apa paling ramai? Cabang mana paling sibuk? |

**Langkah 2 — buat dashboard (1 prompt)**
```
Pakai skill dashboard-builder. Buat dashboard untuk persona [Owner/Marketing/Operasional]:
3 KPI card, 2 grafik, 1 tabel, 1 filter. Simpan di folder dashboard/.
```
Buka file `dashboard/dashboard-[persona].html` dengan double-click.

**Langkah 3 — iterasi (pilih 1–2)**
```
Ganti grafik kedua menjadi [pendapatan per kategori / transaksi per jam / ...].
```
```
Tambahkan filter [bulan / kategori / kanal] dan 1 KPI [produk terlaris / jam tersibuk / ...].
```

**Jalur cadangan**

| Kondisi | Lakukan |
|---|---|
| Antigravity error 403 / kuota habis / usia < 18 | **Claude web**: unggah `skills-zip/dashboard-builder.zip` (Settings → Capabilities → Skills), lalu di chat baru unggah `checkpoints/clean_data.csv` dan kirim prompt di bawah |
| Tidak ada AI sama sekali | Buka `dashboard/contoh-owner.html` di text editor, ubah blok `CONFIG` sendiri (daftar pilihan ada di `.agents/skills/dashboard-builder/SKILL.md`) |

Prompt Claude web:
```
Pakai skill dashboard-builder dengan file clean_data.csv yang saya unggah. Buat dashboard
untuk persona [Owner/Marketing/Operasional]: 3 KPI card, 2 grafik, 1 tabel, 1 filter.
Jadikan 1 file HTML mandiri yang bisa saya unduh.
```

---

## Sesi 7 — Insight & Storytelling

```
Dari dashboard/dashboard-[persona].html, buat draf cerita untuk [persona] dengan pola
What → So What → Now What (maks. 2 kalimat per bagian). Validasi setiap angka dengan
skill kpi-validator, lalu isi bagian "cerita" di CONFIG dashboard.
```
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
