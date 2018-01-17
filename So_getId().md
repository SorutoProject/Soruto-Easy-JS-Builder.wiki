# So_getId() 関数  
So_getId() 関数はdocument.getElementById()と同じ働きをする関数です。  
## 引数
So_getId(id)  

id:取得したい要素のid
## 用法  
    <script>
    var d = So_getId("st").value;//idがstの要素のvalue属性を取得
    alert(d);//Hello をアラート
    </script>
    <input type="text" value="Hello">
### 作業効率を上げるための情報  
**用法** で挙げたような、特定のidを持つ要素のvalue属性を取得する場合は、  
[So_getVal()](So_getVal())関数を利用することを推奨します。

## 使用可能なバージョン
Ver.0.1 beta 以降