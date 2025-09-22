<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>SocialNet — Facebook-style UI (Demo)</title>
  <style>
    /* Reset */
    *{box-sizing:border-box;margin:0;padding:0;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial}
    body{background:#f0f2f5;color:#1c1e21}

    /* Topbar */
    .topbar{height:56px;background:#fff;display:flex;align-items:center;justify-content:space-between;padding:0 16px;border-bottom:1px solid #e6e6e6;position:sticky;top:0;z-index:10}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:36px;height:36px;border-radius:6px;background:linear-gradient(135deg,#1877f2,#1da1f2);display:flex;align-items:center;justify-content:center;color:#fff;font-weight:700}
    .search{display:flex;align-items:center;background:#f0f2f5;padding:6px 10px;border-radius:18px;gap:8px}
    .search input{border:none;background:transparent;outline:none;width:220px}
    .top-actions{display:flex;align-items:center;gap:8px}
    .icon{width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;cursor:pointer}
    .icon:hover{background:#f0f2f5}

    /* Layout */
    .container{max-width:1100px;margin:18px auto;display:grid;grid-template-columns:240px 1fr 320px;gap:18px;padding:0 12px}

    /* Left sidebar */
    .sidebar{background:transparent}
    .card{background:#fff;border-radius:12px;padding:12px;margin-bottom:12px;border:1px solid #e6e6e6}
    .profile-row{display:flex;align-items:center;gap:12px}
    .avatar{width:44px;height:44px;border-radius:50%;background:#cfcfcf}
    .nav-list{margin-top:12px}
    .nav-item{display:flex;align-items:center;gap:10px;padding:8px;border-radius:8px;cursor:pointer}
    .nav-item:hover{background:#f0f2f5}

    /* Composer */
    .composer{display:flex;gap:12px;align-items:flex-start}
    .composer .input{flex:1;border-radius:10px;border:1px solid #e6e6e6;padding:10px;background:#fff}

    /* Feed */
    .feed .post{background:#fff;border-radius:12px;padding:14px;margin-bottom:14px;border:1px solid #e6e6e6}
    .post-header{display:flex;align-items:center;justify-content:space-between}
    .post-author{display:flex;align-items:center;gap:10px}
    .post-meta{color:#65676b;font-size:13px}
    .post-body{margin-top:8px;font-size:15px;line-height:1.4}
    .post-media{margin-top:10px;border-radius:8px;overflow:hidden}
    .post-media img{width:100%;display:block}
    .post-actions{display:flex;gap:8px;margin-top:10px;border-top:1px solid #eee;padding-top:10px}
    .action-btn{flex:1;padding:8px;border-radius:8px;display:flex;align-items:center;justify-content:center;gap:8px;cursor:pointer}
    .action-btn:hover{background:#f0f2f5}
    .liked{color:#1877f2;font-weight:600}

    /* Right sidebar */
    .right .suggestion{display:flex;align-items:center;justify-content:space-between;padding:8px;border-radius:8px}

    /* Responsive */
    @media (max-width:1050px){
      .container{grid-template-columns:1fr}
      .right{display:none}
      .sidebar{display:none}
    }

    /* Simple modal */
    .modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,0.4);display:flex;align-items:center;justify-content:center}
    .modal{background:#fff;border-radius:12px;width:520px;max-width:95%;padding:16px}

    /* tiny utilities */
    .muted{color:#65676b}
    button{cursor:pointer}
  </style>
</head>
<body>

  <div class="topbar">
    <div class="brand">
      <div class="logo">SN</div>
      <div style="font-weight:700;letter-spacing:0.2px">SocialNet</div>
      <div class="search" style="margin-left:12px">
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M21 21l-4.35-4.35" stroke="#606770" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/><circle cx="11" cy="11" r="6" stroke="#606770" stroke-width="1.5"/></svg>
        <input placeholder="Search SocialNet" />
      </div>
    </div>

    <div class="top-actions">
      <div class="icon" title="Home">🏠</div>
      <div class="icon" title="Watch">🎬</div>
      <div class="icon" title="Marketplace">🛒</div>
      <div class="icon" title="Profile">👤</div>
    </div>
  </div>

  <main class="container">

    <!-- LEFT SIDEBAR -->
    <aside class="sidebar">
      <div class="card">
        <div class="profile-row">
          <div class="avatar"></div>
          <div>
            <div style="font-weight:700">Nikolozi User</div>
            <div class="muted" style="font-size:13px">View your profile</div>
          </div>
        </div>
      </div>

      <div class="card nav-list">
        <div class="nav-item">🏠 <div>Feed</div></div>
        <div class="nav-item">👥 <div>Friends</div></div>
        <div class="nav-item">💬 <div>Messenger</div></div>
        <div class="nav-item">📺 <div>Watch</div></div>
        <div class="nav-item">🛒 <div>Marketplace</div></div>
      </div>

      <div class="card">
        <div style="font-weight:700;margin-bottom:8px">Shortcuts</div>
        <div class="nav-item">📌 Pages</div>
        <div class="nav-item">📅 Events</div>
      </div>
    </aside>

    <!-- FEED -->
    <section class="feed">

      <!-- Composer card -->
      <div class="card composer">
        <div class="avatar"></div>
        <div style="flex:1">
          <div class="input" id="composerInput" contenteditable="true" role="textbox" aria-label="Create post" style="min-height:46px">What's on your mind, Nikolozi?</div>
          <div style="display:flex;gap:8px;justify-content:space-between;margin-top:10px">
            <div style="display:flex;gap:8px">
              <button onclick="openModal()">➕ Photo</button>
              <button onclick="openModal()">😊 Feeling</button>
            </div>
            <div>
              <button onclick="createPost()">Post</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Example posts -->
      <div class="post card" data-post-id="1">
        <div class="post-header">
          <div class="post-author">
            <div class="avatar" style="width:44px;height:44px;border-radius:50%"></div>
            <div>
              <div style="font-weight:700">Alice T.</div>
              <div class="post-meta">2 hrs · <span class="muted">Public</span></div>
            </div>
          </div>
          <div class="muted">•••</div>
        </div>
        <div class="post-body">Had a great walk today along the river — the sun was perfect!</div>
        <div class="post-media"><img src="https://picsum.photos/800/400?random=1" alt="post image"/></div>
        <div class="post-actions">
          <div class="action-btn like-btn" onclick="toggleLike(this)">👍 <span class="lbl">Like</span></div>
          <div class="action-btn" onclick="focusComment(this)">💬 <span class="lbl">Comment</span></div>
          <div class="action-btn">↗️ <span class="lbl">Share</span></div>
        </div>
        <div class="comments" style="margin-top:8px">
          <div class="comment" style="padding:8px 0;border-top:1px solid #f0f0f0">
            <div style="display:flex;gap:8px;align-items:flex-start">
              <div class="avatar" style="width:34px;height:34px"></div>
              <div>
                <div style="font-weight:700;font-size:14px">Mark</div>
                <div class="muted" style="font-size:13px">Lovely!</div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="post card" data-post-id="2">
        <div class="post-header">
          <div class="post-author">
            <div class="avatar" style="width:44px;height:44px;border-radius:50%"></div>
            <div>
              <div style="font-weight:700">Gaming Group</div>
              <div class="post-meta">1 day · <span class="muted">Friends</span></div>
            </div>
          </div>
          <div class="muted">•••</div>
        </div>
        <div class="post-body">Patch 1.2 dropped — servers are back up. See you tonight!</div>
        <div class="post-actions">
          <div class="action-btn like-btn" onclick="toggleLike(this)">👍 <span class="lbl">Like</span></div>
          <div class="action-btn" onclick="focusComment(this)">💬 <span class="lbl">Comment</span></div>
          <div class="action-btn">↗️ <span class="lbl">Share</span></div>
        </div>
      </div>

    </section>

    <!-- RIGHT SIDEBAR -->
    <aside class="right">
      <div class="card">
        <div style="font-weight:700;margin-bottom:8px">Contacts</div>
        <div class="suggestion"><div style="display:flex;gap:8px;align-items:center"><div class="avatar" style="width:34px;height:34px"></div><div>Levan</div></div><div class="muted">●</div></div>
        <div class="suggestion" style="margin-top:8px"><div style="display:flex;gap:8px;align-items:center"><div class="avatar" style="width:34px;height:34px"></div><div>Nino</div></div><div class="muted">○</div></div>
      </div>

      <div class="card">
        <div style="font-weight:700;margin-bottom:8px">Events</div>
        <div class="muted">No upcoming events</div>
      </div>
    </aside>

  </main>

  <!-- Modal (hidden by default) -->
  <div id="modalRoot" style="display:none"></div>

  <script>
    // Simple interactivity (like toggles, create post, modal)
    function toggleLike(el){
      el.classList.toggle('liked');
      const lbl = el.querySelector('.lbl');
      if(el.classList.contains('liked')) lbl.textContent = 'Liked'; else lbl.textContent = 'Like';
    }

    function focusComment(el){
      // auto-scroll to comments (demo)
      const post = el.closest('.post');
      if(!post) return;
      post.scrollIntoView({behavior:'smooth',block:'center'});
      // flash background
      post.style.transition='background 0.3s';
      post.style.background='#f7fbff';
      setTimeout(()=>post.style.background='#fff',800);
    }

    function openModal(){
      const root = document.getElementById('modalRoot');
      root.style.display='block';
      root.innerHTML = `
        <div class="modal-backdrop">
          <div class="modal">
            <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:8px">
              <div style="font-weight:700">Create Post</div>
              <button onclick="closeModal()">✖</button>
            </div>
            <div style="display:flex;gap:10px;align-items:flex-start;margin-bottom:8px">
              <div class="avatar"></div>
              <div contenteditable="true" id="modalInput" style="min-height:80px;border:1px solid #e6e6e6;padding:10px;border-radius:8px">What's happening?</div>
            </div>
            <div style="display:flex;justify-content:flex-end;gap:8px">
              <button onclick="closeModal()">Cancel</button>
              <button onclick="postFromModal()">Post</button>
            </div>
          </div>
        </div>
      `;
    }

    function closeModal(){
      const root = document.getElementById('modalRoot');
      root.style.display='none';
      root.innerHTML='';
    }

    function postFromModal(){
      const txt = document.getElementById('modalInput').innerText.trim();
      if(!txt) return alert('Write something first');
      addPostToFeed(txt);
      closeModal();
    }

    function createPost(){
      const txt = document.getElementById('composerInput').innerText.trim();
      if(!txt) return alert('Type a message to post');
      addPostToFeed(txt);
      document.getElementById('composerInput').innerText = '';
    }

    function addPostToFeed(text){
      const feed = document.querySelector('.feed');
      const postId = Date.now();
      const div = document.createElement('div');
      div.className = 'post card';
      div.dataset.postId = postId;
      div.innerHTML = `\
        <div class="post-header">\
          <div class="post-author">\
            <div class="avatar" style="width:44px;height:44px;border-radius:50%"></div>\
            <div>\
              <div style="font-weight:700">You</div>\
              <div class="post-meta">Just now · <span class="muted">Friends</span></div>\
            </div>\
          </div>\
          <div class="muted">•••</div>\
        </div>\
        <div class="post-body">${escapeHtml(text)}</div>\
        <div class="post-actions">\
          <div class="action-btn like-btn" onclick="toggleLike(this)">👍 <span class="lbl">Like</span></div>\
          <div class="action-btn" onclick="focusComment(this)">💬 <span class="lbl">Comment</span></div>\
          <div class="action-btn">↗️ <span class="lbl">Share</span></div>\
        </div>\
      `;
      // insert after composer (first child)
      const composer = document.querySelector('.composer').closest('.card');
      composer.parentNode.insertBefore(div, composer.nextSibling);
      div.scrollIntoView({behavior:'smooth',block:'center'});
    }

    function escapeHtml(unsafe) {
      return unsafe.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;").replace(/\"/g, "&quot;").replace(/'/g, "&#039;");
    }

    // keyboard shortcut: press N to focus composer
    document.addEventListener('keydown',function(e){
      if(e.key.toLowerCase()==='n' && !e.target.isContentEditable && e.target.tagName !== 'INPUT' && e.target.tagName !== 'TEXTAREA'){
        const composer = document.getElementById('composerInput');
        composer.focus();
        e.preventDefault();
      }
    });
  </script>
</body>
</html>
