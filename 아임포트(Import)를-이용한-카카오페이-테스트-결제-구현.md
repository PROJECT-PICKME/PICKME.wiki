# 아임포트(Import)를 이용한 카카오페이 테스트 결제 구현

> *우리팀은 포인트 충전 기능을 통해 현금을 포인트로 전환하고, 이를 공매 입찰에 사용하기 위해 결제 기능이 필요했다. <br>
찾아보니 포트원(아임포트)이라는 회사에서 결제 연동 기능을 지원해준다는 것을 알게 되었고 이를 이용해 결제 기능을 구현해보았다.*
> 


***
<br>
<aside>

💡‘`포트원`’은 PG(Payment Gateway)결제 연동 서비스를 지원해주는 사이트이고,

이전에는 아임포트라는 이름으로 서비스 되다가 최근에 포트원이라는 이름으로 서비스 중이다.

참고로 카카오페이를 이용한 테스트 결제 이외에 다른 PG사와 연동하기 위해서는 사업자 등록번호가 필요하고, 

몇 주간의 승인 기간이 필요하기 때문에 우리팀은 테스트 결제만을 구현하기로 하였다.

</aside>
<br>

## **포트원(아임포트) 연동하기**

1. 포트원 계정 생성
2. 포트원 결제 연동에서 연동하고자 하는 PG사 설정
3. 프론트에서 결제기능 연동하기
4. 백엔드에서 결제기능 구현하기
5. 실제 구현 화면 
<br>

### 1. 포트원 계정 생성

먼저 포트원 연동을 위해서는 계정이 필요하기 때문에 회원가입을 해준다.

https://portone.io/korea/ko

회원가입을 해준 뒤에, 로그인을 한다.<br>
<img width="448" alt="스크린샷 2024-09-30 오후 3 31 46" src="https://github.com/user-attachments/assets/363b9179-4d6f-433c-ab05-8e05f4f6ba9e">


로그인을 하면 대시보드가 보인다.<br>
<img width="1792" alt="스크린샷 2024-09-30 오후 3 27 09" src="https://github.com/user-attachments/assets/1673d6cf-6f75-436e-9507-5b97962b96d9">

<br>

### **2. 결제 연동(PG사 설정)**

왼쪽 사이드바에 있는 결제 연동 → 연동 정보 클릭<br>
<img width="229" alt="스크린샷 2024-09-30 오후 3 42 49" src="https://github.com/user-attachments/assets/3c72e8ba-de07-4aa9-b151-7ca6e889e3ab">


채널 추가 버튼을 누른 뒤에 아래처럼 설정해 주고 다음 버튼을 누른다.<br>
<img width="967" alt="스크린샷 2024-09-30 오후 3 42 16" src="https://github.com/user-attachments/assets/b98fd294-123e-4520-9247-d3fae839106c">


마지막으로 이렇게 설정해 주고 저장 버튼을 누르면 끝!<br>
<img width="560" alt="스크린샷 2024-09-30 오후 3 44 22" src="https://github.com/user-attachments/assets/ca00f762-83be-45d6-96c2-8840c99ff57a">

<br>

### **3. 프론트에서 결제기능 연동하기**

html과 javascript를 통해 결제창을 연동해주는 작업이 필요하다.

연동기능을 사용하기 위해서는 포트원에서 제공하는 라이브러리를 추가해줘야 한다.

```html
<!-- iamport -->
    <script src="https://cdn.iamport.kr/v1/iamport.js"></script>
    <script type="text/javascript" src="https://code.jquery.com/jquery-1.12.4.min.js"></script>
    <script type="text/javascript" src="https://cdn.iamport.kr/js/iamport.payment-1.2.0.js"></script>
```

충전하기 버튼을 누르면 결제창이 뜨도록 만들기 위해 버튼을 만들어준다.

```html
<button id="chargeButton">충전</button>
```

충전하기 버튼 클릭 시 동작하는 코드이다.

IMP.request_pay를 사용하기 위해 부여받은 고유한 가맹점 식별코드를 사용하여 IMP.init("가맹점식별코드")를 해줘야 한다.

가맹점 식별 코드는 마찬가지로 결제 연동 → 연동 정보에서 식별코드, API Keys 탭에서 확인 가능하다.<br>
<img width="1790" alt="스크린샷 2024-09-30 오후 3 58 29" src="https://github.com/user-attachments/assets/00ac1092-46db-4eee-950d-68bf7f385ed9">




```jsx
$(document).ready(function() {
    var IMP = window.IMP;
    IMP.init("가맹점식별코드");   // 가맹점 식별코드 입력

    // 충전하기 버튼 클릭 시 동작
    $('#chargeButton').on('click', function() {
        const selectedAmount = parseInt($('input[name="chargeAmount"]:checked').val());

        IMP.request_pay({
                pg: "kakaopay.TC0ONETIME",
                pay_method: "card",
                merchant_uid: 'merchant_' + new Date().getTime(),
                name: "Pick Me",
                amount: selectedAmount,
                buyer_email: 'test@naver.com',
                buyer_name: 'test',
                buyer_tel: '010-1234-5678',
                buyer_addr: '서울특별시',
                buyer_postcode: '123-456',
            },
            function(response) {
                if (response.success) {
                    const request = {
                        impUid: response.imp_uid,
                        point: selectedAmount,
                        userId: userId
                    };
                    $.ajax({
                        url: "/charge/complete", // 서버의 결제 완료 처리 URL
                        method: "POST",
                        data: JSON.stringify(request),
                        contentType: "application/json",

                        success: function(data) {
                            alert("결제가 성공적으로 완료되었습니다.");
                            location.href = '/user/charge';
                        },
                        error: function(error) {
                            alert("결제 처리 중 오류가 발생했습니다.");
                        }
                    });
                } else {
                    alert("결제에 실패했습니다: " + response.error_msg);
                }
            });
    });
});

```

결제창이 뜨는 것 뿐만 아니라 서버로 데이터를 전송해 충전 정보를 DB에 저장시키기 위해 ajax를 사용해서 정보를 전송한다.

<br>

### 4. 백엔드에서 결제기능 구현하기

```java
@PostMapping("/complete")
	public BaseResponse<?> complete(@RequestBody ChargeRequest request) throws IamportResponseException, IOException {
		chargeService.charge(request);

		return BaseResponse.ok("결제가 성공적으로 완료되었습니다.");
	}
```

서버에서 데이터를 받으면 `IamportClient` 를 통해 유효성을 검증하고,

충전 데이터를 DB에 저장하고,

유저DB의 포인트 정보를 업데이트 한다.

```java
@Transactional
public void charge(ChargeRequest request) throws IamportResponseException, IOException {
		IamportResponse<Payment> paymentResponse = iamportClient.paymentByImpUid(request.getImpUid());
		Payment payment = paymentResponse.getResponse();

		if (isNotEqualsAmount(payment.getAmount(), request.getPoint())) {
			throw new IllegalArgumentException("결제 금액이 일치하지 않습니다.");
		}

		updateUserPoint(request.getUserId(), request.getPoint());
	}
```

마지막으로 모든 과정에 성공하면 클라이언트로 성공 메시지를 전송한다.
<br><br><br>

### 5. 실제 구현 화면

충전 포인트 선택 후 충전 버튼을 클릭하면<br>
<img width="693" alt="스크린샷 2024-09-30 오후 4 21 03" src="https://github.com/user-attachments/assets/4a517d3c-9a81-4c11-a086-90a86d39273a">


결제창이 나타난다.<br>
<img width="537" alt="스크린샷 2024-09-30 오후 4 21 31" src="https://github.com/user-attachments/assets/39d996e4-7081-4a99-a389-29f727b31b75">


그리고 휴대폰으로 QR 스캔 후에 결제를 진행하면 된다!<br>
<img width="710" alt="스크린샷 2024-09-30 오후 4 45 55" src="https://github.com/user-attachments/assets/a7f40595-a514-49aa-9fd1-58ae62f1c220">


결제가 성공한 모습을 볼 수 있다!<br>
<img width="742" alt="스크린샷 2024-09-30 오후 4 22 53" src="https://github.com/user-attachments/assets/4d6dcbe7-8814-4803-aa49-a4904885e658">

