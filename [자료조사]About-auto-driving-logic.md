자율주행차 워크플로우

This is a workflow of auto-driving car

![frame work](https://user-images.githubusercontent.com/50096655/73336764-0e52a600-42b6-11ea-8bb9-f8995a5a4d3d.png)

##  환경감지
![1](https://user-images.githubusercontent.com/50096655/73337477-c03ea200-42b7-11ea-9996-65b24842a444.png)
* 핵심 기술 : object detection & tracking
  - 수집한 센서 정보를 통해 기초 객체 인식 
  - 센서 정보로부터 특징을 추출하여 다음 단계에서 사용할 수 있도록 함.

## 위치 추적
![1](https://user-images.githubusercontent.com/50096655/73337561-efedaa00-42b7-11ea-9b38-6b9c4b54e6de.png)
* 핵심 기술 : SLAM, visual SLAM
  - 분석한 센서 정보와 초기에 입력된 지도 데이터베이스를 비교하여 현재 위치 예상 및 위치 db 업데이트.