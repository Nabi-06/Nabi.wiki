## 회원가입
- 이메일, 비밀번호, 닉네임을 작성 후 회원가입 진행
- supabase의 auth 테이블과 별개로 userProfiles 테이블에 이메일과 닉네임을 삽입
- 회원가입 성공 시 Session 생성 및 메인페이지로 이동

### Code
<details>
  <summary>SignUp Hook</summary>
  
```javascript
interface InitialErrMsgs {
  email: string | null;
  password: string | null;
  nickname: string | null;
}
const initialErrMsgs = {
  email: null,
  password: null,
  nickname: null,
};

type SignUpFormEvent = CustomFormEvent<{
  email: HTMLInputElement;
  password: HTMLInputElement;
  nickname: HTMLInputElement;
}>;

type SignUpHookProps = Role;

function useSignUp(role: SignUpHookProps) {
  const router = useRouter();
  const [errMsgs, setErrMsgs] = useState<InitialErrMsgs>(initialErrMsgs);
  const [nickname, setNickname] = useState<string | null>(null);
  const [email, setEmail] = useState<string | null>(null);
  const addToast = useToastStore((state) => state.addToast);
  const setCurrentUser = useAuthStore((state) => state.setCurrentUser);

  const { mutate: signUp } = useMutation({
    mutationFn: (userInfo: UserInfo) => clientApi.auth.signUp(userInfo),
    onSuccess: (userData) => {
      console.log("success: ", userData.user!.id);

      if (!nickname) return throwErrMsgs("nickname", "닉네임을 입력해주세요");
      if (!email) return throwErrMsgs("email", "이메일을 입력해주세요");

      const userId = userData.user!.id;

      const insertProfileData: TablesInsert<"userProfiles"> = {
        userId,
        nickname,
        email,
        role,
      };
      insertProfile(insertProfileData);
    },
    onError: (...arg) => {
      const id = crypto.randomUUID();
      const title = "회원가입 실패";
      const content = "회원가입에 실패하였습니다";
      const type = "fail";
      const toast: ToastType = {
        id,
        title,
        content,
        type,
      };
      addToast(toast);
      console.log("sign up error: ", arg);
    },
  });

  const { mutate: insertProfile } = useMutation({
    mutationFn: (insertProfileData: TablesInsert<"userProfiles">) =>
      clientApi.profiles.insertProfile(insertProfileData),
    onSuccess: (data) => {
      const user = {
        userId: data.userId,
        role: data.role,
      };
      setCurrentUser(user);

      const id = crypto.randomUUID();
      const title = "회원가입 성공";
      const content = "회원가입에 성공하였습니다";
      const type = "success";
      const toast: ToastType = {
        id,
        title,
        content,
        type,
      };
      addToast(toast);
      router.replace("/");
    },
    onError: (...arg) => {
      const id = crypto.randomUUID();
      const title = "회원가입 실패";
      const content = "회원가입에 실패하였습니다";
      const type = "fail";
      const toast: ToastType = {
        id,
        title,
        content,
        type,
      };
      addToast(toast);
      console.log("insert profile error : ", arg);
    },
  });

  const throwErrMsgs = (type: string, message: string) => {
    setErrMsgs((prevErrMsgs) => ({ ...prevErrMsgs, [type]: message }));
  };

  const handleSubmitSignUpForm: ComponentProps<"form">["onSubmit"] = async (
    e: SignUpFormEvent
  ) => {
    e.preventDefault();

    const email = e.target.email.value;
    const password = e.target.password.value;
    const nickname = e.target.nickname.value;

    setErrMsgs(initialErrMsgs);

    if (!email) return throwErrMsgs("email", "이메일을 입력해주세요");
    if (!password) return throwErrMsgs("password", "비밀번호를 입력해주세요");
    if (!nickname) return throwErrMsgs("nickname", "닉네임을 입력해주세요");

    setNickname(nickname);
    setEmail(email);
    const userInfo: UserInfo = {
      email,
      password,
    };

    signUp(userInfo);
  };

  return {
    errMsgs,
    handleSubmitSignUpForm,
  };
}

export default useSignUp;
  ```
</details>

### Views
<details>
  <summary>후원아동 회원가입 페이지</summary>

  ![Recipient SignUp Page](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Auth/SignUpPage-Recipient.png)
</details>

<details>
  <summary>후원자 회원가입 페이지</summary>

  ![Sponsor SignUp Page](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Auth/SignUpPage-Sponsor.png)
</details>

## 로그인
- supabase의 signInWithPassword 함수를 활용해 로그인 검증
- 로그인 성공 시 Session 생성 및 메인페이지로 이동

### Code
<details>
  <summary>LogIn Hook</summary>
  
  ```javascript

interface InitialErrMsgs {
  email: string | null;
  password: string | null;
  global: string | null;
}
const initialErrMsgs = {
  email: null,
  password: null,
  global: null,
};

type LogInFormEvent = CustomFormEvent<{
  email: HTMLInputElement;
  password: HTMLInputElement;
}>;

function useLogIn() {
  const router = useRouter();
  const addToast = useToastStore((state) => state.addToast);
  const [errMsgs, setErrMsgs] = useState<InitialErrMsgs>(initialErrMsgs);
  const setCurrentUser = useAuthStore((state) => state.setCurrentUser);

  const { mutate: logIn } = useMutation({
    mutationFn: (logInData: UserInfo) => clientApi.auth.logIn(logInData),
    onSuccess: async (userId) => {
      const response = await clientApi.profiles.getProfileByUserId(userId);

      const role = response?.role as "sponsor" | "recipient";
      const user = {
        userId,
        role,
      };

      setCurrentUser(user);
      const id = crypto.randomUUID();
      const title = "로그인 성공";
      const content = "로그인에 성공하였습니다";
      const type = "success";
      const toast: ToastType = {
        id,
        title,
        content,
        type,
      };
      addToast(toast);
      router.replace("/");
    },
    onError: (...arg) => {
      setErrMsgs((prevErrMsgs) => ({
        ...prevErrMsgs,
        global: "로그인에 실패하였습니다",
      }));
      const id = crypto.randomUUID();
      const title = "로그인 실패";
      const content = "로그인에 실패하였습니다";
      const type = "fail";
      const toast: ToastType = {
        id,
        title,
        content,
        type,
      };
      addToast(toast);
      console.log("error: ", arg);
    },
  });

  const throwErrMsgs = (type: string, message: string) => {
    setErrMsgs((prevErrMsgs) => ({ ...prevErrMsgs, [type]: message }));
  };

  const handleSubmitLogInForm: ComponentProps<"form">["onSubmit"] = async (
    e: LogInFormEvent
  ) => {
    e.preventDefault();

    setErrMsgs(initialErrMsgs);

    const email = e.target.email.value;
    const password = e.target.password.value;

    if (!email) return throwErrMsgs("email", "이메일을 입력해주세요");
    if (!password) return throwErrMsgs("password", "비밀번호를 입력해주세요");

    const logInData: UserInfo = {
      email,
      password,
    };

    logIn(logInData);
  };

  return {
    errMsgs,
    handleSubmitLogInForm,
  };
}

export default useLogIn;

  ```
</details>


### Views
<details>
  <summary>Log-In Page</summary>

  ![LogIn Page](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Auth/LogInPage.png)
</details>
