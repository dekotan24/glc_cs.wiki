<h3>MySQL</h3>

<p>MySQLのインストール（すでにインストールされている場合は不要）<br>
<code>sudo apt install mysql-server</code>
</p>
<br>
<br>
<p>インストールが終わったら、MySQLを起動<br>
<code>sudo mysql</code>
</p>
<br>
<br>
<p>データベース作成<br>
<code>create database gl default character set utf8mb4 collate utf8mb4_general_ci;</code><br><br>
<code>gl</code>は、データベース名
</p>
<br>
<br>
<p>ユーザ作成<br>
<code>create user 'gl'@'192.168.%' identified by 'password';</code><br><br>
<code>'gl'</code>は、ユーザ名<br>
<code>'192.168.%'</code>は、192.168.*ネットワークからの接続を許可<br>
<code>'password'</code>は、パスワード
</p>
<br>
<br>
<p>アクセス権限付与<br>
<code>GRANT ALL PRIVILEGES ON gl.* TO 'gl'@'192.168.%';</code>
</p>