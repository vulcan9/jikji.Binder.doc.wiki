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
### Application 구별하기 (다중 실행하기)
두개의 App (CD)을 제작했다고 가정했을때 두개의 App이 `client-id`와 `app-id`가 모두 같으면 내용에 상관없이
Jik-ji Binder는 같은 응용프로그램(Application)을 실행하는 것으로 간주하므로 두개의 App중 하나만을 구동시킵니다.<br>
즉, 같은 app-id를 가진 두개의 App은 동시에 실행되지 못합니다.

`app-id`를 지정해 줌으로써 각각의 App이 다른 Application 이라는 것을 알려주어야 합니다.
`app-id`는 대문자, 공백, 특수문자를 제외한 문자열로 지정할 수 있습니다.
```
예) (o) "app-id": "app-001",
    (x) "app-id": "app-ID",
```