## 회원가입
- 이메일, 비밀번호, 닉네임을 작성 후 회원가입 진행
- supabase의 auth 테이블과 별개로 userProfiles 테이블에 이메일과 닉네임을 삽입
- 회원가입 성공 시 Session 생성 및 메인페이지로 이동


## 로그인
- supabase의 signInWithPassword 함수를 활용해 로그인 검증
- 로그인 성공 시 Session 생성 및 메인페이지로 이동