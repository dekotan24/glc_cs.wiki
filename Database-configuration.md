<h3>MySQL</h3>

<p>MySQLのインストール（すでにインストールされている場合は不要）<br>
<code>sudo apt install mysql-server</code></p>

<p>インストールが終わったら、MySQLを起動<br>
<code>mysql</code></p>

<p>データベース作成<br>
<code>create database gl default character set utf8mb4 collate utf8mb4_general_ci;</code>
</p>

<p>ユーザ作成<br>
<code>create user 'gl'@'192.168.%' identified by 'password';</code></p>