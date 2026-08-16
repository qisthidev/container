# ObrStack — Spesifikasi Detail UI untuk `apple/container`

> [!NOTE]
> Dokumen ini adalah **proposal/spesifikasi desain** untuk aplikasi GUI native macOS bernama **ObrStack**, yang mengelola container dari proyek [`apple/container`](https://github.com/apple/container) secara native. Dokumen ini bukan dokumentasi fitur yang sudah ada.

## Daftar Isi

1. [Ringkasan](#1-ringkasan)
2. [Tujuan & Non-Tujuan](#2-tujuan--non-tujuan)
3. [Persona Pengguna](#3-persona-pengguna)
4. [Arsitektur Teknis](#4-arsitektur-teknis)
5. [Model Navigasi & Struktur Aplikasi](#5-model-navigasi--struktur-aplikasi)
6. [Spesifikasi Fitur per Modul](#6-spesifikasi-fitur-per-modul)
   - 6.1 [Dashboard & System](#61-dashboard--system)
   - 6.2 [Containers](#62-containers)
   - 6.3 [Images](#63-images)
   - 6.4 [Builder & Build](#64-builder--build)
   - 6.5 [Networks](#65-networks)
   - 6.6 [Volumes](#66-volumes)
   - 6.7 [Registries](#67-registries)
   - 6.8 [Machines](#68-machines)
   - 6.9 [Kubernetes (k8s)](#69-kubernetes-k8s)
   - 6.10 [Settings](#610-settings)
7. [Spesifikasi Komponen UI Bersama](#7-spesifikasi-komponen-ui-bersama)
8. [Pemetaan API Client → UI](#8-pemetaan-api-client--ui)
9. [Penanganan Error & State](#9-penanganan-error--state)
10. [Keamanan & Privasi](#10-keamanan--privasi)
11. [Aksesibilitas, Lokalisasi & Keyboard](#11-aksesibilitas-lokalisasi--keyboard)
12. [Kebutuhan Non-Fungsional](#12-kebutuhan-non-fungsional)
13. [Distribusi & Notarisasi](#13-distribusi--notarisasi)
14. [Tahapan Rilis (Roadmap)](#14-tahapan-rilis-roadmap)
15. [Metrik Keberhasilan](#15-metrik-keberhasilan)

---

## 1. Ringkasan

**ObrStack** adalah aplikasi desktop macOS native (SwiftUI + AppKit interop) yang menyediakan antarmuka grafis penuh untuk mengelola seluruh siklus hidup container yang dijalankan oleh `apple/container`: container, image, builder, network, volume, registry, machine virtual, cluster Kubernetes lokal, dan layanan sistem `container` itu sendiri.

Prinsip desain utama:

- **Native-first**: Mengikuti [macOS Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) — sidebar navigation, toolbar, contextual menu, drag & drop, Spotlight integration, Quick Look, Touch Bar (opsional), dan keyboard shortcut standar macOS.
- **Paritas CLI**: Setiap kapabilitas CLI `container` (lihat [command-reference.md](./command-reference.md)) memiliki padanan UI; CLI tetap menjadi sumber kebenaran fitur.
- **Bukan wrapper proses**: ObrStack **tidak** menjalankan proses CLI `container` sebagai subprocess. Aplikasi berkomunikasi langsung dengan `container-apiserver` melalui XPC menggunakan client library Swift yang sama dengan CLI (`ContainerAPIService`/`ContainerAPIClient`), sehingga operasi bersifat async, type-safe, dan dapat di-stream (logs, stats, progress).
- **Satu arsitektur data**: Model Swift (`ContainerSnapshot`, `ContainerStats`, `ImageResource`, `NetworkResource`, `VolumeConfiguration`, `SystemHealth`, dst.) dipakai langsung sebagai sumber data UI melalui lapisan Observable/ViewModel.

## 2. Tujuan & Non-Tujuan

### 2.1 Tujuan

1. Menyediakan GUI lengkap untuk seluruh command group CLI: `run`, `build`, `container`, `image`, `builder`, `network`, `volume`, `registry`, `machine`, `system`, `k8s`.
2. Observabilitas real-time: streaming logs, live stats (CPU/mem/net/IO), status service.
3. Menurunkan barrier entry: wizard pembuatan container, template run configuration, deteksi error dengan saran perbaikan.
4. Integrasi ekosistem macOS: Keychain untuk kredensial registry, unified logging, launchd status, notifikasi, Finder share extension, Dock badge.
5. Tetap bekerja berdampingan dengan CLI — state dibaca dari apiserver yang sama, sehingga aksi di CLI langsung terlihat di UI (polling/observer).

### 2.2 Non-Tujuan (fase awal)

- Bukan orkestrator multi-host / remote daemon (hanya apiserver lokal di Mac pengguna).
- Bukan pengganti Docker Desktop untuk engine Docker; ObrStack khusus untuk `apple/container`.
- Tidak menyediakan editor Dockerfile berfitur IDE (cukup pemilihan context + build arguments; editor tetap domain editor eksternal).
- Tidak mengelola container di macOS < versi minimum yang didukung `container` (lihat §4.4).

## 3. Persona Pengguna

| Persona | Deskripsi | Kebutuhan utama |
| --- | --- | --- |
| **Backend dev** | Mengembangkan service di Mac, butuh environment mirip produksi | Run/stop cepat, port publish, env/secret, logs, exec shell |
| **DevOps / Platform engineer** | Menyiapkan image & cluster lokal, uji manifest k8s | Build image, push registry, k8s cluster, networks, system df |
| **Mobile/mac dev** | Sesekali pakai container untuk tool (mis. `postgres`, `redis`) | One-click run dari template, status di menu bar |
| **Pengguna awam container** | Baru belajar container di Mac | Wizard berbahasa sederhana, dokumentasi inline, error yang menjelaskan |

## 4. Arsitektur Teknis

### 4.1 Stack

| Lapisan | Teknologi |
| --- | --- |
| UI | SwiftUI (macOS 26 SDK), AppKit interop untuk terminal & text view performa tinggi |
| Konkurensi | Swift Concurrency (`async/await`, `AsyncStream`, `Actor`) |
| Komunikasi service | XPC melalui client library `container` (`Sources/Services/ContainerAPIService/Client` — `ContainerClient`, `ClientImage`, `NetworkClient`, `ClientVolume`, `ClientHealthCheck`, `ClientKernel`, `ClientDiskUsage`) |
| Terminal (exec) | [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) atau NSView terminal internal (PTY via `container exec -t` API `createProcess`) |
| Charts (stats) | Swift Charts |
| Kredensial | Keychain Services (sama dengan `container registry login`) |
| Logging | OSLog / unified logging, subsystem `com.obrstack.app` |
| Dependensi SwiftPM | `apple/container` (client API), `apple/containerization` (tipe OCI), SwiftTerm |

### 4.2 Diagram komponen

```
┌────────────────────────────────────────────────────────────┐
│                      ObrStack.app                          │
│ ┌──────────────┐  ┌───────────────┐  ┌───────────────────┐ │
│ │  SwiftUI     │  │  ViewModels   │  │  Services Layer   │ │
│ │  Views       │→ │  (@Observable)│→ │  (actors, async)  │ │
│ └──────────────┘  └───────────────┘  └────────┬──────────┘ │
└───────────────────────────────────────────────┼────────────┘
                                                │ XPC
┌───────────────────────────────────────────────┼───────────┐
│              container-apiserver (launchd)    │           │
│  ┌────────────────┐ ┌─────────────────┐ ┌─────▼─────────┐ │
│  │container-core- │ │container-network│ │container-    │  │
│  │images          │ │-vmnet           │ │runtime-linux │  │
│  └────────────────┘ └─────────────────┘ └──────────────┘  │
└───────────────────────────────────────────────────────────┘
```

### 4.3 Lapisan Services (internal app)

Setiap domain dibungkus dalam satu `actor` service agar thread-safe dan mudah diuji:

- `SystemService` → start/stop/status/version/df/logs, health check (`ClientHealthCheck.ping`), kernel, DNS domain, properti.
- `ContainerService` → CRUD container (`create`, `list`, `get`, `bootstrap`, `stop`, `kill`, `delete`), `logs`, `dial`, `copyIn/copyOut`, `stats`, `export`, `createProcess` (exec).
- `ImageService` → list/pull/push/tag/delete/prune/save/load/inspect, `unpack`, progress streaming (`ProgressUpdateHandler` → `AsyncStream<ProgressEvent>`).
- `BuilderService` → start/status/stop/delete builder.
- `NetworkService`, `VolumeService`, `RegistryService`, `MachineService`, `K8sService`.

ViewModel memegang state UI (`@Observable`), menerjemahkan `AsyncStream` dari service menjadi state yang bisa dirender, dan meneruskan aksi pengguna ke service.

### 4.4 Kebutuhan sistem

- macOS 26 atau lebih baru (mengikuti dukungan resmi `container`; fitur `network`/`machine` menuntut macOS 26+, UI harus mendeteksi dan menyembunyikan/menonaktifkan fitur yang tidak tersedia di versi macOS pengguna).
- Apple silicon.
- `container` terinstal (installer resmi) — ObrStack memverifikasi keberadaan `/usr/local/bin/container` + apiserver saat first launch, dan memandu instalasi bila belum ada.

### 4.5 Deteksi & sinkronisasi state eksternal

Karena CLI dan ObrStack berbagi apiserver yang sama:

- ViewModel melakukan **polling adaptif**: daftar container/image di-refresh tiap 2 detik saat window aktif dan ada container running; 10 detik saat idle; pause saat window tidak visible.
- Setiap aksi UI memicu refresh langsung (optimistic UI + rollback bila gagal).
- Perubahan versi apiserver (upgrade/downgrade `container`) dideteksi via `SystemHealth.apiServerVersion`; jika berubah, UI memuat ulang capabilities.

## 5. Model Navigasi & Struktur Aplikasi

### 5.1 Layout utama (`NavigationSplitView`)

```
┌──────────────────────────────────────────────────────────────┐
│ Toolbar: [▶ Start System] [Search ⌘F] [+ New ▾] [View ▾]     │
├────────────┬─────────────────────────────────────────────────┤
│ Sidebar    │  Content area                                   │
│ ─────────  │                                                 │
│ Dashboard  │  (berganti sesuai sidebar selection)            │
│ Containers │                                                 │
│ Images     │                                                 │
│ Builder    │                                                 │
│ Networks   │                                                 │
│ Volumes    │                                                 │
│ Registries │                                                 │
│ Machines   │                                                 │
│ Kubernetes │                                                 │
│ ─────────  │                                                 │
│ Settings   │                                                 │
├────────────┴─────────────────────────────────────────────────┤
│ Status bar: ● system running · 3 containers · v0.x.y         │
└──────────────────────────────────────────────────────────────┘
```

- **Badge count** pada item sidebar (jumlah container running, jumlah image, dst.).
- Sidebar section dapat diciutkan; item Machines/Kubernetes otomatis disembunyikan di macOS yang tidak mendukung.
- `+ New ▾` menu: New Container, New Image Pull, New Build, New Network, New Volume, New Machine, New Cluster — membuka sheet wizard terkait.

### 5.2 Menu bar extra (opsional, dapat dimatikan)

Ikon menu bar menampilkan: status system (●/○), daftar container running dengan aksi Start/Stop/Logs, indikator build/pull aktif, dan shortcut "Open ObrStack".

### 5.3 Window tambahan

- **Log Viewer window** terpisah per container (dapat lebih dari satu).
- **Terminal window** untuk `exec` shell.
- **Activity window** (⌘0): daftar semua task background (pull, push, build, export) dengan progress bar, dapat dibatalkan (bila API mendukung) dan disalin log-nya.

## 6. Spesifikasi Fitur per Modul

### 6.1 Dashboard & System

**Tujuan**: satu layar untuk kesehatan keseluruhan `container`.

**Komponen:**

1. **Hero status card**: state apiserver (`running` / `stopped` / `unregistered`) dengan tombol Start/Stop (padanan `container system start/stop`). Menampilkan `apiServerVersion`, `apiServerCommit`, `apiServerBuild` dari `SystemHealth`.
2. **Resource usage cards** (padanan `container system df`): total ukuran images, containers, volumes, builder cache + tombol **Reclaim** (menjalankan prune dengan konfirmasi).
3. **Live aggregate stats**: ringkasan CPU/mem seluruh container running (agregasi `ContainerStats`).
4. **Quick actions**: Pull image…, Run image…, Open tutorial (membuka docs).
5. **System info panel**: app root, install root, log root; tombol "Open Logs Folder" (Finder) dan "Copy Diagnostics" (padanan alur [bug-report-how-to.md](./bug-report-how-to.md)).
6. **Kernel & DNS management** (tab di Settings atau dashboard advanced):
   - Kernel saat ini + tombol **Set Kernel…** (`container system kernel set`) dengan file picker.
   - Daftar DNS domain lokal (`container system dns list/create/delete`) dalam tabel dengan form tambah domain.
   - Properti sistem (`container system property list`) dalam tabel key-value read-only dengan tombol refresh.
7. **System logs**: viewer streaming `container system logs` dengan filter level dan search.

**State kosong (system stopped)**: ilustrasi + tombol besar "Start Container System" + penjelasan singkat apa yang dilakukan perintah tersebut (launchd agent).

### 6.2 Containers

#### 6.2.1 Daftar container (padanan `container list`)

- **Tabel** dengan kolom: Status (ikon ●), Name/ID, Image, Ports, Networks, CPU%, Memory, Uptime/Started, Labels. Kolom dapat di-show/hide dan di-sort.
- **Filter bar**: All / Running / Stopped; search by name/image/label; filter chip per network dan per image.
- **Toggle format**: tabel atau grid card.
- **Context menu & toolbar actions** (mengikuti state container):
  - Start (`container start`), Stop… (`container stop` dengan sheet opsi `--time`/`--signal`), Kill (`container kill` dengan pilihan signal), Restart (stop+start berurutan), Delete… (`container delete`, dengan opsi force + peringatan bila running).
  - Logs…, Exec Shell, Inspect, Stats, Copy Files…, Export…, Duplicate (create baru dari konfigurasi yang sama).

#### 6.2.2 Detail container (halaman detail saat row dipilih)

Tab-based:

1. **Overview**: status besar + tombol aksi utama; metadata (ID, image digest, platform, runtime handler, creation date, started date, stop signal); daftar published ports (klik → buka di browser `http://localhost:hostPort`); mount/volume list; network attachment + IP; labels; sysctl.
2. **Logs**: live streaming (`ContainerClient.logs` → `AsyncStream<String>`), pilihan stdout/stderr/both, search, wrap toggle, timestamps toggle, auto-scroll lock, export ke file, copy selection. Buffer maks 10.000 baris dengan virtualisasi list.
3. **Terminal (Exec)**: daftar process berjalan + form command (default `/bin/sh`, pilihan user, workdir, env tambahan, TTY on) → membuka terminal window (padanan `container exec -it`). Mendukung multi-session tab.
4. **Stats**: Swift Charts live (interval 1 detik): memory usage vs limit, CPU% (dihitung dari delta `cpuUsageUsec`), network RX/TX bytes/s, block IO read/write bytes/s, jumlah proses. Tombol pause/resume stream.
5. **Files**: browser dua panel sederhana untuk `copyIn`/`copyOut` (padanan `container copy`): drag file dari Finder ke panel container (copyIn) dan sebaliknya (copyOut ke folder yang dipilih). Path text field dengan autocomplete umum (`/`, `/tmp`, `/app`).
6. **Inspect**: JSON `container inspect` yang di-render sebagai outline tree yang bisa dilipat + tombol "Copy as JSON".

#### 6.2.3 Create/Run wizard (padanan `container create` / `container run`)

Sheet multi-langkah (dapat dilompati via mode "Quick Run"):

1. **Image**: field image reference dengan autocomplete dari image lokal + tombol Pull jika belum ada; pilihan platform (`--platform`/`--os`/`--arch`) bila multi-platform; toggle Rosetta (`--rosetta`, hanya amd64).
2. **General**: name (`--name`, auto-generate gaya Docker bila kosong), command & arguments, entrypoint override, working dir, user/uid/gid, detach (`-d`), auto-remove (`--rm`), init process (`--init`), init image custom.
3. **Environment**: tabel env vars (key=value) + import dari file `.env` (`--env-file`) dengan preview; toggle inherit host env per key.
4. **Resources**: slider/stepper CPU (`-c`) dan memory (`-m` dengan unit), shm-size, storage limit, ulimit editor (tabel type/soft/hard).
5. **Network**: pilihan network (dropdown dari `NetworkClient.list`, dengan opsi MAC/MTU), published ports editor (host IP, host port, container port, protocol tcp/udp) dengan validasi konflik port, DNS (nameserver/domain/search/options), `--no-dns`, publish socket.
6. **Storage**: mounts editor — volume (`-v` dari named volume), bind mount host path (file picker), tmpfs, read-only rootfs toggle, masked/readonly paths (experimental, diberi label).
7. **Security & advanced**: capabilities add/drop (multi-select dengan daftar capability umum), read-only paths, masked paths, labels editor, sysctls, virtualization toggle, SSH agent forwarding (`--ssh`), custom kernel (`-k`), runtime handler, scheme registry.
8. **Review**: ringkasan seluruh konfigurasi + preview perintah CLI ekuivalen (edukasi) → tombol **Create** atau **Create & Run**.

Template: pengguna dapat menyimpan konfigurasi sebagai **Template** (tersimpan di `~/Library/Application Support/ObrStack/templates.json`) dan menjalankannya kembali dengan satu klik; template bawaan: `nginx`, `postgres`, `redis`.

#### 6.2.4 Bulk actions & prune

- Multi-select → Start/Stop/Delete massal dengan ringkasan konfirmasi.
- **Prune** (`container prune`) dengan sheet yang menampilkan estimasi reclaim.

### 6.3 Images

#### 6.3.1 Daftar image (`container image list`)

- Tabel: Name:Tag, Digest (pendek), Size, OS/Arch (multi-platform ditampilkan sebagai chip), Created, In-use (badge bila dipakai container).
- Grouping opsional per repository; sort by size/date/name; filter dangling; search.
- Context menu: Run…, Pull (refresh), Push…, Tag…, Save…, Delete…, Inspect, Copy Digest.

#### 6.3.2 Pull / Push

- **Pull sheet**: field reference (dengan contoh format), pilihan registry dari daftar login (`registry list`), platform selector, scheme (auto/http/https) dengan tooltip perilaku auto, max concurrent downloads; progress per-layer (bar + bytes) via `ProgressUpdateHandler`; tombol cancel.
- **Push sheet**: mirror dari pull, dengan pemilihan platform spesifik atau semua.

#### 6.3.3 Detail image

- Overview: referensi penuh, digest, ukuran per layer (stacked bar), platform yang tersedia, config (entrypoint, cmd, env, exposed ports, workdir, user) dari manifest/config OCI.
- Layers: daftar layer dengan ukuran & perintah pembuat (dari history config).
- Inspect: JSON viewer seperti di container.
- Actions: Tag…, Save to tar… (`image save` dengan save panel), Delete, Prune dangling (`image prune`), Load… (`image load` via open panel + progress).

### 6.4 Builder & Build

- **Builder status card** (`builder status`): state, resource (CPU/mem builder), ukuran cache; tombol Start/Stop/Delete (`builder start/stop/delete`) dengan konfirmasi delete.
- **New Build wizard** (`container build`):
  1. Context dir (file picker) + Dockerfile path (default `Dockerfile`, auto-detect alternatif).
  2. Tag editor (multi-tag), build-args table, target stage, platform selector (multi-platform build), no-cache toggle, progress mode.
  3. Review + tombol Build.
- **Build console**: streaming output build dengan tampilan per-step (expanded/collapsed), indikator cache hit, durasi per step, error highlighting, tombol "Reveal image" setelah sukses.
- Riwayat build lokal (metadata disimpan app-side): waktu, tag, durasi, sukses/gagal, link ke log.

### 6.5 Networks

> Hanya macOS 26+. Di bawah itu, section menampilkan penjelasan keterbatasan (merujuk [technical-overview.md](./technical-overview.md)).

- Tabel network (`network list`): Name, Subnet/CIDR, jumlah container terhubung, Status.
- **Create sheet** (`network create`): name, subnet (dengan validasi CIDR), gateway opsional, labels.
- Detail network: daftar container terhubung (nama, IP, MAC, MTU), diagram topologi sederhana (node container + edges ke network), Inspect JSON, Delete (dengan peringatan bila masih dipakai), Prune.

### 6.6 Volumes

- Tabel volume (`volume list`): Name, Driver, Size (`volumeDiskUsage`), In-use, Created.
- **Create sheet** (`volume create`): name, driver (default), labels, opsi driver (key=value table).
- Detail: mount point info, daftar container yang memakai, size chart, Inspect JSON, Delete (guard bila in-use), Prune dengan estimasi reclaim.

### 6.7 Registries

- Tabel registry login (`registry list`): Host, Username, tombol Logout per baris.
- **Login sheet** (`registry login`): host (dropdown umum: Docker Hub, ghcr.io, ECR, GCR, custom), username, password (secure field), tombol test connection; kredensial disimpan via mekanisme yang sama dengan CLI (Keychain) sehingga interoperabel.
- Indikator keamanan: badge "http" merah untuk registry insecure sesuai aturan `--scheme auto`.
- Dari detail registry: daftar image lokal yang berasal dari host tersebut + quick push/pull.

### 6.8 Machines

> Mengelola VM/container-machine (`container machine *`) — availability mengikuti versi `container` terinstal; UI mendeteksi via capabilities.

- Tabel machine (`machine list`): Name, Status, CPUs, Memory, Storage, Default (badge).
- **Create wizard** (`machine create`): name, image/kernel, CPU, memory, disk, network; **Run sheet** untuk run sekali jalan (`machine run`).
- Detail: Inspect JSON, Logs viewer (`machine logs`), Stop, Delete, **Set resources…** (`machine set` — edit CPU/mem/storage), **Set as Default** (`machine set-default`).

### 6.9 Kubernetes (k8s)

- Tabel cluster (`k8s list`): Name, Status, Node count, Version.
- **Create wizard** (`k8s create`): name, jumlah node/resources, versi image k8s; progress provisioning per node.
- Detail cluster:
  - Status node + tombol Start (`k8s start`), Delete (`k8s delete`).
  - **Load image…** (`k8s load-image`): pilih image lokal → push ke cluster dengan progress.
  - **Write kubeconfig…** (`k8s write-config`): save panel, dengan opsi merge ke `~/.kube/config` (konfirmasi backup) + tombol "Open in Terminal" (`kubectl get nodes` siap jalan).
- Guard: seluruh section disembunyikan bila plugin k8s tidak tersedia pada instalasi `container` pengguna.

### 6.10 Settings

- **General**: launch at login (SMAppService), menu bar icon toggle, interval refresh, format ukuran (binary/decimal), tema (system/light/dark).
- **System**: prefix launchd (`--prefix`, default `com.apple.container.`), kernel default, DNS default domain.
- **Registries**: shortcut ke modul registries.
- **Templates**: kelola run templates.
- **Advanced**: log level app, "Send anonymous usage diagnostics" (opt-in), tombol Reset app state.
- **About**: versi ObrStack, versi `container` terdeteksi, link dokumentasi & repo.

## 7. Spesifikasi Komponen UI Bersama

| Komponen | Spesifikasi |
| --- | --- |
| **StatusDot** | ● hijau=running, abu=stopped, kuning=stopping/transisi, merah=error; dengan label aksesibilitas. |
| **ResourceGauge** | Bar CPU/Mem dengan warna bertingkat (<70% hijau, <90% kuning, ≥90% merah) + nilai numerik monospaced. |
| **ProgressTaskRow** | Untuk Activity window: judul, progress bar indeterminate/determinate, bytes transferred, tombol cancel, eta. |
| **LogView** | NSTextView-backed (AppKit) untuk throughput tinggi: virtualized, search highlight, filter stream, timestamp toggle, follow mode. |
| **JSONInspector** | Outline tree collapsible, syntax highlight, copy node path/value, expand/collapse all. |
| **KeyValueEditor** | Tabel dua kolom dengan validasi duplikat key, import/paste dari teks `KEY=VALUE`. |
| **PortMappingEditor** | Baris [hostIP][hostPort]→[containerPort][/proto], validasi range 1–65535 & duplikasi, test "port available" di host. |
| **ConfirmSheet** | Semua aksi destruktif (delete, prune, stop banyak) wajib sheet konfirmasi dengan ringkasan objek terdampak; aksi delete memerlukan penekanan tombol bukan default-focused. |
| **ErrorBanner** | Inline banner dengan pesan error manusiawi + tombol "Details" (error teknis + saran remediation) + "Copy". |
| **EmptyState** | Ilustrasi SF Symbols + kalimat penjelasan + tombol aksi utama. |

## 8. Pemetaan API Client → UI

| UI Action | Client API (sumber: `Sources/Services/ContainerAPIService/Client`) |
| --- | --- |
| System status/health | `ClientHealthCheck.ping()` → `SystemHealth` |
| List container | `ContainerClient.list(filters:)` → `[ContainerSnapshot]` |
| Create/Run container | `ContainerClient.create(configuration:)` + `bootstrap(id:)` |
| Start/Stop/Kill/Delete | `bootstrap` / `stop(id:opts:)` / `kill(id:signal:)` / `delete(id:force:)` |
| Logs streaming | `ContainerClient.logs(id:)` → `[FileHandle]` dibaca sebagai `AsyncStream` |
| Exec terminal | `ContainerClient.createProcess(id:...)` dengan TTY |
| Stats live | polling `ContainerClient.stats(id:)` → `ContainerStats` (memory, cpu µs, net rx/tx, block io, numProcesses) |
| Copy files | `ContainerClient.copyIn/copyOut` |
| Export | `ContainerClient.export(id:archive:)` |
| Disk usage | `ContainerClient.diskUsage(id:)`, `ClientDiskUsage` (system df) |
| Images | `ClientImage` (index/manifest/config/push/tag/unpack/delete/save/load) |
| Networks | `NetworkClient.create/list/get/delete` |
| Volumes | `ClientVolume.create/delete/list/inspect/volumeDiskUsage` |
| Kernel | `ClientKernel` |

Semua pemanggilan dibungkus service actor (§4.3) dengan timeout default, retry ringan untuk error transien XPC, dan pembatalan via `Task` cancellation.

## 9. Penanganan Error & State

1. **System not running**: seluruh modul (kecuali Dashboard/Settings) menampilkan empty state dengan tombol Start; tidak ada crash/error dialog.
2. **XPC invalidated / apiserver crash**: banner persistent "Connection to container services lost" + auto-reconnect backoff (1s→30s maks) + indikator reconnecting.
3. **Aksi gagal** (mis. delete container running tanpa force): ErrorBanner dengan pesan dari `ContainerizationError`, diterjemahkan ke bahasa manusiawi + saran ("Container sedang berjalan — stop dulu atau gunakan force").
4. **Konflik input**: validasi form real-time (port range, CIDR, nama tidak valid, resource melebihi kapasitas host) — tombol submit disabled sampai valid.
5. **Partial failure pada bulk action**: sheet hasil dengan daftar sukses/gagal per item dan alasan.
6. **Offline registry**: pull/push error menampilkan status HTTP + saran (cek login, cek scheme http/https).

## 10. Keamanan & Privasi

- **Sandbox & entitlements**: app tidak perlu akses Virtualization framework langsung (semua lewat apiserver); hanya butuh network client entitlement bila sandboxed. Distribusi direct (non-App-Store) memungkinkan XPC ke launchd agent.
- **Kredensial**: tidak pernah disimpan oleh ObrStack sendiri — delegasi penuh ke Keychain melalui implementasi CLI; app tidak membaca nilai password setelah login.
- **Tanda tangan & notarisasi**: wajib Developer ID + notarization + hardened runtime; auto-update via Sparkle (ed25519) atau installer pkg mengikuti pola `update-container.sh`.
- **Konfirmasi destruktif**: semua delete/prune/stop dengan ringkasan dampak (§7 ConfirmSheet).
- **Privasi data**: mount host hanya atas pilihan pengguna; dialog bind mount menjelaskan risiko membagikan folder host (sejalan prinsip privacy pada [technical-overview.md](./technical-overview.md)).
- **Logs**: tidak ada telemetry default; diagnostics opt-in dan selalu dapat direview sebelum dikirim.

## 11. Aksesibilitas, Lokalisasi & Keyboard

- **VoiceOver**: seluruh kontrol memiliki label & hint; tabel mendukung row actions via rotor; status diumumkan saat berubah (`NSAccessibilityAnnouncementRequested`).
- **Dynamic Type & kontras**: mengikuti pengaturan sistem; warna status selalu disertai ikon/teks (tidak mengandalkan warna saja).
- **Keyboard**: ⌘N new container, ⌘⇧N new pull, ⌘R refresh, ⌘L logs, ⌘T terminal, ⌘, settings, ⌘0 activity, ⌘[ / ⌘] navigasi sidebar; seluruh aksi context menu punya equivalent menu bar.
- **Lokalisasi**: Bahasa Indonesia & Inggris saat rilis pertama; seluruh string via `String Catalog`; format tanggal/ukuran mengikuti locale.

## 12. Kebutuhan Non-Fungsional

| Aspek | Target |
| --- | --- |
| Cold start | < 1,5 dtk ke UI interaktif (system running) |
| Refresh daftar 500 container | < 100 mdtk render (virtualized table) |
| Log streaming | ≥ 5.000 baris/dtk tanpa frame drop; memori viewer ≤ 150 MB |
| Stats polling | 1 Hz per container detail; ≤ 5% CPU app saat 10 stream aktif |
| Memori baseline app | ≤ 250 MB |
| Stabilitas | Tidak ada force-unwrap pada jalur XPC; crash-free sessions ≥ 99,5% |
| Kompatibilitas | macOS 26+, arm64; fitur ber-`#availability` mengikuti kemampuan host |

## 13. Distribusi & Notarisasi

- **Kanal**: GitHub Releases (`.dmg` berisi signed & notarized app) + Homebrew Cask (`brew install --cask obrstack`).
- **Update**: Sparkle dengan appcast HTTPS; kanal stable/beta.
- **First launch**: onboarding 3 layar — (1) cek instalasi `container` + tawaran unduh installer resmi, (2) start system, (3) run container pertama dari template.
- **Versi minimum `container`**: app memeriksa `SystemHealth.apiServerVersion` dan menampilkan peringatan upgrade bila di bawah minimum yang didukung ObrStack.

## 14. Tahapan Rilis (Roadmap)

| Fase | Cakupan | Kriteria selesai |
| --- | --- | --- |
| **M1 — Foundation** | Dashboard/system start-stop, daftar & detail container, logs, start/stop/delete, image list + pull/delete | Paritas alur dasar run→logs→stop→rm |
| **M2 — Authoring** | Create/Run wizard lengkap, exec terminal, stats live, copy files, image push/tag/save/load | Semua aksi container & image tercakup |
| **M3 — Build & Resources** | Builder module, build console, networks, volumes, registries, templates | Paritas `build`, `network`, `volume`, `registry` |
| **M4 — Advanced** | Machines, k8s, system DNS/kernel/property UI, menu bar app, activity window, bulk actions | Paritas CLI penuh |
| **M5 — Polish** | Onboarding, lokalisasi ID/EN, aksesibilitas audit, Sparkle update, Homebrew cask | Siap rilis publik 1.0 |

## 15. Metrik Keberhasilan

- Waktu dari launch → container pertama berjalan bagi pengguna baru < 3 menit (onboarding).
- ≥ 90% aksi CLI sehari-hari (run/stop/logs/pull/build) dapat dilakukan tanpa menyentuh Terminal.
- Crash-free rate ≥ 99,5%; rata-rata rating Homebrew/GitHub ≥ 4,5.
- Adopsi: 1.000 unduhan bulan pertama; 30% pengguna aktif mingguan memakai ≥ 2 modul berbeda.
