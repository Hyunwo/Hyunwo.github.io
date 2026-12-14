---
layout: post
title: "Linux 복습 퀴즈: 프로그램·프로세스·저장 공간 관리 20문제"
date: 2026-12-14 09:00:00 +0900
categories: [Linux]
tags: [Linux, Ubuntu, Program, Process, Job Control, tmux, CPU, Memory, Disk, Filesystem, Inode]
---

12월 4일, 7일, 11일에 정리한 Linux 내용을 바탕으로 프로그램과 프로세스의 차이부터 작업 제어, 서버 자원 모니터링, 디스크와 파일시스템 관리까지 복습할 수 있는 퀴즈를 준비했습니다.

명령어 이름을 외웠는지만 확인하기보다, 서버에서 실제 상황을 만났을 때 **무엇을 확인하고 어떤 명령어를 선택해야 하는지** 생각하면서 풀어보세요.

- 범위: 프로그램과 프로세스, PID·PPID, 프로세스 조회와 종료, CPU·메모리·디스크, 포그라운드·백그라운드, 작업 제어, tmux, 파일 크기, inode, 파일시스템과 마운트
- 문항: 20문제
- 유형: 객관식, 복수 선택, O/X
- 난이도: 초급~초중급
- 채점: 답안 제출 후 점수와 문항별 해설 제공
- 권장 시간: 약 10~15분

복수 선택 문항은 정답이라고 생각하는 항목을 모두 선택해야 정답으로 처리됩니다.

---

<div id="linux-quiz" class="linux-quiz">
  <div class="lq-header">
    <p class="lq-eyebrow">CLOUD INFRA LOG · LINUX REVIEW</p>
    <h2>프로그램 · 프로세스 · 저장 공간 관리</h2>
    <p>실제 서버 운영 상황을 떠올리며 Linux 핵심 개념을 점검합니다.</p>
    <div class="lq-meta"><span>총 20문제</span><span>약 10~15분</span><span>초급~초중급</span></div>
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
  <p class="lq-footnote">※ 실제 서버에서 프로세스를 종료하거나 파일시스템을 생성·삭제하기 전에는 대상과 경로를 반드시 확인하세요. 특히 운영 중인 프로세스에 강제 종료 신호를 보내거나 실제 디스크에 파일시스템을 생성하는 작업은 주의해야 합니다.</p>
</div>

<style>
#linux-quiz { --lq-border:var(--border-color,#d9dee7); --lq-muted:var(--text-muted,#687386); --lq-text:var(--text-color,#202938); --lq-panel:var(--code-bg,#f6f8fa); color:var(--lq-text); margin:2rem 0; font-size:.97rem; }
#linux-quiz * { box-sizing:border-box; }
#linux-quiz .lq-header { padding:1.6rem; border:1px solid var(--lq-border); border-radius:16px; background:var(--lq-panel); margin-bottom:1.3rem; }
#linux-quiz .lq-eyebrow { margin:0 0 .5rem; color:var(--lq-muted); font-size:.72rem; letter-spacing:.12em; font-weight:700; }
#linux-quiz h2 { margin:0 0 .55rem; font-size:1.7rem; }
#linux-quiz .lq-meta { display:flex; flex-wrap:wrap; gap:.5rem; margin-top:1rem; }
#linux-quiz .lq-meta span,#linux-quiz .lq-type { border:1px solid var(--lq-border); border-radius:999px; padding:.25rem .65rem; color:var(--lq-muted); font-size:.78rem; }
#linux-quiz .lq-progress-wrap { margin:1.2rem 0 1.5rem; }
#linux-quiz .lq-progress-label { display:flex; justify-content:space-between; color:var(--lq-muted); font-size:.82rem; margin-bottom:.45rem; }
#linux-quiz .lq-progress { height:8px; border-radius:99px; background:var(--lq-border); overflow:hidden; }
#linux-quiz .lq-progress div { height:100%; width:0; background:#39845b; transition:width .2s ease; }
#linux-quiz .lq-question { border:1px solid var(--lq-border); border-radius:14px; padding:1.15rem; margin:1rem 0; scroll-margin-top:1rem; }
#linux-quiz .lq-qtop { display:flex; justify-content:space-between; align-items:center; gap:.6rem; margin-bottom:.7rem; }
#linux-quiz .lq-number { color:var(--lq-muted); font-size:.82rem; font-weight:700; }
#linux-quiz .lq-prompt { font-weight:700; line-height:1.65; margin:.4rem 0 1rem; }
#linux-quiz .lq-options { display:grid; gap:.55rem; }
#linux-quiz .lq-option { display:flex; align-items:flex-start; gap:.65rem; padding:.75rem .85rem; border:1px solid var(--lq-border); border-radius:10px; cursor:pointer; line-height:1.5; }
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
@media(max-width:600px) { #linux-quiz .lq-header{padding:1.15rem} #linux-quiz h2{font-size:1.4rem} #linux-quiz .lq-question{padding:.9rem} #linux-quiz .lq-actions{flex-direction:column} #linux-quiz .lq-actions button{width:100%} }
</style>

<script>
(() => {
  const root = document.getElementById('linux-quiz');
  if (!root || root.dataset.initialized === 'true') return;
  root.dataset.initialized = 'true';
  const questions = [{"type": "객관식", "prompt": "프로그램을 설치했지만 아직 실행하지 않았다. 가장 정확한 설명은?", "options": ["프로그램 파일은 있지만 해당 프로세스는 없을 수 있다", "설치가 끝나면 프로세스가 반드시 자동 생성된다", "프로세스가 없으면 프로그램 파일도 삭제된다", "설치하면 CPU가 계속 프로그램을 처리한다"], "answer": [0], "explain": "프로그램은 실행에 필요한 파일이고 프로세스는 실행되어 운영체제가 관리하는 작업입니다. 설치와 실행은 별개입니다."}, {"type": "객관식", "prompt": "같은 프로그램을 두 번 실행했을 때 각 실행 작업을 구분하는 운영체제의 식별 번호는?", "options": ["PID", "PPID", "Job ID", "TTY"], "answer": [0], "explain": "PID(Process ID)는 운영체제가 각 프로세스를 구분하기 위해 부여하는 번호입니다."}, {"type": "객관식", "prompt": "PID 2450의 PID, 부모 PID, 사용자, 상태, 실행 명령을 확인하는 명령은?", "options": ["<code>ps -p 2450 -o pid,ppid,user,stat,cmd</code>", "<code>df -h 2450</code>", "<code>free -h -p 2450</code>", "<code>jobs -p 2450</code>"], "answer": [0], "explain": "<code>ps -p</code>는 지정한 PID를 조회하고 <code>-o</code>는 표시할 항목을 고릅니다."}, {"type": "객관식", "prompt": "현재 사용자 계정이 실행한 이름이 정확히 sleep인 프로세스를 명령 전체와 함께 찾는 명령은?", "options": ["<code>pgrep -a -u \"$(whoami)\" -x sleep</code>", "<code>df -h -x sleep</code>", "<code>find / -name sleep</code>", "<code>jobs -a -u sleep</code>"], "answer": [0], "explain": "<code>pgrep</code>은 실행 중인 프로세스를 조건으로 찾습니다. <code>-a</code>는 명령 전체, <code>-u</code>는 사용자, <code>-x</code>는 이름 전체 일치를 뜻합니다."}, {"type": "객관식", "prompt": "내가 실행한 테스트 프로세스를 종료할 때 일반적으로 가장 적절한 절차는?", "options": ["PID를 다시 확인하고 kill -TERM PID를 보낸 뒤 종료 여부를 확인한다", "<code>kill -KILL -1을 먼저 실행한다</code>", "비슷한 이름의 프로세스를 pkill로 모두 종료한다", "예전에 기록한 PID를 확인 없이 사용한다"], "answer": [0], "explain": "<code>TERM</code>은 정상 종료를 요청해 정리할 기회를 줍니다. 대상 PID를 확인하고 신호를 보낸 뒤 종료 여부를 다시 조회합니다."}, {"type": "객관식", "prompt": "CPU의 역할을 가장 정확하게 설명한 것은?", "options": ["프로그램의 명령을 실제로 처리한다", "실행 중인 프로그램의 임시 데이터를 보관한다", "파일과 로그를 전원이 꺼져도 보관한다", "파일 이름과 inode 정보를 연결해 관리한다"], "answer": [0], "explain": "CPU는 프로그램의 명령을 처리합니다. 메모리는 실행 중 필요한 자료를 담고 디스크는 파일을 보관합니다."}, {"type": "객관식", "prompt": "메모리 사용량과 새 프로그램이 사용할 수 있을 것으로 예상되는 공간을 확인하는 명령은?", "options": ["<code>free -h</code>", "<code>df -h</code>", "<code>lsblk</code>", "<code>uptime</code>"], "answer": [0], "explain": "<code>free -h</code>는 메모리 사용량과 available 항목을 읽기 쉬운 단위로 보여줍니다."}, {"type": "객관식", "prompt": "파일시스템별 전체 용량, 사용량, 남은 공간을 확인하는 명령은?", "options": ["<code>df -h</code>", "<code>du -sh .</code>", "<code>free -h</code>", "<code>ps -ef</code>"], "answer": [0], "explain": "<code>df -h</code>는 파일시스템 전체의 용량과 사용량, 남은 공간을 확인합니다."}, {"type": "객관식", "prompt": "프로세스별 CPU·메모리 사용량이 시간에 따라 바뀌는 모습을 실시간으로 확인하는 명령은?", "options": ["<code>top</code>", "<code>ps -ef</code>", "pwd", "findmnt"], "answer": [0], "explain": "<code>top</code>은 프로세스와 시스템 자원 상태를 주기적으로 갱신합니다. <code>ps</code>는 실행 시점의 정보를 조회합니다."}, {"type": "객관식", "prompt": "uptime의 load average에 대한 설명으로 옳은 것은?", "options": ["CPU 사용률 자체가 아니라 실행 중이거나 실행을 기다리는 작업의 평균 규모다", "디스크 남은 용량을 백분율로 나타낸다", "현재 메모리 사용량만 나타낸다", "부팅 이후 생성된 프로세스 총 개수다"], "answer": [0], "explain": "부하 평균은 CPU 사용률과 같은 값이 아닙니다. 논리 CPU 개수 등과 함께 해석해야 합니다."}, {"type": "복수 선택", "prompt": "프로세스와 CPU·메모리·디스크에 대한 설명 중 옳은 것을 모두 고르세요.", "options": ["프로세스가 종료되어도 디스크의 프로그램 파일은 일반적으로 남아 있다", "프로세스가 여러 개면 CPU가 반드시 가득 찬 상태다", "메모리는 실행 중인 프로그램과 데이터가 사용하는 작업 공간이다", "디스크 공간이 부족하면 로그를 기록하지 못할 수 있다"], "answer": [0, 2, 3], "explain": "프로세스 종료는 설치 파일 삭제와 다릅니다. 메모리는 실행 중인 자료를 담고 디스크는 파일을 보관합니다. 프로세스 수와 CPU 사용량은 별도로 확인해야 합니다."}, {"type": "객관식", "prompt": "sleep 900 명령이 끝날 때까지 현재 터미널을 점유하는 실행 방식은?", "options": ["포그라운드", "백그라운드", "<code>tmux detach</code>", "마운트"], "answer": [0], "explain": "포그라운드 작업은 현재 터미널과 연결되어 실행됩니다."}, {"type": "객관식", "prompt": "sleep 900 & 에서 &의 역할은?", "options": ["작업을 백그라운드로 실행하고 셸에 명령 입력을 돌려준다", "작업을 즉시 종료한다", "작업을 tmux에 자동 저장한다", "CPU 사용량을 0으로 만든다"], "answer": [0], "explain": "앰퍼샌드는 셸 문법으로 백그라운드 실행을 요청합니다. 백그라운드 작업도 자원을 사용하며 SSH 종료 후 계속 실행된다고 보장하지 않습니다."}, {"type": "객관식", "prompt": "포그라운드 작업을 종료하지 않고 일시 중지한 뒤 백그라운드에서 다시 실행하는 순서는?", "options": ["<code>Ctrl+Z → bg</code>", "<code>Ctrl+C → bg</code>", "<code>Ctrl+Z → kill -KILL</code>", "<code>Ctrl+D → fg</code>"], "answer": [0], "explain": "<code>Ctrl+Z</code>는 일시 중지하고 <code>bg</code>는 백그라운드에서 재개합니다."}, {"type": "객관식", "prompt": "현재 셸의 작업 번호 2번을 포그라운드로 가져오는 명령은?", "options": ["<code>fg %2</code>", "<code>ps -p 2</code>", "<code>kill %2</code>", "<code>tmux attach -t 2</code>"], "answer": [0], "explain": "<code>fg %2</code>는 셸의 작업 번호 2번을 포그라운드로 가져옵니다. Job ID와 PID는 서로 다른 번호 체계입니다."}, {"type": "객관식", "prompt": "SSH가 끊겼다가 다시 접속해도 터미널 작업 화면으로 돌아오려면?", "options": ["<code>tmux 세션을 만든 뒤 detach하고 재접속 후 attach한다</code>", "<code>sleep 뒤에 &만 붙이면 항상 해결된다</code>", "df로 터미널을 저장한다", "서버 재부팅 후 이전 프로세스가 자동 복구된다"], "answer": [0], "explain": "tmux 세션을 detach하면 세션과 작업을 서버에 남겨둘 수 있고, 재접속 후 attach할 수 있습니다. 서버 재부팅 시 세션은 종료됩니다."}, {"type": "객관식", "prompt": "논리적 크기는 8MiB지만 실제 디스크 사용 공간은 훨씬 작을 수 있는 파일을 무엇이라고 하는가?", "options": ["희소 파일(Sparse File)", "하드 링크(Hard Link)", "마운트 지점(Mount Point)", "부모 프로세스(PPID)"], "answer": [0], "explain": "희소 파일은 실제 데이터가 없는 구간에 디스크 블록을 할당하지 않을 수 있어 논리적 크기와 실제 사용량이 다릅니다."}, {"type": "복수 선택", "prompt": "저장 공간을 확인하는 명령어에 대한 설명 중 옳은 것을 모두 고르세요.", "options": ["<code>ls -lh는 파일의 논리적 크기를 확인하는 데 사용할 수 있다</code>", "<code>du -h는 파일이나 디렉터리의 디스크 사용량을 확인한다</code>", "<code>df -i는 inode 사용량을 확인한다</code>", "<code>lsblk는 파일 안의 텍스트 내용을 출력한다</code>"], "answer": [0, 1, 2], "explain": "<code>ls</code>는 파일 크기, <code>du</code>는 디렉터리 사용량, <code>df -i</code>는 inode 사용량을 확인합니다. <code>lsblk</code>는 블록 장치 구조를 보여줍니다."}, {"type": "객관식", "prompt": "lab.img 안에 ext4 파일시스템을 이미 만들었다. 이를 view 디렉터리에 연결하는 명령은?", "options": ["<code>sudo mount -o loop ./lab.img ./view</code>", "<code>mkfs.ext4 -F ./view</code>", "<code>sudo umount ./lab.img ./view</code>", "<code>df -i ./lab.img ./view</code>"], "answer": [0], "explain": "<code>mount -o loop</code>는 일반 파일 안의 파일시스템을 마운트 지점에 연결합니다. <code>mkfs.ext4</code>는 파일시스템을 새로 만드는 명령입니다."}, {"type": "O/X", "prompt": "파일시스템을 view 디렉터리에 마운트하면 마운트 전에 그 디렉터리에 있던 파일은 삭제되지 않고, 마운트 해제 후 다시 보일 수 있다.", "options": ["참", "거짓"], "answer": [0], "explain": "마운트된 파일시스템의 내용이 해당 경로에서 보이므로 원래 파일은 잠시 가려집니다. 연결을 해제하면 다시 보일 수 있습니다."}, {"type": "O/X", "prompt": "df와 du는 같은 대상을 같은 기준으로 집계하므로 사용량 결과는 항상 일치한다.", "options": ["참", "거짓"], "answer": [1], "explain": "<code>df</code>는 파일시스템 전체를, <code>du</code>는 경로를 따라 접근 가능한 파일을 계산합니다. 삭제됐지만 프로세스가 열어 둔 파일 등으로 결과가 다를 수 있습니다."}];
  const container = root.querySelector('#lq-questions');
  const result = root.querySelector('#lq-result');
  const submit = root.querySelector('#lq-submit');
  const reset = root.querySelector('#lq-reset');
  const letters = ['A','B','C','D'];

  function render() {
    container.innerHTML = questions.map((q,i) => {
      const multi = q.type === '복수 선택', truth = q.type === 'O/X';
      return `<section class="lq-question" data-q="${i}">
        <div class="lq-qtop"><span class="lq-number">QUESTION ${String(i+1).padStart(2,'0')}</span><span class="lq-type">${multi?'복수 선택':truth?'O / X':'객관식'}</span></div>
        <div class="lq-prompt">${q.prompt}</div><div class="lq-options">
        ${q.options.map((o,j)=>`<label class="lq-option"><input type="${multi?'checkbox':'radio'}" name="lq-${i}" value="${j}"><span>${truth?'':letters[j]+'. '}${o}</span></label>`).join('')}
        </div><div class="lq-feedback" hidden></div></section>`;
    }).join('');
    container.querySelectorAll('input').forEach(el=>el.addEventListener('change',updateProgress));
    updateProgress(); result.hidden=true; submit.disabled=false;
  }
  function updateProgress() {
    let count=0;
    questions.forEach((q,i)=>{if(container.querySelector(`input[name="lq-${i}"]:checked`)) count++;});
    const pct=Math.round(count/questions.length*100);
    root.querySelector('#lq-progress-text').textContent=`${count} / ${questions.length} 응답`;
    root.querySelector('#lq-progress-percent').textContent=`${pct}%`;
    root.querySelector('#lq-progress-bar').style.width=`${pct}%`;
  }
  function grade() {
    let score=0;
    questions.forEach((q,i)=>{
      const section=container.querySelector(`[data-q="${i}"]`);
      const selected=[...section.querySelectorAll('input:checked')].map(el=>Number(el.value)).sort();
      const expected=[...q.answer].sort();
      const correct=selected.length===expected.length && selected.every((v,k)=>v===expected[k]);
      if(correct) score++;
      const box=section.querySelector('.lq-feedback');
      box.hidden=false; box.className=`lq-feedback ${correct?'good':'bad'}`;
      const answer=expected.map(v=>q.type==='O/X'?q.options[v]:letters[v]).join(', ');
      box.innerHTML=`<strong>${correct?'정답입니다.':`오답입니다. 정답: ${answer}`}</strong>${q.explain}`;
      section.querySelectorAll('input').forEach(el=>el.disabled=true);
    });
    const pct=Math.round(score/questions.length*100);
    const message=score>=18?'훌륭합니다. 핵심 개념을 잘 이해하고 있습니다.':score>=14?'좋습니다. 틀린 문항의 해설을 중심으로 복습해 보세요.':score>=10?'기본 흐름은 잡혀 있습니다. 관련 글과 실습을 다시 확인해 보세요.':'이번 기회에 기초부터 차근차근 다시 확인해 봅시다.';
    result.hidden=false;
    result.innerHTML=`<p class="lq-eyebrow">YOUR RESULT</p><div class="lq-score">${score} / ${questions.length}점</div><p>${pct}% 정답률 · ${message}</p><p>아래 문항별 해설을 확인하고, 헷갈린 개념은 관련 포스트에서 다시 실습해 보세요.</p>`;
    result.scrollIntoView({behavior:'smooth',block:'center'}); submit.disabled=true;
  }
  submit.addEventListener('click',()=>{
    const missing=questions.findIndex((q,i)=>!container.querySelector(`input[name="lq-${i}"]:checked`));
    if(missing!==-1) {
      const target=container.querySelector(`[data-q="${missing}"]`);
      target.scrollIntoView({behavior:'smooth',block:'center'});
      target.style.outline='2px solid #c47b36';
      setTimeout(()=>target.style.outline='',1400);
      alert(`${missing+1}번 문항에 답을 선택해 주세요.`); return;
    }
    grade();
  });
  reset.addEventListener('click',()=>{
    if(!confirm('모든 답안을 지우고 처음부터 다시 풀까요?')) return;
    render(); root.querySelector('.lq-header').scrollIntoView({behavior:'smooth',block:'start'});
  });
  render();
})();
</script>

---

## 복습할 때 참고할 글

이번 퀴즈는 아래 세 글에서 다룬 내용을 기준으로 구성했습니다. 틀린 문항이 있다면 해당 글의 명령어와 실습 과정을 다시 확인해 보세요.

1. [Linux 프로세스: 프로그램 실행 과정과 CPU·메모리·디스크 이해하기](https://hyunwo.github.io/2026/12/04/linux-process-and-server-resources/)
2. [Linux 서버 작업 관리와 상태 확인: 백그라운드 실행부터 자원 모니터링까지](https://hyunwo.github.io/2026/12/07/linux-server-job-control-and-monitoring/)
3. [Linux 디스크와 파일시스템 이해하기: 파일 크기, inode, 마운트](https://hyunwo.github.io/2026/12/11/linux-disk-filesystem-mount-and-inode/)

## 마무리

틀린 문제는 정답만 외우기보다 관련 명령어를 직접 실행해 결과를 확인해 보세요. 프로세스는 `ps`, `pgrep`, `top`을 비교하고, 작업 제어는 `sleep`으로 `Ctrl+Z`, `bg`, `fg`를 연습할 수 있습니다. 저장 공간은 `df`, `du`, `stat`, `df -i`를 함께 확인하면 각 명령어의 차이를 이해하는 데 도움이 됩니다.

마운트 실습에서는 실제 디스크가 아닌 별도의 이미지 파일을 대상으로 명령어를 실행해야 합니다. 특히 `mkfs.ext4`는 파일시스템을 새로 만드는 작업이므로 대상 경로를 반드시 확인하세요.

명령어를 기억하는 것에서 한 걸음 더 나아가, **서버 상태를 확인하고 문제의 원인을 좁혀 가는 순서**를 익히는 것을 목표로 하겠습니다.
