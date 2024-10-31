## 토스트
- zustand를 활용해서 toast store를 생성, 어느 화면에서나 표시해야하기 때문에 활성화된 토스트 목록을 전역적으로 관리
- 컴포넌트의 생애주기를 활용해서 토스트의 생성 및 삭제를 관리
- 글 생성, 로그인 및 회원가입 성공 등 사용자 이벤트 발생 시 토스트 표시
- success, fail, default로 상태를 나누어 상태에 따른 토스트 색상 구분

### Code
<details>
  <summary>Toast</summary>

  ```javascript 
  useEffect(() => {
    if (!isMounted) setIsMounted(true);
  }, []);

  useEffect(() => {
    if (isMounted)
      setTimeout(() => {
        setIsShown(true);
      }, 30);
  }, [isMounted]);

  useEffect(() => {
    if (isShown) {
      setTimeout(() => {
        setIsShown(false);
      }, showTime);
    }
  }, [isShown]);

  useEffect(() => {
    if (!isShown && isMounted) {
      setTimeout(() => {
        setIsMounted(false);
      }, duration);

      setTimeout(() => {
        removeToast(toast.id!);
      }, duration + 30);
    }
  }, [isShown]);
  ```
</details>

### Views
<details>
  <summary>성공 토스트</summary>

  ![로그인성공 토스트](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Toast/SuccessToast.png)
</details>

<details>
  <summary>실패 토스트</summary>

  ![로그인실패 토스트](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Toast/FailedToast.png)
</details>