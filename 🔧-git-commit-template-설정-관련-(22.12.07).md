Editing 🔧 git commit template 설정 관련 (22.12.07)
****
![image](https://user-images.githubusercontent.com/89332480/206255539-da9ca002-50cb-42cb-9c5f-4e34942b3ed3.png)

### `git commit` 까지만 터미널에 입력하면, 커밋 메시지 컨벤션을 볼 수 있어야 했지만, 모든 팀원들이 템플릿을 확인할 수 없었다.

### 현재 파일 경로의 최상단에 `.gitmessage.txt` 파일만 등록하면 설정이 되는 건 줄 알았지만, 그렇지 않았다.

### 팀원들은 커밋 메시지가 입력되지 않았을 때 기본적으로 나오는 vi, vim 화면에서 강제종료 등을 통해 git flow 협업 관련 실습시간이 지체되었다.

## 모두 같은 템플릿을 보기 위해서는 `git config --global commit.template .gitmessage.txt` 까지 입력해주어야 해결된다.

### 이후 `git config --list` 를 입력하면,

<img width="442" alt="스크린샷 2022-12-08 오전 2 59 27" src="https://user-images.githubusercontent.com/89332480/206260264-e0a5d3cb-1a78-43a8-9f22-66dad3a0d3a9.png">

### 커밋 템플릿이 제대로 설정되었는지 확인할 수 있다.

<hr>

### 에러가 발생하고 나서 vi, vim 화면에서의 강제종료, 스테이징 된 파일들에 대한 관리가 이루어지지 않아 아래와 같은 에러가 발생하였다.

![image](https://user-images.githubusercontent.com/89332480/206258700-3ab3c868-bb52-484e-81e8-f51c1c6235bf.png)

### 파일이 스테이징 되었을 때, 임시저장되는 파일을 삭제해야 하는 번거로움이 생기게 되었다.

### 추가로, 스테이징 된 항목들을 되돌리는 방법은, `git reset HEAD` 이며, 스테이징 되었던 상황이 취소된다.


---
****
![image](https://user-images.githubusercontent.com/89332480/206255539-da9ca002-50cb-42cb-9c5f-4e34942b3ed3.png)

### `git commit` 까지만 터미널에 입력하면, 커밋 메시지 컨벤션을 볼 수 있어야 했지만, 모든 팀원들이 템플릿을 확인할 수 없었다.

### 현재 파일 경로의 최상단에 `.gitmessage.txt` 파일만 등록하면 설정이 되는 건 줄 알았지만, 그렇지 않았다.

### 팀원들은 커밋 메시지가 입력되지 않았을 때 기본적으로 나오는 vi, vim 화면에서 강제종료 등을 통해 git flow 협업 관련 실습시간이 지체되었다.

## 모두 같은 템플릿을 보기 위해서는 `git config --global commit.template .gitmessage.txt` 까지 입력해주어야 해결된다.

### 이후 `git config --list` 를 입력하면,

<img width="442" alt="스크린샷 2022-12-08 오전 2 59 27" src="https://user-images.githubusercontent.com/89332480/206260264-e0a5d3cb-1a78-43a8-9f22-66dad3a0d3a9.png">

### 커밋 템플릿이 제대로 설정되었는지 확인할 수 있다.

<hr>

### 에러가 발생하고 나서 vi, vim 화면에서의 강제종료, 스테이징 된 파일들에 대한 관리가 이루어지지 않아 아래와 같은 에러가 발생하였다.

![image](https://user-images.githubusercontent.com/89332480/206258700-3ab3c868-bb52-484e-81e8-f51c1c6235bf.png)

### 파일이 스테이징 되었을 때, 임시저장되는 파일을 삭제해야 하는 번거로움이 생기게 되었다.

### 추가로, 스테이징 된 항목들을 되돌리는 방법은, `git reset HEAD` 이며, 스테이징 되었던 상황이 취소된다.

