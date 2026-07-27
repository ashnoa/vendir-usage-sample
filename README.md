# vendir で外部リポジトリの「一部だけ」を vendoring するサンプル

[vendir](https://carvel.dev/vendir/) を使って、外部リポジトリのファイルのうち **必要な一部だけ** を宣言的に自分たちのリポジトリへ取り込む（vendoring する）サンプルです。

題材として [Everything Claude Code (ECC)](https://github.com/affaan-m/ECC) リポジトリを使います。ECC の `agents/` には執筆時点で **67 個** のエージェント定義がありますが、このサンプルではそのうち **5 個だけ** を取り込みます（この数は上流の更新で変わります）。

| 取り込むエージェント | 取り込み先 |
| --- | --- |
| `agents/architect.md` | `vendor/ecc-agents/agents/architect.md` |
| `agents/planner.md` | `vendor/ecc-agents/agents/planner.md` |
| `agents/code-reviewer.md` | `vendor/ecc-agents/agents/code-reviewer.md` |
| `agents/security-reviewer.md` | `vendor/ecc-agents/agents/security-reviewer.md` |
| `agents/python-reviewer.md` | `vendor/ecc-agents/agents/python-reviewer.md` |

「ディレクトリ全体をコピーしない」「取り込んだ内容を `vendir.lock.yml` で再現可能にする」の 2 点がこのサンプルの主題です。

## 取り込み元とライセンス

`vendor/ecc-agents/` 配下は **このリポジトリの成果物ではなく、外部プロジェクトから取り込んだファイル** です。

- 取り込み元: [Everything Claude Code (ECC)](https://github.com/affaan-m/ECC)
- ライセンス: **MIT License** — Copyright (c) 2026 Affaan Mustafa
- ライセンス全文: [`vendor/ecc-agents/LICENSE`](vendor/ecc-agents/LICENSE)（vendir が自動で保持）
- 改変なし（上流のファイルをそのまま取り込んでいます）

MIT License は再配布を許諾しており、課される条件は「著作権表示と許諾表示を複製物に含めること」です。同梱している `vendor/ecc-agents/LICENSE` がこれにあたります。詳細は [`NOTICE`](NOTICE) を参照してください。

このリポジトリ自身のライセンスについては[末尾](#このリポジトリのライセンス)を参照してください。

## 前提

- **vendir** … インストール手順は公式ドキュメントを参照してください: https://carvel.dev/vendir/docs/latest/install/
  - Homebrew（Carvel tap）の場合:
    ```sh
    brew tap carvel-dev/carvel
    brew trust carvel-dev/carvel   # サードパーティ tap のため、最近の Homebrew では信頼が必要
    brew install vendir
    vendir version
    ```
  - 動作確認済みバージョン: **vendir 0.46.0**
- **git** … vendir が git ソースの取得に使います。
- **ネットワーク** … GitHub の公開リポジトリを fetch します。認証は不要です。

## 使い方

このリポジトリには同期結果である `vendor/` もコミットしてあるので、clone した時点で中身は揃っています。`vendir` の挙動を確かめるには、リポジトリのルートで次のいずれかを実行します。

### このリポジトリと同じ状態を再現する

```sh
vendir sync --locked
```

`vendir.lock.yml` に記録された **コミット SHA** を使って同期します。上流の `main` がどれだけ進んでいても、コミット済みの `vendor/` と同じ内容が得られます（`git status` に差分が出ません）。

### 上流の最新を取り込む

```sh
vendir sync
```

`--locked` を付けない場合、`vendir.yml` の `ref: main` を**その時点で解決し直します**。上流が更新されていれば `vendor/` と `vendir.lock.yml` に差分が出ます。これは異常ではなく「上流に追従した」という意味です。差分をレビューしてコミットすれば更新完了です。

> **はじめて動かす場合は `vendir sync --locked` を推奨します。** 素の `vendir sync` だと上流の進み具合によって差分が出るため、この README の記載と結果が一致しないことがあります。

### 生成物

```
vendir-usage-sample/
├── vendir.yml          # 何をどこに取り込むかの宣言（人が編集するのはこれだけ）
├── vendir.lock.yml     # vendir sync が自動生成。解決済み SHA を記録
├── README.md
├── LICENSE             # このリポジトリ自身のライセンス（MIT）
├── NOTICE              # 取り込んだ外部ファイルの出所とライセンス
└── vendor/
    └── ecc-agents/     # vendir が「所有」する同期先。手動編集しない
        ├── agents/
        │   ├── architect.md
        │   ├── code-reviewer.md
        │   ├── planner.md
        │   ├── python-reviewer.md
        │   └── security-reviewer.md
        └── LICENSE     # includePaths に書かなくても vendir が自動で保持する
```

`vendor/ecc-agents/LICENSE` が入っているのは意図通りです。vendir は `legalPaths` の既定値として `LICENSE` / `LICENCE` / `NOTICE` / `COPYRIGHT`（および `.md` / `.txt` / `.rst` 付き）を、`includePaths` の指定にかかわらず保持します。取り込んだコードのライセンス表示を失わせないための挙動です。

## `vendir.yml` の読み方

```yaml
apiVersion: vendir.k14s.io/v1alpha1
kind: Config

directories:
- path: vendor/ecc-agents        # ① vendir が所有するディレクトリ
  contents:
  - path: .                      # ② ① からの相対パス（ここでは直下）
    git:
      url: https://github.com/affaan-m/ECC
      ref: main                  # ③ ブランチ / タグ / コミット SHA
    includePaths:                # ④ 「一部だけ」取り込むための肝
    - agents/architect.md
    - agents/planner.md
    - agents/code-reviewer.md
    - agents/security-reviewer.md
    - agents/python-reviewer.md
```

| # | 項目 | 意味 |
| --- | --- | --- |
| ① | `directories[].path` | 同期先のディレクトリ。**vendir が所有する**（後述） |
| ② | `contents[].path` | ① の中のどこに配置するか。`.` なら ① の直下 |
| ③ | `git.ref` | 取得するブランチ・タグ・コミット SHA |
| ④ | `includePaths` | **同期対象をここに列挙したものだけに絞り込む** |

### `includePaths` が肝

`includePaths` を書かなければ、ECC リポジトリの中身が丸ごと `vendor/ecc-agents/` に入ります（67 個のエージェント定義に加えて `README.md`、`package.json`、Python スクリプトなど一式）。

`includePaths` を書くと、**列挙したパスにマッチするファイルだけ** が残ります。パスは**リポジトリのルートからの相対パス**です。そのため取り込み後の構造は元のリポジトリの階層を保ち、`vendor/ecc-agents/agents/architect.md` になります。

glob も使えるので、たとえば「レビュー系エージェントを全部」なら以下のようにも書けます。

```yaml
    includePaths:
    - agents/*-reviewer.md
```

### 取り込むエージェントを増やす / 減らす

`includePaths` に行を追加・削除して、`vendir sync` を再実行するだけです。

```yaml
    includePaths:
    - agents/architect.md
    - agents/planner.md
    - agents/code-reviewer.md
    - agents/security-reviewer.md
    - agents/python-reviewer.md
    - agents/go-reviewer.md      # ← 1 行足して vendir sync
```

追加すればそのファイルが増え、**行を消せば `vendor/` からもそのファイルが消えます**。`vendor/ecc-agents/` は「`vendir.yml` の宣言と常に一致する状態」に同期されるのであって、差分が積み上がっていくわけではありません。ここが手作業のコピーとの一番の違いです。

### （参考）`agents/` の階層を挟みたくない場合

`newRootPath` を使うと、絞り込んだ結果のうち指定サブディレクトリを新しいルートに繰り上げられます。`vendor/ecc-agents/architect.md` のように直接置きたい場合はこうします。

```yaml
    newRootPath: agents
    includePaths:
    - agents/architect.md        # ← リポジトリルート相対のまま。書き換えない
    - agents/planner.md
```

**適用順に注意**: `includePaths` の絞り込みが先で、`newRootPath` の繰り上げは後です。したがって `includePaths` は `newRootPath` を適用する前のパス、つまりリポジトリルート相対（`agents/architect.md`）で書きます。ここを `architect.md` と書いてしまうと絞り込みの結果 `agents/` ディレクトリ自体が残らず、`Expected directory 'agents' (subpath) to exist` というエラーになります。

このサンプルでは、元リポジトリでの位置が分かるほうが追跡しやすいため `newRootPath` は使っていません。

## `vendir.lock.yml` の役割

`vendir sync` が自動生成するファイルで、**実際に何を取り込んだのか**が解決済みの形で記録されます。

```yaml
apiVersion: vendir.k14s.io/v1alpha1
directories:
- contents:
  - git:
      commitTitle: 'fix: use scalar Claude agent tools (#2583)...'
      sha: 6a9f075cd97c139a5f7e84e1e3f2c9ab095adf64
      tags:
      - v2.0.0-252-g6a9f075c
    path: .
  path: vendor/ecc-agents
kind: LockConfig
```

`vendir.yml` では `ref: main` という**動くポインタ**を指定していますが、lock ファイルには解決結果である**コミット SHA** が記録されます。これにより:

- **再現性** … `vendir sync --locked` で、lock に記録された SHA の状態を何度でも再現できます
- **チーム間での同一状態の共有** … lock ファイルをコミットしておけば、全員・CI が同じ SHA を取り込みます
- **更新の可視化** … 上流を取り込み直すと lock の SHA が変わるので、差分レビューで「いつ何を更新したか」が分かります

`vendir.lock.yml` は **コミットしてください**。手で編集するものではありません。

なお、`vendir.yml` の `ref` に最初からコミット SHA を書いて固定する方法もあります。その場合は `--locked` を付けなくても取得内容が固定されます。このサンプルであえて `ref: main` にしているのは、**ブランチ名が SHA に解決されて lock に記録される**という vendir の動きを見せるためです。

## `vendor/ecc-agents` は手で編集しない

`directories[].path` に指定したディレクトリは **vendir が所有します**。`vendir sync` のたびに、`vendir.yml` の宣言に一致するよう中身が作り直されます。ここに手を加えても次の `vendir sync` で消えます。

- 上流のファイルを変えたい → 上流に PR を出す、または取り込んだ後に加工する仕組み（`vendir.yml` の外側）を用意する
- ローカル独自のファイルを置きたい → `vendor/` の外に置く

このリポジトリで `NOTICE` をルートに置いているのも同じ理由です。`vendor/ecc-agents/` の中に出所を説明するファイルを置いても、次の `vendir sync` で消えてしまいます。

`vendor/` 配下を git にコミットするかどうかは方針次第ですが、「取り込んだものをリポジトリに含めて、ネットワークなしでもビルド・実行できるようにする」のが vendoring の目的なので、**コミットする**のが一般的です。このサンプルもコミットしています。

## 他のリポジトリに応用するときの注意

取り込み元を差し替える場合、**取り込み元のライセンスを必ず確認してください。**

vendir の `legalPaths` はリポジトリ**ルートの** `LICENSE` / `NOTICE` / `COPYRIGHT` を自動で拾ってくれますが、これは便利機能であって**ライセンス適合性を保証するものではありません**。

- **MIT / BSD / Apache-2.0** … 著作権表示・許諾表示の保持が条件。vendir の既定動作でおおむね満たせます（Apache-2.0 は変更点の告知など追加条件あり）
- **GPL / AGPL 系** … 取り込んだ側にライセンスが伝播する可能性があります
- **CC BY-NC など** … 商用利用が制限される場合があります
- **ライセンス表記なし** … 原則として**再配布できません**（全権利留保の扱い）
- サブディレクトリに別ライセンスが置かれているリポジトリでは、ルートの LICENSE だけでは不足することがあります

取り込んだ内容とライセンスの対応は、このリポジトリの [`NOTICE`](NOTICE) のようにルート側で明示しておくと、後から見た人が判断できます。

## このリポジトリのライセンス

このリポジトリ自身の成果物（`vendir.yml` / `vendir.lock.yml` / `README.md` / `LICENSE` / `NOTICE`）は **MIT License** です。[`LICENSE`](LICENSE) を参照してください。

**`vendor/` 配下には適用されません。** そちらは取り込み元プロジェクトのライセンスに従います（[`NOTICE`](NOTICE) 参照）。

## 参考リンク

- vendir 公式サイト: https://carvel.dev/vendir/
- インストール: https://carvel.dev/vendir/docs/latest/install/
- Config リファレンス（`vendir.yml` の全項目）: https://carvel.dev/vendir/docs/latest/vendir-spec/
- Everything Claude Code (ECC): https://github.com/affaan-m/ECC
