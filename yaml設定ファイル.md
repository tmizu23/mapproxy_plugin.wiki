* 標高タイルとベクトルタイルは、sourcesのtypeに'geojson'を指定する
* Oppai山を検知するには、layersのnameに'oppai'の文字列を入れる
    * 検知のためのカスケードファイルは、プラグインフォルダの直下にcascade_oppai.xmlの名前で入れる。
    * Mapnikをインストールして、mapproxy_plugin\bin\run.batにパスを通す。
* ベクトルタイルのスタイルはsourcesのstyleにmapnikのxmlファイルを指定する
    * xmlファイルはprojectフォルダに入れる
    * xmlファイルにLayerは入れない。MapとStyleのみ
    * Style名はmapproxyにする
    * fontを追加したいときは、こちらを参照。https://github.com/mapnik/mapnik/wiki/UsingCustomFonts
* macで標高タイル、ベクトルタイル、おっぱい山検出をするときは、homebrew　で python,numpy,scipy,opencv,mapnikをインストールして、install.sh、run.shのパスを設定する。
    * macのシステムpythonと、homebrewのpythonでビルドしたmapnikやopencvとが混在するとエラーが起きるので注意。