# Repository Guidelines

## Project Structure & Module Organization
- `Package.swift` defines the Swift Package Manager (SPM) manifest, products, and targets.
- `Sources/SwiftikToken/` contains library code.
  - `Model/` holds token/encoding model types.
  - `BytePair/` contains byte-pair encoding logic.
  - `Resources/` stores `.tiktoken` data files processed by SPM.
- `Tests/SwiftikTokenTests/` contains XCTest-based unit tests.

## Build, Test, and Development Commands
- `swift build` — compile the library targets.
- `swift test` — run the XCTest suite in `Tests/`.
- `swift package describe` — inspect target/module layout (helpful when adding new files).

## Coding Style & Naming Conventions
- Indentation: 4 spaces, no tabs.
- Follow Swift API Design Guidelines (types in `UpperCamelCase`, methods/vars in `lowerCamelCase`).
- Keep filenames aligned with primary types (e.g., `Tokenizer.swift`, `TokenEncoder.swift`).
- No formatter is configured; keep changes consistent with existing style.

## Testing Guidelines
- Framework: XCTest.
- Test names use `test…` prefixes (e.g., `testEnglish`, `testSpecialTokens`).
- Add tests alongside new encodings or edge cases; prefer deterministic token lists.
- Run `swift test` before submitting changes.

## Commit & Pull Request Guidelines
- Commit messages follow a lightweight Conventional Commits style: `fix: …`, `chore: …`.
- Keep commits focused and descriptive; include scope when helpful.
- PRs should include: a short summary, test results (`swift test`), and any behavior changes or new resources added.

## Security & Configuration Tips
- Resource files under `Sources/SwiftikToken/Resources/` are packaged into the library; keep updates minimal and documented.
- Avoid embedding secrets or API keys in the repo.
