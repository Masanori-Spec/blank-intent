# BlankIntent | 「空にする」と「そのまま」の取り違えを直す

[配布ZIPをダウンロード](./BlankIntent-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


1ページの作業例（配布ZIP内: `examples/proof.ja.pdf`） · 日本語の診断票（配布ZIP内: `examples/review.ja.html`） · English（配布ZIP内: `README.en.md`）

商品台帳の更新CSVを書き出し直したら、空のセル4か所から引用符が消えました。この更新方式では、引用符付きの空文字は「値を消す」、引用符なしの空欄は「以前の値を残す」です。**修正が必要なのは、何を保証したいかによって1・2・3か所と変わります。**

- **今の台帳の最終値だけ：1か所。** AのR1かR2を直す。どちらもAを空にする指示なので、最後には同じ結果になります
- **どの初期値でも最終値が同じ：2か所。** Aのどちらかと、BのR3。Bは今は空欄ですが、次にこの更新を使うときも空欄とは限りません
- **どの初期値でも全行の適用直後が同じ：3か所。** R1・R3・R4。CのR4はR5で上書きされるので、最終値だけ見ていると違いが分かりません

これは同じ台帳を再現するための修正です。元のCSVそのものを復元したい場合は、変更された全トークンを原本で確認してください。

## 使う

Python 3.10以降、追加ライブラリ不要。台帳の値はJSONで明示し、原本CSVと再出力CSVの両方を用意します。出力ファイルは入力と別の名前にしてください。

~~~sh
python blankintent.py examples/intended.csv examples/rewritten.csv examples/catalog.json --format ja > my-review.html
python blankintent.py examples/intended.csv examples/rewritten.csv examples/catalog.json --emit portable-final > corrected.csv
~~~

HTMLはブラウザーで直接開けます。--format を省くとJSONに、修正数・最適案数・全案で必須のステップ・少なくとも一案に現れるステップ・採用例を出します。最適案が複数なら、同数でより早い行を含む案を選びます。CSVを出すときも、選んだ空トークン以外は再出力CSVのバイトを維持します。

サンプル原本（配布ZIP内: `examples/intended.csv`）の列は step,item,field,value。1行につき1項目だけを順に更新し、stepは一意、itemとfieldは台帳に存在するものに限ります。文字の書き換え・行順の変更・行の追加削除は自動調整せず停止します。CSV一般がこの意味を持つわけではありません。利用先に「NULLなら変更しない」という取り決めがない場合は、この判断を当てはめないでください。原本がない入力から意図を推測する機能はありません。通信・データベースへの書き込みはせず、合成例のみを同梱しています。

方式・一次資料比較・検証と制限（配布ZIP内: `docs/evidence.md`） · [MIT](LICENSE)
