---
date_created: 2026-10-16
date_modified: 2026-10-16
copied_from: "~/content-md/lossless/Courseware as Code.md"
copied_on: 2026-11-28
type: Vault-Notes
from: "studies/curriculum-design-interoperability-standards"
from_path: "context-v/vault-notes/Courseware-as-Code.md"
---
> **Origin.** Copied on 2026-11-28 from Michael Staton's Obsidian vault (`content-md/lossless/Courseware as Code.md`). The vault copy is the original and may have moved on since; this copy is kept as the note that prompted the study. Body unchanged.



The specific open specification formats designed to author curriculum and assessments entirely via plain text files include:

Assessment Text Formats (Quiz-as-Code)

If you remember writing questions, multiple-choice items, or short answers inside a text file using specific symbols, you likely crossed paths with one of these text-driven specifications:
- GIFT Format (General Import Format Technology): A highly capable syntax that allows users to write multiple-choice, true-false, fill-in-the-blank, and matching questions in a standard plain-text file. It uses simple markers like = for correct answers, ~ for incorrect alternatives, and {} to house the answer block. [^c1hyn1] [^jmpk7e]
- Aiken Format: A much simpler, strictly human-readable format built exclusively for multiple-choice questions. It requires the question to be on a single line, choices to begin with a letter (e.g., A.), and the final line to explicitly state ANSWER: A. [^63reqt] [^c1hyn1] [^k9oiq2]
- YAML / JSON Schema: Many modern developer-focused platforms bypass unique language specifications entirely and establish a custom schema over YAML or JSON to define an array of assessment items or quizzes.

Curriculum Text Formats (Courseware-as-Code)

If you saw an open specification describing the actual hierarchy of a course (modules, lessons, objectives) utilizing plain text, it falls under the Courseware-as-Code movement: [^g5wkz1]
- PathMX (Path Markdown eXtension): A set of open conventions designed specifically to author human- and AI-friendly learning paths using standard Markdown files combined with minimal front-matter metadata. Files are "type-hinted" to establish whether they represent an objective, lesson, or resource, and are connected via standard hyperlinks. [^8rfrun]
- Gatsby / Next.js Markdown Curricula: Frameworks popularized by modern coding bootcamps (like freeCodeCamp or The Odin Project) that specify directories full of .md or .mdx files. They map out the curriculum tree using structured text attributes (like title, order, type) at the top of every file.
- The "Runbooks" Approach: Bypassing heavy e-learning standards, some open projects rely on text files paired with config scripts (like Ansible or Docker configuration files) to simultaneously spawn a developer environment and guide a student through an assessment checklist. [^g5wkz1]
Note: While robust open web standards like [[Common Cartridge]] and QTI (Question and Test Interoperability) manage curriculum data comprehensively, they utilize complex XML or zipped packaging structures rather than lightweight text file specifications. [^wwzp77] [^h8alhx]

Further Exploration

ACM Digital Library expands on how PathMX maps curriculum workflows as code.
Jul 1, 2026
MoodleDocs provides exact structural layout examples for the GIFT format syntax.
Jun 29, 2026
Do either of these formats—like the curly-brace syntax of GIFT or the metadata headings of Markdown/PathMX—look like the text format you remember?

[^c1hyn1]: [https://support.populiweb.com/hc/en-us/articles/41818493485467-GIFT-and-AIKEN-formats-for-importing-test-questions](https://support.populiweb.com/hc/en-us/articles/41818493485467-GIFT-and-AIKEN-formats-for-importing-test-questions)
[^jmpk7e]: [https://docs.moodle.org/en/GIFT_format](https://docs.moodle.org/en/GIFT_format)
[^63reqt]: [https://docs.moodle.org/en/Aiken_format](https://docs.moodle.org/en/Aiken_format)
[^k9oiq2]: [https://piraiai.com/blog/moodle-aiken-format-guide](https://piraiai.com/blog/moodle-aiken-format-guide)
[^g5wkz1]: [https://ieeexplore.ieee.org/iel7/8013/9245890/09247629.pdf](https://ieeexplore.ieee.org/iel7/8013/9245890/09247629.pdf)
[^8rfrun]: [https://dl.acm.org/doi/pdf/10.5555/3820586.3820601](https://dl.acm.org/doi/pdf/10.5555/3820586.3820601)
[^wwzp77]: [https://www.1edtech.org/standards/cc](https://www.1edtech.org/standards/cc)
[^h8alhx]: [https://www.zybooks.com/test-banks-and-qti-files/](https://www.zybooks.com/test-banks-and-qti-files/)
