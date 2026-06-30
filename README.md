# FROSTGuard

A specialized, lightweight WebAssembly application for FROST (Flexible Round-Optimized Schnorr Threshold) signing operations.

## Overview

FROSTGuard is a client-side WASM application that provides secure threshold signature capabilities using the FROST algorithm. It runs entirely in the browser, ensuring that private keys and sensitive operations never leave the client's environment.

## Features

- **Pure WebAssembly**: High-performance cryptographic operations compiled to WASM
- **Client-side Security**: All private key operations happen locally in the browser
- **FROST Algorithm**: Implements the complete FROST threshold signing scheme
- **Modern Web Interface**: Clean, responsive UI for easy interaction
- **No Server Dependencies**: Runs entirely in the browser after loading

## Quick Start

### Prerequisites

- Rust with WebAssembly target: `rustup target add wasm32-unknown-unknown`
- wasm-pack: `cargo install wasm-pack`
- Node.js (for development)

### Building

1. Clone the repository
2. Build the WASM module:
   ```bash
   wasm-pack build --target web --out-dir pkg
   ```

3. Start a local server:
   ```bash
   python -m http.server 8080
   # or
   npx serve .
   ```

4. Open `http://localhost:8080` in your browser

## Usage

### 1. Key Generation

Generate a new keypair for threshold signing:
- Click "Generate New Keypair"
- Copy the secret key and public key for distribution

### 2. Initialize Signer

Set up a FROST signer with your share:
- Enter your secret share (hex format)
- Enter the group public key
- Enter all verifier public keys (one per line)
- Click "Initialize Signer"

### 3. Create Signature Share

Generate your contribution to the threshold signature:
- Enter the message to sign
- Enter your signer ID
- Click "Generate Nonce" to create a nonce pair
- Click "Create Signature Share" to generate your share

### 4. Aggregate Signatures

Combine multiple signature shares into a final signature:
- Collect signature shares from all participants
- Collect the corresponding commitments
- Enter them in JSON format
- Click "Aggregate Signatures"

### 5. Verify Signature

Verify a threshold signature:
- Enter the group public key
- Enter the original message
- Enter the aggregated signature
- Click "Verify"

## API Reference

### Core Classes

#### `FROSTSigner`
Main class for FROST signing operations.

```javascript
const signer = new FROSTSigner(secretShare, publicKey, verifierSet);
const signatureShare = signer.sign(message, signerId, noncePair);
const aggregatedSignature = signer.aggregate_signature(signatureShares, commitments);
```

#### `NoncePair`
Represents a nonce pair for FROST signing.

```javascript
const noncePair = new NoncePair();
console.log(noncePair.secret); // Secret nonce (hex)
console.log(noncePair.commitment.value()); // Commitment bytes
```

### Utility Functions

#### `generate_keypair()`
Generate a new keypair.

```javascript
const keypair = generate_keypair();
console.log(keypair.secret); // Secret key (hex)
console.log(keypair.public); // Public key (hex)
```

#### `verify_signature(publicKey, message, signature)`
Verify a FROST signature.

```javascript
const isValid = verify_signature(publicKey, message, signature);
```

## Security Considerations

- **Client-side Only**: All cryptographic operations happen in the browser
- **No Key Transmission**: Private keys never leave the client environment
- **Secure Random**: Uses cryptographically secure random number generation
- **Memory Safety**: Rust's memory safety guarantees prevent common vulnerabilities

## Technical Details

### Dependencies

- `curve25519-dalek`: Elliptic curve operations
- `wasm-bindgen`: JavaScript-Rust interoperability
- `sha2`: Cryptographic hash functions
- `serde`: Serialization/deserialization

### Algorithm Implementation

FROSTGuard implements the FROST algorithm with:
- Ed25519 curve for cryptographic operations
- SHA-512 for hash functions
- Secure nonce generation
- Proper binding factor computation
- Threshold signature aggregation

## Development

### Project Structure

```
frostguard/
├── src/
│   └── lib.rs          # Core Rust implementation
├── pkg/                # Generated WASM package
├── index.html          # Web interface
├── package.json        # Node.js dependencies
├── Cargo.toml          # Rust dependencies
└── README.md           # This file
```

### Building for Production

```bash
wasm-pack build --target web --out-dir pkg --release
```

### Testing

```bash
wasm-pack test --headless --firefox
```

## License

This project is released under the MIT License.

## Contributing

Contributions are welcome! Please ensure:
- All cryptographic operations are secure
- Code follows Rust best practices
- Tests are included for new features
- Documentation is updated

## Disclaimer

This is an educational implementation. For production use, ensure thorough security audits and consider using established cryptographic libraries.
