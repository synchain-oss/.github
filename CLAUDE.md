# CLAUDE.md

## 标签 / Labels

词表的唯一真源是 [.github/labels.json](.github/labels.json)，各标签的判据见[组织标签标准](https://github.com/synchain-oss/ci-workflows/blob/main/labels/README.md)。不要在 GitHub 上临时新建词表外的标签。
The vocabulary lives in [.github/labels.json](.github/labels.json); see the [organization label standard](https://github.com/synchain-oss/ci-workflows/blob/main/labels/README.md) for when to use each label. Do not create labels outside it on GitHub.

- Agent 开 issue：恰好一个 `type/` 加一个 `prio/`，不打 `status/needs-triage`（它只由 issue 模板自动打）。
  Issues opened by agents get exactly one `type/` and one `prio/`, and never `status/needs-triage`, which only issue forms add.
- 评审里留到以后做的意见，开 issue 时另加 `source/review`。
  Add `source/review` to issues that track deferred review findings.
- PR 同样恰好一个 `type/` 加一个 `prio/`，有关联 issue 时沿用它的。
  PRs also get exactly one `type/` and one `prio/`, copied from the linked issue if there is one.

以上只管本仓。仓根的 `CONTRIBUTING.md` 和 `.github/ISSUE_TEMPLATE/` 会成为组织内没有自带文件的公开仓的缺省内容，所以本仓专属的规则写在这里，不写进那些文件。
These rules cover this repository only. A root `CONTRIBUTING.md` or `.github/ISSUE_TEMPLATE/` here becomes the default for the organization's public repositories that lack their own, so keep rules specific to this repository in this file.
