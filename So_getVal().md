# So_getVal() 関数  
So_getVal() 関数は引数に指定されたidを持つ要素のvalue属性を取得します。
## 引数
So_getVal(id)  

id:value属性の値を取得したい要素のid
## 用法  
    <script>
    var val = So_getVal("st");
    alert(val);//Hello World がアラートされる
    </script>
    <input type="text" value="Hello World" id="st">

## 使用可能なバージョン
Ver.0.1 beta 以降