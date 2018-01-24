まず、このライブラリを使用するにはLINE Objectを作成する必要があります。

以下にLINE Objectの作り方を示します

QRCodeログインをするとき

`LINE()`

証明書ログインをするとき

`LINE(certificate="証明書のパス")`


Tokenログインをするとき

`LINE(idOrAuthToken="token")`





このあとにLINE Objectを変数の中に突っ込んでしまいましょう

`client = LINE()`


QRCodeログインの場合は毎回ログインするのは面倒なのでauthtokenをとってしまいましょう

`print(client.authtoken)`

こうするとauthtokenを取得することができます