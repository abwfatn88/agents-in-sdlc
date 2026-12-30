---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習で、ユーザー エクスペリエンスの改善と機能追加を目的とする 3 つのタスクを Copilot cloud agent に依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクの進捗を監視することも重要です。

cloud agent に割り当てたタスクを管理するツールはいくつかあります。[GitHub.com のエージェント ページ][agents-page]では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。このミッション コントロールで実行内容を調べ、作業中のセッションに追加の指示を送ることもできます。

このレッスンでは、次のことを行います。

- エージェント ページで cloud agent のタスクを監視します。
- 作業中のセッションに指示を送り、機能追加を依頼します。

## シナリオ

エージェントにハイ コントラスト モードの作成を依頼した後、チームはライト モードも追加するよい機会だと気付きました。サイトのスタイルを更新し、切り替え機能を追加しているので、ライト モードも含めるのが自然です。ハイ コントラストだけでなくライト モードも実装するよう、エージェントの作業を調整します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインにあるタスク一覧を確認します。割り当てた次のタスクなどが表示されます。
   - コードのドキュメントを更新する。
   - ゲームを変更する API を生成する。
   - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを 1 つ選択し、Copilot が実行した操作を確認します。次のような内容が表示されます。
   - リポジトリからコードをチェックアウトする。
   - Copilot が作業する環境を作成する。
   - MCP サーバーをセットアップする。
   - 割り当てられたタスクを完了するために実行したさまざまな手順。

> [!NOTE]
> 表示される手順は、作業の状態や Copilot が選択したアプローチによって異なります。

4. 右側に表示される PR ペインも確認します。ここから PR と変更されたファイルを確認し、進捗を監視できます。

## cloud agent に追加の指示を送る

実行中のタスクを確認したので、Copilot がハイ コントラスト モードを作成している間に、ライト モードも追加するよう依頼します。

1. ハイ コントラスト モードのセッションを選択します。Copilot が付けた名前や作業の状態によって、タイトルは異なります。

   ![ミッション コントロールのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すまで数分間セッションを確認します。作業が始まると、以下のようなメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに、次のプロンプトを追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![エージェント ページで、作業中のセッションに指示するダイアログが強調表示された画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを認識し、作業に含めたことを確認します。

## Copilot に作業を続けてもらう

前回と同様に、Copilot が更新したタスクに取り組みます。メッセージを送信した時点で作業していた手順を終えた後、新しい依頼を作業に取り込みます。

完了まで数分かかるので、ここでこれまでに学んだ内容を振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot cloud agent のタスクを監視して指示するための中心的な場所である Copilot agents ページを確認しました。ミッション コントロールを使うと、実行中および完了済みのタスクを追跡し、作業内容をレビューして、進行中のタスクの範囲を調整したり追加の指示を与えたりできます。

次の内容を学びました。

- ミッション コントロールとエージェント ページで cloud agent のタスクを監視する。
- 作業中のセッションに追加の機能を依頼する。

Copilot がアクセシビリティ機能を実装している間に、次は Copilot が作成したプルリクエストを[改善します][next-lesson]。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
