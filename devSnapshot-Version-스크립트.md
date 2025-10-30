nebula release plugin 의 devSnapshot task를 통해 만들어지는 버전을 만들어주는 script

장점:
1. nebula release plugin 이 필요없다.
1. 현재시각과 git 으로부터 버전정보를 조립하며, git_hash를 포함하므로 추적이 가능하다.
1. maven과 gradle과 node package.json에서 버전을 가져올 수 있다.

단점:
1. git 명령이 반드시 필요
1. cmd 버전과 bash 버전만 있다.
1. gradlew 나 mvnw 나 package.json 이 있을 때만 작동하며 각각 jdk와 node에 의존한다.

사용법1: timestamp 추가 : 1.1.1-snapshot.202510301634+9afacdf
```
version timestamp
```
사용법2: 마지막태그로부터 commit 개수 추가 : 1.1.1-dev.18+9afacdf
```
version commit
```

cmd 소스(version.cmd)
```cmd
@echo off
setlocal
set MODE=%1

goto :start

:: === 0.1 버전 추출 루틴 ===
:get_gradle_version
for /f "tokens=2*" %%i in ('gradlew properties 2^>nul ^| findstr /b "version:"') do (
    set "%~1=%%~i"
)
exit /b

:get_maven_version
::echo Retrieving version from Maven...
for /f "tokens=*" %%i in ('mvnw help:evaluate -Dexpression=project.version -q -DforceStdout 2^>nul') do (
    set "%~1=%%~i"
)
exit /b

:get_npm_version
::echo Retrieving version from NPM...
for /f "tokens=*" %%i in ('node -p "require(''./package.json'').version"') do (
    set "%~1=%%~i"
)
exit /b

:get_build_tool_version
setlocal enabledelayedexpansion
:: echo === 0.1 빌드 도구 버전 추출 ===
set "_VERSION="
for %%f in ("gradlew.bat" "gradlew.cmd") do (
    if exist "%%f" (
        ::echo gradle wrapper 발견
        call :get_gradle_version _VERSION
        if "!_VERSION!" NEQ "" goto :found_version
    )
)
for %%f in ("mvnw.cmd" "mvnw.bat") do (
    if exist "%%f" (
        :: echo maven wrapper 발견
        call :get_maven_version _VERSION
        if "!_VERSION!" NEQ "" goto :found_version
    )
)
if exist package.json (
    :: echo package.json 발견
    call :get_npm_version _VERSION
    if "!_VERSION!" NEQ "" goto :found_version
)

:found_version
endlocal & set "%~1=%_VERSION%"
exit /b

:: === 0.2 Git 정보추출 루틴 ===
:get_git_hash
for /f "tokens=*" %%i in ('git rev-parse --short HEAD') do (
    set "%~1=%%i"
)
exit /b

:get_latest_tag
for /f "tokens=*" %%i in ('git describe --tags --abbrev^=0') do (
    set "%~1=%%i"
)
exit /b

:: === 0.3 버전 파싱 루틴 ===
:parse_version_info
setlocal enabledelayedexpansion
set "input=%~1"

:: "v" 접두사 제거
set "_SEM_VERSION=%input:v=%"

:: build 메타데이터 추출
for /f "tokens=1* delims=+" %%a in ("%_SEM_VERSION%") do (
    set "_BASE_VERSION=%%a"
    set "_BUILD_META=%%b"
)

:: 프리릴리스 추출
for /f "tokens=1* delims=-" %%a in ("!_BASE_VERSION!") do (
    set "_BASE_VERSION=%%a"
    set "_PRE_RELEASE=%%b"
)

:: 세그먼트 추출
for /f "tokens=1-3 delims=." %%a in ("!_BASE_VERSION!") do (
    set _MAJOR=%%a
    set _MINOR=%%b
    set _PATCH=%%c
)

:: 결과 설정
endlocal & (
    set "%~2_SEM_VERSION=%_SEM_VERSION%"
    set "%~2_BASE_VERSION=%_BASE_VERSION%"
    set "%~2_MAJOR=%_MAJOR%"
    set "%~2_MINOR=%_MINOR%"
    set "%~2_PATCH=%_PATCH%"
    set "%~2_PRE_RELEASE=%_PRE_RELEASE%"
    set "%~2_BUILD_META=%_BUILD_META%"
)
exit /b

:start
::echo === 1. 시작 ===
if "%MODE%"=="timestamp" goto :mode_timestamp
if "%MODE%"=="commit" goto :mode_commit
echo "Usage: %0 <timestamp|commit>" 1>&2
exit /b 1


:mode_timestamp
setlocal enabledelayedexpansion
:: echo === 1-1. timestamp 모드 ===
:: echo build tool에서 버전 추출
call :get_build_tool_version BUILD_TOOL_VERSION
if "%BUILD_TOOL_VERSION%" == "" (
    echo "Error: Could not find version from build files." 1>&2
    exit /b 1
)

call :parse_version_info %BUILD_TOOL_VERSION% BUILD_TOOL
:: echo build tool 버전의 프리릴리스가 없으면 patch 증가
if "!BUILD_TOOL_PRE_RELEASE!"=="" (
    set /a BUILD_TOOL_PATCH+=1
    set BUILD_TOOL_BASE_VERSION=!BUILD_TOOL_MAJOR!.!BUILD_TOOL_MINOR!.!BUILD_TOOL_PATCH!
)
set BASE_VERSION=!BUILD_TOOL_BASE_VERSION!

:: echo timestamp 추출
for /f "tokens=1-5 delims=- " %%a in ('echo %date%') do (
    set YYYY=%%a
    set MM=%%b
    set DD=%%c
)
for /f "tokens=1-2 delims=: " %%a in ('echo %time:~0,5%') do (
    set HH=%%a
    set MIN=%%b
)
set TIMESTAMP=%YYYY%%MM%%DD%%HH%%MIN%

:: echo git 해시 추출
call :get_git_hash GIT_HASH

:: echo 버전 문자열 반환
endlocal & set VERSION=%BASE_VERSION%-snapshot.%TIMESTAMP%+%GIT_HASH%
goto :end


:mode_commit
setlocal enabledelayedexpansion
:: echo === 1-2. commit 모드 ===
:: echo build tool에서 버전 추출
call :get_build_tool_version BUILD_TOOL_VERSION
if "%BUILD_TOOL_VERSION%" == "" (
    echo "Error: Could not find version from build files." 1>&2
    exit /b 1
)

call :parse_version_info %BUILD_TOOL_VERSION% BUILD_TOOL
:: echo build tool 버전의 프리릴리스가 없으면 patch 증가
if "%BUILD_TOOL_PRE_RELEASE%"=="" (
    set /a BUILD_TOOL_PATCH+=1
    set BUILD_TOOL_BASE_VERSION=!BUILD_TOOL_MAJOR!.!BUILD_TOOL_MINOR!.!BUILD_TOOL_PATCH!
)
:: echo last tag에서 버전 추출
call :get_latest_tag LATEST_TAG
if "%LATEST_TAG%"=="" goto :no_tag

:: echo tag가 있을 경우
call :parse_version_info %LATEST_TAG% LATEST_TAG
:: echo last tag 버전의 프리릴리스가 없으면 patch 증가
if "%LATEST_TAG_PRE_RELEASE%"=="" (
    set /a LATEST_TAG_PATCH+=1
    set LATEST_TAG_BASE_VERSION=!BUILD_TOOL_MAJOR!.!BUILD_TOOL_MINOR!.!BUILD_TOOL_PATCH!
)

:: echo 버전 비교
set VERSION_DIFF=!BUILD_TOOL_MAJOR!-!LATEST_TAG_MAJOR!
if "!VERSION_DIFF!"=="0" set VERSION_DIFF=!BUILD_TOOL_MINOR!-!LATEST_TAG_MINOR!
if "!VERSION_DIFF!"=="0" set VERSION_DIFF=!BUILD_TOOL_PATCH!-!LATEST_TAG_PATCH!

if !VERSION_DIFF! GEQ 0 (
    set BASE_VERSION=!BUILD_TOOL_BASE_VERSION!
) else (
    set BASE_VERSION=!LATEST_TAG_BASE_VERSION!
)

for /f %%i in ('git rev-list --count %LATEST_TAG%..HEAD') do (
    set COMMIT_COUNT=%%i
)
goto :fix_version

:no_tag
:: echo tag가 없을 경우
set BASE_VERSION=!BUILD_TOOL_BASE_VERSION!
for /f %%i in ('git rev-list --count HEAD') do (
    set COMMIT_COUNT=%%i
)

:fix_version
:: echo git 해시 추출
call :get_git_hash GIT_HASH

endlocal & set VERSION=%BASE_VERSION%-dev.%COMMIT_COUNT%+%GIT_HASH%
goto :end

:end
:: echo === 2. 결과 출력 ===
echo %VERSION%
exit /b 0

```

bash 소스(version)
```bash
#!/bin/bash
set -e

MODE=$1

# === 0.1 버전 추출 함수 ===
get_gradle_version() {
    if [ -f "gradlew" ]; then
        ./gradlew properties 2>/dev/null | grep "^version:" | sed 's/^version: *//'
    fi
}

get_maven_version() {
    if [ -f "mvnw" ]; then
        ./mvnw help:evaluate -Dexpression=project.version -q -DforceStdout 2>/dev/null || true
    fi
}

get_npm_version() {
    if [ -f "package.json" ]; then
        node -p "require('./package.json').version" 2>/dev/null || true
    fi
}

# === 0.2 버전 파싱 함수 ===
parse_version_info() {
    local input="$1"
    declare -n output=$2

    # "v" 접두사 제거
    local sem_version=${input#v}

    # build 메타데이터 추출
    local base_version=$sem_version
    local build_meta=""
    if [[ "$base_version" == *"+"* ]]; then
        build_meta="${base_version#*+}"
        base_version="${base_version%%+*}"
    fi

    # 프리릴리스 추출
    local pre_release=""
    if [[ "$base_version" == *"-"* ]]; then
        pre_release="${base_version#*-}"
        base_version="${base_version%%-*}"
    fi

    # 메이저, 마이너, 패치 추출
    IFS='.' read -r major minor patch <<< "$base_version"

    output["sem_version"]="$sem_version"
    output["base_version"]="$base_version"
    output["major"]="$major"
    output["minor"]="$minor"
    output["patch"]="$patch"
    output["pre_release"]="$pre_release"
    output["build_meta"]="$build_meta"
}

# === 4. 모드별 처리 ===
case "$MODE" in
    "timestamp")
        BUILD_TOOL_BASE_VERSION=$(get_gradle_version || get_maven_version || get_npm_version || echo "")
        if [ -z "$BUILD_TOOL_BASE_VERSION" ]; then
            echo "Error: Could not find version in gradlew, mvnw, or package.json"
            exit 1
        fi

        declare -A BUILD_TOOL_VERSION_INFO
        parse_version_info "$BUILD_TOOL_BASE_VERSION" BUILD_TOOL_VERSION_INFO

        # echo build tool 버전의 프리릴리스가 없으면 patch 증가
        if [ -z "${BUILD_TOOL_VERSION_INFO[pre_release]}" ]; then
            BUILD_TOOL_VERSION_INFO[patch]=$(( ${BUILD_TOOL_VERSION_INFO[patch]} + 1 ))
            BUILD_TOOL_VERSION_INFO[base_version]="${BUILD_TOOL_VERSION_INFO[major]}.${BUILD_TOOL_VERSION_INFO[minor]}.${BUILD_TOOL_VERSION_INFO[patch]}"
        fi

        BASE_VERSION="${BUILD_TOOL_VERSION_INFO[base_version]}"

        TIMESTAMP=$(date +%Y%m%d%H%M)
        GIT_HASH=$(git rev-parse --short HEAD)
        VERSION="${BASE_VERSION}-snapshot.${TIMESTAMP}+${GIT_HASH}"
        ;;

    "commit")
        BUILD_TOOL_BASE_VERSION=$(get_gradle_version || get_maven_version || get_npm_version || echo "")
        if [ -z "$BUILD_TOOL_BASE_VERSION" ]; then
            echo "Error: Could not find version in gradlew, mvnw, or package.json"
            exit 1
        fi

        declare -A BUILD_TOOL_VERSION_INFO
        parse_version_info "$BUILD_TOOL_BASE_VERSION" BUILD_TOOL_VERSION_INFO

        # echo build tool 버전의 프리릴리스가 없으면 patch 증가
        if [ -z "${BUILD_TOOL_VERSION_INFO[pre_release]}" ]; then
            BUILD_TOOL_VERSION_INFO[patch]=$(( ${BUILD_TOOL_VERSION_INFO[patch]} + 1 ))
            BUILD_TOOL_VERSION_INFO[base_version]="${BUILD_TOOL_VERSION_INFO[major]}.${BUILD_TOOL_VERSION_INFO[minor]}.${BUILD_TOOL_VERSION_INFO[patch]}"
        fi

        LATEST_TAG=$(git describe --tags --abbrev=0 2>/dev/null || echo "")
        if [ -z "$LATEST_TAG" ]; then
            BASE_VERSION="${BUILD_TOOL_VERSION_INFO[base_version]}"
            COMMIT_COUNT=$(git rev-list --count HEAD)
        else
            declare -A LATEST_TAG_VERSION_INFO
            parse_version_info "$LATEST_TAG" LATEST_TAG_VERSION_INFO

            # echo build tool 버전의 프리릴리스가 없으면 patch 증가
            if [ -z "${LATEST_TAG_VERSION_INFO[pre_release]}" ]; then
                LATEST_TAG_VERSION_INFO[patch]=$(( ${LATEST_TAG_VERSION_INFO[patch]} + 1 ))
                LATEST_TAG_VERSION_INFO[base_version]="${LATEST_TAG_VERSION_INFO[major]}.${LATEST_TAG_VERSION_INFO[minor]}.${LATEST_TAG_VERSION_INFO[patch]}"
            fi

            # 버전 비교
            version_diff=$(( ${BUILD_TOOL_VERSION_INFO[major]} - ${LATEST_TAG_VERSION_INFO[major]} ))
            [ $version_diff -eq 0 ] && version_diff=$(( ${BUILD_TOOL_VERSION_INFO[minor]} - ${LATEST_TAG_VERSION_INFO[minor]} ))
            [ $version_diff -eq 0 ] && version_diff=$(( ${BUILD_TOOL_VERSION_INFO[patch]} - ${LATEST_TAG_VERSION_INFO[patch]} ))

            if [ $version_diff -ge 0 ]; then
                BASE_VERSION="${BUILD_TOOL_VERSION_INFO[base_version]}"
            else
                BASE_VERSION="${LATEST_TAG_VERSION_INFO[base_version]}"
            fi

            BASE_VERSION="${LATEST_TAG_VERSION_INFO[base_version]}"
            COMMIT_COUNT=$(git rev-list --count ${LATEST_TAG}..HEAD)
        fi

        GIT_HASH=$(git rev-parse --short HEAD)
        VERSION="${BASE_VERSION}-dev.${COMMIT_COUNT}+${GIT_HASH}"
        ;;

    *)
        echo "Usage: $0 <timestamp|commit>"
        exit 1
        ;;
esac

# === 5. 출력 ===
echo "$VERSION"

```