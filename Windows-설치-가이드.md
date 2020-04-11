아래의 설치가이드는 Windows 10에서 테스트하였습니다.

## 목차

1. [환경 세팅](#set-env)
2. [라이브러리 설치](#install-package)
3. [환경 테스트](#test-env)

<a name="set-env"></a>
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
파이썬을 설치하는 방법은 여러가지가 있습니다. 아나콘다는 파이썬을 단순히 설치하는 것이 아니라 파이썬 개발환경을 원활하게 관리할 수 있게 해줍니다. 이 책의 예제만을 위한 파이썬 환경을 만들기 위해 이 책에서는 아나콘다를 통해 파이썬을 설치합니다. 아나콘다는 홈페이지를 통해 설치할 수 있습니다. 홈페이지에서 윈도우 버전의 설치 프로그램을 다운로드 받아서 아나콘다를 설치합니다.
- 홈페이지 링크 : https://www.anaconda.com/distribution/

<img src="https://user-images.githubusercontent.com/16641054/78867787-a9b58380-7a7c-11ea-887a-fd39a522b960.png" width=600>


<a name="install-package"></a>
## 2. 라이브러리 설치
### VSCODE 파이썬 인터프리터 설정
VSCODE 내부에서 터미널을 사용할 수 있는데 이 터미널에서 사용할 python 인터프리터를 설정할 수 있습니다. 이 가이드에서는 아나콘다를 설치했기 때문에 아나콘다의 python 인터프리터를 선택해서 설정해야 합니다. VSCode에서 python 인터프리터를 설정하는 방법은 다음 페이지에 잘 나와있습니다. Ctrl + Shift + p를 누르면 Command Palette라는 것에 접근할 수 있습니다.
- 링크 : https://code.visualstudio.com/docs/python/environments

Command Palette에서 "python : select interpreter" 를 입력해서 python 인터프리터를 설정하는 화면으로 이동합니다. 
<img src="https://user-images.githubusercontent.com/16641054/79035327-62ec9880-7bf8-11ea-94b6-a0ba85052010.png" width=600>

화면에서 여러 python 인터프리터가 나올 수 있는데 그 중에서 위에서 설치한 아나콘다의 python 인터프리터를 선택합니다.
<img src="https://user-images.githubusercontent.com/16641054/79035374-dc848680-7bf8-11ea-89db-d5161747c1b9.png" width=600>

### 아나콘다 파이썬 환경 생성
Python 인터프리터를 설정하고 나면 터미널에서 아나콘다의 파이썬을 사용할 수 있습니다. 아나콘다의 장점은 바로 특정 파이썬의 버전에 맞는 환경을 생성할 수 있다는 점에 있습니다. 다음 터미널 창에서와 찾이 아나콘다의 환경을 생성합니다. 아나콘다를 통해 환경을 생성하는 명령어는 다음과 같습니다. 임시로 'rlenv'라는 이름으로 환경을 만들겠습니다. 

```
conda create -n rlenv python=3.6
```

<img src="https://user-images.githubusercontent.com/16641054/79035414-4dc43980-7bf9-11ea-8bb9-7bc304e8285e.png" width=600>

### 파이썬 패키지 설치
이 책의 예제는 파이썬으로 된 패키지를 사용합니다. requirements.txt 파일에 어떤 패키지를 설치해야 하는지 나와있습니다. 다음과 같은 간단한 명령어로 설치할 수 있습니다. 

```
pip install -r requirements.txt
```

<img src="https://user-images.githubusercontent.com/16641054/78874038-b4751600-7a86-11ea-9844-1a90e0054973.png" width=600>
