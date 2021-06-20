# Button.js

![image](https://user-images.githubusercontent.com/84571770/122669050-6add9a80-d1f6-11eb-81bb-864fc4a03d53.png)

Button.js 에서는 실제 메모장의 기본 기능인 

"새 메모" 저장" , "수정" , "삭제" 기능을 포함하고 있습니다.

![image](https://user-images.githubusercontent.com/84571770/122671130-2eaf3780-d200-11eb-99d4-e5046d96f36b.png)

새 메모, 취소는 react router로 페이지를 이동하는 식으로 동작하여 button에 따로 구현되지 않았습니다.<br/>
save는 editorstate.js에서 window.localStorage에 저장된 title과 content의 값을 읽어와 실제 배열에 반영합니다.
