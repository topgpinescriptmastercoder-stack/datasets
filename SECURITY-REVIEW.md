# Security review

## Finding: exposed Hugging Face CI access token

GitHub alert metadata first detected the Hugging Face token at
`tests/fixtures/hub.py` line 14 in commit
`3d6cd158d2e3bb9030fea7c5a9580b9d34d721ac`. The current `main` assignment is at
or near line 22 before this PR merges. The token value is intentionally omitted
from this report. GitHub reports validity as unknown. This merge does not revoke
the credential or erase it from Git history.

The source now reads the integration-test credential from the
`HF_HUB_TEST_TOKEN` environment variable. Hub integration tests that require
write access skip when that secret is unavailable. Configure the secret only
with a narrowly scoped CI token.

This source change does not revoke the exposed credential or remove it from
Git history. The token owner must revoke or rotate it, then the alert can be
resolved as revoked. History cleanup should be coordinated with the upstream
repository owner because this repository is a fork.

## Finding: verified FTP credentials in Git history

The repository's TruffleHog workflow found two verified FTP credential results
at lines 1-2 of the historical file `datasets/url_checksums/so2sat.txt`. That
file is no longer present at the current default-branch tip, but the findings
remain reachable in Git history. The affected FTP account owners must revoke or
rotate those credentials. Removing them from this fork's history would require
coordinating a history rewrite with the upstream repository owner.

## Review scope

- Public repository source, configuration, workflows, branches, and GitHub
  security-alert metadata.
- One open GitHub secret-scanning alert and two verified historical FTP
  findings were found. No code-scanning analysis was available.
- The default branch was unprotected at the time of review. The repository
  exposes only the owner as a collaborator; whether branch protection should
  be enabled depends on the intended fork workflow.
