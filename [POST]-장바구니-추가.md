### 

| 메소드 | 경로             | 설명                    |
| ------ | ---------------- | ----------------------- |
| POST   | /shoppingbag/add | 선택 제품 장바구니 추가 |

####  

## Request Body

```json
{
  "uid": "iOS",
  "product_idx": 2
}
```

* uid : 사용자 아이디
* product_idx : 추가하려는 제품의 번호


#### ㅤ

## Response

### < Success >

```json
{
    "status": 204,
    "success": true,
    "message": "장바구니 추가 성공"
}
```

#### ㅤ

### < Fail >

- uid가 올바르지 않은 경우

```json
{
    "status": 400,
    "success": false,
    "message": "Id가 잘못되었습니다."
}
```


- 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

- 서버 내부 에러 

```json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러"
}
```

### ㅤ

### ㅤ

### ㅤ