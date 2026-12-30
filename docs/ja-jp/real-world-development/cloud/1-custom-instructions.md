---
title: "演習 1 - カスタム指示 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときはコンテキストが重要です。タスクを特定の方法で進めたい場合や、Copilot に背景情報を伝えたい場合は、その情報を参照できるようにします。[指示ファイル][instruction-files]を使うと、Copilot に何をしてほしいかだけでなく、どのように進めてほしいかも伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、ここではプロンプトの変更前後を比較しません。Copilot cloud agent は GitHub Issue に対して非同期に作業するため、リアルタイムで影響を並べて示すのは困難です。このハーネスの後半で cloud agent が作成したプルリクエストをレビューする際に、指示ファイルの効果を確認します。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発の実践方法に関するガイドラインと要件があります。

- データ層には必ず単体テストを用意します。
- UI はダーク モードにし、現代的な外観にします。
- コードには TSDoc のコメントを追加して文書化します。
- 各ファイルの先頭には、そのファイルの役割を説明するコメント ブロックを追加します。

指示ファイルを使って、これらの実践方法に沿ってタスクを実行できるよう Copilot に適切な情報を提供します。

### カスタム指示

カスタム指示を使うと、コンテキストや設定を Copilot に与え、コーディングスタイルや要件を理解しやすくできます。コード規約、ライブラリ、含めたいコメントの種類などを指定し、より適切な提案やコード スニペットを得られます。リポジトリ全体、または特定のファイルの種類に適用する指示を作成できます。

指示ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md`: リポジトリに対する**すべての**リクエストで Copilot に送られる単一の指示ファイルです。Copilot へのチャットや CLI リクエストの大半に関係するプロジェクト全体の情報を記載します。技術スタック、構築するものの概要、ベスト プラクティス、全体に適用する指針などを含めます。
- `.github/instructions/*.instructions.md`: 特定のタスクやファイルの種類に対する指示を作成できます。TypeScript や Astro などの言語、UI コンポーネントや単体テストの作成といったタスクに関するガイドラインを記載します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat でのコード生成にのみ使われます。コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの指示と `applyTo` フロントマターを含む `*.instructions.md` ファイルを使用します。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの標準に基づく指示ファイルにも対応しています。詳しくは[指示ファイルの対応状況][custom-instructions-support]を参照してください。

### 指示ファイルを管理するためのベスト プラクティス

指示ファイルの作成に関する詳しい説明はこのワークショップの対象外ですが、サンプル プロジェクトには代表的な方法が示されています。大まかな指針は次のとおりです。

- `copilot-instructions.md` には、構築するもの、プロジェクトの構成、全体に適用するコーディング標準など、プロジェクト全体に関する情報を記載します。
- `*.instructions.md` ファイルには、単体テスト、Astro コンポーネント、データ層など、特定のファイルの種類やタスクに関する指示を記載します。
- 自然な言葉を使い、明確に指示します。コードの良い例と避けるべき例も示します。

指示ファイルの作り方に決まった正解がないのと同様に、AI の使い方にも 1 つの正解はありません。試しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、充実した指示ファイルを用意しましょう。このプロジェクトのファイルを確認すると、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けの指示があることが分かります。
>
> Copilot に指示ファイルを生成させることもできます。操作方法は利用環境によって異なります (たとえば VS Code の **チャットを構成 → エージェント指示を生成**、Copilot CLI の `/init` など)。該当する環境のレッスンで説明します。
>
> テンプレートやひな形が必要な場合は、指示ファイル、カスタムエージェント、その他のリソースを集めたリポジトリ [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、コアとなる `copilot-instructions.md` と、さまざまなタスク向けの `*.instructions.md` ファイルが用意されています。エディターまたは GitHub の Web UI で開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** には、ネストされた **GitHub Actions Workflows** の指針もあります。これらは Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ層、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドで、指示を適用するファイルを指定する glob を確認します。ここでは、`**/*.test.ts` に一致する TypeScript テスト ファイルなどが対象です。
5. このプロジェクトで単体テストを作成するための指示を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて、末尾までスクロールします。`unit-tests.instructions.md` などの指示ファイルや、プロジェクト内の既存ファイルへのリンクを確認します。大きな指示を再利用可能な小さなファイルに分け、コード生成時に参考例を示せます (パスはリポジトリ ルートではなく、指示ファイルを基準とします)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションには、プロジェクトのコーディング標準が記載されていますが、コード内のドキュメント作成はまだ求めていません。次の手順では、TSDoc コメントとファイル先頭のコメントを追加するルールを設定します。

## リポジトリ全体に適用する標準を追加する

ここで行う編集は 1 つです。コード内に TSDoc コメントとファイル単位のコメント ヘッダーを記載するというプロジェクト全体のルールを追加します。後の演習で Issue を割り当てると、cloud agent がこのルールを適用します。

編集を始める前に、作業ブランチを作成します。cloud agent は Issue の対象ブランチから指示を読み込みますが、ここでは編集を個別にコミットします。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前述のとおり、`.github/copilot-instructions.md` はプロジェクト全体の情報を Copilot に伝えるためのファイルです。コード提案を改善できるよう、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. **Code formatting requirements** セクションを見つけます (27 行目前後です)。プロジェクトのコーディング標準が記載されていますが、コード内ドキュメントのルールはまだありません。そのため、生成されたヘルパーにドキュメント コメントがありませんでした。
3. 既存の標準のすぐ下に、次の Markdown 行を追加します。ファイル ヘッダーと TSDoc コメントを追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、指示ファイルはリポジトリ レベル (`.github/copilot-instructions.md`) に作成して全体に適用することも、特定の言語、ファイルの種類、タスク向けの `*.instructions.md` として作成することもできます。先ほど追加したコメントのルールのようなプロジェクト全体の標準には、リポジトリ レベルのファイルが適しています。

## 指示の変更をコミット、プッシュ、マージする

cloud agent は、対象 Issue のブランチにある指示ファイルを読み込みます。次の演習で Issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。変更を利用できるように、指示を `main` にマージする必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けてプルリクエストを作成し、マージします。次の演習で Issue に取り組む際、cloud agent はこの指示を読み込みます。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチの作成を省略し、`main` に直接コミットできます。ここでは実際のプロジェクトでの作業に近づけるため、ブランチを使っています。

## まとめと次のステップ

このプロジェクトで Copilot が指示ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。ハーネスの残りで cloud agent が作成するプルリクエストに、この標準が適用されます。

次は[最初の Issue を Copilot cloud agent に割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う指示ファイル][instruction-files]
- [効果的なカスタム指示を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
