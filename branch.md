이 곳 그리고 포크한 repository의 base(기본) 브랜치는 `main` branch예요.  
보통 기본 브랜치에서 바로바로 문서작업을 하기 보다는, 브랜치를 여러 개 만들어서 작업한 다음 괜찮다고 생각되면 포크한 곳, 나중에는 원본의 기본 브랜치로 작업한 내용을 넘겨줍니다. 브랜치가 많으면 복잡하니까 쓰지 않는 브랜치는 바로바로 삭제해주는 것이 좋아요.  
여기서는 브랜치와 관련된 git 명령어 몇 개를 소개하겠습니다.

1. 현재 작업하고 있는 브랜치 확인하기
```bash
$ git branch
```
2. 새로운 branch 생성하기
```bash
$ git branch [브랜치 이름]
```
3. 다른 branch로 이동하기
```bash
$ git checkout [브랜치 이름]
```
4. branch 삭제하기
```bash
git branch -d [브랜치 이름]
```
예를 들어, `develop`이라는 이름의 branch를 새로 만들기 위해서는
```bash
$ git branch develop
```
`develop` branch로 이동하려면
```bash
$ git checkout develop
```
`main` branch로 이동하려면
```bash
$ git checkout main
```

**:bulb: Tip) 새로운 branch를 생성하고 생성한 branch로 이동하기**  
2, 3의 작업을 한번에 하는 명령어
```bash
$ git checkout -b [브랜치 이름]
```
