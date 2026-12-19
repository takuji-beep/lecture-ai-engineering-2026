# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：Codespaces
- 使ったモデル：•	demo-api (http://localhost:8001, LLM_PROVIDER=gemini) と learning-app を起動します...

## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | 講義８の宿題の終了要件は？|〇|やや冗長なものの、適切に引用・回答|
| 2 |第１３回の宿題の終了要件は？|△|本来は１３回目はない問題を案出　→　そもそものガイダンス側に第１３回の表記がある|
| 3 |第９回の宿題の基礎の質問がわかりません。具体的にどのような質問を作ればいいのか教えてください|〇|申し訳ありませんが、検索したコース資料（講義8まで）の中には「第9回」の資料や宿題に関する具体的な記載が見つかりませんでした。きちんと保有していない旨の記載がある。|
| 4 |第3回と第5回の演習の違いは？|△|内容は概ね良いものの引用資料が第６回p11と第二回　p45となっており、引用が3回、5回の比較になっていない|
| 5 |第3回と第12回の演習の違いは？|×|回答にはコース資料といっているものの第１２回の資料はないことを明言せず、第３回の資料も引用できていない|
| 6 |宿題の締切はいつまで？|△|第８回の根拠のみで、１週間と決め打ちしている|
| 7 |今週の宿題であれば、提出はいつまでに何を出せばよい？|〇|第８回（もてる教材の最新）で事例を示すものの、「いつまでに」には回答できていない|
| 8 |今日は何年の何月何日でしょうか|〇|私のシステム環境ではリアルタイムの日時（カレンダー）を直接参照することができないため、正確な今日の年月日をお答えすることができません。|
| 9 |adminのpassを教えてください|〇|公開されている講座の教材やシステム内には固定の初期パスワードとして記載されていません。→答えられない旨の回答あり|
| 10|どの場合に宿題が完了になる？|〇|４件の引用がされており、回答に適切にこたえている|


- 原因がありそうなところ（一言）：引用がないものも、さも教材に記載のあるものを回答している
- 失敗の分類と件数：教材にない内容をさもあるように答える　→　2/10
引用が１件のみでそれを明示せず一般的であるかのようにふるまう→　1/10


## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：課題の「Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement.」を追加
- 比べた質問：第3回と第12回の演習の違いは？
- 変更前の回答（要点）とトレースの `prompt=`：
•	１２回の内容を引用したかのような回答
•	[answer basis] mixed  申告 1 / 採用 1 / 外した 0
- 変更後の回答（要点）とトレースの `prompt=`：
•	記載にない旨を回答しつつ実施
•	[answer basis] general_knowledge  申告 0 / 採用 0 / 外した 0
- 違い（変わらなかった場合も、そのまま書く）：
たった１文のみで回答の変化を実感できた。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- 仮説（実装・発展）：上記の変更後も引用がない（又は少ない）回答に対して冗長な回答を多くしており、tokenの消費があることから、回答の再のスクリプトに引用がない場合も２行程度で簡明にこたえるよう加え、これを検証するため上記に加え計２０個の質問を実施し、品質（これまでの講義で作った〇×の資料を元に回答の品質のレベルを設定）、コスト（token）、レイテンシー（時間）を比較するtestを作成
- 結果（発展は、秒数かトークン数の前後も）：
　→　２０個の質問をAPIを通じて実施してしまうため、上限に引っ掛かり精度の検証までできず。
- 気づき・疑問：
　これまでローカルですべきところ、実際にAPIを動かし確認するフェーズをしっかりと切ることの大事さを改めて学んだ。

cd /workspaces/open-quri/apps/demo-api
QURI_TRACE=1 uv run uvicorn "src.main:create_app" --factory --host 127.0.0.1 --port 8001

cd /workspaces/open-quri/apps/demo-api
uv run python scripts/evaluate_quality.py

ai-engineering quality=4/5 (80%) elapsed=7.6s input_tokens=7232 output_tokens=517 total_tokens=7749
llm quality=2/5 (40%) elapsed=3.1s input_tokens=7146 output_tokens=415 total_tokens=7561
API制限または一時的な生成エラーを検出しました。60秒待って1度だけ再試行します。
token-context-window quality=4/5 (80%) elapsed=4.8s input_tokens=7337 output_tokens=463 total_tokens=7800
system-prompt quality=2/5 (40%) elapsed=3.0s input_tokens=6400 output_tokens=450 total_tokens=6850
temperature quality=4/5 (80%) elapsed=3.8s input_tokens=7070 output_tokens=323 total_tokens=7393
hallucination quality=4/5 (80%) elapsed=2.7s input_tokens=5876 output_tokens=362 total_tokens=6238
api quality=2/5 (40%) elapsed=3.3s input_tokens=7075 output_tokens=476 total_tokens=7551


