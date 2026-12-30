# Security review

## Finding: exposed Hugging Face CI access token

GitHub Secret Scanning reported a publicly leaked Hugging Face user access token
in `tests/fixtures/hub.py` (first detected at line 22 in commit
`3d6cd158d2e3bb9030fea7c5a9580b9d34d721ac`). The token value is intentionally
omitted from this report. GitHub reports its validity as unknown.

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
