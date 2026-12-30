<div align="center">
  <img src="./assets/header.svg" width="100%" alt="Pemos - Vulnerability Research" />
</div>

<br/>

### `.rodata` — whoami

I work on **low-level systems, ELF binaries, fuzzing harnesses and root cause analysis**.
I build small tools in **C** and **Python** that turn crashes into reproducible PoCs and clean writeups.

### `.text` — pipeline

```text
 target ──▶ harness ──▶ fuzz ──▶ triage ──▶ root cause ──▶ report
   │           │          │         │            │            │
  ELF      ASan/UBSan  coverage   dedup      GDB / heap    PoC + fix
```

### `.dynamic` — linked libraries

```text
$ ldd ./pemos
    lang.so     =>  C, Python, Assembly, Bash
    debug.so    =>  GDB, Radare2, Ghidra
    env.so      =>  Arch Linux, Docker, Git
```

<div align="center">

![C](https://img.shields.io/badge/C-2b2b2b?style=flat-square&logo=c&logoColor=d0d0d0)
![Python](https://img.shields.io/badge/Python-333333?style=flat-square&logo=python&logoColor=d0d0d0)
![Bash](https://img.shields.io/badge/Bash-3b3b3b?style=flat-square&logo=gnubash&logoColor=d0d0d0)
![Arch](https://img.shields.io/badge/Arch_Linux-434343?style=flat-square&logo=archlinux&logoColor=d0d0d0)
![Docker](https://img.shields.io/badge/Docker-4b4b4b?style=flat-square&logo=docker&logoColor=d0d0d0)
![Git](https://img.shields.io/badge/Git-535353?style=flat-square&logo=git&logoColor=d0d0d0)

</div>

### `.symtab` — projects

| Symbol | Type | Purpose | State |
| :--- | :--- | :--- | :--- |
| `elf_inspector` | Python / C | ELF analysis | planned |
| `crash_analyzer` | Python | Crash triage and dedup | planned |
| `fuzzing_lab` | C / Python | Harnesses and seed corpora | planned |
| `memory_lab` | C | Stack and heap fundamentals | planned |

<details>
<summary><code>.bss</code> — still being initialized (current labs)</summary>
<br/>

- **Fuzzing-101:** instrumenting targets with sanitizers and triaging the corpus.
- **Memory corruption:** stack and heap bug classes, allocator behavior, crash determinism.
- **Tooling:** small CLI utilities for ELF inspection, diffing and automation.

</details>

---

<div align="center">

[![GitHub](https://img.shields.io/badge/github-pemos--dev-1c1c1c?style=flat-square&logo=github&logoColor=d0d0d0)](https://github.com/pemos-dev)
![Views](https://komarev.com/ghpvc/?username=pemos-dev&style=flat-square&color=555555&label=views)

<sub><code>exit(0)</code></sub>

</div>
