# SignalHarbor｜ゲームUIの信号配線をリプレイで直す

[配布ZIPをダウンロード](./SignalHarbor-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 実測カードPDF（配布ZIP内: `examples/trace-card.pdf`） · 主例レビュー（配布ZIP内: `examples/lantern/review.html`） · 方法（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

ゲームのメニューをコピーしたら、最初だけ表示したいヒントが毎回表示される。逆に反復操作の表示が1回で消え、記録には処理コードも渡らなくなっている。Godotの永続シグナル接続は、受信先・渡す引数・一度限りのフラグの組合せで、こうした問題を起こすことがあります。

SignalHarborは、制作者が明示した発火順序と期待受信ログを、新しいシーンの各インスタンスで照合します。許可候補内から**費用合計→変更する接続枠数→候補ID列**が最少になる配線を求めます。既存ゲームを読み取ったり自動編集したりはしません。元の配線と新しい配線を含む独立したGodot検証プロジェクトを作ります。

## すぐ試す

1. ZIPを展開し、主例レビュー（配布ZIP内: `examples/lantern/review.html`） と カード（配布ZIP内: `examples/trace-card.pdf`） を開きます（追加ソフト不要）。
2. Godot 4のProject Managerで examples/lantern/godot/project.godot を開きF5。Explore、Returnの切替で、実際の before/after シーンにシグナルを発火させた結果が見られます。各シナリオを新しいインスタンスで2回リプレイします。通常画面は収集済みの実測1回目を表示。
3. 主例の発火ログは合計11件。旧配線の欠落8件・余分6件が、4枠・費用6の修正でともに0。共通処理コード42を渡し、Hintは1回目だけ、Badgeは固定コード5を毎回、Dialも毎回受信します。旧配線でも最初のイベントだけなら正しそうに見えるため、連続シナリオで確認します。
4. 接続相手固定例（配布ZIP内: `examples/pinned/review.html`） は枠の交換を禁止し費用11。固定保留例（配布ZIP内: `examples/locked/review.html`） はヒントを毎回接続する固定条件でHOLD。二重接続保留（配布ZIP内: `examples/duplicate/review.html`） は未発火の送信元であっても同じ受信先への二重接続を拒否。単発例（配布ZIP内: `examples/single/review.html`） は一度限りか毎回かを1回の発火では区別できない例。

## 自分の配線を計算する

Python 3.10以上、標準ライブラリのみ。新しい出力フォルダを指定します。
```sh
python3 signalharbor.py examples/lantern.json my-trace
```
成功0、候補内で不可3、入力/出力エラー1。plan.json・review.htmlは常に作成（入力/出力エラー除く）。成功時のみ godot/ 内に before.tscn・after.tscn・project.godot等を生成します。実機検証は任意でGodot 4.8にて下記を実行でき、native.jsonを保存します。
```sh
godot --headless --path my-trace/godot --audio-driver Dummy -- --report /absolute/path/native.json
```
GodotのProject ManagerでF5でも試せます。実行時は元の配線・修正案を別の合成シーンからロードし、受信関数と接続一覧を記録します。

### 入力
- title: 説明。sources、sinks: 各1〜12個のASCII ID。
- routes: 1〜14個の接続枠。id、source、current（現在候補ID）、allowed（検討を許可する候補ID）、options（1〜12件）。候補積は200万以下。
- 各 option: id、sink、mode、once、token、cost。mode は off（sink/token=null・once=false）、pass（発火値を渡す）、drop（引数なし）、append（発火値と固定tokenを渡す）、replace（発火値を捨て固定tokenだけ）。pass/dropはtoken=null。costは0〜10000の整数、現在候補は0。候補の設定重複は不可。候補IDは枠内一意。現状の候補をallowedから除けば強制変更できる。
- scenarios: 1〜8個、各events 1〜30個。event はsource、value（整数−9999〜9999）、expect（受信先ごとにsinkとargs 0〜2個の整数）。各シナリオで新しいノードが生成される。
- once=trueはその送信元の最初の発火で受信後、自動切断。複数送信元を混在可能。受信先ごとの呼び出しは順不同で照合します。物理的な受信先の重複は許可しません。同一source/sinkペアは最大1接続（未発火でも）。上記の整数値は検証用のコードです。

このツールは同期・非再入・引数1個の単純なシグナル、空の受信関数に限ります。既存の任意GDScript、動的接続、遅延接続、接続順序と副作用、途中でのノード解放、引数の型変換・エラー等を静的に分析するものではありません。記述したケースに対する有限モデル内の最適解です。未試験の順序・値や実ゲームの操作から同じ発火列が生じることは保証しません。プログラムの動作を変える前に実ゲーム側で別途検証してください。

## 検証を再現する
Godot 4.8、Python 3.10+、PDF確認にはReportLab（生成済みPDFを見るだけなら不要）。ZIP展開直後の場所で:
```sh
bash tests/verify_release.sh /absolute/path/to/new-proof-folder
```
独立オラクル・CLI出力・実アプリ受信ログと接続情報、実際のPackedScene再保存と再読込、新規PDF生成を照合します。音声/通信/外部APIなし。
