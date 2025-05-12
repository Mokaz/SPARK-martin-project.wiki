# (WIP) here are some useful commands for now:
### Terminal 1

cd ~/hydra_ws
srcinstall
ros2 launch hydra_ros uhumans2.launch.yaml

### Terminal 2
ros2 bag play /home/spark/Downloads/uHumans2_office_unpacked/uHumans2_office_s1_00h_v2/uHumans2_office_s1_00h_v2.db3 --clock --qos-profile-overrides-path ~/.tf_overrides.yaml

### Semantic segmentation
ros2 launch semantic_inference_ros closed_set.yaml model_file:=ade20k-efficientvit_seg_l2.onnx