# MemoProject

이번 프로젝트의 메인.js 입니다.

![image](https://user-images.githubusercontent.com/84571770/122669358-e3912680-d1f7-11eb-87a4-c7d852037821.png)

위 와 같은 여러 import 등을 사용했고,

![image](https://user-images.githubusercontent.com/84571770/122670360-ad09da80-d1fc-11eb-9752-b15f3b520f3d.png)

이렇게 메인페이지가 구성돼 있습니다.

여기서 가장 핵심은 Firebase를 통한 DB 연동입니다.

![image](https://user-images.githubusercontent.com/84571770/122670402-dd517900-d1fc-11eb-9ca2-628a5bf329f9.png)

DB를 불러오고 , 또 저장하는 함수 입니다.

위 함수를 이용해서 Memos.js 에 정한 메모지 양식에 맞춰 data를 입력받아
그 data를 json 형태에서 String 변환하여 firebase DB 로 전송하는 과정입니다.

![firebase 색상](https://user-images.githubusercontent.com/84571770/122670654-15a58700-d1fe-11eb-8649-6262d06963a0.png)

이렇게 firebase 내 에 메모DB가 저장됩니다.




