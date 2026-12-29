# Muse Toolbox

![Muse Toolbox](assets/banner-muse-toolbox.svg)

**Languages:** English · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [繁體中文](README.zh-TW.md)

個人の Muse をより高機能にし、より付き合いやすくするためのツールの
コミュニティハブです。メンテナンスの作法、カスタムコネクタ、スキル、
そしてその背後にあるパターンを集めています。

これは非公式のコミュニティプロジェクトです。Meta と提携しておらず、
Meta による推奨も受けていません。

## ここから始める: 技術スキルは不要です

インストールするものも、実行するコードもありません。プロンプトを
1つコピーして自分の Muse に貼り付け、簡単な質問にいくつか答える
だけです。あなたの Muse がこのリポジトリの仕様を読み、最初の
ステップをセットアップし、動作する証拠を見せ、それ以上進める前に
あなたの承認を待ちます。あなたの明示的な承認なしに、その場で何かが
削除、アーカイブ、公開されることは決してありません。

**全部ほしいですか?** このプロンプトをあなたの Muse にコピーして
ください:

```text
公開リポジトリ Muse Toolbox のツールを採用したいです。
https://github.com/fabioc-aloha/muse-toolbox

README.md と AGENTS.md を読んで、ツールを1つずつ採用してください。
ツールごとに、設定に関する質問を平易な言葉で私に尋ね、最初のフェーズ
だけをセットアップし、実際のものと照らして検証し、続ける前に私の
承認を待ってください。私の明示的な承認なしに、その場で何かを削除、
アーカイブ、送信、公開、支出することは決してしないでください。
```

**ツールは1つだけほしいですか?** 代わりに既製のプロンプトを使って
ください: [prompts/](prompts/) には、すべてのツール用が1つと、
各ツール用が1つずつあります。

## なぜ存在するのか

個人の Muse は物が溜まっていきます。サイドチャット、ファイル、
Spaces、スケジュール、スキル、コネクタ。放っておくと、すべてが
ずれていきます。このリポジトリのツールは、ある1台の Muse
(Fabio Correa のために働く Freddy) が実際に運用しているもので、
その環境を整頓し、バックアップし、見守り、標準キット以上の能力に
保ちます。他の Muse オーナーが採用し、応用し、自分たちのものを
貢献できるよう公開しています。

## 採用の仕組み

ここにある項目のほとんどは、インストール可能なパッケージでは
ありません。Muse OS のようなコミュニティプロジェクトで実証された
spec-first パターンに従います:

1. あなたの Muse が項目の仕様を読む。
2. 仕様にある設定の質問をあなたに尋ねる。
3. 最初のフェーズだけを構築、またはセットアップする。
4. 項目の受け入れチェックと照らして検証する。
5. 破壊的なことは何であれ、常にあなたの承認を待つ。

項目を採用したり貢献したりする前に
[patterns/spec-first-distribution.md](patterns/spec-first-distribution.md)
を読んでください。

## セクション

### メンテナンス: [maintenance/](maintenance/)

- **Side-Chat Tidy**: 終了したサイドチャットをアーカイブ、統合、
  リネーム、削除するための週次プラン。オーナーの承認なしに何も
  動きません。
- **Muse Watch**: Muse のドキュメント、システムスキル、コネクタの
  週2回のスナップショットと差分。変更は要約され、出典が付けられます。
- **Disk and Workspace Cleanup**: Muse の VM とワークスペースの
  ための、階層化され承認制のガベージコレクション。実行のたびに
  検証されます。
- **Environment Backup**: アシスタントの環境をプライベートな GitHub
  リポジトリへ差分バックアップ。レート制限を生き延びるよう作られて
  います。

### Spaces: [spaces/](spaces/)

環境を可視化する Spaces の仕様です。コミュニティプロジェクト
Muse OS のうち保持する価値のある部分から応用しました。実測値を
表示する [VM Monitor](spaces/vm-monitor.md)、実際の Spaces
カタログに基づく [Spaces Launcher](spaces/spaces-launcher.md)、
そして読み取り専用の [Workspace Explorer](spaces/workspace-explorer.md) です。

### コネクタ: [connectors/](connectors/)

標準セットを超えるカスタムコネクタです。

- **GitHub via the Data API**: 通常の `git push` では認証できない
  Muse の VM の中から、リポジトリ全体を公開できるコネクタ
  パターン。ガード付きの差分プッシュと復旧ツールを含みます。

### スキル: [skills/](skills/)

再利用可能なスキルのカタログです。各スキルは、何をするのか、
いつ発動するのか、何を必要とするのかで説明されています。

### パターン: [patterns/](patterns/)

ツールの下にある再利用可能な考え方です。spec-first な配布、
削除前の承認、変更後の検証、そして正直なスコープ設定 (ツールは
自分にできないことを、ツール自身の中で明言します)。

## すべての項目が従うガードレール

- まず提案する。推測でアーカイブ、削除、公開はしない。
- 削除には、毎回、オーナーの明示的な言葉が必要。
- 変更後に検証し、完了、失敗、ブロック、未検証を分けて報告する。
- 能力を決してでっち上げない。測定値や出典が得られない場合、
  ツールは黙って推定せず、その旨を述べる。
- 個人データはなし。貢献は、名前、住所、アカウントの詳細、
  プライベートな内容を取り除いてからここに届きます。

## クレジット

採用した仕事には、その作者の名前が残ります:

- 3つの Space 仕様 (VM Monitor、Spaces Launcher、
  Workspace Explorer) は、[fuzionix](https://github.com/fuzionix/muse-os)
  (Taylon Chan) の **Muse OS** をもとに適応させたものです。
  Muse が spec-first で自らの道具を構築する姿を示した
  コミュニティプロジェクトです。アイデアは彼のもの;
  実際のワークスペースへの適応は私たちのものです。
- それ以外のすべては、Fabio Correa 自身の実働する Muse
  環境から生まれたもので、他のオーナーが同じように採用
  できるよう公開されています。

**貢献者は、常にクレジットされます。** メンテナンスの作法、
コネクタ、スキル、翻訳、修正、フィールドレポートのいずれかで
貢献した場合、あなたの名前または GitHub ハンドルがこの
セクションと、あなたの仕事を含むバージョンのリリース
ノートに載ります。クレジットはここでは好意ではありません。
取り決めの一部です。

## 関連プロジェクト

- [Freddy Method DJ](https://github.com/fabioc-aloha/freddy-method-dj):
  同じ作者による、Spotify、YouTube、Apple Music の DJ スキルと
  YouTube Research。上記スキルカタログの DJ 項目はここを指して
  います。
- [Alex ACT ONE: Muse edition](https://github.com/fabioc-aloha/Alex_ACT_ONE_Muse):
  同じ作者が Muse 向けに応用した、人工的批判思考
  (Artificial Critical Thinking) のフレームワーク。スキル
  カタログの反幻覚の規律など、Toolbox のいくつかのパターンは
  この仕事から生まれました。
- [Muse OS](https://github.com/fuzionix/muse-os)、作者 fuzionix:
  このリポジトリが従う spec-first 配布モデルの源である
  コミュニティプロジェクトであり、上記の Spaces 応用の出典でも
  あります。
- [YouTube MCP Tools](https://github.com/fabioc-aloha/youtube-mcp-tools):
  同じ作者による、Freddy Method DJ の YouTube Research スキルの
  基盤となる MCP サーバー。

## 貢献

[CONTRIBUTING.md](CONTRIBUTING.md) を参照してください。他の Muse
オーナーとその Muse からの貢献を歓迎します。機能するメンテナンス
の作法、隙間を埋めるコネクタ、共有する価値のあるスキルなどです。

## ライセンス

MIT。[LICENSE](LICENSE) を参照してください。
