<h1 align="center">Angr - Binary Analysis Platform on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3178c6?style=flat" alt="Release 2026"></p>

<p align="center"><i>Angr - symbolic execution, CFG recovery, binary analysis, malware research</i></p>

<p align="center"><img src="./assets/cover.png" alt="Angr on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://highnodenet.github.io/angr/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Angr

Angr is an open source binary analysis platform from the angr project. It combines symbolic execution with a CFG recovery engine and runs on Windows for reverse engineering, malware triage, and vulnerability research against compiled binaries.

## Requirements
​
| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core x86-64 | Quad-core x86-64 |
| RAM | 8 GB | 16 GB or more |
| Network | Internet access for package install | Wired connection for large binaries |
| Storage | 4 GB free | 20 GB free SSD |
| Python | Python 3.9 | Python 3.11 with a dedicated venv |

## Recipes

### Recipe 1: Load a binary and list its functions

Inspect a PE or ELF file and confirm Angr sees the symbols you expect.

1. Open a terminal and activate your Angr virtual environment.
2. Run `python -c "import angr; p = angr.Project('sample.exe', auto_load_libs=False); print(p.loader.main_object)"`.
3. Print the function manager entries for symbol names and addresses.
4. Cross-check the entry point address against your disassembler.

**Gotcha:** Setting `auto_load_libs` to False avoids slow or failing resolution of system DLLs during load.

### Recipe 2: Recover a control flow graph for a function

Generate a CFG to map basic blocks and edges around a chosen routine.

1. Import `angr.analyses` in a Python script.
2. Create the project with `angr.Project('target.exe', auto_load_libs=False)`.
3. Call `CFGFast` and store the result, then inspect `cfg.functions`.
4. For one function, iterate its `blocks` and print each block address and successor edges.

**Gotcha:** CFGFast may miss indirect jump targets; switch to `CFGEmulated` when accuracy matters more than speed.

### Recipe 3: Find an input that reaches a target address

Use symbolic execution to solve for stdin bytes that drive execution to a specific branch.

1. Create a `SimulationManager` from a state at the program entry point.
2. Mark stdin as symbolic with `state.posix.get_fd(0)` and a sized symbolic buffer.
3. Explore while filtering out states that hit uninteresting addresses.
4. When a state reaches the target address, call `state.solver.eval` on the stdin bytes and print them.
​
**Gotcha:** Unconstrained symbolic lengths explode the state count; fix the input size to a concrete value first.

### Recipe 4: Set up a hook to stub an imported function

Replace a library call with a stub so analysis skips native code you cannot model.

1. Define a Python hook function that accepts a state and returns a `SimProcedure` result.
2. Register it with `project.hook(addr, hook=my_hook)` using the resolved import address.
3. Reload or restart the simulation from entry so the hook takes effect.
4. Verify the stub is hit by logging inside the hook body.

**Gotcha:** Hook the PLT or IAT address, not the symbol name, when the import is resolved lazily.

### Recipe 5: Run a typical crash triage over stdin

Drive symbolic stdin toward a crashing path and capture the concrete input.

1. Build the initial state and symbolize stdin as in Recipe 3.
2. Add a find condition for the faulting address or a check that the state is errored.
3. Explore with `sm.explore(find=...)` and a step limit.
4. Evaluate the stdin bytes on the found state and save them to a file.

**Gotcha:** Set a `step_limit` or use `SimulationManager` pruning, or memory grows until the process is killed.

### Recipe 6: Export and reload a project with a cached CFG

Persist analysis results so repeated sessions skip full CFG recovery.

1. Run `CFGFast` and serialize the project with `project.analyses.CFGFast()` results intact.
2. Pickle the loaded project or store the CFG to disk using your own naming scheme.
3. On the next session, reload the pickle and confirm `project.analyses.CFGFast` is not re-run.
4. Compare function counts between the cached and fresh runs to confirm parity.

**Gotcha:** Pickled Angr projects can break across version upgrades; rebuild the cache after updating Angr.

## FAQ

### Does Angr handle both PE and ELF binaries on Windows?

Yes. The loader auto-detects the container, so Windows PE files and Linux ELF samples both load directly, though imported library stubs still need hooking for native resolution.

### Can I use Angr without a full Python environment?

Angr is a Python library, so a working interpreter and its dependencies are required. A dedicated virtual environment is the standard way to keep the install isolated.

### How much memory does a symbolic execution run need?

It depends on path count and symbolic input size. Small stubs run in hundreds of megabytes, while unbounded loops over symbolic data can consume all available RAM, so cap exploration.

### Does Angr decompile binaries to C source?

No. Angr produces CFGs, symbolic states, and constraint solutions. For C-like output you need a separate decompiler fed with the recovered structure.

## Notes
​
Angr is developed and maintained by the angr project and its contributors. Windows, Python, and referenced third-party tools are trademarks of their respective owners. This page is an independent usage guide and is not an official angr project release.

<!-- m:e13ab1b859 -->

