launcher.exe 파일과 같은 폴더에 manifest.json을 사용하는 cdbook 배포 버전에 적용되는 내용입니다. <br>
배포된 파일에는 다음과 같이 App 관련 설정이 되어 있습니다.

##### manifest.json 파일 내용
```
{
    "app-folder": "app",
    "app-id": "app-001",
    "client-id": "cdbook"
}
```
### 사용자가 새로운 컨텐츠(App)를 작성하는 방법
1. manifest.json 파일 내용 수정
```
  - "client-id" 는 주어진 값을 사용한다.
  - "app-id" 에 중복되지 않을 새로운 App 아이디를 설정한다.
  - "app-folder" 에 App 폴더 이름을 설정한다.
```
2. App 폴더 (`app-folder`에서 지정한 폴더) 에 Binder 리소스들을 복사한다.
3. App 폴더에 있는 `resource` 폴더에 컨텐츠를 배치한다.
    - `resource` 폴더안의 `config.json` 파일에서 `main` 항목을 수정한다. (처음 보여질 페이지 설정)
4. `launcher.exe` 를 실행하여 테스트 한다.

### Application 구별하기 (다중 실행하기)
두개의 App (CD)을 제작했다고 가정했을때 두개의 App이 `client-id`와 `app-id`가 모두 같으면 내용에 상관없이
Jik-ji Binder는 같은 응용프로그램(Application)을 실행하는 것으로 간주하므로 두개의 App중 하나만을 구동시킵니다.
```
같은 app-id를 가진 두개의 App은 동시에 실행되지 못합니다.
```

`app-id`를 지정해 줌으로써 각각의 App이 다른 Application 이라는 것을 알려주어야 합니다.
`app-id`는 대문자, 한글, 공백, 특수문자를 제외한 문자열로 지정할 수 있습니다.("- _ ." 는 허용)<br>
실행될 app의 고유값으로 중복되지 않을만한 값으로 지정합니다.
```
예) (o) "app-id": "app-001",
    (x) "app-id": "app-ID",
```