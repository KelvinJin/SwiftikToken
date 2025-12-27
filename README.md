# SwiftikToken

A lightweight Swift implementation of OpenAI's tiktoken-style byte-pair encoding for turning text into token IDs. It ships common encoding vocabularies and exposes a simple async API for encoding strings.

## Features

- Built-in vocabularies: `cl100k_base`, `o200k_base`, `p50k_base`, `r50k_base`
- Special token handling with allow/deny controls
- Pure Swift, Swift Package Manager friendly
- macOS 13+ support

## Installation

Add SwiftikToken to your `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/<YOUR_ORG>/SwiftikToken.git", from: "1.0.0")
],

targets: [
    .target(
        name: "YourTarget",
        dependencies: ["SwiftikToken"]
    )
]
```

## Usage

```swift
import SwiftikToken

let tokenizer = Tiktoken(encoding: .cl100k)
let tokens = try await tokenizer.encode(
    text: "Hello, world!",
    allowedSpecial: [],
    disallowedSpecial: ["all"]
)

print(tokens)
```

### Encodings

`Encoding` currently supports:

- `.cl100k` → `cl100k_base.tiktoken`
- `.o200k` → `o200k_base.tiktoken`
- `.p50k` → `p50k_base.tiktoken`
- `.r50k` → `r50k_base.tiktoken`

### Special Tokens

Special tokens are derived from each encoding’s built-in map. By default, all special tokens are disallowed (`disallowedSpecial: ["all"]`).

- Allow specific specials with `allowedSpecial`
- Disallow specials with `disallowedSpecial`

If a disallowed special token appears in input, encoding throws.

## Development

```bash
swift build
swift test
```

## Project Layout

- `Sources/SwiftikToken/` — library code
- `Sources/SwiftikToken/Resources/` — packaged `.tiktoken` vocab files
- `Tests/SwiftikTokenTests/` — XCTest suite
