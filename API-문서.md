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
|where|홈 or 어웨이|

</details>

## 팀 선택 화면 요청

<details markdown="1">
<summary>팀선택 화면 요청</summary>

- GET http://15.164.34.6/api/mock/teams

```
{
   "status":200,
   "data":[
      {
         "id":1,
         "name":"삼성",
         "image":"http://naver.com"
      },
      {
         "id":2,
         "name":"LG",
         "image":"http://naver.com"
      },
      {
         "id":3,
         "name":"두산",
         "image":"http://naver.com"
      },
      
      중략 ... 
      
      {
         "id":10,
         "name":"KT",
         "image":"http://naver.com"
      }
   ]
}
```

</details>

## Pitch 시 요청

<details markdown="1">
<summary>pitch 요청</summary>


- GET http://15.164.34.6/api/mock/pitch

```
{
   "status":"200",
   "data":[
      {
         "teamName":"삼성",
         "totalScore":"3",
         "where":"HOME",
         "pitcher":{
            "name":"최동원",
            "count":"34"
         }
      },
      {
         "teamName":"LG",
         "totalScore":"4",
         "where":"AWAY",
         "batter":[
            {
               "name":"트라웃",
               "plateAppearance":"1",
               "hit":"2",
               "order":"3",
               "history":[
                  "1",
                  "1",
                  "3"
               ]
            },
            {
               "name":"이대호",
               "plateAppearance":"1",
               "hit":"2",
               "order":"4",
               "history":[
                  "1",
                  "2",
                  "3"
               ]
            }
         ]
      },
      {
         "ballCount":{
            "strike":2,
            "ball":3,
            "out":1
         }
      },
      {
         "plates":{
            "baseFirst":"1",
            "baseSecond":"0",
            "baseThird":"1"
         }
      },
      {
         "display":[
            {
               "team1":"삼성",
               "where":"AWAY",
               "totalScore" : "13",
               "inningScore":[
                  "1",
                  "2",
                  "3",
                  "4",
                  "5",
                  "6",
                  "7",
                  "8",
                  "9"
               ]
            },
            {
               "team1":"한화",
               "where":"HOME",
               "totalScore" : "13",
               "inningScore":[
                  "1",
                  "2",
                  "3",
                  "4",
                  "5",
                  "6",
                  "7",
                  "8",
                  "9"
               ]
            }
         ]
      }
   ]
}
```

</details>


## 선수 목록 요청

<details markdown="1">
<summary>players 요청</summary>

- GET http://15.164.34.6/api/mock/players

```
{
   "status":"200",
   "data":[
      {
         "team1":"삼성",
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
         "team1":"LG",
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