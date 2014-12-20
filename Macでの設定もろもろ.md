macで標高タイル、ベクトルタイル、おっぱい山検出、ズームレベル拡張を利用するときには、以下の設定をしてください。

1. homebrewでpython,numpy,scipy,opencv,mapnikをインストールします。
2. `/Users/mizutani/.qgis2/python/plugins/mapproxy_plugin/bin`のinstall.shのpythonのパスを変更します。
3. `/Users/mizutani/.qgis2/python/plugins/mapproxy_plugin/bin`のrun.shのリンクを設定します。

    * macのシステムpythonと、homebrewのpython用にビルドしたmapnikやopencvとが混在するとエラーが起きるために上記の設定が必要になります。
    * 参考 https://github.com/TileStache/TileStache/issues/86