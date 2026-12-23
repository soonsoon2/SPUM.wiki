> 이 페이지는 SPUM 1.7.0에서 바뀐 내용입니다. 현재 버전은 [SPUM 1.9.0](https://github.com/soonsoon2/SPUM/wiki/SPUM-190-version-ko-KR)과 [사용법](https://github.com/soonsoon2/SPUM/wiki/How-to-use-SPUM%E2%80%90ko%E2%80%90KR)을 보세요.

SPUM 170 버젼에 대한 업데이트 내용 소개 페이지입니다.


# 스펌 매니저 업데이트

스펌 매니저의 시스템이 확 바뀌었습니다. 
대부분의 오류의 경우 다시 스펌 매니저를 임포트 해주시면 해결이 가능합니다.

​

## 0) 클린인스톨 기능 추가
- 이번 업데이트를 통해서 스펌의 파일 구조, 프리팹 시스템등이 많이 바뀌었습니다. 그래서 170 버젼으로 업데이트하시거나 새로 설치하시는 분들은 다음과 같은 클린 인스톨 팝업을 확인하실 수 있습니다. 가급적 클린 인스톨을 통해서 설치를 해주시길 바랍니다.

![image](https://github.com/user-attachments/assets/e1dd4f93-6760-44c6-a7a3-9ad3b9a07f91)


​
사용중에 패키지를 추가하거나 문제가 있을 경우는 스펌 매니저 오브젝트를 선택후 하단의 Regenerate data & Load Package 를 눌러주시면은 다시 데이터를 제대로 연결 할 수 있습니다.

![image](https://github.com/user-attachments/assets/bb38bb4d-de68-4c58-80dd-5cc1773086ff)


하단 콘솔창에 아래와 같이 디버그가 찍히면 제대로 로드가 된 것입니다.

![image](https://github.com/user-attachments/assets/37de559b-1de4-4c3a-8d94-9eb7fbf9beaf)



​

## 1) 애니메이션 에디터 기능 추가
​
스펌 매니저의 메인 UI가 소폭 변경되었습니다. 가장 중요한 부분은 하단에 Animation State / Animation Preset 이 추가되었습니다.

![image](https://github.com/user-attachments/assets/0c3d06d7-1afc-4de4-a703-cac6e27739b7)

각 스테이트를 눌러보시면 아래와 같이 해당 스테이트에 추가된 클립들을 보실 수 있습니다.

![image](https://github.com/user-attachments/assets/9a2609ab-a977-4476-883c-4de9ee9a0149)

​

Add New Clip 을 선택하면, 아래와 같이 추가가 가능한 클립을 선택할 수 있습니다.

Select 가 선택된 클립들이 해당 스테이트에 추가되어서, 스테이트에 따라서 자신만의 애니메이션 클립들을 추가해서 유닛별 애니메이션을 제어할 수 있게 됩니다.

![image](https://github.com/user-attachments/assets/996e8a03-b890-455e-9f98-7f04eb4ae705)

​

​

## 2) 애니메이션 프리셋 기능 추가

( 일부 환경에서는 제대로 적용이 안되고 있어 패치 예정입니다. )

​이렇게 특정 유닛이나 병과에 대한 애니메이션을 만든 경우 이를 "프리셋" 으로 저장할 수 있습니다.

![image](https://github.com/user-attachments/assets/df16465b-764c-400a-b34a-6f0788a43cfe)

​

Add 버튼을 누르면 새로운 이름으로 프리셋을 만들 수 있습니다.

![image](https://github.com/user-attachments/assets/058ede68-ff3e-4dc5-a6b8-7642e809e783)

여기서, 이름 바꾸기 버튼 ( 작은 파란색 버튼 ) 을 누르면 커스텀 이름 부여가 가능합니다.

엔터키를 눌러야 이 이름이 저장됩니다.


​
![image](https://github.com/user-attachments/assets/37948a83-b6f6-49fa-baad-43218defbe70)


녹색 체크버튼을 누르면 해당 프리셋이 적용됩니다.

![image](https://github.com/user-attachments/assets/80f7cdc6-da00-44bb-99bb-89e941ccd19d)



이 기능을 통해서 타 유닛들에게도 동일한 애니메이션 프리셋을 적용시킬 수 있습니다.

​

​

​

## 3) 프리팹 불러오기 기능 변경

​프리팹 불러오기 창이 디자인이 변경되었습니다. 

기존의 스크롤 방식이 아니라, 페이지 형식으로 변경되어서 유닛이 많아져도 버벅이는 문제개 해결되었습니다.

![image](https://github.com/user-attachments/assets/fa744a45-d3ca-4c4c-8762-021cf5316d1b)




## 4) 프리팹 컨버트 및 프리셋 적용하기 기능

​- 버젼이 맞지않는 프리팹을 로드할 경우 아래와 같은 컨버트 메뉴가 뜨게됩니다.

![image](https://github.com/user-attachments/assets/e0ad6dc8-e98c-4105-a353-f69ed2f03f25)

​

- 아래와 같이 컨버트에 대한 상세 메뉴를 확인할 수 있습니다.

![image](https://github.com/user-attachments/assets/165378b1-8c16-400e-8094-121fb19a65fd)

​

올바르게 컨버트가 된다면 아래와 같이 나오게 됩니다.

![image](https://github.com/user-attachments/assets/af50e91a-d618-4a1a-9d86-94f78d9ec344)

​


## 5) 다수의 유닛 컨버트 혹은 프리셋 적용시키기

하단의 Batch Process Mode 를 누르면 유닛을 선택하거나 전체 선택하고 전체 컨버트를 하거나 프리셋을 적용할 수 있습니다.

![image](https://github.com/user-attachments/assets/f757b830-56ed-4625-9563-bfe3625ab5b6)

​

그럼 아래와 같이 적용이 된 것을 볼 수 있습니다.

(기기 사양에 따라서 다소 시간이 걸릴 수 있습니다. )

​
![image](https://github.com/user-attachments/assets/b4c608eb-b154-4a6e-bb7d-fd4628312d97)



​

​

# 에드온 업데이트


스펌의 에드온의 시스템이 바뀌었습니다. 기존의 패키지 시스템이 삭제되고 리소스 방식으로 변경되었습니다.

올바르게 에드온이 추가되면 아래와 같은 폴더 구조를 갖게 됩니다.

![image](https://github.com/user-attachments/assets/f54c196b-b9c0-4dc3-a6aa-cd88dc7c0ce5)

​

만약 자신만의 에드온을 직접 제작하고 싶다면, 상단의 스펌 메뉴(1.9.0부터는 **Tools > SPUM**)를 활용하시면 됩니다.

​
![image](https://github.com/user-attachments/assets/2b64c905-a81b-453e-bff8-5059272c0dba)


이 기능을 활용하면, 자신만의 에드온을 제작해서 내보내기도 가능합니다.