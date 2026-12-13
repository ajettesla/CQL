# Contributing to CQL Guide

This is a living reference. Contributions are welcome for:

- New detection patterns with working examples
- Corrections to CQL syntax or function references
- Additional MITRE ATT&CK technique mappings
- Improved explanations or clearer examples
- Cross-platform translations (SPL / YARA-L → CQL)

## Contribution requirements

1. Provide a reproducible example (tested against LogScale where possible)
2. Identify the product and version (Falcon LogScale Cloud / Self-Hosted)
3. Show expected output or behavior
4. Cite the official CrowdStrike documentation supporting the claim

## Official documentation is the authority

Community examples are useful for learning patterns but must not override current product documentation. Every substantial example should include:

- Product and version (LogScale Cloud / Self-Hosted, version)
- Input example (using `createEvents()` or sample data)
- Exact CQL query (copy-pasteable)
- Expected result
- Why each function/operator is used
- Performance note when relevant (tag filters, cardinality, join limits)
- Official LogScale documentation reference

## How to contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Make your changes
4. Test your examples against LogScale
5. Commit your changes (`git commit -m "Add: ..."`)
6. Push to the branch (`git push origin feature/your-feature`)
7. Open a pull request

## Code of conduct

Please be respectful and constructive in all discussions. This is a community learning project.
