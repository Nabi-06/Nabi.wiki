## 알림
- supabase의 realtime 시스템을 활용해 알림 기능 구현
- 새로운 알림 생성 시 알림 버튼에 빨간색 원 표시
- 새로운 알림을 읽었거나, 모두 읽은 상태일 경우 빨간색 원 제거
- 알림 목록을 zustand를 활용해 전역 변수로 관리
 
- 알림 이벤트
  - 타 사용자로부터의 채팅 알림
  - 후원자의 무상식사 지원 알림 ( 후원아동에게만 알림 )
  - 정기 결제 알림 ( 후원자에게만 알림 )
  - 정기 결연 등록 알림 ( 해당 사용자들에게만 알림 )

### Code
<details>
  <summary>receive notify</summary>

  ```javascript

  useEffect(() => {
    supabase
      .channel("freeMeals")
      .on(
        "postgres_changes",
        { event: "INSERT", schema: "public", table: "freeMeals" },
        async (payload) => {
          console.log("FreeMeals Table Change received!", payload);

          const { data: user } = await supabase.auth.getUser();

          if (!user) return;

          const profile = await clientApi.profiles.getProfileByUserId(
            user.user?.id!
          );

          if (!profile) return;

          if (profile.role !== "recipient") return;

          const storeId = payload.new.storeId;
          const storeData = await clientApi.storeData.getStoreDataByStoreId(
            storeId
          );

          const title = "새로운 무상식사 글 알림";
          const content = `${
            storeData.brandName.length < 6
              ? storeData.brandName
              : storeData.brandName.slice(0, 5) + "..."
          }의 점주분께서 무상식사를 제공하시겠다고 하십니다`;
          const url = `/free-meals/map?lat=${storeData.lat}&lng=${storeData.lng}&brandName=${storeData.brandName}`;
          const notifiedAt = dayjs(payload.commit_timestamp).format(
            "YYYY-MM-DD HH:mm:ss"
          );

          const notify: Notify = {
            title,
            content,
            url,
            notifiedAt,
          };
          addNotify(notify);
          setIsCheckedNotifyList(false);
        }
      )
      .subscribe();
  }, []);

  useEffect(() => {
    supabase
      .channel("chats")
      .on(
        "postgres_changes",
        { event: "INSERT", schema: "public", table: "chats" },
        async (payload) => {
          console.log("Chats Table Change received!", payload);

          const from = payload.new.from;
          const to = payload.new.to;

          const { data: user } = await supabase.auth.getUser();

          if (!user) return;
          if (user.user?.id !== to) return;

          console.log("received chat !");

          const sendUser = await clientApi.profiles.getProfileByUserId(to);

          const title = "새로운 채팅 알림";
          const content = `${sendUser?.nickname}님께서 채팅메시지를 보내셨습니다`;
          const url = `/chats?showChatUserId=${from}`;
          const notifiedAt = dayjs(payload.commit_timestamp).format(
            "YYYY-MM-DD HH:mm:ss"
          );

          const notify: Notify = {
            title,
            content,
            url,
            notifiedAt,
          };
          addNotify(notify);
          setIsCheckedNotifyList(false);
        }
      )
      .subscribe();
  }, []);

  useEffect(() => {
    supabase
      .channel("sponsorShipOrder")
      .on(
        "postgres_changes",
        { event: "INSERT", schema: "public", table: "sponsorShipOrder" },
        async (payload) => {
          console.log("sponsorship order Table Change received!", payload);
          const sponsorShipId = payload.new.sponsorShipId;
          const sponsorShipData =
            await clientApi.sponsorShip.getSponsorShipBySponsorShipId(
              sponsorShipId
            );
          const { data: user } = await supabase.auth.getUser();

          if (!user) return;
          if (user.user?.id !== sponsorShipData.sponsorId) return;

          const recipientId = sponsorShipData.recipientId;
          const recipientProfile = await clientApi.profiles.getProfileByUserId(
            recipientId
          );

          const title = "정기후원 결제 알림";
          const content = `${
            recipientProfile!.nickname.length < 6
              ? recipientProfile?.nickname
              : recipientProfile?.nickname.slice(0, 5) + "..."
          }님을 위한 정기후원 결제가 완료되었습니다`;
          const url = "/";
          const notifiedAt = dayjs(payload.commit_timestamp).format(
            "YYYY-MM-DD HH:mm:ss"
          );

          const notify: Notify = {
            title,
            content,
            url,
            notifiedAt,
          };
          console.log("notify: ", notify);
          addNotify(notify);
          setIsCheckedNotifyList(false);
        }
      )
      .subscribe();
  }, []);

  useEffect(() => {
    supabase
      .channel("sponsorShip")
      .on(
        "postgres_changes",
        { event: "INSERT", schema: "public", table: "sponsorShip" },
        async (payload) => {
          console.log("sponsorship Table Change received!", payload);

          const recipientId = payload.new.recipientId;

          const { data: user } = await supabase.auth.getUser();

          if (!user) return;

          if (recipientId !== user.user?.id) return;

          const sponsorId = payload.new.sponsorId;
          const sponsorProfile = await clientApi.profiles.getProfileByUserId(
            sponsorId
          );

          const title = "새로운 정기 결연 등록";
          const content = `${sponsorProfile?.nickname}님께서 당신에게 정기후원을 하기로 결정하셨습니다`;
          const url = "/";
          const notifiedAt = dayjs(payload.commit_timestamp).format(
            "YYYY-MM-DD HH:mm:ss"
          );

          const notify: Notify = {
            title,
            content,
            url,
            notifiedAt,
          };
          addNotify(notify);
          setIsCheckedNotifyList(false);
        }
      )
      .subscribe();
  }, []);
  ```
</details>

### Views
<details>
  <summary>알림</summary>

  ![알림](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Notify/notifylist.png)
</details>


<details>
  <summary>읽지 않은 알림</summary>

  ![읽지않은 알림](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Notify/enabled-notify.png)
</details>