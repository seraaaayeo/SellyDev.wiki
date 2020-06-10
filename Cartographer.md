### topic remap

```
<remap from="/zed2/zed_node/odom" to="/odom" />
```
* 경로 : workspace/catkin_ws/src/zed-ros-wrapper/zed-wrapper/launch/zed2.launch
* 이유 : zed 카메라에서 publish하는 토픽은 zed2/zed_node/odom인 반면 cartographer에서 subscribe하는 토픽은 odom이기 때문에 odometry 정보 사용을 위해서 **반드시** remap을 해줘야 함.

### cartographer odometry 사용 설정

```
options = {
  ...
  tracking_frame = "base_link",
  published_frame = "base_link",
  odom_frame = "odom",
  ..
  use_odometry = true,
 ...
}
```
* 경로 : workspace/catkin_ws/src/x2_cartographer/carto_mapper/config/x2.lua
* use_odomery **true** 설정하기
* tf 변환 이슈 해결을 못해서 우선 뭐를 base_link인지 base_frame인지로 바꿔뒀는데 뭐였는지 기억이 안 남........
* 2D SLAM에선 IMU data는 써도 안 써도 상관 없다하니 쓰지 않았음.

