# robotics

catkin ワークスペース（`src/` 以下に ROS パッケージ）。

| パッケージ | 元リポジトリ | 元コミット |
|---|---|---|
| `detector_msgs` | git@github.com:keio-smilab25/detector_msgs.git | `c0de8a6` (product) |
| `hsr_perception` | git@github.com:keio-smilab25/hsr_perception.git | `aac234f` (product) |
| `wrs_algorithm21` | git@github.com:keio-smilab25/wrs_algorithm21.git | `73f7d21` (product) |
| `wrs_controller21` | git@github.com:keio-smilab25/wrs_controller21.git | `38dc196` (product) |
| `wrs_detector` | git@github.com:keio-smilab25/wrs_detector.git | `591f6db` (product) |

`build/` `devel/` `logs/` と `wrs_detector/checkpoints/*.pth`（モデル重み）は含みません。
mmdetection はサブモジュールです: `git submodule update --init --recursive`
