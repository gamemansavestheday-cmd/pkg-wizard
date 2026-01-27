# PKG-WIZARD


> *(Read Me is Paraphrased by AI. AI used is custom-made.)*

**Technical Reference and Operations Manual**
**Version:** 0.3.0
**Release Date:** January 2026
**License:** GNU General Public License v3.0 (GPLv3)

---

## 1. Project Philosophy and Architectural Goals

The Linux operating system, while powerful, suffers from extreme fragmentation at the software distribution layer. Different distributions utilize incompatible package formats (DEB, RPM, PKG.TAR.ZST) and differing filesystem hierarchy standards (FHS vs. distro-specific variations such as `/usr/lib64`). This fragmentation creates a *walled garden* effect, where software developed for one ecosystem is unusable on another without significant manual effort.

**pkg-wizard** is designed to solve this problem at the systems level. It is not a script or a wrapper; it is a high-performance orchestration engine written in native C that treats the entire Linux ecosystem as a single, unified target. By performing deep binary surgery and intelligent environment abstraction, pkg-wizard allows any software package to be adapted for any system.

### Architectural Goals (v0.3.0)

* **Security** through native execution (no shell interpreter)
* **Stability** through iterative filesystem traversal
* **Portability** through RPATH patching and dependency bundling
* **Automation** through heuristic build system detection

---

## 2. Native Systems Core (PROC-CORE)

### 2.1 Rejection of the Shell Interpreter

Historically, system utilities relied on `system()` or `popen()` to delegate tasks to `/bin/sh`. This approach introduces command injection risks and incurs performance penalties due to shell process spawning.

pkg-wizard enforces a **Native Execution Policy**. Every external tool (`fpm`, `gcc`, `tar`, etc.) is invoked via the `fork()` / `exec()` model.

* **Argument Arrays**
  Commands are passed as discrete `char *argv[]` arrays, ensuring the kernel receives exact arguments. Special characters (`; | & $`) are never interpreted as control operators.

* **Context Control**
  Working directories are managed using `chdir()` at the C level rather than shell constructs like `cd path && command`.

### 2.2 Pipeline Orchestration Engine

Operations such as extracting RPMs require native piping (e.g. `rpm2cpio source.rpm | cpio -id`). pkg-wizard implements this directly:

* Uses `pipe()` to create kernel-level pipes
* Forks producer and consumer processes simultaneously
* Redirects I/O using `dup2()`
* Closes redundant file descriptors to prevent deadlocks and leaks

---

## 3. Filesystem Abstraction Layer (FS-CORE)

### 3.1 Iterative Directory Tree Walking

Recursive directory traversal is unsafe in system-level code due to unbounded stack usage. pkg-wizard uses POSIX `nftw()` instead.

* **Iterative Cleanup**
  `rm_rf()` uses `nftw()` with `FTW_DEPTH` for post-order traversal, ensuring children are removed before parents.

* **Signal Resilience**
  Integrated with a global signal handler. On `SIGINT`, the active workspace is deterministically wiped before exit.

### 3.2 Attribute-Preserved Cloning

The custom `cp_r()` implementation is designed for safe package staging.

* **Block-Level Copying:** 32,768-byte chunks for I/O efficiency
* **Metadata Integrity:** `lstat()` used to detect file types
* **Symbolic Links:** recreated using `readlink()` + `symlink()`
* **Permission Preservation:** full `stat.st_mode` copied, including `S_ISUID` and `S_ISGID`

This is mandatory for tools such as `ping` or network managers requiring elevated kernel access.

---

## 4. The Heuristic Build Engine

pkg-wizard automates source builds via a multi-stage heuristic pipeline.

### 4.1 Autotools (`configure`)

* Detects executable `configure`
* Executes `./configure --prefix=/app`
* Installs using:

  ```
  make install DESTDIR=[cleanroom_path]
  ```

### 4.2 CMake

* Detects `CMakeLists.txt`
* Creates isolated `build/` directory
* Deletes stale `CMakeCache.txt`
* Runs:

  ```
  cmake -DCMAKE_INSTALL_PREFIX=/app -DCMAKE_BUILD_TYPE=Release
  ```

### 4.3 Make

* Detects `Makefile`
* Enables parallelism via:

  ```
  make -j$(sysconf(_SC_NPROCESSORS_ONLN))
  ```
* **Harvester Mode:** If `make install` fails, executable files are discovered and copied manually into `/app/bin`

### 4.4 Raw C / C++

If no build system exists:

* Source discovery via `glob()`
* Compilation:

  ```
  gcc *.c -O2 -o [name]
  g++ *.cpp -O2 -o [name]
  ```
* Binary placed into `/app/bin`

---

## 5. Conversion and Translation Engine

Binary conversion is a surgical process, not a container swap.

### 5.1 Filesystem Normalization

* Detects legacy paths (`/usr/lib64`, `/lib64`)
* Detects multi-arch layouts (`/usr/lib/x86_64-linux-gnu`)
* Moves all libraries into unified `/usr/lib/`

### 5.2 Symlink Repair

* Scans all symbolic links
* Rewrites absolute links pointing to relocated directories

### 5.3 Script Virtualization

* Parses pre/post-install maintainer scripts
* Neutralizes or maps distro-specific commands (`update-rc.d`, `systemctl`, etc.)

---

## 6. Linker Surgery (RPATH and Bundling)

### 6.1 Dynamic Discovery

* Runs `ldd` on all binaries
* Compares dependencies against target system

### 6.2 Library Bundling (`--bundle`)

* Copies required `.so` files into:

  ```
  /opt/pkg-wizard/lib
  ```

### 6.3 RPATH Patching

* Uses `patchelf`
* Sets:

  ```
  $ORIGIN/../lib
  ```

### 6.4 Glibc Guard

* Extracts required GLIBC symbols
* Warns if target system is incompatible

---

## 7. Security and Isolation

### 7.1 Root Protection

* Refuses AUR/Build operations when run as UID 0

### 7.2 Environment Sanitization

* Purges unsafe variables:

  * `LD_PRELOAD`
  * `LD_LIBRARY_PATH`

### 7.3 Disk Space Guard

* Uses `statvfs()`
* Requires ≥ 100 MB free space

---

## 8. Usage Examples

### 8.1 Arch User Repository

```
pkg-wizard aur visual-studio-code-bin
```

### 8.2 AppImage Permanent Install

```
pkg-wizard appimage discord.AppImage deb
```

### 8.3 Cross-Distro Translation

```
pkg-wizard convert package.rpm deb --bundle
```

### 8.4 Zero-Config Compilation

```
pkg-wizard build ./my-cpp-project pacman
```

---

## 9. System Requirements

### Build Time

* GCC or Clang (C99 compliant)
* GNU Make

### Runtime Toolchain

Required in `PATH`:

* `fpm`
* `patchelf`
* `flatpak-builder`
* `git`, `makepkg`
* `tar`, `ar`, `cpio`, `rpm`

---

## 10. Troubleshooting

* **Missing tool:** Install required backend
* **Segmentation fault:** Run with `--verbose`
* **Permission denied:** Do not run as root for AUR/Build

---

## 11. Legal

Copyright © 2026 Plation DEV / Micheal

Licensed under the GNU General Public License v3.0.
Distributed **without any warranty**.

Full license text: [License](https://raw.githubusercontent.com/gamemansavestheday-cmd/pkg-wizard/refs/heads/main/LICENSE)

