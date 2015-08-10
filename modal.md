# bootstrapのmodalでこけたのでメモ
>bootstrapのmodalでボタンを押したら表示というやつを作ってたのですが
sampleだと押したときにmodal以外は薄暗くフェードし、modal自体は強調されますよね！ところがぼくが作ってみたところ、modal自体も黒にフェードしてしまったのです。そこでいろいろ調べたところ、ぼくの場合はおそらくjsファイルがうまい具合に読み込んでくれない事が原因でした。サーバーも複数回再起動したのですがやっぱり読み込んでくれず、公式のCDNで解決しました。

`<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.5/js/bootstrap.min.js"></script>`

ほかにもネットの海を放浪していたらバグだとかnavクラスが原因だとかjqueryで解決できるとか出てきたのでリンクも貼っておきます。

http://stackoverflow.com/questions/13367334/twitter-bootstrap-why-is-my-modal-as-faded-as-the-background?rq=1

http://stackoverflow.com/questions/15874225/twitter-bootstrap-modal-fade-black