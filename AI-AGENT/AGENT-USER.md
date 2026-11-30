# AGENT USER PLAYBOOK

Dokumen ini adalah onboarding cepat untuk AI Agent frontend (Angular) agar bisa langsung kerja dengan aman, cepat, dan konsisten.

## 1) Tujuan

- Mempercepat delivery frontend Angular berdasarkan desain Stitch.
- Menjaga sinkronisasi kerja antara AI Agent dan Developer.
- Menghindari perubahan yang memecah flow bisnis existing.

## 2) Ringkasan Arsitektur Frontend

- Path project frontend: `user/`
- Framework: Angular 18.2 (standalone components, tanpa NgModule)
- Port dev: `4311` (`user/angular.json` → `serve.options.port`); jalankan `npm start` (`ng serve`)
- Styling: Tailwind CSS 3.4 (`tailwind.config.js` + directive `@tailwind` di `src/styles.css`) + Google Fonts (Manrope, Cormorant Garamond) & Material Symbols dari CDN di `src/index.html`
- Routing: `withHashLocation()` di `app.config.ts`; setiap halaman `loadComponent` (bukan `loadChildren`), 16 route berkomponen + 2 redirect
- Base URL API: `environment.development.ts` → `http://localhost:3200/api` (dipakai `ng serve`), `environment.ts` → production; seluruh service memakai `${environment.apiBaseUrl}/membership`
- Auth model:
	- Login/register ke backend membership (`MembershipAuthService`)
	- JWT disimpan di localStorage via `AuthSessionService` (key `membership_token` + `membership_member`)
	- `interceptors/auth-token.interceptor.ts` auto menambah `Authorization: Bearer ...`
	- `guards/auth.guard.ts` memproteksi semua route non-login
	- Tipe `MemberProfile.id` = **`string`** (kode member 20 digit `0000`+tahun+12 digit dari backend). Jangan di-`Number()`/`parseInt` — leading zero hilang dan join di backend gagal.
- Realtime: `socket.io-client` di `services/socket.service.ts`, konek ke `environment.apiBaseUrl` tanpa suffix `/api`, lalu emit `member:join`

## 3) Sumber Kebenaran (Wajib Dibaca Dulu)

1. `AI-AGENT/TODO-USER.md` (status task dan ownership)
2. `AI-AGENT/RULES.md` (aturan teknis wajib)
3. `src/app/app.routes.ts` (map halaman)
4. `src/app/services/` (kontrak API frontend)
5. `stitchUser/*/code.html` (referensi desain)

## 4) Aturan Wajib Frontend

Ikuti aturan ini tanpa pengecualian:

1. Dilarang pakai fitur Angular experimental/preview.
2. Dilarang pakai `loadChildren`.
3. Request API wajib generic `any`:

```ts
this.http.get<any>(url, options)
this.http.post<any>(url, body, options)
```

4. Aksi back wajib `history.back()` (bukan `router.navigate`).
5. Jangan ubah API contract backend tanpa instruksi eksplisit.
6. Jangan ubah task owner lain yang sedang `IN_PROGRESS`.

## 5) Konvensi Date & Timezone

- Backend menyimpan datetime apa adanya dari POS (kolom `datetime`/`timestamp` MySQL, tanpa konversi zona) dan mengirimkannya sebagai string `YYYY-MM-DD HH:mm:ss`.
- Frontend yang menyesuaikan tampilan ke waktu lokal berdasarkan setting environment.
- Variable timezone ada di:
	- `src/environments/environment.ts`
	- `src/environments/environment.development.ts`
- Nilai saat ini: `+0700` (WIB, UTC+7).
- Saat implementasi date display, gunakan satu pendekatan yang konsisten agar semua halaman sama timezone.

## 6) Halaman Utama dan Tanggung Jawab

16 route berkomponen di `src/app/app.routes.ts`; semua kecuali `login` memakai `authGuard`.

| Route | Folder | Status & API |
|---|---|---|
| `login` | `login-welcome` | Login/register + `ping` via `MembershipAuthService` (`/auth/login`, `/auth/register`, `/ping`) |
| `dashboard` | `dashboard-member-detail` | Balance point + promo + ringkasan voucher (`/points/balance`, `/promos`, `/members-voucher`) |
| `loyalty-bonuses` | `loyalty-bonuses` | `GET /tiers/progress`, `GET /tiers`, `POST /tiers/upgrade` |
| `categories` | `f-b-categories` | Kategori F&B — UI statis, belum ada API |
| `vouchers` | `vouchers/vouchers.page.ts` | Katalog voucher `GET /vouchers?all=1` |
| `my-gift` | `my-gift` | Voucher milik member (`/members-voucher`, `/members-voucher/history`) |
| `my-gift/:id` | `my-gift-detail` | `GET /members-voucher/:id` |
| `vouchers/:id` | `vouchers/voucher-detail.page.ts` | Detail voucher + cek balance + `POST /voucher-redeem` |
| `voucher-wallet` | `voucher-wallet` | Daftar voucher wallet — belum memanggil API |
| `redeem-voucher-qr` | `redeem-voucher-qr` | Flow QR redeem — UI, belum memanggil API |
| `redemption-history` | `redemption-history` | Histori redeem — masih dominan mock UI |
| `point-history` | `point-history` | `GET /points/history` via `MembershipPointService` |
| `promos` | `promos/promo-list.page.ts` | Belum memanggil API (data promo sudah tersedia via `MembershipPointService.getPromos`) |
| `promos/:id` | `promos/promo-detail.page.ts` | Belum memanggil API (`getPromoDetail` sudah tersedia di service) |
| `profile` | `profile-user` | Profil dari session + kontrol koneksi socket |
| `notification` | `notification` | Event realtime Socket.IO (`point:in`, `redeem:success`, `redeem:failed`) |

Catatan:

- Halaman dengan `data: { hideChrome: true }` (tanpa bottom nav): `login`, `my-gift`, `my-gift/:id`, `vouchers/:id`, `redeem-voucher-qr`, `promos`, `promos/:id`, `notification`.
- `''` dan `**` redirect ke `dashboard`.
- Urutan route berpengaruh: `vouchers/:id` dideklarasikan sebelum `voucher-wallet`, jangan diacak tanpa cek.
- `GET /promos`, `GET /promos/:id`, `GET /vouchers`, dan `GET /vouchers/:id` di backend masih `/*auth,*/` (belum terproteksi). Tetap kirim token, jangan menganggap endpoint itu aman.

## 7) Pembagian Peran (AI vs Developer)

### AI Agent fokus

- Scaffolding/rapikan page dan komponen
- Integrasi API sisi presentasi (tanpa ubah kontrak backend)
- Styling + responsive behavior sesuai desain
- Refactor aman yang tidak mengubah behavior bisnis
- Update TODO dan change log

### Developer fokus

- Keputusan bisnis final
- Validasi fungsional, QA/UAT
- Kebijakan security produksi
- Approval perubahan besar (arsitektur/dependency)

### Pair (AI + Developer)

- UI parity check vs Stitch
- Verifikasi edge case flow login, history, redeem
- Final hardening sebelum release

## 8) Workflow Task yang Benar

1. Cek `TODO-USER.md`.
2. Pilih task yang statusnya bukan `IN_PROGRESS` owner lain.
3. Set `Owner` lalu ubah status jadi `IN_PROGRESS`.
4. Kerjakan perubahan kecil dan terfokus.
5. Validasi minimal: build sukses dan route terkait berjalan.
6. Update notes, ubah status ke `DONE` atau `REVIEW`.
7. Tambah entri `Change Log` dengan tanggal.

## 9) Definition of Done (DoD)

Task frontend dianggap selesai jika:

- UI sesuai desain referensi (deviasi minor harus dijelaskan)
- Tidak menambah error compile/lint
- Alur halaman bisa diakses dan berfungsi
- Tidak melanggar `RULES.md`
- TODO terupdate (owner, status, notes, changelog)

## 10) Larangan Umum

- Jangan hardcode data bisnis permanen di template.
- Jangan tambah dependency baru tanpa kebutuhan kuat.
- Jangan ubah style global secara agresif jika tidak diminta.
- Jangan refactor lintas banyak halaman sekaligus dalam satu task kecil.

## 11) File Penting Cepat

- `src/app/app.config.ts` -> provider global (`withHashLocation`, interceptor)
- `src/app/app.routes.ts` -> peta 16 route berkomponen
- `src/app/guards/auth.guard.ts` -> proteksi auth (`AuthSessionService.isAuthenticated()`)
- `src/app/interceptors/auth-token.interceptor.ts` -> injeksi bearer token
- `src/app/services/auth-session.service.ts` -> simpan session login (`membership_token`, `membership_member`)
- `src/app/services/membership-auth.service.ts` -> `ping`, `login`, `register`
- `src/app/services/membership-point.service.ts` -> `getBalance`, `getHistory`, `getPromos`, `getPromoDetail`
- `src/app/services/socket.service.ts` -> koneksi Socket.IO, emit `member:join`, subject `pointIn$` / `redeemSuccess$` / `redeemFailed$`
- `src/app/services/socket-notification.service.ts` -> buffer notifikasi untuk halaman `notification`
- `src/app/pages/notification/notification.page.ts` -> format notifikasi socket
- `src/environments/environment.ts` + `environment.development.ts` -> `apiBaseUrl` + `timezone`

## 12) Checklist Saat AI Agent Baru Masuk

Gunakan checklist ini sebelum coding:

- [ ] Sudah baca `TODO-USER.md`
- [ ] Sudah baca `RULES.md`
- [ ] Sudah cek task owner lain yang sedang aktif
- [ ] Sudah pahami halaman target + API yang dipakai
- [ ] Sudah tahu dampak ke auth/session/routing
- [ ] Sudah rencanakan update changelog setelah selesai

## 13) Riwayat Perubahan Dokumen

- **2026-11-26** — Diselaraskan dengan kode aktual (`user/src/app`, `user/package.json`, `user/angular.json`, `user/src/environments`):
  - Menambah port `4311`, `withHashLocation()`, Tailwind 3.4, dan pemuatan font/Material Symbols dari CDN.
  - Bagian 6 dilengkapi dari 8 poin menjadi tabel 16 route + status API masing-masing (`vouchers`, `vouchers/:id`, `my-gift`, `my-gift/:id`, `promos`, `promos/:id`, `loyalty-bonuses`, `categories`).
  - Klaim timezone dikoreksi: backend tidak mengonversi ke UTC — datetime dikirim apa adanya dari POS, nilai environment `+0700`.
  - Bagian 11 menambah `socket.service.ts`, `socket-notification.service.ts`, dan file environment.
