# VS code

### ros 실행

* roscore    

### 아두이노 연결 USB포트번호는 유동적

* rosrun rosserial_python serial_node.py  _port:=/dev/ttyUSB0  
포트번호 중복 현상 때문에 라이다가 안 켜지거나 하면 포트번호 1로 바꾸기

### 라이다 실행

* rosrun ydlidar ydlidar_node

### 카토그래퍼 실행

* roslaunch carto_mapper mapper.launch


### 카메라 실행

* rosrun selly camera.py

### 자율 주행 실행

* rosrun selly auto_controller.py

### 수동 조종

* rosrun selly motor.py


# 원격 데스크탑

* 터미널에서  rviz입력(디스플레이 실행)

* rviz에서 토픽 추가 : LaserScan(라이다토픽), image(카메라토픽), map(카토그래퍼)

* LaserScan토픽 디스플레이 설정 : Fixed Frame이 <Laser_frame>, size가 <0.03>



