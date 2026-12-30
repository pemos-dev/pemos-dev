<div align="center">
  <img src="./assets/header.svg" width="100%" alt="Pemos - Vulnerability Research" />
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=16&pause=1200&color=9A9A9A&center=true&vCenter=true&width=600&lines=%24+.%2Fharness+--fuzz;%5B!%5D+crash+found%2C+triaging...;%5B%2B%5D+root+cause+identified" alt="Animated terminal" />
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

### `.interactive` — click a command

<details>
<summary><code>$ cat focus.txt</code></summary>

```text
ELF internals, coverage-guided fuzzing, crash analysis, memory safety
```

</details>

<details>
<summary><code>$ ./workflow --verbose</code></summary>

1. Map the attack surface.
2. Write a harness and build it with ASan/UBSan.
3. Fuzz, then deduplicate the crashes.
4. Find the root cause in GDB.
5. Write a minimal PoC and a mitigation note.

</details>

<details>
<summary><code>$ ./crackme</code> — can you decode this?</summary>

```text
6b 65 65 70 20 66 75 7a 7a 69 6e 67
```

<details>
<summary>show answer</summary>

`keep fuzzing`

</details>
</details>

---

### `.contrib` — activity

<div align="center">
  <img src="https://raw.githubusercontent.com/pemos-dev/pemos-dev/refs/heads/main/.github/workflows/snake.yml" width="100%" alt="Contribution snake" />
</div>

<br/>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:3B4048,100:1C1F24&height=42&section=header&text=CONNECT%20WITH%20ME&fontSize=18&fontColor=FFFFFF&fontAlignY=50" width="100%" alt="Connect with me" />

[![Email](https://img.shields.io/badge/EMAIL-pemos.dev%40gmail.com-1c1c1c?style=for-the-badge&logo=gmail&logoColor=d0d0d0)](mailto:pemos.dev@gmail.com)
![Discord](https://img.shields.io/badge/DISCORD-pemos__dev-1c1c1c?style=for-the-badge&logo=discord&logoColor=d0d0d0)
[![CTFtime](https://img.shields.io/badge/CTFTIME-282738-1c1c1c?style=for-the-badge)](https://ctftime.org/user/282738)
[![GitHub](https://img.shields.io/badge/GITHUB-pemos--dev-1c1c1c?style=for-the-badge&logo=github&logoColor=d0d0d0)](https://github.com/pemos-dev)

![Views](https://komarev.com/ghpvc/?username=pemos-dev&style=flat-square&color=555555&label=views)

<sub><code>exit(0)</code></sub>

</div>
