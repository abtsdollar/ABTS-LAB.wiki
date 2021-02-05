### RESTful 방식


### http heder 설정

Content-Type = application/json

### http response 결과 메시지 기본 명세

· 모든 RequestBody/ResponseBody 의 데이터 포맷은 Json 형태로 사용한다

· 일부 요청은 RequestBody 를 사용하지 않고 URL Parameter 를 사용한다

| Client | Method invocation                                          |
| :----: | ---------------------------------------------------------- |
|   Go   | `bootnode.GetNodes() ([]NodesData, error)`                 |
|  RPC   | {"jsonrpc":"2.0" , "method": "bootnode_getNodes", "id": 1} |