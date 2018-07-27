Welcome to the prototype5 wiki in Japanese.

# 概要
prototype5 は、[国土地理院ベクトルタイル提供実験](https://github.com/gsi-cyberjapan/vector-tile-experiment)で提供されている GeoJSON ベクトルタイルを、[refuel](https://github.com/hfu/refuel) を使って素朴に変換した[バイナリベクトルタイル](https://github.com/mapbox/vector-tile-spec)の[スタイル記述](https://github.com/hfu/prototype5/blob/master/style.json)及び[テストサイト](https://hfu.github.io/prototype5/)です。

prototype5 を作成するにあたっては、UN Vector Tile Toolkit が使われています。

# 使い方
1. [テストサイト](https://hfu.github.io/prototype5/)で地図をご覧ください。
2. Maputnik を使って[スタイルを編集](https://maputnik.github.io/editor/?style=https://hfu.github.io/prototype5/style.json#15.24/32.805147/130.702071)することができます。編集したスタイルを別途ホストして Maputnik 上で共有したり、別のテストサイトを立てたりすることも可能です。

# タイルセット構成
prototype5 のタイルセット構成は非常に素直で、国土地理院ベクトルタイル提供実験で提供されているすべての属性を保持しています。以下、source と layer の関係を簡単に説明します。設計の詳細は[refuel wiki in Japanese の ベクトルタイル設計のページ](https://github.com/hfu/refuel/wiki/%E3%83%99%E3%82%AF%E3%83%88%E3%83%AB%E3%82%BF%E3%82%A4%E3%83%AB%E8%A8%AD%E8%A8%88)をご覧ください。

## ソース e14 at vectortiles.xyz/zxy/e14/{z}/{x}/{y} (z=14, 15, 16)
- レイヤ [landformclassification1](https://github.com/gsi-cyberjapan/experimental_landformclassification)
- レイヤ [landformclassification2](https://github.com/gsi-cyberjapan/experimental_landformclassification)

## ソース e15 at vectortiles.xyz/zxy/e15/{z}/{x}/{y} (z=15)
- レイヤ [anno](https://github.com/gsi-cyberjapan/experimental_anno)
- レイヤ [nrpt](https://github.com/gsi-cyberjapan/experimental_nrpt)
- レイヤ [nnfpt](https://github.com/gsi-cyberjapan/experimental_nnfpt)
- レイヤ [pfpt](https://github.com/gsi-cyberjapan/experimental_pfpt)

## ソース e16 at vectortiles.xyz/zxy/e16/{z}/{x}/{y} (z=16)
- レイヤ [rdcl](https://github.com/gsi-cyberjapan/experimental_rdcl)
- レイヤ [railcl](https://github.com/gsi-cyberjapan/experimental_railcl)
- レイヤ [rvrcl](https://github.com/gsi-cyberjapan/experimental_rvrcl)

## ソース e18 at vectortiles.xyz/zxy/e18/{z}/{x}/{y} (z=18)
- レイヤ [jhj](https://github.com/gsi-cyberjapan/experimental_jhj)
- レイヤ [GCP](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [EvevPt](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [SBAPt](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [CommPt](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [AdmPt](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [Cstline](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [Cntr](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [WStrL](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [WL](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [RdEdg](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [RdCompt](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [RailCL](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [BldL](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [SBBdry](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [CommBdry](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ [AdmBdry](https://github.com/gsi-cyberjapan/experimental_fgd) （部分供用）
- レイヤ experimental_dem5a （計画中）
- レイヤ experimental_dem10b （計画中）

# 認識されている課題
- experimental_fgd の変換はまだ未完了です。現在のところ、西から[岡山あたりまで](https://hfu.github.io/prototype5/#19.44/34.6486831/134.0483587)は experimental_fgd データが入っています。現在、全国分を反映する予定で変換を続けています。
- experimental_dem5a 及び experimental_dem10b の変換はまだ未着手で、具体的な作業の予定は立てていません。 
- [スタイル記述](https://github.com/hfu/prototype5/blob/master/style.json)は大いに改善の余地があります。可能な範囲で多少の改善を試みますが、質の高いスタイルの開発は私のプロジェクトの範囲外であることもあり、私が直接行う作業としては優先度が低いです。一点だけ、[[縦書きに関する基本的な考察]]をしています。
- experimental_fgd のレイヤは、基盤地図情報のすべてのレイヤを網羅しておらず、面のレイヤ群がありません。