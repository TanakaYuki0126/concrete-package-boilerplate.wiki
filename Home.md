# packageの更新
* `controller.php`の$pkgVersionを上げて管理画面→Concreteを拡張　よりアップデート可能
* 更新時に`upgrade()`が走る。
* DBのエンティティを`src/`配下に記載しておくと、upgrade時にテーブルが自動で作成される。
# シングルページを追加する手法
* `single_pages/`配下にviewのファイル/フォルダを記載
* `controllers/single_page`配下に、viewと同じディレクトリ構造でコントローラーのファイルを記載。(`namespace`の記載を忘れない)
* `install/singlepages.xml`に、追加したいページの情報を記載
* `controller.php`でパッケージのバージョンを上げて管理画面から再度インストール

# 詰まってるとこ
- 1対多のリレーションでアイテムを追加できない
- /dashboard/shindan を表示するとエラーが出る