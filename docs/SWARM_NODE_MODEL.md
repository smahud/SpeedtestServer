# SWARM_NODE_MODEL — Kasta node swarm, peran kontrol, dan status infrastruktur

**Dibuat:** 1 Desember 2026. Sumber: operator (sesi chat) + docs resmi Ookla + docs repo terkait.
**Tujuan:** referensi permanen agar hal-hal berikut tidak perlu dijelaskan ulang oleh operator ke agent berikutnya: (1) status infrastruktur terbaru, (2) klasifikasi jenis node swarm (kasta), (3) peran Controller/Agent/Guest, (4) tangga promosi node. Agent baru membaca dokumen ini sebelum bekerja pada fitur swarm.
**Label status** mengikuti master prompt §4: `IMPLEMENTED / DEPLOYED / VERIFIED-AUTO / VERIFIED-OPERATOR / NOT TESTED / BLOCKED`.
**Tidak ada credential di dokumen ini** (invariant §3.9 master prompt): secret uaeg, key/token Cloudflare, dan PAT tidak pernah dicatat ke repo, log, atau output perintah. Node dikenali dari nama agent + endpoint MCP masing-masing.

---

## 1. Status penting tercatat (1 Desember 2026 — sumber: operator + verifikasi)

| # | Fakta | Label |
|---|---|---|
| S-1 | **VPS1 AKTIF dan TERDAFTAR sebagai server resmi Ookla.** Host terdaftar `speedtest.lumajangnetworks.my.id:8080` (45.126.249.250), **Server ID 75239**, sponsor `LUMAJANG NETWORKS`, lokasi `Lumajang`, negara `Indonesia`. Ini menutup butir terbuka di `HOST_TESTER_RUNBOOK.md` §6 (per 23–24 Nov, discovery CLI masih `NoServersException`). | **VERIFIED-AUTO** (bukti §1.1; awalnya info operator) |
| S-2 | **Fitur swarm boleh mulai diuji bila dibutuhkan.** Pilot yang direncanakan operator: uji **ID server VPS1 (75239)** memakai **swarm node minimal VPS0 dan/atau VPS2** (VPS2 menyusul setelah deploy beta). | **NOT TESTED** (fitur swarm belum diimplementasi) |
| S-3 | **VPS2 state saat ini: STC Functional.** Jalur promosi VPS2: jika swarm berhasil → berpotensi naik menjadi **Functional (F-Node)** → diajukan dan diterima sebagai **server resmi Ookla**. Peran keseluruhan VPS2: beta tester sebelum produksi massal. | info operator |

### 1.1 Bukti registrasi (VERIFIED-AUTO, 1 Des 2026)

Run verifikasi dari sandbox agent (CLI resmi Ookla 1.2.0.84; egress eksternal terlihat sebagai `45.126.249.249` karena NAT — konsisten catatan HOST_TESTER_RUNBOOK §2):

```
./speedtest -o speedtest.lumajangnetworks.my.id --accept-license --accept-gdpr -f json
```

Hasil (timestamp `2026-12-01T16:46:26Z` / 23:46 WIB):

- Discovery `-o/--host` **sukses** — sebelumnya (23–24 Nov) `NoServersException`; kini server ditemukan di daftar resmi: `id 75239`, host `speedtest.lumajangnetworks.my.id:8080`, name `LUMAJANG NETWORKS`, location `Lumajang`, country `Indonesia`, ip `45.126.249.250`.
- Sesi penuh selesai exit 0: ping **60,24 ms**; download **57.172.416 B/s (±457 Mbps**, 516,3 MB dalam 9,7 s); upload **14.661.192 B/s (±117 Mbps**, 181,7 MB dalam 12,5 s); packetLoss **0,39%** (jalur HK→ID).
- Result dipublikasikan native oleh CLI (tes **normal** terhadap server terdaftar — seleksi dari daftar resmi, tanpa redirect `/etc/hosts`): `persisted:true` — <https://www.speedtest.net/result/c/639909e1-a12d-42d5-83a2-afdabfe03cff>
- Konsekuensi praktis: pilot swarm tinggal memakai `--server-id 75239` atau `-o speedtest.lumajangnetworks.my.id` dari swarm node.

---

## 2. Konsep swarm

**Swarm** = sekumpulan **swarm node** yang bekerja paralel di bawah satu **Controller** — terikat lewat **agent uaeg** di masing-masing node — untuk mencapai **target bandwidth pengujian** terhadap satu **ID server target**.

**Kebutuhan:**

- Kapasitas uji satu node tunggal biasanya lebih kecil daripada kapasitas server yang diuji (uplink node uji ±100–600 Mbps vs target ≥1 Gbps — minimum resmi Ookla; target agregat proyek ≥2 Gbps).
- Swarm menjumlahkan bandwidth uji beberapa node secara paralel, sehingga server target benar-benar teruji pada kapasitas penuhnya, dan node kandidat (STC) terbukti bermutu **sebelum** diajukan ke Ookla.
- Ini perluasan metode kampanye 24 Nov (`OFFICIAL_CLI_MOCK_CAMPAIGN_2026-11-24.md`): dulu 9 ID server diuji dari satu mesin klien; swarm = beberapa node, paralel, terkoordinasi.

**Cara kerja (saat fitur diuji nanti):**

1. Controller menyusun kampanye: ID server target (VPS1 = **75239**), daftar swarm node, jatah bandwidth per node, jadwal dan durasi.
2. Tiap swarm node menjalankan **CLI resmi Ookla** (binary ada di repo, `speedtest-cli_official/`) terhadap ID server target — via `--server-id 75239` atau `-o speedtest.lumajangnetworks.my.id` (keduanya terverifikasi bekerja, §1.1); metode redirect `/etc/hosts` (`OFFICIAL_CLI_TESTING_GUIDE.md`) tetap tersedia untuk pengarahan khusus.
3. Bukti dikumpulkan Controller: JSON hasil per run, evidence sisi server (`/var/lib/speedtestserver/evidence.jsonl`), counter interface VPS target.
4. Pengiriman hasil ke `results.speedtest.net` **diblokir** di mesin uji untuk tes paksa/redirect (invariant §3.8 master prompt); tes normal terhadap server terdaftar boleh berjurur native.
5. Controller menilai capaian (target bandwidth tercapai? `exit 0`, `packetLoss 0`?) lalu merekomendasikan promosi kasta (§4) atau perbaikan.

```
                    ┌────────────────────────────────────┐
                    │  CONTROLLER (sesi agent AI /        │
                    │  "agent UAEG" di laporan proyek)    │
                    │  rencana · jadwal · bukti · promosi │
                    └───────┬──────────────┬─────────────┘
                            │ MCP :3902    │ MCP :3902   (Bearer per node)
                    ┌───────▼─────┐  ┌─────▼───────────┐
                    │ AGENT uaeg  │  │ AGENT uaeg      │   (tangan eksekusi di tiap VPS)
                    │ VPS0        │  │ VPS2 (beta)     │
                    │ H-Node      │  │ STC-Node        │
                    └──────┬──────┘  └──────┬───────────┘
                           │  bandwidth uji paralel (CLI resmi)
                           └────────┬───────┘
                    ┌───────────────▼─────────────────────┐
                    │  TARGET: ID server F-Node resmi     │
                    │  speedtest.lumajangnetworks.my.id   │
                    │  :8080 = VPS1 (45.126.249.250)     │
                    │  Server ID 75239                   │
                    └─────────────────────────────────────┘
```

**Etika & batas uji terhadap server resmi:** uji swarm ke ID server yang sudah terdaftar resmi (VPS1) dilakukan dalam jendela pendek, dengan durasi/bandwidth terukur — server resmi diawasi health-monitoring Ookla dan server yang tampak *severely underperform* terhadap rata-rata regional dapat dihapus dari Speedtest.net (Acceptance Policy, §7). Hindari pola uji yang berkesan gangguan; catat jam mulai/selesai tiap jendela uji.

---

## 3. Kasta node swarm (klasifikasi)

Klasifikasi ditetapkan dari (a) docs resmi Ookla — persyaratan host di jaringan Speedtest (§7), dan (b) kebutuhan proyek ini (Jalur A native + Jalur B hybrid, verifikasi kapasitas). Urutan kasta dari tertinggi ke terendah:

| Kasta | Jenis node | Fungsi | Diajukan ke Ookla? | Contoh saat ini |
|---|---|---|---|---|
| **Tertinggi** | **F-Node (Functional Node)** | Node server speedtest yang fungsional **penuh** dan memenuhi seluruh persyaratan host resmi (Acceptance Policy §7): port 8080+5060 TCP/UDP tanpa shaping, kapasitas ≥1 Gbps, HTTPS/TLS valid, hostname FQDN + sponsor/organisasi + website, geoIP kota cocok, NTP, IPv4+IPv6. Punya identitas host publik dan (setelah diterima) **Server ID resmi**. | **YA** — tujuan akhir: terdaftar & aktif sebagai server resmi Ookla | **VPS1** — sudah terdaftar, **Server ID 75239** (S-1) |
| **Menengah** | **STC-Node (Speedtest Test Client node)** — state operator: "STC Functional" | Node yang fungsional sebagai **node uji / klien resmi** (menjalankan CLI resmi, kampanye hosts-redirect, menyumbang bandwidth swarm) **sekaligus kandidat promosi** menjadi F-Node; infrastrukturnya siap naik kelas. | **BELUM** — menunggu pembuktian swarm | **VPS2** — STC Functional (S-3) |
| **Terendah** | **H-Node (Helper Node / "node only")** | Node bantu murni: hanya menyumbang bandwidth/koneksi agar swarm mencapai **target bandwidth**; tidak perlu identitas host publik (hostname/TLS/sponsor). | **TIDAK — tidak pernah diajukan sebagai host resmi** (by design) | **VPS0** dalam peran swarm node |
| (non-VPS, pelengkap model) | **E-Node (Edge Node / Cloudflare Worker)** | Pool worker Cloudflare (Jalur B) yang melayani payload besar; menambah kapasitas agregat (target ≥2 Gbps) paralel dengan VPS. | **TIDAK PERNAH** — teknis mustahil (NetGauge TCP mentah gagal lewat edge CF; eksperimen E-D/E-E) dan dilarang invariant (Worker ≠ host Ookla) | `speedtest-hybrid-worker[-N].<subdomain>.workers.dev` |

Catatan istilah: operator menyebut state VPS2 sebagai "**STC Functional**". Di dokumen ini STC ditafsirkan **Speedtest Test Client** (pasangan istilah repo: STS = SpeedtestServer sebagai server; STC = sisi klien uji). Bila operator memaknai STC berbeda, koreksi bagian ini — strukturnya tetap: STC Functional adalah satu tingkat di bawah Functional, di atas node bantu.

---

## 4. Tangga state & promosi node

```
[ draft ]  node baru / kosong
    │  deploy SpeedtestServer + agent uaeg (unit systemd aktif)
[ deployed ]
    │  terbukti fungsional sebagai node uji (CLI resmi exit 0, kampanye bersih)
[ STC Functional ]   ← VPS2 SEKARANG (per operator)
    │  SWARM BERHASIL: target bandwidth tercapai, kualitas terbukti
    │  (exit 0, loss 0, byte cocok evidence; bukti lengkap dikumpulkan controller)
[ Functional / F-Node ]  layak diajukan — seluruh checklist §7 terpenuhi
    │  submit ke account.ookla.com/servers/create → review Ookla (auto/manual)
[ Server resmi Ookla ]  ← VPS1 SEKARANG (ID 75239)
    │  maintenance: health monitoring aktif, daemon terkini,
    │  performa tidak jauh di bawah rata-rata regional
[ aktif berkelanjutan ]
```

Aturan tangga:

- **H-Node dan E-Node tidak punya jalur promosi** — terminal by design; nilainya justru sebagai penyumbang kapasitas swarm, bukan sebagai kandidat host.
- **Turun kasta dimungkinkan**: F-Node/server resmi yang gagal maintenance (performa buruk parah, health monitoring mati, daemon usang) dapat diturunkan/dihapus Ookla dari jaringan; node kembali menjadi kandidat.
- Promosi STC → Functional **hanya** lewat bukti swarm + checklist §7; promosi Functional → server resmi memerlukan **submit operator** ke portal Ookla (agent tidak bisa dan tidak boleh mengotomasinya — host tester & portal dilindungi CAPTCHA, invariant §3.8).

---

## 5. Peran kontrol: Controller / Agent / Guest

Dua hal wajib jelas untuk tiap peran: **fungsi** dan **tujuan akhir**.

| Peran | Wujud saat ini | Fungsi | Tujuan akhir |
|---|---|---|---|
| **Controller** | Sesi agent AI operator ("agent UAEG" pada laporan-laporan proyek) — memegang akses MCP semua node (endpoint per VPS, §6) | (1) menyusun kampanye uji: target ID server, pembagian jatah bandwidth antar node, jadwal; (2) mengoordinasi eksekusi lewat agent tiap node; (3) mengumpulkan bukti (JSON run, evidence.jsonl, counter interface); (4) menilai & merekomendasikan promosi/rollback kasta; (5) menjaga invariant master prompt §3 (Jalur A tak tersentuh, hasil tes tidak dipublikasikan, dsb.) | Swarm mencapai target bandwidth dengan bukti lengkap & dapat direproduksi; node terpromosi tepat waktu; operator cukup mengambil keputusan akhir (submit ke Ookla, approval CAPTCHA host tester) |
| **Agent** | Layanan **uaeg** di tiap VPS — MCP listener `:3902` (TLS, `Authorization: Bearer <secret>`, permission mode `all`) | Tangan eksekusi riil di node: menjalankan CLI resmi/klien uji, deploy & maintain software, monitoring, pengambilan log; setiap run ter-audit (exec_logs, jobs, PTY session) | Satu jalur akses per node yang terstandar, ter-audit, dan dapat dicabut/dirotasi (`uaeg keys revoke/rotate`) — swarm bekerja tanpa SSH permanen/key backdoor |
| **Guest** | Kunci uaeg permission mode `restricted` (aturan path advisory) atau akses dashboard uaeg (login password, lihat saja) | Akses terbatas pihak luar: melihat status node/swarm/hasil uji tanpa hak eksekusi penuh, tanpa menyentuh konfigurasi swarm & secret | Kolaborasi/verifikasi pihak ketiga (mis. beta tester eksternal sebelum produksi massal, auditor) **tanpa risiko kontrol penuh atas VPS** |

Aturan praktis:

- **Guest tidak pernah menerima key permission `all`** — hanya `restricted` atau dashboard.
- Semua akses node melalui agent masing-masing (titik tunggal per VPS); tidak ada SSH permanen/agent backdoor (Fase-0 master prompt).
- Secret uaeg hanya dipegang operator dan sesi aktif; tidak ditulis ke repo/log/output perintah (§3.9), tidak `set -x` saat credential ada di environment.
- Controller bergiliran antar sesi agent — bukti kampanye disimpan di repo (`validation/`, `hybrid/lab/evidence/`) supaya sesi berikutnya dapat melanjutkan tanpa investigasi ulang.

---

## 6. Pemetaan VPS saat ini

| VPS | Identitas & endpoint | Agent uaeg | Jenis/kasta | State | Catatan |
|---|---|---|---|---|---|
| VPS0 | `speedtest.yapsidarussalam.or.id` — MCP `https://speedtest.yapsidarussalam.or.id:3902/mcp` | `yapsi-darussalam` | **H-Node** (swarm node bantu) + titik akses controller | aktif | Swarm node minimal untuk pilot uji ID server VPS1 (S-2); tidak direncanakan untuk diajukan ke Ookla |
| VPS1 | `speedtest.lumajangnetworks.my.id:8080` = 45.126.249.250 — MCP `https://45.126.249.250:3902/mcp` | `lumajangnetworks` | **F-Node** | **Server resmi Ookla — AKTIF & TERDAFTAR, ID 75239** (S-1, bukti §1.1) | Target uji swarm; menjalankan Jalur A (native NetGauge) + Jalur B (hybrid edge); zone Cloudflare `lumajangnetworks.my.id` DNS-only (invariant §3.1) |
| VPS2 | Identitas menyusul saat deploy beta | dibuat saat deploy beta | **STC-Node** (kandidat) | **STC Functional** (per operator, S-3) | Menunggu project completion → deploy beta; jika swarm berhasil → berpotensi Functional (F-Node) → diajukan server resmi; peran keseluruhan: beta tester pra-produksi massal |

---

## 7. Checklist syarat F-Node (host resmi Ookla)

Sumber utama: **Speedtest Server Network Acceptance Policy** + **Speedtest Server Requirements** (link §8). Sebelum node Functional diajukan, seluruh butir berikut harus benar.

**Jaringan/protokol**

- [ ] Port **8080 dan 5060 TCP+UDP** terbuka untuk traffic OoklaServer & pengukuran packet loss; **tanpa policing/blocking/shaping**.
- [ ] Bandwidth minimum **1 Gbps** (proyek ini dipenuhi lewat kapasitas agregat: VPS full-speed + Jalur B edge paralel, target ≥2 Gbps).
- [ ] IPv4 dan IPv6 berfungsi (record A + AAAA) untuk negara dengan penggunaan IPv6 >30%.
- [ ] Waktu jaringan presisi (NTP) — kritikal bagi operasi OoklaServer.

**Identitas/kepatuhan**

- [ ] Hostname FQDN (bukan IP); tanpa duplikat IP/hostname; **satu server per kota per akun**.
- [ ] HTTPS aktif — sertifikat **bukan self-signed** (provisioning Let's Encrypt otomatis dimulai **setelah** server disubmit).
- [ ] Nama organisasi/sponsor + website publik valid (memuat/link kontak perusahaan; website tidak boleh tidak berhubungan/tidak lengkap).
- [ ] Kota sesuai geoIP **MaxMind** (koreksi via form MaxMind bila perlu — Speedtest sinkron 2×/minggu).
- [ ] Email pemilik server dimonitor (notifikasi status server & versi daemon dikirim ke alamat itu).

**Operasional (agar tidak dihapus dari jaringan)**

- [ ] Health monitoring aktif (mematikannya = diskualifikasi).
- [ ] Daemon versi terkini (auto-update default aktif).
- [ ] Performa tidak jauh di bawah rata-rata regional (server *severely underperform* dihapus dari Speedtest.net).

**Gate internal proyek (sebelum submit)**

- [ ] Gate A2 clone lulus (check-http-compatibility 31/31; host-tester-check sesuai baseline).
- [ ] Kampanye CLI resmi: exit 0, loss 0, byte upload cocok evidence.jsonl.
- [ ] Swarm verifikasi: target bandwidth tercapai dengan atribusi byte lengkap.

---

## 8. Referensi

**Docs resmi Ookla (verifikasi ulang saat dipakai):**

- Speedtest Server Network Acceptance Policy — <https://support.ookla.com/hc/en-us/articles/44460660814097-Speedtest-Server-Network-Acceptance-Policy>
- Speedtest Server Requirements — <https://support.ookla.com/hc/en-us/articles/44460678431377-Speedtest-Server-Requirements>
- How can I host a Speedtest server — <https://www.speedtest.net/help/guides/how-can-i-host-a-speedtest-server>
- The Speedtest Server Network — <https://www.ookla.com/network>; portal submit — <https://account.ookla.com/servers/create>

**Docs repo terkait:**

- `MASTER_PROMPT_SPEEDTEST_HYBRID_v2.md` — label status §4, invariant §3, fase kerja.
- `HOST_TESTER_RUNBOOK.md` — riwayat host tester & status registrasi (§5/§6).
- `OFFICIAL_CLI_TESTING_GUIDE.md` + `OFFICIAL_CLI_MOCK_CAMPAIGN_2026-11-24.md` — metode kampanye CLI & redirect hosts.
- `SPEEDTEST_FRONT_TEST_REPORT_2026-11-24.md` — kampanye front 24 Nov (basis konsep swarm).
- `HYBRID_STATUS.md`, `WORKER_POOL.md`, `HYBRID_DEPLOYMENT_RUNBOOK.md` — status & operasi Jalur B.
- Repo `smahud/uaeg` — `docs/ARCHITECTURE.md` (model agent/keys/permission), `docs/USAGE.md` (`uaeg generate/keys`, mode `all`/`restricted`).

---

## 9. Riwayat dokumen

- **1 Des 2026** — dibuat. Merekam S-1–S-3 (info operator: VPS1 terdaftar resmi; pilot swarm VPS0/VPS2; VPS2 STC Functional) + klasifikasi kasta node (F-Node / STC-Node / H-Node / E-Node) + peran Controller/Agent/Guest + tangga promosi + checklist host resmi Ookla.
- **1 Des 2026 (sesi verifikasi)** — run CLI resmi `-o speedtest.lumajangnetworks.my.id` menutup gap `NoServersException` (23–24 Nov): **Server ID 75239** tercatat (sponsor LUMAJANG NETWORKS, Lumajang, Indonesia), sesi penuh exit 0, result persist native. Label S-1 naik ke **VERIFIED-AUTO** (§1.1).
