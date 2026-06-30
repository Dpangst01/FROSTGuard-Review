# Build Instructions for FROSTGuard

## Prerequisites Installation

### 1. Install Rust
```bash
# Install Rust (if not already installed)
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env

# Add WebAssembly target
rustup target add wasm32-unknown-unknown
```

### 2. Install wasm-pack
```bash
# Install wasm-pack
cargo install wasm-pack

# Or install via npm (alternative)
npm install -g wasm-pack
```

### 3. Install Node.js (for development server)
```bash
# Download and install Node.js from https://nodejs.org/
# or use your package manager
```

## Build Process

### Step 1: Build the WebAssembly Module
```bash
wasm-pack build --target web --out-dir pkg
```

### Step 2: Start Development Server
```bash
# Option 1: Using Python
python -m http.server 8080

# Option 2: Using Node.js serve
npx serve .

# Option 3: Using Node.js http-server
npx http-server .
```

### Step 3: Open in Browser
Navigate to `http://localhost:8080` in your web browser.

## Production Build
```bash
# Build optimized WASM
wasm-pack build --target web --out-dir pkg --release

# The optimized files will be in the pkg/ directory
```

## Testing
```bash
# Run Rust tests
cargo test

# Run WASM tests (requires browser)
wasm-pack test --headless --firefox
```

## Troubleshooting

### Common Issues

1. **wasm-pack not found**: Make sure you've installed wasm-pack and it's in your PATH
2. **Build fails**: Check that you have the wasm32-unknown-unknown target installed
3. **Browser errors**: Ensure you're serving the files via HTTP, not opening HTML directly

### Manual Build (if wasm-pack fails)

If wasm-pack is not available, you can build manually:

```bash
# Build the WASM file
cargo build --target wasm32-unknown-unknown --release

# Create bindings manually (this is complex, wasm-pack is recommended)
wasm-bindgen target/wasm32-unknown-unknown/release/frostguard.wasm --out-dir pkg --target web
```

## File Structure After Build

```
frostguard/
├── pkg/
│   ├── frostguard.js          # JavaScript bindings
│   ├── frostguard_bg.wasm     # Compiled WebAssembly
│   ├── frostguard.d.ts        # TypeScript definitions
│   ├── frostguard.js.map      # Source map
│   └── package.json           # Generated package info
├── index.html                 # Web interface
└── README.md                  # Documentation
```
