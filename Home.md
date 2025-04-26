## Mockup Sundae Swap Decentralized Exchange (MSSD) Wiki

Welcome to the MSSD project! This wiki page will guide new developers through setting up, building, and contributing to the Mockup Sundae Swap Decentralized Exchange using Cabal.

---

### Table of Contents
1. [[Introduction](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#introduction)](#introduction)
2. [[Prerequisites](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#prerequisites)](#prerequisites)
3. [[Cloning the Repository](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#cloning-the-repository)](#cloning-the-repository)
4. [[Setting Up Your Haskell Environment](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#setting-up-your-haskell-environment)](#setting-up-your-haskell-environment)
5. [[Cabal Basics for MSSD](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#cabal-basics-for-mssd)](#cabal-basics-for-mssd)
   - [[Updating Package Lists](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#updating-package-lists)](#updating-package-lists)
   - [[Configuring the Project](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#configuring-the-project)](#configuring-the-project)
   - [[Building](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#building)](#building)
   - [[Running](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#running)](#running)
   - [[Testing](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#testing)](#testing)
6. [[Directory Structure](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#directory-structure)](#directory-structure)
7. [[Common Tasks](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#common-tasks)](#common-tasks)
   - [[Repl / GHCi](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#repl--ghci)](#repl--ghci)
   - [[Adding Dependencies](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#adding-dependencies)](#adding-dependencies)
   - [[Generating Documentation](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#generating-documentation)](#generating-documentation)
8. [[Contributing Guidelines](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#contributing-guidelines)](#contributing-guidelines)
9. [[Troubleshooting](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#troubleshooting)](#troubleshooting)
10. [[Useful References](https://chatgpt.com/c/680c70f3-b2e4-8012-9d57-c73d5262279b#useful-references)](#useful-references)

---

## 1. Introduction
The **Mockup Sundae Swap Decentralized Exchange (MSSD)** is a teaching implementation of a decentralized exchange on Cardano. It demonstrates core concepts such as token creation, order matching, and liquidity pools using Haskell and Plutus.

This tutorial focuses on using **Cabal**—the Haskell build tool—to compile, build, and run MSSD locally.

## 2. Prerequisites
Before you begin, ensure you have:

- **GHC (The Glasgow Haskell Compiler)** installed (recommended version 8.10.x or later).
- **Cabal** installed (version 3.0 or later).
- **Git** for version control.
- A working **Cardano CLI** and local testnet (optional, if you want on-chain testing).
- Basic familiarity with the command line (bash, zsh, etc.).

## 3. Cloning the Repository
1. Open a terminal.
2. Choose a directory and run:
   ```bash
   git clone https://github.com/wimsio/coxygen-mssd.git
   cd coygen-mssd
   ```

## 4. Setting Up Your Haskell Environment
We recommend using [[GHCup](https://www.haskell.org/ghcup/)](https://www.haskell.org/ghcup/) to manage GHC and Cabal installations:

```bash
# Install GHCup if not present
curl --proto '=https' --tlsv1.2 -sSf https://get-ghcup.haskell.org | sh

# Install GHC and Cabal
ghcup install ghc 8.10.7
ghcup install cabal 3.6.0.0

ghc --version    # should show 8.10.7
cabal --version  # should show 3.6.0.0
```

## 5. Cabal Basics for MSSD
All Cabal commands below assume you’re in the project root (`coygen-mssd/`).

### Updating Package Lists
Before building, fetch the latest package index:
```bash
cabal update
```

### Configuring the Project
Generate the local build environment:
```bash
cabal v2-configure --enable-tests --enable-benchmarks
```
- `--enable-tests` allows running unit and property tests.
- `--enable-benchmarks` enables performance benchmarks.

### Building
Compile the entire project:
```bash
cabal v2-build all
```
To build a specific component (e.g., the main executable):
```bash
cabal v2-build mssd-exe
```

### Running
After a successful build, run the executable:
```bash
cabal v2-run mssd-exe
```
This starts the simulation of the DEX with in-memory tokens and orders.

### Testing
Run the test suite:
```bash
cabal v2-test
```
Look for output indicating passed and failed tests.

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

## 7. Common Tasks

### Repl / GHCi
Launch an interactive session:
```bash
cabal v2-repl
```
You can import modules, test functions, and prototype.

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

### Generating Documentation
```bash
cabal v2-haddock --html --haddock-all
```
Browse docs in `dist-newstyle/build/.../doc/html/index.html`.

## 8. Contributing Guidelines
- Fork the repository and open a feature branch:
  ```bash
  git checkout -b feature/my-cool-feature
  ```
- Commit logically and write clear messages.
- Push your branch and open a pull request.
- Ensure all tests pass and code builds cleanly.

## 9. Troubleshooting
- **Build failures:** Check error messages for missing dependencies or syntax errors.
- **Cabal version issues:** Confirm `cabal --version`. If mismatched, use `ghcup` to switch.
- **Stale artifacts:** Run `cabal clean` then rebuild.

## 10. Useful References
- [[Cabal User Guide](https://cabal.readthedocs.io/)](https://cabal.readthedocs.io/)
- [[GHCup Documentation](https://www.haskell.org/ghcup/)](https://www.haskell.org/ghcup/)
- [[Haskell.org](https://www.haskell.org/)](https://www.haskell.org/)
- [[Contributor Covenant CoC](https://www.contributor-covenant.org/)](https://www.contributor-covenant.org/)

---

Happy coding on MSSD! If you run into issues or have questions, please open an issue or join our discussion channels.