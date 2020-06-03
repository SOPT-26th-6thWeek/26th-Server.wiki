| 메소드 | 경로         | 설명 |
| ------ | ------------ | ---- |
| GET    | /home/banner | 배너 |

## Response	

### < Success >

```json
{
    "status": 204,
    "success": true,
    "message": "배너조회 성공",
    "data" : 
    [
        { 
        "bannerIdx": 0,
  		"title": "단조로운 일상 속 작은 귀여움",
  		"subtitle": "탁상 위 버섯 조명",
  		"image": "https://user-images.githubusercontent.com/61861809/83358528-2004a100-a3af-11ea-8ee5-a92a071641ba.png"
    	},
        { 
        "bannerIdx": 1,
  		"title": "단조로운 일상 속 작은 귀여움",
  		"subtitle": "탁상 위 버섯 조명",
  		"image": "https://user-images.githubusercontent.com/61861809/83358528-2004a100-a3af-11ea-8ee5-a92a071641ba.png"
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
    "message": "필요한 값이 없습니다. banner"
}
```

