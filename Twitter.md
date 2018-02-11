# 1. Twitterアプリケーション作成

[Twitter Application Management](https://apps.twitter.com/)へアクセスし、アプリケーションを作成します。
まず「Create New App」をクリックします。

<img width="765" alt="2018-02-03_1602.png (36.2 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/03/4181/1b253480-2695-467f-9782-687640b80877.png">

アプリケーション作成画面が表示されたら、次の通り入力します。

|入力項目| 入力値 |
| --- | --- |
| Name | アプリケーション名(なんでもOK) |
| Description | アプリケーションの説明(なんでもOK) |
| Website | MoodleのURL |
| Callback URL | 入力しない |
| Developers Agreement  | チェックを入れる |

<img width="870.75" alt="2018-02-03_1611.png (85.7 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/03/4181/81a472e2-19e8-483f-9138-00eb3dbd739d.png">

「Create your Twitter application」をクリックすると、Twitterアプリケーションが作成されます。

<img width="702" alt="2018-02-03_1624.png (69.6 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/03/4181/3f9f5f47-fb19-41d1-8c15-e2baf6c0a3ef.png">

Application  Managementの`Keys and Access Tokens`タブの画面に表示されている、次の情報をメモして下さい。

|設定項目|
| --- | 
| Consumer Key(API Key) | 
| Consumer Secret (API Secret) | 

次に、画面下にある`Create my access token`ボタンをクリックし、アクセストークンを生成します。

<img width="819" alt="2018-02-05_0838_001.png (37.8 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/05/4181/29b280ee-972b-427f-8014-365b9b03c3a2.png">

アクセストークンが生成されると、次のような画面になります。
ここで、次の項目をメモして下さい。

|設定項目|
| --- | 
| Access Token | 
| Access Token Secret | 

<img width="693" alt="2018-02-05_0841.png (17.1 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/05/4181/40558068-81b8-42f4-9285-c3efdd7f60f7.png">

# 2. Shared Panel(Moodle)の全体設定

Shared Panelの設定には2種類あり、「Moodle全体設定」と「活動個別設定」があります。
Facebookアプリケーション設定やTwitterのトークン情報などは複数のShared Panelで共通して使用できるため、「Moodle全体設定」にあります。

まず、「サイト管理」-> 「プラグイン」へ設定画面を移動させます。

<img width="1439.25" alt="2018-02-03_1504.png (77.6 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/03/4181/9ba591ca-ac2f-4e68-980b-eeda2b340693.png">

次に、「活動モジュール」の「SharedPanel」をクリックして下さい。

<img width="767.25" alt="2018-02-03_1511.png (36.7 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/03/4181/21acdfe9-3c6b-4748-8ba6-a75deec32c35.png">

設定画面が次の通り表示されます。

<img width="648" alt="2018-02-03_1512.png (52.0 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/03/4181/2b6717ee-a77e-40c6-b333-e42b06e7c168.png">

<img width="623.25" alt="2018-02-05_0838.png (27.3 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/05/4181/05bc35a6-c150-45c8-b913-fa073d36282b.png">

設定項目は下記の通りです。

|設定項目| 設定値 |
| --- | --- |
| Twitter consumerKey | Consumer Key(API Key)  |
| Twitter consumerSecret | Consumer Secret (API Secret) |
| Twitter accessToken | Access Token |
| Twitter accessTokenSecret| Access Token Secret |

`変更を保存する`をクリックして、設定は完了です。

# 3. インポート用ハッシュタグを設定する。

コース内に設置したSharedPanelの設定画面へ移動し、インポート対象となるハッシュタグを設定します。
なお、入力するハッシュタグに`#`は入力不要です。
(例：`#教育工学`をインポート対象とする場合、`教育工学`と入力してください)

<img width="461.25" alt="2018-02-11_1652.png (11.1 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/11/4181/acd21908-a4e4-455e-a6da-711f76b9c5ae.png">
