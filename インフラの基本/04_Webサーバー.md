# 04 Web サーバー（Apache）

## VirtualHost とは、なぜ要るか

- 1 台のサーバで、いくつものサイト（例：`a.example.jp` と `b.example.jp`）を動かしたいことがある。サイトごとにサーバを用意すると、費用も手間も増える。
- VirtualHost は、**1 台の Apache の中で、サイトごとの設定を分けて持つ**仕組み。どのフォルダを見せるか、どの証明書を使うか、ログをどこに書くかを、サイトごとに決められる。

## VirtualHost は「IP アドレスとポート」ごとに決まる

- Apache は、受けた接続の **IP アドレスとポート番号の組み合わせ** ごとに、どの VirtualHost で答えるかを決める。
  - `192.0.2.10:443`：この IP アドレスの 443 番で受けた接続
  - `*:443`：どの IP アドレスでも、443 番で受けた接続
- 同じ組み合わせに VirtualHost が複数あるときは、`ServerName` で分ける。どれにも合わないときは、最初に読んだ VirtualHost（既定）が答える。

## 何も見せない「既定の VirtualHost」を置く理由

- どのサイトの名前にも合わない接続（IP アドレスを直接打った、知らない名前で来た、など）は、既定の VirtualHost が受ける。
- 何もしないと、最初に読まれたサイトが既定になり、**関係のない接続にそのサイトが見えてしまう**。また、サイトの並び順が変わると、既定のサイトが変わってしまう。
- そこで、何も見せない（403 を返す）VirtualHost を一番先に読ませ、既定にしておく。どのサイトにも合わない接続は、ここで止まる。

## 今の並びを見る：apache2ctl -S

**なぜ見るか**：設定ファイルを読んだだけでは、どの接続にどの VirtualHost が答えるのか分かりにくい。Apache 自身に、実際の並びを出してもらう。

```
apache2ctl -S
```

表示は 2 つの形がある。

- 組み合わせに VirtualHost が 1 つだけ：
  `192.0.2.10:443   default.invalid (/etc/apache2/sites-enabled/000-default.conf:18)`
- 組み合わせに VirtualHost が複数：
  `*:443 is a NameVirtualHost` の下に `default server …`（既定）と `port 443 namevhost …`（それぞれ）が並ぶ。

`default server` の文字は、複数あるときにしか出ない。確かめるときは両方の形を見る。

## VirtualHost を IP アドレスで書く理由

- VirtualHost にドメイン名を書くと、Apache は起動するときに名前解決（DNS）をする。
- 起動の時に名前解決が間に合わないと、その VirtualHost は読まれずに無視される（`AH00547 Could not resolve host name`）。Apache は動いたままなので、気づきにくい。
  - 例：OS の自動更新で、名前解決の仕組みと Apache が同時に再起動されると、名前解決が戻る前に Apache が起動してしまうことがある。サイトが見えなくなり、手で再起動するまで戻らない。
- IP アドレスで書けば、名前解決が要らない。
- 参考：Apache 公式「DNS と Apache にまつわる注意事項」 https://httpd.apache.org/docs/2.4/ja/dns-caveats.html

## 設定を変えたら

```
apache2ctl configtest   # 書き方の誤りがないか
```

**なぜ先に確かめるか**：書き方を誤ったまま Apache を再起動すると、起動に失敗して、**そのサーバのサイトが全部止まる**。再起動の前に確かめれば、止めずに済む。
