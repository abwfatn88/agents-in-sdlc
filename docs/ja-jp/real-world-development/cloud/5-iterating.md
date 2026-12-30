---
title: "演習 5: GitHub Copilot の作業を反復する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー エクスペリエンスの改善と機能追加を目的に、GitHub Copilot と複数のタスクに取り組みました。コードへのドキュメント追加、デザイン チームが改善を重ねられる関連ゲーム機能の作成、ハイ コントラストとライト モードの切り替えを含むアクセシビリティ機能の実装を依頼しました。コードの変更を確認し、必要に応じて Copilot にフィードバックして改善しましょう。

### シナリオ

何度も説明したように、生成 AI を導入してもソフトウェア設計と DevOps の基本は変わりません。生成されたコードは必ずレビューし、通常の DevOps プロセスに沿って作業します。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関する GitHub Copilot の提案を確認します。

## セキュリティと GitHub Copilot cloud agent

Copilot cloud agent は非同期かつ人の監視なしに作業するため、安全を保つためにいくつかのセキュリティ制約が設定されています。

- Copilot はリポジトリの読み取り権限だけを持ち、書き込み権限はコードの作業に使用するブランチに**のみ**あります。
- cloud agent は GitHub Actions 内で実行され、専用の一時的な環境を作成して作業します。
- GitHub Actions ワークフローは、人間が承認するまで実行できません。
- [外部リソースへのアクセスは既定で制限されています](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)。MCP サーバーも対象です。

## 生成されたドキュメントをレビューする

まず、GitHub Copilot cloud agent が作成した最初のプルリクエスト (PR)、コードへのドキュメント追加を確認します。GitHub.com の標準的な PR インターフェイスを使います。

> [!NOTE]
> PR の確認中に、Copilot がファイアウォールによってブロックされたという警告が表示されることがあります。Copilot は外部 MCP サーバーへの呼び出しなど、外部リソースへのアクセスが既定で制限されているため、これは**想定どおり**です。必要に応じて、[Copilot cloud agent のファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.com のリポジトリに戻ります。
2. **Pull Requests** を選択して、プルリクエストの一覧を開きます。
3. **Add missing documentation** などのタイトルが付いた PR を開きます。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストに **[WIP]** が表示されます。その場合は完了するまで待ちます。数分かかる場合があるので、休憩したり、学んだことを振り返ったりしてください。

4. PR の準備ができたら **Files changed** タブを選択して変更をレビューします。

   ![Files changed タブ](../../../_images/shared-pr-files-changed.png)

5. 新しく追加された TSDoc ドキュメント コメントやその他のドキュメントを含むコードを確認します。具体的な変更内容は異なる場合があります。

   変更を確認しながら、TSDoc コメント、TypeScript の規約、ファイル ヘッダーを探します。これらは演習 2 の最初に確認したカスタム指示ファイルに基づいています。

6. 更新内容をレビューし、問題がなければ **Conversation** タブに戻って下へスクロールします。
7. ワークフローの承認待ちを示すインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. ワークフローがプルリクエストのチェック欄に追加されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilot に変更を依頼する

プルリクエストで Copilot と作業するとき、一方向に指示するだけではありません。チーム メンバーと同じように、PR のコメントやコードへのインライン コメントで Copilot にメンションできます。Copilot はコメントを確認して、対応する新しいセッションを開始します。結果は確定的ではないため、依頼内容を厳密に指定することはできません。次のような変更を依頼できます。

- 各コード ファイルの先頭に、その役割を簡潔に説明するコメント ヘッダーを追加する。
- TypeScript と Astro ファイルに TSDoc ドキュメント コメントを追加する。
- Astro アプリの構成を説明する README を作成する。

1. **@copilot** を通常のユーザーと同じようにメンションして、生成されたドキュメントの変更をコメントで依頼します。上記の例、またはコードベースに追加したいドキュメントについて別の提案を使います。
2. **View Session** を選択して、Copilot が作業する様子を確認します。Copilot が変更用に新しいセッションを開始します。
3. **Back to pull request** を選択してプルリクエストに戻ります。

   ![Back to pull request](../../../_images/ex7-back-to-pr.png)

4. Copilot が変更を完了すると、PR に新しいコミットが表示されます。
5. **Files changed** タブを選択し、変更をレビューします。

満足するまで反復できます。問題がなければ、PR をドラフトからレビュー可能な状態に変更し、`main` ブランチにマージします。

![PR をレビュー可能な状態にする](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能をレビューする

ゲーム詳細ページに関連ゲームを表示する Issue に対して、Copilot が作成した PR を確認します。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Show related games on the game details page** などのタイトルが付いた PR を選択します。
4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 更新内容をレビューし、問題がなければ **Conversation** タブに戻って下へスクロールします。
6. ワークフローの承認待ちを示すインジケーターが表示されます。
7. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

8. ワークフローがプルリクエストのチェック欄に追加されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespace でこのブランチに切り替えて、関連ゲーム機能を手動でテストできます。Codespace に移動してターミナルを開き、次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名 (例: **copilot/fix-8**) に置き換えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot が関連ゲーム機能を作成しました。これまでと同様に、Copilot cloud agent に更新を依頼して反復できます。たとえば、表示する関連ゲームの数を調整したり、コメント ヘッダーや TSDoc コメントを追加したりできます (この Issue を割り当てたのは、カスタム指示を更新する**前**だったことを思い出してください)。前の PR と同じように、**Conversation** タブにコメントを追加すると Copilot が確認し、新しいセッションを開始します。

## アクセシビリティ機能をレビューする

最後に、アクセシビリティ カスタムエージェントを使って実装した機能をレビューします。この PR には、演習 3 で割り当てたハイ コントラスト モードと、演習 4 でミッション コントロールから依頼したライト モードの両方が含まれているはずです。

1. GitHub.com のリポジトリに戻ります。
2. **Pull Requests** タブを選択します。
3. **Add high contrast mode to website** などのタイトルが付いた PR を選択します。

> [!NOTE]
> Copilot がまだ作業中の場合、プルリクエストに **[WIP]** が表示されます。その場合は作業が完了するまで待ちます。数分かかる場合があります。

4. **Files changed** タブを選択し、生成されたコードをレビューします。
5. 実装を確認し、特に次の点に注意します。
   - モードを切り替える UI コンポーネント。
   - ユーザー設定を保存するためのローカル ストレージの使用。
   - ハイ コントラスト モードとライト モードの CSS またはスタイル変更。
   - ARIA ラベルやキーボード操作などのアクセシビリティ属性。
   - モード切り替えを管理する JavaScript/TypeScript コード。

6. 更新内容をレビューし、問題がなければ **Conversation** タブに戻って下へスクロールします。
7. ワークフローの承認待ちを示すインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows** を選択します。

   ![Approve and run workflows](../../../_images/shared-approve-workflows.png)

9. ワークフローがプルリクエストのチェック欄に追加されます。問題がなければ、単一 Astro アプリのプロジェクト チェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespace でこのブランチに切り替えて、アクセシビリティ機能を手動でテストできます。Codespace に移動してターミナルを開き、次のコマンドを実行します。`<branch-name>` は Copilot が作成したブランチ名に置き換えます。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   その後、アプリケーションを起動し、ブラウザーでハイ コントラストとライト モードを切り替えます。ページを再読み込みしても設定が保持されることを確認します。

カスタム アクセシビリティ エージェントが、アクセシビリティのベスト プラクティスに沿った機能の実装を Copilot に導いたことを確認してください。アクセシビリティ上の懸念や改善点があれば、前の PR と同じように、コメントで **@copilot** に更新を依頼できます。

## 任意の演習 — 作業をさらに委任する

cloud agent は、バックログの実際のタスクを任せ、その間に別の作業を進める使い方に適しています。この習慣を身に付けるため、リポジトリにいくつか Issue を作成して Copilot に割り当ててみましょう。

- ゲーム詳細ページに支援者の関心フォームを追加する。
- ゲーム一覧ページにページネーションを実装する。
- データ アクセス ヘルパーに入力検証とエラー処理を追加する。

## まとめ

Cloud agent ハーネスを完了しました。これらのレッスンを通じて、次のことを行いました。

- **リポジトリに含まれるカスタム指示ファイルを確認し**、cloud agent の出力への影響を理解しました。
- **Issue を Copilot cloud agent に割り当て**、環境をセットアップし、計画して、非同期で作業する様子を確認しました。
- **アクセシビリティ向けのカスタムエージェントを作成して使い**、ハイ コントラストとライト モードの切り替えを追加しました。
- **Copilot agents ページをミッション コントロールとして使い**、作業中にアクセシビリティ セッションを監視して指示しました。
- **cloud agent のプルリクエストをレビューして反復し**、変更を依頼するために `@copilot` をメンションし、ワークフローを承認しました。

## レビューと次のステップ

Cloud agent ハーネスを完了しました。学んだ内容をさらに試すには、ほかのハーネスも役立ちます。

- 🖥️ **[VS Code ハーネス](../../vscode/)** — IDE から Copilot Chat のエージェント モードと MCP 統合を試します。
- 💻 **[CLI ハーネス](../../cli/)** — Plan と Autopilot、エージェント スキル、カスタム QA エージェント、Playwright MCP、Agent Merge、任意の `/delegate` による cloud agent への引き継ぎを使い、レビュー済みの 2 つの変更をターミナルからリリースします。

自分のリポジトリで、次の案を試してください。

- リファクタリングやテスト範囲の改善に関する Issue を cloud agent に割り当てる。
- 別の分野向けにカスタムエージェントを作成する。
- 別の技術スタック向けに `copilot-setup-steps.yml` を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilot エージェントについて][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローのベスト プラクティス][cloud-agent-best-practices]
- [Copilot cloud agent のファイアウォールを設定する][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
