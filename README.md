(Paraphrased by AI, AI USED IS CUSTOM MADE.)

PKG-WIZARD TECHNICAL REFERENCE AND OPERATIONS MANUAL
VERSION: 0.3.0
RELEASE DATE: JANUARY 2026
LICENSE: GNU GENERAL PUBLIC LICENSE V3.0 (GPLV3)

================================================================================
1. PROJECT PHILOSOPHY AND ARCHITECTURAL GOALS
================================================================================

The Linux operating system, while powerful, suffers from extreme fragmentation at the software distribution layer. Different distributions utilize incompatible package formats (DEB, RPM, PKG.TAR.ZST) and differing filesystem hierarchy standards (FHS vs. Distro-specific variations like /usr/lib64). This fragmentation creates a "walled garden" effect where software developed for one ecosystem is unusable on another without significant manual effort.

pkg-wizard is designed to solve this problem at the systems level. It is not a script or a mere wrapper; it is a high-performance orchestration engine written in native C that treats the entire Linux ecosystem as a single, unified target. By performing deep binary surgery and intelligent environment abstraction, pkg-wizard allows any software package to be adapted for any system.

The primary architectural goals of the 0.3.0 release are:
- Security through native execution (rejection of the shell).
- Stability through iterative filesystem traversal.
- Portability through RPATH patching and dependency bundling.
- Automation through heuristic build system detection.

================================================================================
2. NATIVE SYSTEMS CORE (PROC-CORE)
================================================================================

2.1 REJECTION OF THE SHELL INTERPRETER
Historically, system utilities often relied on the C system() function or popen() to delegate tasks to /bin/sh. This approach is fraught with security vulnerabilities, notably command injection, and incurs significant performance penalties due to the overhead of spawning a shell process.

pkg-wizard implements a strict Native Execution Policy. Every external tool (fpm, gcc, tar, etc.) is invoked via the fork-exec model.
- Argument Arrays: Command arguments are passed as a discrete char* array. This ensures the kernel receives the exact string intended, preventing spaces or special characters like ; | & $ from being interpreted as control signals.
- Context Control: By using chdir() at the C level rather than passing "cd path && command" to a shell, pkg-wizard maintains precise control over the working directory of every subprocess.

2.2 PIPELINE ORCHESTRATION ENGINE
Complex operations like extracting RPM files require piping data between utilities (e.g., rpm2cpio source.rpm | cpio -id). pkg-wizard handles this natively:
- The run_pipe() function creates a kernel-level data pipe using the pipe() syscall.
- It forks two child processes simultaneously.
- It uses dup2() to redirect the standard output of the producer to the write-end of the pipe and the standard input of the consumer to the read-end.
- It meticulously closes all redundant file descriptors in both the children and the parent to prevent deadlocks and resource leaks.

================================================================================
3. FILESYSTEM ABSTRACTION LAYER (FS-CORE)
================================================================================

3.1 ITERATIVE DIRECTORY TREE WALKING
Standard recursive functions are dangerous in system programming because they consume stack space proportional to the depth of the directory tree. pkg-wizard utilizes the POSIX nftw() (Native File Tree Walk) interface.
- Iterative Cleanup: The rm_rf() implementation uses nftw with the FTW_DEPTH flag. This performs a post-order traversal, ensuring that every file and subdirectory is unlinked before the parent directory is removed.
- Signal Resilience: The filesystem core is integrated with the global signal handler. If a user interrupts the process (SIGINT), the tool knows exactly which temporary workspace is active and performs an emergency iterative wipe before exiting.

3.2 ATTRIBUTE-PRESERVED CLONING
The cp_r() function is a custom implementation designed for package staging.
- Block-Level Copying: Files are copied in 32,768-byte chunks to maximize I/O efficiency.
- Metadata Integrity: The tool uses lstat() to detect file types before copying.
- Symbolic Link Handling: Relative and absolute symbolic links are read via readlink() and recreated at the destination using symlink(), ensuring that internal package references remain intact.
- Permission Preservation: It copies the full stat.st_mode bitmask. Critically, it preserves the S_ISUID (setuid) and S_ISGID (setgid) bits. This is mandatory for packaging applications like 'ping' or network managers that require elevated privileges to interact with the kernel.

================================================================================
4. THE HEURISTIC BUILD ENGINE
================================================================================

Building software from source usually requires significant human knowledge of the project's build system. pkg-wizard automates this via a multi-stage heuristic engine.

4.1 AUTOTOOLS (CONFIGURE)
The tool looks for an executable file named 'configure'.
- Execution: Spawns ./configure with the --prefix=/app flag.
- Installation: Runs make install DESTDIR=[cleanroom_path]. This ensures that the software is staged in a temporary folder rather than being installed to the host system.

4.2 CMAKE
The tool looks for 'CMakeLists.txt'.
- Cleanroom Policy: It creates a dedicated 'build' folder. It explicitly searches for and deletes any pre-existing 'CMakeCache.txt' to prevent "dirty" configurations.
- Configuration: Runs cmake with -DCMAKE_INSTALL_PREFIX=/app and -DCMAKE_BUILD_TYPE=Release.

4.3 MAKE
The tool looks for 'Makefile'.
- Parallelism: It queries the hardware core count via sysconf(_SC_NPROCESSORS_ONLN) and appends the result to the make command (e.g., -j8).
- Fallback Harvester: If 'make install' is missing or fails, the tool enters Harvester Mode. It walks the build directory, identifies any files with the execute bit set, and manually copies them to /app/bin inside the package.

4.4 RAW C/CPP
If no build system exists, the tool uses glob() to find all source files.
- Command: gcc *.c -o [name] -O2 (or g++ for .cpp).
- Logic: It automatically creates the /app/bin structure and places the resulting binary there.

================================================================================
5. THE CONVERSION AND TRANSLATION ENGINE
================================================================================

Conversion is the process of translating a binary package from one distribution to another. This is not a simple container swap; it is a surgical operation.

5.1 FILESYSTEM NORMALIZATION
Distribution layouts vary wildly. pkg-wizard standardizes the payload:
- It identifies libraries in legacy paths like /usr/lib64 or /lib64.
- It identifies libraries in multi-arch paths like /usr/lib/x86_64-linux-gnu.
- It physically moves all these files into a unified /usr/lib/ directory.
- This ensures that regardless of where the binary was compiled, it will find its libraries in the standard locations on the target system.

5.2 SYMLINK REPAIR
Foreign packages often contain absolute symbolic links that point to the source system's build paths. pkg-wizard scans the entire extracted tree, reads every link target, and if it finds an absolute reference to a moved directory (like /usr/lib64), it rewrites the link to point to the new normalized path.

5.3 SCRIPT VIRTUALIZATION
Maintainer scripts (the code that runs when you install a package) are often the reason a conversion fails.
- Analysis: pkg-wizard parses pre-install and post-install scripts.
- Neutralization: It identifies distro-specific commands (e.g., update-rc.d, service, systemctl) and either maps them to generic alternatives or comments them out to prevent the package manager from throwing an error.

================================================================================
6. THE LINKER SURGERY (RPATH AND BUNDLING)
================================================================================

The most significant cause of "Broken Binaries" after conversion is missing shared libraries (.so files). Version 0.3.0 solves this via the --bundle flag.

6.1 DYNAMIC DISCOVERY
The tool runs ldd against every binary in the package. It parses the library dependencies and compares them against the target system's library paths.

6.2 LIBRARY BUNDLING
If --bundle is enabled, pkg-wizard locates the physical .so files on the host system and copies them directly into the package's private library folder (/opt/pkg-wizard/lib).

6.3 RPATH PATCHING
Moving a library is useless if the binary doesn't know where to look for it. pkg-wizard integrates with 'patchelf' to rewrite the ELF binary's RUNPATH. It sets the path to '$ORIGIN/../lib'. This tells the Linux dynamic linker to look for dependencies relative to the executable's location before searching the system paths. This makes the package completely self-contained and "Portable."

6.4 GLIBC GUARD
Glibc is the most fundamental library in Linux. A binary compiled for a newer Glibc will crash on an older system. pkg-wizard performs a symbol check on the binary, identifies the minimum required Glibc version, and warns the user if the target system is incompatible.

================================================================================
7. SECURITY AND ISOLATION
================================================================================

7.1 ROOT PROTECTION
Building software as root is a major security risk. pkg-wizard detects if it is being run with effective UID 0 during AUR or Build operations and will refuse to proceed, forcing the user to adopt safer non-privileged workflows.

7.2 ENVIRONMENT SANITIZATION
To prevent "Host Contamination," the tool purges the environment of dangerous variables (LD_PRELOAD, LD_LIBRARY_PATH). This ensures that the build or conversion happens in a predictable, clean state.

7.3 DISK SPACE GUARD
Before starting a multi-gigabyte build or extraction, the tool uses the statvfs() syscall to verify that at least 100MB of free space is available on the target partition. This prevents system crashes due to disk exhaustion.

================================================================================
8. USAGE EXAMPLES
================================================================================

8.1 ARCH USER REPOSITORY (AUR)
   $ pkg-wizard aur visual-studio-code-bin
   (Clones, builds via makepkg, and installs VS Code automatically).

8.2 APPIMAGE PERMANENT INSTALL
   $ pkg-wizard appimage discord.AppImage deb
   (Extracts Discord and packages it as a .deb for your system menu).

8.3 CROSS-DISTRO TRANSLATION
   $ pkg-wizard convert package.rpm deb --bundle
   (Takes a Fedora RPM, moves it to /opt/pkg-wizard, bundles all libraries,
    patches the RPATH, and outputs a Debian package).

8.4 ZERO-CONFIG COMPILATION
   $ pkg-wizard build ./my-cpp-project pacman
   (Detects CMake/Make, compiles, and gives you an Arch Linux package).

================================================================================
9. SYSTEM REQUIREMENTS
================================================================================

BUILD TIME:
- GCC or Clang (C99 compliant)
- GNU Make

RUNTIME (THE TOOLCHAIN):
For the engine to function, the following must be in your PATH:
- fpm (Gem): The core packaging engine.
- patchelf: For ELF header manipulation.
- flatpak-builder: For Flatpak support.
- git & makepkg: For AUR support.
- tar, ar, cpio, rpm: For extraction and metadata handling.

================================================================================
10. TROUBLESHOOTING
================================================================================

- Error "Missing tool: X": Install the required backend from your package manager.
- Segmentation Fault in Subprocess: Run with --verbose to see the compiler logs.
- Permission Denied: Ensure you are not running as root for AUR/Build commands.

================================================================================
11. LEGAL
================================================================================

Copyright (C) 2026 Plation DEV/Micheal.
Licensed under the GNU General Public License v3.0.
This program is distributed WITHOUT ANY WARRANTY.
Full license text available at https://www.gnu.org/licenses/gpl-3.0.txt
