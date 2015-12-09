
GIT
ーーーーーーーーーーーーーーーーー
＃課題
・運用ルールの策定
・操作手順（マシンOS環境によりクライアントソフト側の操作は異なるが概念は同じ）

・プライベートレポジトリ（一般ユーザーは閲覧不可能）のアカウント作成必要か？
・Github Pagesの利用時、マルチドメイン設定方法は？
・Github Pagesの利用時、ベーシック認証などのパスワードのかけ方は？

・別件：IWサイトの更新部分作成とは？

ーーーーーーーーーーーーーーーーー
＃クライアントソフト

＃＃SourceTree（オススメ）
https://www.sourcetreeapp.com/
(mac 10.7〜 / win 7〜)

＃＃＃使い方
http://d.hatena.ne.jp/yk5656/20140519/1402207871


＃＃GitHub Desktop（オススメしない）
https://desktop.github.com/
(mac 10.9〜 / win 7〜)

＃＃＃使い方
http://qiita.com/yukiyan/items/2ea3dc5813fdba5d9cd2


ーーーーーーーーーーーーーーーーー
＃概念（初級）クライアントGUIソフトの紹介
http://wp-d.org/2013/02/04/2392/

(macのターミナル)
http://liginc.co.jp/web/html-css/html/96453



ーーーーーーーーーーーーーーーーー
＃基本動作

１新規の場合：レポジトリ作成
　既存の場合：fork？？

2.cloneする

3.編集、コミット、push / Sync

ーーーーーーーーーーーーーーーーー
武市のアカウントでテスト
ー（検証済み）ファイル編集
ー（検証済み）差分確認・コミット
ー　ブランチきる（メリット：複数ユーザーで開発時、メインレポジトリを各自がcloneして別軸開発し、Pull Requestすることで、元軸（メインレポジトリ）にマージが可能。のはず。）

IWの共通アカウントでテスト
ー　DOCS　適当なの入れる
ー（検証済み）サイト表示バージョン
ー　複数人で開発する想定で、武市のアカウントと連携する（organizationでやる必要ある？　もしくは武市からforkするだけ？）

ーーーーーーーーーーーーーーーーー
＃サイトとして表示したい（Github Pages）

＃＃メリット
・レポジトリごとにファイルを設置し、サイト構築できるため、マルチ・サブドメイン対応が可能

※「Repository name」は、アカウントの名前＋.github.ioと入力します。アカウント名が「akuzyunkan」なら「akuzyunkan.github.io」と入力
※ 初回だと、push(publish)してから反映される（実際にアクセスできるようになる）まで10分くらいの時間がかかる。
※ GitHubに登録したメールアドレスの認証（verify）をしていないと、アクセスできない。（404エラーになる）
※ 動的ページは表示できない

http://blogger.weblix.net/2014/01/github-pages-create-web-site.html
http://www.s-arcana.co.jp/tech/2014/05/github-pages.html
http://www.ne.jp/asahi/hishidama/home/tech/git/gh-pages.html


＃＃独自ドメイン設定？？
http://javascripter.hatenablog.com/entry/2014/07/23/%E8%A4%87%E6%95%B0%E3%81%AE%E7%8B%AC%E8%87%AA%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%82%92Github_Pages%E3%81%A7%E9%81%8B%E7%94%A8%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95%26_tokyo%E3%83%89%E3%83%A1

