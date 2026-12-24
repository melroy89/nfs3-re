<p align="center">
  <img src="images/nfs3-re.png" alt="Need for Speed III: Hot Pursuit — Reverse Engineered" width="520">
</p>

<p align="center">Explore the code behind <strong>Need for Speed III: Hot Pursuit</strong> in Ghidra.</p>

Browse the assembly and decompiled code for `nfs3.exe` in a ready-to-open Ghidra project. All **4,046 identified internal functions** have names. You can explore the analysis without installing the game.

<p align="center">
  <a href="#clone-and-open">Open the project</a> &nbsp; | &nbsp;
  <a href="#analysis-and-evidence">Explore the analysis</a> &nbsp; | &nbsp;
  <a href="#contributing-and-license">Contribute</a>
</p>

![NFS III analysis in Ghidra](images/nfs3_ghidra.png)

## Clone and open

We use **Ghidra 12.1.4** with **JDK 21**. Keep `nfs3_decomp.gpr` and `nfs3_decomp.rep/` together.

<details>
  <summary>Install Ghidra and check your Java version</summary>

1. Download the latest stable release from [Ghidra releases](https://github.com/NationalSecurityAgency/ghidra/releases). Under **Assets**, choose the **`.zip` with `PUBLIC` in its name**, such as `ghidra_<version>_PUBLIC_<date>.zip`. Avoid the **Source code** archives.
2. Install the **64-bit JDK** required by that release, as documented in its bundled `GettingStarted.html`. The JDK includes the Java runtime; a standalone JRE is insufficient.
3. Extract Ghidra into a new directory and launch `./ghidraRun` on Linux/macOS or `ghidraRun.bat` on Windows.

On Debian, Ubuntu, Linux Mint, and derivatives where the default JDK provides Java 21:

```sh
sudo apt update
sudo apt install default-jdk
```

Check with `java -version` and `javac -version`. Older distribution releases may default to an older JDK. If needed, install [Temurin 21](https://adoptium.net/temurin/releases/?version=21) separately. If Ghidra asks for a Java location, select the JDK directory containing `bin/`.

</details>

```sh
git clone https://github.com/melroy89/nfs3-re.git
cd nfs3-re
```

1. In Ghidra, choose **File → Open Project** and select `nfs3-re/nfs3_decomp.gpr`.
2. Expand **Electronic Arts → Need For Speed III** and double-click **nfs3.exe**.
3. Pick a function in **Symbol Tree → Functions** to see its assembly and pseudocode.

Use **Window → Decompiler** to show the decompiler or press **G** to jump to an address.

<details>
  <summary>Why is the project file empty?</summary>

The `.gpr` file is a project marker. Ghidra stores the analysis in the matching `.rep` directory. The folder you see inside Ghidra belongs to that database.

```text
nfs3-re/
├── README.md
├── analysis/
│   ├── scripts/
│   └── evidence/
│       ├── runtime/
│       ├── probes/
│       ├── inventories/
│       ├── static/
│       └── audits/
├── nfs3_decomp.gpr
└── nfs3_decomp.rep/
    ├── project.prp
    ├── idata/
    └── versioned/
```

Save regularly. Save and close Ghidra before backing up the project, upgrading or committing database changes. See [release preparation](docs/RELEASE.md) for validation status.

</details>

## Analysis and evidence

The analysis covers a local **1.6.2** build based on [VEG’s Modern Patch v1.6.1](https://veg.by/en/projects/nfs3/). The repository does not yet provide a buildable game. Playing requires a separate installation and its assets.

- [Analysis index](analysis/README.md) lists research notes and supporting evidence.
- [Detailed findings](analysis/detailed-analysis-notes.md) explain how functions were identified and which behaviours still need verification.
- [Script guide](analysis/scripts/README.md) lists dependencies, inputs and commands for repeating the analysis.

<details>
  <summary>Which files changed in the local 1.6.2 build?</summary>

Only two files from the standalone game directory are tracked under [Electronic Arts/Need For Speed III](nfs3_decomp.rep/Electronic%20Arts/Need%20For%20Speed%20III/).

- `nfs3.exe` contains updated version and About text crediting VEG and Melroy.
- `FEDATA/MENUS/setup.mnu` displays `Visit veg.by (v1.6.2)` in the setup menu.

Ghidra saves annotations in its database without modifying the executable. See [target provenance](docs/TARGET.md) for file fingerprints.

</details>

<details>
  <summary>How we named functions and checked the decompiled code</summary>

Analysts assigned the function names. A few names remain generic, and the pseudocode reconstructs the compiled program. Static calculations, isolated instruction probes, installed-asset inventories and runtime observations each have different limitations.

We combined reverse-engineering tools, AI-assisted analysis, and hands-on testing:

- [Ghidra](https://github.com/NationalSecurityAgency/ghidra) provided disassembly, decompiled pseudocode, cross-references, and the saved analysis database.
- [Ghidra MCP](https://github.com/bethington/ghidra-mcp) connected the AI assistants to the live project for inspecting functions and saving names, types, labels, and comments.
- [REA MCP](https://github.com/morluto/rea) supported binary inspection and additional reverse-engineering investigations.
- **GPT 6.1 Sol**, assisted by **three Luna 6 sub-agents**, handled the main analysis and parallel investigations of smaller functions. Findings were reviewed before being incorporated into the project.
- **GPT 6 Astra** investigated the more complex code, including numerical routines, physics, rendering, and unresolved calling conventions.

Names and explanations were grounded in assembly, callers, constants, and data flow. Selected numerical routines were checked by executing extracted original instructions in isolated test harnesses. For questions requiring live behavior, Melroy played specific scenarios under **Wine** while runtime memory was inspected and compared with the static analysis.

Raw captures stay local under the ignored `analysis/captures/` directory.

</details>

## Contributing and license

[Open an issue](https://github.com/melroy89/nfs3-re/issues) to report a bug or suggest a game improvement. See the [contribution guide](CONTRIBUTING.md) and [instructions for sharing analysis](docs/SHARING.md).

<details>
  <summary>What to include in a bug report or feature request</summary>

- **Bug reports** should include the game and patch versions, operating system or Wine version, steps to reproduce, and expected and actual behaviour.
- **Feature requests** should describe what should change and why. Examples include multiplayer options, race settings and how police or traffic respond during a pursuit.

Each proposal needs investigation and in-game validation.

</details>

Original contributions are licensed under **Apache-2.0**. See [LICENSE](LICENSE) and [NOTICE](NOTICE). This does not relicense the game, VEG's patch, or imported third-party bytes in the databases. Review redistribution rights before publication.

Credit to Electronic Arts, VEG, and the Ghidra authors. This independent project claims no affiliation or endorsement.
