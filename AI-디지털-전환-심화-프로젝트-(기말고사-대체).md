# 종합 프로젝트 (기말고사 대체)

[AI 디지털 전환 종합 프로젝트 (기말).pdf](https://github.com/user-attachments/files/29161045/AI.pdf)

# 추가 (노래(홍보), 영상) (Suno, Runway ML)

https://suno.com/s/fbFRHxJCKsB0Q1WG (suno)

https://github.com/user-attachments/assets/ec9cd0ab-fcfd-4e20-b4b0-50cef739aa80 (Runway ML)

# 시연 이미지(+코드)

<img width="3667" height="2322" alt="01-input" src="https://github.com/user-attachments/assets/48d94408-f2b5-445a-aa93-c68e869c4370" />
<img width="3667" height="2322" alt="02-analyzing" src="https://github.com/user-attachments/assets/4a1ed1bc-ed23-4c22-8c81-472a0eb7ea21" />
<img width="3667" height="2322" alt="03-result" src="https://github.com/user-attachments/assets/9e5312d8-4f99-49b5-85a7-f2aa1a36d28d" />

# 구현 코드

# TeamFlow AI — Demo Source Code

> AI 기반 팀 프로젝트 역할 분배 및 협업 자동화 시스템
> 대학교 AI 활용 프로젝트 발표 (2026)

---

## 📌 프로젝트 개요

대학생 팀 프로젝트에서 자주 발생하는 4가지 문제 — **역할 몰림**, **무임승차**, **일정 충돌**, **소통 문제** — 를 해결하기 위해, AI가 팀원의 역량 데이터를 분석해 최적의 역할을 자동으로 추천하는 시스템입니다.

이 데모는 발표 자료 속 6단계 파이프라인 중 **① 팀원 정보 입력 → ② AI 분석 → ③ 역할 추천 → ⑥ 기여도 분석** 단계를 실제로 동작하는 웹 데모로 구현한 버전입니다.

## ✨ 주요 기능

| 기능 | 설명 |
|---|---|
| 팀원 정보 입력 | 이름, 역량/관심분야, 가능 요일을 카드 형태로 입력 |
| AI 역할 추천 | Claude API가 Role Prompting + Chain-of-Thought 방식으로 팀원별 최적 역할을 분석 |
| 매칭도·기여도 시각화 | 추천 역할별 매칭 점수와 기여도를 막대그래프 대시보드로 표시 |
| DEMO / LIVE 모드 전환 | 기본은 예시 데이터로 안전하게 시연, 원하면 본인 API 키로 실제 분석 가능 |

## 🔗 실제 데모 보기

> GitHub Pages로 배포한 링크를 여기에 추가하세요. 예:
> `https://[username].github.io/[저장소이름]/`

## 🧠 사용한 프롬프트 엔지니어링 기법

- **Role Prompting**: "너는 팀 프로젝트를 코칭하는 전문가야"로 AI에게 전문가 역할 부여
- **Chain-of-Thought**: ① 팀원 강점 파악 → ② 필요 역할 도출 → ③ 매칭 → ④ 기여도 산정 순으로 단계별 추론 유도
- **Structured Output**: 순수 JSON 형식으로만 응답하도록 강제해 화면에 바로 렌더링

## ⚠️ 한계 및 윤리적 고려사항

- 정량적 역량 데이터만으로는 분위기 메이커, 조율 역할 등 무형적 기여를 완전히 측정하기 어렵습니다.
- AI의 역할 추천은 참고용이며, 최종 결정은 반드시 팀원 간 합의를 거쳐야 합니다.
- 팀원 데이터를 입력하기 전 동의를 받는 것을 권장합니다.

---

## 💻 전체 소스코드

아래 세 블록을 합쳐 `index.html` 하나의 파일로 저장하면 그대로 동작합니다.
순서: **HTML 구조 → CSS → JavaScript** (`<style>` 태그 안에 CSS를, `<script>` 태그 안에 JS를 넣는 구조입니다.)

### 1️⃣ HTML 구조

```html
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>TeamFlow AI</title>
<style>
  /* ↓↓↓ 2️⃣ CSS 섹션 전체를 이 안에 붙여넣으세요 ↓↓↓ */
</style>
</head>
<body>
<div id="app"></div>

<script>
  /* ↓↓↓ 3️⃣ JavaScript 섹션 전체를 이 안에 붙여넣으세요 ↓↓↓ */
</script>
</body>
</html>
```

### 2️⃣ CSS (`<style>` 태그 안에 들어갈 내용)

```css
<style>
  @import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap');

  :root{
    --navy: #0F1B3D;
    --navy-soft: #18264F;
    --bg: #F7F8FC;
    --card: #FFFFFF;
    --teal: #2DD4BF;
    --blue: #3B82F6;
    --coral: #FF6B5C;
    --ink: #101426;
    --gray: #64748B;
    --gray-light: #C9CEDC;
    --line: #E4E7F1;
  }

  *{ box-sizing: border-box; }
  html,body{ margin:0; padding:0; }
  body{
    background: var(--bg);
    color: var(--ink);
    font-family: 'Inter', sans-serif;
    -webkit-font-smoothing: antialiased;
  }
  .mono{ font-family:'JetBrains Mono', monospace; }
  .display{ font-family:'Space Grotesk', sans-serif; }

  #app{ max-width: 1180px; margin: 0 auto; padding: 40px 24px 80px; }

  /* HERO */
  .hero{
    display:flex; align-items:flex-end; justify-content:space-between;
    gap: 24px; margin-bottom: 36px; flex-wrap: wrap;
  }
  .hero-left{ display:flex; align-items:center; gap:14px; }
  .logo{
    width: 42px; height:42px; border-radius: 10px;
    background: linear-gradient(135deg, var(--teal), var(--blue));
    display:flex; align-items:center; justify-content:center;
    font-family:'Space Grotesk'; font-weight:700; color:#fff; font-size:18px;
    flex-shrink:0;
  }
  .hero h1{
    font-family:'Space Grotesk'; font-size: 26px; font-weight:700; margin:0;
    letter-spacing: -0.01em;
  }
  .hero .tag{
    font-size: 12.5px; color: var(--gray); margin-top:2px;
  }
  .badge{
    font-size: 11px; font-family:'JetBrains Mono'; color: var(--blue);
    background: rgba(59,130,246,0.08); border: 1px solid rgba(59,130,246,0.25);
    padding: 5px 10px; border-radius: 100px; letter-spacing: 0.02em;
    cursor:pointer; display:flex; align-items:center; gap:6px; transition: all 0.15s;
  }
  .badge:hover{ background: rgba(59,130,246,0.14); }
  .badge.live{
    color: #0E7A6E; background: rgba(45,212,191,0.1); border-color: rgba(45,212,191,0.35);
  }
  .badge-dot{ width:6px; height:6px; border-radius:50%; background: var(--blue); flex-shrink:0; }
  .badge.live .badge-dot{ background: var(--teal); }

  /* API KEY MODAL */
  .modal-overlay{
    position: fixed; inset:0; background: rgba(15,27,61,0.45);
    display:flex; align-items:center; justify-content:center; z-index: 100;
    padding: 20px;
  }
  .modal-box{
    background: #fff; border-radius: 16px; padding: 26px; max-width: 420px; width:100%;
    box-shadow: 0 24px 60px -12px rgba(15,27,61,0.35);
  }
  .modal-box h3{ font-family:'Space Grotesk'; font-size:17px; margin:0 0 8px; }
  .modal-box p{ font-size: 12.5px; color: var(--gray); line-height:1.6; margin: 0 0 16px; }
  .modal-box input{
    width:100%; border:1px solid var(--line); border-radius:10px; padding: 11px 13px;
    font-family:'JetBrains Mono'; font-size: 12.5px; margin-bottom:14px;
  }
  .modal-box input:focus{ outline:none; border-color: var(--blue); }
  .modal-actions{ display:flex; gap:10px; }
  .modal-actions button{
    flex:1; padding: 11px; border-radius: 10px; border:none; cursor:pointer;
    font-family:'Inter'; font-weight:600; font-size: 13.5px;
  }
  .modal-cancel{ background: var(--bg); color: var(--gray); }
  .modal-confirm{ background: var(--navy); color:#fff; }
  .modal-confirm:disabled{ opacity:0.5; cursor:not-allowed; }
  .modal-note{
    font-size:11.5px; color: var(--gray); background: var(--bg); padding:10px 12px;
    border-radius: 8px; line-height:1.6; margin-bottom:14px;
  }
  .modal-link{ color: var(--blue); text-decoration:none; }

  /* LAYOUT */
  .grid{
    display:grid; grid-template-columns: 1fr 1fr; gap: 28px; align-items:start;
  }
  @media (max-width: 880px){ .grid{ grid-template-columns: 1fr; } }

  .panel-label{
    font-family:'JetBrains Mono'; font-size: 11px; color: var(--gray);
    text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 12px;
    display:flex; align-items:center; gap:8px;
  }
  .panel-label::before{
    content:''; width:6px; height:6px; border-radius:50%;
    background: var(--blue); display:inline-block;
  }

  /* MEMBER CARDS */
  .member-card{
    background: var(--card); border: 1px solid var(--line); border-radius: 14px;
    padding: 16px 18px; margin-bottom: 12px; position: relative;
    transition: border-color 0.2s;
  }
  .member-card:focus-within{ border-color: var(--blue); }
  .member-row{ display:flex; gap:10px; margin-bottom:10px; }
  .member-row:last-child{ margin-bottom:0; }
  .member-row input, .member-row textarea, .member-row select{
    width:100%; border: 1px solid var(--line); border-radius:8px;
    padding: 9px 11px; font-family:'Inter'; font-size: 13.5px; color: var(--ink);
    background: #FBFBFE; resize: none; transition: border-color 0.15s;
  }
  .member-row input:focus, .member-row textarea:focus{
    outline:none; border-color: var(--blue); background:#fff;
  }
  .name-input{ font-family:'Space Grotesk'; font-weight:600; font-size: 14.5px !important; max-width: 140px; flex-shrink:0; }
  .skills-input{ flex:1; }
  .remove-btn{
    position:absolute; top:12px; right:12px; width:22px; height:22px;
    border:none; background:none; color: var(--gray-light); cursor:pointer;
    font-size: 16px; line-height:1; border-radius:6px;
  }
  .remove-btn:hover{ color: var(--coral); background: rgba(255,107,92,0.08); }
  .field-label{
    font-size: 10.5px; color: var(--gray); font-family:'JetBrains Mono';
    margin-bottom: 4px; display:block; text-transform: uppercase; letter-spacing: 0.04em;
  }
  .avail-row{ display:flex; gap:6px; flex-wrap:wrap; }
  .avail-chip{
    font-size: 12px; padding: 5px 10px; border-radius: 100px;
    border: 1px solid var(--line); background: #FBFBFE; cursor:pointer;
    color: var(--gray); font-family:'Inter'; transition: all 0.15s; user-select:none;
  }
  .avail-chip.active{
    background: var(--navy); border-color: var(--navy); color: #fff;
  }

  .add-member-btn{
    width:100%; padding: 12px; border: 1.5px dashed var(--gray-light);
    border-radius: 14px; background: transparent; color: var(--gray);
    font-family:'Inter'; font-weight:600; font-size: 13.5px; cursor:pointer;
    transition: all 0.15s; margin-bottom: 18px;
  }
  .add-member-btn:hover{ border-color: var(--blue); color: var(--blue); background: rgba(59,130,246,0.04); }

  .project-input{
    width:100%; border: 1px solid var(--line); border-radius:12px;
    padding: 13px 14px; font-family:'Inter'; font-size: 13.5px;
    margin-bottom: 18px; background:#FBFBFE; min-height: 56px; resize: vertical;
  }
  .project-input:focus{ outline:none; border-color: var(--blue); background:#fff; }

  .analyze-btn{
    width:100%; padding: 15px; border:none; border-radius: 12px;
    background: linear-gradient(135deg, var(--navy), var(--navy-soft));
    color:#fff; font-family:'Space Grotesk'; font-weight:600; font-size: 15px;
    cursor:pointer; display:flex; align-items:center; justify-content:center; gap:10px;
    transition: transform 0.12s, box-shadow 0.2s;
    box-shadow: 0 8px 24px -8px rgba(15,27,61,0.5);
  }
  .analyze-btn:hover{ transform: translateY(-1px); box-shadow: 0 10px 28px -8px rgba(15,27,61,0.6); }
  .analyze-btn:disabled{ opacity:0.6; cursor:not-allowed; transform:none; }
  .analyze-btn .spark{
    width:16px; height:16px;
    background: linear-gradient(135deg, var(--teal), var(--blue));
    border-radius: 4px; flex-shrink:0;
  }

  .error-box{
    margin-top:12px; padding: 12px 14px; background: rgba(255,107,92,0.08);
    border: 1px solid rgba(255,107,92,0.3); border-radius: 10px;
    color: #B5392E; font-size: 13px;
  }

  /* RESULTS PANEL */
  .results-panel{
    background: var(--card); border: 1px solid var(--line); border-radius: 16px;
    padding: 22px; min-height: 420px;
  }
  .empty-state{
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    height: 380px; text-align:center; color: var(--gray-light);
  }
  .empty-state .icon{
    width: 56px; height: 56px; border-radius: 16px;
    background: linear-gradient(135deg, rgba(45,212,191,0.1), rgba(59,130,246,0.1));
    display:flex; align-items:center; justify-content:center; margin-bottom: 16px;
    font-size: 24px;
  }
  .empty-state p{ font-size: 13px; color: var(--gray); max-width: 240px; line-height:1.6; margin:0; }

  .loading-state{
    display:flex; flex-direction:column; align-items:center; justify-content:center;
    height: 380px; gap: 16px;
  }
  .pulse-dot{
    width: 48px; height:48px; border-radius:14px;
    background: linear-gradient(135deg, var(--teal), var(--blue));
    animation: pulse 1.4s ease-in-out infinite;
  }
  @keyframes pulse{
    0%, 100%{ transform: scale(1); opacity:1; }
    50%{ transform: scale(0.85); opacity:0.7; }
  }
  .loading-text{ font-family:'JetBrains Mono'; font-size:12px; color: var(--gray); }

  /* ASSIGNMENT CARDS */
  .summary-line{
    font-size: 13.5px; color: var(--gray); line-height:1.65; margin-bottom: 20px;
    padding-bottom: 18px; border-bottom: 1px solid var(--line);
  }
  .assignment{
    display:flex; gap:14px; padding: 16px 0; border-bottom: 1px solid var(--line);
    animation: slideIn 0.4s ease backwards;
  }
  .assignment:last-child{ border-bottom:none; padding-bottom:0; }
  @keyframes slideIn{
    from{ opacity:0; transform: translateX(8px); }
    to{ opacity:1; transform: translateX(0); }
  }
  .avatar{
    width: 38px; height:38px; border-radius: 10px; flex-shrink:0;
    display:flex; align-items:center; justify-content:center;
    font-family:'Space Grotesk'; font-weight:700; color:#fff; font-size:14px;
  }
  .assign-body{ flex:1; min-width:0; }
  .assign-top{ display:flex; align-items:baseline; justify-content:space-between; gap:8px; margin-bottom:4px; }
  .assign-name{ font-family:'Space Grotesk'; font-weight:600; font-size: 14.5px; }
  .assign-score{ font-family:'JetBrains Mono'; font-size: 12px; color: var(--gray); flex-shrink:0; }
  .assign-role{
    display:inline-block; font-size: 12px; font-weight:600; color: var(--blue);
    background: rgba(59,130,246,0.08); padding: 3px 9px; border-radius: 6px; margin-bottom: 6px;
  }
  .assign-reason{ font-size: 12.5px; color: var(--gray); line-height:1.55; margin:0; }

  /* CONTRIBUTION DASHBOARD */
  .dash-section{ margin-top: 28px; }
  .dash-title{
    font-family:'JetBrains Mono'; font-size: 11px; color: var(--gray);
    text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 14px;
  }
  .bar-row{ display:flex; align-items:center; gap: 10px; margin-bottom: 10px; }
  .bar-name{ width: 78px; flex-shrink:0; font-size: 12.5px; font-weight:600; font-family:'Space Grotesk'; text-align:right; }
  .bar-track{ flex:1; height: 20px; background: var(--bg); border-radius: 6px; overflow:hidden; position:relative; }
  .bar-fill{
    height:100%; border-radius:6px;
    background: linear-gradient(90deg, var(--teal), var(--blue));
    width:0%; transition: width 1s cubic-bezier(0.16,1,0.3,1);
  }
  .bar-value{
    width: 32px; flex-shrink:0; font-family:'JetBrains Mono'; font-size:12px; color: var(--gray); text-align:right;
  }

  .footer-note{
    margin-top: 14px; padding: 12px 14px; background: rgba(45,212,191,0.06);
    border: 1px solid rgba(45,212,191,0.25); border-radius: 10px;
    font-size: 12px; color: #0E7A6E; line-height:1.6;
  }

  ::placeholder{ color: var(--gray-light); }
</style>
```

### 3️⃣ JavaScript (`<script>` 태그 안에 들어갈 내용)

```javascript
<script>
const COLORS = ['#3B82F6','#2DD4BF','#FF6B5C','#8B5CF6','#F59E0B','#10B981','#EC4899'];
const DAYS = ['월','화','수','목','금','토','일'];

let state = {
  members: [
    { id: 1, name: '김민준', skills: '발표, 기획, 커뮤니케이션', avail: ['월','수','금'] },
    { id: 2, name: '이서연', skills: '디자인, UI/UX, Figma', avail: ['화','목','금'] },
    { id: 3, name: '박도윤', skills: '개발, 백엔드, DB 설계', avail: ['월','화','수','목'] },
  ],
  project: '',
  status: 'idle', // idle | loading | done | error
  error: '',
  result: null,
  mode: 'demo', // demo | live
  apiKey: '',
  showModal: false,
  modalKeyInput: '',
};

function render(){
  const app = document.getElementById('app');
  app.innerHTML = `
    <div class="hero">
      <div class="hero-left">
        <div class="logo">tf</div>
        <div>
          <h1>TeamFlow AI</h1>
          <div class="tag">팀원 정보를 입력하면 AI가 최적 역할을 추천합니다</div>
        </div>
      </div>
      <div class="badge ${state.mode==='live' ? 'live' : ''}" id="mode-badge">
        <span class="badge-dot"></span>
        ${state.mode==='live' ? 'MY API 키 · LIVE' : 'DEMO 모드'}
      </div>
    </div>

    ${state.showModal ? renderModal() : ''}

    <div class="grid">
      <div>
        <div class="panel-label">팀원 & 프로젝트 정보</div>
        <div id="member-list"></div>
        <button class="add-member-btn" id="add-member">+ 팀원 추가</button>

        <label class="field-label" style="margin-bottom:6px;">프로젝트 개요</label>
        <textarea class="project-input" id="project-input" placeholder="예: 캡스톤 프로젝트 — AI 챗봇 웹서비스 개발 (기획/디자인/개발/QA 필요, 4주)">${escapeHtml(state.project)}</textarea>

        <button class="analyze-btn" id="analyze-btn" ${state.status==='loading' ? 'disabled' : ''}>
          <span class="spark"></span>
          ${state.status==='loading' ? '분석 중...' : 'AI 역할 추천 받기'}
        </button>
        ${state.status==='error' ? `<div class="error-box">⚠ ${escapeHtml(state.error)}</div>` : ''}
      </div>

      <div>
        <div class="panel-label">AI 분석 결과</div>
        <div class="results-panel" id="results-panel"></div>
      </div>
    </div>
  `;

  renderMembers();
  renderResults();

  document.getElementById('add-member').onclick = addMember;
  document.getElementById('analyze-btn').onclick = runAnalysis;
  document.getElementById('project-input').oninput = (e) => { state.project = e.target.value; };
  document.getElementById('mode-badge').onclick = () => {
    if (state.mode === 'live'){
      state.mode = 'demo';
      state.apiKey = '';
      render();
    } else {
      state.showModal = true;
      render();
    }
  };
  bindModalEvents();
}

function renderMembers(){
  const list = document.getElementById('member-list');
  list.innerHTML = state.members.map((m, idx) => `
    <div class="member-card">
      ${state.members.length > 1 ? `<button class="remove-btn" data-idx="${idx}" title="삭제">×</button>` : ''}
      <div class="member-row">
        <input class="name-input" data-idx="${idx}" data-field="name" placeholder="이름" value="${escapeHtml(m.name)}">
        <input class="skills-input" data-idx="${idx}" data-field="skills" placeholder="역량 / 관심분야 (예: 개발, 디자인, 발표...)" value="${escapeHtml(m.skills)}">
      </div>
      <div class="member-row" style="margin-bottom:0;">
        <div style="width:100%;">
          <span class="field-label">가능 요일</span>
          <div class="avail-row">
            ${DAYS.map(d => `<div class="avail-chip ${m.avail.includes(d) ? 'active' : ''}" data-idx="${idx}" data-day="${d}">${d}</div>`).join('')}
          </div>
        </div>
      </div>
    </div>
  `).join('');

  list.querySelectorAll('input').forEach(inp => {
    inp.oninput = (e) => {
      const idx = +e.target.dataset.idx;
      const field = e.target.dataset.field;
      state.members[idx][field] = e.target.value;
    };
  });
  list.querySelectorAll('.remove-btn').forEach(btn => {
    btn.onclick = (e) => {
      const idx = +e.target.dataset.idx;
      state.members.splice(idx, 1);
      render();
    };
  });
  list.querySelectorAll('.avail-chip').forEach(chip => {
    chip.onclick = (e) => {
      const idx = +e.target.dataset.idx;
      const day = e.target.dataset.day;
      const m = state.members[idx];
      const pos = m.avail.indexOf(day);
      if (pos >= 0) m.avail.splice(pos, 1); else m.avail.push(day);
      renderMembers();
    };
  });
}

function renderModal(){
  return `
    <div class="modal-overlay" id="modal-overlay">
      <div class="modal-box">
        <h3>내 Claude API 키로 실제 분석</h3>
        <p>키를 입력하면 더미 데이터 대신 실제 Claude API를 호출해서 팀원 정보를 분석합니다.</p>
        <div class="modal-note">
          🔒 입력한 키는 이 브라우저 탭에만 메모리로 저장되며, 어디로도 전송·저장되지 않습니다. 새로고침하면 사라져요.<br>
          키가 없다면 <a class="modal-link" href="https://console.anthropic.com/settings/keys" target="_blank" rel="noopener">console.anthropic.com</a>에서 발급할 수 있습니다.
        </div>
        <input type="password" id="modal-key-input" placeholder="sk-ant-..." value="${escapeHtml(state.modalKeyInput)}">
        <div class="modal-actions">
          <button class="modal-cancel" id="modal-cancel-btn">취소</button>
          <button class="modal-confirm" id="modal-confirm-btn">연결하고 사용하기</button>
        </div>
      </div>
    </div>
  `;
}

function bindModalEvents(){
  const overlay = document.getElementById('modal-overlay');
  if (!overlay) return;
  overlay.addEventListener('click', (e) => { if (e.target === overlay) closeModal(); });
  document.getElementById('modal-cancel-btn').onclick = closeModal;
  const keyInput = document.getElementById('modal-key-input');
  keyInput.oninput = (e) => { state.modalKeyInput = e.target.value; };
  keyInput.onkeydown = (e) => { if (e.key === 'Enter') confirmModal(); };
  document.getElementById('modal-confirm-btn').onclick = confirmModal;
  keyInput.focus();
}

function confirmModal(){
  const key = state.modalKeyInput.trim();
  if (!key){ return; }
  state.apiKey = key;
  state.mode = 'live';
  state.showModal = false;
  render();
}

function closeModal(){
  state.showModal = false;
  state.modalKeyInput = '';
  render();
}

function addMember(){
  const id = Math.max(0, ...state.members.map(m=>m.id)) + 1;
  state.members.push({ id, name: '', skills: '', avail: [] });
  render();
}

function escapeHtml(str){
  const div = document.createElement('div');
  div.textContent = str || '';
  return div.innerHTML;
}

function renderResults(){
  const panel = document.getElementById('results-panel');

  if (state.status === 'loading'){
    panel.innerHTML = `
      <div class="loading-state">
        <div class="pulse-dot"></div>
        <div class="loading-text">팀원 역량 분석 중...</div>
      </div>
    `;
    return;
  }

  if (state.status === 'done' && state.result){
    const r = state.result;
    panel.innerHTML = `
      <div class="summary-line">${escapeHtml(r.summary || '')}</div>
      <div id="assignments"></div>
      <div class="dash-section">
        <div class="dash-title">기여도 균형 점수</div>
        <div id="contrib-bars"></div>
        <div class="footer-note">💡 ${escapeHtml(r.balance_note || '')}</div>
      </div>
    `;
    const assignEl = document.getElementById('assignments');
    assignEl.innerHTML = (r.assignments || []).map((a, i) => {
      const color = COLORS[i % COLORS.length];
      const initial = (a.name || '?').charAt(0);
      return `
        <div class="assignment" style="animation-delay:${i*0.08}s">
          <div class="avatar" style="background:${color}">${escapeHtml(initial)}</div>
          <div class="assign-body">
            <div class="assign-top">
              <span class="assign-name">${escapeHtml(a.name)}</span>
              <span class="assign-score mono">매칭도 ${a.match_score}%</span>
            </div>
            <span class="assign-role">${escapeHtml(a.role)}</span>
            <p class="assign-reason">${escapeHtml(a.reason)}</p>
          </div>
        </div>
      `;
    }).join('');

    const barsEl = document.getElementById('contrib-bars');
    barsEl.innerHTML = (r.assignments || []).map((a, i) => {
      const color = COLORS[i % COLORS.length];
      return `
        <div class="bar-row">
          <div class="bar-name">${escapeHtml(a.name)}</div>
          <div class="bar-track"><div class="bar-fill" id="bar-${i}" style="background:linear-gradient(90deg, ${color}, ${color}cc)"></div></div>
          <div class="bar-value mono">${a.contribution_score}</div>
        </div>
      `;
    }).join('');

    requestAnimationFrame(() => {
      (r.assignments || []).forEach((a, i) => {
        const el = document.getElementById(`bar-${i}`);
        if (el) setTimeout(() => { el.style.width = a.contribution_score + '%'; }, 50);
      });
    });
    return;
  }

  panel.innerHTML = `
    <div class="empty-state">
      <div class="icon">🤖</div>
      <p>팀원 정보를 입력하고<br>"AI 역할 추천 받기"를 눌러보세요</p>
    </div>
  `;
}

function buildMockResult(members){
  const roles = ['프로젝트 매니저 · 발표', 'UI/UX 디자인', '백엔드 개발', '리서치 · 문서화', 'QA · 테스트', '프론트엔드 개발'];
  const reasonsBySkill = [
    { kw: ['발표','기획','커뮤니케이션','리더'], role: '프로젝트 매니저 · 발표', reason: '의사소통과 기획 역량이 두드러져 팀 조율과 최종 발표를 맡기에 적합합니다.' },
    { kw: ['디자인','ui','ux','figma'], role: 'UI/UX 디자인', reason: '디자인 툴 활용 경험과 시각적 감각이 강해 사용자 인터페이스 설계에 강점이 있습니다.' },
    { kw: ['개발','백엔드','db','서버'], role: '백엔드 개발', reason: '시스템 설계와 데이터 처리 역량이 확인되어 서비스의 핵심 로직을 담당하기 좋습니다.' },
    { kw: ['프론트','react','웹'], role: '프론트엔드 개발', reason: '웹 구현 경험이 있어 실제 사용자 화면을 만드는 역할에 적합합니다.' },
    { kw: ['리서치','문서','분석'], role: '리서치 · 문서화', reason: '자료 조사와 정리 역량이 뛰어나 프로젝트 근거 자료 확보에 기여할 수 있습니다.' },
    { kw: ['qa','테스트','꼼꼼'], role: 'QA · 테스트', reason: '세심함과 검증 역량이 돋보여 품질 관리를 맡기에 적합합니다.' },
  ];

  const used = new Set();
  const assignments = members.map((m, i) => {
    const skillsLower = (m.skills || '').toLowerCase();
    let matched = reasonsBySkill.find(r => !used.has(r.role) && r.kw.some(k => skillsLower.includes(k)));
    if (!matched) matched = reasonsBySkill.find(r => !used.has(r.role)) || reasonsBySkill[i % reasonsBySkill.length];
    used.add(matched.role);
    const matchScore = 78 + Math.floor(Math.random() * 18);
    const contribScore = 70 + Math.floor(Math.random() * 26);
    return {
      name: m.name,
      role: matched.role,
      match_score: matchScore,
      reason: matched.reason,
      contribution_score: contribScore,
    };
  });

  return {
    summary: `${members.length}명의 팀원 역량을 분석한 결과, 각자의 강점에 맞춰 역할을 배분하면 역할 몰림 없이 균형 잡힌 협업이 가능합니다. (예시 데모 데이터)`,
    assignments,
    balance_note: '예시 데이터입니다. 우측 상단 배지를 눌러 본인의 API 키를 입력하면 실제 분석 결과를 받아볼 수 있어요.',
  };
}

async function runAnalysis(){
  const validMembers = state.members.filter(m => m.name.trim());
  if (validMembers.length < 1){
    state.status = 'error';
    state.error = '최소 1명 이상의 팀원 이름을 입력해주세요.';
    render();
    return;
  }

  state.status = 'loading';
  state.error = '';
  render();

  // DEMO 모드: 약간의 지연 후 그럴듯한 예시 결과 표시
  if (state.mode !== 'live'){
    await new Promise(res => setTimeout(res, 900));
    state.result = buildMockResult(validMembers);
    state.status = 'done';
    render();
    return;
  }

  // LIVE 모드: 사용자가 입력한 API 키로 실제 Claude API 호출
  const memberDesc = validMembers.map(m =>
    `- ${m.name}: 역량/관심분야 [${m.skills || '정보없음'}], 가능요일 [${m.avail.join(', ') || '정보없음'}]`
  ).join('\n');

  const prompt = `너는 대학생 팀 프로젝트를 코칭하는 전문가야. 아래 팀원 정보와 프로젝트 개요를 보고, 각 팀원에게 가장 적합한 역할을 추천해줘.

[프로젝트 개요]
${state.project.trim() || '(구체적 개요 없음 - 일반적인 팀 프로젝트로 가정)'}

[팀원 정보]
${memberDesc}

다음 단계로 생각해줘: ① 각 팀원의 강점 파악 → ② 프로젝트에 필요한 역할 도출 → ③ 최적 매칭 → ④ 공정한 기여도 점수 산정(역할 난이도와 팀 기여 비중을 고려, 합이 100에 가깝지 않아도 됨, 각자 0-100점 절대평가).

반드시 아래 JSON 형식으로만 응답해. 다른 텍스트, 설명, 코드블록 마커 없이 순수 JSON만 출력해:

{
  "summary": "전체 분석에 대한 2문장 이내 요약",
  "assignments": [
    {"name": "팀원이름", "role": "추천 역할(2-4단어)", "match_score": 매칭도 정수(0-100), "reason": "추천 이유 1-2문장", "contribution_score": 예상 기여도 점수 정수(0-100)}
  ],
  "balance_note": "역할 분배의 균형성, 잠재 리스크(역할 몰림 등)에 대한 1문장 코멘트"
}`;

  try{
    const response = await fetch("https://api.anthropic.com/v1/messages", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "x-api-key": state.apiKey,
        "anthropic-version": "2023-06-01",
        "anthropic-dangerous-direct-browser-access": "true"
      },
      body: JSON.stringify({
        model: "claude-sonnet-4-6",
        max_tokens: 1000,
        messages: [{ role: "user", content: prompt }]
      })
    });

    if (!response.ok){
      const errBody = await response.text().catch(() => '');
      throw new Error(`API 오류 (${response.status}). API 키가 올바른지, 브라우저 직접 호출 권한이 있는지 확인해주세요.`);
    }

    const data = await response.json();
    const textBlock = (data.content || []).find(c => c.type === 'text');
    if (!textBlock) throw new Error('AI 응답을 받지 못했습니다.');

    let cleaned = textBlock.text.trim();
    cleaned = cleaned.replace(/^```json\s*/i, '').replace(/^```\s*/i, '').replace(/```\s*$/i, '');

    const parsed = JSON.parse(cleaned);
    state.result = parsed;
    state.status = 'done';
  } catch(err){
    console.error(err);
    state.status = 'error';
    state.error = err.message;
  }
  render();
}

render();
```

---

## 🛠 사용 방법

1. 위 세 블록을 합쳐 `index.html` 파일로 저장합니다.
2. 저장소 루트(또는 `docs/` 폴더)에 올리고 **Settings → Pages**에서 GitHub Pages를 활성화합니다.
3. 기본은 **DEMO 모드**로 동작해 예시 분석 결과를 보여줍니다.

---

*TeamFlow AI | AI 기반 팀 프로젝트 역할 분배 및 협업 자동화 시스템*


