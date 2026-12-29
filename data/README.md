# OSAKA GRAND PRIX の地図データ

**これはゲームではありません。遊ぶだけの人は、見なくて大丈夫です。** ゲームは[こちらの頁](../README.md)から落とせます。

ここからは、地図のデータを使いたい人向けの説明です。ここのファイルを書きかえても、ゲームは変わりません。

ゲーム「OSAKA GRAND PRIX」v1.1 のコースと大阪の街は、OpenStreetMap(みんなで作る地図。以下 OSM)と、国土交通省 PLATEAU、国土地理院のデータを加工して作りました。このフォルダーには、**加工した後のデータ**と、**加工の方法**を置いています。だれでも無料で使えます。

- 許諾: **Open Database License (ODbL) 1.0**([LICENSE](LICENSE)、[公式の全文](https://opendatacommons.org/licenses/odbl/1-0/))
- [`course/course.geojson`](course/course.geojson) が、コースを地図で見るためのファイルです

使う時は、次の表示を付けてください。

```
© OpenStreetMap contributors https://www.openstreetmap.org/copyright (ODbL 1.0 https://opendatacommons.org/licenses/odbl/1-0/ )
国土地理院「地理院タイル(全国最新写真、標高タイル(基盤地図情報数値標高モデル))」を加工して作成 https://maps.gsi.go.jp/development/ichiran.html
国土交通省 PLATEAU「3D都市モデル(大阪市)2025年度」を加工して作成 https://www.mlit.go.jp/plateau/
```

1行目は、いつも要ります。下の2行は、「出典」の欄に国土地理院か PLATEAU の名前があるファイルを使う時に要ります。

### ほかの出典の条件

- **PLATEAU** の3D都市モデルは、公共データ利用規約(第1.0版)のほか、ODbL でも使えると、[公式の「よくある質問」](https://www.mlit.go.jp/plateau/faq/)と[利用の条件](https://www.mlit.go.jp/plateau/site-policy/)に書かれています
- **国土地理院** の写真と標高タイルは、[国土地理院コンテンツ利用規約](https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html)(公共データ利用規約 第1.0版)で使いました
- この2つを使ったファイルでは、出典と、加工した事の表示が要ります。国土交通省や国土地理院が作った物のようには見せないでください
- 測量や地図づくりに使う時は、測量法の手続きが要る場合があります

## ファイル

全部で約 39 MB です。

- **CSV** … 文字コードは UTF-8、1行目が列の名前です。Excel で日本語が化ける時は、「データ」→「テキストまたは CSV から」で、文字コードに UTF-8 を選んで開いてください。`lon` と `lat` の列がある物は、QGIS などの地図のソフトに、点として読み込めます
- **GeoJSON** … 地図の形を書いたファイルで、地図のソフトでそのまま開けます。点・線・面が混ざった物は、種類ごとに分かれて出ることがあります

### course(コース)

| ファイル | 中身 | 件数 | 出典 |
|---|---|---|---|
| `centerline.csv` | 本線の中心線。約 1 m おき | 10,327 点 | OSM、国土地理院(写真・標高) |
| `walls.csv` | 車が当たる左右の壁。約 0.5 m おき | 20,654 点 | 中心線からの距離。元は国土地理院の写真 |
| `lane_lines.csv` | 車線の境の白線。5 m おき | 51 本、8,505 点 | 国土地理院の写真 |
| `edges.csv` | いちばん外の車線、高欄(道の端の低い壁)、床版(道の床の板)の縁 | 10,327 点 | 国土地理院の写真 |
| `chicane_walls.csv` | シケイン2か所の壁(前と後) | 618 点 | 創作(前の壁は `walls.csv` と同じ) |
| `chicane_noses.csv` | シケインの張り出しの先と縁石 | 7 か所 | 創作 |
| `ramps.csv`、`ramps.geojson` | 分岐・合流・出入口と、まわりの高速道路 | 112 本、14,513 点 | OSM、国土地理院(写真・標高) |
| `structures.csv` | 高速道路の橋脚の柱、照明、料金所と、競技用の投光の柱 | 3,589 件 | OSM と計算。PLATEAU、国土地理院(写真・標高) |
| `places.csv` | コーナー、区間、頭上の道の名前と場所 | 36 件 | 手で決めた物 |
| `course.geojson` | 地図で見る用(中心線、壁、シケイン、スタートライン、コーナー) | 20 件 | OSM、国土地理院(写真・標高) |

### city(街)

| ファイル | 中身 | 件数 | 出典 |
|---|---|---|---|
| `water.geojson` | 川・運河・池・堀の面と、水面の高さ | 53 面 | OSM(高さは国土地理院の標高などから) |
| `roads.geojson` | 使った道の線と、決めた幅・車線数 | 3,694 本 | OSM |
| `road_surface.geojson` | 地上の道路全体の面(車道と歩道)に、川の上の橋を足した物 | 198 面 | OSM と PLATEAU |
| `carriageway.geojson` | 車道の面(コースから 700 m 以内) | 645 面 | OSM と PLATEAU |
| `bridges.geojson` | 川の上の橋の面 | 110 面 | OSM |
| `lanes.geojson` | 一般の車が走る車線と、交差点の中のつなぎ。1 m おき | 6,339 本、309,889 点 | OSM、PLATEAU(位置合わせ)、国土地理院の標高 |
| `junctions.csv` | 信号のある交差点と、信号の秒数 | 399 か所 | 場所は車線から(OSM、PLATEAU)。秒数は創作 |
| `signals.csv` | 信号の柱 | 1,174 本 | OSM(高さは国土地理院の標高から) |
| `crossings.csv` | 横断歩道 | 1,939 か所 | OSM |
| `trees.csv` | 木 31,587 本と、植え込み 10,952 個 | 42,539 件 | OSM と計算(高さは国土地理院の標高から。屋上の庭 1,015 件は、場所も高さも PLATEAU の建物から) |
| `green.geojson` | 芝の地面にした緑地・公園、木を置いた公園や林、並木の線 | 2,386 件 | OSM |
| `rail.geojson` | 高架の線路、桁(線路を下で支える橋の本体)の面、ホーム、電車が走る線 | 456 件 | OSM(桁とホームは PLATEAU の建物をよけて切った物、高さは国土地理院の標高などから) |
| `building_parts.geojson` | OSM の部位(1つの建物を、高さの違うかたまりに分けた物)に置き換えた高い建物 | 50 棟、175 部位 | OSM と PLATEAU(地盤の高さは国土地理院の標高から) |
| `changed_buildings.geojson` | 高速道路とぶつかるので、切り取った・低くした・取り除いた建物と、高さを手で直した HEP FIVE | 106 棟 | OSM と PLATEAU(高さは国土地理院の標高などから) |
| `named_buildings.csv` | OSM の名前を見て、外壁の種類を決めた建物 | 24 件(50 棟分) | OSM と PLATEAU |
| `landmarks.geojson` | 個別に形を作った名所の、平面の輪郭か中心 | 9 件 | OSM などを見て手で決めた数字 |
| `roadside.csv` | 道・川・線路・駐車場に沿って計算で並べた街灯、柵、手すり、電柱の部品、鉄道の橋脚など | 102,257 件 | OSM の線から計算(高さは国土地理院の標高などから。駐車場の物は、場所に PLATEAU も) |
| `parking.geojson` | 計算で並べた駐車場と1台ずつの区画、高架下の植え込み、点字ブロックの線 | 11,062 件 | OSM と PLATEAU |
| `parked_cars.csv` | 停めた車 | 8,967 台 | OSM と PLATEAU から計算(高さは国土地理院の標高から) |
| `people.csv` | 歩道に立つ人 | 7,454 人 | PLATEAU と OSM から計算(高さは国土地理院の標高から) |

## 座標と単位

長さはメートル、角度は度、時間は秒です。

- `lon`、`lat`: 経度と緯度。小数7桁(約 1 cm)まで。GeoJSON の座標は `[経度, 緯度]` か `[経度, 緯度, 高さ]`
- `x_m`、`y_m`: ゲームの平面の座標。x は東、y は北へ増える
- `z_m`: 標高。**推定や計算で決めた高さです**(下の「気をつける事」)
- OSM の緯度経度を、そのまま日本の測地系(緯度経度の決め方。JGD2011)の値とみなしています。変換しないので、このデータの緯度経度は OSM と同じ物として使えます

**ゲームの座標と緯度経度の変換**

日本の平面直角座標の VI 系(EPSG:6674)から、決まった数を引いた物です。

```
x = 東の座標 + 45400      東の座標 = x - 45400
y = 北の座標 + 146700     北の座標 = y - 146700
```

東と北の座標は、緯度経度から次の図法で出します(PROJ の書き方)。

```
+proj=tmerc +lat_0=36 +lon_0=136 +k=0.9999 +x_0=0 +y_0=0 +ellps=GRS80 +units=m
```

確かめ用の点(スタートライン): x = -225.67、y = 2038.34 は、経度 135.501995、緯度 34.694971 です。

ゲームの中のファイルでは、(x, 高さ, y) の順に並んでいます。

## 列の説明

どのファイルでも同じ意味の列です。

| 列 | 意味 |
|---|---|
| `i`、`id` | 通し番号 |
| `name`、`name_en` | 名前と、英語の名前 |
| `no` | コーナーの番号 |
| `ref` | OSM に書かれた路線の番号 |
| `kind` | 種類 |
| `side` | 左(`left`)か右(`right`)。コースを反時計回りに見た時の側 |
| `area_m2` | 面の広さ |

### course

**`centerline.csv`** … 向きは反時計回りです。

| 列 | 意味 |
|---|---|
| `s_m` | スタートラインから測ったコースの距離。1周は 10,326.606 m |
| `right_x`、`right_y`、`right_z` | 中心から右を指す、長さ1の矢印。`right_z` が横の傾き |
| `curvature_per_m` | 曲がり具合。1 ÷ 半径。左へ曲がる所が正 |
| `left_m`、`right_m` | 設計で決めた左右の壁までの距離 |

コースの上の点は「中心の点 + 右の矢印 × 右への距離」です。左へは負の数を掛けます。

**`walls.csv`** … `left_m` と `right_m` は、中心から壁の面までの距離です。`left_kind` と `right_kind` は壁の種類で、`concrete` はコンクリート、`foam_barrier` は衝撃を吸う壁、`led_panel` は光る板、`parapet` は元の高欄です。

**`lane_lines.csv`、`edges.csv`** … 距離は「中心から右へ何 m か」で、**左は負の数**です(`walls.csv` とは決め方が違います)。`section` は車線の本数が変わるごとの区切り、`line` はその中の左からの番号、`lines_in_section` はその区切りの線の本数。`lane_left_m` と `lane_right_m` は、いちばん外の車線の線。`offset_m` は、中心から右へ測った白線までの距離です。`parapet_*` は高欄の内側の面、`deck_*` は床版の縁、`deck_wider_*` が 1 の所は、分岐などで高欄より外まで床があります。

**`chicane_walls.csv`** … `chicane` はシケインの名前(`chicane_en` は英語)。シケインありのコースでは、この範囲の壁だけを、`walls.csv` と入れ替えます。中心線は同じです。`*_before_m` が元の壁、`left_m` と `right_m` がシケインの壁。中心線を越える所は負の数になります。`left_lon`・`left_lat` と `right_lon`・`right_lat` は、壁の点の経度と緯度。

**`chicane_noses.csv`** … `wall_offset_m` は張り出しの先の、中心から右への距離(左は負)。`gap_m` はそこの道幅、`kerb_*` は縁石の始まり、終わり、幅です。

**`ramps.csv`** … `route` は、このデータの中だけの名前です。`way` で始まる物は、OSM の番号から付けました。`half_left_m` と `half_right_m` は、点の並ぶ向きに見た左右の幅。`layer` は OSM の上下の順(0 が地上)です。`ramps.geojson` の `source` は、`osm` が OSM だけ、`aerial_photo+osm` が付け根だけ写真でその先が OSM、`aerial_photo` が写真だけです。`connected_to_course` が真の 31 本が、本線につながります。`osm_ways` は使った OSM の線の番号です。

**`structures.csv`** … `z_m` は足もと、`top_z_m` は上の端の高さです。`route` は、`main` が本線、ほかは `ramps.csv` と同じ名前です。

| `kind` | 物 | `bearing_deg` の向き |
|---|---|---|
| `pier_column` | 橋脚の柱(1,469 本)。上に渡した梁は入れていない | 道を横切る向き |
| `road_lamp` | 高速道路の照明(1,478 本)。`top_z_m` は灯りの高さ | 腕が出る向き |
| `floodlight_mast` | 競技のために立てた投光の柱(621 本) | 道に沿う向き |
| `toll_gate` | 料金所の屋根の真ん中(21 か所)。`z_m` は路面、`top_z_m` は屋根の上 | 道に沿う向き |

**`course.geojson`** … `length_m` は1周の長さ、`direction` は点の並ぶ向きです。

**`places.csv`** … `corner` はコーナー、`zone` は区間、`overpass` は頭の上を横切る道。`s_apex_m` は曲がりの頂点、`s_start_m` と `s_end_m` は始まりと終わりです。区間は、終わりが始まりより小さい時、スタートラインをまたぎます。

### city

`osm`、`osm_node`、`osm_road_way` は、もとになった OSM の種類と番号です(2026年12月22日の物)。`plateau_building` は、もとになった PLATEAU の建物の番号です。

**`water.geojson`** … `surface_z_m` は水面の高さ、`names` は OSM に書かれた名前。

**`roads.geojson`** … `lanes_from` が `osm_tag` の物は OSM に書かれた車線数、`assumed` は書かれていないので道の種類から決めた数です。`width_m` は幅。`use` が `footbridge_over_river` の物は、川を渡る歩道橋などです。`oneway` は一方通行、`crosses_river` は川を渡る道、`distance_to_course_m` はコースの中心線からの距離です。

**`road_surface.geojson`** … ゲームの地上の道路と歩道の、いちばん外の形です。`carriageway.geojson` は、その中の車道の部分、`bridges.geojson` は、その中の川の上の部分です。

**`lanes.geojson`** … `road_class`・`road_lanes`・`road_width_m` は、車線がある道の種類、車線数、幅。`kind` は `lane`(車線)、`straight`・`left_turn`・`right_turn`(交差点の中のつなぎ)。`from_lane` と `to_lane` は、つなぎの前と後の車線の `id`。前か後の車線をゲームで使っていない時は、書いてありません。`signal_junction` と `signal_group` は、車線の終わりにある信号の交差点(`junctions.csv` の `junction`)と組です。

**`junctions.csv`** … `lanes_in` は交差点に入る車線の数、`lanes_in_game` はそのうちゲームで使う数。場所は、入る車線の終わりの平均です。`groups` は信号の組の数。信号は `cycle_s` 秒で一回りし、組の順に青になります。青の長さは `green_s`、その後に黄 3 秒と全部赤 2.5 秒。時刻 t の信号は、t + `offset_s` 秒目の所です。

**`signals.csv`** … `for_traffic_heading_deg` は、その信号を見る車の進む向き(北が 0、東が 90)。`arm` は腕の長さで、`long` が 4.6 m、`short` が 2 m。`junction` と `group` は、`lanes.geojson` の `signal_junction`・`signal_group` と同じ番号です。空の柱は、交差点に結び付かない横断歩道の物です。`osm_crossing_node` は、もとになった横断歩道の点です。

**`crossings.csv`** … `road_bearing_deg` は道の向き、`length_m` は渡る長さ、`stripe_length_m` は縞の長さ、`stripes` は描いた縞の本数。`with_signal` が 1 の所は、OSM で信号付きになっている横断歩道です。

**`trees.csv`** … `kind` は `zelkova`(けやき)、`ginkgo`(いちょう)、`camphor`(くすのき)、`hedge`(植え込み)。種類は計算で決めた物で、実際の木とは違います。`scale` は見本に対する大きさ、`hedge_bearing_deg` は植え込みの向き。`placed_by` は置き方です。

| `placed_by` | 置き方 | `osm` の番号 |
|---|---|---|
| `osm_tree` | OSM の木の点そのまま(3,875 本) | 木の点 |
| `osm_tree_row` | OSM の並木の線に沿って 8 m おき | 並木の線 |
| `roadside` | OSM の道の端に 10 m おき | 道の線 |
| `in_park` | OSM の公園や林の中に、決まりなく散らした | 公園や林 |
| `in_park_or_castle_hill` | 大阪城の丘のあたり。公園の分と丘の分を見分けていない | 公園 |
| `roof_garden` | なんばパークスの屋上の庭。PLATEAU の建物の形の中に置いた | なし |

**`green.geojson`** … `grass_ground` は芝の地面にした面、`trees_inside` は中に木を置いた面、`trees_along` は並木の線です。

**`rail.geojson`** … `line_group` は、高さを一緒に決めた路線の組、`floor_z_m` はホームの床の高さ、`cars` は電車の両数。`kind` は `track`(線路)、`viaduct_deck`(桁の面)、`platform`(ホーム)、`train_path`(電車が走る線)。`level` は何段目の高架か。`deck_share` は、線路のうち桁の上にある割合です。線路の高さは、桁の上の面の高さです。

**`building_parts.geojson`** … 同じ `building` の番号が1つの建物。`height_m` と `storeys` がゲームで使った高さと階数、`ground_z_m` が地盤の高さ、`osm_*` が OSM に書かれている値です。

**`changed_buildings.geojson`** … 形や高さを変えた PLATEAU の建物です。`change` は変え方で、面が付いているのは `cut` だけです。ほかは、建物の中の1点で場所を示します。

| `change` | 変え方 | 棟 |
|---|---|---|
| `cut` | 高速道路に重なる所を切り取った。面は、切り取った後の平面 | 75 |
| `lowered` | 高架の下に収まるように低くした。平面は PLATEAU のまま | 14 |
| `removed` | 取り除いた | 16 |
| `height_set_by_hand` | HEP FIVE。PLATEAU の高さが観覧車の上まであるので、手で 40 m にした | 1 |

`top_z_m` は変えた後の屋上の高さ(標高)、`height_m` は変えた後の建物の高さ、`plateau_top_z_m` は、高さを変えた物だけに付けた、もとの屋上の高さです。

**`named_buildings.csv`** … `osm_name` は OSM に書かれた名前、`plateau_buildings` は、その名前が付いた PLATEAU の建物の数です。どの外壁にしたかは、ゲームの見た目の事なので入れていません。その会社や、建物の持ち主とは関係ありません。

**`landmarks.geojson`** … `shape` は、`outline`・`west_tower`・`east_tower` が平面の輪郭、`circle_same_area` が円、`centre` が中心の点だけの物です。`osm_nearest` は、いちばん近い OSM の建物。`overlap_with_osm` は OSM の輪郭との重なりで、1 が同じ形。梅田スカイビルの2つは重なりが小さく、OSM の写しではありません。京セラドーム大阪は、OSM の面と同じ広さの円で、`radius_m` が半径。中心だけの物は、`distance_to_osm_centre_m` が OSM の建物の中心との差です。HEP の観覧車は、場所を何から決めたかの記録がありません(`source`)。

**`roadside.csv`** … `bearing_deg` は、物の横の向き(道・川・線路に沿う向き)です。駐車場の灯り・看板・精算機と車止めは、そこから右へ 90 度が正面です。

| `kind` | 物 | 件数 |
|---|---|---|
| `street_lamp_large`、`street_lamp_small` | 大きい街灯、小さい街灯。腕は `bearing_deg` から左へ 90 度の向き | 10,925、6,185 |
| `guard_pipe` | 歩道や駐車場の柵 | 54,282 |
| `river_or_bridge_railing` | 川や橋の手すり | 6,006 |
| `river_walk_lamp` | 川ぞいの灯り | 1,149 |
| `lantern_string` | 道頓堀川の岸の提灯 | 801 |
| `bridge_parapet`、`bridge_lamp`、`bridge_light_line` | 橋の欄干、橋の灯り、欄干に沿う灯りの線 | 1,274、155、917 |
| `pole_crossarm`、`pole_transformer` | 電柱の腕木、変圧器。`z_m` は柱の足もと、`bearing_deg` は腕木の長い向き(変圧器は道に沿う向き) | 3,920、1,328 |
| `parking_lamp`、`parking_sign`、`parking_ticket_machine` | 駐車場の灯り、看板、精算機 | 980、600、518 |
| `wheel_stop` | 駐車場の車止め | 7,075 |
| `rail_pier` | 鉄道の橋脚。`z_m` は足もと。上の端は、桁の上の面の約 1.5 m 下 | 4,770 |
| `catenary_pole` | 架線柱(電車の電線を支える柱)。`z_m` は桁の上の面 | 1,242 |
| `platform_light` | ホームの屋根の灯り | 130 |

**`parking.geojson`** … `kind` は、`parking_lot`(駐車場の面)、`stall`(1台ずつの区画。幅 2.5 m、長さ 5 m)、`planting`(高架下の植え込み)、`tactile_paving`(点字ブロックの線。幅は 0.3 m)。`lot` は駐車場の番号、`car_heading_deg` は区画の前の向き(北が 0、東が 90)です。

**`parked_cars.csv`** … `place` は、`road` が道、`parking_lot` が駐車場。`heading_deg` は車の前の向きです。

**`people.csv`** … `heading_deg` は、体の前の向きです。実在の人の場所を調べた物ではありません。

## もとのデータ

ここから先は、作り方まで知りたい人向けです。

**OpenStreetMap** … 2026年12月22日 01:31〜01:43(世界標準時)の時点の物を、Overpass API で取りました。投稿した人の名前や番号は含みません。

| 何を | 条件 | 件数 |
|---|---|---|
| 高速道路 | `highway` が `motorway`、`motorway_link` の線 | 312 |
| 道 | `highway` のある線 | 42,611 |
| 川や池 | `natural=water`、`waterway`、`water`、`natural=coastline` | 249 |
| 緑 | `leisure`、`landuse`、`natural` が `wood`・`tree_row`・`tree` | 10,207 |
| 点など | `highway` が `crossing`・`traffic_signals` などの点ほか | 19,209 |
| 鉄道 | `railway` のある線と点 | 3,860 |
| 建物 | 名前、`building:part`、`building:levels` のある物 | 33,695 |

高速道路のほかは、緯度 34.634〜34.716、経度 135.454〜135.540 の範囲です。高速道路は、緯度 34.617〜34.723、経度 135.458〜135.586 の点が入っていました。

**国土地理院** … 地理院タイルの、全国最新写真(シームレス。`seamlessphoto`、ズーム 18)と、標高タイル(基盤地図情報数値標高モデル)DEM5A(`dem5a_png`、ズーム 15)<https://maps.gsi.go.jp/development/ichiran.html>

**国土交通省 PLATEAU** … 3D都市モデル(大阪市)2025年度の、建物(`udx/bldg`)と道路(`udx/tran`)。データの名前は `27100_osaka-shi_city_2025_citygml_1_op`。緯度 34.638〜34.712、経度 135.474〜135.534 にかかる 60 区画(3次メッシュ)の分を、PLATEAU の配布の仕組み(`api.plateauview.mlit.go.jp`)から取りました <https://www.mlit.go.jp/plateau/>

## 作り方

作業は m の座標(上の x、y)でしました。同じ物を作れるように、数も書きます。細かい所の結果は、上のデータに入っています。

「波長 L m でならす」は、一周の線を波に分け、波長 λ の強さに 1 ÷ (1 + (L ÷ λ)^6) を掛ける事です。

### 地面の高さ

木・柱・道・池・鉄道の高さは、同じ「地面の高さの表」から出しました(屋上の庭は除く)。

1. 標高タイル DEM5A の欠けた所を、いちばん近い値で埋める。5×5 ますの中央値と、1.5 ます分のぼかしでならし、5 m おきの表にする
2. 川と池(4 m 広げた中)は、まわりの岸の高さから、なめらかに埋める。橋の上の高さも、この値になる
3. 木や柱は、この高さに 0.12〜0.15 m 足した所に置く

### コースの本線

1. OSM の1号環状線(`ref=1`)の `motorway` と、恵美須の渡り線をつなぎ、反時計回りの輪にする。15号からの合流路 148654292 は使わない。使った線は、反時計回りの順に次の 18 本(213 点、10,325.6 m)
   172129346、126721151、915941381、126721147、126721149、172129365、126721153、126721145、126721141、154410796、913523379、87365315、1245760339、864484148、864484147、148654342、126721137、172129355
2. 1 m おきの点に並べ直し、波長 70 m でならす。これを基準の線とする
3. 国土地理院の写真で、左右の壁の場所を手で読む(左 158 点、右 176 点)。その真ん中を波長 220 m でならし、基準の線をそこへ寄せる(横へ -2.7〜+2.3 m)
4. まっすぐな所(半径 700 m 以上で全部、300 m 以下でなし)だけ、波長 200 m でならした線へ、最大 0.5 m まで寄せる
5. 高さは、手で決めた 39 点をなめらかにつなぎ、波長 150 m でならす。39 点は、地盤の高さ + 道の空き 4.7 m + 桁 約 2 m と、上下で交わる道や鉄道との関係から決めた
6. 基準の線の 4,975 m の所(堂島川ぞい)を始まりにして、立体の長さで等間隔の 10,327 点にする。平面は波長 12 m、高さは 30 m、曲がり具合は 25 m でならす
7. 横の傾きは、0.015 + 5 × 曲がり具合。-0.055〜0.07 で止め、波長 60 m でならす(正が左下がり)
8. 写真から車線の境を読み、白線の明るい所へ ±0.45 m の中で合わせる。高欄と床版の縁も写真から読む
9. 壁は、せまい所は高欄のすぐ内側、広い所は仮の壁の分だけ内側に置く。壁の折れは 1 m につき 0.11 m までにし、波長 10 m でならす
10. ゲームで当たる壁(`walls.csv`)は、できあがった壁の立体の面を 0.5 m おきに測り直した物

できた中心線と、OSM の線の差は、中央値 0.8 m、最大 3.2 m です。

### シケイン

壁の線を、手で決めた点を直線で結んだ形に替え、前後 1 m のぼかし(ガウス)で丸めました。中心線は変えていません。実際の道路にはありません。

### 分岐とまわりの高速道路

1. 東西 -2,900〜2,800 m、南北 -4,400〜4,050 m の中の線を使う。本線の 18 本と、写真に写っていない渡り線 765136833 は除く
2. 本線につながる 31 本は、付け根の左右の縁を写真から読む。20 本は、9 m 以内で向きの合う OSM の線へ、90 m かけてなじませ、その先は、いちばんまっすぐな線をたどる。11 本は写真だけ
3. ほかは、端どうしが2本だけで会う線をつないで、1本にまとめる
4. 約 5 m おきの点にし、約 8 m のぼかしでならす
5. 幅は、写真で読んだ所のほかは、OSM の `lanes` から決める。1車線 7.0 m(出入口などの細い道は 6.3 m)、2車線 9.0 m、3車線 12.4 m、4車線 15.6 m、5車線 18.8 m
6. 高さは、次の条件をなるべく満たす値を、最小二乗法(ずれの合計がいちばん小さくなる値を探す計算)で解く。地盤から 10.5 m くらい、なめらか、坂は 6.2% まで(短い坂は 8.2% まで)、上下で交わる所は 7 m 空ける、本線やつながる相手と高さが合う。`layer`・`bridge`・`tunnel` は、どちらが上かだけに使う
7. つながる相手と段が付く端は、60〜170 m かけて高さを合わせる

### 川と池

`natural=water` か `water` のある面から、地下・トンネル・ふたのある物と、150 m² 以下の物を除き、東西 -2,810〜2,710 m、南北 -4,290〜3,950 m で切りました。`water` が `river`・`canal` か、名前に「川」の付く物を川としてまとめ、残りを池としました。どちらも 0.3 m の細かさで簡単にしています。水面の高さは、川が 0.35 m。池は、岸の地盤の低い方から1割の高さから 1.2 m 下(0.3 m より下にはしない)です。

### 道路

1. 高速道路と歩道を除く線を使う。トンネル、建物の通り抜け、`area=yes`、`layer` が 0 と 1 以外の物は除く
2. 幅 = 車線数 × 1車線の幅 + 1.0 m(2車線以上)か 0.8 m。1車線の幅は、`trunk`・`primary` 3.25、`secondary` 3.1、`tertiary` 3.0、`unclassified` 2.9、`residential` 2.8、`service` 2.6、`busway` 3.3、`tertiary_link` 3.2、ほかの `_link` 3.4 m
3. `lanes` が無い時の車線数は、`trunk`・`primary` 3、`secondary`・`tertiary` 2、`unclassified` 1.6、`residential` 1.5、`service` 1.4、ほかは 1。一方通行は 0.8 倍(`residential`・`unclassified`・`service` は除く)
4. 橋(`bridges.geojson`): 川の上に、道の線を幅の半分 + 3 m(2車線に満たない道は + 1 m)、歩道橋は片側 2.2 m ずつ太らせた面を置く。1 m² に満たない切れはし(88 個、合わせて約 3 m²)は、このデータから外した
5. 道路全体の面(`road_surface.geojson`): PLATEAU の道路の面のうち、範囲にかかる 38,974 個を1つにつなぎ、0.08 m の細かさで簡単にする。そこから川の上を除き、4 の橋を足す。つないでできた縁の角は、約 99% が PLATEAU の角の場所のまま
6. 車道の面(`carriageway.geojson`): コースから 700 m 以内で、道の線を幅の分だけ太らせ、5 の面の中で切り、3 m の丸みを付ける。5 の面のうち、幅 7.2 m に満たない細い所は、全部を車道とする。0.5 m² に満たない切れはし(501 個、合わせて 92 m²)は、このデータから外した。高速道路の出入口が地上に下りる所の先 27 m は、ゲームでは道路の面の全部を車道にした(この面には足していない)
7. 白線: 2車線以上の `trunk`〜`tertiary` に、車線の境(5 m おきに切れる)、中央線、外側の線を引く。交差点と横断歩道の所は空ける。コースから 130 m 以内の細い道には、車道の縁から 0.42 m 内側に外側の線を、幅 5.4 m 以上で両側通行の道には中央線を引く

### 横断歩道と信号の柱

1. `highway=crossing` の点(`crossing=unmarked` を除く)のうち、コースから 650 m 以内で、道の線から 1.2 m 以内の物を使う。すぐ近く(3.5 m 以内)に別の物があれば省く
2. 幅 0.45 m の縞を 0.9 m おきに、道の幅 + 0.6 m に並べる。車道の面から外れる縞は描かない
3. 停止線は、4.2 m 手前。両側通行の道は左半分だけ
4. `crossing=traffic_signals` の所は、車の進む向きに 3.4 m 先、道の端から 1.2 m 外に、信号の柱を立てる。高架・川・道路の面の外に当たる物は外す

### 一般の車が走る車線

1. `trunk`〜`tertiary` はコースから 900 m 以内、`unclassified`・`residential`・`_link` は 330 m 以内(幅 4 m を超える物)を使う
2. 線を、3本以上が会う点で切り、性質が同じ2本はつなぐ。1 m おきの点にし、3 m のぼかしで角をならす
3. 車線を左側通行で並べる。片側3車線以上の道では、左端を空ける所がある。細い道は、車道の面の実際の幅に合わせて1本か2本にする
4. 交差点の手前(横断歩道があればその 4.6 m 手前)で切り、中に、直進・左折・右折のつなぎを作る。曲がる線は、直線 + 円弧 + 直線
5. 建物の壁(PLATEAU)、高架の柱、街灯、木に触れる道は、横へずらす。道の車線は 1.6 m まで、交差点の中のつなぎは 2.0 m まで。それでも触れる所、急に折れる所、別の道と重なる所は使わない
6. 近くに `traffic_signals` か信号付きの横断歩道がある交差点は、入ってくる向きで2〜3組に分けて、信号を付ける
7. 高さは、地盤の高さを付けた路面から取る
8. 車の動きを計算し、使った車線とつなぎだけを残す

### 木、緑地、街灯など

- 芝の地面は、`landuse` が `grass`・`forest`・`village_green`・`greenery`・`flowerbed`、`leisure` が `park`・`garden`、`natural=wood` の面
- 木は、`placed_by` の表の置き方で置く。公園の中は、縁から 2.5 m 内側に、130 m²(林は 60 m²)に1本、1か所 400 本まで(コースから 1,200 m 以内)。道の端は、`trunk`〜`tertiary` の2車線以上で、車道から 1.2 m 外(900 m 以内。植え込みは 450 m 以内)
- 高架・川・車道・建物・街灯に重なる木は外す。5 m 四方に1本まで
- 街灯は、大きい道は 32 m おき(コースから 1,500 m 以内)、細い道は 30 m おき(700 m 以内)。道路の面の外と、高架の下は外す。大きい街灯の一部(221 本)は、高速道路の下り坂に立てた物
- 柵は、大きい道の両側に 2 m おき(260 m 以内)。川の手すりは岸に 2 m おき(420 m 以内)、橋の手すりと欄干は橋の縁に 2 m おき(600 m 以内)
- 川ぞいの灯りは、手すりに沿って 14 m おき(中之島と道頓堀は 8 m おき)。提灯は、道頓堀川の岸の手すりの所。橋の灯りは、橋の縁に 16 m おき。欄干に沿う灯りの線は、中之島と道頓堀川の橋だけ
- 電柱の腕木は、コースから 420 m 以内の小さい街灯の柱に付ける。変圧器は、そのうち約3分の1に付ける。となりの柱との間が 12〜46 m で、道に沿って並ぶ時は、電線を張る

### 駐車場、点字ブロック、停めた車、人

どれも、道の線や面、空き地から計算で並べた飾りです。実際の場所とは違います。

1. 駐車場は、コースから 110 m 以内の、高架下の島(車道にはさまれた所)と、建物・道・川・緑地・線路の無い空き地に置く。広さは 70 m² 以上。幅 2.5 m、長さ 5 m の区画を、幅 5.6 m の通路をはさんで並べ、3台以上入る所を駐車場にする。3台入らない高架下は、植え込みにする
2. 駐車場の灯りは 260 m² に1本くらい(4本まで)、看板と精算機は1つずつ、車止めは、コースから 70 m 以内の区画の、真ん中から 2 m 後ろ
3. 点字ブロックは、コースから 105 m 以内の `trunk`〜`tertiary` の歩道に、車道の縁から 1.75 m 離して引く
4. 停めた車は、駐車場では、駐車場ごとに決めた割合(35〜85%)で区画に入れる。道では、コースから 700 m 以内の道に置く。3車線以上の `trunk`〜`tertiary` は、左端に 11 m ごとに 22% の割合。ほかの道は、横断歩道の手前に 0〜4 台と、22 m ごとに 20% の割合。車線をふさぐ車と、重なる車は外す
5. 人は、建物の道に向いた面から 0.9〜4.2 m 前の、歩道の上に置く。にぎやかな所(手で決めた場所)ほど多い。車線の上に立つ人は外す

### 高速道路の橋脚、照明、料金所

- 橋脚は、本線では約 33 m おき(28.5〜37.5 m)、ほかの道では 35 m おきに立てる。柱は、下の道、ほかの高架、建物をよけられる所を、道の中央、両側、下の道の中央分離帯、歩道の順に探す。よけられない所と、地面から桁の下までが 2.2 m に満たない所には立てない。本線は 313 か所のうち 312 か所。**実物の橋脚の場所ではありません**
- 照明は、本線の左側に約 41 m おき、ほかの道は片側に 42 m おき。上 14 m 以内に別の道がある所は外す
- 競技用の投光の柱は、本線の左右に、約 17 m おきに交互に立てる。上に別の道がある所は低い柱にし、9 m おきに足す
- 料金所は、PLATEAU で高速道路の出入口などの路面の上に立っている小さな建物(15〜600 m²)21 棟の場所。本線にぶつかる分は、幅をせまくする

### 鉄道

1. `railway` が `rail`・`light_rail`・`subway` で、トンネルでなく、`layer` が 1 以上か橋の線のうち、コースから 1,500 m 以内の 412 本を使う
2. 線から片側 2.15 m ずつ太らせて桁にする。PLATEAU の高い建物と重なる所と、コースの桁とぶつかる所は切る
3. 高さは、地盤 + 1段目 6.8 m、2段目 12.5 m、3段目 18 m。高速道路の下をくぐる所は、その路面の 5.3 m 下までに下げる。坂は 3% まで
4. 橋脚は、線路の線の上に 11 m おき(川の中は除く)。架線柱は、その4つに1つ(コースの桁から 5 m 以内は除く)。ホームの灯りは、ホームの長い向きに 4.5 m おき
5. 電車は、長さ 420 m 以上で、コースから 450 m 以内の4本の上を走る

### 建物

- PLATEAU の建物で、屋根の形がなく、高さ 30 m 以上、広さ 400 m² 以上の物のうち、OSM の `building:part`(高さか階数のある物)が輪郭の8割以上を覆う時、部位ごとの平面・高さ・階数に置き換えました。平面は、PLATEAU の輪郭を 1 m 広げた中で切っています。後から個別に作り直した建物の分は、入れていません
- 建物の名前は、OSM の名前付きの面に PLATEAU の建物の真ん中が入る時、その名前を付けました。重なる時は小さい面の名前です。`named_buildings.csv` の建物だけ、名前を見て外壁の種類を決めました
- 高速道路の帯(本線は縁から 1.2 m、ほかは 0.7 m 広げた面)に重なり、桁の下より高い建物は、形を変えました(`changed_buildings.geojson`)。55% より多く重なる物は、桁の下 0.9 m まで低くし、高さが 2 m に満たなければ取り除く。ほかは、重なる所を 0.3 m の空きを付けて切り、いちばん大きい部分を残す。6 m² に満たなければ取り除く。形を変えた建物は、PLATEAU の屋根の形を使わず、平らな屋根にしました
- ほかの建物の形・高さ・用途は、PLATEAU から作っています。`landmarks.geojson` の名所と、後から個別に作り直した建物は除きます

## 入っていない物

- **PLATEAU や国土地理院のデータの写し**: 変えていない建物の形、標高データ、写真。信号の柱・横断歩道・車線・街灯・柵と、屋上の庭を除く木は、PLATEAU の道路や建物と比べて、外したり、ずらしたりしましたが、PLATEAU の形は入っていません
- **コースに沿って置いた物**: 走行ライン、縁石、案内標識、観客席と観客、壁の外の柵、広告の板。`centerline.csv` からの距離で置いた、ゲームのための物です
- **走っている車の1台ずつの動き**: `lanes.geojson` の上を走らせて計算した結果です
- **OSM をもとにしていない物**: 路面の凹凸、店や看板、建物の屋上や壁の設備
- **ゲームの3Dの形や画像**: ゲーム本体に入っています
- **ゲームのプログラム**: 公開していません

## 気をつける事

- **高さは推定です。** 道路や鉄道の設計図では確かめていません
- **壁、シケイン、信号の秒数、木の種類、街灯・柵・橋脚・駐車場・停めた車・人の場所は、ゲームのために作った物です。** 実際とは違います
- 写真から読んだ白線や縁は、読み違いがあるかもしれません
- 実際の道の案内や、測量には使わないでください

## 確かめた事

2026年12月29日に、ここに置いたファイルを読み直して、配布するゲーム(v1.1)の中のデータと比べました。

| 比べた物 | 差 |
|---|---|
| 中心線(緯度経度から計算し直した物) | 最大 0.8 cm |
| 車線の 309,889 点、信号の柱、電車の線 | 最大 0.7 cm |
| 木、植え込み、街灯、柵、鉄道の橋脚、停めた車、人、高速道路の照明など 163,316 個 | 数が同じで、最大 0.9 cm |
| 高速道路の橋脚の柱 1,469 本 | 計算し直した柱の角が、全部 1 mm 以内(ファイルの値は 1 cm きざみ) |
| 横断歩道の縞 | 1,939 か所の全部で、本数が同じ |
| 川と池の角 2,881 点 | 97% が 3 cm 以内 |
| 車道の角 85,552 点 | 99.8% が 3 cm 以内 |
| 道路全体の面の角 142,379 点 | 97% が 3 cm 以内 |
| 切り取った建物の角 7,754 点 | 全部 5 cm 以内 |
| 駐車場の区画 9,934 台分の線 | 全部 3 cm 以内 |

## English

This folder contains the map data behind the game OSAKA GRAND PRIX v1.1: **the databases derived from OpenStreetMap after our changes, and the method used to make them.** This is not the game, and you do not need it to play. [Get the game here](../README.md).

- **License:** [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). © OpenStreetMap contributors. OSM data as of 22 December 2026 (01:31–01:43 UTC).
- **Other sources:** aerial photos and DEM5A elevation tiles by the Geospatial Information Authority of Japan (GSI), and MLIT Project PLATEAU "3D City Model (Osaka City), FY2025", both processed. PLATEAU data is officially offered under ODbL as well; GSI tiles were used under the GSI Website Terms of Use (Public Data License 1.0). Keep both credits and say that the data was processed when you use the files listed with them in the tables above.
- **Coordinates:** `lon` / `lat` in degrees; `x_m` (east), `y_m` (north) and `z_m` (height) in metres. `x = easting + 45400`, `y = northing + 146700` in EPSG:6674 (Japan Plane Rectangular CS VI).
- **course/:** centreline, walls, lane lines, chicanes, connecting expressways, and expressway piers and lights. **city/:** water, roads, the merged road surface, carriageways, bridges, traffic lanes, signals, crossings, trees, green areas, railways, the building parts taken from OSM, the buildings altered around the expressway, street furniture, parking, parked cars and people.
- **Not included:** unaltered PLATEAU building shapes, GSI elevation tiles and photos, game graphics and source code.
- Heights are estimates. Walls, chicanes, signal timings, tree species, and the positions of lamps, fences, piers, parking, cars and people were made for the game and do not match the real city. Do not use this data for navigation or surveying.
