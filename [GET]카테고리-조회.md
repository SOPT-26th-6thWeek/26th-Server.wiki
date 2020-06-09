| 메소드 | 경로           | 설명          |
| ------ | -------------- | ------------- |
| GET    | /home/category | 카테고리 조회 |

## Response	

### < Success >

```json
{
    "status": 204,
    "success": true,
    "message": "카테고리 목록을 불러왔습니다.",
    "data" : [
        {
            "categoryIdx": 1,
            "categoryName": "가구"
        },
        {
            "categoryIdx": 2,
            "categoryName": "조명"
        },
        {
            "categoryIdx": 3,
            "categoryName": "패브릭"
        },
        {
            "categoryIdx": 4,
            "categoryName": "리빙"
        },
        {
            "categoryIdx": 5,
            "categoryName": "유아동"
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
    "message": "필요한 값이 없습니다. category"
}
```