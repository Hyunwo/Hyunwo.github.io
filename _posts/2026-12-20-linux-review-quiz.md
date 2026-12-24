---
layout: post
title: "Linux 복습 퀴즈: SSH·SCP·HTTP·방화벽 20문제"
date: 2026-12-20 09:00:00 +0900
categories: [Linux]
tags: [Linux, Ubuntu, SSH, SCP, Network, curl, HTTP, Firewall, UFW]
---

12월 15일부터 19일까지 정리한 Linux 내용을 바탕으로 SSH 접속, 파일 전송, 연결 경로 확인, HTTP 응답, 방화벽까지 복습할 수 있는 퀴즈를 준비했습니다.

명령어 이름을 떠올리는 데서 그치지 말고, **어느 컴퓨터에서 실행하는지와 연결이 어느 단계에서 막혔는지**를 생각하면서 풀어보세요.

- 범위: SSH 키와 서버 지문, scp, 포트와 이름 해석, curl과 HTTP 상태 코드, 클라우드 방화벽과 UFW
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
    <h2>SSH · 파일 전송 · 웹 연결 · 방화벽</h2>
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
  <p class="lq-footnote">※ 방화벽 설정을 바꿀 때는 기존 SSH 창을 유지하고 22번 허용을 먼저 확인하세요. 개인 키는 누구에게도 공유하지 마세요.</p>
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
  const questions = [{"type": "객관식", "prompt": "SSH 접속에서 개인 키와 서버 호스트 키 지문의 역할로 옳은 것은?", "options": ["개인 키는 서버의 신원을, 지문은 사용자의 자격을 확인한다", "개인 키는 사용자의 접속 자격을, 지문은 접속한 서버가 의도한 서버인지를 확인한다", "둘 다 사용자의 비밀번호를 암호화한다", "접속할 때 개인 키 파일과 지문을 모두 서버로 전송한다"], "answer": [1], "explain": "SSH는 양방향으로 확인합니다. 개인 키 파일 자체는 서버로 전송되지 않고, 서명으로 키를 가졌음을 증명합니다."}, {"type": "객관식", "prompt": "첫 접속에서 지문 확인 질문이 나왔다. 가장 안전한 행동은?", "options": ["항상 나오는 질문이므로 바로 yes를 입력한다", "개인 키의 내용과 지문이 같은지 비교한다", "기존 브라우저 SSH에서 서버 호스트 키 지문을 조회해 대조한 뒤 yes를 입력한다", "<code>known_hosts</code>를 삭제하고 다시 접속한다"], "answer": [2], "explain": "신뢰할 수 있는 기존 경로에서 <code>sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub</code>로 조회해 비교합니다."}, {"type": "객관식", "prompt": "macOS에서 <code>chmod 400 ~/.ssh/linux-lab.pem</code>을 실행하면 어떻게 되는가?", "options": ["모든 사용자가 읽을 수 있다", "소유자가 읽고 쓸 수 있다", "소유자와 그룹이 읽을 수 있다", "소유자만 읽을 수 있다"], "answer": [3], "explain": "400은 소유자에게 읽기만 주고 그룹과 그 밖의 사용자에게는 권한을 주지 않습니다."}, {"type": "객관식", "prompt": "<code>Permission denied (publickey)</code>가 나왔다. 먼저 확인할 것은?", "options": ["사용자 이름과, 지정한 .pem 키가 서버에 등록된 키와 짝인지", "서버의 디스크 여유 공간", "DNS의 A 레코드", "<code>known_hosts</code> 파일의 크기"], "answer": [0], "explain": "서버에는 닿았지만 키 인증이 거부된 상태입니다. 사용자 이름(<code>ubuntu</code>)과 <code>-i</code>로 지정한 키를 확인합니다."}, {"type": "객관식", "prompt": "내 컴퓨터에서 실행한 다음 명령의 결과는?<br><code>scp -i key.pem \"ubuntu@192.0.2.10:/home/ubuntu/error-report.txt\" ./</code>", "options": ["내 컴퓨터의 파일을 서버에 올린다", "서버의 파일을 내 컴퓨터의 현재 폴더로 내려받는다", "서버의 파일을 내 컴퓨터로 이동하고 원본을 삭제한다", "서버 안의 다른 폴더로 복사한다"], "answer": [1], "explain": "서버 경로가 앞(원본)에 있으므로 다운로드입니다. scp는 복사이므로 원본이 남습니다."}, {"type": "복수 선택", "prompt": "scp 사용에 대한 설명으로 옳은 것을 모두 고르세요.", "options": ["목적지에 같은 이름의 파일이 있으면 질문 없이 덮어쓴다", "폴더를 복사할 때는 <code>-r</code> 옵션을 사용한다", "SSH 포트를 지정하는 옵션은 소문자 <code>-p</code>다", "목적지의 상위 폴더가 없으면 자동으로 만들어 준다"], "answer": [0, 1], "explain": "포트 지정은 대문자 <code>-P</code>이고 소문자 <code>-p</code>는 수정 시각과 권한을 유지합니다. 목적지 폴더는 먼저 만들어야 합니다."}, {"type": "객관식", "prompt": "<code>ubuntu</code> 계정으로 SSH 로그인은 되지만 <code>/var/www</code>로 scp 업로드하면 Permission denied가 난다. 적절한 방법은?", "options": ["<code>scp</code> 앞에 <code>sudo</code>를 붙여 내 컴퓨터의 관리자 권한으로 실행한다", "개인 키의 권한을 777로 바꾼다", "홈 폴더에 올린 뒤 서버에서 <code>sudo mv</code>로 옮긴다", "<code>known_hosts</code> 기록을 삭제한다"], "answer": [2], "explain": "전송은 서버에 로그인한 사용자의 권한으로 이루어집니다. 내 컴퓨터의 sudo는 서버 권한을 바꾸지 않습니다."}, {"type": "객관식", "prompt": "서버와 내려받은 <code>error-report.txt</code>의 내용이 같은지 가장 정확하게 확인하는 방법은?", "options": ["두 파일의 이름을 비교한다", "전송 진행 막대가 표시됐는지 확인한다", "두 파일의 수정 시각을 비교한다", "양쪽에서 SHA-256 해시값을 구해 비교한다"], "answer": [3], "explain": "내용이 한 글자만 달라도 해시값이 달라집니다. <code>sha256sum</code>, <code>shasum -a 256</code>, <code>Get-FileHash</code>를 사용합니다."}, {"type": "객관식", "prompt": "<code>ss -ltn</code> 결과의 Local Address가 <code>127.0.0.1:8000</code>이다. 올바른 해석은?", "options": ["서버 자신 안에서만 접속할 수 있다", "모든 IPv4 주소에서 접속을 받는다", "방화벽만 열면 외부에서 접속할 수 있다", "8000번 포트에서 기다리는 프로그램이 없다"], "answer": [0], "explain": "127.0.0.1은 그 컴퓨터 자신을 가리키는 루프백입니다. 외부 접속을 받으려면 대기 주소를 바꿔야 합니다."}, {"type": "객관식", "prompt": "<code>ping</code>과 이름 해석에 대한 설명으로 옳은 것은?", "options": ["ping이 성공하면 SSH와 웹 접속도 가능하다", "이름이 IP로 해석돼도 80·443 포트의 응답은 따로 확인해야 한다", "ping에 응답이 없으면 서버는 반드시 꺼져 있다", "<code>127.0.0.1</code>에 ping이 성공하면 서버가 외부에서 보인다"], "answer": [1], "explain": "ping(ICMP), 이름 해석, 포트 연결은 서로 다른 점검입니다. ICMP만 차단된 경우도 있습니다."}, {"type": "객관식", "prompt": "<code>curl -i</code>로 없는 페이지를 요청해 404를 받았는데 <code>echo \"$?\"</code>는 0이다. 이유는?", "options": ["404는 성공을 뜻하는 상태 코드라서", "서버에 연결하지 못했기 때문에", "curl은 서버의 답장을 가져오는 작업에는 성공했기 때문에", "echo가 항상 0을 출력하기 때문에"], "answer": [2], "explain": "HTTP 상태 코드는 서버의 처리 결과이고, 종료 상태는 curl의 작업 결과입니다."}, {"type": "객관식", "prompt": "404 응답을 curl의 실패(종료 상태 22)로 처리하면서 본문도 확인하는 옵션은?", "options": ["<code>-I</code>", "<code>--fail</code>", "<code>--max-time</code>", "<code>--fail-with-body</code>"], "answer": [3], "explain": "<code>--fail</code>은 오류 본문을 숨기고, <code>--fail-with-body</code>는 본문을 보여 줍니다."}, {"type": "복수 선택", "prompt": "curl 종료 상태와 의미가 올바르게 연결된 것을 모두 고르세요.", "options": ["6: 이름을 주소로 바꾸지 못함", "7: 서버에 연결하지 못함", "28: 정해 둔 시간 안에 끝나지 못함", "22: 인증서가 만료됨"], "answer": [0, 1, 2], "explain": "22는 <code>--fail</code> 계열 옵션을 사용했을 때 HTTP 오류를 실패로 처리한 결과입니다. 인증서 문제는 60 등입니다."}, {"type": "객관식", "prompt": "<code>curl -I</code>(대문자 i)에 대한 설명으로 옳은 것은?", "options": ["HEAD 방식으로 요청해 헤더를 확인한다", "헤더와 본문을 함께 보여 준다", "인증서 검사를 끈다", "상태 코드만 숫자로 출력한다"], "answer": [0], "explain": "소문자 <code>-i</code>는 헤더와 본문을 함께 보여 줍니다. 인증서 검사를 끄는 옵션은 <code>-k</code>입니다."}, {"type": "O/X", "prompt": "<code>python3 -m http.server</code>에서 <code>--directory</code>를 생략하면 <code>--bind 0.0.0.0</code>으로 연 서버는 명령을 실행한 현재 폴더를 공개한다.", "options": ["참", "거짓"], "answer": [0], "explain": "개인 파일이 노출되지 않도록 실습 폴더를 명시합니다. 실제 외부 공개 여부는 방화벽 설정에도 달려 있습니다."}, {"type": "객관식", "prompt": "클라우드 방화벽(Lightsail)과 UFW에 대한 설명으로 옳은 것은?", "options": ["한쪽에 규칙을 추가하면 다른 쪽에도 반영된다", "외부에서 접속하려면 켜져 있는 두 방화벽을 모두 통과해야 한다", "서버 안의 curl이 성공하면 두 방화벽이 모두 열린 것이다", "UFW는 서버 바깥에서 트래픽을 검사한다"], "answer": [1], "explain": "클라우드 방화벽은 서버 바깥, UFW는 서버 안에서 검사합니다. 루프백 요청은 방화벽 확인의 증거가 아닙니다."}, {"type": "객관식", "prompt": "방화벽 규칙에서 내 컴퓨터만 8000번에 접속하도록 할 때 출발지에 적을 값은?", "options": ["서버의 공인 IP", "<code>127.0.0.1</code>", "내 컴퓨터가 인터넷에 나갈 때 쓰는 공인 IP", "서버의 사설 IP"], "answer": [2], "explain": "출발지는 접속하는 쪽의 주소입니다. 네트워크를 옮기면 바뀔 수 있습니다."}, {"type": "객관식", "prompt": "원격 서버에서 UFW를 안전하게 켜는 순서는?", "options": ["UFW 활성화 → 22번 허용 → 새 SSH 확인", "기존 SSH 창 종료 → UFW 활성화 → 22번 허용", "22번 허용 → 복구 예약 취소 → UFW 활성화 → 새 SSH 확인", "22번 허용 → 자동 복구 예약 확인 → UFW 활성화 → 새 SSH 확인 → 예약 취소"], "answer": [3], "explain": "기존 SSH 창은 열어 두고, 새 접속이 성공한 것을 확인한 뒤에 복구 예약을 취소합니다."}, {"type": "객관식", "prompt": "두 방화벽은 8000번을 허용한다. 브라우저에서 즉시 <code>ERR_CONNECTION_REFUSED</code>가 나올 때 먼저 확인할 것은?", "options": ["<code>ss -ltn 'sport = :8000'</code>으로 프로그램의 대기 여부와 주소", "<code>chmod 400</code> 적용 여부", "<code>known_hosts</code>의 서버 지문", "<code>resolvectl</code>로 example.com 조회"], "answer": [0], "explain": "연결 거절은 대체로 서버까지 닿았지만 받는 프로그램이 없다는 신호입니다. 앱이 127.0.0.1에서만 기다리는지 확인합니다."}, {"type": "O/X", "prompt": "<code>sudo systemctl stop ufw-lab-rollback.timer</code>를 실행하면 켜져 있던 UFW도 함께 꺼진다.", "options": ["참", "거짓"], "answer": [1], "explain": "나중에 UFW를 끄려던 예약만 취소됩니다. 현재 켜진 방화벽은 그대로 유지됩니다."}];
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

틀린 문항이 있다면 해당 글의 명령어와 실습 과정을 다시 확인해 보세요.

1. [Linux SSH: 내 컴퓨터의 터미널에서 Ubuntu 서버에 접속하고 돌아오기](https://hyunwo.github.io/2026/12/15/linux-ssh-from-local-terminal/)
2. [Linux scp로 파일 주고받기, IP·포트·이름 해석으로 연결 경로 확인하기](https://hyunwo.github.io/2026/12/16/linux-scp-file-transfer/)
3. [Linux curl: HTTP 응답과 종료 상태를 따로 읽어 실패한 단계 구분하기](https://hyunwo.github.io/2026/12/18/linux-curl-http-response/)
4. [Linux 방화벽: 클라우드 방화벽과 Ubuntu 방화벽(UFW) 구분하기](https://hyunwo.github.io/2026/12/19/linux-cloud-firewall-ufw/)

## 마무리

연결이 안 될 때는 주소, 포트, 프로그램의 대기 상태, 방화벽, 인증을 하나씩 확인해 원인을 좁혀 보세요. HTTP 응답을 받았다면 상태 코드와 `curl`의 종료 상태를 따로 읽는 것도 잊지 마세요.
