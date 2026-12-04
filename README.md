<div align="center">

<img src="assets/header.svg" width="100%" alt="andrew">

</div>

<img src="assets/whoami.svg" width="100%" alt="whoami: andrew. c# and c++. into anti-cheat, reverse engineering and windows internals.">

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

### about

hey, i'm andrew. i build low-level tooling in c# and c++, mostly around game security: how anti-cheats decide what counts as a cheat, how people try to get around them, and how to close those gaps.

i like work where correctness actually matters, so i test things hard. differential fuzzing, ci on every push, and reading the intel manual until it makes sense.

**open to:** internships and junior roles in security, reverse engineering, anti-cheat, systems or tooling.

<div align="center"><img src="assets/divider2.svg" width="100%" alt=""></div>

### featured

#### [dissect](https://github.com/NotAndrew169/dissect): x86-64 disassembler from scratch (c++20)

- written from scratch in c++20 with no dependencies, decoding straight from the intel sdm tables
- differentially fuzzed against [zydis](https://github.com/zyantific/zydis): **30m inputs, 0 mismatches**, plus 20m more in ci on every push
- **found a decoding bug in zydis 4.1.1** (`67`-prefixed sib with rex.b and an r13d base drops the disp32), documented with a repro and a regression test
- supports pe input (`--pe notepad.exe`) and raw hex, and failing inputs get uploaded from ci as reproducible byte strings

<div align="center"><img src="assets/divider2.svg" width="100%" alt=""></div>

### skills

<div align="center">

![C#](https://img.shields.io/badge/c%23-05070d?style=for-the-badge&logo=dotnet&logoColor=a9cbff)
![C++](https://img.shields.io/badge/c++20-05070d?style=for-the-badge&logo=cplusplus&logoColor=a9cbff)
![CMake](https://img.shields.io/badge/cmake-05070d?style=for-the-badge&logo=cmake&logoColor=a9cbff)
![Windows](https://img.shields.io/badge/windows_internals-05070d?style=for-the-badge&logo=windows&logoColor=a9cbff)
![x86](https://img.shields.io/badge/x86--64_asm-05070d?style=for-the-badge&logo=intel&logoColor=a9cbff)
![GitHub Actions](https://img.shields.io/badge/github_actions-05070d?style=for-the-badge&logo=githubactions&logoColor=a9cbff)

</div>

reverse engineering · debuggers & disassemblers · pe format · fuzzing & testing · anti-cheat design

<div align="center"><img src="assets/divider.svg" width="100%" alt=""></div>

### contact

<div align="center">

<a href="https://andrewssocials.netlify.app"><img src="https://img.shields.io/badge/andrewssocials.netlify.app-05070d?style=for-the-badge&logo=apple&logoColor=a9cbff&labelColor=05070d" alt="website"></a>
<a href="https://www.youtube.com/@NotAndreass"><img src="https://img.shields.io/badge/youtube-05070d?style=for-the-badge&logo=youtube&logoColor=a9cbff" alt="youtube"></a>
<a href="https://discord.com/users/661123979129389066"><img src="https://img.shields.io/badge/discord-05070d?style=for-the-badge&logo=discord&logoColor=a9cbff" alt="discord"></a>

</div>
