# sample-github-workflow

このリポジトリでは様々な github actions をまとめておこうと思います。
各リポジトリで必要に応じてコピーして使ってもらえれば幸いです。

In this repository, I will summarize various github actions.
We would appreciate it if you could copy and use it in each repository as needed.

## spell_check

私の public にしている dictionary を参照して spell check を行う action です。自身の dictionary を参照するようにすることでオリジナルの spell check ができると思いますので、適宜変更してください。

This is an action that does a spell check by referring to my public dictionary. You can do the original spell check by referring to your own dictionary, so please change it accordingly.

<https://github.com/1222-takeshi/sample_spell_dict>

## pre-commit

pre-commit は cpplint や clang-format などを使用してコードのミス検知と修正をしてくれます。

The pre-commit will use cpplint, clang-format, etc. to detect and fix mistakes in your code.

