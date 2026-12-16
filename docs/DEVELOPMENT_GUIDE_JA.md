# ZOIゲームブリッジ 開発・引き継ぎガイド

2026-12-16確認。公開版v0.1.43を基準とします。今後の変更時は実コードを優先してください。
この文書の「ZOI」は配信PC上のゲームブリッジです。「ZOI BASE」という別サービスの構成を説明するものではありません。

## 1. WEB版・アプリ版・配布版

開発元は E:\SteamLibrary\ZOI_Bridge、通常の接続先は http://127.0.0.1:55001/ です。
ローカルWebアプリなので、外部のWebサイトを更新するだけで全利用者が変わる仕組みではありません。

このPCのアプリショートカットは Start-ZOI-Prototype.ps1 を実行します。
ブリッジ・リスナー管理・アバターの起動と、Edgeアプリウィンドウの表示を行います。
共通起動のショートカットは F:\01_ゲーム連動\launchers\Start-AllBridges.ps1 -Page home です。
このPCのWEB表示とアプリ表示は同じソースを使います。Pythonの変更にはプロセス再起動が必要です。

配布先はPython同梱の独立したバージョン別ファイルを使用します。
ソース修正 → テスト → 配布ZIP作成 → GitHub通常版公開 → 利用者が更新、という順番です。
ゲーム内Modの変更は、ゲーム終了後にMod再導入とゲーム再起動が必要です。

配布データは F:\ZOI_Bridge_Storage\distribution\output に保存します。
開発フォルダの distribution/output はそこへのジャンクションです。同一データです。

## 2. ギフトからゲーム内発動まで

1. TikTok LIVE受信。開発環境では別のリスナー管理プロジェクト、配布版では distribution/live_receiver.py と同梱LIVEワーカーを使用します。
2. listener_link.py が受信連動を担当し、stream_overlays.py がプリセット・トリガー・ルーレット・通知などの共通処理を担当します。
3. server.py がHTTP要求をゲーム別処理に振り分けます。効果一覧と発動経路はゲームごとに実装があります。
4. ゲーム別アダプターがIPC等でゲームModへ渡します。
5. Modがゲーム内のAPIを呼び、結果を戻します。受付成功と実際の発動成功を区別します。

既存の重複防止、repeatCount、結果通知の経路を利用してください。
ルーレット演出完了とゲーム効果実行のタイミングを独断で変更しないでください。
受信経路の完全な仕様を変更する場合は listener_link.py と stream_overlays.py の呼び出し先まで追ってください。

## 3. ゲームごとの入り口

| ゲーム | Python側 | 画面・主な資料 |
|---|---|---|
| Dumpster Gang | dumpster_http.py、dumpster_peer.py、dumpster_coop.py、dumpster_mod.py | dumpster.html、dumpster-mod/ |
| Japanese Ramen Simulator | server.py のラーメン用処理 | ramen.html |
| 脱毛サロン | salon_http.py、salon_adapter.py、salon_queue.py、salon_delivery.py | salon_control.html、salon/ |
| カジノ | casino_http.py、casino_web.py | casino_dashboard.html |
| おもちゃ | toys_integrated.py と別プロジェクトのbridge | toys用同梱ファイル |
| ボンバーマン | bomberman_http.py | bomberman.html、bomberman-effects.json |
| スイカ | suika_http.py | suika/ |

これは入口の表です。正確な対応ゲーム名・Steamフォルダ・Mod配置は game_mods.py のGAMESと実際のSteam環境で確認します。
Unreal系はUE4SS Lua、Unity系はBepInExプラグイン等を利用しています。全ゲームに同じModを使うことはできません。
外部プロジェクトや導入済みのDLL/Luaから配布物を作る箇所があるため、このフォルダだけで全Modを再コンパイルできるとは限りません。

## 4. 妨害効果を作るときの調査

ゲームが用意した処理・プロパティ・クラスを調べ、それをゲームのメインスレッド上で呼ぶ構成です。
関数名だけ見つかっても正しく使えるとは限りません。
入力の型、実行権限、サーバー/クライアントの役割、対象Actor、初期化、終了処理を確認します。

Unreal側は導入済みUE4SSのCXXHeaderDump、既存Lua、runtime-probe.txt、stream-effects.logが手掛かりです。
Dumpster GangではCageReferenceとI_Cageの捕獲/解放関数、業者のAI Controllerと到着状態などを調べて実装しました。
生成したActorは、AI初期化前から追加物として追跡し、元からいたActorと混同しないようにします。
IsValidだけでなく破棄中の状態を考慮し、マップ切替後に古い参照を使わないようにします。
遅延コールバック、終了処理、スロットや実行中フラグの解除まで実装範囲です。
所有する対象と共有対象を分け、オンラインで他のプレイヤーを誤操作しないようにします。

Unity側は既存プラグインのソースとゲームAPIを確認し、適切なゲームスレッドで実行します。
DLLだけ更新しても配布ZIPやMod導入元が古いままにならないように確認します。

## 5. Dumpster Gangで効果を追加する実例

ランダム食べ物は code= dumpster.food、id= food、Lua command= food です。
表示名と内部IDは別です。

関連する変更点
- dumpster_http.py のSPECSに名前、分類、コマンド、時間指定、説明を追加。
- dumpster-mod/runtime/stream-effects.lua に効果を実装。既存基本効果はeffects.luaも参照。
- Send-Effect.ps1の許可コマンドに追加。
- stream-runner.luaの実行スロット、クールダウン、時間終了、束処理との整合を確認。
- 共有対象ならSHARED、ゲスト対応、dumpster_peer.pyの送受信・結果確認を検討。
- effect-art/dumpster.food.png と effect-art/catalog.js に画像を登録。
- 配布元がworkspaceの新ファイルを読むことを distribution/build_release.py で確認。

ゲーム別の発動要求の例
```json
{"code":"dumpster.food","name":"テスト","eventId":"food-test-001","repeatCount":1}
```
これは実際に効果を出す要求です。実機への送信は実行前にユーザーの状況を確認してください。
エンドポイントや入力制限は dumpster_http.py と server.py の現行実装を参照します。

## 6. アライグマのIPCと結果確認

dumpster_http.py はeventsをSQLiteで管理し、tickで配送します。
direct_send/send_effect/send_batch、confirm_effect、finish_deliveryなどを追うと流れが分かります。
IPCはstream-command.txt、stream-seconds.txt、stream-repeats.txt、stream-batch.txt等とstream-effects.logを使います。
一時ファイルからの置換で、書きかけを読ませないようにします。
Mod入口は dumpster-mod/main.lua、実行管理は runtime/stream-runner.lua、効果はruntime/stream-effects.lua等です。

同じeventIdの再送では重複発動を防ぎます。
束は受付個数・発動済み個数・残数を一致させ、途中失敗で全件をやり直さないようにします。
結果不明は、すでに発動した可能性があります。無条件に再送しないでください。
「持ち物を落とす」は手ぶらならスキップし、後から拾った物に再適用しません。
業者追加はロビー予約、ミッション開始、到着待ち、実行中、結果確定を区別します。
本人が観戦中でも、共有効果の通信が止まらないようにします。

Steam連動はdumpster_peer.py、distribution/peer_hook.lua、distribution/zoi_peer.cppとDLL等も関連します。
相手PCのコードは直接見えません。手元のテスト合格を相手の実機確認済みと表現しないでください。

## 7. 画像・プリセット・ルーレット

effect-art/catalog.jsのコード登録とPNGを共通で使います。
一覧はdumpster.html、共通プリセットはbridge_home.html、ルーレットはoverlay_roulette.html等から参照します。
画像名だけ追加してもcatalog.js未登録なら表示されない場合があります。
透過PNGを使用し、小さな表示でも区別できる構図にします。
カテゴリ、効果一覧、プリセット候補、アーカイブ状態の整合を確認します。

## 8. テストと現在の実機確認状況

```powershell
python -m unittest test_dumpster_peer test_dumpster_batch test_dumpster_lua
python -m unittest discover -p "test_*.py"
```

test_dumpster_enemy_add.lua、test_dumpster_runner.lua、test_dumpster_food.lua、test_dumpster_batch.luaも参照します。
Lua実行ライブラリ等がなくスキップされた検証は、その旨を報告してください。
2026-12-16の公開前検証は168件中167件合格、1件スキップでした。22種類各10回の通信検証も実施しました。
これらは実機のオンラインプレイ、収監、継続負荷での無事故を証明しません。

既知の確認事項
- 強制収監の実機動作と、ソロ・全員収監時のミッション終了挙動。
- 業者連続追加とマップ移動後の二重生成、削除、AI初期化。
- 過去のUE4SSアクセス違反クラッシュの再発。
- ホスト/ゲスト双方と捕獲・観戦中の通信継続。
- ロビー予約と束の途中失敗時の残数。

## 9. アプリ更新・公開

distribution/build_release.py は許可リストから初回用/更新用ZIPを作ります。
distribution/launcher.py が配布先の更新・バージョン管理を担当します。
distribution/publish_release.py がGitHub Releasesに公開し、latest.jsonとSHA-256で更新先を案内します。
release_updates.py は画面の更新処理に関係します。
build_payloadは配布専用のLIVE受信やデータ保存先を追加変換します。開発ソースと配布ファイルの単純差分を全部不具合と判断しないでください。

公開前の確認
- 初回用と更新用の中身が一致し、新PNGとModが同梱されていること。
- Python構文、Mod ZIPの破損、置換プレースホルダーとインストール先。
- 個人プリセット、DB、視聴者情報、APIキー、ローカル公開設定が混ざっていないこと。
- 更新で利用者のプリセットやデータを置き換えないこと。
- 旧バージョンの更新確認が新しい通常版を返すこと。

公開先は https://github.com/BORUZOI/zoi-bridge-releases です。
認証情報は既存の公開処理を利用し、ドキュメントや出力へ転記しないでください。
GitHub公開、配信中の再起動、実機効果の送信は依頼範囲を確認して実行します。

## 10. ClaudeとCodexの分担

ゲームごとに担当を決め、同じファイルを同時に編集しないでください。
可能なら別のGit worktreeを使用し、利用可能なリポジトリと現在の作業状態を最初に確認します。
共通プリセット、ギフト受信、更新機能の変更が必要なら担当者同士で変更範囲を共有します。
完了時は変更ファイル、実行テスト、未確認事項、実機への導入有無、公開有無を報告してください。
「画像登録済み」「要求を送信できる」「ゲーム内で発動確認済み」は別の状態です。
