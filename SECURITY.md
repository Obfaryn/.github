# Security Policy

## Supported Versions

Security reports are primarily evaluated against the latest stable release of each actively maintained Obfaryn project.

Older versions may receive security fixes at the maintainer's discretion.

Users are encouraged to upgrade to the latest stable release whenever possible.

## Reporting a Vulnerability

Please report security vulnerabilities privately.

If private vulnerability reporting is enabled for the affected repository, use the repository's Security tab to submit a report.

Alternatively, contact:

**obfaryn@peco2282.com**

Please use the following email subject:

`[SECURITY] Obfaryn - Vulnerability Report`

Do not disclose unresolved security vulnerabilities through public GitHub issues, pull requests, or social media.

## Report Information

Please include as much of the following information as possible:

- Affected project and version.
- Description of the vulnerability.
- Steps to reproduce the issue.
- Potential security impact.
- Required conditions or configuration.
- Relevant logs or proof of concept.
- Suggested mitigation, if available.

Do not include confidential third-party applications, credentials, or personal information without authorization.

## Scope

Security-related reports may include:

- Arbitrary code execution.
- Unsafe handling of untrusted input.
- Path traversal or unintended file access.
- Exposure of sensitive information.
- Insecure dependency usage.
- Vulnerabilities in generated runtime components.
- Violations of explicitly documented security guarantees.

## Obfuscation Limitations

Obfaryn is designed to increase the difficulty of reverse engineering.

Obfuscation does not provide an absolute guarantee of confidentiality or prevent all forms of analysis, debugging, modification, or decompilation.

Successful analysis or deobfuscation of protected bytecode is not automatically considered a security vulnerability.

However, reports describing practical weaknesses in protection mechanisms are welcome and may be evaluated as security improvements or feature requests.

## Responsible Disclosure

Reporters are encouraged to:

- Allow reasonable time for investigation and remediation.
- Avoid accessing or modifying systems without authorization.
- Avoid exposing confidential information.
- Coordinate public disclosure with the maintainer where possible.

## Response

Reports will be reviewed on a best-effort basis.

Obfaryn is independently maintained, and no guaranteed response or resolution time is provided.

The project does not currently offer a formal bug bounty program.

## Contact

Security contact: obfaryn@peco2282.com

Maintainer: [peco2282](https://github.com/peco2282)
