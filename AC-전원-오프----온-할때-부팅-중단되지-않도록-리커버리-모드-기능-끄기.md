참고: https://forum.ethereum.org/discussion/10443/how-to-disable-recovery-mode-in-windows-10

참고: https://howtodic.com/150

1. 윈도우즈 테스크바의 돋보기 아이콘 클릭
1. 검색 창 표시됨
1. 검색 입력창에 "cmd" 입력
1. 검색 창에 표시되는 "명령 프롬프트"에서 마우스 오른쪽 버튼 클릭
1. 팝업 메뉴 표시됨
1. "관리자 권한으로 실행" 부분 클릭
1. "사용자 계정 콘트롤" 창 표시됨
1. "확인" 버튼 클릭
1. "관리자: 명령 프롬프트" 창 표시됨
1. 아래 명령들을 순서대로 입력하고 실행
```
C:\WINDOWS\system32> bcdedit /set bootstatuspolicy ignoreallfailures
C:\WINDOWS\system32> bcdedit /set recoveryenabled No
C:\WINDOWS\system32> bcdedit /set {default} bootstatuspolicy ignoreallfailures
C:\WINDOWS\system32> bcdedit /set {default} recoveryenabled No
```

--- 끝 ---
