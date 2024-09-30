# 택배사 목록 조회하기

## 1.create or manage credentials를 클릭합니다.  
> <img width="346" alt="스크린샷 2024-09-30 오후 6 04 31" src="https://github.com/user-attachments/assets/fe784876-4b55-4229-b4f4-93e1a12e05ef">

## 2.create or impoort credentials를 클릭합니다.  
> <img width="805" alt="스크린샷 2024-09-30 오후 6 04 54" src="https://github.com/user-attachments/assets/aee05ede-2733-4e7e-b1be-b6410e04f3f1">

## 3.정보를 입력 후 create project & credentials를 클릭합니다.  
> <img width="882" alt="스크린샷 2024-09-30 오후 6 15 28" src="https://github.com/user-attachments/assets/31285782-dead-4590-96d6-830172a0cc65">

## 4.프로젝트 선택후 client id와 client secret 을 발급받고 ok를 클릭합니다.
> <img width="1391" alt="스크린샷 2024-09-30 오후 6 19 39" src="https://github.com/user-attachments/assets/129b5561-bce2-40fb-a16a-445546169734">

## 5.키를 넘겨주기위해 application.yml에 추가해줍니다.
```yml
tracker:
  api:
    clientId: ENC(3dBsCnZpPcy321kKPLvMe6Qc4jjDzAUCEV+Lh7S9rV5G+rVblhqqFA==)
    clientSecret: ENC(JzcYeS/4NGvQXQJ2sLkM10jhexgmqy8epGh4Rgc39iNZKIPZvEOm1UwPAHDeK8rTByuY3k5IncrOekj9oREzUQ==)
```

## 6.헤더에 api키를 넘겨주기 위해 서비스에 clientId와 clientSecret을 선언 후 값을 할당해준다.
```java
@Value("${tracker.api.clientId}")
private String clientId;

@Value("${tracker.api.clientSecret}")
private String clientSecret;
```

## 7.값을 넘기기 위한 메서드를 작성한다.
```java
public String getAuthHeader() {
		return "TRACKQL-API-KEY " + clientId + ":" + clientSecret;
	}
```

## 8.controller를 통해 api키를 넘겨준다.
```java
@GetMapping("/tracking/getAuthHeader")
	public ResponseEntity<Map<String, String>> getAuthHeader() {
		Map<String, String> response = new HashMap<>();
		response.put("authHeader", deliveryService.getAuthHeader());
		return ResponseEntity.ok(response);
	}
```

## 9.js파일에 키값을 가져오는 함수를 작성한다.
```javascript
function getCredentials() {
    return $.ajax({
        url: "/tracking/getAuthHeader",
        method: "GET",
        dataType: "json",
    }).then(response => {
        return response.authHeader;
    }).fail((jqXHR, textStatus, errorThrown) => {
        throw new Error('Credentials 가져오기 오류');
    });
}
```

## 10.헤더를 headers에 담고 택배사 목록을 가져온다.
```javascript
function fetchCarriers() {
    if (isLoading || !hasNextPage) return;
    isLoading = true;

    getCredentials().then(authHeader => {
        return $.ajax({
            url: "https://apis.tracker.delivery/graphql",
            method: "POST",
            contentType: "application/json",
            headers: {
                "Authorization": authHeader
            },
            data: JSON.stringify({
                query: `query CarrierList($after: String) {
                                        carriers(first: 50, after: $after) {
                                            pageInfo {
                                                hasNextPage
                                                endCursor
                                            }
                                            edges {
                                                node {
                                                    id
                                                    name
                                                }
                                            }
                                        }
                                    }`,
                variables: {
                    after: after
                }
            }),
            success: function (response) {
                console.log('응답 데이터:', response);
                let carriers = response.data.carriers.edges;
                let pageInfo = response.data.carriers.pageInfo;
                hasNextPage = pageInfo.hasNextPage;
                after = pageInfo.endCursor;

                // id가 'kr'로 시작하는 항목만 필터링
                let filteredCarriers = carriers.filter(edge => edge.node.id.startsWith('kr'));
                populateDropdown(filteredCarriers);

                // 만약 다음 페이지가 있다면 계속 로드
                if (hasNextPage) {
                    fetchCarriers();
                }
            },
            error: function (xhr) {
                console.error('데이터 가져오기 오류:', xhr);
            },
            complete: function () {
                isLoading = false;
            }
        });
    }).catch(error => {
        console.error('Credentials 가져오기 오류:', error);
    });
}
```

## 11.그러면 kr로 시작하는 코드값을 가진 택배사를 보여준다.
<img width="408" alt="스크린샷 2024-09-30 오후 6 47 58" src="https://github.com/user-attachments/assets/df7615ef-d7c9-40aa-8dcd-106cfc485dd7">

