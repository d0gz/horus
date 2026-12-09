# Getting Started (bash)

This guide shows how to run **Horus CLI** from the command line and generate your first diagrams from a minimal Java source file.

No IDE is required.

> The instructions below were validated with **Horus 0.9.5-SNAPSHOT** (`horus-cli`).

---

## What you will need

- A **terminal**
- **JDK 17 or newer**
- **Git** and **Maven 3** (only if you build Horus yourself, see Step 3)
- A **text editor** (any: `vi`, `nano`, VS Code, etc.)

See [Setup and Installation Guide](horus-install-dependencies.md) if any of these is missing.

---

## Step 1: Open a terminal

Open your system terminal.

> **Tip**
> If you are using PowerShell, don’t worry — Horus works there too.
> Examples below assume a Unix-like shell.

---

## Step 2: Create a working directory

```bash
mkdir horus-gs
cd horus-gs
```

This directory will hold:
- a Java source file (`A.java`)
- the generated diagrams (under `docs/diagrams/src/`)
- the Horus CLI JAR file (`horus-cli.jar`)

---

## Step 3: Get Horus

Horus is distributed as a single executable JAR, `horus-cli.jar`.

**Option A: use a prebuilt JAR.** If you already have a compiled `horus-cli.jar` (for example, in the root folder of your local copy of the repository), copy it into your working directory:

```bash
cp /path/to/horus/horus-cli.jar .
```

**Option B: build it from source.**

```bash
git clone https://github.com/d0gz/horus.git
cd horus
mvn package
cp horus-cli/target/horus-cli-*-SNAPSHOT.jar ../horus-gs/horus-cli.jar
cd ../horus-gs
```

> **Note**
> `horus-cli/target/` also contains an `original-horus-cli-*.jar`. Do not use it:
> it does not include the dependencies and will not run on its own.

---

## Step 4: Verify Horus is working

Run:

```bash
java -jar horus-cli.jar --version
```

You should see the Horus version printed on the terminal, together with the versions of ASSIS, JavaParser, Maven Model, Java and your operating system.

✔ **Quick check:** if this works, Horus is correctly installed.

---

## Step 5: Create a minimal Java file

Create a file named `A.java` with a single class.

Using the command line:

```bash
cat <<EOF > A.java
class A {
}
EOF
```

This creates a simple Java type to analyze.

---

## Step 6: Run Horus

Run Horus in the current directory:

```bash
java -jar horus-cli.jar
```

Without `--modo`, Horus will:
- Scan Java source files in the current folder
- Generate the class diagram (`class-diagram.puml`, PlantUML) and the entity diagram (`entity-diagram.mmd`, Mermaid) under `docs/diagrams/src/`
- If the folder has a `pom.xml`, also generate the dependency diagrams (`dependencies.mmd`, `pom.mmd`) and the container diagram (`c2.mmd`)

This guide has no `pom.xml`, so only the class and entity diagrams are generated.

To generate a single diagram, use `--modo`:

```bash
java -jar horus-cli.jar --modo=class
```

> **Tip**
> Make your life easier by creating an alias:
> ```bash
> alias horus='java -jar /path/to/horus-cli.jar'
> ```
> Then simply run:
> ```bash
> horus
> ```
> You may add this alias to your `~/.bashrc` or `~/.zshrc`.

---

## Step 7: Open the generated diagram

Look for the generated `docs/diagrams/src/class-diagram.puml` file.

A minimal example looks like:

```text
@startuml "class-diagram"
...
class "A" {
}
@enduml
```

✔ You are done.

You have successfully generated a PlantUML class diagram from Java source code.

> **Tip**
> To see available options:
> ```bash
> java -jar horus-cli.jar --help
> ```
>
> In this guide, Horus effectively runs:
> ```bash
> java -jar horus-cli.jar . --source-path . -d docs/diagrams/src/
> ```
> These defaults work because the guide uses a flat directory structure.

At this point, you have text files that fully describe the diagrams:

- `docs/diagrams/src/class-diagram.puml` (PlantUML)
- `docs/diagrams/src/entity-diagram.mmd` (Mermaid)

From here, you may choose how to view them:

- `.mmd` files: open them in the [Mermaid Live Editor](https://mermaid.live), on GitHub, or in an editor with Mermaid support
- `.puml` files: render them locally as SVG (recommended) or use the PlantUML Online Server (no installation)

See:
- [Getting Started: View diagrams as SVG](horus-gs-svg.md)

---

## Next step: a real Spring project

Point Horus at the root of a Java Spring project built with Maven (the folder that contains its `pom.xml`):

```bash
# all default diagrams
java -jar horus-cli.jar my-project

# container diagram (C4 level 2) only
java -jar horus-cli.jar my-project --modo=c2

# modules of a multi-module project
java -jar horus-cli.jar my-project --modo=reator
```

See the [README](../../README.md) for every mode, option and the user catalog.

---

## Found a problem?

If something did not work as expected, please report it:

👉 https://github.com/d0gz/horus/issues

When reporting an issue, include:
- Horus version information (`--version`)
- the command you ran
- any error message or screenshot

---

## Final note

Horus is a **static analysis tool**.

It does not:
- execute Java code
- require a build of the analyzed project
- resolve the effective POM or transitive dependencies
- infer runtime behavior (for example, HTTP calls between services)

It simply reads the `pom.xml` and the Java source files and exposes their structure.
What the sources do not support is not drawn.

---
