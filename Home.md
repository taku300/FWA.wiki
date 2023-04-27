# 福岡県ウエイトリフティング協会ボームページ作成
## 目的
福岡県ウエイトリフティング協会が情報発信を一元管理できるようにし、多くの人に競技の楽しさ、魅力を伝えること。

<br><br><br>

## 概要

### 福岡県ウエイトリフティング協会の情報発信兼試合運用システムの開発
現在、福岡県ウエイトリフティング協会はホームページを持っていないため、情報発信の中心として本WEBサイトを構築することを決定した。
さらに、試合の進捗情報や選手の情報を本WEBサイトの「お知らせ詳細画面」に集めることにより、今まで紙で行っていた運用を全てこのWEBサイトで行えるようにする。

## 実装機能
- 未ログインユーザー
  - トップ画面を閲覧することができる。
    - 最新のお知らせを閲覧することができる。
    - お知らせ速報を閲覧することができる。
    - 注目選手を閲覧することができる。
    - 動画配信事業のYouTubeをiframeで閲覧することができる。
  - 協会概要を閲覧することができる。
  - 年間計画を閲覧することができる。
  - 選手一覧画面を閲覧することができる。
  - お知らせ一覧画面を閲覧することができる。(ページネーション機能つき)
  - 要項・結果画面を閲覧することができる。
    - 年度ごとに検索をすることができる。
    - 要項をダウンロードすることができる。
    - 試合結果をダウンロードすることができる。
  - お問い合わせ画面を閲覧することができる。
    - お問い合わせ内容をメールで送信することができる。
- ログインユーザー
  - お知らせを投稿、閲覧、編集、削除することができる。(カテゴリー、お知らせ日、タイトル、注意書き、お知らせ詳細、iframeURL、速報、資料、リンク)
    - 資料・リンクは複数登録することができる。
    - 速報に登録することでトップ画面・お知らせ画面で速報として表示される。
  - 選手情報を投稿、閲覧、編集、削除することができる。(開催日、大会名、開催地、要項、結果)
  - トップ画面の表示を変更することができる。
    - トップの写真４枚を更新することができる。
    - トップで紹介する選手を選手紹介画面で紹介されている選手の中から選択することができる。
- バッチ機能
  - 年度はじめに情報を更新する旨をメールで送信するリマインダーバッチ
- メール機能
  - お問い合わせの内容を管理者に送信する。

<br><br><br>

## 運用方針
>[githubでの運用について](https://github.com/taku300/FWA/issues/22)  
>[gitの運用について](https://github.com/taku300/FWA/issues/77)  
>[Services, Libs, Consts使用方法](https://github.com/taku300/FWA/issues/35)  
>[ログ設計](https://github.com/taku300/FWA/issues/71)  
>[コメントのルール](https://github.com/taku300/FWA/issues/76)  

<br><br><br>

## figumaURL
[福岡県ウエイトリフティング協会ホームページ作成](https://www.figma.com/file/DYxDg7lulOqgktX9IOj0Nn/Untitled?node-id=114%3A278&t=okfzA1V31IZz7Zcg-1)


## ER図
<img width="675" alt="image" src="https://user-images.githubusercontent.com/81466754/230762393-2a6495b8-1458-4156-bc8f-7b7e23588fdc.png">

[テーブル定義](https://github.com/taku300/fippo_map/pull/7)

## サイトURL
[福岡県ウエイトリフティング協会公式ホームページ](https://fukuoka-weight.com/)

## お問い合わせ
メールアドレス: fukuda.takuma695@mail.kyutech.jp

[Twitter](https://twitter.com/takuma1996300)

[Instagram](https://www.instagram.com/taku300/)

[Facebook](https://www.facebook.com/profile.php?id=100009593224786)

## 参考資料
>[共有ファイルに方針を記述しているのでそちらを参照](https://drive.google.com/drive/folders/1oYy2zqIPirTr8_3VqxG-enA0WLev1wtr)

<br><br><br>
