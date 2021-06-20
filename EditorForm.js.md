# Editing EditorForm

![image](https://user-images.githubusercontent.com/84571770/122669159-fd7e3980-d1f6-11eb-8869-8f666c45f5f2.png)

에디터 폼에서는 "새 메모" 작성 시 메모를 작성할 수 있는 페이지가 나옵니다.

![image](https://user-images.githubusercontent.com/84571770/122671460-a2057900-d201-11eb-915a-e3b6d8239468.png)


위 코드들을 이용 해 아래와 같이 실제 페이지에서
EDITOR를 사용 할 수 있게 됩니다.

![image](https://user-images.githubusercontent.com/84571770/122671465-a9c51d80-d201-11eb-8432-f78e0fb1feb5.png)

초기에 클릭한 메모의 id값을 가진 정보들을 불러오며, title과 content값을 변경시 window.localStorage에 저장됩니다.
위 기능을 사용하기 위해 수업 중 멘토님에게 추천받은 draft-js를 import 해서 사용했습니다.