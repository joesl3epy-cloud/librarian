# Changelog

## 1.0.0 (2026-12-12)

### Scope and interaction

- Focuses first-reading guidance on the humanities and social sciences. Interdisciplinary requests are routed according to the reader's goal.
- Supports discovering a field, recommending and comparing books, checking editions, and planning a first reading.
- Defaults to Quick mode. Detailed mode and Chinese, English, or bilingual output can be selected independently.

### Assessment and evidence

- Uses separate classifications for reading function and difficulty. Quick uses the introductory, advanced, and specialist labels when the evidence supports a difficulty assessment.
- Checks identity, content, academic quality, reader fit, and alternatives before calling a recommendation verified. Sources must support the specific claim and edition. Facts, bounded inferences, and unknowns are kept distinct.
- Keeps academic quality and goal fit separate. Explains consequential trade-offs and allows either of two suitable books to serve as the first read.
- Flags missing evidence and respects hard constraints. A lone verified candidate requires a documented search for alternatives.

### Editions and first reading

- Distinguishes original publication, translation, and reprint dates. Assesses currency against the reader's goal.
- Estimates net reading time as a range when page count and pace are available. Treats a single timed sample as an observation rather than a reliable upper bound.

### Installation

- Publishes a versioned ZIP with the skill, its references, and templates. The README documents workspace installation in Codex and DeepSeek Harness.
