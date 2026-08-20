# AGENTS.md

## Cursor Cloud specific instructions

This repository is a collection of independent blog sample projects (DICOM /
concurrency demos), not a single cohesive product. Most projects are Windows /
Visual Studio / Eclipse artifacts that cannot be built on this Linux VM, and
several reference external binaries that are **not** included in the repo. There
is no dependency-manifest or build system checked in (no Maven/Gradle, no
solution restore), so the update script only needs a JDK, which the base image
already provides.

### What is runnable on this Linux VM

`LF_ThreadPool/` is the only self-contained, buildable-and-runnable app here —
pure Java, no external dependencies. It is a leader/follower ("lock-free")
thread pool demo that accepts TCP connections.

- Build (compile to a scratch dir to keep the tracked `bin/` clean):
  - `cd LF_ThreadPool && javac -d /tmp/lfout $(find src -name '*.java')`
- Run the server (opens `ServerSocket` on TCP port `1024`, spawns 20 pool
  threads, then blocks on `System.in.read()` so it will not exit on its own —
  run it in the background/tmux and stop it by PID/session when done):
  - `java -cp /tmp/lfout com.zssure.concurrent.ThreadPoolTestMain`
- Run the client (opens 15 connections to `localhost:1024`):
  - `java -cp /tmp/lfout com.zssure.concurrent.client.LF_ThreadPoolClient`
- Expected: server log prints `New Leader` / `promote new leader` transitions
  and `1024   <clientPort>` lines as each of the 15 sockets is handled.

Notes/gotchas:
- Port `1024` is non-privileged (>= 1024), so no root is needed, but only one
  server instance can bind it at a time.
- There are no automated tests and no lint config in this repo.

### Out of scope on Linux (Windows / missing external deps)

- `CFINDScuScp/`, `CMOVEScuScp/` — C# **.NET Framework 4.0** console apps that
  reference an external `Dicom.dll` (fo-dicom 1.0.38) via a hardcoded HintPath
  pointing outside the repo (`..\..\..\..\..\SmartV2.0\...`), which is absent.
- `WinFormAndWCFCommunication/` — C# **.NET Framework 4.0** WinForms + WCF apps
  (Windows-only UI/hosting).
- `C-STORETest/`, `DcmPixelDataTest/`, `dumpCFindResponse/` — C++ Visual Studio
  projects built against **DCMTK** (Windows).
- `changeUID4Dcm/` — Eclipse Java project that depends on **dcm4che-2.0.28**
  jars via absolute `F:\...` classpath entries that are not present.
