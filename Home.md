# 브랜치 규칙
feature 브랜치 생성 시 [BE/FE]/feature/#{ISSUE_NUMBER}-FEATURE_NAME 와 같이 브랜치를 생성
예시) [BE/FE]/feature/#1-spring_initializr

prefix : commit message와 유사하게 작성
ex. FE/feature/#86-card_add_in_history


# 커밋 규칙

아래 링크의 컨벤션에 따라 커밋 메시지를 작성

http://karma-runner.github.io/5.0/dev/git-commit-msg.html

예시 : feat: [#1] spring initializr 추가

Commit Template
** 타입 구분

위 링크의 컨벤션에 따라 작업사항을 아래와 같이 구분

feat (new feature for the user, not a new feature for build script)
fix (bug fix for the user, not a fix to a build script)
docs (changes to the documentation)
style (formatting, missing semi colons, etc; no production code change)
refactor (refactoring production code, eg. renaming a variable)
test (adding missing tests, refactoring tests; no production code change)
chore (fix typo; updating grunt tasks etc; no production code change)
build (Commits to build-related files)