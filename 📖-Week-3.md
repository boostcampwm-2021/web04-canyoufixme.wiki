## 질문 리스트

1. 배포 과정에서 production 시에 필요한 환경변수를 어떻게 관리하는지?
2. 3년 차 개발자 입장에서 어떤 신입개발자가 좋은 개발자인지 개인적인 생각도 궁금합니다!
3. Git flow branch 전략 - `release` vs `main`
    
    추가로 궁금한 점이 생겨서 남깁니다!
    기획 때에 말씀 드렸다시피 Git-flow를 이용하고 있습니다. Git-flow에는 release 브랜치가 있는데 이 브랜치의 역할도 배포용 브랜치로 알고 있고, `main` 브랜치도 배포 코드를 담아놓는 브랜치라고 알고 있어서 저희는 main 브랜치에 배포를 생각하고 진행 중입니다. release 브랜치와 main 브랜치의 역할에 차이가 있을까요?
    
    hotfix는 release에 merge되지 않는다, release는 버전이 붙는다.
    

## 주말

- 일요일에 2시간 정도 투자해서 자동 배포 도전
    - 시간 되는 사람만...(멘토님과의 면담 끝나고 결정)

## 다음 주 계획

- 문제 출제 페이지
    - 문제 출제 페이지 문제 제목, 언어, 레벨 입력 추가
    - 테스트 케이스 에디터 레이아웃 수정
    - API 요청에 사용할 디바운싱 함수 구현
    - 에러 핸들링 및 성공 시 문제 리스트 페이지(`'/'`)로 리다이렉트
- 문제 리스트 페이지 무한 스크롤 구현
    
    [Intersection Observer API - Web API | MDN](https://developer.mozilla.org/ko/docs/Web/API/Intersection_Observer_API)
    
- 문제 채점 API에 대기 큐 적용
    - 대기 큐를 메모리로 관리하느냐, 따로 DB? 외부 자료구조를 통해 관리하느냐
    - 문제 채점 방법
        - 워커 스레드로 처리
            
            [Node.js Worker Threads](https://www.sungikchoi.com/blog/worker-thread/)
            
            - 무한 루프 처리
                
                [aged-water-pk1zf](https://codesandbox.io/s/aged-water-pk1zf?file=/script.js)
                
                [green-water-g48oi](https://codesandbox.io/s/hopeful-goldstine-09ift?file=/src/index.js)
                
        - 채점을 하는 도커 이미지를 만들고, 도커 위에 다수의 컨테이너로 처리
- 3차 목표(상기 기능 다 구현하고 여유가 되면...)
    - 질문 및 답변 게시판 레이아웃 구현
    - CRUD API 개발