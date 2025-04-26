## Mockup Sundae Swap Decentralized Exchange (MSSD) Wiki

Welcome to the MSSD project! This single-page wiki will guide new developers through setting up, building, and contributing to the Mockup Sundae Swap Decentralized Exchange using Cabal.

---

### Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Cloning the Repository](#cloning-the-repository)
4. [Setting Up Your Haskell Environment](#setting-up-your-haskell-environment)
5. [Cabal Basics for MSSD](#cabal-basics-for-mssd)
   - [Updating Package Lists](#updating-package-lists)
   - [Configuring the Project](#configuring-the-project)
   - [Building](#building)
   - [Running](#running)
   - [Testing](#testing)
6. [Directory Structure](#directory-structure)
7. [Common Tasks](#common-tasks)
   - [Repl / GHCi](#repl-ghci)
   - [Adding Dependencies](#adding-dependencies)
   - [Generating Documentation](#generating-documentation)
8. [Contributing Guidelines](#contributing-guidelines)
9. [Troubleshooting](#troubleshooting)
10. [Useful References](#useful-references)

---

<a id="introduction"></a>
## 1. Introduction
The **Mockup Sundae Swap Decentralized Exchange (MSSD)** is a teaching implementation of a decentralized exchange on Cardano. It demonstrates core concepts such as token creation, order matching, and liquidity pools using Haskell and Plutus.

This tutorial focuses on using **Cabal**—the Haskell build tool—to compile, build, and run MSSD locally.

<a id="prerequisites"></a>
## 2. Prerequisites
Before you begin, ensure you have:

- **GHC (The Glasgow Haskell Compiler)** installed (recommended version 8.10.x or later).
- **Cabal** installed (version 3.0 or later).
- **Git** for version control.
- A working **Cardano CLI** and local testnet (optional, if you want on-chain testing).
- Basic familiarity with the command line (bash, zsh, etc.).

<a id="cloning-the-repository"></a>
## 3. Cloning the Repository
1. Open a terminal.
2. Choose a directory and run:
   ```bash
   git clone https://github.com/wimsio/coxygen-mssd.git
   cd coygen-mssd
   ```

<a id="setting-up-your-haskell-environment"></a>
## 4. Setting Up Your Haskell Environment
We recommend using GHCup to manage GHC and Cabal installations:

```bash
# Install GHCup if not present
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh

# Install GHC and Cabal
ghcup install ghc 8.10.7
ghcup install cabal 3.6.0.0

ghc --version    # should show 8.10.7
cabal --version  # should show 3.6.0.0
```

<a id="cabal-basics-for-mssd"></a>
## 5. Cabal Basics for MSSD
All Cabal commands below assume you’re in the project root (`coygen-mssd/`).

<a id="updating-package-lists"></a>
### Updating Package Lists
Before building, fetch the latest package index:
```bash
cabal update
```

<a id="configuring-the-project"></a>
### Configuring the Project
Generate the local build environment:
```bash
cabal v2-configure --enable-tests --enable-benchmarks
```
- `--enable-tests` allows running unit and property tests.
- `--enable-benchmarks` enables performance benchmarks.

<a id="building"></a>
### Building
Compile the entire project:
```bash
cabal v2-build all
```
To build a specific component (e.g., the main executable):
```bash
cabal v2-build mssd-exe
```

<a id="running"></a>
### Running
After a successful build, run the executable:
```bash
cabal v2-run mssd-exe
```
This starts the simulation of the DEX with in-memory tokens and orders.

<a id="testing"></a>
### Testing
Run the test suite:
```bash
cabal v2-test
```
Look for output indicating passed and failed tests.

<a id="directory-structure"></a>
## 6. Directory Structure
```plaintext
coygen-mssd/
├── src/              # Main Haskell source files
│   ├── Main.hs       # Entry point
│   ├── Token.hs      # Token creation and handling
│   ├── OrderBook.hs  # Matching engine logic
│   └── Utils.hs      # Helper functions
├── test/             # Test suite for modules
├── bench/            # Benchmark scripts
├── mssd.cabal        # Cabal project file
├── stack.yaml        # (Optional) Stack config
└── README.md         # Project overview
```

<a id="common-tasks"></a>
## 7. Common Tasks

<a id="repl-ghci"></a>
### Repl / GHCi
Launch an interactive session:
```bash
cabal v2-repl
```
You can import modules, test functions, and prototype.

<a id="adding-dependencies"></a>
### Adding Dependencies
1. Open `mssd.cabal`.
2. Under `build-depends`, add new libraries, e.g. `text`, `containers`:
   ```cabal
   build-depends:
       base >=4.14 && <4.16,
       text,
       containers
   ```
3. Re-run `cabal v2-configure` and `cabal v2-build`.

<a id="generating-documentation"></a>
### Generating Documentation
```bash
cabal v2-haddock --html --haddock-all
```
Browse docs in `dist-newstyle/build/.../doc/html/index.html`.

<a id="contributing-guidelines"></a>
## 8. Contributing Guidelines
- Fork the repository and open a feature branch:
  ```bash
  git checkout -b feature/my-cool-feature
  ```
- Commit logically and write clear messages.
- Push your branch and open a pull request.
- Ensure all tests pass and code builds cleanly.

<a id="troubleshooting"></a>
## 9. Troubleshooting
- **Build failures:** Check error messages for missing dependencies or syntax errors.
- **Cabal version issues:** Confirm `cabal --version`. If mismatched, use GHCup to switch.
- **Stale artifacts:** Run `cabal clean` then rebuild.

<a id="useful-references"></a>
## 10. Useful References
- [[Cabal User Guide](https://cabal.readthedocs.io/)](https://cabal.readthedocs.io/)  
- [[GHCup Documentation](https://www.haskell.org/ghcup/)](https://www.haskell.org/ghcup/)  
- [[Haskell.org](https://www.haskell.org/)](https://www.haskell.org/)  
- [[Contributor Covenant CoC](https://www.contributor-covenant.org/)](https://www.contributor-covenant.org/)

---

Happy coding on MSSD! If you run into issues or have questions, please open an issue or join our discussion channels.