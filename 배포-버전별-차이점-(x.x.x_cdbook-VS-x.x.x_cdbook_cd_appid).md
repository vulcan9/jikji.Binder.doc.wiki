Binder 배포 파일은 두가지 이름 형식으로 배포되는데 다음 차이점이 있습니다.
```
배포 파일의 이름 형식 (예) : 
Jik-ji-Binder_0.5.9_cdbook
Jik-ji-Binder_0.5.9_cdbook_cd_appid
```

### x.x.x_cdbook
- `manifest.json` 파일에서 `app-id` 및 실행 폴더 지정할수 있음
- 지정된 `app-id`가 runtime에 적용되기 때문에 쓰기 기능에 제한이 있는 CD에서는 실행되지 않음
- 참고 : [manifest.json 파일에서 새로운 APP ID 지정하기 (xxx_cdbook 버전)](https://github.com/vulcan9/jik-ji-Binder/wiki/manifest.json-%ED%8C%8C%EC%9D%BC%EC%97%90%EC%84%9C-%EC%83%88%EB%A1%9C%EC%9A%B4-APP-ID-%EC%A7%80%EC%A0%95%ED%95%98%EA%B8%B0-(xxx_cdbook-%EB%B2%84%EC%A0%84))

### x.x.x_cdbook_cd_appid
- `app-id`가 기본값으로 `appid`로 설정되어진 상태로 배포됨
- 고정된 `app-id`를 사용하므로 CD에서도 실행 가능함
- appid를 바꾸지 않으면 아이디간 충돌 문제로 실행이 안되는 경우가 생김
- `app-id`를 수정하려면 `app-id`가 적용된 파일들을 수동으로 직접 수정해 주어야함
- 참고 : [Jik ji Binder 새로운 APP ID 지정하기 (xxx_cdbook_cd_appid 버전)](https://github.com/vulcan9/jik-ji-Binder/wiki/Jik%20ji%20Binder%20%EC%83%88%EB%A1%9C%EC%9A%B4%20APP%20ID%20%EC%A7%80%EC%A0%95%ED%95%98%EA%B8%B0%20(xxx_cdbook_cd_appid%20%EB%B2%84%EC%A0%84))