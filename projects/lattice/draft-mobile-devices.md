# DRAFT: Lattice Mobile Device Support (USB phones, cameras, MTP/PTP)

> **Status: DRAFT PROPOSAL — not implemented. Reviewed by the user on 2026-12-25; all 7 open questions are decided (see [§6](#6-decisions-2026-12-25)).**
> This document describes a proposed design for browsing and transferring files on USB mobile devices in Lattice on Windows and Linux, with Explorer-like support (browse, copy/move in and out, delete). For current behavior, see [`logic.md`](logic.md).

- Target repo: `Lunatricky/lattice-starter` (`C:\Users\[UserName]\source\repos\lattice-starter`)
- Code baseline: `cedd164` (`master`, includes schema 14 stored transfer size)
- Scope chosen by the user (2026-12-24): **Full Explorer-like support** (browse, copy/move in & out, delete), started with a design draft in `MD files`
- UI rules: [`../../categories/coding/domains/frontend/ui-design.md`](../../categories/coding/domains/frontend/ui-design.md)
- Safety rules: [`../../universal/safety-and-privacy.md`](../../universal/safety-and-privacy.md)

---

## Problem

Today (`cedd164`), Lattice only lists places and mounted drive letters:

- `listing::roots()` (`crates/lattice-core-fs/src/listing.rs`) adds the home places (Desktop, Documents, Downloads, Pictures) and, on Windows, every existing `A:\`–`Z:\` drive; on Linux it adds `/`. The sidebar **Drives** section (`components/Sidebar.tsx`, `driveRows` in `hooks/useListing.ts`) renders exactly that list.
- When a phone is plugged in over USB, Windows exposes it through MTP as a Portable Device under *This PC* with **no drive letter**, so Windows Explorer can browse it but Lattice cannot see it.
- On Linux, desktops usually mount MTP phones through GVFS under `/run/user/<uid>/gvfs/mtp:host=…`. Those are real paths, but Lattice never lists them, and they carry raw `mtp:host=` names.
- Every path that crosses IPC is validated as a native absolute file path (`checked_path` → `paths::check_user_path` in `app/src-tauri/src/lib.rs` / `crates/lattice-core-fs/src/paths.rs`). On Windows a path containing a `:` outside the drive letter is rejected, so a URI-style device path cannot slip through by accident — it needs an explicit, validated route.

---

## 1. Goal & user experience

### Sidebar: Devices
- A new **Devices** group in the Folders tab of the sidebar, shown only while at least one portable device is connected (no empty group). Because `SideSectionId` and the `sidebar_section_order` pref currently model exactly two sections (`places`, `drives`) with one split ratio, the proposal is to render Devices as a small collapsible group **inside** the Drives block rather than adding a third resizable section (decided 2026-12-25: Devices group inside Drives).
- One row per device, with a phone/camera icon and the friendly name (for example `Example Phone`). Expanding a device shows its storages (`Internal storage`, `SD card`) with free/total space when the device reports it.
- Device and storage names come from the device, so they are rendered through `SafeName` like every other OS string.

### Connect, disconnect, locked phone
- **Hot-plug:** plugging in or unplugging a device adds or removes its row without restarting Lattice. A pane that is showing a folder on a device that was unplugged shows a calm empty state ("Device disconnected") with a **Back** action, and keeps the path in history so reconnecting the same device can reopen it.
- **Locked phone / no file access:** a connected phone that has not allowed file transfer appears as a row with the state **"Unlock your phone and choose File transfer"**. Clicking it re-checks the device instead of showing an error dialog. A device that exposes zero storages shows the same hint.
- **iPhone / PTP cameras:** shown with a **Photos (read-only)** badge when the backend reports the storage as read-only; write actions are disabled with a short reason.

### Browsing
- Breadcrumbs and the address bar show friendly names (`Example Phone › Internal storage › DCIM › Camera`), never the internal device id. The address bar can still show the raw virtual path on demand (like Explorer shows `This PC\Example Phone\…`).
- Folder listings stream in chunks like native folders (`fs_list_stream` → `dir://chunk`), with a **Loading…** state, because MTP enumeration is slow.
- There is no OS change notification for MTP folders, so a device pane refreshes after Lattice's own jobs and on focus/F5, not through `fs_watch_dir`.

### Thumbnails & previews
- Images and videos on a device get thumbnails from the device's own thumbnail resource when it has one, so Lattice does not download a multi-MB photo over USB just to draw a small tile.
- Quick View of a device file opens a temporary cached copy (see §4).

### Transfers
- Copy and move **PC → phone**, **phone → PC**, and **phone → phone** (two devices, or two storages on one device), using the normal copy/paste, drag-and-drop and conflict dialogs.
- Delete, rename, and new folder work on writable device storages.
- Progress, pause, cancel, interrupted-job list and resume reuse the existing job system, including the stored transfer file count and size from schema 14.

---

## 2. Virtual path & provider architecture

### Virtual path scheme
Portable locations are addressed with a virtual path that can never be a native path:

```
portable://<device-key>/<storage-key>/<segment>/<segment>/…
```

- `device-key`: a stable id for the physical device. Windows: derived from the WPD device serial number (`WPD_DEVICE_SERIAL_NUMBER`) when present, otherwise from the PnP device id. Linux/GVFS: derived from the `mtp:host=` mount name (bus/device or serial). It must survive unplug/replug so saved sessions and interrupted jobs can find the same phone again.
- `storage-key`: the storage's persistent unique id (`WPD_OBJECT_PERSISTENT_UNIQUE_ID`) or, on GVFS, the storage folder name.
- Segments are the display names on the device, percent-encoded so `/`, `%` and control characters in device names cannot change the path structure.
- Examples: `portable://phone-XXXX/internal`, `portable://phone-XXXX/internal/DCIM/Camera/20261224_101500.jpg`.

Why a URI and not the GVFS path on Linux: one scheme on both platforms lets the UI, session file, job journal and interrupted-jobs panel treat devices the same way, and lets Lattice show friendly names and apply device-specific safety rules (permanent-delete confirmation) even when the underlying path is an ordinary GVFS folder.

### Location type and provider boundary
A single parser turns every incoming IPC path into a typed location:

```rust
// crates/lattice-core-fs/src/location.rs (new)
pub enum Location {
    Native(PathBuf),
    Portable(PortablePath),
}

pub fn parse_location(raw: &str) -> Result<Location>;
```

- `parse_location` recognises the exact prefix `portable://` and validates the rest with its own rules: allowed key characters, valid percent-encoding, no empty segment except a trailing slash, no `.` or `..` segment, no NUL, length limits. Anything else goes to the existing `check_user_path` unchanged.
- `checked_path`, `checked_paths`, `check_list_dir` and `check_job_request` in `app/src-tauri/src/lib.rs` call `parse_location` instead of `check_user_path` directly. Native paths keep every current rule (absolute, no device paths, no alternate data streams, no dot segments).

Device access goes through a provider trait, implemented per platform:

```rust
// crates/lattice-portable/src/lib.rs (new crate)
pub trait PortableBackend: Send + Sync {
    fn list_devices(&self) -> Result<Vec<DeviceInfo>>;
    fn list_dir(&self, path: &PortablePath, cancel: &AtomicBool, emit: &mut dyn FnMut(Vec<PortableEntry>) -> bool) -> Result<()>;
    fn stat(&self, path: &PortablePath) -> Result<PortableEntry>;
    fn open_read(&self, path: &PortablePath) -> Result<Box<dyn Read + Send>>;
    fn create_dir(&self, parent: &PortablePath, name: &str) -> Result<PortablePath>;
    fn create_file(&self, parent: &PortablePath, name: &str, size: u64, modified: Option<SystemTime>) -> Result<Box<dyn PortableWriter>>;
    fn rename(&self, path: &PortablePath, new_name: &str) -> Result<PortablePath>;
    fn delete(&self, path: &PortablePath) -> Result<()>;          // permanent on the device
    fn thumbnail(&self, path: &PortablePath) -> Result<Option<Vec<u8>>>;
    fn free_space(&self, storage: &PortablePath) -> Option<(u64, u64)>;
    fn capabilities(&self, storage: &PortablePath) -> StorageCaps; // writable, rename, delete, thumbnails
}
```

- `PortableWriter` streams chunks and has `commit()` / `abort()`, so a cancelled or failed upload does not leave a half file on the phone as if it were complete.
- Backends: `WpdBackend` (Windows), `GvfsBackend` (Linux GVFS mounts), and `FakeBackend` (tests: a folder on disk that simulates device quirks, disconnects and read-only storages).

### Keeping native invariants intact
- **Name rules:** names created or renamed on a device pass `paths::reject_file_name` (no separators, `.`/`..`, NUL). When the destination is the PC, the stricter Windows rules still apply, so a file copied from a phone cannot create a reserved DOS name on Windows.
- **Names coming off a device are untrusted:** they are validated before being joined to a PC destination. A device entry whose name contains `/`, `\`, `:` or is `..` is shown but cannot be copied out under that name (it gets a sanitised name or is skipped with a logged reason).
- **Symlinks/junctions:** MTP has no symlinks, so portable entries are only `dir` or `file`. When the Linux backend reads through GVFS it uses `symlink_metadata` and does not follow links, matching the native rule that automation and jobs do not follow symlinks/junctions.
- **No shelling out with device strings:** backends use OS APIs (WPD COM, GVFS file paths). If a CLI fallback is ever used (`gio`), arguments are passed as an array, never through a shell (security policy).
- **Drive-lane scheduling:** device jobs get their own lane keys (see §4) instead of being treated as unknown volumes.

### IPC and UI
- `lattice-ipc` keeps `PathStr = String`; device paths are strings with the `portable://` prefix. New IPC types:
  - `DeviceInfo { device_key, name, kind (phone | camera | other), storages: Vec<StorageInfo>, state (ready | locked | no_access) }`
  - `StorageInfo { path, name, total_bytes?, free_bytes?, read_only }`
  - `RootInfo` is unchanged; devices are listed by a separate `devices_list` command so existing roots/drive code is untouched.
  - Event: `devices://changed` (connect, disconnect, state change).
- UI: one helper module `app/ui/src/portable.ts` exports `isPortable(path)`, `portableCrumbs(path, names)` and `portableParent(path)`. `path.ts` (`breadcrumbs`, `parentPath`, `baseName`) delegates to it when `isPortable` is true, so components that already use `path.ts` need no device checks. Components ask for **capabilities** (`canWrite`, `canDelete`, `isPermanentDelete`) from a small `locationCaps(path)` helper rather than testing for MTP.
- The session file (`session_load` / `session_save`) may store device paths; on restore, a path whose device is not connected opens the "Device disconnected" state instead of an error.

---

## 3. Platform backends

### Windows: Windows Portable Devices (WPD/MTP)
- **APIs:** `IPortableDeviceManager` (enumerate device ids, friendly names, manufacturer), `IPortableDevice` (open/close a device, `SendCommand`), `IPortableDeviceContent` (enumerate children, properties, resources, create/delete), `IPortableDeviceProperties` (bulk property reads: name, size, modified date, content type, persistent id), `IPortableDeviceResources` (read `WPD_RESOURCE_DEFAULT` and `WPD_RESOURCE_THUMBNAIL` as `IStream`, upload new objects), `IPortableDeviceValues` / `IPortableDeviceKeyCollection` (property bags), and `IPortableDeviceCapabilities` where needed to detect supported commands.
- **Crate:** the `windows` crate `0.61`, already a normal dependency of `lattice-indexer` for the shell thumbnail cache, with the `Win32_Devices_PortableDevices` and `Win32_System_Com` features added. Using `0.61` avoids adding another `windows` version (`0.62` is already pulled in by Tauri). `windows-sys` `0.59` has no COM interfaces, so it is not suitable here.
- **Unsafe code:** the workspace sets `unsafe_code = "deny"`. Like `crates/lattice-indexer/src/win_thumb.rs` (`#![allow(unsafe_code)]`), the WPD module is the only place allowed to use `unsafe`, wrapped in safe Rust functions.
- **COM threading:** WPD objects are COM objects. All calls for one device run on that device's **dedicated worker thread**, initialised with `CoInitializeEx` in one apartment model used consistently, which also enforces the one-operation-at-a-time rule of MTP. Other Lattice threads send requests to it over a channel and wait for replies, so COM apartment rules never leak into the job or thumbnail pools.
- **Object-id ↔ path cache:** WPD addresses objects by opaque object ids, not paths. The backend keeps a per-device map from virtual path to object id, filled while listing folders, plus a reverse map. A cache miss (for example after restart or when resuming an interrupted job) re-walks from the storage root by name. Object ids can change between sessions, so they are never stored in `state.db`; only virtual paths are stored.
- **Hot-plug:** a hidden message-only window on the WPD thread receives `WM_DEVICECHANGE` (`DBT_DEVICEARRIVAL` / `DBT_DEVICEREMOVECOMPLETE` for device interfaces), debounced, then re-enumerates with `IPortableDeviceManager` and emits `devices://changed`. A periodic fallback re-enumeration (for example every 10 s, similar to the 9 s folder-watch fallback poll) covers missed events.
- **Locked / charging-only phones:** the device may enumerate with no storage objects or refuse `Open`. The backend reports `state: locked` / `no_access` instead of an error.

### Linux: GVFS/MTP, with fallbacks
- **Discovery:** scan `/run/user/<uid>/gvfs/` (or `$XDG_RUNTIME_DIR/gvfs`) for entries named `mtp:host=…` and `gphoto2:host=…` (PTP cameras / iPhone photo access). Each mount's top-level folders are the storages.
- **Friendly names:** read the mount's display name from GVFS metadata where available, otherwise build a readable label from the mount name; optionally ask `gio mount -l` / `gio info` with argument arrays. No extra native C dependency is needed on standard GNOME/GVFS desktops, because GVFS exposes the phone as ordinary files.
- **Operations:** `GvfsBackend` maps `portable://…` to the GVFS path and uses normal file I/O, so copy, rename, mkdir and delete reuse native streaming code. GVFS MTP deletes are permanent (no trash), so the same permanent-delete confirmation applies.
- **Hot-plug:** watch the `gvfs` directory with the existing `notify` crate (already a `lattice-core-fs` dependency) and re-scan.
- **KDE and non-GVFS desktops:** KDE often uses KIO (`mtp:/`) instead of a GVFS FUSE mount, so the phone may not appear under `/run/user/<uid>/gvfs`. Fallback options, in order: detect FUSE MTP mounts made by `jmtpfs` / `simple-mtpfs` if present; otherwise show nothing and note in the empty state that the device is not mounted. Direct `libmtp` support is a later option (it adds a native dependency and conflicts with GVFS/KIO holding the USB device), not part of the first phases.

---

## 4. File operations, safety & edge cases

### Job routing
- `Engine::execute` (`crates/lattice-core-fs/src/jobs.rs`) dispatches by `JobKind`. Portable jobs are routed by location **before** the native path code runs:
  - Copy/move where source or destination is portable → `run_portable_transfer`.
  - Delete/rename/mkdir on a portable path → portable variants.
  - Jobs that mix portable paths with features that assume native files (context-file jobs, restore, undo of native deletes) are refused with a clear message.
- Job requests are stored as JSON in `jobs.request` (`Engine::begin`), so virtual paths are persisted and resumed without schema changes.

### Streaming copies
- **Phone → PC:** read the device object stream in chunks (for example 1 MiB) into the existing destination temp file (`.lat-{id}-{seq}.part`), then rename into place, exactly like a native copy. The PC copy is verified by size, and by BLAKE3 when copy verification is on (the hash is computed while streaming, so the phone is not read twice).
- **PC → phone:** create the object on the device with its size and modified date, stream chunks from the PC file, then commit. Verification on the phone is limited: most MTP devices cannot return a hash, so Lattice compares the size the device reports after commit; an optional read-back verify (download again and hash) is offered for important imports but is off by default because it doubles USB time.
- **Phone → phone:** stream from the source device through a bounded buffer (optionally a temp file in Lattice's data dir) into the destination device; no PC-side final file is kept.
- Modified dates are set on upload when the device supports `WPD_OBJECT_DATE_MODIFIED`; many Android devices ignore or rewrite it, so the UI does not promise preserved timestamps.

### Moves
- Native moves follow S-2/S-3: a same-device move is one rename; a cross-device move is copy → BLAKE3 verify → delete source. On devices:
  - Move **within the same storage** uses the device rename/move if supported; otherwise copy + delete.
  - Move **off a device** is copy to PC → verify the PC copy → delete on the device. Because the device content cannot be hashed on the device, verification means size match plus the PC hash of what was received; if verification fails, the source on the phone is kept.
  - Move **onto a device** is copy → size check → move the PC source into PC recovery (never permanent delete on the PC).
- Deleting the source after a verified move off a device is part of the move, but the move confirmation states that the originals will be removed from the phone permanently.

### Progress & stored transfer size (schema 14)
- Portable transfers publish into the same `TransferCell` that writes `jobs.transfer_total_files`, `transfer_done_files`, `transfer_total_bytes` and `transfer_done_bytes`.
- Totals come from the scan pass: for device sources, the listing already returns each object's size, so the scan needs no extra reads. The existing store points apply: after the scan, with each batched `job_writes` flush, on the timer, and on pause/fail/finish.
- The interrupted-jobs panel (`InterruptedJobs.tsx`) then shows real counts for device jobs (for example `1,204 / 3,880 files · 4.1 GB / 12.7 GB`) and friendly device names for sources and destination.

### Conflicts
- The existing `ConflictPolicy` values apply: `Ask`, `Replace`, `MergeReplace`, `KeepBoth`, `Skip`.
- Name matching on Android MTP storage is case-insensitive in practice; Lattice compares names case-insensitively on devices.
- `KeepBoth` uses the existing `unique_name` pattern (`a (2).jpg`) against the device folder listing.
- `Replace` on the **PC** still parks the previous file in recovery. `Replace` **on a device** cannot park the old device file anywhere cheaply; it deletes the old object and uploads the new one, and the conflict dialog says the replaced file on the device cannot be recovered.

### Preflight
- `preflight_transfer` currently uses native `exists`, `same_device` and `disk_space`. For a device destination it uses the provider's folder listing for conflicts and `free_space` for available bytes; if the device does not report free space, `available_bytes` stays `u64::MAX` and `insufficient` stays false, as today when a volume cannot be read.

### Drive-queue lanes
- `volume_key` (`lattice-ipc`) returns `""` for a `portable://` path, and `job_volume_keys` in `host.rs` treats an empty key as unknown and pauses **every** lane. Portable paths must therefore get their own key: `portable:<device-key>`.
- A device lane is always serialized (one job at a time per device), matching MTP's single-operation behaviour, regardless of the HDD/SSD queue setting. Thumbnail and listing requests for the same device share that device's worker thread and yield to running transfers.

### Resume & interrupted jobs
- Completed files are recorded in `job_writes` as today, keyed by virtual path for device files. A resumed copy at Off/Quick skips recorded files whose destination size still matches (the native fast-skip), so a phone import interrupted at 80% continues instead of starting over.
- Partial destination temp files on the PC are cleaned up as today. A partial upload on the phone is removed on resume when the device still lists it; if it cannot be identified safely, it is left and reported.
- If the device is not connected at resume time, the job stays in the interrupted list with "Connect <device> to resume" instead of failing.
- Pause & quit or a crash leaves the job `running`; startup marks it interrupted as today.

### Delete safety
- Lattice deletes on native volumes go to the recovery folder (`.lattice-recovery` or the data-dir `recovery`) and can be restored (S-6). **MTP has no recycle bin, and a device has no Lattice recovery store**, so a delete on a phone is permanent.
- Deleting on a device therefore always asks for explicit confirmation: **"Delete 12 items from Example Phone permanently? This cannot be undone."** with **Delete permanently**, **Copy to PC first…**, and **Cancel** (decided 2026-12-25). **Copy to PC first…** copies the selected items to a PC folder the user picks, and deletes them from the device only after every copy is verified; if any copy fails or is cancelled, nothing is deleted from the device. This is visually distinct from the normal recovery-backed delete and is not skipped by `confirm_delete` being off.
- Shift+Delete semantics are not needed on devices; plain Delete already means permanent.
- Device deletes are journaled per item so the interrupted list and activity log show what was removed, but rollback cannot restore them; the rollback text says so.

### Thumbnails, previews & indexing
- **Thumbnails:** for a portable image/video, `thumb_get` asks the device worker for `WPD_RESOURCE_THUMBNAIL` (Windows) or the GVFS `thumbnail::path` / preview attribute (Linux). If the device has none, Lattice falls back to downloading the file only when it is small (for example ≤ 8 MB) or an embedded EXIF preview can be read from the first part of the file; otherwise it shows the type icon. Results are cached in Lattice's thumbnail cache keyed by device key + path + size + modified date, so reconnecting does not re-fetch them.
- Thumbnails share the device worker with transfers and are deprioritised while a transfer runs, so scrolling a DCIM folder never stalls an import.
- **Quick View / open:** a device file is downloaded to a temp cache under Lattice's data dir (`portable-cache/…`, the same pattern as archive peek's `archive-peek` cache) and then passed through the existing open/Quick View rules, including `BLOCKED_OPEN_EXTENSIONS`. Cached copies are removed when the device disconnects or on the next start. Opening never runs programs from a device.
- **Indexing:** portable devices are **not indexed** (decided 2026-12-25: phones stay browse/transfer-only): no `index.db` rows, no search hits, no themes, no USN/folder watches. Search inside a device folder stays a local name filter on the current listing.

### MTP quirks
- **One operation per device:** serialized by the per-device worker thread and device lane.
- **Slow enumeration:** listings stream preliminary chunks; large DCIM folders (tens of thousands of files) show progress instead of freezing.
- **USB disconnect mid-transfer:** the current file fails with `ErrorCode::DeviceGone` (already an IPC error code), the job becomes `interrupted` with its stored transfer progress, and it can resume after reconnect.
- **Timestamps:** often second precision or rewritten by the device; not relied on for sameness checks (size + `job_writes` are used).
- **Duplicate names:** some devices allow two objects with the same name in one folder. Lattice lists both, addresses them by a session-stable disambiguator, and refuses destructive actions on ambiguous duplicates with an explanation.
- **iOS PTP:** iPhones expose photos (usually `DCIM`) read-only through PTP; copying out works, writing, renaming and deleting generally do not. HEIC files are copied as stored.
- **Android locked / "Charging only":** device visible, no storage → locked hint.

---

## 5. Phased implementation plan

### Phase 1 — Provider abstraction, discovery, browse, thumbnails, copy from device
- New crate `crates/lattice-portable`: `PortableBackend`, `PortablePath` parse/format/validate, `FakeBackend` for tests.
- `crates/lattice-core-fs/src/location.rs`: `Location` and `parse_location`; `app/src-tauri/src/lib.rs` path checks accept valid portable paths.
- Windows `WpdBackend`: device enumeration, storages, folder listing, stat, read stream, device thumbnails, locked-state detection. Adds `Win32_Devices_PortableDevices` to `windows` `0.61`.
- Linux `GvfsBackend`: GVFS mount discovery and friendly names, listing/stat/read through the GVFS path.
- IPC: `devices_list`, `DeviceInfo` / `StorageInfo`; `fs_list_dir` / `fs_list_stream` / `fs_stat` route portable paths to the provider; `thumb_get` uses device thumbnails.
- UI: Devices group in the sidebar, `portable.ts`, breadcrumb/address bar labels, disconnected/locked empty states.
- Jobs: copy **from** device to PC, with schema 14 transfer totals and `portable:<device-key>` lane keys in `volume_key` / `host.rs`.
- The lane key fix is required in this phase, otherwise a device job pauses every lane.

### Phase 2 — Write to device, delete, rename, new folder
- Upload (PC → device) with `PortableWriter` commit/abort; device → device copy.
- Move in all directions with the verification rules in §4.
- Rename and mkdir on devices; conflict handling including the device-side replace warning.
- Permanent-delete confirmation with **Delete permanently**, **Copy to PC first…**, and **Cancel**; journaled device deletes.
- Preflight for device destinations (free space, conflicts).
- Quick View / open through the portable cache.

### Phase 3 — Hot-plug polish, resume/retry, edge cases
- `WM_DEVICECHANGE` and GVFS directory watching → `devices://changed`; reconnect restores panes and offers resume of interrupted device jobs. (Phase 1 can start with enumeration at launch plus a manual refresh.)
- Resume/fast-skip across reconnects, partial upload cleanup, "Connect <device> to resume".
- iOS/PTP read-only handling, duplicate-name handling, KDE/non-GVFS fallback messaging.
- Session restore of device paths.

Each phase: `cargo fmt`, `cargo clippy`, `cargo test --workspace --locked`, a Linux cross-compile check, UI typecheck and Vitest; UI screenshots only for the new Devices group and confirmation dialog visuals. `LOGIC.md` is updated when a phase ships.

---

## 6. Decisions (2026-12-25)

The user reviewed the open questions on 2026-12-25. These record the user's decisions; they are still proposals until mobile device support is built.

1. **Deleting on a phone:** always show the permanent-delete confirmation, and offer **Copy to PC first…** as a backup option (Phase 2 delete UX, §4 Delete safety).
2. **Indexing:** keep phones browse/transfer-only; no indexing.
3. **iPhone / PTP:** read-only photo import from iPhones and cameras can come in Phase 3.
4. **Verification for copies to a phone:** size check by default, with an optional slow read-back verify.
5. **Linux desktops without GVFS (for example KDE with KIO):** a "device not mounted" notice is acceptable for now.
6. **Sidebar placement:** Devices is a collapsible group inside **Drives**.
7. **Replaced files on a device:** permanently removing the old file on the phone, with a warning, is acceptable, since it cannot go to Lattice recovery.
