# PR reviews

The `master` branch is integrated with [Pull Approve](https://pullapprove.com/). This provides a neat way to encapsulate our review process in an automated fashion:

- All commits must have a "`Signed-off-by`" entry.
- Two Team members are required to code review and approve every PR.
- All QA tests must pass before a PR is approved.
- A QA sign-off is required signifying that the QA tests passed.
- All questions have been answered

  (if not possible, raise a new issue referencing the PR to avoid the question / potential problem being lost).

The file which controls this process is [`.pullapprove.yml`](https://github.com/01org/cc-oci-runtime/blob/master/.pullapprove.yml).

## How to mark a PR as approved

If you review a PR and decide it should be approved, add **one** of the following "special comments" **at the start of a line**:

- `lgtm`
- `LGTM`
- `+1`
- `Approve`
- `Approved`

### Correct: this will be considered as an approval

    lgtm.

### Correct: this will be considered as an approval because the line still starts with "lgtm"

    lgtm. I love the way you implemented the foo() function! :-)

### Incorrect: this will **NOT** count as an approval

    This line contains the same lgtm string. But, because the "lgtm" doesn't start at the beginning of a line,
    it will not count as an approval.

---
# Continuous Integration (CI)

[Travis](https://travis-ci.org/01org/cc-oci-runtime) is employed for our CI process. Every commit to the `master` branch is tested by Travis to ensure the code builds and all unit and functional tests in the `tests/` directory in the git repository pass successfully.

Further, all branches that have associated PRs (Pull Requests) associated with them are expected to build cleanly in Travis before the PR will be merged. Additionally, they must also pass all our QA teams tests; each PR raised will have the full suite of tests run on it (Travis only runs a subset due to limitations in that environment). If the QA tests pass, QA will add a `qa-passed` comment, otherwise a `qa-failed` comment will be added. These special comments form an integral part of the pullapprove process - no PR can be merged until they pass the QA tests.

On a daily basis, our QA team will take the latest commit in the `master` branch and run a further barrage of tests on it. If those tests pass, they will push a "daily tag" which is a git tag in ISO-8601 format (`YYYY-MM-DD`). They will also trigger a daily [Coverity Scan](https://scan.coverity.com/projects/01org-cc-oci-runtime) by merging the tested `master` commit into the `coverity_scan` branch.

Periodically, an [Open Build Service (OBS)](https://build.opensuse.org/project/show/home:clearlinux:preview) run will be triggered to generate new distribution-specific packages.

