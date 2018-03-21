# Manual

## Overview

Please note that this version of Shared Panell needs facebook graph API account
and Twitter API account if you want to import post from Facebook and Twitter.

In this Plugin, you can do:

* Get texts and pictures posted to facebook groups (only public group is avaliable)
* Get texts and pictures posted with hashtag (e.g. #japan) on Twitter (only public account is avaliable)
* Get Email (texts and pictures) sent to the designated Email-Address with designated subjects.
* Get Note on Evernote sent to  the designated Email-Address with designated subjects.

Input texts and pictures to Moodle directly without logging in Moodle.

## Install
1. Clone source code from git.

```
$ git clone https://github.com/chikako0219/sharedpanel.git /path/to/moodle/mod/sharedpanel
```

2. Access to Moodle via admin.

or, run upgrade.php

```
$ php /path/to/moodle/admin/cli/upgrade.php
```

## Setting (Japanese)
SNS・メールからカードをインポートする場合、下記の設定を行ってください。

* [[Twitter]]
* [[Facebook]]
* [[Mail]]