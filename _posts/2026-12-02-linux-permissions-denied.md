---
layout: post
title: "Linux 파일 권한: 권한 읽기, Permission denied 원인 찾기, umask와 공유 폴더"
date: 2026-12-02 09:00:00 +0900
categories: [Linux]
tags: [Linux, Ubuntu, Permission, chmod, chown, namei, PermissionDenied, umask, setgid]
---

같은 파일이라도 어떤 사용자는 읽을 수 있고 다른 사용자는 거부된다. 리눅스는 명령을 실행하는 사용자의 번호와 소속 그룹을 파일에 적힌 권한과 비교해서 접근을 허용하거나 거절하기 때문이다. 이 글은 세 부분으로 구성된다. 먼저 `ls -l`에 나오는 권한 표시를 읽고 `chmod`로 바꾸며 파일과 폴더에서 권한이 어떻게 다르게 작동하는지 비교한다. 이어서 `Permission denied`라는 같은 메시지 뒤에 있는 서로 다른 원인을 사용자, 소유권, 파일 권한, 상위 경로 순서로 좁혀 가며 복구하는 방법을 정리한다. 마지막으로 새 파일이 어떤 권한으로 시작하는지 정하는 `umask`를 살펴보고, 앞 글에서 만든 두 연습 사용자가 함께 고칠 수 있는 공유 폴더를 만든다. 실습은 `~/linux-lab` 아래에서 진행하며, 접속 계정 이름은 예시로 `ubuntu`를 쓴다.

## 권한 표시는 누구에게 어떤 문을 열어둘지 정한 규칙이다

권한은 파일의 주인인 **소유자(user)**, 파일에 지정된 그룹의 구성원인 **그룹(group)**, 그 밖의 **기타 사용자(other)** 세 범주로 나뉘고, 범주마다 읽기(`r`), 쓰기(`w`), 실행(`x`)의 허용 여부를 담는다.

```bash
ls -l note.txt
# -rw-r--r-- 1 ubuntu ubuntu 17 Dec  2 10:00 note.txt
```

| 위치 | 예시 | 의미 |
|---|---|---|
| 1번째 글자 | `-` | 항목 종류 (`-` 일반 파일, `d` 디렉터리, `l` 심볼릭 링크) |
| 2~4번째 | `rw-` | 소유자의 권한 |
| 5~7번째 | `r--` | 그룹의 권한 |
| 8~10번째 | `r--` | 기타 사용자의 권한 |
| 숫자 `1` | `1` | 링크 수 |
| 이어지는 이름 두 개 | `ubuntu ubuntu` | 소유자 이름, 소유 그룹 이름 |

권한 칸에서 허용되지 않은 자리는 `-`로 표시된다. `rw-r--r--`은 소유자는 읽고 쓸 수 있고, 그룹과 기타 사용자는 읽기만 가능하다는 뜻이다.

### 시스템은 어느 범주의 권한을 적용하는가

시스템은 실행 사용자가 속한 범주를 **차례로 하나만** 골라 그 범주의 권한을 적용한다.

1. 실행 사용자가 파일의 소유자이면 → 소유자 권한만 적용
2. 소유자가 아니고 파일의 그룹에 속하면 → 그룹 권한만 적용
3. 둘 다 아니면 → 기타 사용자 권한 적용

이 규칙에서 중요한 결과가 나온다. 소유자인데 소유자 권한이 `r--`이면, 그룹과 기타 사용자에게 `rw-`가 열려 있어도 **소유자는 쓸 수 없다.** 또 파일 내용이 그대로여도 주인이 바뀌면 나는 더 이상 소유자의 권한을 적용받지 못하고 다른 범주로 분류된다. 뒤의 "Permission denied" 실험에서 이 규칙이 그대로 나타난다.

### 같은 권한이 파일과 폴더에서 다르게 작동한다

| 권한 | 파일에서의 의미 | 폴더에서의 의미 |
|---|---|---|
| 읽기 `r` | 내용을 본다 | 폴더 안의 **이름 목록**을 본다 |
| 쓰기 `w` | 내용을 수정한다 | 폴더 안의 항목을 **추가·삭제·이름 변경**한다 (실행 권한 `x`도 함께 필요) |
| 실행 `x` | 프로그램으로 실행할 수 있다 | 폴더에 **들어가거나 그 안의 파일에 접근(통과)**한다 |

실행 권한을 줘도 일반 문서가 프로그램으로 바뀌지는 않는다. 실행할 내용이 있는 파일에만 의미가 있다. 폴더의 `x`는 통과 권한이어서, 폴더에 들어갈 수 있어도 그 안의 파일을 읽으려면 **그 파일의 읽기 권한**이 따로 필요하다. 실제 작업에는 여러 권한이 함께 필요한 경우가 많다.

두 가지 구분을 눈여겨봐야 한다.

- **파일 안의 글을 고치는 것**은 그 파일의 권한과 관계가 있다.
- **폴더 목록에서 파일을 지우는 것**은 파일이 아니라 **그 폴더의 권한**(쓰기+실행)과 관계가 있다. 파일 자체가 읽기 전용이어도 폴더에 쓰기 권한이 있으면 지울 수 있다(삭제 확인 질문은 나온다). `/tmp`처럼 폴더 권한 끝에 `t`가 붙은(`drwxrwxrwt`) 스티키 비트 폴더는 자기 파일만 지울 수 있도록 제한한다.

## 숫자 표기는 허용한 권한을 묶은 표현이다

읽기는 4, 쓰기는 2, 실행은 1로 대응시켜 허용한 값을 **더하면** 한 자리 숫자가 된다. 이 숫자를 소유자, 그룹, 기타 사용자 순서로 나란히 적는다.

| 숫자 | 계산 | 표시 | 의미 |
|---|---|---|---|
| 7 | 4+2+1 | `rwx` | 읽기, 쓰기, 실행 |
| 6 | 4+2 | `rw-` | 읽기, 쓰기 |
| 5 | 4+1 | `r-x` | 읽기, 실행 |
| 4 | 4 | `r--` | 읽기만 |
| 3 | 2+1 | `-wx` | 쓰기, 실행 |
| 2 | 2 | `-w-` | 쓰기만 |
| 1 | 1 | `--x` | 실행만 |
| 0 | 0 | `---` | 없음 |

| 숫자 권한 | 표시 | 의미 |
|---|---|---|
| `644` | `rw-r--r--` | 소유자 읽기·쓰기, 그룹과 기타는 읽기만 |
| `600` | `rw-------` | 소유자만 읽기·쓰기 |
| `400` | `r--------` | 소유자만 읽기 |
| `755` | `rwxr-xr-x` | 소유자 모든 권한, 나머지는 읽기·실행 |
| `700` | `rwx------` | 소유자만 읽기·쓰기·실행 |

숫자가 크다고 무조건 좋은 설정은 아니다. 필요한 권한만 허용하는 것이 안전하다. 같은 숫자도 파일과 폴더에서 뜻이 다르다는 점을 기억해야 한다.

### chmod는 접근 권한을 바꾼다

`chmod`는 누가 파일을 읽고 고치고 실행할 수 있는지 정한다. 숫자로 한꺼번에 지정하거나, 문자로 필요한 부분만 바꿀 수 있다.

```bash
chmod 644 note.txt      # 숫자: 소유자 읽기·쓰기, 그룹과 기타는 읽기만
chmod 600 note.txt      # 소유자에게만 읽기·쓰기
chmod 700 gate          # 폴더: 소유자에게 읽기·쓰기·통과
chmod u+x gate          # 문자: 소유자에게 실행(통과) 권한만 추가
```

| 문자 표기 | 의미 |
|---|---|
| `u` / `g` / `o` / `a` | 소유자 / 그룹 / 기타 / 전체 |
| `+` / `-` / `=` | 권한 추가 / 제거 / 정확히 지정 |
| `r` / `w` / `x` | 읽기 / 쓰기 / 실행 |
| 예: `u+x`, `g-w`, `o-rwx`, `u=rw,go=r` | 소유자에게 x 추가, 그룹에서 w 제거, 기타 권한 모두 제거, 소유자 rw·나머지 r 지정 |

`u+x`는 나머지 권한을 숫자로 다시 지정하지 않고 **필요한 부분만** 바꾸므로, 일부만 고쳐야 할 때 실수가 적다.

## 파일과 폴더의 권한을 직접 비교해 보려면 어떻게 하는가

`permission-lab`에서 같은 숫자 권한이 파일과 폴더에서 다르게 작동하는지 확인한다.

```bash
mkdir -p ~/linux-lab/permission-lab/gate
cd ~/linux-lab/permission-lab
echo "hello permission" > note.txt
echo "inside gate" > gate/inside.txt
stat -c '%A %a %U:%G %n' note.txt gate gate/inside.txt
```

`stat -c '%A %a %U:%G %n'`은 표시 형태의 권한, 숫자 권한, 소유자:그룹, 이름을 한 줄에 보여 준다. 새 파일의 기본 권한은 환경 설정(umask)에 따라 정해지고 Ubuntu에서는 보통 `664`(파일), `775`(폴더)다. 이 기본값이 정해지는 원리는 뒤의 umask 절에서 다룬다.

### 파일의 읽기와 쓰기 비교

```bash
chmod 400 note.txt
cat note.txt                  # hello permission  (읽기 가능)
echo "edit" >> note.txt       # -bash: note.txt: Permission denied  (쓰기 불가)

chmod 600 note.txt
echo "edit" >> note.txt       # 성공
cat note.txt
```

`400`은 소유자에게 읽기만 허용하므로 내용은 볼 수 있지만 수정은 막힌다. `600`으로 바꾸면 소유자가 쓸 수 있다. `root` 권한(`sudo`)으로 실행하면 이 제한을 무시하고 쓸 수 있으므로, 권한 실험은 일반 사용자로 해야 한다.

### 폴더의 읽기·쓰기·실행(통과) 비교

폴더에서는 `ls`의 색상 표시가 실험 결과를 가릴 수 있다. 색상을 입히려면 각 항목의 정보를 읽어야 하는데, 통과 권한이 없는 폴더에서는 이 과정에서 오류가 섞일 수 있기 때문이다. 그래서 `--color=never`로 색상을 끄고 목록에 나온 이름과 권한 실험 결과를 확인한다.

```bash
ls -1 --color=never gate
```

`gate`의 권한을 바꿔 가며 네 가지 작업을 시도하고 결과를 비교한다.

```bash
chmod 700 gate
ls -1 --color=never gate; cat gate/inside.txt; cd gate && cd ..

chmod 400 gate
ls -1 --color=never gate      # inside.txt   (이름 목록은 보인다)
cat gate/inside.txt           # cat: gate/inside.txt: Permission denied
cd gate                       # -bash: cd: gate: Permission denied

chmod 100 gate
ls -1 --color=never gate      # ls: cannot open directory 'gate': Permission denied
cat gate/inside.txt           # inside gate  (이름을 알면 통과해서 읽을 수 있다)
cd gate && cd ..              # 이동 가능

chmod 500 gate
ls -1 --color=never gate      # inside.txt
cat gate/inside.txt           # inside gate
touch gate/new.txt            # touch: cannot touch 'gate/new.txt': Permission denied

chmod 700 gate                # 실험 후 원래대로 복구
```

| 폴더 권한 | 이름 목록 보기 | 안의 파일 읽기 | 들어가기(`cd`) | 파일 만들기·삭제 |
|---|---|---|---|---|
| `700` (`rwx`) | 가능 | 가능 | 가능 | 가능 |
| `400` (`r--`) | 가능 | **불가** | **불가** | 불가 |
| `100` (`--x`) | **불가** | 가능 (이름을 알 때) | 가능 | 불가 |
| `500` (`r-x`) | 가능 | 가능 | 가능 | **불가** |

폴더의 `400`은 이름 목록은 볼 수 있지만 실행(`x`) 권한이 없어 안의 파일에는 접근할 수 없다. 폴더 안의 파일에 접근하려면 실행(`x`)이 필요하고, 안의 항목을 추가하거나 지우려면 쓰기(`w`)와 실행(`x`)이 함께 필요하다. 폴더에 `600`을 적용하면 통과 권한이 빠진다는 점도 같은 원리다.

### 현업에서는 권한을 어디에 신경 쓰는가

- **SSH 개인 키**: 접속에 쓰는 키 파일은 소유자만 읽을 수 있어야 한다. 권한이 넓으면 `UNPROTECTED PRIVATE KEY FILE!` 경고와 함께 키 사용이 거부되므로 `chmod 400`이나 `600`으로 맞춘다. 키를 담는 `~/.ssh` 폴더는 보통 `700`이다.
- **스크립트 실행**: `./deploy.sh`가 `Permission denied`로 실패하면 파일에 실행 권한이 없는 경우가 많다. `chmod u+x deploy.sh`로 필요한 부분만 추가한다.
- **웹 서버와 서비스 계정**: nginx 같은 서비스는 전용 계정으로 실행되므로, 그 계정이 문서 파일을 읽을 수 있고 파일까지 가는 **모든 상위 폴더를 통과**할 수 있어야 한다. 오류 로그에 `(13: Permission denied)`가 보이면 권한 문제다.
- **재귀 변경은 조심한다**: `chmod -R 755 폴더`는 안의 일반 파일까지 모두 실행 가능하게 만든다. 폴더에만 통과 권한을 주려면 대문자 `X`를 쓴다(`chmod -R u=rwX,go=rX 폴더`).
- **`chmod 777`은 피한다**: 모든 사용자에게 모든 권한을 주면 당장의 증상은 사라지지만, 의도하지 않은 접근까지 허용한다.

## Permission denied의 원인은 어떻게 찾는가

같은 `Permission denied`도 원인이 다를 수 있다. 그래서 메시지가 나오면 바로 권한을 넓히지 말고 정해진 순서로 확인한다.

| 순서 | 확인할 것 | 명령 |
|---|---|---|
| 1 | 지금 누구로 실행하는가 | `whoami`, `id` |
| 2 | 파일의 소유자와 권한이 무엇인가 | `ls -l 파일` |
| 3 | 파일까지 가는 상위 폴더 중 막힌 곳이 있는가 | `ls -ld 폴더`, `namei -l 전체경로` |
| 4 | 필요한 부분만 고친다 | `chown`, `chmod u+x` 등 |
| 5 | 같은 조건으로 다시 시험한다 | 처음 실패했던 사용자로 같은 명령 |

사용자 → 소유권 → 파일 권한 → 상위 경로 순서다. 이어지는 두 실험으로 원인이 서로 다른 두 사례를 복구해 본다.

```bash
mkdir -p ~/linux-lab/permission-fix/gate
cd ~/linux-lab/permission-fix
```

### 실험 1: 파일의 주인이 바뀌어 읽지 못하는 경우

정상 파일을 만들고 소유자만 읽을 수 있게 한 뒤, 일부러 소유자를 `root`로 바꾼다.

```bash
echo "owner note" > owner-note.txt
chmod 600 owner-note.txt
cat owner-note.txt                         # owner note   (정상)

sudo chown root:root owner-note.txt
cat owner-note.txt                         # cat: owner-note.txt: Permission denied
```

`chown`은 파일이나 폴더의 **소유자와 소유 그룹**을 바꾼다. `사용자:그룹` 뒤에 대상을 적는다. `root:root`는 사용자와 그룹을 모두 root로 정한다는 뜻이다. 파일 내용은 그대로인데 읽을 수 없게 되었다. 순서대로 원인을 확인한다.

```bash
whoami                      # ubuntu
ls -l owner-note.txt        # -rw------- 1 root root 11 Dec  2 10:05 owner-note.txt
```

1. 실행 사용자는 `ubuntu`다.
2. 파일의 소유자는 `root`이고 권한은 `600`(소유자만 읽기·쓰기)이다.
3. `ubuntu`는 소유자도 아니고 `root` 그룹의 구성원도 아니므로 **기타 사용자**로 분류되고, 기타 사용자에게는 아무 권한이 없다.

원인은 권한 숫자가 아니라 **소유권**이다. 파일 내용과 `600` 권한은 정상이었고, 주인이 바뀌면서 나는 더 이상 소유자 권한을 적용받지 못하게 되었다.

#### 소유자를 바꿀 일인가, 허용 범위를 바꿀 일인가

| 구분 | 정하는 것 | 이럴 때 고친다 | 명령 |
|---|---|---|---|
| 소유권 | 파일의 주인과 그룹 | 주인이 예상한 사용자가 아닐 때 | `chown` |
| 권한 | 누가 어떤 작업을 할 수 있는지 | 주인은 맞는데 필요한 권한이 부족할 때 | `chmod` |

주인이 잘못됐다면 주인을 바로잡고, 필요한 권한만 부족하다면 그 부분을 고친다. 이 경우 주인이 잘못되었으므로 소유자를 되돌린다.

```bash
sudo chown ubuntu:ubuntu owner-note.txt
ls -l owner-note.txt        # -rw------- 1 ubuntu ubuntu ...
cat owner-note.txt          # owner note
```

여기서 흔한 착각이 있다. 문제가 생긴 상태에서 `sudo cat owner-note.txt`로 열면 내용이 보이지만, **관리자로 열었다고 원래 사용자의 문제가 해결된 것은 아니다.** `root`는 대부분의 권한 검사를 통과하기 때문이다. 복구를 확인하려면 처음 실패했던 사용자(`ubuntu`)로 같은 명령을 다시 실행해야 한다.

`chown`에는 변형이 있다. `chown :lab-team 파일`처럼 사용자를 비우고 `:그룹`만 적으면 소유 그룹만 바뀐다. 앞 글에서 만든 공동 작업 그룹을 파일의 그룹으로 지정할 때 쓸 수 있다.

### 실험 2: 파일은 정상인데 상위 폴더에서 막히는 경우

파일 자체는 읽을 수 있는 권한인데, 파일까지 가는 폴더의 통과 권한을 일부러 뺀다.

```bash
echo "path note" > gate/path-note.txt
chmod 600 gate                               # 폴더에서 실행(통과) 권한 제거
cat gate/path-note.txt                       # cat: gate/path-note.txt: Permission denied
ls -l gate/path-note.txt                     # ls: cannot access 'gate/path-note.txt': Permission denied
```

1. `whoami`로 확인한 사용자는 `ubuntu`로 동일하다.
2. 파일의 소유자와 권한을 보려 해도 `ls -l`이 접근 오류를 낸다. 파일 정보를 읽기 전에 **경로의 어딘가에서 막혔다는 신호**다.
3. 이때 `namei`로 경로 중간을 점검한다.

#### namei로 막힌 지점을 찾는다

`namei`는 파일까지 가는 길에 있는 폴더들을 하나씩 보여 준다. 마지막 파일은 읽을 수 있어도 중간 폴더를 통과하지 못해 막힐 수 있는데, 그 지점을 찾을 때 쓴다.

```bash
namei -l /home/ubuntu/linux-lab/permission-fix/gate/path-note.txt
```

```text
f: /home/ubuntu/linux-lab/permission-fix/gate/path-note.txt
drwxr-xr-x root   root   /
drwxr-xr-x root   root   home
drwxr-x--- ubuntu ubuntu ubuntu
drwxrwxr-x ubuntu ubuntu linux-lab
drwxrwxr-x ubuntu ubuntu permission-fix
drw------- ubuntu ubuntu gate
                         path-note.txt - Permission denied
```

확인할 파일의 **전체 경로**를 적는다(사용자 이름이 다르면 경로를 바꾼다). `-l`은 지나가는 폴더마다 누가 주인이고 어떤 접근을 허용하는지 자세히 보여 준다. 출력은 환경마다 조금 다르다. 위 결과에서 `gate`의 권한이 `drw-------`이라서 **소유자에게 `x`가 없다.** 마지막 줄의 `path-note.txt - Permission denied`는 그 앞 폴더인 `gate`를 통과하지 못했다는 뜻이다. 파일 권한이 아니라 **상위 폴더**가 원인이다.

필요한 권한만 추가한다.

```bash
chmod u+x gate
cat gate/path-note.txt                       # path note
```

`u+x`는 소유자에게 실행 권한(폴더에서는 통과 권한)을 더하고, 나머지 권한은 건드리지 않는다. 모두에게 `777`을 주지 않고도 해결된다.

### 복구한 뒤에는 같은 조건으로 다시 시험한다

수정한 뒤에는 **처음 실패했던 때와 같은 사용자, 같은 명령**으로 다시 실행해 성공하는지 확인한다.

```bash
whoami                                        # ubuntu
cat owner-note.txt gate/path-note.txt         # 두 파일 모두 정상 출력
```

모든 사람에게 모든 권한을 주면(`chmod -R 777`) 당장의 증상은 사라질 수 있지만, 의도하지 않은 접근까지 허용하게 된다. 원인을 찾아 필요한 부분만 고치는 것이 안전하다.

### 다른 사용자로 접근해 보며 확인하기

연습 계정이 남아 있다면 `sudo -u`로 다른 사용자의 권한으로 같은 파일을 읽어 볼 수 있다.

```bash
sudo -u lab-alice cat /home/ubuntu/linux-lab/permission-fix/gate/path-note.txt
```

`lab-alice`는 `ubuntu`의 파일에 대해 기타 사용자이므로, 파일 권한과 상위 폴더 권한(특히 홈 폴더가 `750`인 환경)에 따라 거부될 수 있다. 같은 파일이 사용자마다 다르게 보이는 이유를 직접 확인하는 방법이다.

## Permission denied가 나오는 다른 흔한 원인은 무엇인가

| 상황 | 단서 | 확인과 대응 |
|---|---|---|
| 스크립트에 실행 권한이 없다 | `./run.sh: Permission denied` | `ls -l`에서 `x` 확인 후 `chmod u+x` |
| 폴더에 쓰기·실행 권한이 없다 | `touch`, 저장, 삭제가 거부됨 | `ls -ld 폴더`로 폴더 권한 확인 |
| 소유자·그룹이 다르다 | `ls -l`의 소유자가 예상과 다름 | `chown`으로 정정 |
| 그룹에 가입했는데 적용 안 됨 | `id 사용자`에는 보이는데 `groups`에는 안 보임 | 새로 로그인한 셸에서 확인 |
| 같은 그룹인데 다른 사람이 만든 파일을 수정할 수 없다 | `ls -l`에서 그룹 칸에 `w`가 없거나 그룹이 팀 그룹이 아님 | 공유 폴더의 setgid와 만든 사람의 umask 확인 (아래 절) |
| `sudo ... > 파일` | 리다이렉션만 거부됨 | `... \| sudo tee 파일` 사용 |
| 실행 금지로 마운트된 위치 | 실행 권한이 있어도 실행 거부 | 마운트 옵션(`noexec`) 확인 |
| 컨테이너 볼륨 | 컨테이너 사용자 번호와 볼륨 소유자 번호 불일치 | 컨테이너의 `runAsUser`, `fsGroup`과 소유권 확인 |
| 권한 표시는 맞는데 거부됨 | 보안 모듈(AppArmor 등)이 막는 경우 | 시스템 로그 확인 |

권한 비트만으로 설명되지 않는 경우도 있으므로 위 순서로 확인한 뒤에도 원인이 안 보이면 로그를 본다. 쿠버네티스에서 볼륨에 쓰지 못하는 문제는 대개 컨테이너 프로세스의 사용자·그룹 번호와 볼륨의 소유권이 맞지 않아서 생기므로, 이 글의 `id`, `ls -l`, `chown` 개념이 그대로 적용된다.

## 새 파일은 어떤 권한으로 시작하는가

앞의 실험에서 `echo "..." > note.txt`로 만든 파일은 우리가 권한을 정하지 않았는데도 `-rw-rw-r--` 같은 권한으로 시작했다. 처음부터 주어지는 권한에도 기준이 있고, 그 기준이 **umask**다.

### umask는 새 항목에서 뺄 권한을 정한다

프로그램은 파일이나 폴더를 만들 때 권한을 요청한다. 일반 파일은 보통 실행 권한 없이 `666`(`rw-rw-rw-`)을, 폴더는 들어갈 수 있도록 실행 권한까지 포함해 `777`(`rwxrwxrwx`)을 요청한다. `umask`는 이 요청에서 **빼둘 권한**을 정한다. 그래서 같은 umask라도 파일과 폴더의 결과가 다르다. 한 가지 기억할 점이 있다. umask는 앞으로 만들 항목의 권한을 제한할 뿐이고, **이미 있는 파일의 권한은 바꾸지 않으며** 권한을 더하는 설정도 아니다.

```bash
umask
# 0002      ← 예시. Ubuntu 일반 사용자는 0002 또는 0022인 경우가 많다
umask -S
# u=rwx,g=rwx,o=rx    ← 허용되는 권한을 문자로 표시
```

출력의 맨 앞 `0`은 특수 권한 자리이고, 이어지는 세 자리가 소유자, 그룹, 기타 사용자에게서 뺄 권한이다.

| umask | 파일 (666 요청) | 폴더 (777 요청) | 빼는 것 |
|---|---|---|---|
| `022` | `644` (`rw-r--r--`) | `755` (`rwxr-xr-x`) | 그룹과 기타의 쓰기 |
| `002` | `664` (`rw-rw-r--`) | `775` (`rwxrwxr-x`) | 기타의 쓰기 |
| `027` | `640` (`rw-r-----`) | `750` (`rwxr-x---`) | 그룹의 쓰기, 기타의 모든 권한 |
| `007` | `660` (`rw-rw----`) | `770` (`rwxrwx---`) | 기타의 모든 권한 |

`027`은 그룹의 쓰기 권한과 그 밖의 사용자의 모든 권한을 빼고, `007`은 그 밖의 사용자의 모든 권한을 뺀다. 계산은 숫자 빼기가 아니라 **권한 비트를 지우는 방식**이다. 예를 들어 파일에 `033`을 적용하면 `666`에서 `033`을 뺀 `633`이 아니라, 쓰기·실행 비트를 지운 `644`가 된다. 숫자 빼기로 외우지 말고 "요청한 권한 중 umask에 적힌 권한을 지운다"고 이해한다.

### 별도 셸에서 바꾼 umask는 원래 셸에 남는가

umask는 **현재 셸과 그 셸이 실행하는 프로그램**에만 적용된다. 실습은 별도의 Bash를 실행해서 진행하면 원래 셸의 설정을 건드리지 않고 비교할 수 있다.

```bash
mkdir -p ~/linux-lab/umask-lab && cd ~/linux-lab/umask-lab
umask                              # 0002 (원래 셸의 값을 기록해 둔다)
touch before.txt

bash                               # 별도 Bash 시작 (프롬프트는 같아 보인다)
umask 027
touch after.txt
mkdir after-dir
ls -ld before.txt after.txt after-dir
# -rw-rw-r-- 1 ubuntu ubuntu ... before.txt     ← 이미 있던 파일은 그대로
# -rw-r----- 1 ubuntu ubuntu ... after.txt      ← 640
# drwxr-x--- 2 ubuntu ubuntu ... after-dir      ← 750
exit                               # 원래 셸로 복귀

umask                              # 0002 (바꾼 값이 원래 셸에 남지 않는다)
```

세 가지를 확인한다.

1. 이미 있던 `before.txt`의 권한은 바뀌지 않았다.
2. 같은 `027`인데 파일은 `640`, 폴더는 `750`이다. 파일은 실행 권한을 요청하지 않았기 때문이다.
3. `exit`로 별도 Bash를 나오면 원래 셸의 umask는 그대로다.

### 현업에서는 umask를 어디에 쓰는가

- 서버의 사용자별 기본값은 로그인 설정(PAM 설정, `/etc/login.defs`, 셸 설정 파일 등)으로 정해지며 배포판과 사용자 생성 방식마다 다르다. 그래서 공유 작업 전에 **각 사용자의 새 로그인 셸에서 `umask`를 직접 확인한다.**
- 개인 자료를 다루는 사용자는 `umask 077`을 써서 새 파일이 소유자에게만 열리게 하기도 한다.
- 계속 적용하려면 `~/.bashrc` 같은 설정 파일에 `umask` 줄을 추가한다. 셸에서 직접 입력한 값은 그 셸을 닫으면 사라진다.
- 스크립트나 서비스가 만드는 파일의 권한이 예상과 다르면 해당 프로세스의 umask를 의심한다.

## 공유 폴더에서 함께 고치려면 무엇을 맞춰야 하는가

두 사용자가 한 폴더에서 서로의 파일을 고치려면 **두 가지가 함께 맞아야 한다.**

| 필요한 조건 | 의미 | 맞추는 방법 |
|---|---|---|
| 새 파일의 **그룹**이 팀 그룹이다 | 소유자가 아닌 팀원이 그룹 권한을 적용받는다 | 폴더에 setgid 설정 |
| 그 그룹에 **쓰기 권한**이 있다 | 같은 그룹이어도 `w`가 없으면 수정할 수 없다 | 만든 사람의 umask(`002`, `007` 등) |

하나라도 빠지면 팀원이 만든 파일을 고칠 수 없다. 같은 그룹을 이어받는 것과 새 파일에 그룹 쓰기 권한이 생기는 것은 별개이므로 umask도 함께 확인해야 한다.

### 폴더에 setgid를 설정하면 그룹 상속이 일어난다

기본적으로 새 파일의 그룹은 **만든 사용자의 기본 그룹**이다. 폴더에 **setgid**를 설정하면 그 안에서 만든 항목이 **폴더의 그룹을 이어받는다.** 이를 그룹 상속이라고 한다. 하위 폴더에도 setgid가 이어진다.

`chmod`의 네 자리 숫자에서 맨 앞 자리가 특수 권한이다.

| 맨 앞 자리 | 이름 | 폴더에서의 효과 | `ls -l` 표시 |
|---|---|---|---|
| `4` | setuid | (폴더에서는 보통 사용하지 않음) | 소유자 `x` 자리 `s` |
| `2` | setgid | 새 항목이 폴더의 그룹을 이어받음 | 그룹 `x` 자리 `s` |
| `1` | 스티키 비트 | 자기 파일만 삭제할 수 있음 | 기타 `x` 자리 `t` |

`chmod 2770 폴더`는 앞의 `2`로 setgid를 설정하고, 뒤의 `770`으로 소유자와 그룹에 읽기·쓰기·실행을 허용하며 그 밖의 사용자는 막는다. 기존 권한을 유지한 채 setgid만 더할 때는 `chmod g+s 폴더`도 쓴다. setgid가 설정되면 목록에서 그룹 실행 자리가 `s`로 보인다(`drwxrws---`). 그 자리에 `x`가 없으면 대문자 `S`로 표시된다.

### 준비: 연습 사용자와 공유 폴더를 만든다

앞 글에서 만든 `lab-alice`, `lab-bob`, `lab-team`을 사용한다. 정리하지 않았다면 그대로 있고, 정리했다면 앞 글의 방법으로 다시 만든다.

```bash
id lab-alice          # groups에 lab-team이 보여야 한다
id lab-bob

sudo mkdir /srv/linux-lab-share
sudo chown root:lab-team /srv/linux-lab-share
sudo chmod 770 /srv/linux-lab-share
ls -ld /srv/linux-lab-share
# drwxrwx--- 2 root lab-team 4096 Dec  2 11:00 /srv/linux-lab-share
```

`/srv`는 서버가 제공하는 자료를 두는 관례적인 위치다. 폴더의 그룹을 `lab-team`으로 하고 `770`을 적용했으므로 팀원만 들어갈 수 있다. 이 상태가 **setgid를 설정하기 전**이고, 이 상태에서 먼저 문제를 확인한다. 각 사용자로 작업할 때는 새 로그인 셸을 열어 `umask`와 소속 그룹을 확인한다. 아래 실험은 `umask`가 `0002`라고 가정하며, 다르면 해당 셸에서 `umask 002`를 실행한 뒤 진행한다.

### 실험 A: setgid가 없을 때

```bash
sudo -i -u lab-alice
id                                  # groups=...,lab-team 확인
umask                               # 0002 아니면 umask 002
cd /srv/linux-lab-share
echo "from alice" > a.txt
ls -l a.txt
# -rw-rw-r-- 1 lab-alice lab-alice 11 Dec  2 11:05 a.txt    ← 그룹이 lab-alice
exit

sudo -i -u lab-bob
cd /srv/linux-lab-share
cat a.txt                           # from alice   (기타 사용자에게 읽기가 열려 있어 읽힌다)
echo "edit by bob" >> a.txt         # -bash: a.txt: Permission denied
exit
```

새 파일의 그룹이 `lab-team`이 아니라 만든 사람의 기본 그룹 `lab-alice`다. `lab-bob`은 이 파일에서 소유자도 그룹 구성원도 아닌 **기타 사용자**로 분류되어 읽기만 가능하다. 앞에서 정리한 범주 판단 규칙이 그대로 적용된 결과다.

### 실험 B: setgid를 설정한 뒤

```bash
sudo chmod 2770 /srv/linux-lab-share
ls -ld /srv/linux-lab-share
# drwxrws--- 2 root lab-team 4096 Dec  2 11:10 /srv/linux-lab-share
```

이제 두 사용자가 번갈아 만들고 고쳐 확인한다.

```bash
sudo -i -u lab-alice
cd /srv/linux-lab-share
umask                               # 0002 확인
echo "from alice" > b.txt
mkdir sub
ls -ld b.txt sub
# -rw-rw-r-- 1 lab-alice lab-team 11 Dec  2 11:12 b.txt
# drwxrwsr-x 2 lab-alice lab-team 4096 Dec  2 11:12 sub     ← 하위 폴더에도 setgid가 이어짐
exit

sudo -i -u lab-bob
cd /srv/linux-lab-share
echo "edit by bob" >> b.txt          # 성공
echo "from bob" > c.txt
ls -l c.txt
# -rw-rw-r-- 1 lab-bob lab-team 9 Dec  2 11:13 c.txt
exit

sudo -i -u lab-alice
echo "edit by alice" >> /srv/linux-lab-share/c.txt    # 성공
exit
```

새 파일의 그룹이 모두 `lab-team`이 되었고, 그룹에 쓰기 권한(`rw-rw-r--`)이 있어 서로 고칠 수 있다. 다만 setgid는 **앞으로 만드는 항목에만** 적용된다. 실험 A의 `a.txt`는 여전히 그룹이 `lab-alice`다. 이미 있는 파일은 그룹을 직접 바로잡아야 한다.

```bash
sudo chown :lab-team /srv/linux-lab-share/a.txt
ls -l /srv/linux-lab-share/a.txt
```

### 실험 C: 그룹을 이어받아도 umask 때문에 막히는 경우

```bash
sudo -i -u lab-alice
umask 027                           # 이 셸에서만 적용
cd /srv/linux-lab-share
echo "from alice" > d.txt
ls -l d.txt
# -rw-r----- 1 lab-alice lab-team 11 Dec  2 11:20 d.txt     ← 그룹은 lab-team, 그룹 쓰기 없음
exit

sudo -i -u lab-bob
cd /srv/linux-lab-share
cat d.txt                           # from alice   (그룹 읽기는 가능)
echo "edit by bob" >> d.txt         # -bash: d.txt: Permission denied
exit
```

그룹은 `lab-team`으로 상속되었지만 `027`이 그룹의 쓰기 권한을 빼서 수정할 수 없다. 앞의 원인 확인 순서(사용자 → 소유권 → 파일 권한 → 상위 경로)로 보면 **파일 권한** 단계의 문제다. 파일의 주인인 `lab-alice`가 필요한 부분만 고친다.

```bash
sudo -i -u lab-alice
chmod g+w /srv/linux-lab-share/d.txt
exit
```

`lab-bob`은 소유자가 아니므로 이 파일의 권한을 직접 바꿀 수 없다. 앞으로 만들 파일에도 그룹 쓰기가 생기게 하려면 작업 전에 `umask 002`나 `umask 007`로 맞춘다.

### 공유 폴더를 운영할 때 알아둘 점

- **서로의 파일 삭제**: `770` 폴더에서는 쓰기·실행 권한이 있는 팀원이 다른 사람의 파일도 지울 수 있다. 삭제를 자기 파일로 제한하려면 스티키 비트를 더해 `3770`을 쓴다.
- **`777`은 해법이 아니다**: 팀 밖의 사용자까지 접근하게 되므로, 그룹과 폴더 권한으로 범위를 정한다.
- **그룹만으로 부족할 때**: 사용자별로 세밀하게 권한을 나눠야 하면 ACL(`setfacl`, `getfacl`)을 사용할 수 있다.
- **컨테이너와의 연결**: 쿠버네티스 Pod의 `fsGroup`은 볼륨의 그룹을 지정하고 새 파일이 그 그룹을 갖도록 setgid 방식으로 동작한다. 공유 폴더에서 맞춘 "그룹 상속"과 같은 개념이다.

실습이 끝나면 공유 폴더를 정리한다. 삭제 전에 경로가 맞는지 확인한다.

```bash
ls -ld /srv/linux-lab-share
sudo rm -r /srv/linux-lab-share
```

## 용어 정리

| 용어 | 설명 |
|---|---|
| 소유자 (user) | 파일의 주인인 사용자 |
| 그룹 (group) | 파일에 지정된 소유 그룹. 그 구성원에게 그룹 권한이 적용됨 |
| 기타 사용자 (other) | 소유자도 아니고 그룹의 구성원도 아닌 모든 사용자 |
| 읽기 `r` / 쓰기 `w` / 실행 `x` | 파일에서는 내용 보기 / 수정 / 프로그램 실행, 폴더에서는 목록 보기 / 항목 추가·삭제 / 통과 |
| 통과 권한 | 폴더의 실행(`x`) 권한. 폴더에 들어가거나 안의 파일에 접근할 수 있게 함 |
| 숫자 권한 | 읽기 4, 쓰기 2, 실행 1을 더한 한 자리 숫자를 소유자·그룹·기타 순으로 적은 표기 |
| `chmod` | 접근 권한을 바꾸는 명령 (`644`, `u+x` 등) |
| `chown` | 소유자와 소유 그룹을 바꾸는 명령 (`사용자:그룹`) |
| `namei -l` | 파일까지 가는 경로의 폴더마다 소유자와 권한을 보여 주는 명령 |
| `stat -c` | 형식을 지정해 파일의 권한, 소유자 등을 출력하는 명령 |
| 스티키 비트 | 폴더 권한 끝의 `t`. 자기 파일만 삭제할 수 있게 제한 (`/tmp`) |
| umask | 새 파일과 폴더를 만들 때 요청한 권한에서 뺄 권한을 정하는 설정. 기존 파일은 바꾸지 않음 |
| Permission denied | 실행 사용자에게 필요한 권한이 없어 접근이 거부되었다는 메시지 |
| setgid | 폴더에 설정하면 그 안에서 만든 항목이 폴더의 그룹을 이어받게 하는 특수 권한 (`chmod 2770`, `ls -l`의 `s`) |
| 그룹 상속 | setgid 폴더 안의 새 항목이 만든 사람의 기본 그룹이 아니라 폴더의 그룹을 갖는 동작 |
| 공유 폴더 | 같은 그룹의 사용자들이 함께 읽고 고치도록 그룹과 권한을 맞춘 폴더 (`root:lab-team`, `2770`) |
