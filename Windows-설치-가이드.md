아래의 설치가이드는 Windows 10에서 테스트하였습니다.

## 목차

1. [환경 세팅](#install-python)
2. [라이브러리 설치](#install-package)
3. [환경 테스트](#test-env)

<a name="install-python"></a>
## 1. 환경 세팅
### VSCODE 설치
VSCODE 홈페이지에 접속해서 윈도우 버전으로 설치합니다. 이 책의 예제를 실행하기 위해 VSCODE가 꼭 필요한 것은 아니지만 최근에 널리 사용되고 있는 도구이기 때문에 설치 가이드에 넣었습니다. 설치 파일을 다운로드 받으면 디폴트 옵션으로 설치하면 됩니다. 
- 홈페이지 링크 : https://code.visualstudio.com/download

<img src="https://user-images.githubusercontent.com/16641054/78870069-7f65c500-7a80-11ea-901b-f806029a47e6.png" width=600>

### GIT 설치
이 책의 예제는 GITHUB에 있습니다. GITHUB에 있는 코드를 로컬로 다운로드 받으려면 GIT을 설치하는 것이 편리합니다. GIT도 마찬가지로 홈페이지로 가서 설치 파일을 다운로드 받고 설치하면 됩니다. 
- 홈페이지 링크 : https://git-scm.com/

<img src="https://user-images.githubusercontent.com/16641054/78870870-cacca300-7a81-11ea-89ae-a7f225f5e5ab.png" width=600>

### 책 예제 다운로드
VSCODE 를 처음 키면 다음과 같은 화면이 나오는데 여기에서 "Clone Repository" 버튼을 클릭하면 원격 저장소에서 코드를 다운로드 받을 수 있습니다. 현재 이 레포지토리의 주소인 "https://github.com/rlcode/reinforcement-learning-kr-v2" 을 입력하면 코드를 다운도르 받고 바로 코드가 들어있는 폴더를 열 수 있습니다.

<img src="https://user-images.githubusercontent.com/16641054/78872172-d0c38380-7a83-11ea-96b7-0244c2961a1e.png" width=600>

### 파이썬 설치
윈도우에서 파이썬을 설치하려면 파이썬 홈페이지에서 다운로드 받아야 합니다. 이 책의 예제는 PYTHON 3.6을 기준으로 세팅이 되었기 때문에 3.6 버전을 설치합니다. 다음 링크에서 설치 파일을 다운로드 받고 파이썬을 설치합니다. 이 가이드에서는 3.6.7 버전의 "Windows x86-64 executable installer" 를 클릭해서 설치 파일을 다운로드 받았습니다. 
- 다운로드 링크 : https://www.python.org/downloads/windows/

파이썬을 설치할 때 다음 사진과 같이 환경 변수에 추가하는 옵션을 체크해야 합니다. 

<img src="https://user-images.githubusercontent.com/16641054/78873130-509e1d80-7a85-11ea-8ed9-257d1a49a966.png" width=600>

<a name="install-package"></a>
## 2. 라이브러리 설치
파이썬을 설치하고 나면 VSCODE 터미널 창에서 python 명령어를 사용할 수 있습니다. 이 책의 예제는 python으로 된 package를 사용합니다. requirements.txt 파일에 어떤 package를 설치해야 하는지 나와있습니다. 다음과 같은 간단한 명령어로 설치할 수 있습니다. 

`pip install -r requirements.txt`

<img src="https://user-images.githubusercontent.com/16641054/78874038-b4751600-7a86-11ea-9844-1a90e0054973.png" width=600>
