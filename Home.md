## VSCodeでソースコード開いていく手順
- `/home/kusanagi/concrete/`を開く
![image](https://github.com/TanakaYuki0126/concrete-package-boilerplate/assets/86523364/3077286b-f58e-4e2f-9c67-ac014460aa14)
- フォルダ構成
    - `public`(ConcreteCMSの全体)
        - `concrete`(ConcreteCMSのデフォルト。ここはいじらない)
        - `packages`(ConcreteCMSで入れられるパッケージの集まり)
            - `v9_package_boilerplate`(マカルーさん作成のサンプルパッケージ。この中身をいじっていっている)
                - `controllers`(Controller用)
                    - `single_page`(シングルページのコントローラー,中身はURLのパスと同じ構造)
                        - `dashboard`(ダッシュボード(管理者画面)ページのコントローラー)
                        - `shindan`(田中が作成中の診断ページのコントローラー)
                - `install`(インストール時にシングルページなどの設定を読み込む用)
                    - `singlepages.xml`(シングルページのルーティング設定)
                - `single_pages`(シングルページのView)
                    - `dashboard`(管理者画面=ダッシュボードのView)
                    - `shindan`(田中が作成中の診断ページのView)
                - `src`(カスタムDBのDoctrineエンティティなど)
    - `vendor`(PHPの外部ライブラリ入れ。node_modules的なもの。このフォルダをVSCodeの範囲に入れておかないとVSCode上でエラーが色々でる)
## 開発時のこと
- MVCモデルに基づき、画面の見た目はView, Viewに変数を渡したりDBとやりとりしたり、Viewからのアクションを処理するロジックはControllerとして分ける。
- 最も基本的なCRUDのコードは、`dashboard/products`にあるので、まずはこちらをどのように実装しているか確認(http://54.168.156.155/dashboard/products/search)
    - ここで使われているDBの情報は、`src/Entity`に入っている。
- DBの作成は、テーブルの構造に対応するエンティティやリポジトリのphpファイルを作成し、packageのバージョンを上げてCMSからアップデートする。
## packageのアップデート(新しいページの追加、DBエンティティの追加。PHPファイルの編集のみであればバージョンアップは不要)
* `v9_package_boilerplate/controller.php`の$pkgVersionを上げる
* ConcreteCMSの管理画面→「Concreteを拡張」ページから
* 更新時に`upgrade()`関数が走る。
* DBのエンティティを`src/`配下に記載しておくと、upgrade時にテーブルが自動で作成される。
## シングルページを追加する手法
* `single_pages/`配下にviewのファイル/フォルダを記載
* `controllers/single_page`配下に、viewと同じディレクトリ構造でコントローラーのファイルを記載。(`namespace`の記載を忘れない)
* `install/singlepages.xml`に、追加したいページの情報を記載
* `controller.php`でパッケージのバージョンを上げて管理画面から再度インストール

# 詰まってるとこ
- 1対多のリレーションでアイテムを追加できない
- /dashboard/shindan を表示するとエラーが出る

## MySQLへリモートアクセスする
- Sequel Ace(リモート)
- ![image](https://github.com/TanakaYuki0126/concrete-package-boilerplate/assets/86523364/b6577bb1-f813-4eb4-99ed-8fc3ffc997c4)
### 備忘
- サーバー内のrootで入る`mysql -uroot -p concrete`
- ユーザーの追加
`create user 'ユーザー名'@'%' identified by 'パスワード';`
- 権限の付与
`grant all privileges on concrete.* to 'katsumaryujin'@'%';`
- シンボリックリンクの付与`ln -s [リンク先]　[リンク名称]`
- 既存のシンボリックリンクの向き変更`ln -nfs [リンク先] [リンク名称]`
- ssh-keygen -R ec2-54-168-156-155.ap-northeast-1.compute.amazonaws.com
 