## API 용어 설명

<details markdown="1">
<summary>API 용어 설명</summary>

|용어|설명|
|------|---|
|plateAppearance|타석수|
|totalAppearance|전체타석|
|totalHit|전체안타|
|totalOut|전체아웃|
|average|현재 타자의 평균 타율|
|history|현재 타자의 볼카운트|
|totalScore|각 팀의 총점수|
|plates|1루, 2루, 3루|
|"1"|스트라이크|
|"2"|볼|
|"3"|안타|
|"4"|아웃|
|display|전광판|
|role, where, location|홈 or 어웨이|
|when|초(top) or 말(bottom)|
|defense|팀이 수비인지 아닌지|

</details>

## 변경된 api

<details markdown="1">
<summary>팀선택 화면 요청</summary>

- GET http://15.164.34.6/api/mock/teams

```
{
    "status": "200",
    "matchId" : 1,
    "data": [
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        },
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        },
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        },
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        },
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        },
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        },
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        },
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        },
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        },
        {
            "id": 1,
            "name": "삼성",
            "logoUrl": "http://naver.com",
            "userEmail": null,
            "selected": null,
            "location": null
        }
    ]
}
```

</details>


<details markdown="1">
<summary>사용자 팀 선택</summary>

## 사용자 팀 선택 시

- 요청 : GET http://15.164.34.6/api/mock/{matchId}/{teamId}
    - ex) GET http://15.164.34.6/api/mock/1/1
- 응답 : 

- Home
```
{
    "status": "200",
    "team": {
        "id": 1,
        "name": "삼성",
        "logoUrl": "www.naver.com",
        "userEmail": "guswns1659@gmail.com",
        "selected": "true",
        "location": "HOME"
    }
}
```

- Away
```
{
    "status": "200",
    "team": {
        "id": 1,
        "name": "한화",
        "logoUrl": "www.nate.com",
        "userEmail": "guswns1659@gmail.com",
        "selected": "true",
        "location": "AWAY"
    }
}
```

</details>

<details markdown="1">
<summary>처음 게임 화면 요청 시 </summary>

## 처음 게임 화면 요청 시 

- 요청 : GET http://15.164.34.6/api/mock/first 
- 응답 : 

```
{
    "status": "200",
    "userWhere": "HOME",
    "matchInfo": {
        "currentInning": "1",
        "when": "TOP"
    },
    "defense": "true",
    "defenseTeam": {
        "teamName": "삼성",
        "totalScore": "0",
        "location": "HOME",
        "pitcher": {
            "name": "최동원",
            "count": "0"
        },
        "batter": null
    },
    "attackTeam": {
        "teamName": "LG",
        "totalScore": "0",
        "location": "AWAY",
        "pitcher": null,
        "batter": [
            {
                "name": "트라웃",
                "plateAppearance": "0",
                "hit": "0",
                "order": "1",
                "history": [
                    "0",
                    "0",
                    "0"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "0",
                "hit": "0",
                "order": "2",
                "history": [
                    "0",
                    "0",
                    "0"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "0",
                "hit": "0",
                "order": "3",
                "history": [
                    "0",
                    "0",
                    "0"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "0",
                "hit": "0",
                "order": "4",
                "history": [
                    "0",
                    "0",
                    "0"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "0",
                "hit": "0",
                "order": "5",
                "history": [
                    "0",
                    "0",
                    "0"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "0",
                "hit": "0",
                "order": "6",
                "history": [
                    "0",
                    "0",
                    "0"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "0",
                "hit": "0",
                "order": "7",
                "history": [
                    "0",
                    "0",
                    "0"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "0",
                "hit": "0",
                "order": "8",
                "history": [
                    "0",
                    "0",
                    "0"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "0",
                "hit": "0",
                "order": "9",
                "history": [
                    "0",
                    "0",
                    "0"
                ]
            }
        ]
    },
    "ballCount": {
        "strike": "0",
        "ball": "0",
        "out": "0"
    },
    "plates": {
        "baseFirst": "1",
        "baseSecond": "2",
        "baseThird": "3"
    },
    "display": [
        {
            "teamName": "삼성",
            "location": "AWAY",
            "totalScore": "0",
            "inningScore": [
                "0",
                "0",
                "0",
                "0",
                "0",
                "0",
                "0",
                "0",
                "0"
            ]
        },
        {
            "teamName": "한화",
            "location": "HOME",
            "totalScore": "0",
            "inningScore": [
                "0",
                "0",
                "0",
                "0",
                "0",
                "0",
                "0",
                "0",
                "0"
            ]
        }
    ]
}
```

</details>

<details markdown="1">
<summary>이후 게임 화면 요청 시 </summary>

- 요청 : GET http://15.164.34.6/api/mock/{innning}/{when}
    - ex) GET http://15.164.34.6/api/mock/2/TOP
    - ex) GET http://15.164.34.6/api/mock/2/BOTTOM
- 응답 : 

```
{
    "status": "200",
    "userWhere": "HOME",
    "matchInfo": {
        "currentInning": "2",
        "when": "TOP"
    },
    "defense": "true",
    "defenseTeam": {
        "teamName": "삼성",
        "totalScore": "5",
        "location": "HOME",
        "pitcher": {
            "name": "최동원",
            "count": "45"
        },
        "batter": null
    },
    "attackTeam": {
        "teamName": "LG",
        "totalScore": "5",
        "location": "AWAY",
        "pitcher": null,
        "batter": [
            {
                "name": "트라웃",
                "plateAppearance": "1",
                "hit": "1",
                "order": "1",
                "history": [
                    "1",
                    "2",
                    "1"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "1",
                "hit": "1",
                "order": "2",
                "history": [
                    "1",
                    "2",
                    "1"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "1",
                "hit": "1",
                "order": "3",
                "history": [
                    "1",
                    "2",
                    "1"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "1",
                "hit": "1",
                "order": "4",
                "history": [
                    "1",
                    "2",
                    "1"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "1",
                "hit": "1",
                "order": "5",
                "history": [
                    "1",
                    "2",
                    "1"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "1",
                "hit": "1",
                "order": "6",
                "history": [
                    "1",
                    "2",
                    "1"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "1",
                "hit": "1",
                "order": "7",
                "history": [
                    "1",
                    "2",
                    "1"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "1",
                "hit": "1",
                "order": "8",
                "history": [
                    "1",
                    "2",
                    "1"
                ]
            },
            {
                "name": "트라웃",
                "plateAppearance": "1",
                "hit": "1",
                "order": "9",
                "history": [
                    "1",
                    "2",
                    "1"
                ]
            }
        ]
    },
    "ballCount": {
        "strike": "1",
        "ball": "2",
        "out": "1"
    },
    "plates": {
        "baseFirst": "1",
        "baseSecond": "0",
        "baseThird": "1"
    },
    "display": [
        {
            "teamName": "삼성",
            "location": "AWAY",
            "totalScore": "5",
            "inningScore": [
                "1",
                "2",
                "2",
                "0",
                "0",
                "0",
                "0",
                "0",
                "0"
            ]
        },
        {
            "teamName": "한화",
            "location": "HOME",
            "totalScore": "5",
            "inningScore": [
                "2",
                "2",
                "1",
                "0",
                "0",
                "0",
                "0",
                "0",
                "0"
            ]
        }
    ]
}
```

</details>

<details markdown="1">
<summary>players 요청</summary>

- 요청 : GET http://15.164.34.6/api/mock/players
- 응답 : 

```
{
   "status":"200",
   "data":[
      {
         "teamName":"삼성",
         "totalAppearance":"4",
         "totalHit":"5",
         "totalOut":"3",
         "players":[
            {
               "name":"트라웃",
               "plateAppearance":"1",
               "hit":"2",
               "out":"1",
               "average":"1.000"
            },
            {
               "name":"이대호",
               "plateAppearance":"1",
               "hit":"2",
               "out":"1",
               "average":"1.000"
            }
         ]
      },
      {
         "teamName":"LG",
         "totalAppearance":"4",
         "totalHit":"5",
         "totalOut":"3",
         "players":[
            {
               "name":"정근우",
               "plateAppearance":"1",
               "hit":"2",
               "out":"1",
               "average":"1.000"
            },
            {
               "name":"이대호",
               "plateAppearance":"1",
               "hit":"2",
               "out":"1",
               "average":"1.000"
            }
         ]
      }
   ]
}
```

</details>


<details markdown="1">
<summary>로그인 로직</summary>

- 유저가 로그인 버튼 클릭
- 깃허브 로그인 페이지로 이동 
- 유저가 깃허브 로그인 성공 시 깃허브가 아래 URL로 redirect 시킴. 

```
http://15.164.34.6/api/github/oauth/callback?code=fjkdafkjash2312
```

- 클라이언트 개발자는 위 url의 code를 잡은 뒤 아래 URL로 요청.

```
POST http://15.164.34.6/api/github/oauth
```

- 리퀘스트 바디 

```
{ "code" : "fjkdafkjash2312"}
```

- 서버는 받은 code로 깃허브와 소통해서 유저의 email 정보를 가져온다.
- 서버는 유저의 email 정보를 cookie에 담고 Header에 "location" : "http://15.164.34.6/"로 담아서 클라이언트에 전달. 
</details>
