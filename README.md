# robotics

生活支援ロボット **Toyota HSR** をシミュレーション（Gazebo）上で動かし、
WRS（World Robot Summit）形式の片付け・配達タスクを自動で実行するための ROS (Noetic) ワークスペースです。

カメラ画像から物体を検出し、その 3 次元位置を求め、移動・アームでつかんで所定の場所へ運びます。

---

## 1. 全体像

```mermaid
flowchart LR
    CAM["HSR 頭部カメラ<br/>(RGB 画像 / 点群)"]

    subgraph wrs_detector [wrs_detector：物体検出]
        DET["detector_node.py<br/>Faster R-CNN"]
    end

    subgraph hsr_perception [hsr_perception：3 次元位置の推定]
        P2T["pcd_to_tf_node.py<br/>BBox＋点群 → 座標(TF)"]
        TFM["tf_manager_node.py<br/>TF を定期配信"]
    end

    subgraph wrs_algorithm21 [wrs_algorithm21：タスクの頭脳]
        MAIN["wrs_main_node.py<br/>タスク 1 / 2a / 2b"]
        UTIL["util/<br/>移動・アーム・グリッパ"]
    end

    ROBOT["HSR の台車・アーム・グリッパ"]

    CAM -- RGB 画像 --> DET
    CAM -- 点群 --> P2T
    MAIN -- "① 何が見える？<br/>(GetObjectDetection)" --> DET
    DET -- "BBox のリスト" --> MAIN
    MAIN -- "② この BBox の位置は？<br/>(SetTransformFromBBox)" --> P2T
    P2T --> TFM
    TFM -- "TF: object_grasping" --> MAIN
    MAIN --> UTIL -- "③ 移動してつかむ" --> ROBOT
```

`detector_msgs` は上図の矢印でやり取りされる**データの形式（メッセージ／サービス定義）**だけを持つパッケージです。

## 2. パッケージ一覧

| パッケージ | 役割 | まず見るファイル |
|---|---|---|
| `wrs_algorithm21` | **メイン**。タスクの手順（どこへ行き、何をつかみ、どこへ置くか）を記述 | `scripts/wrs_algorithm/algorithm/wrs_main_node.py` |
| `wrs_detector` | 頭部カメラの画像から物体を検出し、ラベル・スコア・BBox を返す（Faster R-CNN / mmdetection） | `scripts/wrs_detector/detector_node.py` |
| `hsr_perception` | BBox 内の点群を平均して物体の 3 次元座標を求め、TF として配信 | `scripts/hsr_perception/pcd_to_tf_node.py` |
| `detector_msgs` | パッケージ間で使うメッセージ定義（`BBox`, `BBoxArray`）とサービス定義 | `msg/`, `srv/` |
| `wrs_controller21` | 開発用 Docker 環境（シミュレータ＋作業コンテナ）の定義 | `docker-compose.yml` |

### 主なサービス・トピック

| 名前 | 種類 | 提供元 → 利用者 | 内容 |
|---|---|---|---|
| `detection/get_object_detection` | サービス (`GetObjectDetection`) | detector → main | 最新画像の検出結果 `BBoxArray` を返す |
| `set_tf_from_bbox` | サービス (`SetTransformFromBBox`) | perception → main | BBox を渡すと、その物体位置を TF（`object_grasping`）として出す |
| `add_tf_to_manager` | サービス (`AddTransformToManager`) | tf_manager → pcd_to_tf | 出した TF を一定周期で配信し続ける |
| `/message` | トピック (`String`) | シミュレータ → main | タスク 2b の指示文 |
| `/hsrb/head_rgbd_sensor/...` | トピック | HSR → detector / perception | 頭部カメラの RGB 画像・点群 |

## 3. タスクの流れ（`wrs_main_node.py`）

`run()` が入口で、姿勢を初期化してから各タスクを順に呼びます。

### タスク 1：片付け（`execute_task1`）
1. 背の高い机（`tall_table`）の前へ移動し、机を見る姿勢をとる
2. 物体検出を呼び、**画像の中央に近い物体**を最も把持しやすいとして選ぶ（`calc_score_bbox`）
   - `IGNORE_LIST`（マーカー、レゴ等）はつかまない
3. BBox から 3 次元座標を求める（`get_grasp_coordinate`）
4. 物体の種類・位置に応じて「上からつかむ」か「正面からつかむ」かを決めて把持（`exec_graspable_method`）
5. ゴミ箱 A / B へ交互に入れる（`put_in_place`）

### タスク 2a：障害物回避（`execute_avoid_blocks`）
床に落ちているブロックを検出し、x 方向の 3 本のライン（xa / xb / xc）のうち
ブロックと重ならないラインを選んで 3 段階で前進します（`select_next_waypoint`）。

### タスク 2b：配達（`execute_task2b` → `deliver_to_target`）
`/message` で受け取った指示文から「何を」「誰に」渡すかを決め、棚（`shelf`）から物体を取って人に渡します。

> ⚠️ 未完成部分：`extract_target_obj_and_person()` は指示文を解析しておらず、常に `apple` / `right` を返します。配達先も `person_b` に固定です。

## 4. 現在の状態（このリポジトリ固有の変更）

元リポジトリ（`keio-smilab25/wrs_algorithm21`）から、`wrs_main_node.py` の次の箇所を**コメントアウト**しています。

| 箇所 | 内容 |
|---|---|
| `execute_task1` の `hsr_position` | `near_long_table_l`（低い机付近の床）の巡回を無効化 → 現在は `tall_table` のみ |
| `run()` | `execute_task2a()` と `execute_task2b()` を無効化 → 現在は**タスク 1 のみ**実行 |

## 5. 設定ファイル

| ファイル | 内容 |
|---|---|
| `wrs_algorithm21/config/coordinates.json` | 地点名 → 座標 `[x, y, 向き(度)]`（例：`tall_table`, `bin_a_place`, `shelf`, `person_b`） |
| `wrs_algorithm21/config/poses.json` | 姿勢名 → 関節角（例：`all_neutral`, `look_at_tall_table`, `grasp_on_table`, `put_in_bin`） |
| `wrs_detector/config/wod-c_classes.json` | 検出できる物体のクラス名 |

コード中の `goto_name("shelf")` や `change_pose("grasp_on_table")` は、これらの JSON の名前を参照しています。

## 6. コードを読む順番（おすすめ）

1. `src/wrs_algorithm21/scripts/wrs_algorithm/algorithm/wrs_main_node.py` の `run()` と `execute_task1()`
2. 同ファイルの `get_most_graspable_obj()`・`exec_graspable_method()`（何を・どうつかむか）
3. `src/wrs_algorithm21/config/coordinates.json`・`poses.json`（場所と姿勢の定義）
4. `src/wrs_algorithm21/scripts/wrs_algorithm/util/`（`omni_base.py`＝移動、`whole_body.py`＝アーム、`gripper.py`＝開閉）
5. 必要に応じて `wrs_detector` / `hsr_perception`

## 7. 動かすには

このリポジトリだけでは動きません。次が必要です。

- ROS Noetic、HSR シミュレータ（`wrs_controller21/docker-compose.yml` で GPU 付き Docker として起動する構成）
- 学習済みモデル `src/wrs_detector/checkpoints/id9_model_e50.pth`（約 160MB、**本リポジトリには含まれていません**）
- mmdetection サブモジュール：`git submodule update --init --recursive`

環境が整っていれば：

```bash
cd /workspace && catkin build
rviz -d /workspace/src/wrs_algorithm21/config/wrs_visualize.rviz
/workspace/src/wrs_algorithm21/scripts/start_all.sh   # 認識・検出・メインノードを一括起動
```

## 8. 元リポジトリ

| パッケージ | 元リポジトリ | 元コミット |
|---|---|---|
| `detector_msgs` | git@github.com:keio-smilab25/detector_msgs.git | `c0de8a6` (product) |
| `hsr_perception` | git@github.com:keio-smilab25/hsr_perception.git | `aac234f` (product) |
| `wrs_algorithm21` | git@github.com:keio-smilab25/wrs_algorithm21.git | `73f7d21` (product) |
| `wrs_controller21` | git@github.com:keio-smilab25/wrs_controller21.git | `38dc196` (product) |
| `wrs_detector` | git@github.com:keio-smilab25/wrs_detector.git | `591f6db` (product) |

`build/` `devel/` `logs/` は含みません。
