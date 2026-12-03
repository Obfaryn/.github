# Contributing to Obfaryn

Thank you for your interest in contributing to Obfaryn.

Contributions such as bug reports, feature suggestions, documentation improvements, tests, and code changes are welcome.

## Before Contributing

- Read the repository's README and documentation.
- Check existing issues and pull requests to avoid duplicates.
- Make sure your contribution is relevant to the project.
- Discuss major architectural changes before starting implementation.

## Reporting Bugs

When reporting a bug, please include:

- The Obfaryn version.
- The Java version and operating system.
- The relevant configuration.
- Steps to reproduce the issue.
- Expected and actual behavior.
- Relevant logs or stack traces.
- A minimal reproducible example, if possible.

Do not include credentials, private keys, confidential source code, or other sensitive information.

## Suggesting Features

Feature requests should describe:

- The problem or limitation.
- The proposed solution.
- The expected benefits.
- Potential compatibility or performance concerns.
- Alternative solutions, if applicable.

## Development Workflow

1. Fork the target repository.
2. Create a branch from the appropriate development branch.
3. Implement your changes.
4. Add or update relevant tests.
5. Run the repository's build and test tasks.
6. Submit a pull request describing your changes.

Follow any repository-specific development instructions.

## Coding Guidelines

- Follow the existing code style and project conventions.
- Keep changes focused and maintainable.
- Avoid unrelated refactoring.
- Preserve backward compatibility whenever practical.
- Document public APIs and non-obvious implementation details.
- Avoid introducing unnecessary dependencies.
- Do not commit generated files unless required by the repository.

## Bytecode Transformation Guidelines

Changes involving JVM bytecode transformations should consider:

- JVM verification requirements.
- Stack map frames and operand stack consistency.
- Exception handling and control flow.
- Class loading and initialization behavior.
- Java and Kotlin interoperability.
- Runtime compatibility.
- Reflection and serialization behavior.
- Performance and output file size.

Transformations should preserve the intended behavior of the original application unless explicitly documented otherwise.

## Testing

Contributions should include appropriate tests whenever practical.

For obfuscation-related changes, consider testing both the transformation result and the behavior of the transformed application.

## Pull Requests

Pull requests should clearly explain:

- What was changed.
- Why the change is necessary.
- How the change was tested.
- Whether it introduces breaking changes.
- Any known limitations or risks.

All contributions are subject to review by the project maintainer.

## Licensing

By submitting a contribution, you agree that your contribution may be distributed under the applicable license of the target repository.

## Code of Conduct

All contributors are expected to follow the [Code of Conduct](https://github.com/Obfaryn/.github/blob/main/CODE_OF_CONDUCT.md).

## Contact

For questions regarding contributions, contact:

obfaryn@peco2282.com

---

Maintained by [peco2282](https://github.com/peco2282).
