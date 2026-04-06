# em_python_gen

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

Emergence agent — generates Python source code from an [AlephTree](https://github.com/aleph-lang/aleph-syntax-tree) intermediate representation.

This agent is the Emergence network integration of the [`pythongen`](https://crates.io/crates/pythongen) aleph-lang crate.

---

## Role in the Aleph pipeline

```
Source code (any language)
      ↓  em_*_parser
  AlephTree (JSON)
      ↓  em_betareduction / em_constant_folding  (optional)
  AlephTree (JSON)
      ↓  em_python_gen  (this agent)
   Python source code
```

---

## Query protocol

**Input** (`body`): JSON-serialized `aleph_tree` embryo

**Output**: JSON array containing one `code` embryo:
```json
[{
  "type": "code",
  "properties": {
    "language": "python",
    "source_language": "erlang",
    "content": "# generated python..."
  }
}]
```

---

## Capabilities

```rust
vec!["generator", "python"]
```

---

## Deployment

```bash
git clone https://github.com/EmergenceSystem/em_python_gen
cd em_python_gen
cargo build --release
./target/release/em_python_gen
```

Configure via environment variables:
- `EM_DISCO_NODES` — comma-separated `host:port` list (default: `localhost:8080`)
- `EM_FILTER_JWT` — optional JWT token
- `EM_FILTER_RECONNECT_MS` — reconnect delay in ms (default: 5000)
