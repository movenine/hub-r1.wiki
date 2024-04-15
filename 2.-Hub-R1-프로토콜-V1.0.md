본 자료는 Hub-R1의 운영서버와 디바이스간의 프로토콜 통신규격을 설명한 것으로서, 통신 패킷의 타입은 JSON 형식을 기반으로 쓰여져 있습니다.

# 전송 구성
![](https://lh3.google.com/u/0/d/1y0oqH8SGrlN6zMguemJ-Kssn-wdlfrhL=w1601-h861-iv1)

전송 데이터는 JSON 형식을 따른다.
Database는 JSON 변환이 쉽도록 동일하게 설계한다.


# 패킷 프레임 구조
## Data Format

![](https://lh3.google.com/u/0/d/1-uvtjrnyywzNniC2aIjkWHIl4krtKtMI=w1261-h919-iv1)

*(Option) CheckSum : JSON 전체 데이터에 대한 hash 값임. 

![](https://lh3.google.com/u/0/d/16SjNRlHrWVJb0-cJUHdiIqMpSmjbpWCH=w1601-h861-iv1)

## 데이터 포맷 테이블 (Command)
![](https://lh3.google.com/u/0/d/1DDlAQtfkKvyjGys8532q_V4bd5KqWIoQ=w1601-h861-iv1)
Note (1) id를 hex 값으로 표현한 이유는 클라이언트 hub 보드사이에 ether_type(2byte)를 구분하기 위함

## 응답 포맷 테이블 (Response)
![](https://lh3.google.com/u/0/d/1Y5WpRwS-4ogYM0aBX-_7jUycs5UJERzH=w1601-h861-iv1)

## Database 테이블
![](https://lh3.google.com/u/0/d/1ODzfpdPRvinM00RUtySRNnVLuM2Y8Gsd=w942-h861-iv1)

# 요청 및 응답
## 요청 (setserverid)
설명 : Server(PC) -> Server(Hub) id 설정 (ex 연결된 클라이언트 수 : 3대)
```
{
    "companyid": "cudoled",
    "productinfo": "hub-r1",
    "serverid": 20480,
    “clientnumber”: 0,
    “setserverid”: 1,
    “setpowersave”: 0,
    “gethubinfo”: 0
}

```

### 응답 (setserverid)
클라이언트 연결 개수는 서버모드 hub 보드에 적재된 database 에서 가져옵니다.
단, 서버 및 클라이언트 id가 설정이 되어야 DB에 적재됩니다.
```
{
    "companyid" : "cudoled",
    "productinfo" : "hub-r1",
    "serverid" : 20480,
    “clientnumber” : 0,
    “command” : “setserverid”,
    “serverhubinfo” : 
    {
        “id” : 20480,
        “power” : 1.65,
        “signal” : 1,
        “powerstatus” : 0,
    }
}

```

## 요청 (setpowersave)
설명 : Server(PC) -> Server(Hub) 절전모드 요청 (ex 연결된 클라이언트 수 : 3대)
```
{
    "companyid": "cudoled",
    "productinfo": "hub-r1",
    "serverid": 20480,
    “clientnumber”: 3,
    “setserverid”: 0,
    “setpowersave”: 1,
    “gethubinfo”: 0
}

```

### 응답 (setpowersave)
```
{
    "companyid" : "cudoled",
    "productinfo" : "hub-r1",
    "serverid" : 20480,
    “clientnumber” : 3,
    “command” : “setpowersave”,
    “serverhubinfo” : 
    {
        “id” : 20480,
        “power” : 0,
        “signal” : 1,
        “powerstatus” : 1,
    },
    “clienthubinfo” : 
    [
        {
            “id” : 20481,
            “power” : 0,
            “signal” : 1,
            “powerstatus” : 1
        },
        {
            “id” : 20482,
            “power” : 0,
            “signal” : 1,
            “powerstatus” : 1
        },
        {
            “id” : 20483,
            “power” : 0,
            “signal” : 1,
            “powerstatus” : 1
        }
    ]
}

```

## 요청 (gethubinfo)
설명 : Server(PC) -> Server(Hub) hub 정보 요청 (ex 연결된 클라이언트 수 : 3대)
```
{
    "companyid": "cudoled",
    "productinfo": "hub-r1",
    "serverid": 20480,
    “clientnumber”: 3,
    “setserverid”: 0,
    “setpowersave”: 0,
    “gethubinfo”: 1
}

```


### 응답 (gethubinfo)
```
{
    "companyid" : "cudoled",
    "productinfo" : "hub-r1",
    "serverid" : 20480,
    “clientnumber” : 3,
    “command” : “gethubinfo”,
    “serverhubinfo” : 
    {
        “id” : 20480,
        “power” : 1.65,
        “signal” : 1,
        “powerstatus” : 0,
    },
    “clienthubinfo” : 
    [
        {
            “id” : 20481,
            “power” : 1.75,
            “signal” : 1,
            “powerstatus” : 0
        },
        {
            “id” : 20482,
            “power” : 1.85,
            “signal” : 1,
            “powerstatus” : 0
        },
        {
            “id” : 20483,
            “power” : 1.95,
            “signal” : 1,
            “powerstatus” : 0
        }
    ]
}

```