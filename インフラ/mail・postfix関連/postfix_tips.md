## Postfix_tips

------

#### telnet からのメール送信

Posfix の通信テストを行う際には、telnet で port を直叩きすることでメール送信処理を走らせることができる

mail コマンドを使用しても、メール配送自体は可能であるものの、ローカルコマンド経由でキューにメールを配置するため、中継判定を通らない。
今回の案件のようにメール中継（リレー）を主として扱う場合は、telnet を使用して、サーバポートを直接叩いた方が実環境との差異がなくなる。

> [!NOTE]
>
> **Telnetとは**
>
> telnet とは外部のコンピューターにアクセスするためのコマンドのこと
>
> ```bash
> # 例
> $ telnet 接続先IPアドレスまたはDNSアドレス:ポート番号
> ```
>
> 参考：https://eng-entrance.com/linux-command-telnet
>
> #### 余談
>
> Macではデフォルトで `telnet`がインストールされていないので、以下のコマンドを使用することで代用が可能
>
> ```bash
> curl -v telnet://接続先IPアドレスまたはDNSアドレス:ポート番号
> ```

#### メール送信ログ

```bash
[root@example-example-smtp ~]# telnet localhost 25
Trying ::1...
telnet: connect to address ::1: Connection refused
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
220 example-example-smtp.localdomain ESMTP Postfix

# 挨拶, test.local からきました
EHLO test.local
250-example-example-smtp.localdomain
250-PIPELINING
250-SIZE 10240000
250-ETRN
250-STARTTLS
250-ENHANCEDSTATUSCODES
250-8BITMIME
250-DSN
250-SMTPUTF8
250 CHUNKING

# 差出人設定
MAIL FROM:example@example-sys.jp
250 2.1.0 Ok　　

# 宛先設定
RCPT TO:example@example-sys.jp
250 2.1.5 Ok　#ここで中継可否判定（今回は 200番台なのでも正常）

# 中身の設定
DATA
354 End data with <CR><LF>.<CR><LF>

-----　メールヘッダー　-------
From: example@example-sys.jp
To: example@example-sys.jp
Subject: relay test 3
---------------------------

------　   本文　   --------
test from example-example-smtp
. ＃終了の合図
---------------------------

250 2.0.0 Ok: queued as 7CCFF6F6CB 　#預かりました＋追跡番号

> QUIT #終了コマンド
```

#### メールキュー関連

```bash
# キューの件数を知りたい
postqueue -p | tail -1

#　メール通知の中身を確認
postcat -q <キューID>

# 再送待ちのメールを今すぐ再送
postqueue -f

# 特定の一通を削除
postsuper -d <キューID>

# 再送待ちを全削除
postsuper -d ALL deferred

#キュー全体を削除（配送前のものも削除される）
postsuper -d ALL
```
