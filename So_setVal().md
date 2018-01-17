# So_setVal() 関数  
So_setVal() 関数は指定されたidを持つ要素のvalue属性の値を指定されたものに変更します
## 引数
So_setVal(id,string)  

id:value属性を変更したい要素のid  
string:適用するvalue属性の値
## 用法  
    <script>
    So_setVal("st","Hello World!!");//id="st"を持つ要素のvalue属性を変更
    </script>
    <input type="text" id="st" value="Nothing!">

## 使用可能なバージョン
Ver.0.1 beta 以降