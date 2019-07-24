## 추가 메모

new – 동적 메모리 할당
ddl.addItem – 시리얼 리스트 불러옴
controlEvent – 뭐 눌렀는지 포트 받아옴

포트 선택을 자동으로 하기 위함
-----------------------------------
serialEvent - 
trim – 왼쪽 정렬
숫자가 문자일 수도 있음 – float 형 변환
배터리 4 값 – 직선 거리
         
          protocol – 헤더, 종류, 길이, data

cansat -----------base station

------------------------------------------
그림 그리기
SVG 파일 다운 – 원하는 그림
-PShape 변수 생성, 그림 지정, draw

색깔 바꾸려면 disableStyle 필요 – 기존 검정색 없애기?
---------------------------------

수동 포트 선택

import processing.serial.*;
Serial myPort:

void setupSerial90{

   String[] port_name = Serial.list();
   println(port_name);
   myPort = new Serial(this, 115200);
   myPort.bufferUntil(‘\n’);

}