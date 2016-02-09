# slackまとめ
*このページではslackとPython間での制御をメモします*

### インフラ
Python 2.7系
-slacker
### Slackのアクセストークン登録
https://api.slack.com/web  
ここのAuthenticationでcreatetokenを選択し、発行します。  
するとtokenIDが作られるのでそれを控えておきます.  

curl -XPOST "https://slack.com/api/auth.test?token=[TOKENID]&pretty=1"  
を実行し、正常に発行されたか確認しましょう.  
'ok'が返されれば正常です.  

(RasPiの)Python -> sudo pip install slacker  
でモジュールをインストールします.  
- メッセージを送るコード  
    from slacker import Slacker
    token = "your token id"  
    slacker = Slacker(token)  
    channel = "#random"  
    message = "poko"  
    slacker.chat.post_message(channel, message)  

- 画像をアップするコード  
    from slacker import Slacker  
    token = "your token id"  
    slacker = Slacker(token)  
    #このハッシュから投稿したいchannelのidを探す  
    slacker.channels.list().body  
    result = slacker.files.upload('fuga.jpg', channels=['your channel id'])

以上
