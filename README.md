# VisualCI GitHub Action

Send screenshots, PDFs and snapshot files to [VisualCI](https://visualci.com), where a change waits for review instead
of failing CI.

```yaml
- uses: DocSpring/visualci-action@v1
  with:
    token: ${{ secrets.VISUALCI_TOKEN }}
    upload: |
      screenshots --platform chromium-linux --threshold 0.1
      src --from jest
```

The action installs a pinned release of the visualci CLI, straight from the GitHub release and checked with
`gh attestation verify` against DocSpring/visualci's release workflow. It then creates the workflow run's build for a
suite, uploads, and finalizes. Every job of a run that uses the same `name` joins one build, so matrix and split jobs
share it (`finalize: false` in each, then `finalize-only: true` in a job that `needs` them). The CLI reads the commit,
branch and pull request from the GitHub event. Without a token (a fork's pull request), it skips with a notice.

Every input is described in [action.yml](action.yml). The setup guide is at
[visualci.com/docs/ci/github-actions](https://visualci.com/docs/ci/github-actions/).

This repository is a copy of [DocSpring/visualci](https://github.com/DocSpring/visualci)'s `clients/github-action`.
Changes and issues go there.
