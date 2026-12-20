---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの演習では、ユーザー体験の改善と機能追加を目的に、GitHub Copilot cloud agent に3つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[エージェントページ][agents-page]では、オープンなプルリクエスト (PR) があるすべてのエージェントタスクを確認できます。実行内容を調べたり、進行中のセッションに指示を送ったりできます。

このレッスンでは、次の内容を学習します。

- エージェントページで cloud agent のタスクを監視する。
- 作業中のセッションに追加機能を依頼する。

## シナリオ

エージェントにハイコントラストモードを作成させた後、チームはライトモードも追加するよい機会だと考えました。サイトのスタイルと切り替え機能をすでに更新しているため、ライトモードも含めるのが自然です。エージェントの作業に指示を送り、ライトモードも実装させましょう。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状態を確認します。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスクリストを確認します。次のようなタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲーム変更用の API を生成する。
   - Web サイトにハイコントラストモードを追加する。
3. 実行中のタスクを選択し、Copilot が行った作業を確認します。たとえば、リポジトリのチェックアウト、作業環境の作成、MCP サーバーの設定、タスクを完了するためのさまざまな作業などです。

> [!NOTE]
> 表示される手順は、作業の進捗状況や Copilot が選択した方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) パネルも確認します。ここから PR と変更ファイルを見て、さらに詳しく監視できます。

## Cloud agent に指示を送る

実行中のタスクを確認したので、ハイコントラストモードの作業をしている Copilot にライトモードの切り替え機能も追加するよう依頼します。

1. ハイコントラストモードを追加しているセッションを選択します。正確なタイトルは Copilot が付けた名前や作業状態によって異なります。

    ![ミッションコントロールに表示されたアクセシビリティのセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![Agents ページで、作業中のセッションに指示するダイアログを示した画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> キーを押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に追加したことを確認します。

## Copilot に作業を続けてもらう

前と同じように、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中の手順を終えた後、新しい依頼をワークフローに取り込みます。

作業には数分かかります。その間に、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

GitHub Copilot cloud agent のタスクを監視し、方向付ける中心的な場所である Copilot agents ページを確認しました。ミッションコントロールでは、進行中および完了したタスクを追跡し、実行中の作業を確認して、進行中のタスクに追加の指示を送れます。

この演習では、次の内容を学習しました。

- ミッションコントロールとエージェントページを使って cloud agent のタスクを監視する。
- 作業中のセッションに追加機能を依頼する。

Copilot がアクセシビリティ機能を実装している間に、[Copilot が作成したプルリクエストを反復して改善します][next-lesson]。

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
