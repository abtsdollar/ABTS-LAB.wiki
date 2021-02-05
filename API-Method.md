### RESTful 방식


### http heder 설정

Content-Type = application/json

### http response 결과 메시지 기본 명세

· 모든 RequestBody/ResponseBody 의 데이터 포맷은 Json 형태로 사용한다

· 일부 요청은 RequestBody 를 사용하지 않고 URL Parameter 를 사용한다

| 항목 | 설 명                                          |
| :----: | -------------------------------------------------------------------------------------------------------------------- |
|   rcode   | Application 내에서 정의된 code , 상세 내용은 별도로 정의                 |
|   message   | 단순 메세지 (ex. OK, RPC_ERROR ... ) |
|   result   | 요청에 대한 결과값 |
|   errors   | 에러가 발생한 경우 에러내용을 표시 |