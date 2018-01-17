# So_sub() 関数  
So_sub() 関数はdocument.(name).submit()と同じ働きをする関数です。  
## 引数
So_sub(name)  

name:submitしたいformのname属性の値
## 用法  
    <script>
    So_sub("send");//フォームをSubmitする
    </script>
    <form name="send" action="http://example.com/test.php" method="get">
    名前:<input type="text" name="uname">
    </form>

## 使用可能なバージョン
Ver.0.1 beta 以降