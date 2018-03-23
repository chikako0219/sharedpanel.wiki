# 1. Facebook アプリの追加

[Facebook for developers](https://developers.facebook.com/apps/) へアクセスし、「＋新しいアプリを追加」ボタンをクリックします。

<img width="821.25" alt="2018-02-01_0823_001.png (57.2 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/11/4181/2cbf4238-9b90-4109-a9f2-1819be422c20.png">

「新しいアプリIDを作成」画面が表示されましたら、次の通りに入力します。

|入力項目|入力値||
| --- | --- | --- |
|表示名| (任意) | 何を入れても構いません |
| 連絡先メールアドレス | お問い合わせ用として使用しているメールアドレスを入力 |  |

<img width="794.25" alt="2018-02-01_0825.png (62.6 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/11/4181/a562dbf2-e24a-4e31-867d-109efb26b92b.png">

入力後は「アプリIDを作成してください」ボタンをクリックします。クリック後に「アプリダッシュボード」画面に遷移されます。「アプリダッシュボード」へ遷移後、**まず画面上部にあります「アプリID」を控えて下さい。**

<img width="1242" alt="2018-02-01_0832.png (110.6 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/11/4181/f2b774da-38e5-4779-a90e-f1b308ef9c2b.png">

次に、画面左側にあります「設定」メニューをクリックし、「ベーシック」をクリックしてください。

<img width="947.25" alt="2018-02-01_0836.png (55.7 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/11/4181/3ba111e5-cba3-4fdc-a2f4-b75c2d6fa59f.png">

このページに記載されている、「アプリID」と「app secret」(「表示」ボタンをクリックすると表示されます)をメモして下さい。

最後に「アプリドメイン」に、Moodleのドメイン(例 : example.com)を入力してください。

## ログイン認証の追加

次に、ログイン認証の設定を追加します。「プロダクト」をクリックします。

<img width="188.25" alt="2018-03-21_2300.png (9.5 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/03/21/4181/9d399e9a-482a-488a-b8ef-56d04fffcb70.png">

次に、「Facebookログイン」の「設定」をクリックしてください。

<img width="951" alt="2018-03-21_2303.png (70.8 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/03/21/4181/bfe93ff0-23f8-42fb-9d61-fe33e922e7e0.png">

「ウェブ」をクリックしてください。

<img width="917.25" alt="2018-03-21_2304.png (50.8 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/03/21/4181/ba743c9f-db23-4170-a406-947528ef31aa.png">

画面左の「設定」をクリックし、クライアントOAuthの設定を行います。

<img width="897.75" alt="2018-03-21_2306.png (81.5 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/03/21/4181/808ccf20-bb22-4a0b-93d3-80668994cdfc.png">

|設定項目|設定値|例|
| --- | --- | --- |
| Valid OAuth Redirect URIs | MoodleのURL + /mod/sharedpanel/facebook_login.php | https://example.com/mod/sharedpanel/facebook_login.php |

# 2. Shared Panel(Moodle)の全体設定

Shared Panelの設定には2種類あり、「Moodle全体設定」と「活動個別設定」があります。
Facebookアプリケーション設定やTwitterのトークン情報などは複数のShared Panelで共通して使用できるため、「Moodle全体設定」にあります。

まず、「サイト管理」-> 「プラグイン」へ設定画面を移動させます。

<img width="1439.25" alt="2018-02-03_1504.png (77.6 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/03/4181/9ba591ca-ac2f-4e68-980b-eeda2b340693.png">

次に、「活動モジュール」の「SharedPanel」をクリックして下さい。

<img width="767.25" alt="2018-02-03_1511.png (36.7 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/03/4181/21acdfe9-3c6b-4748-8ba6-a75deec32c35.png">

設定画面が次の通り表示されます。

<img width="648" alt="2018-02-03_1512.png (52.0 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/03/4181/2b6717ee-a77e-40c6-b333-e42b06e7c168.png">

設定項目は下記の通りです。

|設定項目| 設定値 |
| --- | --- |
| Facebook app ID | アプリID |
| Facebook secret | app secret |
| Facebook redirect URL | 入力不要です(将来的にこの項目は削除されます) |
| Facebook token | 入力不要です((将来的にこの項目は削除されます)) |

# 3. Facebook グループを作成
インポート対象とするFacebookグループを作成します。既に作成したグループを使用する場合、この手順はスキップしてください。

<img width="157.5" alt="2018-02-11_1658.png (32.6 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/11/4181/bcc0056b-e93e-47e3-bcf5-2c23149ffb48.png">

グループ名などを入力してください。
※注意 `プライバシー設定を選択`で`非公開グループ`を選択すると、SharedPanelから正常にインポート出来なくなります。`公開`にするようお願いします。

<img width="411.75" alt="2018-02-11_1700.png (81.1 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/11/4181/efb6a080-8dc5-4145-808a-e73736c2d15a.png">

# 4. FacebookグループIDをShared Panelに設定

作成したSharedPanelの設定画面に、FacebookグループIDを設定します。FacebookグループIDは、FacebookグループページのURLから確認します。
FacebookグループIDは、グループページのURL最後の数字です。
(https://www.facebook.com/groups/(FacebookグループID)/)

## 例
FacebookグループのURLが下記のような場合、FacebookグループIDは、URLの末尾`2023365117881567`となります。

```
https://www.facebook.com/groups/2023365117881567/
```

<img width="657" alt="2018-02-11_1703.png (16.8 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/11/4181/bc5f6bc2-2de6-47fd-92be-2dc432b8437c.png">

次に、コースに作成したShared Panelの設定画面を開き、FacebookグループIDを入力します。

<img width="443.25" alt="2018-02-11_1706.png (4.8 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/02/11/4181/a9495049-7243-43d9-b446-98f583541965.png">

グループIDを設定すると、Facebookインポート機能を利用することが出来ます。

# 5. ユーザーアクセストークンを設定

グループ管理者のFacebookでログインし、もう一度Shared Panel設定画面を開き、「ユーザーアクセストークンを取得する」をクリックしてください。

<img width="919.5" alt="2018-03-21_2010.png (26.9 kB)" src="https://img.esa.io/uploads/production/attachments/8158/2018/03/21/4181/fb466953-2420-442e-b2c9-b71f42d420ab.png">

## 注意 ユーザーアクセストークンの有効期限

Facebook Graph APIの仕様により、ユーザーアクセストークンは有効期限が60日となっています。
このため、認証後60日を経過するとインポートが出来なくなります。
再度「ユーザーアクセストークンを取得する」を行うことで、新しいユーザーアクセストークンを取得して更新することが出来ますので、60日を経過する前に再取得をお願いします。