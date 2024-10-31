# 정기후원
- 프로세스 : 후원자가 후원아동 프로필로 이동 -> 프로필에 정기후원하기 버튼 클릭 -> 후원금액 설정(모달) -> 결제 정보 등록 -> 최초 결제 및 빌링키 등록

- 토스페이먼츠 정기결제 API를 활용하여 빌링키 발급
- 빌링키 DB에 저장 후 결제일 때마다 가져와서 결제
- node-cron 패키지로 매월 결제 기능 구현
- Express로 백엔드 구현 및 Axios로 HTTP 통신

### Code
<details>
  <summary>빌링키 생성 client</summary>

  ```javascript
  const requestBillingAuth = async () => {
    if (!payment || !user || !userProfile) return;
    if (+price < 10000)
      return setPriceErrorMsg("최소 후원금액이 10,000₩ 입니다");
    await payment.requestBillingAuth({
      method: "CARD",
      successUrl:
        window.location.origin +
        `/regular-sponsorship/billing/${recipientId}/${price}`,
      failUrl: window.location.origin + "/regular-sponsorship/fail",
      customerEmail: user.email,
      customerName: userProfile.nickname,
    });
  };

  const handleChangePrice: ComponentProps<"input">["onChange"] = (e) => {
    const newPriceValue = e.target.value;
    setPrice(newPriceValue);
  };

  useEffect(() => {
    (async () => {
      try {
        if (!currentUser) return;

        const tossPayments = await loadTossPayments(clientKey!);

        const payment = tossPayments.payment({
          customerKey: currentUser.userId,
        });

        setPayment(payment);
      } catch (error) {
        console.error("Error fetching payment:", error);
      }
    })();
  }, [currentUser]);
  ```
</details>

<details>
  <summary>빌링키 생성 server</summary>

  ```javascript
// 빌링키 발급
app.post("/issue-billing-key", (req, res) => {
  const { customerKey, authKey, price, recipientId } = req.body;

  fetch(`https://api.tosspayments.com/v1/billing/authorizations/issue`, {
    method: "POST",
    headers: {
      Authorization: encryptedApiSecretKey,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      customerKey,
      authKey,
    }),
  }).then(async function (response) {
    const result = await response.json();
    console.log(result);

    if (!response.ok) {
      res.status(response.status).json(result);

      return;
    }

    const sponsorShipId = crypto.randomUUID();
    const insertData = {
      sponsorShipId,
      price,
      recipientId,
      sponsorId: customerKey,
      billingKey: result.billingKey,
      isTermination: false,
    };
    const { error: insertError } = await supabase
      .from("sponsorShip")
      .insert(insertData);
    if (insertError) throw new Error("supabase insert error");

    const { error: selectError, data } = await supabase
      .from("userProfiles")
      .select("nickname, email")
      .eq("userId", customerKey)
      .single();

    if (selectError) throw new Error("supabase select error");
    console.log("userProfile: ", data);

    const orderId = crypto.randomUUID();
    const orderName = `나비: ${data.nickname}님의 정기후원`;
    const requestData = {
      customerKey,
      amount: +price,
      orderId,
      orderName,
      customerEmail: data.email,
      customerName: data.nickname,
    };

    const paymentRes = await fetch(
      `https://api.tosspayments.com/v1/billing/${result.billingKey}`,
      {
        method: "POST",
        headers: {
          Authorization: encryptedApiSecretKey,
          "Content-Type": "application/json",
        },
        body: JSON.stringify(requestData),
      }
    );
    const json = await paymentRes.json();
    console.log("json: ", json);

    const insertLogData = {
      orderName,
      sponsorShipId,
      amount: price,
    };
    const { error: insertLogError } = await supabase
      .from("sponsorShipOrder")
      .insert(insertLogData);

    if (insertLogError) {
      console.log("insertLogError: ", insertLogError);
      throw new Error("supabase log insert error");
    }

    const responseData = {
      card: json.card,
      amount: json.totalAmount,
      approvedAt: json.approvedAt,
      orderId,
      orderName,
    };

    res.status(response.status).json(responseData);
  });
});
  ```
</details>

<details>
  <summary>정기 결제 Server</summary>

  ```javascript
cron.schedule("0 0 1 * *", () => {
  (async function () {
    const response = await supabase
      .from("sponsorShip")
      .select(
        "sponsorShipId, sponsorId, price, billingKey, userProfiles!sponsorShip_sponsorId_fkey(nickname, email)"
      )
      .eq("isTermination", false);
    console.log(response);
    if (response.error) {
      throw new Error(response.error);
    }
    console.log("sponsors: ", response.data);

    response.data.forEach(async (data) => {
      const orderId = crypto.randomUUID();
      const sponsorShipId = data.sponsorShipId;
      const customerKey = data.sponsorId;
      const billingKey = data.billingKey;
      const price = +data.price;
      const orderName = `나비: ${data.userProfiles.nickname}님의 정기후원`;

      const requestData = {
        customerKey,
        amount: price,
        orderId,
        orderName: orderName,
        customerEmail: data.userProfiles.email,
        customerName: data.userProfiles.nickname,
      };

      const paymentRes = await fetch(
        `https://api.tosspayments.com/v1/billing/${billingKey}`,
        {
          method: "POST",
          headers: {
            Authorization: encryptedApiSecretKey,
            "Content-Type": "application/json",
          },
          body: JSON.stringify(requestData),
        }
      );
      const json = await paymentRes.json();

      console.log("json: ", json);
      const insertLogData = {
        orderName,
        sponsorShipId,
        amount: price,
      };
      console.log("insertLogData:", insertLogData);
      const { error: insertLogError } = await supabase
        .from("sponsorShipOrder")
        .insert(insertLogData);

      if (insertLogError) {
        console.log("insertLogError: ", insertLogError);
        throw new Error("supabase log insert error");
      }
    });
  })();
});
  ```
</details>


# 후원 기금 모금
- 8개 영역 기금으로 구분 (건강, 교육, 노동, 사회참여, 안전, 주거, 환경)
- 후원 모금액을 모달로 설정
- 토스페이먼츠 결제위젯 API를 활용해 결제창 표시 및 결제 정보 설정

### Code
<details>
  <summary>후원 기금 결제 client</summary>

  ```javascript
  useEffect(() => {
    async function fetchPaymentWidgets() {
      try {
        const tossPayments = await loadTossPayments(clientKey!);

        const widgets = tossPayments.widgets({
          customerKey: currentUser!.userId,
        });

        setWidgets(widgets);
      } catch (error) {
        console.error("Error fetching payment widget:", error);
      }
    }

    fetchPaymentWidgets();
  }, [currentUser]);

  useEffect(() => {
    async function renderPaymentWidgets() {
      if (widgets == null) {
        return;
      }
      await widgets.setAmount(amount);

      await widgets.renderPaymentMethods({
        selector: "#payment-method",
        variantKey: "DEFAULT",
      });

      await widgets.renderAgreement({
        selector: "#agreement",
        variantKey: "AGREEMENT",
      });

      setReady(true);
    }

    renderPaymentWidgets();
  }, [widgets]);
  ```
</details>

<details>
  <summary>후원 기금 결제 server</summary>

  ```javascript
// 결제 승인
app.post("/confirm", function (req, res) {
  const { paymentKey, orderId, amount, domain, userId } = req.body;

  fetch("https://api.tosspayments.com/v1/payments/confirm", {
    method: "POST",
    headers: {
      Authorization: encryptedSecretKey,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      orderId: orderId,
      amount: amount,
      paymentKey: paymentKey,
    }),
  }).then(async function (response) {
    const result = await response.json();
    console.log(result);

    if (!response.ok) {
      res.status(response.status).json(result);

      return;
    }

    const insertFundData = { domain, amount, sponsorId: userId };
    const { error } = await supabase.from("funds").insert(insertFundData);

    if (error) throw new Error(error.message);

    res.status(response.status).json(result);
  });
});
  ```
</details>


### Views
<details>
  <summary>영역 선택 페이지</summary>

  ![영역 선택 페이지](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Funds/funds.png)
</details>

<details>
  <summary>모금액 모달</summary>

  ![모금액 지정 모달](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Funds/fund-modal.png)
</details>


<details>
  <summary>결제창</summary>

  ![후원기금모금 결제창](https://github.com/Nabi-06/Nabi/blob/develop/ScreenShots/Views/Funds/fund-payment.png)
</details>