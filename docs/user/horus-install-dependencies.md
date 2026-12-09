# Setup and Installation Guide

This guide explains how to install the external tools commonly used with Horus.

You do NOT need all of these tools to use Horus.
Running `horus-cli.jar` only requires Java.

Use this guide only if another guide points you here.

---

## Required

### Java (JDK 17 or newer)

Check your Java version:

```bash
java -version
```

If Java is missing or too old, install a JDK 17+ distribution.

Recommended:
- Eclipse Temurin (Adoptium)
- OpenJDK packages from your OS

---

## Optional: Tools to build Horus from source

Only needed if you do not already have a prebuilt `horus-cli.jar`.

- Git
- Maven 3

Verify:

```bash
git --version
mvn -version
```

Then build from the repository root:

```bash
mvn package
```

The executable is written to `horus-cli/target/horus-cli-<version>.jar`.

---

## Optional: Tools to view diagrams

Horus generates text files in two formats:

- PlantUML (`.puml`): the class diagram
- Mermaid (`.mmd`): the entity, dependency, reactor and container diagrams

`.mmd` files can be viewed with no installation at all, in the
[Mermaid Live Editor](https://mermaid.live), on GitHub, or in editors with
Mermaid support (for example, VS Code with a Mermaid extension).

To render diagrams as images locally, you may install:

- PlantUML and Graphviz (`dot`), for `.puml` files
- Node.js and Mermaid CLI (`mmdc`), for `.mmd` files

These tools are optional.

---

## Linux (Debian / Ubuntu / CodeSpaces)

```bash
sudo apt update
sudo apt install -y maven git plantuml graphviz nodejs npm
npm install -g @mermaid-js/mermaid-cli
```

Verify:

```bash
mvn -version
plantuml -version
dot -V
mmdc --version
```

---

## macOS (Homebrew)

Install Homebrew if needed:
https://brew.sh

Then:

```bash
brew install maven git plantuml graphviz node
npm install -g @mermaid-js/mermaid-cli
```

If Homebrew asks to install additional command-line tools,
accept the prompt. A full Xcode installation is NOT required.

Verify:

```bash
mvn -version
plantuml -version
dot -V
mmdc --version
```

---

## Windows

### Option A: WSL (recommended)

If you are using WSL (Ubuntu), follow the Linux instructions above.

### Option B: Native Windows

1. Install Maven and Git (only to build from source):
   - via Chocolatey:
     ```powershell
     choco install maven git
     ```
   - or from https://maven.apache.org and https://git-scm.com

2. Install Graphviz:
   https://graphviz.org/download/

3. Install PlantUML:
   - via Chocolatey:
     ```powershell
     choco install plantuml
     ```
   - or download the PlantUML JAR from:
     https://plantuml.com

4. Install Node.js (https://nodejs.org) and then Mermaid CLI:
   ```powershell
   npm install -g @mermaid-js/mermaid-cli
   ```

Make sure `mvn`, `dot` and `mmdc` are available on your PATH.

Verify:

```powershell
mvn -version
plantuml -version
dot -V
mmdc --version
```

---

## Notes

- Horus does not bundle PlantUML, Graphviz or Mermaid
- Rendering diagrams is intentionally external
- Keeping tools separate makes Horus easier to script and automate

---

## Where this guide is referenced

This guide is referenced from:
- [Getting Started (bash)](horus-gs-bash.md)
- [Getting Started: View diagrams as SVG](horus-gs-svg.md)

You do not need to read this guide unless one of those links points you here.
