# chromeの拡張機能のメモ  
## chromeの拡張には三種類あります。  
- Browser action (ブラウザ右上のアイコンのやつ)
- Page actions (検索バーのに右寄せされているアイコン)
- Override Pages (chrome内部のページを編集できる。newtabなど)

## なにをつ買うかを記述するmaifest.jsonを書く  
```
{  
  "name" : "appname",  
  "verison": "appverison",  
  "maifest_version": 2,
  "description" : "app descriptrion"  
}
```
これが最低限。これにいろいろ追加していきます。  
例えばbrowser actionを作りたいとするとこれを追記します。
```
"browser_action" : {
  "default_popup" : "fuga.html"
}
```
もちろんjson形式だから"app description", を忘れない。  
これをchromeに取り込むと右上のアイコンが表示されるので、クリックすするとfuga.htmlがポップアップとして表示されます。

また、以下を追記すると、
```
"background": {
  "scripts": ["check.js"],
  "persistent": false
},
```
check.jsはpopupをクリックしたときしか実行されない。たぶん。

```
"content_scripts": [{
		"matches" : ["<all_urls>"],
		"js" : ["js/jquery.js", "content.js"]
	}]
```
こいつはすべてのurlにたいして、domが読みこれまれた時点でcontent.jsが実行される。
