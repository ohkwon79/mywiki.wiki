jabba - nvm 과 유사한 사용법으로 사용할 수 있는 jvm 버전관리 도구입니다.

홈페이지: https://github.com/Jabba-Team/jabba

jdk 배포판은 [DiscoAPI](https://github.com/foojayio/discoapi) 에서 공유되는 것을 사용합니다.

## 설치방법
Windows:
```ps1
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Invoke-Expression (
  Invoke-WebRequest https://github.com/Jabba-Team/jabba/raw/main/install.ps1 -UseBasicParsing
).Content
```

macOS / Linux:
```sh
export JABBA_VERSION=...
curl -sL https://github.com/Jabba-Team/jabba/raw/main/install.sh | bash && . ~/.jabba/jabba.sh
```

macOS homebrew:
```sh
brew install jabba
```

## 사용법
### 사용법 확인(help)
```sh
jabba --help
jabba help
```

### 현재 설치된 jvm 확인
```sh
jabba ls                   # 설치된 모든 버전 조회
jabba ls *@>=17            # 설치된 모든 배포판의 17이상 버전 조회
jabba ls temurin@17        # 설치된 Eclipse Temurin 배포판의 17 버전 조회
jabba ls temurin@>=17      # 설치된 Eclipse Temurin 배포판의 17 이상 버전 조회
```

### 설치가능한 jvm 확인
```sh
jabba ls-remote            # 설치 가능한 모든 버전 조회
jabba ls *@>=17            # 설치 가능한 모든 배포판의 17이상 버전 조회
jabba ls temurin@17        # 설치 가능한 Eclipse Temurin 배포판의 17 버전 조회
jabba ls zulu@>=17         # 설치 가능한 Azul Zulu 배포판의 17 이상 버전 조회
```

### jvm 설치(설치 가능한 배포판과 구체적 버전을 명시해야 함 - ls-remote 검색으로 확인한 값)
```sh
jabba install temurin@17.0.16    # Eclipse Temurin 배포판의 17.0.16 버전 설치
```

### jvm 삭제(삭제할 배포판과 구체적 버전을 명시해야 함 - ls 검색으로 확인한 값)
```sh
jabba uninstall temurin@17.0.16
```

### jvm 사용 선택(nvm use 와 동일)
```sh
jabba use *@17                   # 배포판 무관 17 버전 사용
jabba use temurin@17             # Eclipse Temurin 배포판 17 버전 사용
```

### 현재 선택된 jvm 버전 확인
```sh
jabba current
```

### 커스텀 버전 설치
```sh
jabba install custom@8.0.0=tgz+http://example.com/distribution.tar.gz
jabba install custom@8.0.0=tgx+http://example.com/distribution.tar.xz
jabba install custom@8.0.0=zip+file:///opt/distribution.zip
```

### 다른 방식으로 설치된 jvm 추가 (link)
```sh
jabba link system@1.8.72 /Library/Java/JavaVirtualMachines/jdk1.8.0_72.jdk
```

### 디폴트 JVM 버전 설정
jabba는 use 명령을 사용한 java 사용 설정에만 관여합니다. 시스템 환경변수를 세팅하는 일은 하지 않으므로
[[jenv]] 를 사용해야 합니다.