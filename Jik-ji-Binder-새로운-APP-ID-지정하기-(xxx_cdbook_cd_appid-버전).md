### 배포된 결과물에서 새로운 APP ID 지정하기

App ID를 바꾸지 않고 단순 복사하여 새로운 App을 만들면 두개의 APP은 동시 실행이 되지 않습니다.

#### 1. Jik-ji-Binder_cdbook_cd_appid 폴더를 복사합니다.

#### 2. 복사된 App의 ID와 새로 지정할 App ID를 다음과 같이 가정하고 다음 3개의 파일을 수정합니다.

```
* 원본 App ID : "appid"
* 수정할 App ID : "new_app_id"
```

##### `app/package.json` 파일 수정

  - name 항목 수정 :
    작업 표시줄에 표시될 이름 (대소문자 상관 없음)

```
예) "name": "appid" --> "name": "NEW APP ID"
```

  appid를 수정하지 않고 name 항목만 변경된 경우 캐시 기능에 의해 적용되지 않아 보일 수 있습니다.
  이때 다음 경로의 폴더를 지우고 다시 실행해 봅니다.

  `[사용자 폴더]/AppData/Local/["NEW APP ID" 으로 바꾸기 전 이름 폴더]`

  - domain 항목의 appid :
  "jikji.binder.cdbook." 문자열 뒤에오는 appid 부분을 원하는 문자열로 치환합니다.

```
사용할 appid는 대문자와 공백, 특수문자는 사용할 수 없습니다.
예) (o) "domain": "jikji.binder.cdbook.appid",
    (x) "domain": "jikji.binder.cdbook.appID",
```

##### `app/js/inject_end.min.js` 파일 수정

   - "appid" 문자열을 "new_app_id"로 치환합니다.

##### `app/js/inject_start.min.js` 파일 수정

   - "appid" 문자열을 "new_app_id"로 치환합니다.

### 패키징된 폴더를 배포할때 (폴더 복사 또는 zip파일 압축해지시) 주의 사항

- 파일 경로가 너무 긴경우 복사되지 않는 현상이 발생할 수 있음 
  (window에서 폴더 생성 depth 제한 때문)
- 이런 경우 파일 복사 또는 압축 해지시 파일 복사 오류 경고창이 뜰수 있음 
  (압축해지시 안뜨는 경우도 있음)
- 결과 적으로 App 구동이 정상적으로 이루어 지지 않음

```
- 해결 : 실행 폴더 경로를 줄이기 위해 드라이브 바로 밑에 폴더를 복사 한다.
```