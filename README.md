# sample-github-workflow

![pre-commit](https://github.com/1222-takeshi/sample-github-workflow/actions/workflows/pre-commit.yml/badge.svg)
![Check spelling](https://github.com/1222-takeshi/sample-github-workflow/actions/workflows/spell_check.yml/badge.svg)

このリポジトリでは様々な GitHub Actions をまとめておこうと思います。
各リポジトリで必要に応じてコピーして使ってもらえれば幸いです。

In this repository, I will summarize various GitHub Actions.
We would appreciate it if you could copy and use it in each repository as needed.

## spell_check

ワークフローの名前は `Check spelling` です。pull request の作成・更新時に実行されます。

The workflow name is `Check spelling`. It runs when a pull request is created or updated.

私の public にしている dictionary を参照して spell check を行う action です。辞書は実行時に sample_spell_dict の main ブランチから `.cspell.json` を取得して使います。自身の dictionary を参照するようにすることでオリジナルの spell check ができると思いますので、その場合はワークフロー内の取得元 URL を適宜変更してください。

This is an action that does a spell check by referring to my public dictionary. The dictionary (`.cspell.json`) is fetched from the main branch of sample_spell_dict at runtime. You can do the original spell check by referring to your own dictionary, so please change the fetch URL in the workflow accordingly.

<https://github.com/1222-takeshi/sample_spell_dict>

## pre-commit

pull request の作成・更新時に実行されるほか、Actions の画面から手動でも実行できます（workflow_dispatch）。

In addition to running when a pull request is created or updated, it can also be run manually from the Actions tab (workflow_dispatch).

pre-commit は cpplint や clang-format などを使用してコードのミスを検知します。GitHub Actions 上では検知のみで、修正がコミットされることはありません（フックがファイルを書き換えた場合はチェックが失敗します）。ローカルで実行した場合は、修正が手元のファイルに適用されます。

The pre-commit uses cpplint, clang-format, etc. to detect mistakes in your code. On GitHub Actions it only detects them and never commits fixes (the check fails if a hook rewrites a file). When run locally, the fixes are applied to your working files.

設定は `.pre-commit-config.yaml` にあり、次のフックを使用しています。

The configuration is in `.pre-commit-config.yaml` and uses the following hooks.

- pre-commit-hooks（check-yaml、trailing-whitespace など）
- markdownlint（設定は `.markdownlint.yaml`）
- prettier、prettier-package-xml、sort-package-xml
- shellcheck
- isort、black、flake8
- clang-format
- cpplint（設定は `CPPLINT.cfg`、`.cu` ファイルは対象外）

### ローカルでの使い方

前提条件として Python と pip が必要です。

Python and pip are required.

```bash
pip install pre-commit
pre-commit run -a
```

コミット時に自動で実行するには次を実行します。

To run it automatically on every commit, run the following.

```bash
pre-commit install
```
