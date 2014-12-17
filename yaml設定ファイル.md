* 標高タイルとベクトルタイルは、sourcesのtypeに'geojson'を指定する
* Oppai山を検知するには、layersのnameに'oppai'の文字列を入れる
** 検知のためのカスケードファイルは、プラグインフォルダの直下にcascade_oppai.xmlの名前で入れる。
** Mapnikをインストールして、mapproxy_plugin\bin\run.batにパスを通す。
* ベクトルタイルのスタイルはsourcesのstyleにmapnikのxmlファイルを指定する
** xmlファイルはprojectフォルダに入れる。
** xmlファイルにLayerは入れない。MapとStyleのみ
