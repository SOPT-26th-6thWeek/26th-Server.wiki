| 메소드 | 경로               | 설명     |
| ------ | ------------------ | -------- |
| GET    | /home/:category | 해당 카테고리 상품리스트 조회|

## Request Query

| key  | 설명    | 타입   | 비고     |
| ---- | ------- | ------ | -------- |
| category| 조회 카테고리 | String | NOT-NULL, "furniture" 사용하세요~ |

## Response

### < Success >

```json
{
    "status": 204,
    "success": true,
    "message": "상품리스트 조회 성공",
    "data": [
    {
              "name" : "가구이름", 
              "content" : "내용",
              "like" : 1,
              "image" : "https://user-images.githubusercontent.com/61861809/83473063-ad391a00-a4c3-11ea-9187-cb3d5fd1c1d8.png",
              "subProduct" : [
                  {
                      "d_name" : "옵션1 가구이름",
                      "d_price" : 23000,
                      "d_sale" : "옵션1 할인율",
                      "d_image" : "{옵션1 url}"
                  },
                  {
                      "d_name" : "옵션1 가구이름",
                      "d_price" : 23000,
                      "d_sale" : "옵션1 할인율",
                      "d_image" : "{옵션1 url}"
                  }
              ]           
    }
    ]
}
```

#### ㅤ

### < Fail >


- 데이터 누락 

```json
{
    "status": 400,
    "success": false,
    "message": "조회에 실패했습니다."
}
```

### ㅤ