
# Python GitHub 과제

## 1. 과제 개요
- VS Code에서 Python 프로젝트를 생성하고 Git/GitHub을 활용하여 버전 관리 및 저장소 연동을 실습한다.  
- commit 메시지 규칙:  
  - 첫 번째: `ADD: ...`  
  - 이후 기능 추가: `MODIFY: ...`  
  - 코드 수정: `FIX: ...`  

---

## 2. 프로젝트 폴더 구조
```
project_root/
 ├─ src/
 │   └─ app.py
 ├─ doc/
 │   └─ images/
 │       ├─ capture1.png
 │       └─ capture2.png
 └─ README.md
```

---

## 3. 수행 과정
1. **src/app.py 작성 및 첫 commit**
   - commit 메시지: `ADD: app.py`  
   - 기능: [파이썬 파일을 만들어 작성할수 있는 파일을 만들고 커밋을 이용해 만들었음을 알린다. 안에 내용은 print("hi")]  

2. **두 번째 commit**
   - commit 메시지: `MODIFY: ~` 또는 `FIX: ~`  
   - 수정/추가한 내용: [MODIFY:~ 을 커밋 안에 넣으며 print("HELLO")을 작성한다.]  

3. **세 번째 commit**
   - commit 메시지: `MODIFY: ~` 또는 `FIX: ~`  
   - 수정/추가한 내용: [FIX:~ 을 이용하여 커밋하고 print("HELLO!!")라고 수정한뒤 커밋한다.]  

---

## 4. 캡처 이미지
- `capture.png` → commit 완료 상태 화면  
- `capture2.png` → GitHub push → pull 후 VS Code 화면  

예시:  
![첫번째 캡처](doc/images/capture.png)  
![두번째 캡처](doc/images/capture2.png)  

---

## 5. GitHub Repository URL
- URL: [https://github.com/lej2323/project_root.git]  

---

## 6. 느낀 점 (선택 사항)
- 이번 과제를 하면서 배운 점:  vs code를 이용하여 소스트리에서 하던 일을 손 쉽게 처리할 수 있다는 걸 배웠고 PULL,PUSH와 명령어를 이용하여서 Clone하는 방법을 배웠다. 그리고 vs code에서 깃허브로 저장하는 방법도 배웠다.
- Git/GitHub을 활용하며 어려웠던 점:  소스트리랑 연동하면서 어려움을 겪었고 과제 제목을 어떻게 바꾸는지 몰라서 다시 과제를 하는 경우가 많았다. 교수님과 같이 할 때는 잘 따라갔지만 혼자하기 벅찼으며 교수님이 하신 영상이 있으면 더 쉽게 할 수 있겠지만 그리지 못해 어려움이 더 많았던 것 같다.
- 앞으로 더 해보고 싶은 것:  지금은 부족하겠지만 깃으로 더 현장에 많이 사용되는 걸 배웠으면 좋겠다.
