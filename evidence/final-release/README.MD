# Final-release test run


Commit tested: 7bc22edebbc1f8baf5e5ea14061d16d3b67a7506 (main, merge of PR #26)
Run by: Bobby Maddia, from a fresh clone of main on Windows

Environment: Python 3.13.17, boto3 1.43.126, moto 5.2.5, pytest 9.2.0, OPA 1.22.2

| Group | Command | Result | Output file |
|-------|---------|--------|-------------|
| 1. Unit tests | python -m unittest discover -s tests -v | 105 tests, OK | unit-tests.txt |
| 2. Rego tests | opa test policy -v (in automation/mfa_checker) | PASS: 8/8 | rego-tests.txt |
| 3. End-to-end tests | python -m pytest -v tests (in automation/mfa_checker, simulated IAM, no real AWS) | 8 passed | e2e-tests.txt |

SHA-256 of the committed files:

| File | SHA-256 |
|------|---------|
| unit-tests.txt | 947685871A4FEA81914FA1B6400520AD8E1D9357F15904235C79A493E0A6E4F0 |
| rego-tests.txt | 5F413215DF068C4518507B33D5D133CB9687B6E8D8B5CA71FD4560C255B01142 |
| e2e-tests.txt | 3AC4B9DDAC1957239DAEF1204FEF2CDC445BEB5CCCF0CF853024710B66036594 |

The output files were saved as UTF-8 with LF line endings. `.gitattributes` marks this folder `-text` so Git does not change them. Verify with `Get-FileHash -Algorithm SHA256 <file>` in PowerShell or `sha256sum <file>` on Mac and Linux.

These files record the test run only. The full procedure is in Appendix D of the final paper.