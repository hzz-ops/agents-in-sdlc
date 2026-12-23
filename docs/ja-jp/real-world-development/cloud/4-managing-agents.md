---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前の2つの演習では、Copilot cloud agent にユーザー体験の改善と機能追加を目的とする3つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクは、GitHub.com の[エージェントページ][agents-page]など、さまざまなツールで管理できます。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行された操作を調べたり、進行中のセッションに指示を出して作業の方向を調整したりできます。

このレッスンでは、次の操作を行います。

- エージェントページで cloud agent のタスクを監視します。
- 実行中のセッションに指示を出し、機能を追加で依頼します。

## シナリオ

エージェントに高コントラストモードの作成を依頼した後、チームはライトモードも追加したいと考えました。サイトのスタイルと切り替え機能をすでに更新しているため、同時に追加するのが合理的です。高コントラストに加えてライトモードも実装されるよう、エージェントに指示を出します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインの両方にタスク一覧が表示されます。次のような、Copilot に割り当てたタスクがあることを確認します。
   - コードベースのドキュメントの更新。
   - ゲーム変更用 API の生成。
   - Web サイトへの高コントラストモードの追加。
3. 実行中のタスクを1つ選択し、Copilot が実施した操作を確認します。次のような操作が含まれます。
   - リポジトリからのコードのチェックアウト。
   - Copilot の作業環境の作成。
   - MCP サーバーのセットアップ。
   - 割り当てられたタスクを完了するための各種作業。

> [!NOTE]
> 表示される手順は、Copilot の作業状態や選択した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。ここから PR と変更ファイルを確認し、進行状況をさらに監視できます。

## Cloud agent に指示を出す

実行中のタスクを確認したので、高コントラストモードの作業中にライトモードも追加するよう Copilot に依頼します。

1. 高コントラストモードを追加するセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状態によって異なります。

    ![mission control のアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業を開始したことが表示されるまで、数分間セッションを確認します。作業開始後は、次の画面のようなメッセージが表示されます。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![agents ページの cloud agent タスクで作業中セッションへの指示ダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込むことを確認します。

## Copilot の作業を待つ

これまでと同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行していた手順が終わると、新しい依頼を作業に取り入れます。

完了まで数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視してガイドする中心的な場所である Copilot agents ページを確認しました。mission control では、進行中と完了済みのタスクを追跡し、実行中の作業を確認して、作業範囲の変更や追加の指示を行えます。

次の概念を確認しました。

- mission control とエージェントページを使って cloud agent のタスクを監視する方法。
- 実行中のセッションに指示を出して機能を追加する方法。

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成したプルリクエストを[反復して改善する][next-lesson]方法を確認します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
