# so.modal系関数について
so.modal系の関数を利用するには、モーダルを表示するHTML内のbodyタグ内に

`<div id="so-modal"></div>`

を書く必要があります。<br>このコードがないと**動作しません**  
このコードがない場合、**FireFoxでは**以下の例外が発生します。

* soruto_ejb.js 使用時
> modiv is null

* soruto_ejb-min.js 使用時
> o is null

なお、上記のコードを書く場所は、bodyタグ内ならどこでもいいです。