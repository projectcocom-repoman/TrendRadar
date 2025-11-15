# License Compliance

This document provides a detailed analysis of the license compliance for the TrendRadar project.

## 1. Project License

TrendRadar is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. The full text of the license is available in the `LICENSE` file in the root of the repository.

### Key Implications of GPL-3.0

- **Share-Alike**: Any derivative works of TrendRadar must also be licensed under the GPL-3.0.
- **Open Source**: The source code must be made available to anyone who receives a copy of the software.
- **Commercial Use**: The software can be used for commercial purposes, but the share-alike provisions still apply.

## 2. Third-Party Dependency Licenses

The following is a compatibility matrix of the project's runtime dependencies with its GPL-3.0 license:

| Dependency  | License      | GPL-3.0 Compatible? | Notes                                                        |
| ----------- | ------------ | ------------------- | ------------------------------------------------------------ |
| `requests`  | Apache-2.0   | Yes                 | The Apache-2.0 license is compatible with GPL-3.0.           |
| `pytz`      | MIT          | Yes                 | The MIT license is a permissive license compatible with GPL-3.0. |
| `PyYAML`    | MIT          | Yes                 | The MIT license is a permissive license compatible with GPL-3.0. |
| `fastmcp`   | MIT          | Yes                 | The MIT license is a permissive license compatible with GPL-3.0. |
| `websockets`| BSD-3-Clause | Yes                 | The BSD-3-Clause license is compatible with GPL-3.0.         |

All of the project's direct dependencies use permissive licenses that are compatible with the GPL-3.0. This means that there are no immediate license compliance issues.

## 3. Copyright Holders

The primary copyright holder is the original author of the repository, `sansan0`. Contributions from other developers are also covered under the project's GPL-3.0 license.

---

---
