### ㅤ

| 메소드 | 경로                     | 설명              |
| ------ | ------------------------ | ----------------- |
| DELETE | /shoppingbag/:productIdx | 장바구니 상품삭제 |


### ㅤ

## Request Query

| Key        | 설명               | 타입 | 비고     |
| ---------- | ------------------ | ---- | -------- |
| productIdx | 삭제할 상품 인덱스 | Int  | NOT-NULL |


#### ㅤ

## Response

### < Success >

```json
{
    "status": 20-,
    "success": true,
    "message": "상품 삭제 성공"
}
```

#### ㅤ

### < Fail >

- 유효한 productIdx가 아닐 경우

```json
{
    "status": 403,
    "success": false,
    "message": "잘못된 요청입니다."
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