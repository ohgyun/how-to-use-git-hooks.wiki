## 깃훅?
- 깃훅이 뭔지
  - https://git-scm.com/book/ko/v1/Git%EB%A7%9E%EC%B6%A4-Git-%ED%9B%85
  - 클라이언트 훅 / 서버 훅

## 클라이언트 훅
- 어떻게 적용하면 되는지
  - pre-commit 파일 생성 & 실행권한
  - echo & exit 1
  - 다른 언어로 구현하기 (Node.js / Python / Ruby / Java)
  - 디렉토리로 적용하기
- 실제로 어떤 것들을 써왔는지
  - prepare-commit-msg: 이슈 번호 넣기
  - pre-commit: 변경 파일 린트 수행
  - post-commit: 커밋한 해시 복사
  - pre-push: 특정 브랜치 제외, 변경 파일 테스트 수행
- 어떻게 공유하면 좋을지
  - git template (http://git-template.readthedocs.io/en/latest/)
    - 템플릿 리파지터리를 공유해야 함
  - 프로젝트에 두고 심볼릭 링크로 공유

## 서버 훅 (at 깃헙)
- pre-receive / post-receive: 깃헙 관리자만 허용
- 웹훅 설정


