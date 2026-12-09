# Getting Started: View diagrams as SVG (local rendering)

Scalable Vector Graphics (SVG) is an XML-based vector graphics format for defining two-dimensional graphics.

This guide shows how to render Horus-generated diagrams as SVG images using local tools:

- PlantUML (`.puml`) files, such as `class-diagram.puml`
- Mermaid (`.mmd`) files, such as `entity-diagram.mmd`, `dependencies.mmd`, `pom.mmd`, `reator.mmd` and `c2.mmd`

No IDE is required.

> Verified with Horus 0.9.5-SNAPSHOT

---

## What you will need

- A **terminal**
- **JDK 17 or newer**
- For `.puml` files: PlantUML and Graphviz (`dot`)
- For `.mmd` files: Node.js and Mermaid CLI (`mmdc`)
- A web browser

See [Setup and Installation Guide](horus-install-dependencies.md) to install them.

> **Tip**
> If you only want to look at the `.mmd` files, you do not need to install anything:
> paste them into the [Mermaid Live Editor](https://mermaid.live) or open them on GitHub.

---

## Step 1: Make sure you have diagram files

This guide assumes you already ran [Getting Started (bash)](horus-gs-bash.md) and have:

docs/diagrams/src/class-diagram.puml
docs/diagrams/src/entity-diagram.mmd

If not, generate them first using the main guide.

---

## Step 2: Install the rendering tools

Follow the [Setup and Installation Guide](horus-install-dependencies.md) for your system and verify:

```bash
plantuml -version
dot -V
mmdc --version
```

---

## Step 3: Generate SVG diagrams

From your project root:

### PlantUML files

```bash
plantuml -tsvg -o svg docs/diagrams/src/*.puml
```

The `-o` folder is relative to the `.puml` files, so the SVGs are written to `docs/diagrams/src/svg/`.

### Mermaid files

```bash
mkdir -p docs/diagrams/src/svg
for f in docs/diagrams/src/*.mmd; do
  mmdc -i "$f" -o "docs/diagrams/src/svg/$(basename "${f%.mmd}").svg"
done
```

Example result:

docs/diagrams/src/
- class-diagram.puml
- entity-diagram.mmd
- svg/
  - class-diagram.svg
  - entity-diagram.svg

---

## Step 4: Open the SVG

Linux:
```bash
xdg-open docs/diagrams/src/svg/class-diagram.svg
```

macOS:
```bash
open docs/diagrams/src/svg/class-diagram.svg
```

Windows:
```powershell
start docs\diagrams\src\svg\class-diagram.svg
```

You may also open the SVG in a web browser, VS Code, or vector tools such as Inkscape.

---
