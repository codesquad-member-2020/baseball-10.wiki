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
|role, where|홈 or 어웨이|
|when, location|초(top) or 말(bottom)|
|defense|팀이 수비인지 아닌지|

</details>

## 변경된 api

<details markdown="1">
<summary>팀 선택 화면 요청</summary>

- 요청 : 
    - Mock : GET http://15.164.34.6/api/mock/teams
    - Real : GET http://15.164.34.6/api/teams

- 응답

```
{
    "status": "200",
    "matchId": 1,
    "data": [
        {
            "id": 1,
            "name": "두산베어스",
            "logoUrl": "https://i.ibb.co/F7fd0RQ/bears.png",
            "userEmail": null,
            "selected": null,
            "role": null
        },
        {
            "id": 2,
            "name": "키움히어로즈",
            "logoUrl": "https://i.ibb.co/4dyWvQq/kiwoom.png",
            "userEmail": null,
            "selected": null,
            "role": null
        },
        {
            "id": 3,
            "name": "SK와이번즈",
            "logoUrl": "https://i.ibb.co/344YxmC/wyvenrs.png",
            "userEmail": null,
            "selected": null,
            "role": null
        },
        {
            "id": 4,
            "name": "LG트윈스",
            "logoUrl": "https://i.ibb.co/zSY3jwm/twins.png",
            "userEmail": null,
            "selected": null,
            "role": null
        },
        {
            "id": 5,
            "name": "NC다이노스",
            "logoUrl": "https://i.ibb.co/cvYqtKz/dinos.png",
            "userEmail": null,
            "selected": null,
            "role": null
        },
        {
            "id": 6,
            "name": "KT위즈",
            "logoUrl": "https://i.ibb.co/7tb918h/wiz.png",
            "userEmail": null,
            "selected": null,
            "role": null
        },
        {
            "id": 7,
            "name": "KIA타이거즈",
            "logoUrl": "https://i.ibb.co/jf3K5fh/tigers.png",
            "userEmail": null,
            "selected": null,
            "role": null
        },
        {
            "id": 8,
            "name": "삼성라이온즈",
            "logoUrl": "https://i.ibb.co/fCXS31Z/lions.png",
            "userEmail": null,
            "selected": null,
            "role": null
        },
        {
            "id": 9,
            "name": "한화이글스",
            "logoUrl": "https://i.ibb.co/2kf9GF1/eagles.png",
            "userEmail": null,
            "selected": null,
            "role": null
        },
        {
            "id": 10,
            "name": "롯데자이언츠",
            "logoUrl": "https://i.ibb.co/yRrsp5g/giants.png",
            "userEmail": null,
            "selected": null,
            "role": null
        }
    ]
}
```

</details>


<details markdown="1">
<summary>사용자 팀 선택</summary>

## 사용자 팀 선택 시

- 요청 : 
    - Mock : GET http://15.164.34.6/api/mock/{matchId}/{teamId}
    - Real : GET http://15.164.34.6/api/{matchId}/{teamId}
    - ex) GET http://15.164.34.6/api/mock/1/1
- 응답 : 

- Home
```
{
    "status": "200",
    "team": {
        "id": 1,
        "name": "두산베어스",
        "logoUrl": "https://i.ibb.co/F7fd0RQ/bears.png",
        "userEmail": "guswns1659@gmail.com",
        "selected": "true",
        "role": "HOME"
    }
}
```

- Away
```
{
    "status": "200",
    "team": {
        "id": 1,
        "name": "두산베어스",
        "logoUrl": "https://i.ibb.co/F7fd0RQ/bears.png",
        "userEmail": "zmdk1127@naver.com",
        "selected": "true",
        "role": "AWAY"
    }
}
```

</details>

<details markdown="1">
<summary>Pitch 로직이 없고 데이터만 가져오는 요청 시 </summary>

## Pitch 로직이 없고 데이터만 가져오는 요청 시 

- 요청 : 
    - Mock : GET http://15.164.34.6/api/mock/lastest
    - Real : GET http://15.164.34.6/api/{matchId}/lastest
- 응답 : 

```
{
    "status": "200",
    "userWhere": "AWAY",
    "matchInfo": {
        "currentInning": "1",
        "when": "TOP"
    },
    "isRunning": "false",
    "isScore": "false",
    "defense": "false",
    "defenseTeam": {
        "teamName": "두산베어스",
        "totalScore": "0",
        "role": "HOME",
        "pitcher": {
            "name": "두재호",
            "count": "0"
        },
        "batter": null
    },
    "attackTeam": {
        "teamName": "키움히어로즈",
        "totalScore": "0",
        "role": "AWAY",
        "pitcher": null,
        "batter": [
            {
                "name": "키르난데스",
                "plateAppearance": "0",
                "hit": "0",
                "order": "1",
                "history": []
            },
            {
                "name": "키재호",
                "plateAppearance": "0",
                "hit": "0",
                "order": "9",
                "history": []
            },
            {
                "name": "키주환",
                "plateAppearance": "0",
                "hit": "0",
                "order": "8",
                "history": []
            }
        ]
    },
    "ballCount": {
        "strike": "0",
        "ball": "0",
        "out": "0"
    },
    "plates": {
        "baseFirst": "0",
        "baseSecond": "0",
        "baseThird": "0"
    },
    "display": [
        {
            "teamName": "키움히어로즈",
            "role": "AWAY",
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
                "0",
                "0",
                "0",
                "0"
            ]
        },
        {
            "teamName": "두산베어스",
            "role": "HOME",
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
<summary>Pitch 요청 시 </summary>

- 요청 : 
    - Mock : GET http://15.164.34.6/api/mock/{innning}/{when}
    - Real : GET http://15.164.34.6/api/{matchId}/{innning}/{when}
        - ex) GET http://15.164.34.6/api/mock/2/TOP
        - ex) GET http://15.164.34.6/api/1/2/BOTTOM
- 응답 : 

```
{
    "status": "200",
    "userWhere": "HOME",
    "matchInfo": {
        "currentInning": "2",
        "when": "TOP"
    },
    "isRunning" : "true",
    "isScore" : "true",
    "defense": "true",
    "defenseTeam": {
        "teamName": "삼성",
        "totalScore": "5",
        "role": "HOME",
        "pitcher": {
            "name": "최동원",
            "count": "45"
        },
        "batter": null
    },
    "attackTeam": {
        "teamName": "LG",
        "totalScore": "5",
        "role": "AWAY",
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
            "role": "AWAY",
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
            "role": "HOME",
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

- 요청 : 
    - Mock : GET http://15.164.34.6/api/mock/players
    - Real : GET http://15.164.34.6/api/{matchId}/players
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
- 서버는 redirect된 url을 잡아서 code로 깃허브에 accessToken을 요청한다. 
- accessToken으로 유저의 이메일을 받는다. 
- 유저의 이메일을 Cookie에 담아서 전달한다. 

```
{ "userEmail" : "guswns1659@gmail.com"}
```
 
</details>

<details markdown="1">
<summary>게임 시작 확인 요청</summary>

- 요청 :
    - GET ~/{matchId}/loading
- 응답 : 

```
{
   "start":"true",
   "firstTeam":{
      "name":"두산베어스",
      "logoUrl":"www.naver.com"
   },
   "secondTeam":{
      "name":"키움히어로즈",
      "logoUrl":"www.naver.com"
   }
}
```
</details>