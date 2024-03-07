<h2>MySQL</h2>

<p>導入手順動画</p>
<iframe width="560" height="315" src="https://www.youtube.com/embed/Os4NYFwLiVI?si=DHRAep5pq_iKO0lp" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" allowfullscreen></iframe>
<br><br>
<p><b>MySQLのインストール（すでにインストールされている場合は不要）</b><br>
<code>sudo apt install mysql-server</code>
</p>
<br>
<br>
<p><b>MySQLを起動</b><br>
<code>sudo mysql</code>
</p>
<br>
<br>
<p><b>データベース作成</b><br>
<code>create database gl default character set utf8mb4 collate utf8mb4_general_ci;</code><br><br>
<code>gl</code>は、データベース名
</p>
<br>
<br>
<p><b>ユーザ作成</b><br>
<code>create user 'gl'@'192.168.%' identified by 'password';</code><br><br>
<code>'gl'</code>は、ユーザ名<br>
<code>'192.168.%'</code>は、192.168.*ネットワークからの接続を許可<br>
<code>'password'</code>は、パスワード
</p>
<br>
<br>
<p><b>アクセス権限付与</b><br>
<code>GRANT ALL PRIVILEGES ON gl.* TO 'gl'@'192.168.%';</code>
</p>