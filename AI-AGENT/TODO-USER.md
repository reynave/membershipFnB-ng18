# TODO USER - ANGULAR MEMBERSHIP APP

Gunakan daftar ini untuk membagi kerja AI dan Developer agar tidak saling tabrakan.

## Status Key

- `TODO` = belum dikerjakan
- `IN_PROGRESS` = sedang dikerjakan owner
- `BLOCKED` = terhambat dependency/keputusan
- `REVIEW` = menunggu review/validasi
- `DONE` = selesai

## Aturan Singkat

- Wajib isi `Owner` sebelum mengubah status ke `IN_PROGRESS`.
- Jika task sudah `IN_PROGRESS`, owner lain tidak mengambil task itu.
- Jika perlu kerja bersama, set `Owner = PAIR`.

## Task Board

| ✓ | ID | Task | Scope | Owner | Status | Priority | Dependency | Notes |
|---|---|---|---|---|---|---|---|---|
| ✅ | T-000 | Generate Angular environments | Setup file environment.ts dan environment.development.ts | DEV | DONE | High | - | Selesai via `ng generate environments` |
| ✅ | T-001 | Setup struktur page Angular | Routing + folder pages | AI | DONE | High | - | Selesai: 8 page scaffold + lazy routes + build sukses |
| ✅ | T-002 | Layout global mobile app | Header + bottom nav + container | AI | DONE | High | T-001 | Selesai: app shell mobile + top bar + bottom nav + route-aware chrome |
| ✅ | T-003 | Halaman Login/Welcome | UI parity dari Stitch | AI | DONE | High | T-002 | Selesai: hero background, login card, form mock, social auth |
| ✅ | T-004 | Halaman Dashboard Member | UI parity + section card/voucher | AI | DONE | High | T-002 | Selesai: poin card, QR CTA, curation cards, active vouchers |
| ✅ | T-005 | Halaman Loyalty & Bonuses | UI parity + challenge cards | AI | DONE | Medium | T-002 | Selesai: tier card, challenge cards, featured quest, journey card |
| ✅ | T-006 | Halaman F&B Categories | UI parity + category cards | AI | DONE | Medium | T-002 | Selesai: header, search, category grid, curated strip |
| ✅ | T-007 | Halaman Voucher Wallet | UI parity + tabs active/expired | AI | DONE | Medium | T-002 | Selesai: tabs, featured voucher, list, progress card |
| ✅ | T-008 | Halaman Redeem Voucher QR | UI parity + timer state mock | AI | DONE | Medium | T-002 | Selesai: layout redeem, QR card, timer mock, back pakai history.back() |
| ✅ | T-009 | Halaman Redemption History | UI parity + list/history | AI | DONE | Medium | T-002 | Selesai: hero, stats cards, search/filter, history list |
| ✅ | T-010 | Halaman Point History | UI parity + filter tabs/list | AI | DONE | Medium | T-002 | Selesai: point summary + timeline activity + build bersih |
| ✅ | T-016 | Tailwind + Google Icons Migration | Install, config, dan konversi template utility-first | AI | DONE | High | T-003..T-010 | Selesai: tailwind v3, postcss, material symbols, all page templates pakai utility classes |
| ✅ | T-011 | Mapping data model awal | Interface TS: MemberProfile, LoginPayload, RegisterPayload, LoginResult, ApiResponse | AI | DONE | High | T-001 | Dibuat di membership-auth.service.ts |
| ✅ | T-012 | Integrasi API Auth | Login + Register endpoint + error handling + redirect | AI | DONE | High | T-003, T-011 | POST /api/membership/auth/login dan /register terhubung ke Angular HttpClient |
| ✅ | T-017 | Auth Session Service | Service `AuthSessionService` untuk simpan/hapus token di localStorage | AI | DONE | High | T-012 | getToken(), persistSession(), clearSession(), isAuthenticated() |
| ✅ | T-018 | Route Guard auth | `authGuard` canActivate: redirect ke /login jika belum login, simpan redirectTo | AI | DONE | High | T-017 | Dipasang di semua route kecuali /login |
| ✅ | T-019 | Auto-redirect setelah login/register | Baca query param `redirectTo` dari guard, navigasi ke halaman tujuan semula | AI | DONE | High | T-018 | Pakai ActivatedRoute.snapshot.queryParamMap |
| ✅ | T-020 | HTTP Auth Interceptor | `authTokenInterceptor` otomatis sisipkan `Authorization: Bearer` ke request ke apiBaseUrl | AI | DONE | High | T-017 | Registered via provideHttpClient(withInterceptors([...])) |
| ✅ | T-021 | Tombol Logout | Tombol logout di app shell header, clearSession() + navigate ke /login | AI | DONE | High | T-017 | Gantikan ikon notifications di header |
| ✅ | T-022 | Halaman Profile User | Page profile + route + session prefill | AI | DONE | Medium | T-002, T-017 | Selesai: /profile, templateUrl HTML, back via history.back(), getMember() |
| 🟨 | T-013 | Integrasi API Membership | Dashboard, points, vouchers | DEV | IN_PROGRESS | High | T-004, T-007, T-010, T-011 | Progress: dashboard balance + point history sudah terhubung API, vouchers belum |
| 🟨 | T-023 | Timezone display +7 (WIB) | Set DATE_PIPE_DEFAULT_OPTIONS global di app.config + formatDate di notification.page.ts | AI | IN_PROGRESS | Medium | T-013 | Rekomendasi sudah diberikan, implementasi belum dieksekusi ke file |
| ✅ | T-024 | Update voucher reminders UI | Dashboard | AI | DONE | Low | T-004 | Updated `dashboard-member-detail.page.html` to promo-style cards |
| ✅ | T-025 | Integrasi tier list & progress | Loyalty Bonuses page – data dinamis dari API | AI | DONE | High | T-005 | GET /tiers + GET /tiers/progress terhubung; progress bar + current tier dari API |
| ✅ | T-026 | Tombol Upgrade Tier | Loyalty Bonuses page – upgrade via API | AI | DONE | High | T-025 | POST /tiers/upgrade; enabled hanya saat canUpgrade; refresh progress setelah sukses |
| ✅ | T-027 | Merchant name di voucher | My Gift page – join merchant table | AI | DONE | Medium | T-013 | membersVoucher controller JOIN merchant, return usedMerchantName |
| ✅ | T-028 | Redesign My Gift list sebagai tabel | My Gift page – Active & History sebagai tabel row | AI | DONE | Medium | T-007 | Hapus background image, pakai kolom: nama, barcode, expired, merchant, status |
| ✅ | T-029 | Sticky header + tabs My Gift | My Gift page – fixed header dua baris | AI | DONE | Low | T-007 | Header sticky z-20, row 1 judul, row 2 tab Active/History |
| ⬜ | T-014 | QA visual parity | Bandingkan per screen dengan Stitch | PAIR | TODO | Medium | T-003..T-010 | Cek mobile responsiveness |
| ⬜ | T-015 | Hardening release | Perf, accessibility, edge states | PAIR | TODO | Medium | T-012, T-013 | Final pass sebelum release |

## Change Log

| Date | ID Task | Perubahan | Oleh |
|---|---|---|---|
| 2026-11-26 | T-013 | `MemberProfile.id` diubah dari `number` ke `string` mengikuti backend (`members.id` kini `VARCHAR(50)` berisi kode 20 digit); `login-welcome.page.ts` memakai tipe `MemberProfile`, bukan inline `{ id: number }`. `tsc --noEmit` + `ng build` sukses. | AI |
| 2026-05-04 | T-029 | Sticky header dua baris (judul + tab) di My Gift page | AI |
| 2026-05-04 | T-028 | Redesign Active & History list sebagai tabel row tanpa background image | AI |
| 2026-05-04 | T-027 | JOIN merchant table di membersVoucher controller untuk tampilkan nama merchant | AI |
| 2026-05-04 | T-026 | Tombol Upgrade Tier di Loyalty Bonuses: POST /tiers/upgrade, refresh setelah sukses | AI |
| 2026-05-04 | T-025 | Integrasi tier list & progress di Loyalty Bonuses: GET /tiers + GET /tiers/progress | AI |
| 2026-04-24 | T-024 | Update voucher reminders UI to promo-style cards (dashboard) | AI |
| 2026-04-20 | T-023 | Diskusi strategi timezone: simpan UTC di backend, konversi ke +7 di frontend Angular | AI |
| 2026-04-20 | T-023 | Rencana implementasi: DATE_PIPE_DEFAULT_OPTIONS di app.config + normalizeTimezoneOffset helper + formatDate di notification.page.ts | AI |
| 2026-04-16 | T-013 | Integrasi dashboard point balance ke API GET /api/membership/points/balance (replace angka mock) | AI |
| 2026-04-16 | T-013 | Penyesuaian endpoint point service ke /points/* + kepatuhan RULES Angular untuk http.get<any>/http.post<any> | AI |
| 2026-04-16 | T-013 | Tambah API point history: GET /api/membership/points/history (query points by memberId, archived = 0) + wiring frontend page /point-history | AI |
| 2026-04-16 | T-010 | Refactor Point History dari inline template ke templateUrl (point-history.page.html) | AI |
| 2026-04-16 | T-022 | Buat halaman Profile User baru (/profile) + route protected + back action via history.back() | AI |
| 2026-04-16 | T-022 | Tambah getMember() di AuthSessionService untuk prefill nama/email pada halaman profile | AI |
| 2026-04-15 | T-021 | Tombol logout di app shell header: clearSession + navigate /login | AI |
| 2026-04-15 | T-020 | HTTP interceptor otomatis tambah Bearer token ke semua request ke apiBaseUrl | AI |
| 2026-04-15 | T-019 | Auto-redirect ke URL tujuan semula setelah login/register via query param redirectTo | AI |
| 2026-04-15 | T-018 | Route guard authGuard dipasang di semua protected routes | AI |
| 2026-04-15 | T-017 | AuthSessionService dibuat untuk manajemen session di localStorage | AI |
| 2026-04-15 | T-012 | Integrasi API Auth: login, register, auto-login setelah register, simpan token/member | AI |
| 2026-04-15 | T-011 | Interface TS data model: MemberProfile, LoginPayload, RegisterPayload, ApiResponse | AI |
| 2026-04-14 | T-016 | Setup Tailwind + Google Material Symbols + migrasi template ke utility classes + build sukses | AI |
| 2026-04-14 | T-010 | Implement UI Point History dan validasi build bersih | AI |
| 2026-04-14 | T-009 | Implement UI Redemption History dan validasi build bersih | AI |
| 2026-04-14 | T-008 | Implement UI Redeem Voucher QR + timer mock + back via history.back | AI |
| 2026-04-14 | T-007 | Implement UI Voucher Wallet dan validasi build bersih | AI |
| 2026-04-14 | T-006 | Implement UI F&B Categories dan validasi build bersih | AI |
| 2026-04-14 | T-005 | Implement UI Loyalty & Bonuses dan validasi build bersih | AI |
| 2026-04-14 | T-004 | Implement UI Dashboard Member dan validasi build bersih | AI |
| 2026-04-14 | T-003 | Implement UI Login/Welcome dan validasi build bersih | AI |
| 2026-04-14 | T-002 | Implement layout global mobile dengan top bar dan bottom nav | AI |
| 2026-04-14 | T-001 | Scaffold struktur pages Angular dan routing utama selesai | AI |
| 2026-04-14 | T-000 | Generate folder environments Angular dan simpan hasil | DEV |
| 2026-04-14 | INIT | Inisialisasi task board AI + Developer | AI |
