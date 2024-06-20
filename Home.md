# packageの更新
* `controller.php`の$pkgVersionを上げて管理画面→Concreteを拡張　よりアップデート可能
* 更新時に`upgrade()`が走る。
* DBのエンティティを記載しておくと、upgrade時にテーブルが自動で作成される。
