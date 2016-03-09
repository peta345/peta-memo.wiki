## mysqlのメモ
## なんかmy.cnfないんだけど？
仕方ないので、諦める。それかつくる。
#### 外部キーが邪魔で削除なりimportなりできないとき。
終わったら1に戻しておく   
 SET FOREIGN_KEY_CHECKS=0;   
 SET FOREIGN_KEY_CHECKS=1;
#### テーブル一覧のデータサイズ取得

select
    table_name,
    table_comment,
    table_rows,
    avg_row_length,  
    round((data_length + index_length)/1024/1024) as total_size_MB, -- 合計サイズ
    round(data_length/1024/1024) as data_size_MB, -- データサイズ
    round(index_length/1024/1024) as index_size_MB -- インデックスサイズ
from INFORMATION_SCHEMA.TABLES
where table_schema = 'siken'
order by total_size_MB desc, data_size_MB desc, index_size_MB desc, table_name
#### 外部キーの確認
 select  from information_schema.TABLE_CONSTRAINTS     where CONSTRAINT_TYPE = 'FOREIGN KEY';

#### 起動とか停止とか

mysql.server (re)start  
mysql.server stop  
・shutdown  
mysqladmin -u root -p shutdown


#### テーブルのカラムとかの確認
 show columns from table;

#### .sqlのインポート
 source /path/

#### userのログインetc  
 mysql -u jsman -p siken  
show tables;  
desc users;  
select  from table_name;  
drop table tables_name(s);  
・database一覧
show databases;  
・table内全削除
delete from siekn.city  
(sikenデータベースのcityテーブル)


#### csvのインポート
  load data infile "~/hoge/fuga.csv" into table city fields terminated by "," ignore 1 lines;

  - csvを上書きimport  
  load data local infile "~/booksample2.csv" replace into table indexs fields terminated by ",";


####  テーブル作成

 create table users (
 id int not null auto_increment primary key,
 name varchar(255),
 email varchar(255) unique,
 password char(32),
 score double,
 sex enum('male', 'female') default 'male',
 memo text,
 created datetime,
 key score (score)
 );  


##### Options
/num
-int
-double


//string
- char(固定長の文字列)
- varchar(可変長の文字列)
- text(どれだけ長くなるかg不明)


/data
-data
-datatime

それ以外
-enum

入力を必須にさせたい
- id int not null
デフォルト値を設定
- sex enum('male', 'female') default 'male'
自動連番
-id int not null aut_increment

索引
- 主キー(レコードを特定するid)
id int primary key
- キー
key score (score)
- ユニークキー
id int unique

insert into users (name, email, password, score, memo, created) values ('matu', 'hoge@gmail.com', 'misp', 500, '成績普通', '2016-02-16');

#### load localができないとき  
mysql --local-infile=1 -uroot -p
でログインしてload local ~~を実行

#### なんかcsvのインポートパスあってるのにできないんだけど？  

localとかもうごかないとき  
* csvファイルをホームディレクトリに移動してみる(cd ~)

#### なんかdatetime incorrect とかおこわれる。  
mysql > set sql_mode=NO_ENGINE_SUBSTITUTION;  
でロード

#### ユーザ一覧  
select Host, User, Password from mysql.user;

### カラムの追加
indexsテーブルのIDカラムのあとにtitleカラムのテキスト型を挿入  
alter table indexs add title text after ID;

### 文字列検索  
[詳しくここ](http://www.dbonline.jp/mysql/select/index7.html)
