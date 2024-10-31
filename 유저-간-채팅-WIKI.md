# 유저 간 채팅
- Socket.io의 Room을 활용해서 프라이빗 채팅 기능 구현
- 프로필페이지에서 유저가 채팅하기 버튼을 클릭했을 경우, rooms 테이블에 row를 생성 (roomId, 사용자, 채팅상대)
- 쿼리스트링으로 화면에 채팅 로그를 보여줄 유저의 아이디를 관리
- 쿼리스트링이 비어있을 경우 최근 대화한 상대의 채팅로그를 보여줌
- 채팅 페이지에 들어와 채팅 로그를 보여줄 때, 채팅로그의 scroll을 최하단으로 이동

### Code
<details>
  <summary>socket.io client</summary>

  ```javascript

  useEffect(() => {
    if (!targetProfile || !userProfile || !socket.connected) return;
    handleScrollAtBottom();
    if (socket.connected) {
      socket.emit(
        "enterRoom",
        user?.userId,
        targetProfile!.userId,
        userProfile!.nickname,
        () => {
          console.log("entered Room");
        }
      );
    }

    socket.on("returnRoomId", (roomId) => {
      setRoomId(roomId);
      queryClient.invalidateQueries({ queryKey: ["rooms"] });
    });

    socket.on("newMessage", (targetUserId) => {
      queryClient.invalidateQueries({
        queryKey: ["chats", { targetUserId }],
      });

      handleScrollAtBottom();
    });

    return () => {
      console.log("leavedRoom");
      socket.off("disconnecting");
    };
  }, [userProfile, targetProfile, socket, chatLogs]);
  ```
</details>

<details>
  <summary>socket.io server</summary>

  ```javascript
wsServer.on("connection", (socket) => {
  socket["nickname"] = "anon";
  socket.onAny((event) => {
    console.log("socket event:", event);
  });
  socket.on("enterRoom", async (userId, targetUserId, nickname, done) => {
    console.log("enter room");
    const query = `and(userAId.eq.${userId},userBId.eq.${targetUserId}),and(userAId.eq.${targetUserId},userBId.eq.${userId})`;
    const { error: selectError, data: roomIdData } = await supabase
      .from("rooms")
      .select("roomId")
      .or(query);
    if (selectError) throw new Error(selectError.message);

    const isExistRoom = roomIdData.length !== 0;
    let roomId;
    console.log("isExistRoom: ", isExistRoom);
    if (!isExistRoom) {
      roomId = crypto.randomUUID();
      const insertData = {
        roomId,
        userAId: targetUserId,
        userBId: userId,
      };
      const { error } = await supabase.from("rooms").insert(insertData);
      if (error) throw new Error(error.message);
    } else {
      roomId = roomIdData[0].roomId;
    }
    console.log("roomId:", roomId);
    socket.join(roomId);
    socket["nickname"] = nickname;
    socket.emit("returnRoomId", roomId);
    done();
  });
  socket.on("newMessage", async (msg, userData, roomId, done) => {
    console.log("socket on newMessage: ", msg, userData, roomId, done);
    const insertData = { ...userData, content: msg, roomId };
    const { error } = await supabase.from("chats").insert(insertData);
    if (error) throw new Error(error.message);
    socket.to(roomId).emit("newMessage", userData.from);
    done();
  });
});
  ```
</details>