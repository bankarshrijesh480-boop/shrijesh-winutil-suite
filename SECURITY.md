# Security Policy 🛡️

## Supported Versions

Because this system utility script directly modifies live Windows operating system layers and hooks into active software deployment packages, security updates are strictly limited to the absolute latest repository release. 

Please ensure you are pulling the most up-to-date stable release tag before deploying modifications to production machines.

| Version | Supported |
| :--- | :---: |
| v1.0.x | ✅ Yes |
| < v1.0.0 | ❌ No |

## Our Security Philosophy

This framework relies **100% on transparent, open-source PowerShell scripts**. We explicitly refuse to compile this suite into black-box executable binaries (`.exe`). This design enables power users, developers, and administrators to audit every single line of code and registry modification natively before execution, ensuring absolute protection against hidden malicious payloads.

## Reporting a Vulnerability

If you discover a potential script exploit, a vulnerable package reference, or an unsafe registry modification loop that could compromise system stability, please **do not open a public issue ticket**. 

To report a vulnerability securely:

1. **Email Confidential Reports:** Send a detailed diagnostic breakdown directly to your personal developer or security email.
2. **Include Crucial Details:** To help evaluate the threat quickly, please provide:
   * A thorough description of the potential vulnerability or command flaw.
   * The target utility function name or line parameter location.
   * Step-by-step instructions or proof-of-concept scripts to reproduce the issue.
   * Your machine environment specifics (Windows build layer, active execution policies).

### Response Tracking Timeline
* **Acknowledgment:** You will receive a confidential confirmation response within **48 hours** verifying the receipt of your security ticket.
* **Remediation:** If the report is validated as a vulnerability, an automated patching run will be staged within **7 business days**.
* **Public Disclosure:** A comprehensive security advisory will be coordinated and logged alongside a corresponding repository hotfix patch release.
