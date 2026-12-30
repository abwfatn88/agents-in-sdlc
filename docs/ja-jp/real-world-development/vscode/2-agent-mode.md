---
title: "演習 2 - Copilot Agent Mode で新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの小さな変更でも、通常は複数のファイルを更新し、テストを実行する必要があります。開発者は必要なファイルを探して変更し、テストを実行してデバッグし、変更漏れに気付いてさらに修正するという作業を繰り返します。

こうした作業を支援するのが Copilot Agent Mode です。

Copilot Agent Mode は IDE 内でより自律的に動作します。開発者と同様に、プロジェクトの構成を調べ、必要な変更を加え、テストなどのタスクを実行し、見つかった問題を自動的に修正します。Agent Mode を使ってサイトに機能を追加する方法を見ていきましょう。

> [!NOTE]
> 名前は似ていますが、エージェント モードと cloud agent は異なる用途に設計されています。エージェント モードは IDE 内で作業し、すばやくフィードバックを得ながらやり取りできます。cloud agent は、チーム メンバーのように Issue とプルリクエストを通じて対話し、非同期で作業します。

この演習では、次の方法を学びます。

- Copilot Agent Mode でプロジェクトを調査し、関連ファイルを特定して、連携した変更を加える。
- GitHub Copilot Agent Mode で UI とデータ層をまたぐ新機能を実装する。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする。

## シナリオ

ゲーム一覧が増えてきたので、カテゴリと発行元で絞り込めるようにします。前の演習で発行元ヘルパーを追加しました。Copilot Agent Mode を使って、残りのデータ層、UI、テストの作業を完了します。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、Tailspin Toys の Web サイトを調べて現在の機能を確認します。

この Web サイトは開発者向けテーマのボードゲームを扱うクラウドファンディング プラットフォームです。ユーザーはゲーム一覧を表示し、ゲームの詳細を確認できます。Web サイトは単一の Astro アプリで、ビルド時にページを静的 HTML としてレンダリングします。ページは Drizzle ORM を通じて frontmatter 内からローカル SQLite データベースを直接クエリします。個別のバックエンド API やクライアント側 UI フレームワークはありません。再利用可能なデータ アクセス ヘルパーは `src/lib/` に置き、インタラクティブな動作には標準 DOM API を使う小規模でスコープを限定した Astro `<script>` を使います。

### Web サイトを起動する

単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。次の手順で GitHub Codespace から実行します。

1. Codespace に戻ります。前の演習を終えて `main` にいるはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルタリング作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro 開発サーバーが起動すると、次のような URL を示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` を開くように促すダイアログが表示された場合は、**x** を選択して閉じます。

5. <kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら、ターミナルの Astro サーバー アドレス `http://localhost:4321` を選択して Web サイトを開きます。

> [!NOTE]
> Codespace を使っている場合、ターミナルの localhost URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは Web サーバーをホストする Codespace へのプライベート トンネルです。

### Web サイトを調べる

Web サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **Home Page**: タイトル、画像、説明を含むボードゲームの一覧を表示します。
- **Game Details Page**: ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳細を表示します。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに異なるため、必要な手順で説明します。

Web サイトの初期実装は動作していますが、新しい機能を追加して改善します。まずバックログを確認しましょう。テンプレートからプロジェクトを作成すると Issue のバックログが自動的に用意されます。GitHub Copilot に項目を表示してもらいます。

1. Chat ビューのエージェント ドロップダウンから **Agent** を選びます。Agent は複数ファイルの変更を自律的に計画・実装し、ターミナル コマンドを実行してツールを呼び出します。

   ![Chat ビューのエージェント ピッカーの画面](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者は、特定のモデルを推奨していません。作成時に Claude Sonnet 4.5 を使ったため、手順にも記載しています。提案の一貫性を高めて学習体験をよくすることを期待していますが、LLM の動作は確率的です。ワークショップの記載と異なる提案が表示される場合があります。これは正常な動作です。

> [!NOTE]
> LLM の確率的な性質により、Copilot が別の MCP コマンドを使う場合がありますが、タスクは完了できるはずです。

3. 次のプロンプトを Copilot に送信し、Issue のバックログについて質問します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての Issue を一覧表示するコマンドを実行します。
5. 生成された Issue の一覧を確認します。

Copilot がユーザーに最も役立つと考えた項目から優先順位を付けたことを確認できます。

## 指示ファイルを確認する

Copilot にコードを生成してもらう前に、作業のコンテキストとして使用する指示ファイルを確認しましょう。Web サイトへの機能追加の方法を説明する [user interface (UI)](https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md) ファイルを使います。

1. Codespace で `.github/instructions/ui.instructions.md` に移動します。
2. 機能追加の全般的な指針を確認します。次の内容が含まれます。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト可能性、アクセシビリティに関する原則。
   - Astro、Tailwind CSS、Drizzle など、各ファイルの種類に関する指示ファイルへのリンク。

> [!TIP]
> 指示ファイルから、ほかの指示ファイルやプロジェクト内のファイルを参照できます。パスは指示ファイルの場所を基準とします。指示を再利用し、複雑な内容を小さく分割し、例やテンプレートを示せます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、少なくともアプリケーションに次の 3 つの変更が必要です。

- データ層 (`src/lib/`) に残りのフィルタリング ロジックを追加または調整する。
- フィルタリングの動作を確認するテストを追加または更新する。
- ゲーム一覧ページにフィルタリング UI を追加する。

コードベースにマージする前に、テストを実行して成功することも確認します。Copilot Agent Mode に依頼して、機能を追加しましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、指示ファイルを追加します。

   ![UI 指示ファイルを選択する画面の例](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェント ドロップダウンで **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント ピッカーの画面](../../../_images/shared-chat-mode-selector.png)

4. モデルとして **Claude Sonnet 4.5** が選択されていることを確認します。
5. バックログの関連 Issue に基づいて機能を実装するよう、次のプロンプトで Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関連するファイルを探します。データ層のヘルパー、UI、テストを確認した後、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクト ファイルを調査する画面](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトの調査、ファイルの変更、テストの実行などを行います。タスクとコードベースの複雑さによっては、数分かかる場合があります。その間、エディターに **Keep** と **Undo** が表示されることがあります。作業中は選択する必要はありません。完了すると、すべての変更を保持または取り消す選択肢が表示されます。

7. Copilot の指示に従い、**Continue** を選択してテストを実行します。

   ![Copilot Chat ペインでテスト実行の確認を求めるダイアログ](../../../_images/ex3-agent-mode-run-tests.png)

8. 処理が一時停止したり、途中でテストが失敗したりすることがあります。問題ありません。Copilot はコードの生成とテストを繰り返し、タスクを完了してエラーが検出されなくなるまで作業します。

   ![Copilot Agent Mode の完了した Chat セッション](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot などの AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを起動したブラウザーに戻り、新機能を試します。
11. すべて動作することを確認し、コードをレビューしたら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では GitHub Copilot Agent Mode を使い、Tailspin Toys の Web サイトに新機能を追加する方法を学びました。

- GitHub Copilot Agent Mode で UI とデータ層をまたぐ新機能を実装する。
- Copilot Agent Mode でプロジェクトを調査し、関連ファイルを特定して、連携した変更を加える。
- コードベースにマージする前に、Copilot Agent Mode が生成した変更とテストをレビューする。

次は [Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### ボーナスの探索演習 — ページングを実装する

ゲーム一覧が増えると、ページングが必要になります。この演習で学んだことを使って、Copilot にページングを実装するよう依頼します。次の点を検討してください。

- 既存の指示ファイルを使うなど、ベスト プラクティスに従う。
- ユーザーがページ サイズを選べるようにするか、固定値にするかを決める。
- 希望する実装に必要な指針を Copilot に与えるプロンプトを作成する。
- Copilot に変更を依頼してコンテキストを補い、反復が必要になる場合があります。これは Copilot を使った通常の作業です。

## リソース

- [Copilot の ask、edit、agent モード: それぞれの機能と使い分け][choose-mode]
- [VS Code のエージェント モード][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
