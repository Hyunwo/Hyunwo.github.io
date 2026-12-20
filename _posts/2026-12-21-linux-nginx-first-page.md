---
layout: post
title: "Linux Nginx: 서버에 둔 HTML 문서를 브라우저로 제공하기"
date: 2026-12-21 09:00:00 +0900
category: linux
---

앞 글에서는 `python3 -m http.server`로 작은 웹 서버를 직접 띄우고, 방화벽 두 곳을 통과해 내 컴퓨터의 브라우저에서 접속해 봤다. 그 서버는 터미널 창 하나를 붙잡고 있어야 했고, 창을 닫거나 `Ctrl+C`를 누르면 함께 사라지는 실습용 도구였다. 이번 글부터는 서버에서 웹앱을 **계속 운영하는** 단계로 넘어간다. 첫 단계로 Nginx를 설치하고, 서버에 저장한 HTML 문서를 브라우저로 보여 준 뒤, 문서 내용을 바꾸면 브라우저에 무엇이 달라지는지 확인한다. 먼저 Nginx와 HTML이 각각 맡는 일을 정리하고, 설치 후 실행 상태에서 실제 응답까지 단계별로 점검한다. 이어서 문서를 올려 브라우저로 확인하고, HTML을 고쳤을 때와 Nginx 설정을 고쳤을 때 필요한 절차가 어떻게 다른지 구분한다. 끝으로 응답 코드로 원인을 가르는 방법을 정리한다.

## Nginx는 문서를 찾아 전달하고, 브라우저는 해석해 보여 준다

Nginx는 웹 요청을 받아 응답하는 프로그램이다. 이번에 Nginx가 하는 일은 단순하다. 웹페이지의 글과 구조를 담은 **HTML 문서**를 서버에서 찾아 브라우저에 전달하는 것이다. 받은 HTML을 해석해 화면으로 그리는 일은 브라우저가 맡는다. 저장된 HTML을 가공하지 않고 그대로 보내는 페이지를 **정적 페이지**라고 한다.

문서를 만드는 곳과 보는 곳은 다르다.

| 대상 | 위치 | 역할 |
| --- | --- | --- |
| HTML 파일 | Ubuntu 서버 | 서버에 저장한다 |
| Nginx | Ubuntu 서버 | 요청을 받아 해당 파일을 찾아 응답한다 |
| 브라우저 | 내 컴퓨터 | 받은 문서를 해석해 화면에 보여 준다 |

서버의 파일을 고친 뒤 브라우저를 새로고침하면 바뀐 내용을 다시 받아 온다. 단, 문서가 응답으로 나가려면 두 가지가 맞아야 한다. **Nginx 설정에 적힌 파일 위치와 실제 저장 위치가 같아야 하고, Nginx가 그 파일을 읽을 권한이 있어야 한다.**

### 앞 글의 http.server와 무엇이 다른가

| 항목 | `python3 -m http.server` | Nginx |
| --- | --- | --- |
| 실행 방식 | 터미널 창에서 직접 실행 | 서버에서 서비스로 실행 |
| 창을 닫으면 | 함께 종료 | 계속 실행 |
| 서버를 재부팅하면 | 직접 다시 실행 | 자동으로 시작되도록 등록 가능 |
| 관리 방법 | `Ctrl+C`로 중단 | `systemctl`로 시작·중지·상태 확인 |
| 용도 | 실습, 임시 확인 | 계속 운영하는 웹 서비스 |

## 설치하고 실행 중인지부터 확인한다

앞에서 배운 `apt`로 설치한다. 명령은 서버에 접속한 창에서 입력하고, 프롬프트가 `ubuntu@서버이름`인지 확인한다.

```
sudo apt update
sudo apt install -y nginx
```

Ubuntu에서는 Nginx를 설치하면 서비스가 바로 시작되고 부팅 때 자동으로 켜지도록 등록된다. 실제 응답까지는 아래 순서로 따로 확인한다. 한 단계가 성공했다고 다음 단계까지 성공했다고 판단하지 않는다.

| 단계 | 질문 | 확인 명령 | 입력하는 곳 |
| --- | --- | --- | --- |
| 1 | 서비스가 실행 중인가 | `systemctl status nginx` | 서버 |
| 2 | 80번 포트에서 기다리는가 | `sudo ss -ltnp 'sport = :80'` | 서버 |
| 3 | 서버 내부 요청에 응답하는가 | `curl` | 서버 |
| 4 | 방화벽을 통과해 밖에서 접속되는가 | 브라우저 | 내 컴퓨터 |

### 1. 서비스 실행 상태

```
systemctl status nginx --no-pager --full
```

```
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-21 00:10:11 UTC; 2min ago
```

(경로와 시각은 예시이며 Ubuntu 버전마다 조금씩 다르다.) `status`는 현재 실행 상태와 최근 상태 정보를 보여 준다. `--no-pager`는 별도의 읽기 화면을 열지 않고 결과를 현재 터미널에 바로 보여 주고, `--full`은 긴 항목을 생략하지 않고 표시한다. 두 항목을 구분해 읽는다. `Active: active (running)`은 **지금 실행 중**이라는 뜻이고, `Loaded` 줄의 `enabled`는 **부팅할 때 자동으로 켜지도록 등록**되어 있다는 뜻이다. 실행 중이라는 표시가 곧 웹페이지가 응답한다는 증거는 아니므로 다음 단계로 이어서 확인한다.

### 2. 80번 포트의 대기 상태와 프로그램

```
sudo ss -ltnp 'sport = :80'
```

```
State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port   Process
LISTEN  0       511      0.0.0.0:80           0.0.0.0:*           users:(("nginx",pid=813,fd=5),("nginx",pid=812,fd=5))
LISTEN  0       511      [::]:80              [::]:*              users:(("nginx",pid=813,fd=6),("nginx",pid=812,fd=6))
```

앞 글에서 배운 `ss -ltn`에 `-p`를 더하면 해당 포트를 사용하는 프로그램 정보도 보여 준다. 다른 사용자의 프로그램까지 확인하려면 `sudo`가 필요할 수 있다. `0.0.0.0:80`은 모든 IPv4 주소에서, `[::]:80`은 모든 IPv6 주소에서 80번 포트를 기다린다는 뜻이다. 80번은 HTTP의 기본 포트이므로 주소에 포트를 생략해도 이 포트로 요청이 간다.

### 3. 서버 내부 요청

```
curl -I http://127.0.0.1/
curl -s http://127.0.0.1/ | grep -i '<title>'
```

```
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Content-Type: text/html
...
<title>Welcome to nginx!</title>
```

(버전은 예시다.) 설치 직후에는 Nginx가 기본으로 제공하는 환영 페이지가 응답한다. `-I`는 헤더만 요청하는 방식이고, `grep -i`는 대소문자를 구분하지 않고 `<title>` 줄만 골라 보여 준다. `200 OK`와 `Welcome to nginx!`가 보이면 서비스와 응답까지는 확인된 것이다. 다만 이 요청은 **서버 안에서 서버 자신에게** 보낸 것이므로, 방화벽을 통과해 밖에서 접속되는지는 4단계에서 따로 확인한다.

## 설정이 가리키는 파일 위치를 읽는다

Nginx가 어느 폴더에서 어떤 파일을 찾아 응답하는지는 설정 파일에 적혀 있다. Ubuntu에서는 기본 사이트 설정이 `/etc/nginx/sites-available/default`에 있다. 필요한 설정 줄만 골라서 읽는다.

```
grep -nE '^[[:space:]]*(listen|root|index)[[:space:]]' /etc/nginx/sites-available/default
```

```
22:	listen 80 default_server;
23:	listen [::]:80 default_server;
41:	root /var/www/html;
44:	index index.html index.htm index.nginx-debian.html;
```

(줄 번호는 예시다.) `-n`은 줄 번호를 함께 보여 주고, `-E`는 여러 조건을 표현할 수 있는 검색 규칙인 확장 정규식을 사용한다. 패턴은 다음과 같이 읽는다.

| 부분 | 의미 |
| --- | --- |
| `^` | 줄의 시작 |
| `[[:space:]]*` | 공백이 없거나 이어지는 부분. 들여쓰기를 건너뛴다 |
| `(listen\|root\|index)` | 후보 중 하나 |
| `[[:space:]]` | 뒤에 공백이 하나 있어야 한다. `index_x`처럼 이름이 이어지는 줄은 제외한다 |

줄 앞에 `#`이 붙은 주석은 `^` 바로 뒤에 공백만 허용하므로 걸러진다. 결과의 세 설정이 이 실습의 핵심이다.

| 설정 | 의미 | 이 실습의 값 |
| --- | --- | --- |
| `listen` | 어느 포트에서 요청을 기다리는가 | 80 |
| `root` | 문서를 찾는 폴더 (문서 루트) | `/var/www/html` |
| `index` | 폴더만 요청받았을 때 찾아 줄 파일 이름 (앞에서부터 순서대로) | `index.html`, `index.htm`, `index.nginx-debian.html` |

요청한 주소는 `root`와 합쳐져 서버의 파일 경로가 된다.

| 브라우저 주소 | 서버에서 찾는 파일 |
| --- | --- |
| `http://서버IP/` | `/var/www/html/index.html` (없으면 다음 후보인 `index.htm` 등) |
| `http://서버IP/about.html` | `/var/www/html/about.html` |
| `http://서버IP/img/logo.png` | `/var/www/html/img/logo.png` |

설치 직후에 보이는 환영 페이지는 `index.nginx-debian.html`이다. `index.html`이 후보 순서에서 앞에 있으므로, 같은 폴더에 `index.html`을 만들면 환영 페이지 대신 내 문서가 응답한다. 환영 페이지 파일을 지울 필요는 없다. 문서 루트 안의 파일은 모두 웹에서 접근할 수 있으므로, 개인 파일이나 비밀번호가 든 파일은 이 폴더에 두지 않는다.

## 문서를 올리고 브라우저로 확인한다

실습 흐름과 입력하는 곳을 먼저 정리한다.

| 단계 | 작업 | 입력하는 곳 |
| --- | --- | --- |
| 1 | HTML 문서를 문서 루트에 저장 | 서버 |
| 2 | 서버 내부에서 `curl`로 응답 확인 | 서버 |
| 3 | 두 방화벽에서 80번 접속 허용 확인 | Lightsail 콘솔, 서버 |
| 4 | 브라우저로 접속해 확인 | 내 컴퓨터 |
| 5 | 문서 내용을 고치고 새로고침 | 서버 → 내 컴퓨터 |

### 문서를 문서 루트에 저장한다

문서 루트 `/var/www/html`은 관리자(`root`)가 소유한 폴더이므로 일반 사용자 권한으로는 파일을 만들 수 없다. 그래서 `scp`로 바로 올리거나 일반 사용자로 편집하는 대신, `sudo`로 편집한다. `nano`로 편집하는 방법이다.

```
sudo nano /var/www/html/index.html
```

아래 내용을 입력하고 `Ctrl+O`, `Enter`로 저장한 뒤 `Ctrl+X`로 나온다.

```
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <title>첫 Nginx 페이지</title>
</head>
<body>
  <h1>Hello from Nginx</h1>
  <p>이 문서는 서버의 /var/www/html/index.html 에 저장되어 있습니다.</p>
</body>
</html>
```

`<meta charset="utf-8">`은 문서가 UTF-8로 저장되었음을 브라우저에 알려 주는 줄이다. 한글이 들어간 문서에서 이 줄이 빠지면 글자가 깨져 보일 수 있다. 내 컴퓨터에서 만든 파일을 `scp`로 올린다면, 앞 글에서 정리한 대로 일단 홈 폴더 아래에 올린 뒤 서버에서 `sudo cp`로 문서 루트에 복사하는 방식을 쓴다. `scp`는 `sudo`를 쓸 수 없기 때문이다.

한 줄 명령으로 파일을 만들 때 흔한 실수가 있다.

```
sudo printf '%s\n' 'Hello' > /var/www/html/index.html       # Permission denied
printf '%s\n' 'Hello' | sudo tee /var/www/html/index.html   # 정상
```

첫 번째 명령은 `sudo`가 `printf`에만 적용되고, `>` 리다이렉션은 **sudo 없이 현재 사용자의 셸이** 처리하므로 `Permission denied`가 난다. 두 번째처럼 파일을 쓰는 쪽(`tee`)에 `sudo`를 붙인다. `tee`는 입력을 파일에 쓰고 화면에도 출력한다.

저장한 뒤 파일과 권한을 확인한다.

```
ls -l /var/www/html
```

```
-rw-r--r-- 1 root root  615 Dec 21 00:20 index.nginx-debian.html
-rw-r--r-- 1 root root  250 Dec 21 00:25 index.html
```

(크기와 시각은 예시다.) `-rw-r--r--`은 소유자만 읽고 쓸 수 있고, 그 외의 사용자는 읽을 수만 있다는 뜻으로 숫자로는 `644`다. 새로 만든 파일이 이와 다르다면 `sudo chmod 644 /var/www/html/index.html`로 맞춘다.

### 서버 내부에서 응답을 확인한다

```
curl -i http://127.0.0.1/
```

```
HTTP/1.1 200 OK
Server: nginx/1.24.0 (Ubuntu)
Date: Mon, 21 Dec 2026 00:26:00 GMT
Content-Type: text/html
Content-Length: 250
Last-Modified: Mon, 21 Dec 2026 00:25:41 GMT
Connection: keep-alive
ETag: "6767a5b5-fa"
Accept-Ranges: bytes

<!DOCTYPE html>
...
```

(값은 예시다.) 이제 본문이 환영 페이지가 아니라 방금 만든 문서다. 앞 글의 `http.server`는 `HTTP/1.0`으로 응답했지만 Nginx는 `HTTP/1.1`로 응답한다. 헤더의 `Last-Modified`는 파일을 마지막으로 고친 시각, `ETag`는 파일의 상태를 나타내는 식별값으로, 브라우저가 이미 받은 문서를 다시 받아야 하는지 판단할 때 쓴다.

### 두 방화벽에서 80번 접속을 확인한다

내 컴퓨터의 브라우저에서 접속하려면 앞 글에서 정리한 대로 **클라우드 방화벽과 UFW를 모두** 통과해야 한다. 웹 접속을 허용하는 동안에도 SSH 접속은 유지한다. 접속 길을 막으면 서버에 명령을 보낼 수 없기 때문이다.

먼저 서버에서 UFW의 상태를 확인한다.

```
sudo ufw status verbose
```

`Status: inactive`이면 UFW는 80번을 막지 않으므로 클라우드 방화벽만 확인하면 된다. UFW를 새로 켜는 것은 이 실습의 범위가 아니며, 켠다면 앞 글의 순서(SSH 허용 → 복구 예약 → 활성화 → 새 SSH 접속 확인 → 예약 취소)를 지킨다. 이미 `Status: active`라면 22/tcp 허용이 있는지 확인한 뒤 80번을 허용한다. 출발지에는 **내 컴퓨터 브라우저에서 확인한 공인 IPv4**를 넣는다.

```
read -r -p "내 공인 IPv4 주소: " lab_client_ipv4
echo "$lab_client_ipv4"
sudo ufw allow proto tcp from "$lab_client_ipv4" to any port 80
sudo ufw status verbose
```

Lightsail 콘솔의 인스턴스 Networking 탭 IPv4 Firewall에서는 HTTP(TCP 80) 규칙을 확인한다. 일부 인스턴스는 HTTP 규칙이 기본으로 모든 IP에 열려 있다. 같은 포트에 규칙이 여러 개 있으면 **더 허용 범위가 넓은 규칙이 적용**되므로, 내 IP로 제한한 규칙을 추가해도 모든 IP에 열린 규칙이 남아 있으면 제한되지 않는다. 실습 중에는 기존 규칙을 내 IP로 제한하도록 수정한다. 콘솔의 화면 이름은 바뀔 수 있으니 규칙 목록에서 직접 확인한다.

### 내 컴퓨터의 브라우저로 접속한다

브라우저 주소창에 `http://서버공인IP/`를 입력한다. 80번 포트는 기본 포트이므로 `:80`을 붙이지 않는다. "Hello from Nginx" 화면이 보이면 서비스 실행, 포트 대기, 두 방화벽, 문서 위치와 권한이 모두 맞는 것이다. 아직 HTTPS를 설정하지 않았으므로 `https://`로 접속하면 443번 포트에서 기다리는 프로그램이 없어 실패한다. 이 실패는 이상이 아니라 아직 설정하지 않은 상태다.

## 문서만 고쳤을 때와 설정을 고쳤을 때는 다르다

### HTML 내용을 고치면 새로고침으로 확인한다

서버에서 `index.html`의 문구를 바꾼 뒤 저장한다.

```
sudo nano /var/www/html/index.html
```

`<h1>Hello from Nginx</h1>`를 `<h1>문서를 고쳤습니다</h1>`로 바꾸고 저장한 뒤 브라우저를 새로고침한다. **Nginx를 다시 시작하거나 설정을 다시 읽게 할 필요가 없다.** Nginx는 요청이 올 때마다 파일을 읽어 응답하므로, 파일이 바뀌면 다음 요청부터 바뀐 내용이 나간다. 서버 쪽에서 확인하려면 앞의 `curl -i`를 다시 실행한다. `Content-Length`와 `Last-Modified`가 바뀌어 있어야 한다.

새로고침을 해도 이전 내용이 보인다면, 브라우저가 이전에 받은 문서를 보관한 것일 수 있다. 일반 새로고침 대신 강력 새로고침(Windows는 `Ctrl+F5`, macOS는 `Cmd+Shift+R`)을 하거나, `curl`로 서버가 실제로 보내는 내용을 확인한다. `curl`로도 이전 내용이 나온다면 브라우저 문제가 아니라 다른 파일을 고친 것이다. 예를 들어 홈 폴더에 둔 복사본을 편집하고 `/var/www/html`의 파일은 그대로인 경우다.

### Nginx 설정을 고치면 검사하고 다시 읽는다

`root`나 `listen` 같은 **설정 파일**을 고쳤을 때는 파일을 저장하는 것만으로는 반영되지 않는다. 다음 두 단계를 지킨다.

```
sudo nginx -t
sudo systemctl reload nginx
```

`nginx -t`는 설정 파일의 문법과 내용을 **검사만** 한다. `syntax is ok`와 `test is successful`이 나오면 통과다. 그 뒤 `reload`로 실행 중인 Nginx가 새 설정을 다시 읽게 한다. 검사를 건너뛰고 문법 오류가 있는 설정을 적용하면 Nginx가 다시 시작하지 못할 수 있으므로, 검사가 항상 먼저다. 설정을 고치기 전에는 원본을 `sites-enabled` 밖에 복사해 두면 되돌리기 쉽다.

```
sudo cp /etc/nginx/sites-available/default /etc/nginx/sites-available/default.bak
```

| 고친 것 | 필요한 작업 |
| --- | --- |
| HTML 문서 내용 | 브라우저 새로고침 (필요하면 강력 새로고침) |
| Nginx 설정 파일 | `sudo nginx -t`로 검사 → `sudo systemctl reload nginx` |

`reload`는 연결을 끊지 않고 설정만 다시 읽고, `restart`는 프로세스를 완전히 껐다 켜므로 접속 중인 요청이 끊길 수 있다. 설정 반영에는 보통 `reload`로 충분하다.

## Nginx가 파일을 읽을 수 있어야 한다

Nginx는 시작할 때는 관리자 권한(`root`)으로 동작하지만, 실제로 요청을 처리하는 작업 프로세스는 일반 사용자 `www-data`로 실행된다. 파일을 읽는 주체가 `www-data`이므로 권한 판단도 `www-data` 기준이다.

```
ps -C nginx -o user,pid,cmd
```

```
USER         PID CMD
root         812 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
www-data     813 nginx: worker process
```

(PID는 예시다.) 문서 파일은 `www-data`가 **읽을 수 있어야** 하고, 파일까지 가는 경로의 모든 폴더에는 지나갈 수 있는 실행(`x`) 권한이 있어야 한다. 파일 권한만 보면 놓치기 쉬우므로 경로 전체의 권한을 한 번에 보는 `namei -l`을 쓴다.

```
namei -l /var/www/html/index.html
```

```
f: /var/www/html/index.html
dr-xr-xr-x root root /
drwxr-xr-x root root var
drwxr-xr-x root root www
drwxr-xr-x root root html
-rw-r--r-- root root index.html
```

### 권한 실험: 파일을 읽지 못하게 하면 403이 된다

권한이 막혔을 때의 증상을 한 번 확인하고 되돌린다. 서버의 `curl`로 확인한다.

```
sudo chmod 600 /var/www/html/index.html
curl -I http://127.0.0.1/
sudo tail -n 3 /var/log/nginx/error.log
sudo chmod 644 /var/www/html/index.html
curl -I http://127.0.0.1/
```

```
HTTP/1.1 403 Forbidden
...
... open() "/var/www/html/index.html" failed (13: Permission denied) ...
```

`600`은 소유자(`root`)만 읽고 쓸 수 있는 권한이므로 `www-data`는 읽을 수 없고, Nginx는 `403 Forbidden`으로 응답한다. 원인은 브라우저 화면만으로는 알기 어렵지만, Nginx의 오류 기록 `/var/log/nginx/error.log`에는 권한 문제가 그대로 적힌다. 마지막 두 줄로 `644`로 되돌리고 `200`이 돌아오는지 확인한다. 이 실험은 서버 안에서 끝나므로 방화벽 설정과 무관하다.

## 응답으로 막힌 위치를 가른다

| 관찰 | 의미 | 확인할 곳 |
| --- | --- | --- |
| 브라우저가 한참 기다리다 시간 초과 | 방화벽에서 버려졌을 가능성 | Lightsail의 80번 규칙과 출발지 IP, `sudo ufw status verbose` |
| 즉시 연결 거절 | 서버까지는 닿았지만 80번에서 기다리는 프로그램이 없음 | `systemctl status nginx`, `sudo ss -ltnp 'sport = :80'` |
| `200`인데 환영 페이지가 보임 | `index.html`이 문서 루트에 없거나 이름이 다름 | `ls -l /var/www/html`, 설정의 `root` |
| `200`인데 한글이 깨짐 | 문자 인코딩 지정 누락 | `<meta charset="utf-8">`, 파일을 UTF-8로 저장했는지 |
| `200`인데 고친 내용이 안 보임 | 브라우저의 이전 문서 또는 다른 파일을 편집 | 강력 새로고침, `curl -i`로 서버의 실제 응답 확인 |
| `403 Forbidden` | 파일이나 경로를 `www-data`가 읽을 수 없음 | `namei -l 파일경로`, `sudo tail /var/log/nginx/error.log` |
| `404 Not Found` | 요청한 경로에 파일이 없음 | 파일 이름 오타, `root`와 실제 저장 위치 |

앞 글에서 정리한 것처럼 `404`나 `403`은 서버가 보낸 답장이므로 연결과 방화벽은 통과한 것이다. 이 경우 원인은 파일 위치와 권한이다. 응답 자체가 없다면 방화벽이나 서비스 상태를 본다. 단계마다 확인해 통과한 단계를 의심 목록에서 하나씩 뺀다.

## 용어 정리

| 용어 | 설명 |
| --- | --- |
| Nginx | 웹 요청을 받아 응답하는 웹 서버 프로그램. 이번에는 저장된 HTML 문서를 찾아 전달 |
| HTML | 웹페이지의 글과 구조를 담은 문서. 브라우저가 해석해 화면에 보여 줌 |
| 정적 페이지 | 저장된 HTML을 가공 없이 그대로 보내는 페이지 |
| 문서 루트 (`root`) | Nginx가 문서를 찾는 폴더. Ubuntu 기본값은 `/var/www/html` |
| `index` | 폴더만 요청받았을 때 찾을 파일 이름 목록. 앞에서부터 순서대로 찾음 |
| `listen` | Nginx가 요청을 기다리는 포트 설정. 기본 80 |
| `systemctl status nginx --no-pager --full` | 서비스 실행 상태 확인. `--no-pager`는 결과를 바로 출력, `--full`은 긴 항목을 생략하지 않음 |
| `active (running)` / `enabled` | 지금 실행 중 / 부팅 때 자동으로 켜지도록 등록됨 |
| `sudo ss -ltnp 'sport = :80'` | 80번 포트의 대기 상태와 사용 프로그램 확인 (`-p`는 프로그램 정보) |
| `grep -nE '패턴' 파일` | 확장 정규식으로 여러 설정 이름을 함께 검색. `-n`은 줄 번호 표시 |
| `[[:space:]]` | 공백 문자(공백, 탭)를 뜻하는 표현. `^`는 줄 시작 |
| `www-data` | Ubuntu에서 Nginx 작업 프로세스가 실행되는 사용자. 파일 읽기 권한의 기준 |
| `nginx -t` | 설정 파일의 문법과 내용을 검사만 함 |
| `reload` / `restart` | 설정만 다시 읽음 / 프로세스를 껐다 켬. 설정 반영에는 보통 `reload` |
| `403` / `404` | 읽을 권한이 없음 / 해당 경로에 파일이 없음. 둘 다 서버가 보낸 응답 |
| `sudo tee` | 입력을 파일에 씀. `sudo`가 필요한 파일에 내용을 쓸 때 `>` 대신 사용 |
| `namei -l` | 파일 경로의 모든 폴더와 파일 권한을 한 번에 표시 |
| `/var/log/nginx/error.log` | Nginx가 문제를 기록하는 오류 로그 |
