# BeforeShare
**Your local-first privacy workspace for AI.**

BeforeShare is an experimental, free browser tool that helps you minimize sensitive information before sharing documents or prompts with an AI assistant. It runs entirely client-side; it requires no accounts, tokens, paid APIs, or backend.

## Features in v0.2
- Find common emails, phone numbers, payment-card-like numbers (Luhn check), IBANs, IPv4 addresses, common secret patterns, and multilingual labelled identifiers (including labels without punctuation) and possible unlabelled identifiers in several common national formats.
- Add personal names, addresses or project names manually; review every match. Possible identifiers are marked for review and masked by default; a match is not proof that a value is a real national ID. Coverage is not universal.
- Replace selected spans with session-scoped pseudonyms and restore them in a returned AI reply, or use permanent masks.
- Manually cover screenshot areas with opaque rectangles and export a flattened PNG.
- No telemetry, external assets, or content uploads. This application does not write text, images or the map to browser storage. The hosting service receives ordinary requests for the application itself; clipboard and downloaded files follow device settings.

## Use
Open `dist/index.html` via any static web host. Run a local preview:
```sh
python -m http.server 8000 --directory dist
```
Then open http://localhost:8000. Internet access is not needed for the tool once all its static files are available locally. For GitHub Pages, publish the `dist` folder using the provided workflow. Use **Try example** for fictional data.

## Important limitations
This is beta software, not a security boundary. Pattern matching is imperfect, cannot reliably identify arbitrary names/addresses, and may miss sensitive data or flag harmless text. Phones and identifiers vary by country. Always inspect the result and add missed values before sharing. Do not submit financial credentials, passwords, highly sensitive documents, or other people's data to an AI. Private tokens are a reversible local substitution, not encryption or anonymization; surrounding context may still reveal identities. Restoring only works with the exact tokens from the current unmodified scan. Do not share the restored text or the original file accidentally. The screenshot feature is manual: exported PNGs re-encode pixels, but cannot hide information outside the rectangles or inferred from surrounding content. Do not hide information that is required to understand a document.
No claims about automatic fact checking, AI-generated media detection or phishing safety are made in v0.2.

## Tests
```sh
node --test tests/core.test.cjs
```

## Roadmap
- Better multilingual detection and locally running ML, with independently evaluated quality.
- On-device OCR with mandatory human review.
- Accessible image masking controls and secure document handling.
- A source-checking workflow for AI answers without unsupported accuracy claims.

Contributions welcome! See CONTRIBUTING.md. Code: MIT.

## Identity detection coverage (v0.2)
- Moroccan-style alphanumeric candidates (including case variants, spaces and hyphens), and multilingual identity labels (English, French, Spanish, Arabic and common acronyms).
- Format candidates for US SSN, UK National Insurance, Spanish DNI/NIE, Brazilian CPF, Indian Aadhaar/PAN and grouped French social security identifiers. These are format-based suggestions, not validated identities; ordinary codes may share the same shape.
- Sources for example formats: [US SSA](https://secure.ssa.gov/apps10/poms.nsf/lnx/0110201030), [UK government](https://www.gov.uk/national-insurance/your-national-insurance-number), [UIDAI](https://uidai.gov.in/en/glossary). Contributions with synthetic tests for additional countries are welcome.
