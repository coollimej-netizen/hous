<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>프로젝트 공유기 (간단)</title>
  <style>
    :root{--bg:#f6f8fb;--card:#ffffff;--accent:#2563eb;--danger:#e11d48}
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,'Noto Sans KR',sans-serif;margin:0;background:var(--bg);color:#0f172a}
    .container{max-width:900px;margin:36px auto;padding:20px}
    .card{background:var(--card);border-radius:12px;padding:20px;box-shadow:0 6px 20px rgba(16,24,40,0.06)}
    h1{margin:0 0 6px;font-size:20px}
    p.lead{color:#475569;margin:0 0 16px}

    /* 시작 화면 */
    .start-screen{display:flex;align-items:center;justify-content:space-between;gap:20px}
    .start-left{flex:1}
    .num-grid{display:flex;gap:8px;margin-top:12px}
    .num-btn{width:56px;height:56px;border-radius:10px;border:2px dashed rgba(15,23,42,0.08);display:flex;align-items:center;justify-content:center;font-weight:700;cursor:pointer;background:#fff}
    .num-btn:hover{transform:scale(1.03)}

    /* 앱 영역 */
    .app{margin-top:20px}
    form{display:flex;gap:8px;flex-wrap:wrap}
    input[type=text]{flex:1;padding:12px;border-radius:8px;border:1px solid #e6e9ef}
    textarea{width:100%;padding:10px;border-radius:8px;border:1px solid #e6e9ef}
    button.primary{background:var(--accent);color:#fff;padding:10px 14px;border-radius:8px;border:0;cursor:pointer}
    button.ghost{background:transparent;border:1px solid #e6e9ef;padding:10px 12px;border-radius:8px;cursor:pointer}

    ul.projects{list-style:none;padding:0;margin:16px 0 0;display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:12px}
    li.project{background:#fbfdff;border-radius:10px;padding:12px;border:1px solid #eef2ff;display:flex;flex-direction:column}
    .project h3{margin:0 0 6px;font-size:16px}
    .project p{margin:0 0 10px;color:#475569}
    .project .meta{display:flex;justify-content:space-between;align-items:center}
    .small{font-size:12px;color:#6b7280}
    .del{background:transparent;border:0;color:var(--danger);cursor:pointer}

    footer{margin-top:18px;font-size:13px;color:#64748b}

    @media(max-width:600px){.start-screen{flex-direction:column;align-items:flex-start}.num-grid{flex-wrap:wrap}}
  </style>
</head>
<body>
  <div class="container">
    <div class="card">
      <h1>프로젝트 공유기</h1>
      <p class="lead">시작하려면 번호(키) <strong>1</strong>을 누르거나 아래 버튼을 클릭하세요. 시작 후 프로젝트를 추가하고 삭제할 수 있습니다.</p>

      <div id="startScreen" class="start-screen">
        <div class="start-left">
          <p>원하시면 숫자 키로도 시작할 수 있어요. 예: 키보드에서 <strong>1</strong>을 누르세요.</p>
          <div class="num-grid">
            <div class="num-btn" data-num="1">1</div>
            <div class="num-btn" data-num="2">2</div>
            <div class="num-btn" data-num="3">3</div>
          </div>
        </div>
        <div>
          <button id="btnStart" class="primary">1. 시작</button>
        </div>
      </div>

      <div id="app" class="app" style="display:none">
        <h2>프로젝트 추가</h2>
        <form id="projectForm">
          <input id="title" type="text" placeholder="프로젝트 제목 (필수)" required />
          <input id="owner" type="text" placeholder="작성자 (선택)" />
          <button class="primary" type="submit">추가</button>
          <button id="btnBack" type="button" class="ghost">뒤로</button>
        </form>
        <textarea id="desc" rows="3" placeholder="설명 (선택)"></textarea>

        <ul id="projects" class="projects" aria-live="polite"></ul>
        <footer>프로젝트는 브라우저 로컬에 저장됩니다. 새로고침해도 남아있습니다.</footer>
      </div>
    </div>
  </div>

  <script>
    // 간단한 로컬 저장 프로젝트 앱
    const startScreen = document.getElementById('startScreen');
    const app = document.getElementById('app');
    const btnStart = document.getElementById('btnStart');
    const numBtns = document.querySelectorAll('.num-btn');
    const form = document.getElementById('projectForm');
    const titleInput = document.getElementById('title');
    const descInput = document.getElementById('desc');
    const ownerInput = document.getElementById('owner');
    const projectsEl = document.getElementById('projects');
    const btnBack = document.getElementById('btnBack');

    const STORAGE_KEY = 'simple_project_sharing_v1';

    function loadProjects(){
      try{
        return JSON.parse(localStorage.getItem(STORAGE_KEY) || '[]');
      }catch(e){return []}
    }
    function saveProjects(list){
      localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
    }

    function render(){
      const list = loadProjects();
      projectsEl.innerHTML = '';
      if(list.length === 0){
        projectsEl.innerHTML = '<li class="small">등록된 프로젝트가 없습니다. 추가해보세요.</li>';
        return;
      }

      list.slice().reverse().forEach((p, idx)=>{
        const li = document.createElement('li');
        li.className = 'project';
        li.innerHTML = `
          <div>
            <h3>${escapeHtml(p.title)}</h3>
            <p>${escapeHtml(p.desc || '')}</p>
          </div>
          <div class="meta">
            <div class="small">작성자: ${escapeHtml(p.owner||'익명')}</div>
            <div>
              <button class="del" data-id="${p.id}">삭제</button>
            </div>
          </div>
        `;
        projectsEl.appendChild(li);
      });
    }

    function escapeHtml(s){
      if(!s) return '';
      return String(s).replace(/[&<>"']/g, function(m){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":"&#39;"}[m]});
    }

    function startApp(){
      startScreen.style.display = 'none';
      app.style.display = 'block';
      titleInput.focus();
      render();
    }

    btnStart.addEventListener('click', startApp);
    numBtns.forEach(b=>b.addEventListener('click', ()=>{
      if(b.dataset.num === '1') startApp();
      else alert('숫자 '+b.dataset.num+'가 눌렸습니다. 시작하려면 1을 눌러주세요.');
    }));

    // 키보드 숫자 지원
    window.addEventListener('keydown', (ev)=>{
      if(ev.key === '1' && startScreen.style.display !== 'none'){
        startApp();
      }
    });

    form.addEventListener('submit', (e)=>{
      e.preventDefault();
      const title = titleInput.value.trim();
      if(!title) return alert('제목을 입력하세요.');
      const owner = ownerInput.value.trim();
      const desc = descInput.value.trim();
      const list = loadProjects();
      const item = {id: Date.now()+Math.random(), title, owner, desc, created: new Date().toISOString()};
      list.push(item);
      saveProjects(list);
      titleInput.value = ''; ownerInput.value = ''; descInput.value = '';
      render();
      titleInput.focus();
    });

    projectsEl.addEventListener('click', (e)=>{
      if(e.target.matches('button.del')){
        const id = e.target.dataset.id;
        if(!confirm('정말 삭제하시겠어요?')) return;
        let list = loadProjects();
        list = list.filter(item => String(item.id) !== String(id));
        saveProjects(list);
        render();
      }
    });

    btnBack.addEventListener('click', ()=>{
      app.style.display = 'none';
      startScreen.style.display = 'flex';
    });

    // 초기 렌더 준비: startScreen 보임
  </script>
</body>
</html>
# hous
