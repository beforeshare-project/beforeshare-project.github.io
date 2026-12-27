<p align="center"><img src="docs/demo.svg" alt="BeforeShare illustration: personal details become local placeholders before sharing with an AI assistant" width="900"></p>

<h1 align="center">BeforeShare</h1>
<p align="center"><strong>Think before you share.</strong><br>Redact sensitive information before you use AI. Restore the original values locally afterwards.</p>
<p align="center">
  <a href="https://beforeshare-project.github.io/"><strong>Try BeforeShare — free, no account</strong></a>
  · <a href="https://github.com/beforeshare-project/beforeshare-project.github.io/releases">Releases</a>
  · <a href="CONTRIBUTING.md">Contribute</a>
</p>
<p align="center">
  <strong>MIT license · v0.2 beta</strong><br>
  <a href="https://github.com/beforeshare-project/beforeshare-project.github.io/actions/workflows/pages.yml"><img alt="Tests and deployment" src="https://github.com/beforeshare-project/beforeshare-project.github.io/actions/workflows/pages.yml/badge.svg"></a>
</p>

## Why BeforeShare?

AI can help draft an email, summarize a document or review code. But your prompt may contain email addresses, identity numbers, credentials or other information the AI does not need.

BeforeShare helps you review and replace those details before you share. There is no account, paid API, or backend required. Detection and replacement run in your browser.

## How it works

1. Paste text into the workspace and run **Scan for sensitive data**.
2. Review the matches. Add names, addresses, or project terms that the automatic detector missed.
3. Copy the protected text or download it. Share only what is necessary.
4. Optionally paste the AI response into **Restore reply** to substitute the original values locally.

**Example (fictional data):**

```text
Before: Email demo@example.com. Reference AB123456.
After:  Email [EMAIL_1]. Reference [ID_1].
```

## What works today

| Feature | Description |
| --- | --- |
| Text protection | Emails, phones, payment-card-like numbers (Luhn), IBANs, IPv4 addresses and common secret patterns |
| Identity candidates | Multilingual labelled identifiers and several unlabelled national formats; uncertain matches are marked for review |
| Custom terms | Hide personal names, addresses or other values manually |
| Private tokens | Reversible local placeholders within the current unchanged session |
| Permanent masks | Replace selected matches without storing a restoration map |
| Image masking | Manually cover sensitive screenshot areas and export flattened PNG pixels |

## Privacy by design

- No text or image uploads, telemetry scripts, analytics or cloud model calls in the application.
- Inputs and token maps stay in tab memory; they are not persisted by the application.
- Reset or refresh clears the current map. Clipboard and exported files remain under your device's control.
- The hosting service still receives ordinary website requests (such as IP addresses). It does not receive your pasted text or chosen image from this app.
- You can run the same static files offline after downloading them.

**Important:** This is beta software, not a security boundary. Rule-based matching may miss sensitive information or flag ordinary text; names and addresses are not reliably auto-detected. Review all output before sharing. Never submit passwords, financial credentials or highly sensitive information to an AI. Tokens are reversible substitutions, not encryption or anonymization. The screenshot feature is manual; review the exported image for unmasked details.

## Try it locally

Clone or download the repository, then from its root:

```sh
python -m http.server 8000 --directory dist
```

Open [localhost:8000](http://localhost:8000). No dependencies are needed for normal browser use. To run the tests with Node.js:

```sh
node --test tests/core.test.cjs
```

The GitHub Pages workflow runs the tests before deployment.

## Identity detection coverage (v0.2)

Moroccan-style alphanumeric candidates (including case variants, spaces and hyphens), plus common identity labels in English, French, Spanish and Arabic. The detector also recognizes candidate shapes for US SSN, UK National Insurance, Spanish DNI/NIE, Brazilian CPF, Indian Aadhaar/PAN and grouped French social security identifiers.

These are format-based suggestions, not validated identities or universal coverage. Possible identifiers are selected by default and visibly marked for human review. Sources for example formats: [US SSA](https://secure.ssa.gov/apps10/poms.nsf/lnx/0110201030), [UK government](https://www.gov.uk/national-insurance/your-national-insurance-number), [UIDAI](https://uidai.gov.in/en/glossary).

## Roadmap

- Better multilingual detection with synthetic test cases and measured false positives.
- Local PDF text extraction and on-device image OCR.
- Local name and address detection with evaluated quality.
- Accessible image masking and a source-checking workflow for AI answers.

These are proposed features, not currently available.

## Help improve BeforeShare

We welcome bug reports, accessible UI improvements, translations, and new detection rules for underserved countries and languages. Use only fictional data in issues, tests, and screenshots. See [CONTRIBUTING.md](CONTRIBUTING.md) and the [open issues](https://github.com/beforeshare-project/beforeshare-project.github.io/issues).

If BeforeShare helps you, consider giving it a star to help others discover it.

**License:** [MIT](LICENSE) · Free and open source. Made for thoughtful AI use.
