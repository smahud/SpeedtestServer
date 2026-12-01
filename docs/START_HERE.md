# START_HERE — Pintu masuk kontinuitas agent (repo SpeedtestServer)

**Repositori:** `smahud/SpeedtestServer`, branch `master`.
**Dibuat:** 2 Desember 2026.
**Wajib dibaca oleh:** setiap sesi agent baru — eksekusi, audit, maupun review — sebelum bekerja, tanpa memerlukan memori chat sebelumnya. Operator dan auditor memakai dokumen ini untuk mengetahui progres, aturan, dan batasan proyek tanpa membaca seluruh riwayat percakapan.
**Tidak ada credential di dokumen ini** (invariant §3.9 master prompt v2). Nilai rahasia tidak pernah dicatat ke repo; yang boleh dicatat hanya pengenal non-rahasia (lihat §5).

---

## 1. Urutan baca

Baca dokumen lengkap, bukan ringkasannya. Bila konteks terbatas, pecah menjadi beberapa jendela bacaan — jangan melewatkan dokumen bertanda [WAJIB].

| # | Dokumen | Isi kunci |
|---|---|---|
| 1 | [WAJIB] `docs/SWARM_NODE_MODEL.md` | **Status infrastruktur terkini** (1 Des): VPS1 terdaftar resmi Ookla (Server ID 75239, VERIFIED-AUTO), VPS2 STC Functional, VPS0 H-Node; kasta node (F-Node/STC-Node/H-Node/E-Node), peran Controller/Agent/Guest, tangga promosi, checklist host resmi, pemetaan VPS + endpoint MCP uaeg. |
| 2 | [WAJIB] `docs/MASTER_PROMPT_SPEEDTEST_HYBRID_v2.md` | **Aturan kerja**: invariant & larangan keras §3 (13 poin — masih berlaku), label status §4, fase & gate §5, workflow git §6, titik STOP §11, format laporan akhir §10. Catatan: §2 "fakta awal" adalah snapshot 24 Nov — verifikasi ulang sebelum dipakai; sebagian sudah terlampaui (mis. `NoServersException` sudah tertutup oleh registrasi resmi, lihat `docs/HOST_TESTER_RUNBOOK.md` §5–6). |
| 3 | [WAJIB] `CONTRACT.md` | Kontrak produk: larangan relay (worker hanya membawa payload yang mengalir langsung client↔edge), port authority (`OoklaServer.properties` satu-satunya sumber port; 8080 wajib), label jujur, peta reverse-engineering. |
| 4 | `docs/HYBRID_STATUS.md` | Log sesi 1–10 (23–26 Nov): gap analysis G-1..G-12, status per kriteria A1–C2, temuan T-1..T-12, sisa pekerjaan operator. |
| 5 | `docs/AUDIT_2026-11-27.md` | Audit super-deep terakhir: temuan F-01..F-14, sysctl TCP tuning 16 MiB, rotasi key uaeg usang, kanal cadangan CF-front `gw.lumajangnetworks.my.id`, risiko perpanjangan sertifikat wildcard Let's Encrypt (kedaluwarsa 8 Januari 2027; rekomendasi DNS-01), NAT provider (semua inbound tampak sebagai ::ffff:45.126.249.249 sehingga limit per-IP bersifat agregat). |
| 6 | `docs/DIRECT_EDGE_LANE_2026-11-27.md` + `docs/CLI_BRIDGE_REPORT_2026-11-27.md` | Arsitektur lane terbaru: speedtest-bridge :8080 (TCP+UDP+TLS mux), direct edge lane (XHR web client → 307 → worker; payload langsung client↔edge), bukti produksi. |
| 7 | `docs/OFFICIAL_CLI_MOCK_CAMPAIGN_2026-11-24.md`, `docs/OFFICIAL_CLI_TESTING_GUIDE.md`, `docs/SPEEDTEST_FRONT_TEST_REPORT_2026-11-24.md` | Metode uji CLI resmi (mock `/etc/hosts` via namespace terisolasi), kampanye 9 server id Surabaya (18 run exit 0), batasan protokol (payload binary CLI resmi tidak bisa lewat Worker — desain protokol, bukan kegagalan). |
| 8 | Runbooks: `docs/HOST_TESTER_RUNBOOK.md`, `docs/HYBRID_DEPLOYMENT_RUNBOOK.md`, `docs/DEPLOY.md`, `docs/INSTALL_BOOTSTRAP.md` (kontrak installer beku), `docs/AUTO_UPDATE.md`, `docs/WORKER_POOL.md`, `docs/CLOUDFLARE_CREDENTIALS.md` (panduan scope credential, tanpa nilai rahasia), `docs/SPEEDTEST_HYBRID_CLOUDFLARE_FREE.md`, `docs/HYBRID_ASSIST_MODE.md` | Operasional: deploy/rollback, updater harian, pool 1..N worker, panduan token Cloudflare. |
| 9 | `README.md` + direktori `validation/` | Produk, quickstart, bukti historis. |

**Repo satu keluarga proyek** (infrastruktur multi-VPS operator):

- `smahud/SpeedtestServerSwarm` — produk swarm Go (control plane kebijakan bertanda tangan + data plane paralel). Pintu masuk agentnya `docs/context/START_HERE.md`; checkpoint `docs/context/CURRENT_STATE.md`; kontrak eksekusi berlaku `docs/context/MASTER_PROMPT_V5_FINAL_PRODUCTION_BETA.md` (verdict: NO-GO untuk beta feature-complete & VPS-2 sampai F26–F29 ditutup dan kit dibangun ulang); milestone cross-repo: `docs/context/OPERATOR_MILESTONE_2026-12-01.md`.
- `smahud/uaeg` — gateway eksekusi root via MCP HTTPS (`docs/ARCHITECTURE.md`, `docs/USAGE.md`): model agent/keys/permission `all`/`restricted`/dashboard guest; audit trail exec_logs/jobs.

## 2. Snapshot status (per 2 Desember 2026 — verifikasi ulang sebelum bertindak)

| Item | Status | Rujukan |
|---|---|---|
| VPS1 (`speedtest.lumajangnetworks.my.id:8080`, 45.126.249.250) | **Server resmi Ookla — AKTIF & TERDAFTAR, Server ID 75239** (VERIFIED-AUTO 1 Des via CLI resmi: discovery sukses, sesi penuh exit 0, result persist native) | SWARM_NODE_MODEL §1.1 |
| VPS2 | **STC Functional** (klasifikasi operator); **BELUM di-deploy** — menunggu penutupan F26–F29 + publikasi beta SpeedtestServerSwarm + gate operator | SWARM_NODE_MODEL S-3; Swarm CURRENT_STATE |
| VPS0 (`speedtest.yapsidarussalam.or.id`) | H-Node aktif (node bantu swarm, tidak diajukan ke Ookla); titik akses controller via uaeg MCP | SWARM_NODE_MODEL §6 |
| Fitur swarm (pilot) | **NOT TESTED** — rencana: VPS0 dulu, lalu VPS2, menguji Server ID 75239 | SWARM_NODE_MODEL §2 |
| A3 host tester resmi | VERIFIED-OPERATOR (24 Nov; 4 run, semua check terlayani sisi server; konfirmasi operator via chat) | HYBRID_STATUS sesi 6–7 |
| Jalur B hybrid (worker pool edge) | DEPLOYED & VERIFIED-AUTO (offload ±1:1200 per run untuk klien transport-HTTP; binary CLI resmi tetap full-VPS by design) | OFFICIAL_CLI_MOCK_CAMPAIGN §3.3/§4 |
| Keputusan operator terbuka | T-9 (redirect layanan-lain port 80), record DNS `speedtest-mock`, perpanjangan wildcard LE, publikasi beta Swarm, deploy VPS2 | HYBRID_STATUS; AUDIT_2026-11-27; Swarm CURRENT_STATE |

## 3. Aturan & batasan yang mengikat (ringkas)

Versi otoritatif: master prompt v2 §3 (13 invariant) + `CONTRACT.md`. Ringkasan yang paling sering relevan:

1. DNS `speedtest.lumajangnetworks.my.id` tetap **DNS-only** → 45.126.249.250; jangan ubah record/zona/pengaturan level zona-akun Cloudflare; jangan pasang proxy/Worker Route pada hostname terdaftar.
2. Port 80/443/8081/8443 = layanan operator lain — jangan disentuh. Port proyek hanya yang berasal dari `OoklaServer.properties` (8080 wajib; 5060) + listener loopback gateway.
3. Jalur A (native) hanya boleh berubah untuk kegagalan host tester yang terbukti, via prosedur isolasi: snapshot → salin hanya file terpakai → cocokkan sha256 → restart unit terkait → gate A2 ulang → rollback bila gagal.
4. Jangan otomasi/bypass CAPTCHA host tester & portal Ookla; submit server resmi (account.ookla.com) = operator, bukan agent.
5. Credential tidak pernah masuk repo/log/output perintah/history shell; jangan `set -x` saat credential ada di environment.
6. Git: tanpa `reset --hard`/`clean`/`push --force`/`stash drop`; push hanya atas perintah eksplisit operator pada sesi berjalan (seluruh push historis tercatat atas perintah eksplisit).
7. Kuota Workers Free 100.000 permintaan/hari **per akun**: jangan habiskan; hentikan uji beban saat mendekati batas.
8. Uji terhadap server resmi (VPS1/ID 75239): jendela pendek & terukur, catat jam mulai/selesai tiap jendela; hindari pola yang berkesan gangguan (server *severely underperform* dapat dihapus Ookla).
9. Pelaporan jujur: bedakan IMPLEMENTED / DEPLOYED / VERIFIED-AUTO / VERIFIED-OPERATOR / NOT TESTED / BLOCKED; hasil lab ≠ hasil edge nyata; hasil clone ≠ verdict Ookla; tidak memfabrikasi bukti, izin, atau waktu.
10. Layanan operator lain tidak tersentuh: rekam PID unit sebelum/sesudah tiap sesi (kriteria A1).

## 4. Disiplin sesi agent baru

- Mulai dari fetch HEAD terkini (repo ini + repo Swarm) dan verifikasi kondisi aktual: layanan VPS via uaeg MCP, Worker edge, status registrasi. Dokumen = arah pemeriksaan, bukan kebenaran sebelum diverifikasi.
- Rekam baseline (PID unit, `ss -ltnup`, firewall, sha256 `dist`) sebelum mengubah apa pun.
- Commit kecil per topik, identitas per-perintah; evidence disimpan sebagai `.jsonl`/`.json`/`.txt` (`.gitignore` root mengabaikan `*.log`); sensor IP pribadi dan token pada evidence.
- **Satu tempat per jenis informasi**: status infrastruktur → `SWARM_NODE_MODEL.md`; log sesi → `HYBRID_STATUS.md`; audit → `AUDIT_<tanggal>.md`; laporan uji → dokumen bertanggal. Rujuk dokumen lama, jangan salin isinya (anti-drift/duplikasi).
- Akhiri sesi dengan memastikan agent berikutnya bisa melanjutkan dari dokumen ini tanpa chat eksternal: perbarui dokumen status yang relevan, lalu commit.

## 5. Lokasi credential (kebalikan dari repo)

| Kredensial | Lokasi sah | Catatan rotasi |
|---|---|---|
| Secret uaeg per VPS (`uaeg_…`, header Bearer) | operator + sesi agent aktif | `sudo uaeg keys rotate <KEY_ID>` / `sudo uaeg generate` di VPS terkait |
| API Token / Global API Key Cloudflare | `.env` VPS (chmod 600) + operator | panduan scope: `docs/CLOUDFLARE_CREDENTIALS.md` |
| PAT GitHub | operator saja | dipakai hanya untuk push/publish atas perintah eksplisit |
| `HYBRID_SHARED_SECRET` | auto-generate di `.env` VPS | write-only di sisi Cloudflare |
| Private key penandatanganan release (repo Swarm) | kit offline operator | rotasi via ceremony offline sebelum produksi-final |

Pengenal **non-rahasia** yang boleh dicatat: nama agent uaeg + key ID (`k-…`) + endpoint MCP per VPS (tabel SWARM_NODE_MODEL §6); Account ID Cloudflare (`docs/CLOUDFLARE_CREDENTIALS.md` §4); Server ID Ookla **75239**; fingerprint kunci publik release. Nilai secret/key/token tidak pernah dicatat — bila ditemukan di repo, laporkan ke operator dan jangan menyalinnya ke mana pun.

## 6. Timeline proyek (ringkas)

| Tanggal | Peristiwa kunci | Bukti utama |
|---|---|---|
| 23–24 Nov | Deploy wildcard + observability; hybrid Worker di edge nyata; kampanye CLI resmi 9 server id Surabaya (18 run exit 0); host tester resmi 4× → A3 VERIFIED-OPERATOR; repo terbit di GitHub | HYBRID_STATUS sesi 1–7; OFFICIAL_CLI_MOCK_CAMPAIGN_2026-11-24 |
| 25–26 Nov | Hardening produksi (crash-guard, backpressure, rate-limit); worker pool 1..100 pintar; `.env` full-stack + `install.sh` satu perintah (v1.4 share-interleave: VPS full-speed paralel edge) | WORKER_POOL.md; HYBRID_STATUS sesi 8–10; CLOUDFLARE_CREDENTIALS.md |
| 27 Nov | Port authority + installer beku (v1.6); speedtest-bridge produksi; direct edge lane (v1.7) — payload web client langsung client↔edge via 307; audit super-deep F-01..F-14 + sysctl tuning 16 MiB | INSTALL_BOOTSTRAP.md; DIRECT_EDGE_LANE_2026-11-27.md; AUDIT_2026-11-27.md |
| 30 Nov | (repo Swarm) PR #3/#4 merge; kit beta v1.4.0-beta.1 dibuat + ditandatangani dari `7502568` (audit V5: JANGAN diterbitkan sebagai final — tutup F26–F29 dulu, lalu rebuild dari commit teruji) | SpeedtestServerSwarm docs/context/CURRENT_STATE.md |
| 1 Des | **VPS1 terdaftar resmi Ookla — Server ID 75239** (VERIFIED-AUTO: discovery sukses, sesi penuh exit 0, result persist native); SWARM_NODE_MODEL.md dibuat | SWARM_NODE_MODEL.md §1.1 |
| 2 Des | START_HERE.md ini dibuat (pintu masuk kontinuitas agent) + milestone cross-repo dicatat di repo Swarm | — |

## 7. Membuat master prompt baru — agar tetap kontekstual

Checklist wajib saat operator/agent menyusun master prompt versi berikutnya:

1. **Mulai dari dokumen, bukan ingatan chat**: baca START_HERE ini + SWARM_NODE_MODEL.md + CURRENT_STATE repo Swarm + CONTRACT.md.
2. **Verifikasi basis**: catat HEAD tiap repo + tanggal snapshot; tiap "fakta awal" harus menyebut sumber dan instruksi verifikasi ulang.
3. **Bawa invariant §3 master prompt v2 tanpa melunakkan**; tambah/hapus hanya dengan alasan tertulis di riwayat dokumen.
4. **Rujuk, jangan salin**: master prompt baru cukup menautkan dokumen existing (runbook, audit, spesifikasi) — satu sumber kebenaran per topik.
5. **Sertakan daftar gate/STOP yang masih terbuka** dan pekerjaan operator tertunda (penutupan F26–F29, publikasi beta, deploy VPS2, keputusan T-9, DNS mock).
6. **Pertahankan label status & format laporan akhir** (v2 §4/§10) agar log sesi lintas-generasi agent tetap dapat dibandingkan oleh auditor.
7. **Arsipkan bernomor**: `docs/MASTER_PROMPT_…_v<versi>_<tanggal>.md` + tambahkan baris timeline di §6 dokumen ini.

## 8. Pekerjaan berikutnya (per 2 Des 2026)

1. (agent, repo Swarm) Tutup F26–F29 (bootstrap terverifikasi-tanda-tangan, komparator beta→final, ack/retry maintenance, keamanan endpoint/native health/concurrency) → rebuild kit beta final dari commit teruji.
2. (operator) Publikasikan beta: `cut-release-publish.sh` + PAT (Contents Read & Write); verifikasi URL live (fetch installer/binary/manifest, bandingkan byte, install lab bersih); catat SHA + URL ke traceability.
3. (operator) Deploy VPS2 sesuai `PRODUCTION_BETA_VPS2_EXECUTION.md` §7; buat agent uaeg VPS2 saat deploy; catat identitasnya ke SWARM_NODE_MODEL §6.
4. (agent) Swarm pilot: uji Server ID 75239 dari VPS0 (node minimal) → tambah VPS2; kumpulkan bukti 3-sisi (JSON run CLI resmi, `evidence.jsonl`, counter interface) sesuai SWARM_NODE_MODEL §2.
5. Swarm sukses → lengkapi checklist F-Node untuk VPS2 (SWARM_NODE_MODEL §7) → operator submit ke `account.ookla.com/servers/create`.
6. Keputusan operator terbuka: T-9 (redirect port 80 layanan-lain), record DNS `speedtest-mock` (bila mock domain publik diinginkan), perpanjangan wildcard Let's Encrypt (rekomendasi DNS-01; kedaluwarsa 8 Januari 2027).

## Riwayat dokumen

- 2 Des 2026 — dibuat: pintu masuk kontinuitas agent (eksekusi/audit/review); merangkai status (SWARM_NODE_MODEL), aturan (master prompt v2 §3 + CONTRACT), log sesi (HYBRID_STATUS/AUDIT), lokasi credential (nilai rahasia tidak pernah di repo), timeline, dan checklist agar master prompt baru tetap kontekstual.
