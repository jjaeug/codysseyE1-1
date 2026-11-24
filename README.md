# codysseyE1-1 — 개발 워크스테이션 구축

터미널, Docker, Git을 직접 세팅하고 **실행 결과(로그·접속·데이터 유지)로 동작을 검증**한 기록입니다.

## 목차

1. [프로젝트 개요](#1-프로젝트-개요)
2. [실행 환경](#2-실행-환경)
3. [수행 체크리스트 및 검증 방법](#3-수행-체크리스트-및-검증-방법)
4. [터미널 기본 조작](#4-터미널-기본-조작)
5. [파일 권한](#5-파일-권한)
6. [Docker 설치 및 점검](#6-docker-설치-및-점검)
7. [컨테이너 실행 실습](#7-컨테이너-실행-실습)
8. [Docker 운영 명령](#8-docker-운영-명령)
9. [Dockerfile 커스텀 이미지](#9-dockerfile-커스텀-이미지)
10. [포트 매핑](#10-포트-매핑)
11. [바인드 마운트](#11-바인드-마운트)
12. [Docker 볼륨 영속성](#12-docker-볼륨-영속성)
13. [Git 설정 및 GitHub 연동](#13-git-설정-및-github-연동)
14. [트러블슈팅](#14-트러블슈팅)
15. [보안 및 재현 방법](#15-보안-및-재현-방법)

---

## 1. 프로젝트 개요

코드가 "내 컴퓨터에서만" 돌아가는 문제를 줄이기 위해, 누구나 같은 방식으로 실행할 수 있는 개발 환경을 직접 구성했습니다.

* 터미널로 디렉토리·파일·권한 다루기
* Docker 설치·점검, 컨테이너 실행·관리
* Dockerfile로 nginx 웹 서버 이미지를 만들고 포트 매핑으로 접속 확인
* 바인드 마운트로 "변경 반영", 볼륨으로 "데이터 영속성" 검증
* Git 설정 후 GitHub·VSCode 연동

```text
codysseyE1-1/
├── README.md            # 기술 문서
├── Dockerfile           # (B) ubuntu:22.04 + curl
├── web/
│   ├── Dockerfile       # (A) nginx:alpine 웹 서버
│   └── app/index.html   # 웹 서버 소스
├── bind-test/index.html # 바인드 마운트 페이지
├── hello.txt            # 터미널 실습 파일
├── permission-test.txt  # 권한 실습 파일
└── p/                   # 스크린샷
```

## 2. 실행 환경

| 항목 | 값 |
|---|---|
| OS | Ubuntu 24.04.4 LTS (Windows WSL2) |
| Shell / Terminal | bash / WSL Ubuntu 터미널 |
| Docker | 29.1.3 (WSL 내부에 `docker.io` 설치) |
| Git | 2.43.0 |
| 작업 경로 | `~/dev-mission` |

```text
$ cat /etc/os-release | head -1; echo $SHELL; docker --version; git --version
PRETTY_NAME="Ubuntu 24.04.4 LTS"
/bin/bash
Docker version 29.1.3, build 29.1.3-0ubuntu3~24.04.2
git version 2.43.0
```

## 3. 수행 체크리스트 및 검증 방법

| | 항목 | 확인 명령 | 확인 기준 | 증거 |
|---|---|---|---|---|
| ✅ | 터미널 조작 | `pwd`, `ls -la`, `mkdir`, `cp`, `mv`, `rm`, `cat`, `touch` | 결과가 `ls`에 반영됨 | [4절](#4-터미널-기본-조작) |
| ✅ | 권한 | `chmod 755`, `chmod 700`, `ls -l` | 변경 전/후 권한 문자열 변화 | [5절](#5-파일-권한) |
| ✅ | Docker 점검 | `docker --version`, `docker info` | `Server Version` 출력 | [6절](#6-docker-설치-및-점검) |
| ✅ | 컨테이너 실습 | `hello-world`, `ubuntu`, `exec`/`attach` | `Hello from Docker!`, 종료/유지 차이 | [7절](#7-컨테이너-실행-실습) |
| ✅ | 운영 명령 | `images`, `ps -a`, `logs`, `stats` | 목록·접속 로그·리소스 출력 | [8절](#8-docker-운영-명령) |
| ✅ | Dockerfile | `docker build`, `docker run` | 빌드 성공, `(healthy)` | [9절](#9-dockerfile-커스텀-이미지) |
| ✅ | 포트 매핑 | `-p 8080:80`, `-p 8081:80`, `-p 8090:80` | 브라우저 접속 | [10절](#10-포트-매핑) |
| ✅ | 바인드 마운트 | `-v $(pwd)/bind-test:...` | 호스트 수정이 즉시 반영 | [11절](#11-바인드-마운트) |
| ✅ | 볼륨 | `docker volume create`, 삭제 후 재연결 | 새 컨테이너에서 데이터 유지 | [12절](#12-docker-볼륨-영속성) |
| ✅ | Git / GitHub | `git config --list`, `git remote -v` | 사용자·브랜치 설정, VSCode 로그인 | [13절](#13-git-설정-및-github-연동) |

---

## 4. 터미널 기본 조작

**절대 경로 vs 상대 경로**
* 절대 경로: `/`부터 시작, 어디서든 같은 위치 → `/home/jjw/dev-mission/hello.txt`
* 상대 경로: 현재 위치 기준 (`.` 현재, `..` 상위) → `./hello.txt`, `../dev-mission/hello.txt`

```text
$ pwd
/home/jjw/dev-mission
$ ls -la
drwxr-xr-x 5 jjw jjw  4096 Nov  4 23:43 .
drwxr-x--- 6 jjw jjw  4096 Nov  4 23:43 ..
drwxr-xr-x 8 jjw jjw  4096 Nov  4 23:43 .git
-rw-r--r-- 1 jjw jjw   107 Nov  4 23:13 Dockerfile
-rw-r--r-- 1 jjw jjw    34 Nov  4 23:13 hello.txt
...
$ mkdir -p practice/sub                 # 생성
$ cd practice                           # 이동
$ touch empty.txt                       # 빈 파일 생성
$ ls -l empty.txt
-rw-r--r-- 1 jjw jjw 0 Nov  5 00:57 empty.txt
$ echo "Hello, Terminal!" > hello.txt
$ cat hello.txt                         # 내용 확인
Hello, Terminal!
$ cp hello.txt hello-copy.txt           # 복사
$ mv hello-copy.txt renamed.txt         # 이름 변경
$ mv renamed.txt sub/                   # 이동
$ ls -la sub/
-rw-r--r-- 1 jjw jjw   17 Nov  5 00:58 renamed.txt
$ rm sub/renamed.txt && rm -r sub       # 삭제
$ ls -la
-rw-r--r-- 1 jjw jjw    0 Nov  5 00:57 empty.txt
-rw-r--r-- 1 jjw jjw   17 Nov  5 00:57 hello.txt
```

## 5. 파일 권한

`-rwxr-xr-x` = 종류(`-` 파일, `d` 디렉토리) + **소유자 / 그룹 / 기타** 3글자씩.
`r=4`, `w=2`, `x=1`을 더해 숫자로 표기합니다.

| 숫자 | 문자 | 의미 |
|---|---|---|
| 755 | `rwxr-xr-x` | 소유자 전부, 나머지 읽기·실행 (스크립트, 공용 폴더) |
| 644 | `rw-r--r--` | 소유자 읽기·쓰기, 나머지 읽기 (일반 파일 기본값) |
| 700 | `rwx------` | 소유자만 접근 (개인 폴더) |

디렉토리에서 `r`은 목록 보기, `w`는 파일 생성·삭제, `x`는 `cd`로 들어가기입니다.

```text
$ touch perm-file.txt
$ ls -l perm-file.txt
-rw-r--r-- 1 jjw jjw 0 Nov  5 01:01 perm-file.txt
$ chmod 755 perm-file.txt
$ ls -l perm-file.txt
-rwxr-xr-x 1 jjw jjw 0 Nov  5 01:01 perm-file.txt

$ mkdir perm-dir
$ ls -ld perm-dir
drwxr-xr-x 2 jjw jjw 4096 Nov  5 01:01 perm-dir
$ chmod 700 perm-dir
$ ls -ld perm-dir
drwx------ 2 jjw jjw 4096 Nov  5 01:01 perm-dir
```

| 대상 | 변경 전 | 변경 후 |
|---|---|---|
| `perm-file.txt` | `rw-r--r--` (644) | `rwxr-xr-x` (755) |
| `perm-dir/` | `rwxr-xr-x` (755) | `rwx------` (700) |

## 6. Docker 설치 및 점검

노트북 메모리(3.4GB)가 Docker Desktop 요구사항(4GB)보다 작아 WSL 안에 Docker Engine을 직접 설치했습니다.

```bash
sudo apt update && sudo apt install -y docker.io
sudo usermod -aG docker $USER   # sudo 없이 docker 사용 (wsl --shutdown 후 재접속)
```

```text
$ docker --version
Docker version 29.1.3, build 29.1.3-0ubuntu3~24.04.2

$ docker info   (발췌)
Server:
 Containers: 1
 Images: 1
 Server Version: 29.1.3
 Storage Driver: overlayfs
 Operating System: Ubuntu 24.04.4 LTS
 Total Memory: 1.549GiB
```

## 7. 컨테이너 실행 실습

### hello-world

```text
$ docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.
```

### ubuntu 컨테이너 진입

```text
$ docker run -it --name ubuntu-test ubuntu:22.04 bash
root@7f0dc732f858:/# ls
bin  boot  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@7f0dc732f858:/# echo "hello from container"
hello from container
root@7f0dc732f858:/# exit
```

### attach vs exec

```text
$ docker run -dit --name keep-test ubuntu:22.04 bash
$ docker exec -it keep-test bash
root@b150e1b5a8cd:/# exit
$ docker ps
CONTAINER ID   IMAGE          STATUS          NAMES
b150e1b5a8cd   ubuntu:22.04   Up 20 seconds   keep-test      ← 계속 실행
$ docker attach keep-test
root@b150e1b5a8cd:/# exit
$ docker ps -a
CONTAINER ID   IMAGE          STATUS                     NAMES
b150e1b5a8cd   ubuntu:22.04   Exited (0) 4 seconds ago   keep-test      ← 종료
```

| 방식 | 연결 대상 | `exit` 시 |
|---|---|---|
| `attach` (`run -it` 포함) | 메인 프로세스(PID 1) | **컨테이너 종료** |
| `exec` | 새로 띄운 별도 프로세스 | **컨테이너 유지** |

## 8. Docker 운영 명령

```text
$ docker images
IMAGE                ID             DISK USAGE   CONTENT SIZE
hello-world:latest   c567b231f656       25.9kB         9.49kB
nginx:latest         5ab5b0b01097        243MB         66.8MB
ubuntu:22.04         076e7bf82319        119MB         31.7MB

$ docker ps -a
CONTAINER ID   IMAGE   STATUS         PORTS                  NAMES
2e28c7291f82   nginx   Up 7 minutes   0.0.0.0:8080->80/tcp   test-nginx

$ docker logs test-nginx   (발췌)
172.17.0.1 - - [04/Nov/2026:15:14:12 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.5.0"
172.17.0.1 - - [04/Nov/2026:15:15:04 +0000] "GET / HTTP/1.1" 200 896 "-" "Mozilla/5.0 ... Edg/156.0.0.0"

$ docker stats --no-stream
CONTAINER ID   NAME         CPU %   MEM USAGE / LIMIT     MEM %   PIDS
2e28c7291f82   test-nginx   0.00%   4.852MiB / 1.549GiB   0.31%   5

$ docker stop test-nginx && docker ps -a
2e28c7291f82   nginx   Exited (0) 37 seconds ago   test-nginx
$ docker start test-nginx && docker ps
2e28c7291f82   nginx   Up 4 seconds   0.0.0.0:8080->80/tcp   test-nginx
```

## 9. Dockerfile 커스텀 이미지

> 이미지는 읽기 전용 템플릿, 컨테이너는 그 이미지로 띄운 실행 인스턴스입니다.

### 9-1. my-web — (A) 웹 서버 베이스 + 콘텐츠 교체

* 베이스: `nginx:alpine` (공식 nginx 경량 이미지)
* 소스: [`web/app/index.html`](web/app/index.html) / Dockerfile: [`web/Dockerfile`](web/Dockerfile)

```dockerfile
FROM nginx:alpine
LABEL org.opencontainers.image.title="codyssey-web"
ENV APP_ENV=dev
COPY app/ /usr/share/nginx/html/
HEALTHCHECK --interval=10s --timeout=3s CMD wget -qO- http://localhost/ > /dev/null || exit 1
```

| 커스텀 포인트 | 목적 |
|---|---|
| `LABEL` | 이미지 메타데이터(이름표) |
| `ENV APP_ENV=dev` | 실행 환경 변수 지정 |
| `COPY app/ ...` | 기본 페이지를 직접 만든 페이지로 교체 (핵심) |
| `HEALTHCHECK` | 10초마다 자체 접속 확인 → `(healthy)` 표시 |

```text
$ docker build -t my-web:1.0 web/
Step 1/5 : FROM nginx:alpine
Step 2/5 : LABEL org.opencontainers.image.title="codyssey-web"
Step 3/5 : ENV APP_ENV=dev
Step 4/5 : COPY app/ /usr/share/nginx/html/
Step 5/5 : HEALTHCHECK --interval=10s --timeout=3s CMD wget -qO- http://localhost/ > /dev/null || exit 1
Successfully built bab68497266c
Successfully tagged my-web:1.0

$ docker run -d --name my-web-8081 -p 8081:80 my-web:1.0
$ curl http://localhost:8081
  <h1>codysseyE1-1 커스텀 웹 서버</h1>
  <p>Dockerfile로 만든 nginx 이미지에서 제공하는 페이지입니다.</p>
$ docker ps
IMAGE        STATUS                    PORTS                  NAMES
my-web:1.0   Up 57 seconds (healthy)   0.0.0.0:8081->80/tcp   my-web-8081
$ docker exec my-web-8081 printenv APP_ENV
dev
```

### 9-2. my-ubuntu — (B) Linux 베이스 + 패키지 추가

* 베이스: `ubuntu:22.04` / Dockerfile: [`Dockerfile`](Dockerfile)

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y curl
CMD ["echo", "Hello from my container!"]
```

| 커스텀 포인트 | 목적 |
|---|---|
| `ubuntu:22.04` 태그 고정 | 언제 빌드해도 같은 OS 버전 (재현성) |
| `apt-get install -y curl` | 컨테이너 안 HTTP 확인 도구 추가, `-y`로 자동 승인 |
| `CMD` | 실행 시 기본 동작 지정 |

```text
$ docker build -t my-ubuntu .
Step 1/3 : FROM ubuntu:22.04
Step 2/3 : RUN apt-get update && apt-get install -y curl
Step 3/3 : CMD ["echo", "Hello from my container!"]
Successfully tagged my-ubuntu:latest

$ docker run --rm my-ubuntu
Hello from my container!
$ docker run --rm my-ubuntu curl --version
curl 7.81.0 (x86_64-pc-linux-gnu) ...
```

## 10. 포트 매핑

컨테이너는 호스트와 분리된 네트워크를 가지므로, 컨테이너 안의 80번 포트에 브라우저가 바로 접근할 수 없습니다.
`-p <호스트>:<컨테이너>`로 호스트 포트를 컨테이너 포트에 연결합니다. **컨테이너 포트(80)는 겹쳐도 되지만 호스트 포트는 겹치면 안 됩니다.**

| 호스트 포트 | 컨테이너 | 이미지 | 화면 |
|---|---|---|---|
| 8080 | `test-nginx` | `nginx` (기본) | 아래 ① |
| 8081 | `my-web-8081` | `my-web:1.0` (직접 제작) | 아래 ② |
| 8090 | `bind-nginx` | `nginx` + 바인드 마운트 | [11절](#11-바인드-마운트) |

```bash
docker run -d --name test-nginx -p 8080:80 nginx
docker run -d --name my-web-8081 -p 8081:80 my-web:1.0
```

① `localhost:8080` — nginx 기본 페이지

![localhost:8080](./p/browser-8080.png)

② `localhost:8081` — 직접 만든 웹 서버 이미지

![localhost:8081](./p/browser-8081.png)

## 11. 바인드 마운트

호스트 폴더를 컨테이너 경로에 직접 연결해, 호스트에서 수정하면 **재시작 없이** 바로 반영됩니다.

```text
$ docker run -d --name bind-nginx -p 8090:80 -v "$(pwd)/bind-test":/usr/share/nginx/html nginx

$ echo '<h1>Hello from Host!</h1>' > bind-test/index.html
$ curl http://localhost:8090                     # 변경 전
<h1>Hello from Host!</h1>

$ echo '<h1>Hello, Changed!</h1>' > bind-test/index.html
$ curl http://localhost:8090                     # 변경 후
<h1>Hello, Changed!</h1>
```

변경 후 브라우저 화면 (`localhost:8090`):

![localhost:8090](./p/browser-8090.png)

## 12. Docker 볼륨 영속성

컨테이너 안의 파일은 컨테이너를 삭제하면 함께 사라지지만, **볼륨은 Docker가 컨테이너 밖에서 관리**하므로 새 컨테이너에 다시 연결하면 데이터가 남아 있습니다.

| | 바인드 마운트 | 볼륨 |
|---|---|---|
| 저장 위치 | 내가 지정한 호스트 폴더 | Docker 관리 영역 |
| 용도 | 개발 중 소스 즉시 반영 | DB 등 영속 데이터 |

```text
$ docker volume create my-volume
$ docker volume ls
DRIVER    VOLUME NAME
local     my-volume

# 1) 데이터 쓰기
$ docker run -it --name volume-test -e LANG=C.UTF-8 -v my-volume:/data ubuntu:22.04 bash
root@2bafa584e8b4:/# echo "볼륨 테스트 성공!" > /data/test.txt
root@2bafa584e8b4:/# exit

# 2) 컨테이너 삭제
$ docker rm volume-test
$ docker ps -a          # volume-test 없음

# 3) 새 컨테이너에 같은 볼륨 연결
$ docker run -it --name volume-test2 -v my-volume:/data ubuntu:22.04 bash
root@d1d8c0ff17d5:/# cat /data/test.txt
볼륨 테스트 성공!       ← 데이터 유지
```

## 13. Git 설정 및 GitHub 연동

| Git | GitHub |
|---|---|
| 내 PC의 **버전 관리 도구** (오프라인 동작) | 저장소를 올려두는 **원격 협업 서비스** |
| 커밋, 브랜치, 되돌리기 | 백업, 공유, PR, 코드 리뷰 |

둘은 `git push`(PC → GitHub) / `git pull`(GitHub → PC)로 연결됩니다.

```bash
git config --global user.name "jjaeug"
git config --global user.email "<이메일>"
git config --global init.defaultBranch main
```

```text
$ git config --list | sed 's/\(user.email=\).*/\1****@gmail.com/'
user.name=jjaeug
user.email=****@gmail.com
init.defaultbranch=main

$ git remote -v
origin  https://github.com/jjaeug/codysseyE1-1.git (fetch)
origin  https://github.com/jjaeug/codysseyE1-1.git (push)
```

GitHub 저장소:

![GitHub 저장소](./p/2.png)

VSCode GitHub 로그인(`jjaeug (GitHub)`) 및 `main` 브랜치 커밋 이력:

![VSCode GitHub 연동](./p/vscode-github.png)

## 14. 트러블슈팅

### 컨테이너에서 한글 깨짐

* **문제**: ubuntu 컨테이너에서 한글이 `\353\263\274...`로 표시
* **원인 가설**: 이미지에 로케일(언어) 설정이 없음
* **확인**: 컨테이너 안 `echo $LANG` → 빈 값
* **해결**: `docker run -e LANG=C.UTF-8 ...`으로 실행 (Dockerfile에서는 `ENV LANG=C.UTF-8`)

### git push 인증 실패

* **문제**: `Password authentication is not supported for Git operations.`
* **원인 가설**: GitHub는 비밀번호 인증을 지원하지 않는데, 브라우저 인증 도우미가 없음
* **확인**: `credential.helper=manager`인데 Git Credential Manager 미설치
* **해결**: `gh auth login`(브라우저 인증) 후 push, VSCode는 GitHub 로그인 사용

## 15. 보안 및 재현 방법

### 보안

* 이메일은 `sed`로 마스킹, 비밀번호·토큰·개인키는 문서·스크린샷에 포함하지 않음
* GitHub 인증은 브라우저 로그인(`gh`, VSCode) 사용, 토큰을 파일에 저장하지 않음
* 노출 시: 토큰 즉시 폐기·재발급 → 문서 수정 → 필요하면 `git filter-repo`로 히스토리 제거

### 재현 방법

```bash
git clone https://github.com/jjaeug/codysseyE1-1.git ~/dev-mission
cd ~/dev-mission

docker build -t my-web:1.0 web/ && docker run -d --name my-web-8081 -p 8081:80 my-web:1.0
curl http://localhost:8081

docker run -d --name bind-nginx -p 8090:80 -v "$(pwd)/bind-test":/usr/share/nginx/html nginx
curl http://localhost:8090

docker volume create my-volume
docker run --rm -v my-volume:/data ubuntu:22.04 bash -c 'echo ok > /data/test.txt'
docker run --rm -v my-volume:/data ubuntu:22.04 cat /data/test.txt

docker rm -f my-web-8081 bind-nginx && docker volume rm my-volume   # 정리
```

**주의사항**
* Windows에서는 WSL 홈(`~`) 아래에 clone (`/mnt/c`에서는 `chmod`가 반영되지 않음)
* 포트가 사용 중이면 호스트 포트만 변경 (예: `-p 8082:80`)
* Docker 데몬 동작 여부는 `docker info`로 확인
