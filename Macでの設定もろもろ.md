### installとrunはできて、レイヤは追加されるけど地図が表示されない場合
zlibの問題かもしれません。homebrewで以下を実行してから、QGISでmapproxy plugin を再インストールしてください。
```
$ brew tap homebrew/dupes 
$ brew install zlib 
$ brew link --force zlib 
```

### macで標高タイル、ベクトルタイル、おっぱい山検出、ズームレベル拡張を利用するとき
以下の設定をしてください。

※ユーザー名は置換してください。

1. homebrewでpython,numpy,scipy,opencv,mapnikをインストールします。
2. `/Users/mizutani/.qgis2/python/plugins/mapproxy_plugin/bin`のinstall.shで`/usr/local/bin/python virturlenv.py mypython`のコメントアウトを外して、`python virturlenv.py mypython`をコメントアウトします。
3. `/Users/mizutani/.qgis2/python/plugins/mapproxy_plugin/bin`のrun.shのリンクを設定します。（コメントアウトを外す）
4. `/Users/mizutani/.qgis2/python/plugins/mapproxy_plugin/bin/mypython`を削除します。
5. QGISを起動して「Install Mapproxy」を実行します。

    * macのシステムpythonと、homebrewのpython用にビルドしたmapnikやopencvとが混在するとエラーが起きるために上記の設定が必要になります。
    * 参考 https://github.com/TileStache/TileStache/issues/86