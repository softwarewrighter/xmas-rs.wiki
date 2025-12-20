# Build and Deployment

This page covers the build process, development workflow, and deployment strategies for xmas-rs.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Build System](#build-system)
- [Build Process](#build-process)
- [Development Workflow](#development-workflow)
- [Production Build](#production-build)
- [Deployment](#deployment)
- [CI/CD](#cicd)

---

## Prerequisites

### Required Tools

```mermaid
flowchart LR
    subgraph Required[Required Tools]
        RUST[Rust Toolchain]
        WASM[wasm32-unknown-unknown target]
        TRUNK[Trunk CLI]
    end

    subgraph Optional[Optional Tools]
        CLIPPY[Clippy]
        RUSTFMT[rustfmt]
    end

    RUST --> WASM
    RUST --> TRUNK
    RUST --> Optional
```

### Installation

**1. Install Rust** (if not already installed):
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

**2. Add WebAssembly target**:
```bash
rustup target add wasm32-unknown-unknown
```

**3. Install Trunk**:
```bash
cargo install --locked trunk
```

### Version Requirements

| Tool | Minimum Version | Recommended |
|------|-----------------|-------------|
| Rust | 1.85+ (2024 edition) | Latest stable |
| Trunk | 0.21+ | Latest |
| wasm-bindgen | Auto-managed | Latest |

---

## Build System

### Trunk Overview

Trunk is the build tool that orchestrates the entire build process:

```mermaid
flowchart TD
    subgraph TrunkProcess[Trunk Build Process]
        CONFIG[Read Trunk.toml]
        HOOK[Run pre-build hook]
        CARGO[Invoke cargo build]
        WASM[Process WASM output]
        BUNDLE[Bundle assets]
        OUTPUT[Write to dist/]
    end

    CONFIG --> HOOK
    HOOK --> CARGO
    CARGO --> WASM
    WASM --> BUNDLE
    BUNDLE --> OUTPUT
```

### Configuration Files

**Trunk.toml**:
```toml
[[hooks]]
stage = "build"
command = "sh"
command_arguments = ["-c", "echo 'Building Yew Christmas Lights app...'"]

[build]
target = "index.html"
dist = "dist"

[watch]
watch = ["src", "styles.css", "index.html", "images"]
ignore = ["dist", "docs"]

[serve]
addresses = ["127.0.0.1"]
port = 7030
```

**Cargo.toml** (key dependencies):
```toml
[package]
name = "xmas-rs"
version = "0.1.0"
edition = "2024"

[dependencies]
yew = { version = "0.21", features = ["csr"] }
web-sys = { version = "0.3", features = ["HtmlInputElement", "HtmlSelectElement"] }
```

### Build-time Code Injection

The `build.rs` script injects metadata at compile time:

```mermaid
flowchart LR
    subgraph BuildScript[build.rs]
        GIT[Get git SHA]
        TIME[Get timestamp]
        HOST[Get hostname]
    end

    subgraph EnvVars[Environment Variables]
        SHA[BUILD_GIT_SHA]
        TS[BUILD_TIMESTAMP]
        HN[BUILD_HOST]
    end

    subgraph MainRS[main.rs]
        CONST[const BUILD_* = env!]
        FOOTER[Footer display]
    end

    GIT --> SHA
    TIME --> TS
    HOST --> HN
    SHA --> CONST
    TS --> CONST
    HN --> CONST
    CONST --> FOOTER
```

---

## Build Process

### Compilation Pipeline

```mermaid
flowchart TD
    subgraph Source[Source Files]
        RS[main.rs ~1000 lines]
        SVG[13 SVG files]
        CSS[styles.css]
        HTML[index.html]
    end

    subgraph Compilation[Rust Compilation]
        PARSE[Parse Rust code]
        EMBED[Embed SVGs via include_str]
        MIR[Generate MIR]
        LLVM[LLVM IR]
        WASM_GEN[Generate WASM]
    end

    subgraph Binding[WASM Binding]
        BINDGEN[wasm-bindgen]
        JS[JavaScript glue code]
        WASM_OUT[Optimized WASM]
    end

    subgraph Bundle[Asset Bundling]
        HASH[Hash filenames]
        INJECT[Inject into HTML]
        COPY[Copy assets]
    end

    RS --> PARSE
    SVG --> EMBED
    EMBED --> PARSE
    PARSE --> MIR
    MIR --> LLVM
    LLVM --> WASM_GEN
    WASM_GEN --> BINDGEN
    BINDGEN --> JS
    BINDGEN --> WASM_OUT
    CSS --> HASH
    JS --> HASH
    WASM_OUT --> HASH
    HTML --> INJECT
    HASH --> INJECT
    INJECT --> COPY
```

### Build Commands

| Command | Purpose | Output |
|---------|---------|--------|
| `./scripts/dev.sh` | Development server | localhost:7030 |
| `./scripts/build.sh` | Development build | `dist/` |
| `trunk build --release --public-url /xmas-rs/` | GitHub Pages build | `dist/` |
| `cargo clippy --target wasm32-unknown-unknown` | Lint check | Warnings/errors |
| `cargo fmt` | Format code | Formatted source |
| `cargo test` | Run tests | Test results |

---

## Development Workflow

### Development Server

Start the dev server with hot reload:

```bash
./scripts/dev.sh
```

This runs on **port 7030** with automatic rebuilds on file changes.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Trunk as Trunk Server
    participant Browser as Browser
    participant WS as WebSocket

    Dev->>Trunk: ./scripts/dev.sh
    Trunk->>Browser: Serve at localhost:7030
    Trunk->>WS: Establish WebSocket

    loop Development
        Dev->>Dev: Edit source file
        Trunk->>Trunk: Detect change
        Trunk->>Trunk: Rebuild
        Trunk->>WS: Send reload signal
        WS->>Browser: Trigger reload
        Browser->>Trunk: Fetch new assets
    end
```

### Development Scripts

Located in `scripts/` directory:

| Script | Purpose |
|--------|---------|
| `dev.sh` | Start development server on port 7030 |
| `build.sh` | Run trunk build |
| `serve.sh` | Build and serve production |

### Code Quality Checks

```bash
# Format code
cargo fmt

# Run clippy (MUST target WASM)
cargo clippy --target wasm32-unknown-unknown

# Run tests
cargo test
```

---

## Production Build

### Release Build Process

```mermaid
flowchart TD
    START[Start Release Build] --> CLEAN[Clean previous build]
    CLEAN --> BUILD[trunk build --release --public-url /xmas-rs/]
    BUILD --> OPTIMIZE[WASM optimization]
    OPTIMIZE --> HASH[Hash asset filenames]
    HASH --> OUTPUT[Output to dist/]
    OUTPUT --> DOCS[Copy to docs/]
    DOCS --> VERIFY[Verify build]
```

### Build for GitHub Pages

**CRITICAL**: The `--public-url` flag is required for correct asset paths:

```bash
# Build with correct public URL
trunk build --release --public-url /xmas-rs/

# Copy to docs/ for GitHub Pages
rm -rf docs/*
cp -r dist/* docs/
touch docs/.nojekyll

# Verify
ls -la docs/
```

### Build Output Structure

```
dist/
├── index.html                    # Entry point
├── styles-[hash].css             # Hashed CSS (~12KB)
├── xmas-rs-[hash].js             # JavaScript glue (~26KB)
├── xmas-rs-[hash]_bg.wasm        # WebAssembly binary (~1MB)
└── favicon-[hash].ico            # Favicon
```

### Build Size Comparison

| Build Type | WASM Size | Total Size |
|------------|-----------|------------|
| Debug | ~2.8 MB | ~3.0 MB |
| Release | ~1.0 MB | ~1.1 MB |

---

## Deployment

### GitHub Pages

The project deploys from the `docs/` folder on the `main` branch.

```mermaid
flowchart LR
    subgraph Local[Local Development]
        CODE[Code Changes]
        BUILD[Release Build]
        DOCS[Copy to docs/]
    end

    subgraph GitHub[GitHub]
        PUSH[Push to main]
        PAGES[GitHub Pages]
        LIVE[Live Site]
    end

    CODE --> BUILD
    BUILD --> DOCS
    DOCS --> PUSH
    PUSH --> PAGES
    PAGES --> LIVE
```

**Complete Deployment Workflow**:
```bash
# 1. Run pre-commit checks
cargo fmt --check
cargo clippy --target wasm32-unknown-unknown
cargo test

# 2. Build for production
trunk build --release --public-url /xmas-rs/

# 3. Update docs folder
rm -rf docs/* && cp -r dist/* docs/ && touch docs/.nojekyll

# 4. Commit and push
git add .
git commit -m "Update build"
git push
```

**Live Demo**: https://softwarewrighter.github.io/xmas-rs/

### Alternative Deployment Options

#### Docker

```dockerfile
FROM nginx:alpine
COPY dist/ /usr/share/nginx/html/
EXPOSE 80
```

#### Static Hosting

The `dist/` folder can be deployed to any static host:
- Netlify
- Vercel
- Cloudflare Pages
- AWS S3 + CloudFront

---

## CI/CD

### Pre-commit Checklist

Before committing, ensure:

1. **Code is formatted**: `cargo fmt --check`
2. **No clippy warnings**: `cargo clippy --target wasm32-unknown-unknown`
3. **Tests pass**: `cargo test`
4. **docs/ is updated**: Run the deployment workflow

### Recommended Git Workflow

```mermaid
flowchart TD
    CHANGE[Make Changes] --> FORMAT[cargo fmt]
    FORMAT --> CLIPPY[cargo clippy --target wasm32]
    CLIPPY --> TEST[cargo test]
    TEST --> BUILD[trunk build --release --public-url /xmas-rs/]
    BUILD --> DOCS[Update docs/]
    DOCS --> COMMIT[git commit]
    COMMIT --> PUSH[git push]
    PUSH --> DEPLOY[GitHub Pages deploys automatically]
```

### Build Verification

After pushing, verify:
1. GitHub Pages build succeeds
2. Live demo loads correctly
3. All features work:
   - Settings mode configuration
   - Demo mode display
   - All 6 animation modes
   - All 13 shapes render correctly

---

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Assets 404 on GitHub Pages | Missing `--public-url` | Rebuild with `--public-url /xmas-rs/` |
| WASM not loading | Missing `.nojekyll` | Add `touch docs/.nojekyll` |
| Clippy fails | Wrong target | Use `--target wasm32-unknown-unknown` |
| Hot reload not working | Port in use | Check for processes on port 7030 |
| SVGs not displaying | Color replacement failed | Check SVG uses `fill="#000000"` |

### Debug Build Issues

```bash
# Verbose build output
trunk build --release -v

# Check WASM target is installed
rustup target list | grep wasm32

# Verify Trunk version
trunk --version

# Clean and rebuild
cargo clean && trunk build --release
```

---

**Related Pages**:
- [[Architecture]] - System architecture overview
- [[Component-Details]] - Component documentation
- [[Home]] - Wiki home page
