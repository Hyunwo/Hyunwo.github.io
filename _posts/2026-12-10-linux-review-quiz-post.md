---
layout: post
title: "Linux 복습 퀴즈 20문제: 서버 운영 기초부터 로그 분석까지"
date: 2026-12-10
categories: [Linux]
tags: [Linux, Ubuntu, Shell, Permission, Process, Log]
---

# Linux 복습 퀴즈: 서버 운영 기초부터 로그 분석까지

Linux 파트를 공부하면서 정리했던 내용을 다시 확인할 수 있도록 20문제 퀴즈를 만들었습니다.

명령어 이름을 단순히 외웠는지 확인하는 데서 끝내지 않고, 실제 Ubuntu 서버를 관리하는 상황에서 어떤 명령어와 개념을 적용해야 하는지 중심으로 구성했습니다.

- 범위: Linux 실습 준비, 경로·파일 관리, tar·링크, 사용자·그룹, 권한·umask, 셸·종료 상태, 리다이렉션, find·grep, 파이프, awk·sed, 프로세스, 작업 관리
- 문항: 20문제
- 유형: 객관식, 복수 선택, O/X
- 채점: 제출 즉시 점수와 문항별 해설 제공
- 사용 방법: 각 문항의 답을 선택하고 마지막에 채점하기를 누릅니다.

정답을 맞혔는지보다 **왜 그 명령어를 사용해야 하는지 설명할 수 있는지**를 확인해 보세요.

---

<div id="linux-quiz" class="linux-quiz">
  <div class="lq-header">
    <p class="lq-eyebrow">CLOUD INFRA LOG · LINUX REVIEW</p>
    <h2>Linux 복습 퀴즈</h2>
    <p>서버에서 마주칠 수 있는 상황으로 핵심 개념을 점검합니다.</p>
    <div class="lq-meta">
      <span>총 20문제</span><span>약 10~15분</span><span>초급~초중급</span>
    </div>
  </div>

  <div class="lq-progress-wrap">
    <div class="lq-progress-label"><span id="lq-progress-text">0 / 20 응답</span><span id="lq-progress-percent">0%</span></div>
    <div class="lq-progress"><div id="lq-progress-bar"></div></div>
  </div>

  <div id="lq-questions"></div>

  <div class="lq-actions">
    <button type="button" class="lq-submit" id="lq-submit">답안 제출하고 채점하기</button>
    <button type="button" class="lq-reset" id="lq-reset">처음부터 다시 풀기</button>
  </div>
  <div id="lq-result" class="lq-result" aria-live="polite" hidden></div>
  <p class="lq-footnote">※ 실제 서버에서 명령을 실행하기 전에는 대상 경로와 옵션을 확인하세요. 특히 삭제·권한 변경 명령은 운영 환경에서 신중하게 사용해야 합니다.</p>
</div>

<style>
#linux-quiz {
  --lq-border: var(--border-color, #d9dee7);
  --lq-muted: var(--text-muted, #687386);
  --lq-text: var(--text-color, #202938);
  --lq-panel: var(--code-bg, #f6f8fa);
  color: var(--lq-text);
  margin: 2rem 0;
  font-size: 0.97rem;
}
#linux-quiz * { box-sizing: border-box; }
#linux-quiz .lq-header {
  padding: 1.6rem; border: 1px solid var(--lq-border); border-radius: 16px;
  background: var(--lq-panel); margin-bottom: 1.3rem;
}
#linux-quiz .lq-eyebrow { margin: 0 0 .5rem; color: var(--lq-muted); font-size: .72rem; letter-spacing: .12em; font-weight: 700; }
#linux-quiz h2 { margin: 0 0 .55rem; font-size: 1.7rem; }
#linux-quiz .lq-header p { margin: .3rem 0; }
#linux-quiz .lq-meta { display: flex; flex-wrap: wrap; gap: .5rem; margin-top: 1rem; }
#linux-quiz .lq-meta span, #linux-quiz .lq-type {
  border: 1px solid var(--lq-border); border-radius: 999px; padding: .25rem .65rem;
  color: var(--lq-muted); font-size: .78rem;
}
#linux-quiz .lq-progress-wrap { margin: 1.2rem 0 1.5rem; }
#linux-quiz .lq-progress-label { display:flex; justify-content:space-between; color:var(--lq-muted); font-size:.82rem; margin-bottom:.45rem; }
#linux-quiz .lq-progress { height: 8px; border-radius: 99px; background: var(--lq-border); overflow:hidden; }
#linux-quiz .lq-progress div { height:100%; width:0; background:#39845b; transition:width .2s ease; }
#linux-quiz .lq-question {
  border: 1px solid var(--lq-border); border-radius: 14px; padding: 1.15rem;
  margin: 1rem 0; scroll-margin-top: 1rem;
}
#linux-quiz .lq-qtop { display:flex; justify-content:space-between; align-items:center; gap:.6rem; margin-bottom:.7rem; }
#linux-quiz .lq-number { color:var(--lq-muted); font-size:.82rem; font-weight:700; }
#linux-quiz .lq-prompt { font-weight:700; line-height:1.65; margin:.4rem 0 1rem; }
#linux-quiz .lq-options { display:grid; gap:.55rem; }
#linux-quiz .lq-option {
  display:flex; align-items:flex-start; gap:.65rem; padding:.75rem .85rem;
  border:1px solid var(--lq-border); border-radius:10px; cursor:pointer; line-height:1.5;
  transition:border-color .15s, background .15s;
}
#linux-quiz .lq-option:hover { border-color:#7b8ca5; }
#linux-quiz .lq-option:has(input:checked) { border-color:#39845b; background:rgba(57,132,91,.08); }
#linux-quiz .lq-option input { margin-top:.28rem; accent-color:#39845b; flex:0 0 auto; }
#linux-quiz code { overflow-wrap:anywhere; }
#linux-quiz .lq-feedback { margin-top:.85rem; padding:.85rem; border-radius:10px; background:var(--lq-panel); line-height:1.65; }
#linux-quiz .lq-feedback.good { border-left:4px solid #39845b; }
#linux-quiz .lq-feedback.bad { border-left:4px solid #c47b36; }
#linux-quiz .lq-feedback strong { display:block; margin-bottom:.25rem; }
#linux-quiz .lq-actions { display:flex; flex-wrap:wrap; gap:.65rem; margin:1.5rem 0; }
#linux-quiz button { border-radius:10px; padding:.8rem 1.1rem; font:inherit; font-weight:700; cursor:pointer; }
#linux-quiz .lq-submit { color:white; background:#286344; border:1px solid #286344; }
#linux-quiz .lq-reset { color:var(--lq-text); background:transparent; border:1px solid var(--lq-border); }
#linux-quiz button:disabled { opacity:.55; cursor:not-allowed; }
#linux-quiz .lq-result { padding:1.2rem; border:1px solid var(--lq-border); border-radius:14px; margin:1rem 0; }
#linux-quiz .lq-score { font-size:2rem; font-weight:800; margin:.2rem 0; }
#linux-quiz .lq-footnote { color:var(--lq-muted); font-size:.82rem; line-height:1.6; }
@media (max-width:600px) {
  #linux-quiz .lq-header { padding:1.15rem; }
  #linux-quiz h2 { font-size:1.4rem; }
  #linux-quiz .lq-question { padding:.9rem; }
  #linux-quiz .lq-actions { flex-direction:column; }
  #linux-quiz .lq-actions button { width:100%; }
}
</style>

<script>
(() => {
  const root = document.getElementById('linux-quiz');
  if (!root || root.dataset.initialized === 'true') return;
  root.dataset.initialized = 'true';

  // 정답 인덱스는 보기 배열의 0부터 시작하는 위치입니다.
  // multi 문항은 정답 인덱스를 모두 배열에 넣습니다.
  const questions = [
    {
      type: '객관식', prompt: 'Ubuntu 서버에 SSH로 접속한 뒤, 현재 작업 중인 디렉터리의 절대 경로를 확인하려고 한다. 어떤 명령어를 사용해야 할까?',
      options: ['<code>pwd</code>', '<code>whoami</code>', '<code>hostname</code>', '<code>ls -a</code>'], answer: [0],
      explain: '<code>pwd</code>는 현재 작업 디렉터리의 경로를 출력합니다. <code>whoami</code>는 현재 사용자, <code>hostname</code>은 호스트 이름을 확인합니다.'
    },
    {
      type: '객관식', prompt: '현재 위치가 <code>/home/ubuntu/project</code>일 때 <code>cd ..</code>를 실행하면 어디로 이동할까?',
      options: ['<code>/home/ubuntu</code>', '<code>/home</code>', '<code>/home/ubuntu/project</code>', '루트 디렉터리 <code>/</code>'], answer: [0],
      explain: '<code>..</code>는 현재 디렉터리의 부모 디렉터리를 뜻합니다. 따라서 한 단계 위인 <code>/home/ubuntu</code>로 이동합니다.'
    },
    {
      type: '객관식', prompt: '디렉터리 구조를 포함해 <code>app</code> 폴더를 <code>app-backup</code>으로 복사하려고 한다. 적절한 명령어는?',
      options: ['<code>cp -r app app-backup</code>', '<code>mv app app-backup</code>', '<code>touch app-backup</code>', '<code>cat app app-backup</code>'], answer: [0],
      explain: '<code>cp -r</code>은 디렉터리 내부까지 재귀적으로 복사합니다. <code>mv</code>는 복사가 아니라 이동 또는 이름 변경입니다.'
    },
    {
      type: '객관식', prompt: '로그와 설정 파일이 들어 있는 <code>logs/</code> 디렉터리를 gzip 압축을 포함한 tar 아카이브 <code>logs.tar.gz</code>로 만들려고 한다. 올바른 명령어는?',
      options: ['<code>tar -czf logs.tar.gz logs/</code>', '<code>tar -xzf logs.tar.gz logs/</code>', '<code>tar -tzf logs/ logs.tar.gz</code>', '<code>gzip -d logs.tar.gz</code>'], answer: [0],
      explain: '<code>c</code>는 아카이브 생성, <code>z</code>는 gzip 압축, <code>f</code>는 아카이브 파일명을 지정합니다. <code>x</code>는 압축 해제입니다.'
    },
    {
      type: '객관식', prompt: '원본 파일을 복제하지 않고 다른 경로에서 같은 파일 내용을 참조하도록 링크를 만들고 싶다. 원본 파일과 링크 대상이 같은 파일시스템에 있을 필요가 없는 방식은?',
      options: ['심볼릭 링크(<code>ln -s</code>)', '하드 링크(<code>ln</code>)', '일반 복사(<code>cp</code>)', '압축 파일(<code>tar</code>)'], answer: [0],
      explain: '심볼릭 링크는 대상 경로를 가리키는 별도 파일입니다. 경로를 통해 대상을 참조하므로 다른 파일시스템의 파일도 가리킬 수 있습니다. 하드 링크는 일반적으로 같은 파일시스템 안에서 같은 inode를 가리킵니다.'
    },
    {
      type: '객관식', prompt: '현재 로그인한 계정의 UID, 기본 GID, 보조 그룹 정보를 한 번에 확인하려고 한다. 어떤 명령어가 가장 적절할까?',
      options: ['<code>id</code>', '<code>pwd</code>', '<code>uname -r</code>', '<code>df -h</code>'], answer: [0],
      explain: '<code>id</code>는 사용자 ID와 그룹 ID 정보를 보여 줍니다. <code>groups</code>는 그룹 목록을 확인할 때 사용할 수 있지만 UID까지 함께 보여 주지는 않습니다.'
    },
    {
      type: '객관식', prompt: '파일 권한이 <code>-rwxr-x---</code>로 표시된다. 그룹에 속한 사용자가 이 파일에 대해 할 수 있는 작업은?',
      options: ['읽기와 실행', '읽기와 쓰기', '쓰기와 실행', '읽기·쓰기·실행 모두'], answer: [0],
      explain: '권한은 소유자(rwx), 그룹(r-x), 기타 사용자(---) 순서입니다. 그룹에는 읽기(r)와 실행(x)이 있고 쓰기(w)는 없습니다.'
    },
    {
      type: '객관식', prompt: '일반 파일의 기본 생성 권한이 666이고 현재 <code>umask</code>가 <code>027</code>이다. 새 파일의 권한은 무엇인가? (특수 권한 비트는 고려하지 않는다.)',
      options: ['<code>640</code>', '<code>750</code>', '<code>660</code>', '<code>600</code>'], answer: [0],
      explain: '일반 파일 기본 권한 666에서 umask 027이 차단하는 권한을 제외하면 640(rw-r-----)이 됩니다. 디렉터리 기본 권한은 보통 777을 기준으로 계산합니다.'
    },
    {
      type: '객관식', prompt: '현재 셸에서 <code>APP_ENV=production</code>을 설정했다. 이 값을 이후 실행되는 자식 프로세스에도 환경변수로 전달하려면 어떻게 해야 할까?',
      options: ['<code>export APP_ENV=production</code>', '<code>echo APP_ENV=production</code>', '<code>pwd APP_ENV=production</code>', '<code>unset APP_ENV</code>'], answer: [0],
      explain: '<code>export</code>는 셸 변수를 환경변수로 내보내 자식 프로세스가 상속할 수 있게 합니다. 단순 대입만 한 셸 변수는 기본적으로 자식 프로세스에 전달되지 않습니다.'
    },
    {
      type: '객관식', prompt: '명령어를 실행한 직후 그 명령의 성공 여부를 종료 상태 코드로 확인하려고 한다. 어떤 특수 변수를 확인해야 할까?',
      options: ['<code>$?</code>', '<code>$$</code>', '<code>$!</code>', '<code>$HOME</code>'], answer: [0],
      explain: '<code>$?</code>는 직전에 실행한 명령의 종료 상태를 담습니다. 관례적으로 0은 성공, 0이 아닌 값은 오류 또는 비정상 상태를 뜻합니다. 다른 명령을 실행하면 값이 바뀔 수 있습니다.'
    },
    {
      type: '객관식', prompt: '명령의 표준 출력은 <code>result.log</code>에 저장하고, 기존 파일 내용은 덮어쓰려고 한다. 어떤 리다이렉션을 사용해야 할까?',
      options: ['<code>&gt;</code>', '<code>&gt;&gt;</code>', '<code>2&gt;</code>', '<code>&lt;</code>'], answer: [0],
      explain: '<code>&gt;</code>는 표준 출력을 파일로 보내며 기존 파일이 있으면 내용을 덮어씁니다. <code>&gt;&gt;</code>는 기존 내용 뒤에 추가합니다.'
    },
    {
      type: '객관식', prompt: '표준 출력은 <code>out.log</code>에, 표준 오류는 <code>error.log</code>에 각각 저장하려고 한다. 올바른 명령은?',
      options: ['<code>command &gt;out.log 2&gt;error.log</code>', '<code>command &lt;out.log 2&lt;error.log</code>', '<code>command &gt;&gt;out.log &gt;&gt;error.log</code>', '<code>command 2&gt;out.log 2&gt;error.log</code>'], answer: [0],
      explain: '파일 디스크립터 1은 표준 출력이고 2는 표준 오류입니다. 따라서 <code>&gt;out.log</code>와 <code>2&gt;error.log</code>를 함께 사용합니다.'
    },
    {
      type: '객관식', prompt: '<code>/var/log</code> 아래에서 이름이 <code>app.log</code>인 파일을 찾으려고 한다. 파일 이름과 경로 조건으로 검색하는 명령어는?',
      options: ['<code>find /var/log -name "app.log"</code>', '<code>grep -R "app.log" /var/log</code>', '<code>cat /var/log/app.log</code>', '<code>wc -l /var/log</code>'], answer: [0],
      explain: '<code>find</code>는 디렉터리 트리에서 파일과 디렉터리 자체를 조건으로 검색합니다. <code>grep</code>은 파일 내용에서 패턴을 찾습니다.'
    },
    {
      type: '객관식', prompt: '이미 위치를 알고 있는 <code>/var/log/app.log</code> 파일 안에서 <code>ERROR</code>가 포함된 줄만 출력하려고 한다. 어떤 명령어가 적절할까?',
      options: ['<code>grep "ERROR" /var/log/app.log</code>', '<code>find /var/log/app.log -name "ERROR"</code>', '<code>mkdir ERROR</code>', '<code>chmod ERROR /var/log/app.log</code>'], answer: [0],
      explain: '<code>grep</code>은 파일 내용에서 문자열이나 정규식 패턴과 일치하는 줄을 찾습니다. 파일 자체를 찾는 <code>find</code>와 역할이 다릅니다.'
    },
    {
      type: '객관식', prompt: '로그에서 오류 줄을 추린 뒤 오류 종류별 발생 횟수를 집계하려고 한다. 다음 명령 흐름에서 파이프(<code>|</code>)의 역할은?',
      options: ['앞 명령의 표준 출력을 다음 명령의 표준 입력으로 전달한다', '앞 명령의 표준 오류만 파일에 저장한다', '두 명령을 동시에 종료한다', '현재 셸의 환경변수를 다음 명령에 복사한다'], answer: [0],
      explain: '파이프는 앞 명령의 표준 출력을 뒤 명령의 표준 입력으로 연결합니다. 예를 들어 <code>grep ERROR app.log | wc -l</code>은 오류 줄을 골라 그 줄 수를 셉니다.'
    },
    {
      type: '객관식', prompt: '로그 각 줄의 첫 번째 필드가 날짜이고 두 번째 필드가 로그 레벨이라고 하자. 날짜가 특정 값인 줄만 골라 두 번째 필드별로 처리하는 등 필드 기반 텍스트 처리를 하기에 적합한 도구는?',
      options: ['<code>awk</code>', '<code>touch</code>', '<code>ln</code>', '<code>chmod</code>'], answer: [0],
      explain: '<code>awk</code>는 입력을 필드와 레코드 단위로 다루며 조건 검색, 필드 출력, 집계 등에 적합합니다. <code>sed</code>는 스트림 편집과 치환 등에 자주 사용합니다.'
    },
    {
      type: 'multi', prompt: '실행 중인 프로세스와 자원 사용 상태를 확인하는 설명으로 옳은 것을 모두 고르세요.',
      options: ['<code>ps</code>는 프로세스의 스냅샷 정보를 출력할 수 있다', '<code>top</code>은 프로세스와 CPU·메모리 사용 상태를 주기적으로 갱신해 보여 준다', '프로세스가 종료되면 해당 PID는 이후 영원히 재사용되지 않는다', '프로그램 파일이 디스크에 존재하면 반드시 실행 중인 프로세스가 하나 이상 존재한다'], answer: [0,1],
      explain: '<code>ps</code>는 명령 실행 시점의 프로세스 정보를 보여 주고, <code>top</code>은 실행 중인 프로세스와 시스템 자원 상태를 갱신해 보여 줍니다. PID는 나중에 재사용될 수 있으며 프로그램 파일이 존재한다고 실행 중인 것은 아닙니다.'
    },
    {
      type: '객관식', prompt: '터미널에서 실행 중인 작업을 일시 중지한 뒤 백그라운드에서 계속 실행하고 싶다. 일반적인 작업 제어 흐름으로 올바른 것은?',
      options: ['<code>Ctrl+Z</code>로 일시 중지한 뒤 <code>bg</code> 실행', '<code>Ctrl+C</code>로 종료한 뒤 <code>bg</code> 실행', '<code>Ctrl+D</code>로 재부팅한 뒤 <code>jobs</code> 실행', '<code>kill -9</code>로 종료한 뒤 <code>fg</code> 실행'], answer: [0],
      explain: '<code>Ctrl+Z</code>는 포그라운드 작업을 일시 중지시키고, <code>bg</code>는 중지된 작업을 백그라운드에서 재개합니다. <code>Ctrl+C</code>는 보통 인터럽트 신호로 작업을 종료시킵니다.'
    },
    {
      type: 'truefalse', prompt: '프로그램 파일을 설치한 상태와 해당 프로그램이 실행 중인 상태는 같은 의미이며, 설치된 프로그램은 항상 프로세스로 존재한다.',
      options: ['참', '거짓'], answer: [1],
      explain: '프로그램은 실행에 필요한 명령과 데이터가 담긴 파일이고, 프로세스는 실행을 위해 운영체제가 관리하는 상태입니다. 설치되어 있어도 실행하지 않았다면 해당 프로그램의 프로세스는 존재하지 않을 수 있습니다.'
    },
    {
      type: 'truefalse', prompt: '심볼릭 링크는 대상 파일의 경로를 가리키므로, 대상 파일을 삭제하거나 경로를 바꾸면 링크가 끊어질 수 있다.',
      options: ['참', '거짓'], answer: [0],
      explain: '심볼릭 링크는 대상의 경로를 저장해 참조합니다. 대상이 삭제되거나 경로가 변경되면 기존 링크가 더 이상 유효한 대상을 찾지 못하는 끊어진 링크가 될 수 있습니다.'
    },

  ];

  const container = root.querySelector('#lq-questions');
  const result = root.querySelector('#lq-result');
  const submit = root.querySelector('#lq-submit');
  const reset = root.querySelector('#lq-reset');
  const letters = ['A', 'B', 'C', 'D'];

  function render() {
    container.innerHTML = questions.map((q, i) => {
      const multi = q.type === 'multi';
      const inputType = multi || q.type === 'truefalse' ? (multi ? 'checkbox' : 'radio') : 'radio';
      return `
        <section class="lq-question" data-q="${i}">
          <div class="lq-qtop"><span class="lq-number">QUESTION ${String(i + 1).padStart(2, '0')}</span><span class="lq-type">${q.type === 'multi' ? '복수 선택' : q.type === 'truefalse' ? 'O / X' : '객관식'}</span></div>
          <div class="lq-prompt">${q.prompt}</div>
          <div class="lq-options">
            ${q.options.map((option, j) => `
              <label class="lq-option">
                <input type="${inputType}" name="lq-${i}" value="${j}">
                <span>${q.type === 'truefalse' ? '' : letters[j] + '. '}${option}</span>
              </label>`).join('')}
          </div>
          <div class="lq-feedback" hidden></div>
        </section>`;
    }).join('');
    container.querySelectorAll('input').forEach(input => input.addEventListener('change', updateProgress));
    updateProgress();
    result.hidden = true;
    submit.disabled = false;
  }

  function updateProgress() {
    let answered = 0;
    questions.forEach((q, i) => {
      if (container.querySelector(`input[name="lq-${i}"]:checked`)) answered++;
    });
    const percent = Math.round(answered / questions.length * 100);
    root.querySelector('#lq-progress-text').textContent = `${answered} / ${questions.length} 응답`;
    root.querySelector('#lq-progress-percent').textContent = `${percent}%`;
    root.querySelector('#lq-progress-bar').style.width = `${percent}%`;
  }

  function grade() {
    let score = 0;
    questions.forEach((q, i) => {
      const section = container.querySelector(`[data-q="${i}"]`);
      const selected = [...section.querySelectorAll('input:checked')].map(el => Number(el.value)).sort();
      const expected = [...q.answer].sort();
      const correct = selected.length === expected.length && selected.every((v, k) => v === expected[k]);
      if (correct) score++;
      const feedback = section.querySelector('.lq-feedback');
      feedback.hidden = false;
      feedback.className = `lq-feedback ${correct ? 'good' : 'bad'}`;
      const answerText = expected.map(v => q.type === 'truefalse' ? q.options[v] : letters[v]).join(', ');
      feedback.innerHTML = `<strong>${correct ? '정답입니다.' : `오답입니다. 정답: ${answerText}`}</strong>${q.explain}`;
      section.querySelectorAll('input').forEach(input => input.disabled = true);
    });
    const percent = Math.round(score / questions.length * 100);
    let message = score >= 18 ? '훌륭합니다. 핵심 개념을 잘 이해하고 있습니다.' :
                  score >= 14 ? '좋습니다. 틀린 문항의 해설을 중심으로 복습해 보세요.' :
                  score >= 10 ? '기본 흐름은 잡혀 있습니다. 관련 글과 실습을 다시 확인해 보세요.' :
                  '이번 기회에 기초부터 차근차근 다시 확인해 봅시다.';
    result.hidden = false;
    result.innerHTML = `<p class="lq-eyebrow">YOUR RESULT</p><div class="lq-score">${score} / ${questions.length}점</div><p>${percent}% 정답률 · ${message}</p><p>아래 문항별 해설을 확인하고, 헷갈린 개념은 관련 포스트에서 다시 실습해 보세요.</p>`;
    result.scrollIntoView({behavior:'smooth', block:'center'});
    submit.disabled = true;
  }

  submit.addEventListener('click', () => {
    const unanswered = questions.findIndex((q, i) => !container.querySelector(`input[name="lq-${i}"]:checked`));
    if (unanswered !== -1) {
      const target = container.querySelector(`[data-q="${unanswered}"]`);
      target.scrollIntoView({behavior:'smooth', block:'center'});
      target.style.outline = '2px solid #c47b36';
      setTimeout(() => target.style.outline = '', 1400);
      alert(`${unanswered + 1}번 문항에 답을 선택해 주세요.`);
      return;
    }
    grade();
  });

  reset.addEventListener('click', () => {
    if (!confirm('모든 답안을 지우고 처음부터 다시 풀까요?')) return;
    render();
    root.querySelector('.lq-header').scrollIntoView({behavior:'smooth', block:'start'});
  });

  render();
})();
</script>

---

## 복습할 때 참고할 글

이번 퀴즈는 Linux 파트에서 다룬 내용을 기준으로 구성했습니다. 틀린 문항이 있다면 아래 글에서 해당 부분을 다시 확인해 보세요.

1. [Linux 실습 준비: Lightsail에 Ubuntu 서버 만들고 셸에 접속하기](https://hyunwo.github.io/2026/11/22/linux-lightsail-ubuntu-setup/)
2. [Linux 기초: 경로 읽기부터 파일 만들기, 복사, 편집까지](https://hyunwo.github.io/2026/11/23/linux-shell-basics/)
3. [Linux tar와 링크: 파일을 묶는 법과 하나의 파일에 이름을 여러 개 붙이는 이유](https://hyunwo.github.io/2026/11/24/linux-tar-and-links/)
4. [Linux 사용자와 그룹: 누가 명령을 실행하는지 확인하고 공동 작업 그룹 만들기](https://hyunwo.github.io/2026/12/01/linux-users-groups-sudo/)
5. [Linux 파일 권한: 권한 읽기, Permission denied 원인 찾기, umask와 공유 폴더](https://hyunwo.github.io/2026/12/02/linux-permissions-denied/)
6. [Linux 리다이렉션: 화면에 지나간 출력과 오류를 파일로 남기기](https://hyunwo.github.io/2026/11/26/linux-redirection/)
7. [Linux find와 grep: 파일을 찾고, 그 안의 필요한 줄 찾기](https://hyunwo.github.io/2026/11/27/linux-find-grep/)
8. [Linux 파이프: 작은 명령을 이어 붙여 로그의 오류 종류와 건수 집계하기](https://hyunwo.github.io/2026/11/28/linux-pipe/)
9. [Linux 셸 변수와 종료 상태, awk·sed로 일일 오류 보고서 만들기](https://hyunwo.github.io/2026/11/30/linux-variables-exit-status-report/)
10. [Linux 프로세스: 프로그램 실행 과정과 CPU·메모리·디스크 이해하기](https://hyunwo.github.io/2026/12/04/linux-process-and-server-resources/)
11. [Linux 서버 작업 관리와 상태 확인: 백그라운드 실행부터 자원 모니터링까지](https://hyunwo.github.io/2026/12/07/linux-server-job-control-and-monitoring/)

## 마무리

이번 퀴즈에서 틀린 문제는 정답만 외우기보다 직접 명령어를 실행해 결과를 확인하는 것을 추천합니다.

예를 들어 권한 문제가 헷갈렸다면 테스트 파일을 만들고 `chmod`, `umask`, `ls -l`을 직접 실행해 보세요. 로그 분석이 어렵다면 `grep`, `cut`, `sort`, `uniq`, `wc`, `awk`, `sed`를 작은 예제 파일에 적용해 보면 명령어 사이의 역할이 더 명확해집니다.

리눅스 명령어를 많이 아는 것보다, 서버에서 어떤 문제가 생겼을 때 **무엇을 확인하고 어떤 순서로 원인을 좁혀 갈지** 설명할 수 있는 것을 목표로 하겠습니다.
