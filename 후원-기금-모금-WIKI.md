## 후원 기금 모금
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