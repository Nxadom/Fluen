# Developer Extensions System

Sistem untuk membuat dan menginstall custom extensions melalui Developer panel.
Extensions dibuat via terminal wizard `nx dev`, di-push ke Git, lalu didaftarkan melalui Developer Panel.

---

## Daftar Isi

- [1. Membuat Extension Baru — Wizard `nx dev`](#1-membuat-extension-baru-wizard-nx-dev)
- [2. Source Control — Commit & Push ke Git](#2-source-control-commit-push-ke-git)
- [3. Install Extension — Daftarkan ke Aplikasi](#3-install-extension-daftarkan-ke-aplikasi)
- [4. Development Mode — Edit & Push Langsung](#4-development-mode-edit-push-langsung)
- [5. Update Extension](#5-update-extension)
- [6. Field `repodev` — Lokasi Source Asli](#6-field-repodev-lokasi-source-asli)
- [7. Repository Private](#7-repository-private)
- [8. Struktur Repository Extension](#8-struktur-repository-extension)
- [9. Persyaratan Wajib](#9-persyaratan-wajib)
- [10. Format `package.json`](#10-format-packagejson)
- [11. Format `index.js`](#11-format-indexjs)
- [12. Nilai `place`](#12-nilai-place)
- [13. Icon Reference](#13-icon-reference)
- [14. Menyimpan Data Extension](#14-menyimpan-data-extension)
- [15. Aturan Baku — Icon](#15-aturan-baku-icon)
- [16. Aturan Baku — Tema Terang / Gelap](#16-aturan-baku-tema-terang-gelap)
- [17. Aturan Baku — Scroll](#17-aturan-baku-scroll)
- [18. Stylesheet Extension — styles.css & nx bundle](#18-stylesheet-extension-stylescss-nx-bundle)
- [19. API Publik — Yang Boleh Digunakan Extension](#19-api-publik-yang-boleh-digunakan-extension)
- [20. Multi-Window — Buka Jendela Baru dari Extension](#20-multi-window-buka-jendela-baru-dari-extension)
- [21. Kebijakan Stabilitas API](#21-kebijakan-stabilitas-api)
- [22. Troubleshooting](#22-troubleshooting)

---

## 1. Membuat Extension Baru — Wizard `nx dev`

Gunakan perintah `nx dev` di terminal untuk membuat extension baru secara interaktif.

### Langkah 1 — Buka terminal dan navigasi ke folder project

```
cd D:\projects\my-workspace
```

> Working directory ini menjadi lokasi folder extension yang dibuat.

### Langkah 2 — Jalankan wizard

```
nx dev
```

Wizard akan memandu Anda mengisi:

| Step | Field | Keterangan |
|------|-------|-----------|
| 1 | **App Name** | Nama folder & ID extension (huruf kecil, angka, `-`, `_`) |
| 2 | **Title** | Nama tampil di panel |
| 3 | **Description** | Deskripsi singkat |
| 4 | **Author** | Nama pembuat |
| 5 | **Version** | Format `x.x.x` (default: `1.0.0`) |
| 6 | **Place** | Pilih lokasi: `activity-bar` / `packages` / `edge` |
| 7 | **iconClass** | Ikon di Extensions panel (pilih 1–10) |
| 8 | **Icon** | Ikon Material di Activity Bar (pilih 1–8 atau ketik nama) |
| 9 | **Token** | GitHub Access Token `ghp_...` — opsional, untuk `git init` otomatis |

### Langkah 3 — Hasil

Wizard membuat folder `<working-dir>/<appName>/` berisi:

```
<appName>/
├── package.json    ← metadata extension (id, title, place, repodev, ...)
├── index.js        ← registrasi view (id & label sudah terisi)
├── sidebar.js      ← navigasi sidebar
├── panel.js        ← konten tab
└── .gitignore      ← (jika token diisi) mengabaikan .dev-config.json
```

---

## 2. Source Control — Commit & Push ke Git

Setelah extension dibuat, daftarkan ke Source Control untuk bisa di-push ke GitHub.

### Langkah 1 — Tambahkan ke Source Control

Klik kanan folder extension di panel **Explorer** → pilih **Add Source Control**.

### Langkah 2 — Buka panel Source Control

Klik ikon **Source Control** (graph) di Activity Bar.

### Langkah 3 — Commit & Push

1. Temukan bagian **Changes**
2. Isi **Pesan Commit**
3. Klik **Commit & Push Semua File**

Setelah push berhasil, salin URL repository Git Anda (contoh: `https://github.com/user/my-extension.git`).

---

## 3. Install Extension — Daftarkan ke Aplikasi

Setelah repository tersedia di GitHub, daftarkan extension ke aplikasi melalui Developer Panel.

### Langkah 1 — Buka Developer Panel

Klik ikon **Developer** di Activity Bar → tab **For Developer Extensions**.

### Langkah 2 — Masukkan URL Repository

```
https://github.com/user/my-extension.git
```

### Langkah 3 — Pilih Mode Install

**Mode biasa** — install tanpa edit:
- Klik **Install Extension**

**Development Mode** — install + edit langsung:
- Centang **Development Mode**
- Isi **Access Token** (`ghp_...`) — diperlukan untuk push perubahan
- Klik **Install Extension**

### Langkah 4 — Aktifkan di Extensions Panel

1. Buka panel **Extensions** (ikon di Activity Bar)
2. Cari nama extension Anda
3. Klik **Install**
4. Ikon muncul di Activity Bar

---

## 4. Development Mode — Edit & Push Langsung

Development Mode digunakan saat Anda ingin mengedit file extension secara langsung dan push perubahan kembali ke repository.

### Apa yang Terjadi Saat Development Mode Aktif

- Folder extension (path `repodev` di `package.json`) terbuka di sidebar **Discovery**
- Badge hijau muncul di bagian atas Developer Panel
- Folder otomatis terdaftar ke **Source Control**
- Setiap kali file disimpan, panel extension **langsung update otomatis** tanpa klik apapun

### Mengaktifkan Development Mode

1. Masukkan URL repository di form **Repository URL**
2. Centang checkbox **Development Mode**
3. Isi field **Access Token** — diperlukan untuk push ke repo

   > GitHub: `Settings → Developer settings → Personal access tokens` — centang scope `repo`

4. Klik **Install Extension**

### Alur Kerja Edit File

```
1. Buka panel extension (klik ikonnya di edge kanan)
2. Buka file extension di Discovery editor
3. Edit kode → tekan Ctrl+S untuk simpan
   → panel extension langsung update otomatis
```

> Sistem menggunakan live sync: setiap file yang disimpan langsung di-mirror ke folder
> extension, kemudian panel di-render ulang secara otomatis tanpa perlu tutup/buka tab
> dan tanpa restart aplikasi.

### Push Perubahan ke Repository

Setelah selesai mengedit, push via Source Control:

1. Buka panel **Source Control** (ikon graph di Activity Bar)
2. Temukan **Changes** — semua file yang diubah terdaftar di sini
3. Isi **Pesan Commit**
4. Klik **Commit & Push Semua File**

Token yang dimasukkan saat install tersimpan lokal per-repo dan digunakan otomatis saat push.

### Menghentikan Development Mode

Klik tombol **Stop** di badge hijau.

Sistem akan:
- Melakukan commit & push perubahan terakhir secara otomatis
- Menghentikan file watcher (tidak ada lagi auto-sync)
- Menghapus status Development Mode dari localStorage
- Menghapus folder dari Discovery workspace

Folder extension tetap ada — hanya sesi Development Mode yang dihentikan.

---

## 5. Update Extension

Jika repository sudah pernah diinstall dan ada perubahan di GitHub:

1. Paste URL yang **sama** di form Repository URL
2. Klik **Install Extension**
3. Sistem mendeteksi bahwa extension sudah ada dan menjalankan **git pull**
4. Extension diperbarui ke versi terbaru tanpa perlu uninstall

---

## 6. Field `repodev` — Lokasi Source Asli

Field `repodev` di `package.json` menunjuk ke folder source extension yang sebenarnya.

```json
{
  "repodev": "D:/projects/my-extension"
}
```

Saat `nx dev` dijalankan dari `D:\projects\`, `repodev` otomatis terisi `D:/projects/<appName>`.

Saat Development Mode diaktifkan:
- Discovery membuka folder **`repodev`** (bukan `templates/developer/`)
- Git commit & push dilakukan dari folder `repodev`
- Folder `repodev` otomatis didaftarkan ke **Source Control**

---

## 7. Repository Private

Gunakan format URL dengan Access Token:

```
https://<token>@github.com/user/my-extension.git
```

**GitLab:**
```
https://oauth2:<token>@gitlab.com/user/my-extension.git
```

---

## 8. Struktur Repository Extension

```
my-extension/
├── README.md       ✅ Wajib — dokumentasi extension
├── package.json    ✅ Wajib — metadata extension
├── index.js        ✅ Wajib — registrasi view
├── sidebar.js      — Navigasi sidebar (opsional)
├── panel.js        — Konten tab (opsional)
└── styles.css      — Custom styles (opsional)
```

---

## 9. Persyaratan Wajib

Sistem memvalidasi repository secara otomatis saat install. Extension **ditolak dan folder dihapus** jika salah satu syarat berikut tidak terpenuhi:

### 1. `README.md` wajib ada

File `README.md` harus ada di root folder repository.

### 2. `package.json` wajib ada dan memiliki `id`

```json
{
  "id": "myextension"
}
```

> `id` langsung menggunakan `appName` — tanpa prefix `dev_`.

### 3. `id` harus unik di seluruh extension

Field `id` tidak boleh sama dengan `id` extension lain yang sudah terinstall.

### 4. `viewId` harus sama dengan nama folder repo

```json
{
  "viewId": "myextension"
}
```

> Prefix `developer/` tidak perlu ditulis — sistem menambahkan otomatis.

### 5. `id` di `index.js` harus cocok dengan `viewId`

```javascript
export default {
  id: 'myextension',   // ← harus sama dengan viewId di package.json
  ...
}
```

---

## 10. Format `package.json`

```json
{
  "id": "myextension",
  "title": "My Extension",
  "description": "v1.0.0 · Deskripsi singkat",
  "version": "1.0.0",
  "author": "Nama Anda",
  "icon": "widgets",
  "iconClass": "icon-folder-src",
  "viewId": "myextension",
  "place": "activity-bar",
  "repodev": "D:/projects/myextension"
}
```

| Field | Wajib | Keterangan |
|-------|-------|-----------|
| `id` | ✓ | Unique ID — sama dengan `appName`, tidak boleh konflik |
| `title` | ✓ | Nama di Extensions panel |
| `description` | | Versi dan deskripsi |
| `version` | | Versi extension |
| `author` | | Nama pembuat |
| `icon` | ✓ | Material icon untuk Activity Bar |
| `iconClass` | | CSS class untuk Extensions panel |
| `viewId` | ✓ | Harus sama dengan nama folder repo |
| `place` | | Lokasi render (default: `activity-bar`) |
| `repodev` | | Path folder sumber asli — diisi otomatis oleh `nx dev` |

---

## 11. Format `index.js`

```javascript
async function _loadFresh(relPath) {
  const base = new URL('.', import.meta.url).href;
  const res = await fetch(base + relPath, { cache: 'no-store' });
  const code = await res.text();
  const blob = new Blob([code], { type: 'application/javascript' });
  const blobUrl = URL.createObjectURL(blob);
  const mod = await import(blobUrl);
  URL.revokeObjectURL(blobUrl);
  return mod;
}

export default {
  id: 'myextension',      // harus sama dengan viewId di package.json
  label: 'My Extension',
  description: 'Deskripsi extension',
  icon: 'folder-src',
  iconType: 'file',        // 'file' atau 'material'

  async render(container) {
    const { renderSidebar } = await _loadFresh('sidebar.js');
    renderSidebar(container);
  },

  async renderTab(container, config) {
    const { renderPanel } = await _loadFresh('panel.js');
    renderPanel(container, config);
  },
};
```

> `_loadFresh` memastikan file selalu dibaca fresh dari disk via Blob URL —
> bypass V8 module cache sepenuhnya. Perubahan file langsung terlihat tanpa
> restart aplikasi.

**Penting:** `sidebar.js` dan `panel.js` **tidak boleh** memakai `import` statis
di level atas file. Semua dependency harus di-import secara dynamic di dalam fungsi:

```javascript
// ✓ Benar
async function renderBuckets(container) {
  const { db } = await import('./buckets/db.js');
}

// ✗ Salah — gagal saat dieksekusi dari Blob URL
import { db } from './buckets/db.js';
```

---

## 12. Nilai `place`

| Nilai | Lokasi |
|-------|--------|
| `"activity-bar"` | Sidebar kiri — icon di Activity Bar (default) |
| `"packages"` | Muncul di list Packages sidebar |
| `"edge"` | Tab di panel kanan (seperti Chat, Outline) |

---

## 13. Icon Reference

### `icon` — Activity Bar (Material Symbols)

| Nilai | Tampilan |
|-------|---------|
| `assistant_navigation` | Navigasi (default) |
| `package_2` | Package |
| `widgets` | Widgets |
| `folder_code` | Folder code |
| `box` | Box |
| `code` | Code / editor |
| `settings` | Pengaturan |
| `extension` | Extension / plugin |

### `iconClass` — Extensions Panel (CSS class)

| Nilai | Tampilan |
|-------|---------|
| `icon-folder-controller` | Folder controller (default) |
| `icon-folder-src` | Folder source |
| `icon-folder-vendor` | Folder vendor / packages |
| `icon-folder-lib` | Folder library |
| `icon-folder-config` | Folder config |
| `icon-folder-components` | Folder components |
| `icon-folder-api` | Folder API |
| `icon-folder-assets` | Folder assets / resources |
| `icon-folder-dist` | Folder dist / build |
| `icon-folder-node` | Folder node / runtime |

---

## 14. Menyimpan Data Extension

Extension dapat menyimpan data secara persisten menggunakan dua cara: **Buckets helper** (cara yang dianjurkan) atau langsung via `extensions.js`.

### 14a. Buckets — `buckets/db.js` (Dianjurkan)

Salin file `example/buckets/db.js` ke folder extension Anda dan ubah satu baris:

```
my-extension/
└── buckets/
    └── db.js   ← salin dari example/buckets/db.js
```

Ubah nilai `EXTENSION_ID` di baris paling atas file tersebut agar sesuai dengan `id` di `package.json`:

```javascript
const EXTENSION_ID = 'my-extension'; // ganti sesuai id di package.json
```

Setelah itu, pakai di mana saja dalam extension:

```javascript
import { db } from './buckets/db.js';

// Simpan data
await db.set('config', { theme: 'dark', lang: 'id' });

// Ambil satu record
const config = await db.get('config');
console.log(config?.theme); // 'dark'

// Ambil semua record milik extension ini
const all = await db.getAll();
// → [{ id: 'my-extension:config', theme: 'dark', ... }, ...]

// Hapus record
await db.del('config');
```

#### Mengapa Buckets Aman

Semua key diberi prefix `<extensionId>:` secara otomatis. Data antar extension tidak pernah saling tindih meski menggunakan store database yang sama.

| Key yang disimpan | Milik |
|---|---|
| `my-extension:config` | extension `my-extension` |
| `other-ext:config` | extension `other-ext` |
| `my-extension:user_1` | extension `my-extension` |

`db.getAll()` hanya mengembalikan data milik extension Anda sendiri — bukan seluruh isi database.

### 14b. Extensions.js — Cara Langsung

Jika tidak ingin menggunakan file `buckets/db.js`, gunakan helper dari `extensions.js` secara langsung:

```javascript
import {
  setDeveloperData,
  getDeveloperData,
  getAllDeveloperData,
  deleteDeveloperData,
} from '../extensions.js';

// Gunakan key yang diawali ID extension agar tidak konflik
await setDeveloperData('myext_config', { theme: 'dark' });
const data = await getDeveloperData('myext_config');
await deleteDeveloperData('myext_config');
```

> **Perhatian:** Dengan cara ini Anda harus menambahkan prefix ID extension secara manual pada setiap key. Gunakan format `<extensionId>_<key>` — contoh: `myext_config`, bukan `config`.

---

## 15. Aturan Baku — Icon

### Icon Sistem (Direkomendasikan)

Aplikasi menyediakan ratusan icon via class CSS — gunakan ini sebelum membuat icon sendiri.

```html
<span class="icon icon-NAMA" aria-hidden="true"></span>
```

#### Pilihan Icon Folder (untuk item menu sidebar)

| Class | Tampilan |
|-------|---------|
| `icon-folder-src` | Folder source (default template) |
| `icon-folder-api` | Folder API |
| `icon-folder-config` | Folder config / settings |
| `icon-folder-components` | Folder components |
| `icon-folder-lib` | Folder library |
| `icon-folder-vendor` | Folder vendor / packages |
| `icon-folder-assets` | Folder assets / resources |
| `icon-folder-dist` | Folder dist / build |
| `icon-folder-node` | Folder node / runtime |
| `icon-folder-docs` | Folder dokumentasi |
| `icon-folder-database` | Folder database |
| `icon-folder-server` | Folder server |
| `icon-folder-store` | Folder store / state |
| `icon-folder-utils` | Folder utilities |
| `icon-folder-scripts` | Folder scripts |
| `icon-folder-hooks` | Folder hooks |
| `icon-folder-views` | Folder views |
| `icon-folder-routes` | Folder routes |
| `icon-folder-controller` | Folder controller |
| `icon-folder-middleware` | Folder middleware |
| `icon-folder-test` | Folder test |
| `icon-folder-docker` | Folder docker |
| `icon-folder-git` | Folder git |
| `icon-folder-github` | Folder github |
| `icon-folder-images` | Folder images |
| `icon-folder-public` | Folder public |
| `icon-folder-plugin` | Folder plugin / extension |
| `icon-folder-shared` | Folder shared |
| `icon-folder-tools` | Folder tools |
| `icon-folder-app` | Folder app |
| `icon-folder-audio` | Folder audio |

#### Pilihan Icon Umum

| Class | Tampilan |
|-------|---------|
| `icon-settings` | Gear / pengaturan |
| `icon-search` | Kaca pembesar |
| `icon-delete` | Hapus / trash |
| `icon-edit` | Edit / pensil |
| `icon-js` | JavaScript |
| `icon-ts` | TypeScript |
| `icon-json` | JSON |
| `icon-html` | HTML |
| `icon-css` | CSS |

#### Icon Material Symbols (alternatif)

```html
<span class="material-symbols-outlined" style="font-size:18px;">settings</span>
<span class="material-symbols-outlined" style="font-size:18px;">folder_open</span>
```

Nama umum: `settings`, `folder_open`, `extension`, `code`, `widgets`, `database`, `cloud`,
`terminal`, `search`, `delete`, `edit`, `add`, `close`, `check`, `info`, dll.

### Icon Kustom dari Folder `assets/`

Jika tidak ada icon sistem yang sesuai, taruh SVG/PNG di folder `assets/` extension Anda
lalu referensikan dengan `import.meta.url` agar path bekerja di semua konteks.

```javascript
const base = new URL('.', import.meta.url).href;

container.innerHTML = `
  <span class="icon" style="background-image: url('${base}assets/my-icon.svg')" aria-hidden="true"></span>
`;
```

**Via CSS di `styles.css`:**

```css
.my-ext-icon {
  width: 18px;
  height: 18px;
  display: inline-block;
  background: url('./assets/my-icon.svg') no-repeat center / contain;
}
```

**Agar icon SVG ikut warna teks / tema:**

```css
.my-ext-icon-mask {
  width: 18px;
  height: 18px;
  display: inline-block;
  background-color: currentColor;
  -webkit-mask: url('./assets/my-icon.svg') no-repeat center / contain;
  mask: url('./assets/my-icon.svg') no-repeat center / contain;
}
```

> SVG disarankan — skala sempurna dan ukuran kecil. PNG minimal 32×32 px untuk hasil tajam.

---

## 16. Aturan Baku — Tema Terang / Gelap

Extension **wajib** mengikuti sistem tema aplikasi. Dilarang membuat logika tema sendiri atau menyimpan preferensi warna secara mandiri.

### Deteksi Mode

```javascript
const isDark = document.body.classList.contains('dark-mode-grid');
```

Atau via CSS `data-color-mode` di `<html>`:

```css
[data-color-mode="dark"]  .elemen-saya { background: #1e1e1e; }
[data-color-mode="light"] .elemen-saya { background: #ffffff; }
```

### CSS Variables — Wajib Dipakai

Jangan hard-code warna. Gunakan variabel ini agar extension otomatis menyesuaikan tema.

| Variable | Light | Dark | Kegunaan |
|----------|-------|------|----------|
| `--beranda-dv-bg` | `#ffffff` | `#1e1e1e` | Background utama panel |
| `--beranda-dv-header-bg` | `#f6f8fa` | `#1e1e1e` | Background header / toolbar |
| `--beranda-dv-content-bg` | `#f0f2f4` | `#252526` | Background konten sekunder |
| `--beranda-dv-surface` | `#ffffff` | `#32363f` | Card / surface elemen |
| `--beranda-dv-hover` | `#eaeef2` | `#383d48` | Warna hover item |
| `--beranda-dv-input-bg` | `#ffffff` | `#32363f` | Background input / textarea |
| `--beranda-dv-header-border` | `#d0d7de` | `#2d2d30` | Border standar |
| `--beranda-dv-border-dark` | `#b7bec7` | `#4a505c` | Border tegas |
| `--beranda-dv-text` | `#1f2328` | `#cccccc` | Teks utama |
| `--beranda-dv-text-muted` | `#57606a` | `#888888` | Teks sekunder / label |
| `--beranda-dv-text-faint` | `#8c959f` | `#6e737c` | Teks redup / placeholder |
| `--beranda-dv-code-bg` | `#f6f8fa` | `#1a1a1a` | Background blok kode |
| `--beranda-dv-accent` | `#0969da` | `#4d78cc` | Aksen / link / tombol aktif |

**Contoh:**

```javascript
container.innerHTML = `
  <div style="
    background: var(--beranda-dv-bg);
    color: var(--beranda-dv-text);
    border: 1px solid var(--beranda-dv-header-border);
    padding: 16px;
    border-radius: 6px;
  ">
    Konten otomatis mengikuti tema
  </div>
`;
```

### Mendengarkan Perubahan Tema (Opsional)

Diperlukan hanya jika extension perlu bereaksi saat tema berubah (misal: update chart atau canvas):

```javascript
// Via storage event
window.addEventListener('storage', (e) => {
  if (e.key === 'darkMode') {
    const isDark = e.newValue === 'true';
    // update tampilan
  }
});

// Atau via MutationObserver
const observer = new MutationObserver(() => {
  const isDark = document.body.classList.contains('dark-mode-grid');
  // update tampilan
});
observer.observe(document.body, { attributes: true, attributeFilter: ['class'] });
// Jangan lupa observer.disconnect() saat panel di-dispose
```

### Larangan

1. **Jangan hard-code warna** — selalu pakai `var(--beranda-dv-*)`
2. **Jangan simpan preferensi tema sendiri** — sumber kebenaran tunggal: `localStorage.darkMode` dan class `dark-mode-grid` di `body`
3. **Jangan ubah class `dark-mode-grid`** pada `body` atau `html` — wewenang sistem utama
4. **Jangan set `data-color-mode`** secara manual — dikelola oleh `beranda.js`

---

## 17. Aturan Baku — Scroll

Extension **dilarang** membuat scroll sendiri di dalam konten sidebar atau panel.

Sistem scroll panel dikelola sepenuhnya oleh dockview scroll engine (`attachDockviewVerticalScroll`).
Scroll container aktual adalah `.beranda-dockview-scroll__body` — bukan elemen extension itu sendiri.

### Larangan

1. **Jangan set `overflow: auto` atau `overflow: scroll`** pada elemen root extension
2. **Jangan set `height: 100%` + `overflow-y: scroll`** pada container utama — konten akan terpotong atau double-scrollbar muncul
3. **Jangan pakai `position: fixed` atau `position: sticky`** untuk header/footer panel — mengganggu layout dockview
4. **Jangan set tinggi eksplisit** (`height: 400px`, dll.) pada wrapper utama — biarkan konten mengalir natural

### Yang Benar

Biarkan konten extension mengalir natural — sistem scroll panel akan menangani sisanya secara otomatis.

```css
/* ✓ Benar — konten mengalir, panel yang scroll */
.my-extension-root {
  padding: 12px;
}

/* ✗ Salah — membuat scroll sendiri */
.my-extension-root {
  height: 100%;
  overflow-y: auto; /* jangan */
}
```

Jika extension butuh area scroll **internal** (misalnya tabel panjang di dalam panel yang lebih besar), batasi tinggi elemen spesifik itu saja — bukan wrapper utama:

```css
/* ✓ Scroll hanya pada tabel dalam panel, bukan seluruh extension */
.my-extension-table-wrap {
  max-height: 300px;
  overflow-y: auto;
}
```

---

## 18. Stylesheet Extension — styles.css & nx bundle

Jika extension Anda memiliki file `styles.css`, jalankan perintah berikut setiap kali menambah atau mengubah file CSS:

```
nx bundle
```

Perintah ini memindai semua stylesheet di folder templates dan mendaftarkannya ke sistem secara otomatis. Tanpa menjalankan `nx bundle`, tampilan extension tidak akan dimuat — style tidak akan aktif meskipun file sudah ada.

### Kapan harus dijalankan

- Pertama kali membuat extension yang punya `styles.css`
- Setelah menambahkan file CSS baru ke extension
- Setelah extension diinstall oleh pengguna lain dan file CSS belum terdaftar

### Cara menjalankan

Buka terminal di aplikasi, lalu ketik:

```
nx bundle
```

Tidak perlu `cd` ke folder tertentu — perintah ini bekerja dari mana saja.

---

## 19. API Publik — Yang Boleh Digunakan Extension

Extension **hanya boleh** mengakses sistem melalui API publik berikut. Semua
tersedia via `window.electronAPI` di dalam file extension Anda.

> **Larangan keras:** Jangan gunakan `window.electronAPI.*` yang tidak ada di
> daftar ini. Fungsi lain di `electronAPI` adalah milik sistem internal dan bisa
> berubah atau dihapus kapan saja tanpa pemberitahuan.
>
> Semua fungsi di bawah ini adalah **stabil** — tidak akan dihapus atau berubah
> signature dalam versi major yang sama. Lihat [Section 21](#21-kebijakan-stabilitas-api)
> untuk detail kebijakan.

### File System

| Fungsi | Keterangan |
|--------|-----------|
| `discoveryReadFile(filePath)` | Baca isi file dari disk |
| `discoveryWriteFile(filePath, content, options)` | Tulis/simpan file ke disk |
| `discoveryCreateFile(dirPath, name)` | Buat file baru kosong |
| `discoveryCreateFolder(dirPath, name)` | Buat folder baru |
| `discoveryDelete(entryPath)` | Hapus file atau folder |
| `discoveryRename(entryPath, newName)` | Ganti nama file/folder |
| `discoveryCopy(srcPath, dstDir)` | Salin file/folder ke direktori tujuan |
| `discoveryMove(srcPath, dstDir)` | Pindahkan file/folder |
| `discoveryReadFolder(folderPath)` | Baca struktur folder (tree) |

```javascript
// Contoh: baca dan tulis file
const content = await window.electronAPI.discoveryReadFile('/path/to/file.js');
await window.electronAPI.discoveryWriteFile('/path/to/file.js', 'isi baru', {});
```

### Git & Extension Management

| Fungsi | Keterangan |
|--------|-----------|
| `developerScanExtensions()` | Pindai ulang folder extensions |
| `developerGitClone(url, token)` | Clone repository Git |
| `developerGitCommitPush(repoPath, token)` | Commit dan push semua perubahan |
| `developerCreateExtension(data)` | Buat scaffold extension baru |
| `developerBundleWorkspaceCss()` | Bundle ulang CSS workspace |

### Database (SQLite3)

```javascript
// type: 'select' | 'first' | 'insert' | 'update' | 'delete' | 'upload'
await window.electronAPI.awaitDispatch({
  endpoint: 'Fetch',
  payload: {
    mode: 'sqlite3',
    type: 'select',
    sql: 'SELECT * FROM items WHERE id = ?',
    bindings: [1],
  }
})
```

### Terminal

| Fungsi | Keterangan |
|--------|-----------|
| `terminalShellExec(payload)` | Jalankan perintah sekali, tunggu selesai |
| `terminalShellStream(payload)` | Jalankan perintah dengan streaming output |
| `terminalShellWrite(payload)` | Kirim input ke shell yang sedang berjalan |
| `terminalShellStop(payload)` | Hentikan proses yang sedang berjalan |
| `terminalFindOpenPort(payload)` | Cari port yang belum terpakai |
| `terminalCheckPort(payload)` | Cek apakah port terpakai |

```javascript
// Contoh: jalankan perintah dan baca output
const result = await window.electronAPI.terminalShellExec({
  command: 'node --version',
  cwd: '/path/to/project',
});
console.log(result.stdout); // 'v20.x.x'
```

### Window

| Fungsi | Keterangan |
|--------|-----------|
| `openRouteWindow(payload)` | Buka route SPA NxCode di jendela baru |
| `openWebWindow(payload)` | Buka URL eksternal di jendela baru |
| `openNodeServerWindow(payload)` | Buka localhost server di jendela baru |
| `reloadWindow()` | Reload jendela saat ini |

> Lihat [Section 20](#20-multi-window-buka-jendela-baru-dari-extension) untuk contoh lengkap dan detail parameter.

### Utilitas

| Fungsi | Keterangan |
|--------|-----------|
| `fetchUrl(payload)` | Fetch URL publik dari main process (tanpa CORS) |
| `checkInternet()` | Cek koneksi internet — return `{ online: boolean }` |
| `getAppRoot()` | Path root instalasi aplikasi |
| `openExternal(path)` | Buka file atau URL di aplikasi default OS |
| `writeClipboardText(text)` | Tulis teks ke clipboard |
| `readClipboardText()` | Baca teks dari clipboard |
| `getDeviceId()` | Device ID unik (SHA-256 dari MAC + hostname) |
| `getAppId()` | Nama aplikasi dari package.json |

```javascript
// Contoh: cek internet sebelum fetch data
const { online } = await window.electronAPI.checkInternet();
if (!online) {
  container.innerHTML = '<p>Tidak ada koneksi internet.</p>';
  return;
}
const result = await window.electronAPI.fetchUrl({ url: 'https://api.example.com/data' });
```

### Simpan Data Extension

```javascript
import {
  setDeveloperData,
  getDeveloperData,
  getAllDeveloperData,
  deleteDeveloperData,
} from '../extensions.js';

await setDeveloperData('myext_key', { value: 123 });
const data = await getDeveloperData('myext_key');
await deleteDeveloperData('myext_key');
```

> Gunakan key yang diawali ID extension Anda agar tidak konflik dengan extension
> lain. Contoh: `myextension_config`, bukan `config`.

### Online Guard — Tampilkan Banner Offline Otomatis

Untuk fitur yang membutuhkan internet, gunakan helper `requiresOnline` agar
banner offline muncul otomatis tanpa perlu implementasi sendiri:

```javascript
import { requiresOnline } from '../utils/online-guard.js';

export async function renderPanel(container, config) {
  // Cek koneksi — jika offline, banner tampil otomatis dan fungsi return false
  const ok = await requiresOnline(container, 'Nama Fitur Anda');
  if (!ok) return;

  // ... lanjutkan render konten normal
  container.innerHTML = '<p>Konten yang butuh internet</p>';
}
```

Banner otomatis hilang dan panel di-refresh saat koneksi pulih (retry tiap 10 detik).

---

## 20. Multi-Window — Buka Jendela Baru dari Extension

Extension dapat membuka jendela Electron terpisah menggunakan tiga fungsi window API.
Semua fungsi ini aman dipakai dari `sidebar.js` maupun `panel.js`.

---

### `openRouteWindow(payload)` — Buka Route SPA di Jendela Baru

Membuka halaman route internal NxCode (Single Page Application) di jendela Electron baru.
Gunakan ini untuk membuka panel atau layar NxCode di window tersendiri — misalnya
form besar, preview, atau wizard multi-langkah yang lebih nyaman di layar penuh.

```javascript
// Bentuk string — cukup path route
await window.electronAPI.openRouteWindow('/workspace/architect');

// Bentuk objek — dengan opsi tambahan
await window.electronAPI.openRouteWindow({
  routePath: '/workspace/canonical',
  layout: 'minimal',      // opsional: hilangkan sidebar/titlebar
  handoffId: 'myext-123', // opsional: ID untuk identifikasi jendela
});
```

| Field | Tipe | Keterangan |
|-------|------|-----------|
| `routePath` | `string` | Path SPA (contoh: `/workspace/canonical`) |
| `layout` | `string` | `'default'` (lengkap) atau `'minimal'` (tanpa chrome) |
| `handoffId` | `string` | ID unik untuk jendela — pakai untuk koordinasi antar window |

**Kapan pakai:** Konten internal NxCode, form wizard panjang, panel yang perlu di-expand ke layar penuh.

---

### `openWebWindow(payload)` — Buka URL Eksternal di Jendela Baru

Membuka URL web publik di jendela Electron baru (bukan browser sistem).
Konten URL dimuat dalam WebView yang di-sandbox.

```javascript
// Bentuk string
await window.electronAPI.openWebWindow('https://docs.example.com');

// Bentuk objek
await window.electronAPI.openWebWindow({
  url: 'https://docs.example.com/api-reference',
  title: 'API Reference',   // opsional: judul jendela
  width: 1024,              // opsional: lebar jendela (px)
  height: 768,              // opsional: tinggi jendela (px)
});
```

| Field | Tipe | Keterangan |
|-------|------|-----------|
| `url` | `string` | URL https:// yang akan dibuka |
| `title` | `string` | Judul titlebar jendela |
| `width` / `height` | `number` | Ukuran jendela (default: 1200 × 800) |

**Kapan pakai:** Dokumentasi eksternal, OAuth flow, preview URL publik, iframe yang butuh jendela terpisah.

---

### `openNodeServerWindow(payload)` — Buka Server Localhost

Membuka server Node.js/PHP lokal (localhost) di jendela Electron baru.
Berguna untuk preview hasil build atau dev server yang sudah berjalan.

```javascript
await window.electronAPI.openNodeServerWindow({
  url: 'http://localhost:3000',
  title: 'Preview App',
});
```

**Kapan pakai:** Preview hasil build Vite/React/Next, PHP server lokal, port forwarding.

---

### Contoh Lengkap — Tombol "Buka di Jendela Baru"

```javascript
// panel.js
export async function renderPanel(container, config) {
  container.innerHTML = `
    <div style="padding: 16px;">
      <h3>My Extension Panel</h3>
      <button type="button" id="btn-open-docs">Buka Dokumentasi</button>
      <button type="button" id="btn-open-preview">Preview di Window Baru</button>
    </div>
  `;

  container.querySelector('#btn-open-docs').addEventListener('click', async () => {
    await window.electronAPI.openWebWindow({
      url: 'https://docs.myextension.com',
      title: 'My Extension Docs',
      width: 1100,
      height: 700,
    });
  });

  container.querySelector('#btn-open-preview').addEventListener('click', async () => {
    await window.electronAPI.openNodeServerWindow({
      url: 'http://localhost:4000',
      title: 'Preview',
    });
  });
}
```

---

### Catatan Penting

1. **`openWebWindow` hanya untuk HTTPS** — URL `http://` non-localhost diblokir.
2. **Jangan buka `file://` path** — pakai `openExternal` untuk buka file di OS, bukan di window Electron.
3. **Jendela baru berdiri sendiri** — tidak berbagi state JavaScript dengan jendela utama. Koordinasi data hanya via IPC atau localStorage.
4. **Tidak perlu dispose manual** — jendela ditutup oleh user, tidak ada leak.

---

## 21. Kebijakan Stabilitas API

Semua fungsi yang terdaftar di **Section 19 (API Publik)** README ini adalah **API stabil**.

### Garansi

- Fungsi-fungsi di section 19 **tidak akan dihapus atau berubah signature** selama dalam versi major yang sama.
- Breaking change hanya boleh terjadi di versi major baru, dan akan diumumkan minimal 2 rilis sebelumnya.
- Penambahan fungsi baru **tidak dianggap breaking change**.

### Status Per Fungsi

| Status | Artinya |
|--------|---------|
| *(tidak ada label)* | Stabil — aman dipakai extension |
| `[deprecated]` | Masih jalan tapi akan dihapus di versi major berikutnya |
| `[internal]` | Bukan API publik — jangan dipakai extension, bisa berubah kapan saja |

### Fungsi yang TIDAK Boleh Dipakai Extension

Fungsi di luar section 19 adalah **internal sistem** dan tidak memiliki garansi stabilitas:

```javascript
// Contoh fungsi internal — JANGAN dipakai di extension
window.electronAPI.buildMobileFrameFromContent(...)  // [internal]
window.electronAPI.lmStudioChatCompletion(...)        // [internal]
window.electronAPI.phpServerStart(...)                // [internal]
window.electronAPI.remotServerDeployFile(...)         // [internal]
window.electronAPI.dbConnectionsList(...)             // [internal]
```

### Cara Melaporkan Breaking Change

Jika update NxCode merusak extension Anda, buka issue di repository NxCode dengan:
- Fungsi yang berubah
- Versi NxCode sebelum dan sesudah update
- Pesan error yang muncul

---

## 22. Troubleshooting

**Extension ditolak — README.md tidak ditemukan?**
- Setiap extension wajib menyertakan `README.md` di root folder repo
- Commit dan push ke repo, lalu coba install ulang

**Clone gagal — repo tidak ditemukan?**
- Pastikan URL benar dan repo sudah di-push
- Untuk repo private: gunakan URL dengan Access Token

**Extension ditolak — ID konflik?**
- Ubah field `id` di `package.json` menjadi nilai yang unik
- Commit, push, lalu install ulang

**Extension tidak muncul di Extensions panel setelah clone?**
- Pastikan `viewId` sama persis dengan nama folder repo
- Pastikan `id` di `index.js` sama dengan `viewId`
- Reload aplikasi jika perlu

**Development Mode — perubahan file tidak terlihat otomatis?**
- Pastikan panel extension sedang terbuka (klik ikon di edge kanan)
- Pastikan file sudah disimpan (Ctrl+S)
- Pastikan `index.js` extension menggunakan pola `_loadFresh` dengan Blob URL
- Pastikan `sidebar.js` / `panel.js` tidak punya `import` statis di level atas file

**`nx dev` — Working directory tidak ditemukan?**
- Jalankan `cd <folder>` dulu sebelum `nx dev`
- Contoh: `cd D:\projects\my-workspace` lalu `nx dev`

**`nx dev` — Gagal mengunduh template dari GitHub?**
- Pastikan koneksi internet aktif
- Pastikan Git terinstall di sistem
