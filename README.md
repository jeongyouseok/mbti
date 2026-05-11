# mbti
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>내 친구와 닮은 화학 원소는?</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800;900&family=Noto+Sans+KR:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
    :root {
        --bg: #0a0a12;
        --border: rgba(255,255,255,0.08);
        --text: #f0f0f8;
        --muted: #6060a0;
        --accent1: #c084fc;
        --accent2: #38bdf8;
        --agree: #34d399;
        --disagree: #a78bfa;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
        font-family: 'Noto Sans KR', 'Malgun Gothic', sans-serif;
        background: var(--bg);
        color: var(--text);
        min-height: 100vh;
        overflow-x: hidden;
        position: relative;
    }

    /* ─── Orbs ─── */
    .orb { position:fixed; border-radius:50%; filter:blur(90px); pointer-events:none; z-index:0; animation:drift 18s ease-in-out infinite alternate; }
    .orb1 { width:380px;height:380px;background:#c084fc;opacity:.2;top:-120px;left:-100px;animation-delay:0s; }
    .orb2 { width:300px;height:300px;background:#38bdf8;opacity:.16;bottom:-80px;right:-80px;animation-delay:-8s; }
    .orb3 { width:220px;height:220px;background:#4ade80;opacity:.1;top:40%;left:55%;animation-delay:-4s; }
    @keyframes drift { from{transform:translate(0,0) scale(1);} to{transform:translate(28px,18px) scale(1.12);} }

    /* ══════════════════════
       LANDING PAGE
    ══════════════════════ */
    #landing {
        position:relative; z-index:1;
        min-height:100vh;
        display:flex; flex-direction:column; align-items:center;
        padding-top: 72px;
        transition: opacity .5s ease, transform .5s ease;
    }
    #landing.exit { opacity:0; transform:scale(.97) translateY(-10px); pointer-events:none; }

    /* hero */
    .hero { text-align:center; padding:0 28px; animation:heroIn .9s cubic-bezier(.16,1,.3,1) both; }
    @keyframes heroIn { from{opacity:0;transform:translateY(28px);} to{opacity:1;transform:translateY(0);} }

    .hero-eyebrow {
        display:inline-flex; align-items:center; gap:8px;
        background:rgba(192,132,252,.12); border:1px solid rgba(192,132,252,.28);
        border-radius:100px; padding:5px 16px;
        font-size:.72rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase;
        color:#d8b4fe; margin-bottom:28px;
    }
    .hero-title {
        font-family:'Syne',sans-serif;
        font-size:clamp(2.8rem,9vw,4.6rem);
        font-weight:900; line-height:1.04; letter-spacing:-.02em;
        background:linear-gradient(135deg,#fff 0%,#c084fc 50%,#38bdf8 100%);
        -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
        margin-bottom:18px;
    }
    .hero-sub { font-size:.92rem; color:rgba(255,255,255,.4); line-height:1.75; }

    /* floating element bubbles */
    .elements-float {
        position:relative; width:100%; max-width:440px;
        height:120px; margin:38px auto 0;
        animation:heroIn 1s .18s cubic-bezier(.16,1,.3,1) both;
    }
    .el-bubble {
        position:absolute; display:flex; flex-direction:column; align-items:center; justify-content:center;
        border-radius:16px; border:1px solid rgba(255,255,255,.1);
        backdrop-filter:blur(10px); user-select:none;
        animation:floatBubble ease-in-out infinite alternate;
        transition:transform .25s cubic-bezier(.34,1.56,.64,1);
        cursor:default;
    }
    .el-bubble:hover { transform:scale(1.14) translateY(-6px) !important; }
    .el-sym { font-family:'Syne',sans-serif; font-weight:800; line-height:1; }
    .el-name { font-size:.54rem; font-weight:600; opacity:.55; margin-top:3px; letter-spacing:.04em; }

    .b1 { width:70px;height:70px; left:0;   top:22px; background:rgba(192,132,252,.18); animation-duration:3.6s; animation-delay:0s; }
    .b1 .el-sym { font-size:1.55rem; color:#d8b4fe; }
    .b2 { width:55px;height:55px; left:82px;top:8px;  background:rgba(56,189,248,.15);  animation-duration:4.2s; animation-delay:-.9s; }
    .b2 .el-sym { font-size:1.15rem; color:#7dd3fc; }
    .b3 { width:80px;height:80px; left:50%;transform:translateX(-50%); top:8px; background:rgba(250,204,21,.15); animation-duration:3.9s; animation-delay:-.4s; }
    .b3 .el-sym { font-size:1.75rem; color:#fde047; }
    .b4 { width:54px;height:54px; right:72px;top:14px; background:rgba(74,222,128,.15); animation-duration:4.5s; animation-delay:-1.3s; }
    .b4 .el-sym { font-size:1.1rem; color:#86efac; }
    .b5 { width:66px;height:66px; right:0;  top:24px; background:rgba(251,113,133,.15); animation-duration:3.3s; animation-delay:-.6s; }
    .b5 .el-sym { font-size:1.4rem; color:#fca5a5; }

    @keyframes floatBubble { from{transform:translateY(0);} to{transform:translateY(-14px);} }

    /* ── Bottom Sheet ── */
    .bottom-sheet {
        position:fixed; bottom:0; left:0; right:0; z-index:20;
        background:rgba(14,14,22,.94);
        backdrop-filter:blur(36px); -webkit-backdrop-filter:blur(36px);
        border-top:1px solid rgba(255,255,255,.1);
        border-radius:28px 28px 0 0;
        padding:12px 28px 40px;
        max-width:680px; margin:0 auto;
        transform:translateY(calc(100% - 60px));
        transition:transform .65s cubic-bezier(.16,1,.3,1);
        box-shadow:0 -24px 60px rgba(0,0,0,.55);
        cursor:pointer;
    }
    .bottom-sheet.open { transform:translateY(0); cursor:default; }

    .sheet-handle { width:40px;height:4px; background:rgba(255,255,255,.16); border-radius:4px; margin:0 auto 18px; }

    .sheet-peek { display:flex; align-items:center; justify-content:space-between; margin-bottom:2px; }
    .peek-label { font-size:.8rem; font-weight:700; letter-spacing:.08em; text-transform:uppercase; color:var(--accent1); }
    .peek-hint { font-size:.75rem; color:rgba(255,255,255,.3); display:flex; align-items:center; gap:6px; }
    .peek-arrow { font-size:1rem; transition:transform .4s ease; }
    .bottom-sheet.open .peek-arrow { transform:rotate(180deg); }

    /* sheet body fades in */
    .sheet-content {
        opacity:0; transform:translateY(14px);
        transition:opacity .4s .12s ease, transform .4s .12s ease;
        pointer-events:none;
        margin-top:16px;
    }
    .bottom-sheet.open .sheet-content { opacity:1; transform:translateY(0); pointer-events:auto; }

    /* info pills */
    .info-pills { display:flex; gap:8px; flex-wrap:wrap; margin-bottom:20px; }
    .pill { display:flex; align-items:center; gap:6px; background:rgba(255,255,255,.06); border:1px solid rgba(255,255,255,.08); border-radius:100px; padding:6px 14px; font-size:.77rem; font-weight:600; color:rgba(255,255,255,.65); }

    /* element preview grid */
    .el-list-title { font-size:.68rem; font-weight:700; letter-spacing:.1em; text-transform:uppercase; color:var(--muted); margin-bottom:11px; }
    .el-list { display:grid; grid-template-columns:1fr 1fr; gap:8px; margin-bottom:24px; }
    .el-list-item { display:flex; align-items:center; gap:10px; background:rgba(255,255,255,.04); border:1px solid rgba(255,255,255,.06); border-radius:12px; padding:9px 12px; }
    .el-list-sym { font-family:'Syne',sans-serif; font-size:.95rem; font-weight:800; width:26px; text-align:center; flex-shrink:0; }
    .el-list-name { font-size:.72rem; font-weight:600; color:rgba(255,255,255,.8); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
    .el-list-mbti { font-size:.64rem; color:var(--muted); margin-top:1px; }

    /* CTA */
    .start-btn {
        display:flex; align-items:center; justify-content:center; gap:10px;
        width:100%; padding:17px;
        background:linear-gradient(135deg,var(--accent1),var(--accent2));
        color:#fff; border:none; border-radius:16px;
        font-family:'Noto Sans KR',sans-serif; font-size:1rem; font-weight:700; letter-spacing:.03em;
        cursor:pointer;
        box-shadow:0 8px 28px rgba(192,132,252,.35);
        transition:transform .22s cubic-bezier(.34,1.56,.64,1), box-shadow .22s;
    }
    .start-btn:hover { transform:translateY(-2px) scale(1.02); box-shadow:0 14px 36px rgba(192,132,252,.5); }
    .start-btn:active { transform:scale(.97); }
    .start-btn .btn-arrow { font-size:1.1rem; transition:transform .25s; }
    .start-btn:hover .btn-arrow { transform:translateX(4px); }

    /* ══════════════════════
       QUIZ PAGE
    ══════════════════════ */
    #quiz-page {
        display:none; position:relative; z-index:1;
        min-height:100vh; align-items:center; justify-content:center; padding:20px;
    }
    #quiz-page.visible { display:flex; animation:quizIn .6s cubic-bezier(.16,1,.3,1) both; }
    @keyframes quizIn { from{opacity:0;transform:translateY(32px);} to{opacity:1;transform:translateY(0);} }

    .container {
        position:relative; z-index:1;
        background:rgba(255,255,255,.035); backdrop-filter:blur(24px); -webkit-backdrop-filter:blur(24px);
        border:1px solid var(--border); border-radius:28px; padding:44px 40px;
        max-width:620px; width:100%;
        box-shadow:0 24px 64px rgba(0,0,0,.5), inset 0 1px 0 rgba(255,255,255,.07);
    }

    .quiz-header { margin-bottom:34px; }
    .badge { display:inline-flex; align-items:center; gap:6px; background:rgba(192,132,252,.15); border:1px solid rgba(192,132,252,.3); border-radius:100px; padding:5px 14px; font-size:.73rem; font-weight:700; color:#d8b4fe; letter-spacing:.05em; text-transform:uppercase; margin-bottom:13px; }
    .quiz-header h1 { font-family:'Syne',sans-serif; font-size:1.65rem; font-weight:800; line-height:1.2; background:linear-gradient(135deg,#f0f0f8 0%,#c084fc 55%,#38bdf8 100%); -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text; margin-bottom:5px; }
    .quiz-header p { font-size:.8rem; color:var(--muted); }

    .progress-wrap { margin-bottom:32px; }
    .progress-meta { display:flex; justify-content:space-between; align-items:center; margin-bottom:8px; }
    .progress-label { font-size:.76rem; font-weight:700; color:var(--muted); letter-spacing:.06em; }
    .progress-count { font-family:'Syne',sans-serif; font-size:.86rem; font-weight:700; color:var(--accent1); }
    .progress-track { width:100%; height:4px; background:rgba(255,255,255,.07); border-radius:4px; overflow:hidden; }
    .progress-fill { height:100%; background:linear-gradient(90deg,var(--accent1),var(--accent2)); border-radius:4px; transition:width .5s cubic-bezier(.4,0,.2,1); box-shadow:0 0 10px rgba(192,132,252,.4); }

    .question-wrap { min-height:90px; display:flex; align-items:center; margin-bottom:38px; }
    #question { font-size:1.1rem; line-height:1.78; font-weight:500; color:var(--text); word-break:keep-all; animation:fadeUp .35s ease both; }
    @keyframes fadeUp { from{opacity:0;transform:translateY(10px);} to{opacity:1;transform:translateY(0);} }

    .likert-wrapper { display:flex; align-items:center; justify-content:space-between; gap:12px; }
    .scale-label { font-size:.75rem; font-weight:700; letter-spacing:.03em; white-space:nowrap; min-width:40px; }
    .scale-label.agree { color:var(--agree); text-align:left; }
    .scale-label.disagree { color:var(--disagree); text-align:right; }
    .circles { display:flex; align-items:center; justify-content:center; gap:10px; flex:1; }
    .circle { border-radius:50%; cursor:pointer; border:2px solid transparent; background:rgba(255,255,255,.06); transition:transform .18s cubic-bezier(.34,1.56,.64,1), background .18s, box-shadow .18s; flex-shrink:0; }
    .circle:hover { transform:scale(1.3); background:rgba(255,255,255,.14); }
    .circle:active { transform:scale(.93); }
    .c-3 { width:46px;height:46px;border-color:#34d399; } .c-3:hover { box-shadow:0 0 16px rgba(52,211,153,.55); }
    .c-2 { width:37px;height:37px;border-color:#6ee7b7; } .c-2:hover { box-shadow:0 0 14px rgba(110,231,183,.45); }
    .c-1 { width:28px;height:28px;border-color:#a7f3d0; } .c-1:hover { box-shadow:0 0 12px rgba(167,243,208,.35); }
    .c0  { width:22px;height:22px;border-color:rgba(255,255,255,.2); } .c0:hover { box-shadow:0 0 10px rgba(255,255,255,.15); }
    .c1  { width:28px;height:28px;border-color:#c4b5fd; } .c1:hover { box-shadow:0 0 12px rgba(196,181,253,.35); }
    .c2  { width:37px;height:37px;border-color:#a78bfa; } .c2:hover { box-shadow:0 0 14px rgba(167,139,250,.45); }
    .c3  { width:46px;height:46px;border-color:#7c3aed; } .c3:hover { box-shadow:0 0 16px rgba(124,58,237,.55); }

    /* RESULT */
    .result-box { animation:fadeUp .5s ease both; }
    .result-badge { display:inline-flex; align-items:center; gap:8px; background:rgba(192,132,252,.12); border:1px solid rgba(192,132,252,.25); border-radius:100px; padding:6px 16px; font-size:.7rem; font-weight:700; letter-spacing:.08em; color:#d8b4fe; text-transform:uppercase; margin-bottom:16px; }
    .mbti-type { font-family:'Syne',sans-serif; font-size:.95rem; font-weight:700; letter-spacing:.18em; color:var(--muted); margin-bottom:4px; }
    .element-title { font-family:'Syne',sans-serif; font-size:2.2rem; font-weight:800; line-height:1.1; margin-bottom:7px; background:linear-gradient(135deg,#6ee7b7,#38bdf8); -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text; }
    .element-subtitle { font-size:1rem; font-weight:600; color:rgba(255,255,255,.6); margin-bottom:24px; }
    .desc-card { background:rgba(255,255,255,.04); border:1px solid rgba(255,255,255,.07); border-radius:16px; padding:20px 22px; margin-bottom:16px; text-align:left; }
    .desc-card-title { font-size:.68rem; font-weight:700; letter-spacing:.1em; color:var(--muted); text-transform:uppercase; margin-bottom:12px; }
    .hashtag { display:flex; align-items:flex-start; gap:8px; font-size:.88rem; color:rgba(255,255,255,.8); margin-bottom:8px; line-height:1.6; }
    .hashtag::before { content:'·'; color:var(--accent1); font-size:1.2rem; line-height:1.2; flex-shrink:0; }
    .likes-row { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-top:15px; padding-top:15px; border-top:1px solid rgba(255,255,255,.06); }
    .like-chip { background:rgba(52,211,153,.08); border:1px solid rgba(52,211,153,.2); border-radius:12px; padding:11px 13px; }
    .dislike-chip { background:rgba(248,113,113,.08); border:1px solid rgba(248,113,113,.2); border-radius:12px; padding:11px 13px; }
    .chip-label { font-size:.66rem; font-weight:700; letter-spacing:.08em; text-transform:uppercase; margin-bottom:3px; }
    .like-chip .chip-label { color:#34d399; } .dislike-chip .chip-label { color:#f87171; }
    .chip-text { font-size:.82rem; color:rgba(255,255,255,.7); line-height:1.4; }
    .pt-card { background:rgba(255,255,255,.03); border:1px solid rgba(255,255,255,.06); border-radius:16px; padding:18px; margin-bottom:16px; }
    .pt-card-title { font-size:.68rem; font-weight:700; letter-spacing:.1em; color:var(--muted); text-transform:uppercase; margin-bottom:13px; }
    .pt-wrapper { width:100%; overflow-x:auto; padding-bottom:5px; }
    .periodic-table { display:grid; grid-template-columns:repeat(18,26px); grid-template-rows:repeat(7,26px); gap:3px; min-width:516px; }
    .pt-cell { background:rgba(255,255,255,.04); color:rgba(255,255,255,.26); font-size:10px; font-weight:600; display:flex; align-items:center; justify-content:center; border-radius:4px; border:1px solid rgba(255,255,255,.04); }
    .pt-cell.highlight { background:linear-gradient(135deg,rgba(192,132,252,.85),rgba(56,189,248,.85)); color:#fff; font-size:11px; font-weight:800; border-color:transparent; animation:pulseCell 2s ease-in-out infinite; }
    @keyframes pulseCell { 0%,100%{box-shadow:0 0 12px rgba(192,132,252,.5),0 0 24px rgba(56,189,248,.2);} 50%{box-shadow:0 0 22px rgba(192,132,252,.8),0 0 44px rgba(56,189,248,.4);} }
    .ratio-section { margin-bottom:16px; }
    .ratio-section-title { font-size:.68rem; font-weight:700; letter-spacing:.1em; color:var(--muted); text-transform:uppercase; margin-bottom:12px; }
    .ratio-item { margin-bottom:12px; }
    .ratio-meta { display:flex; justify-content:space-between; align-items:center; margin-bottom:5px; }
    .ratio-labels-wrap { display:flex; gap:6px; align-items:center; }
    .ratio-lbl { font-size:.76rem; font-weight:600; color:rgba(255,255,255,.5); }
    .ratio-pct { font-family:'Syne',sans-serif; font-size:.82rem; font-weight:700; }
    .pct-left { color:var(--accent2); } .pct-right { color:var(--accent1); }
    .bar-track { height:5px; background:rgba(255,255,255,.07); border-radius:6px; display:flex; overflow:hidden; }
    .bar-l { background:linear-gradient(90deg,var(--accent2),#818cf8); height:100%; transition:width 1.2s cubic-bezier(.4,0,.2,1); }
    .bar-r { background:linear-gradient(90deg,#818cf8,var(--accent1)); height:100%; transition:width 1.2s cubic-bezier(.4,0,.2,1); }
    .restart-btn { display:inline-flex; align-items:center; gap:8px; margin-top:4px; padding:14px 32px; background:linear-gradient(135deg,var(--accent1),var(--accent2)); color:#fff; border:none; border-radius:100px; font-weight:700; font-size:.92rem; cursor:pointer; transition:transform .2s cubic-bezier(.34,1.56,.64,1),box-shadow .2s; box-shadow:0 8px 24px rgba(192,132,252,.3); font-family:'Noto Sans KR',sans-serif; }
    .restart-btn:hover { transform:translateY(-2px) scale(1.03); box-shadow:0 14px 32px rgba(192,132,252,.45); }
    .restart-btn:active { transform:scale(.97); }

    ::-webkit-scrollbar { height:4px; width:4px; }
    ::-webkit-scrollbar-track { background:transparent; }
    ::-webkit-scrollbar-thumb { background:rgba(255,255,255,.13); border-radius:4px; }

    @media (max-width:480px) {
        .container { padding:30px 20px; }
        .hero-title { font-size:2.6rem; }
        .el-list { grid-template-columns:1fr; }
        .bottom-sheet { padding:12px 20px 36px; }
        .likes-row { grid-template-columns:1fr; }
    }
</style>
</head>
<body>

<div class="orb orb1"></div>
<div class="orb orb2"></div>
<div class="orb orb3"></div>

<!-- ══════ LANDING ══════ -->
<div id="landing">
    <div class="hero">
        <div class="hero-eyebrow">⚗️ Chemistry × Personality Test</div>
        <h1 class="hero-title">내 친구와 닮은<br>화학 원소는?</h1>
        <p class="hero-sub">60개의 질문으로<br>당신의 성격과 닮은 원소를 찾아드려요</p>
        <div class="elements-float">
            <div class="el-bubble b1"><span class="el-sym">Ne</span><span class="el-name">네온</span></div>
            <div class="el-bubble b2"><span class="el-sym">Si</span><span class="el-name">규소</span></div>
            <div class="el-bubble b3"><span class="el-sym">Au</span><span class="el-name">금</span></div>
            <div class="el-bubble b4"><span class="el-sym">O</span><span class="el-name">산소</span></div>
            <div class="el-bubble b5"><span class="el-sym">Fe</span><span class="el-name">철</span></div>
        </div>
    </div>

    <!-- Bottom Sheet -->
    <div class="bottom-sheet" id="bottomSheet" onclick="handleSheetClick(event)">
        <div class="sheet-handle"></div>
        <div class="sheet-peek">
            <span class="peek-label">✦ 테스트 안내</span>
            <span class="peek-hint"><span class="peek-arrow">↑</span></span>
        </div>

        <div class="sheet-content">
            <div class="info-pills">
                <div class="pill"><span>📝</span> 총 60문항</div>
                <div class="pill"><span>⏱️</span> 약 5~8분 소요</div>
                <div class="pill"><span>🧪</span> 16가지 원소</div>
            </div>

            <div class="el-list-title">✦ 발견할 수 있는 원소들</div>
            <div class="el-list">
                <div class="el-list-item">
                    <span class="el-list-sym" style="color:#d8b4fe">Ne</span>
                    <div><div class="el-list-name">네온</div><div class="el-list-mbti">INFP · 타고난 로맨티스트</div></div>
                </div>
                <div class="el-list-item">
                    <span class="el-list-sym" style="color:#fde047">Au</span>
                    <div><div class="el-list-name">금</div><div class="el-list-mbti">ESTJ · 계획과 약속이 전부</div></div>
                </div>
                <div class="el-list-item">
                    <span class="el-list-sym" style="color:#7dd3fc">He</span>
                    <div><div class="el-list-name">헬륨</div><div class="el-list-mbti">ENFP · 인싸 중에 아싸</div></div>
                </div>
                <div class="el-list-item">
                    <span class="el-list-sym" style="color:#86efac">Fe</span>
                    <div><div class="el-list-name">철</div><div class="el-list-mbti">ENTJ · 카리스마 리더</div></div>
                </div>
                <div class="el-list-item">
                    <span class="el-list-sym" style="color:#fca5a5">O</span>
                    <div><div class="el-list-name">산소</div><div class="el-list-mbti">ISTJ · 조별과제 리더</div></div>
                </div>
                <div class="el-list-item">
                    <span class="el-list-sym" style="color:#fdba74">Pt</span>
                    <div><div class="el-list-name">백금</div><div class="el-list-mbti">ENFJ · 유머러스한 달변가</div></div>
                </div>
            </div>

            <button class="start-btn" onclick="startQuiz(); event.stopPropagation();">
                <span>테스트 시작하기</span>
                <span class="btn-arrow">→</span>
            </button>
        </div>
    </div>
</div>

<!-- ══════ QUIZ PAGE ══════ -->
<div id="quiz-page">
    <div class="container" id="quiz-container">
        <div class="quiz-header">
            <div class="badge">⚗️ Chemistry × Personality</div>
            <h1>내 친구와 닮은 화학 원소는?</h1>
            <p>솔직하게 답할수록 더 정확해요</p>
        </div>
        <div class="progress-wrap">
            <div class="progress-meta">
                <span class="progress-label">PROGRESS</span>
                <span class="progress-count" id="progress-count">1 / 60</span>
            </div>
            <div class="progress-track">
                <div class="progress-fill" id="progress-fill" style="width:1.67%"></div>
            </div>
        </div>
        <div class="question-wrap">
            <div id="question"></div>
        </div>
        <div class="likert-wrapper">
            <span class="scale-label agree">그렇다</span>
            <div class="circles">
                <div class="circle c-3" onclick="answer(3)"  title="매우 그렇다"></div>
                <div class="circle c-2" onclick="answer(2)"  title="그렇다"></div>
                <div class="circle c-1" onclick="answer(1)"  title="조금 그렇다"></div>
                <div class="circle c0"  onclick="answer(0)"  title="보통이다"></div>
                <div class="circle c1"  onclick="answer(-1)" title="조금 아니다"></div>
                <div class="circle c2"  onclick="answer(-2)" title="아니다"></div>
                <div class="circle c3"  onclick="answer(-3)" title="전혀 아니다"></div>
            </div>
            <span class="scale-label disagree">아니다</span>
        </div>
    </div>
</div>

<script>
/* ── Sheet ── */
const sheet = document.getElementById('bottomSheet');
let sheetOpen = false;

setTimeout(() => { sheet.classList.add('open'); sheetOpen = true; }, 700);

function handleSheetClick(e) {
    if (e.target.closest('.sheet-content')) return;
    sheetOpen ? (sheet.classList.remove('open'), sheetOpen=false) : (sheet.classList.add('open'), sheetOpen=true);
}

/* ── Transition to quiz ── */
function startQuiz() {
    const landing = document.getElementById('landing');
    landing.classList.add('exit');
    setTimeout(() => {
        landing.style.display = 'none';
        document.getElementById('quiz-page').classList.add('visible');
        showQuestion();
    }, 500);
}

/* ── Quiz logic ── */
const questions = [
    {q:"내 친구는 새 학기 첫날, 처음 보는 사람에게 먼저 다가가서 반갑게 말을 거는 편이다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 '만약에 우리 학교에 좀비가 나타난다면?' 같은 쓸데없어 보이는 상상을 자주 한다.",typeA:"N",typeB:"S"},
    {q:"내 친구는 누군가 '나 우울해서 앞머리 잘랐어'라고 하면, '왜 우울해?'보다 '앞머리 어떻게 잘랐어?'라고 묻는다.",typeA:"T",typeB:"F"},
    {q:"내 친구는 시험 기간이 되면 요일별, 시간별로 어떤 과목을 몇 페이지까지 공부할지 구체적인 계획표부터 짠다.",typeA:"J",typeB:"P"},
    {q:"내 친구는 주말 내내 집에만 있으면 답답해서, 사람들을 만나러 밖에 나가야 에너지가 충전된다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 설명을 들을 때, 비유보다 딱 핵심과 사실만 깔끔하게 말해주는 것을 더 좋아한다.",typeA:"S",typeB:"N"},
    {q:"내 친구는 수행평가를 할 때, 과정이 즐거운 것보다 결과물을 완벽하게 만들어서 좋은 점수를 받는 게 훨씬 중요하다고 생각한다.",typeA:"T",typeB:"F"},
    {q:"내 친구는 놀러 가기로 했을 때, 어디서 만나서 밥은 뭐 먹을지 미리 다 정해놔야 마음이 편하다.",typeA:"J",typeB:"P"},
    {q:"내 친구는 모둠 활동을 할 때 주로 먼저 아이디어를 내고 대화를 이끌어가는 편이다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 누군가의 이야기를 들을 때, 장소가 어디고 몇 시였는지보다 그 일이 가진 의미나 배경이 더 궁금해한다.",typeA:"N",typeB:"S"},
    {q:"내 친구는 누군가가 고민 상담을 할 때, 무조건 편을 들어주기보다 객관적으로 팩트를 짚어주는 게 진짜 우정이라 생각한다.",typeA:"T",typeB:"F"},
    {q:"내 친구는 숙제나 수행평가는 제출 기한이 넉넉하게 남아있어도 미리미리 해두는 편이다.",typeA:"J",typeB:"P"},
    {q:"내 친구는 쉬는 시간에 교실이 시끄러울 때보다, 조용히 혼자 책을 읽거나 노래를 들을 때 마음이 편하다.",typeA:"I",typeB:"E"},
    {q:"내 친구는 조립 장난감을 맞추거나 요리를 할 때, 설명서나 레시피에 적힌 순서와 용량을 정확히 지킨다.",typeA:"S",typeB:"N"},
    {q:"내 친구는 다른 사람의 부탁을 거절하는 게 너무 미안해서, 자신의 상황이 힘들어도 웬만하면 들어주려고 노력한다.",typeA:"F",typeB:"T"},
    {q:"내 친구의 방 책상이나 서랍은 물건들이 항상 정해진 자리에 깔끔하게 정리되어 있는 편이다.",typeA:"J",typeB:"P"},
    {q:"내 친구는 고민이 생겼을 때 혼자 속으로 생각하기보다, 주변 사람에게 털어놓으며 해결책을 찾는다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 미래에 대한 거창한 상상을 하기보다, 당장 오늘 점심 메뉴나 이번 주말에 할 일에 더 관심이 많다.",typeA:"S",typeB:"N"},
    {q:"내 친구는 대회나 시합에서 졌을 때, '수고했어'라는 위로보다 자신이 뭘 실수했는지 정확히 알려주는 게 더 도움이 된다고 생각한다.",typeA:"T",typeB:"F"},
    {q:"내 친구는 여행을 갈 때 빡빡한 일정표대로 움직이기보다, 그날의 기분과 상황에 따라 즉흥적으로 다니는 게 재밌다고 생각한다.",typeA:"P",typeB:"J"},
    {q:"내 친구는 체육 대회나 축제 때 응원석에 앉아있기보다 직접 나서서 참여하거나 큰 소리로 응원하는 걸 좋아한다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 노래를 들을 때 가사의 숨겨진 의미를 찾기보다 멜로디나 직관적인 가사 자체가 더 귀에 들어온다.",typeA:"S",typeB:"N"},
    {q:"내 친구는 누군가 나쁜 행동을 해서 혼나고 속상해할 때, 잘못을 지적하기보다 우선 속상한 마음에 공감해 준다.",typeA:"F",typeB:"T"},
    {q:"내 친구는 시험 공부를 할 때, 계획을 꼼꼼하게 세우더라도 결국 그날 제일 끌리는 과목 위주로 공부하게 된다.",typeA:"P",typeB:"J"},
    {q:"내 친구는 단체 채팅방에서 대화가 활발할 때, 직접 말하기보다 주로 읽고 넘기는(눈팅하는) 편이다.",typeA:"I",typeB:"E"},
    {q:"내 친구는 버스를 타고 갈 때 창밖을 보며 '저 건물 안에는 누가 살까?' 같은 꼬리에 꼬리를 무는 상상을 자주 한다.",typeA:"N",typeB:"S"},
    {q:"내 친구는 논쟁이나 말싸움이 생겼을 때, 감정적으로 호소하는 사람보다 논리적으로 자기주장을 펼치는 사람에게 더 설득된다.",typeA:"T",typeB:"F"},
    {q:"내 친구의 스마트폰 앱이나 컴퓨터 바탕화면의 폴더들은 나름의 규칙에 따라 깔끔하게 정리되어 있다.",typeA:"J",typeB:"P"},
    {q:"내 친구는 길을 잃었을 때 혼자 지도 앱을 보며 고민하기보다 지나가는 사람에게 바로 물어본다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 누군가의 이야기를 들을 때, '누가, 언제, 어디서, 무엇을 했는지'가 명확해야 이해하기 편하다.",typeA:"S",typeB:"N"},
    {q:"내 친구는 자신의 의견이 맞더라도 다른 사람이 불편해하거나 상처받을 것 같으면 강하게 주장하지 않고 넘어가는 편이다.",typeA:"F",typeB:"T"},
    {q:"내 친구는 약속 장소를 정할 때 '일단 그 역에서 만나서 끌리는 식당에 가자'라고 하는 편이다.",typeA:"P",typeB:"J"},
    {q:"내 친구는 아무리 신나게 놀아도, 집에 돌아오면 '아 재밌었다, 이제 쉬어야지' 하며 혼자만의 시간이 꼭 필요하다.",typeA:"I",typeB:"E"},
    {q:"내 친구는 만약 유튜버가 된다면 어떤 콘텐츠를 찍고 구독자가 몇 명이 될지 아주 구체적으로 상상해 본 적이 있다.",typeA:"N",typeB:"S"},
    {q:"내 친구는 영화나 드라마에서 주인공이 비합리적이고 답답한 선택을 해서 위기에 처하면 불쌍하기보다 화가 난다.",typeA:"T",typeB:"F"},
    {q:"내 친구는 주말에 늦잠을 자거나 하루를 낭비한 것 같으면 마음 한구석이 불편하고 자책하는 편이다.",typeA:"J",typeB:"P"},
    {q:"내 친구는 약속이 갑자기 취소되면 혼자 쉬게 되어서 좋기보다 아쉬운 마음이 훨씬 크다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 미술관이나 박물관에 가면 작품의 숨겨진 의미를 상상하기보다 눈에 보이는 색감이나 형태, 설명을 읽는 것을 더 좋아한다.",typeA:"S",typeB:"N"},
    {q:"내 친구는 열심히 한 노력을 결과와 상관없이 알아주고 칭찬해 줄 때 가장 큰 보람과 감동을 느낀다.",typeA:"F",typeB:"T"},
    {q:"내 친구는 수행평가나 숙제는 마감일이 코앞에 닥쳤을 때 초인적인 집중력이 발휘되어 끝내는 경우가 많다.",typeA:"P",typeB:"J"},
    {q:"내 친구는 엘리베이터나 버스에서 아는 동네 어른을 마주치면 먼저 밝게 인사하고 가벼운 스몰토크를 한다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 하늘에 떠 있는 구름을 보며 '저건 솜사탕 모양이네, 저건 강아지 같아' 하고 모양을 빗대어 상상하는 걸 좋아한다.",typeA:"N",typeB:"S"},
    {q:"내 친구는 조별과제에서 누군가 아파서 아무것도 못했다면, '아픈 건 어쩔 수 없지'라며 안타까운 마음에 점수를 같이 주자고 한다.",typeA:"F",typeB:"T"},
    {q:"내 친구는 뷔페나 식당에 갔을 때, 처음부터 뭘 먹을지 순서를 대략적으로 정해놓고 먹기 시작한다.",typeA:"J",typeB:"P"},
    {q:"내 친구는 여러 명보다 1~2명의 단짝과 깊은 이야기를 나누는 것을 훨씬 선호한다.",typeA:"I",typeB:"E"},
    {q:"내 친구는 책을 읽을 때 판타지나 SF 소설보다 현실에서 일어날 법한 일상물이나 역사적 사실을 다룬 내용이 더 재밌다.",typeA:"S",typeB:"N"},
    {q:"내 친구는 잘못을 했을 때 '미안해, 다 내 잘못이야'라는 말보다 '어떤 부분이 미안하고 앞으로 어떻게 고칠게'라는 말이 더 진정성 있다고 느낀다.",typeA:"T",typeB:"F"},
    {q:"내 친구는 방학이 시작되면 생활 계획표를 동그랗게 그리고, 그 계획대로 지키려고 노력하는 편이다.",typeA:"J",typeB:"P"},
    {q:"내 친구는 길거리에서 누군가 인터뷰를 요청하면 피하기보다 흔쾌히 대답해주는 편이다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 길을 걷다가 멍을 때릴 때, 현실적인 걱정보다 '내가 만약 초능력이 생긴다면?' 같은 엉뚱한 생각을 한다.",typeA:"N",typeB:"S"},
    {q:"내 친구는 억울한 일이 생겼을 때 눈물부터 나기보다 상황을 어떻게 해결해야 할지 머리가 먼저 차갑게 돌아간다.",typeA:"T",typeB:"F"},
    {q:"내 친구는 다이어리에 일정을 적을 때 변경될 것을 대비해 연필로 적거나 대충 메모만 해두는 편이다.",typeA:"P",typeB:"J"},
    {q:"내 친구는 발표 수업을 할 때 수많은 사람들의 시선이 집중되는 상황이 너무 부담스럽고 피하고 싶어한다.",typeA:"I",typeB:"E"},
    {q:"내 친구는 물건을 살 때 성능, 가격, 후기 등 구체적인 수치와 사실을 꼼꼼하게 따져보고 고르는 편이다.",typeA:"S",typeB:"N"},
    {q:"내 친구는 누군가가 다른 의견을 냈을 때, '나를 싫어하나?'라는 생각보다 '그냥 생각이 다르구나' 하고 쿨하게 넘긴다.",typeA:"T",typeB:"F"},
    {q:"내 친구는 길을 가다가 예쁜 카페나 가게를 발견하면 계획에 없었더라도 망설임 없이 훌쩍 들어간다.",typeA:"P",typeB:"J"},
    {q:"내 친구는 새로운 곳(학원, 동아리 등)에 처음 갔을 때, 쉬는 시간에 옆 사람에게 먼저 말을 거는 편이다.",typeA:"E",typeB:"I"},
    {q:"내 친구는 단어를 외울 때 무작정 쓰면서 암기하기보다 그림을 떠올리거나 나름의 연상법을 만들어 외우는 게 편하다.",typeA:"N",typeB:"S"},
    {q:"내 친구는 좋아하는 연예인이나 유튜버가 논란이 생겼을 때, 무조건 감싸주기보다 중립적인 입장에서 상황의 잘잘못을 따져본다.",typeA:"T",typeB:"F"},
    {q:"내 친구는 외출하기 전, 입을 옷부터 가방에 넣을 소지품까지 전날 밤에 미리 다 세팅해두고 자는 편이다.",typeA:"J",typeB:"P"}
];

const elementMap = {
    INFP:{name:"Neon 네온 (Ne)",symbol:"Ne",title:"타고난 로맨티스트",details:["이상적인 공상을 많이 해요","사랑을 위해 목숨도 바칠 수 있는 로맨티스트","자신과 타인의 감정을 잘 읽어요","완전히 제 사람이 되기 전엔 속마음을 열지 않아요","신념이 매우 뚜렷하고 마음속에 열정이 있어요"],likes:"편지, 영화, 책, 음악",dislikes:"시간 내 목표 완수하기"},
    INFJ:{name:"Phosphorus 인 (P)",symbol:"P",title:"예민한 예술가",details:["영감과 교감이 뛰어나고 통찰력이 있어요","추상적으로 생각하는걸 좋아하고 비유적 표현을 자주 써요","매사에 신중하고 완벽주의 성향이 있어서 종종 예민해요","행동하기 전 시뮬레이션만 100번 해요","관심받는건 좋은데 나서는건 싫어해요"],likes:"비유적 소통, 동기부여 하기",dislikes:"거짓말, 모순, 근거없는 소문"},
    ENFP:{name:"Helium 헬륨 (He)",symbol:"He",title:"인싸 중에 아싸",details:["인싸 중의 아싸, 아싸 중의 인싸","좋아하는 사람과 싫어하는 사람의 구분이 확실해요","감정이 풍부하고 표정을 숨기지 못해요","위기대처 능력이 뛰어나고 순간 집중력이 좋아요","사람 만나는 걸 좋아하지만 혼자만의 시간이 필요해요"],likes:"충동구매, 분위기 띄우기",dislikes:"단순반복, 거절당하기, 밀당"},
    ENFJ:{name:"Platinum 백금 (Pt)",symbol:"Pt",title:"유머러스한 달변가",details:["타고난 달변가로 말을 재치있게 잘 하고 유머러스해요","남을 행복하게 해주고 모든 사람과 조화롭게 살고 싶어요","오지랖 넓은 편인데 싫은 소리는 잘 못 해요","강한 신념이 있고 육감이 좋은 편이에요","연애할 때는 간이며 쓸개며 다 내어주는 타입이에요"],likes:"다른 사람에게 좋은 영향 주기",dislikes:"홀로 남겨지는 것, 비난"},
    INTP:{name:"Silicium 규소 (Si)",symbol:"Si",title:"게으른 천재",details:["아는 것도 많고 아이디어도 많아서 머릿속이 복잡해요","'게으른 천재' 타입이에요","항상 논리적으로 말하고 주관이 뚜렷한 편이에요","최소한의 노력으로 최대의 이익을 얻는 것을 지향해요","다른 사람에게 관심이 없고 별일 없으면 먼저 연락 안해요"],likes:"공상, 이론, 좋아하는 것에 몰입",dislikes:"규제, 억압, 기념일 챙기기"},
    INTJ:{name:"Titanium 티타늄 (Ti)",symbol:"Ti",title:"냉철한 전략가",details:["아는 것이 많지만 관심분야가 아니면 관심이 없어요","전략적인 사고가 빠르고 냉철한 논리력을 가지고 있어요","복잡한 문제를 만나도 쉽게 재구성해서 솔루션을 내요","비효율은 참을 수 없어요...","똑똑하지만 고민상담, 연애, 정서적인 분야는 어려워요"],likes:"비전, 계획, 지적 재산 채우기",dislikes:"사생활 침해, 정서적 교감"},
    ENTP:{name:"Magnesium 마그네슘 (Mg)",symbol:"Mg",title:"모험심이 강한 도전가",details:["두뇌회전이 빠르고 조직의 문제점을 빠르게 파악, 해결해요","처음 보는 사람에게 말을 잘 걸고 대화를 잘 이끌어 가요","일단 저지르고 나중에 생각하는데 임기응변에 능해요","위험을 감수해서라도 새로운 시도를 하고 모험심이 강해요","왜?라고 물어보는 건 순수하게 궁금하기 때문이에요"],likes:"새로운 것, 토론, 논쟁, 추진",dislikes:"간섭, 끈기있게 한가지 하기"},
    ENTJ:{name:"Ferrum 철 (Fe)",symbol:"Fe",title:"카리스마 리더",details:["강한 지도력이 있고 높은 야망이 있어요","탁월한 논리적 사고를 하고 증거제시와 증명에 뛰어나요","타인의 도움없이 독립적으로 해냈을 때 성취감이 높아요","자존감이 높고 열등감을 느껴본 적이 거의 없어요","감성팔이는 먹히지 않아요"],likes:"끊임없이 배우기, 이기기",dislikes:"비효율적인 일처리, 실수"},
    ISFP:{name:"Kalium 칼륨 (K)",symbol:"K",title:"자유로운 예술가",details:["섬세한 마음과 예술적 감각이 발달했어요","자유롭고 모험적이고 모든 것을 감각으로 느껴봐야 해요","동료애가 높은 편이지만 고독과 외로움을 쉽게 느껴요","타인을 잘 이해하고 분위기에 따라가는 경향이 있어요","생각은 많이 하는데 추진력이 부족하고 종종 만사 귀찮아요"],likes:"소중한 사람들과 시간보내기",dislikes:"딱딱하고 사무적인 상황"},
    ISFJ:{name:"Zincum 아연 (Zn)",symbol:"Zn",title:"헌신적인 마더 테레사",details:["기본적으로 내향적이지만 상황에 따라 외향적인 척 가능","타인에게 친절하지만 한번 눈밖에 난 사람은 신경안써요","참을성이 강하고 온화한 성격이며 성실해서 협조를 잘 해요","좁지만 깊은 인간관계를 유지해요","부탁을 거절하거나 신세지는 게 어려워요"],likes:"누군가 나를 필요로 하는 것",dislikes:"비판, 비난, 무례, 룰 깨기"},
    ESFP:{name:"Fluorum 플루오린 (F)",symbol:"F",title:"의리빼면 시체",details:["의리 빼면 시체! 사교적이고 인맥이 넓어요","쉬는 날은 무조건 밖에 나가서 사람을 만나야 해요","타인에 대해 관대해서 털털하다는 소리를 많이 들어요","주목받는 걸 좋아하는 관종끼가 있어요","내일은 내일의 해가 뜬다고 생각하며 항상 즐겁게 살아요"],likes:"화려한 것, 신나고 재미있는 것",dislikes:"근검절약, 막중한 책임감"},
    ESFJ:{name:"Argentum 은 (Ag)",symbol:"Ag",title:"사회생활 최고봉",details:["인간관계, 우정을 중요시 여기고 관계에서 에너지가 나요","마음 속으로는 '아닌데'해도 말로는 '맞아'하는 편이에요","다른 사람에게 인정받는 걸 좋아해요","옳고 그름을 명확하게 구분하고 전통적 가치관을 선호해요","스트레스 받을 땐 사람들과 만나서 놀아야 풀려요"],likes:"인정, 칭찬, 조언, 명예",dislikes:"외로움, 갈등상황, 예의없는 사람"},
    ISTP:{name:"Scandium 스칸듐 (Sc)",symbol:"Sc",title:"치열한 승부사",details:["승부를 좋아하고 치열한 경쟁심을 가지고 있어요","효율을 중요시해서 노력도 효율적으로 해요! ex. 벼락치기","타인에게 관대하고 모든 사람은 평등하다고 생각해요","손재주가 좋아서 기계를 분해하고 조립하는 걸 잘해요","뭐든 직접 탐험해야 직성이 풀리고 호기심이 많아요"],likes:"스릴있는 익스트림 스포츠",dislikes:"빈말, 아부, 엄격한 규칙"},
    ISTJ:{name:"Oxygenium 산소 (O)",symbol:"O",title:"조별과제 리더",details:["조용해보이지만 소속감이 강하고 대인관계 맺고 끊음 확실","다른 사람 일에 관심 갖는 걸 귀찮아해요","팀 프로젝트 할 때 이야기가 딴 데로 새는 걸 참을 수 없어요","약속을 중요하게 생각해서 꼭 지켜요","책임감이 강해서 맡은 일은 꼭 해내요"],likes:"가이드라인, 절제와 금욕",dislikes:"갑작스러운 변화, 낯선 환경"},
    ESTP:{name:"Carbonium 탄소 (C)",symbol:"C",title:"센스쟁이 정보통",details:["항상 에너지가 넘치고 쾌활한 성격이에요","눈치가 매우 빠르나 남 눈치 안 보고 하고 싶은대로 해요","문제해결력이 매우 뛰어나고 말빨, 센스가 넘쳐요","선입견과 뒤끝이 없어서 쿨하다는 이야기 많이 들어요","노는 것과 술자리에 도가 터서 정보통이 되었어요"],likes:"진행자 체질, 명품, 스릴있는 내기",dislikes:"자유 억압"},
    ESTJ:{name:"Aurum 금 (Au)",symbol:"Au",title:"계획과 약속이 전부",details:["솔직하며 직설적이고 뒤끝이 없어요","일을 추진할 때 게으름이란 없고 한번 시작하면 끝까지 해요","착한데 일 못하는 사람보다 나빠도 일 잘하는 사람 선호해요","예약과 계획이 생활화되어 있고 약속이 없으면 불안해요","가만히 있는게 더 피곤해요"],likes:"경영, 솔직, 정직",dislikes:"감정에 공감하기, 싸워서 지기"}
};

let index = 0;
let scores = {E:10,I:10,S:10,N:10,T:10,F:10,J:10,P:10};

function showQuestion() {
    document.getElementById("progress-count").innerText = `${index+1} / ${questions.length}`;
    document.getElementById("progress-fill").style.width = Math.max(index/questions.length*100, 1.67) + "%";
    const el = document.getElementById("question");
    el.style.animation = "none"; el.offsetHeight;
    el.style.animation = "fadeUp .35s ease both";
    el.innerText = questions[index].q;
}

function answer(weight) {
    const q = questions[index];
    if (weight > 0) scores[q.typeA] += weight;
    else if (weight < 0) scores[q.typeB] += Math.abs(weight);
    if (++index < questions.length) showQuestion(); else showResult();
}

function getRatio(t1,t2) {
    const total = scores[t1]+scores[t2];
    const r1 = Math.round(scores[t1]/total*100);
    return {r1, r2:100-r1};
}

function ptHtml(sym) {
    const els=["H","","","","","","","","","","","","","","","","","He","Li","Be","","","","","","","","","","","B","C","N","O","F","Ne","Na","Mg","","","","","","","","","","","Al","Si","P","S","Cl","Ar","K","Ca","Sc","Ti","V","Cr","Mn","Fe","Co","Ni","Cu","Zn","Ga","Ge","As","Se","Br","Kr","Rb","Sr","Y","Zr","Nb","Mo","Tc","Ru","Rh","Pd","Ag","Cd","In","Sn","Sb","Te","I","Xe","Cs","Ba","La","Hf","Ta","W","Re","Os","Ir","Pt","Au","Hg","Tl","Pb","Bi","Po","At","Rn","Fr","Ra","Ac","Rf","Db","Sg","Bh","Hs","Mt","Ds","Rg","Cn","Nh","Fl","Mc","Lv","Ts","Og"];
    return `<div class="pt-card"><div class="pt-card-title">📍 주기율표에서 내 위치</div><div class="pt-wrapper"><div class="periodic-table">${els.map(s=>s?`<div class="pt-cell${s===sym?' highlight':''}">${s}</div>`:`<div></div>`).join('')}</div></div></div>`;
}

function barHtml(l1,l2,r1,r2) {
    return `<div class="ratio-item"><div class="ratio-meta"><div class="ratio-labels-wrap"><span class="ratio-lbl">${l1}</span><span class="ratio-pct pct-left">${r1}%</span></div><div class="ratio-labels-wrap"><span class="ratio-pct pct-right">${r2}%</span><span class="ratio-lbl">${l2}</span></div></div><div class="bar-track"><div class="bar-l" style="width:${r1}%"></div><div class="bar-r" style="width:${r2}%"></div></div></div>`;
}

function showResult() {
    const mbti = (scores.E>=scores.I?'E':'I')+(scores.S>=scores.N?'S':'N')+(scores.T>=scores.F?'T':'F')+(scores.J>=scores.P?'J':'P');
    const r = elementMap[mbti];
    const ei=getRatio('E','I'),sn=getRatio('S','N'),tf=getRatio('T','F'),jp=getRatio('J','P');
    document.getElementById('quiz-container').innerHTML=`
        <div class="result-box">
            <div class="result-badge">🎉 결과 분석 완료</div>
            <div class="mbti-type">${mbti}</div>
            <div class="element-title">${r.name}</div>
            <div class="element-subtitle">"${r.title}"</div>
            <div class="desc-card">
                <div class="desc-card-title">✦ 성격 특징</div>
                ${r.details.map(d=>`<div class="hashtag">${d}</div>`).join('')}
                <div class="likes-row">
                    <div class="like-chip"><div class="chip-label">😄 좋아하는 것</div><div class="chip-text">${r.likes}</div></div>
                    <div class="dislike-chip"><div class="chip-label">😤 싫어하는 것</div><div class="chip-text">${r.dislikes}</div></div>
                </div>
            </div>
            ${ptHtml(r.symbol)}
            <div class="ratio-section">
                <div class="ratio-section-title">📊 세부 성향 비율</div>
                ${barHtml('외향 E','내향 I',ei.r1,ei.r2)}
                ${barHtml('감각 S','직관 N',sn.r1,sn.r2)}
                ${barHtml('사고 T','감정 F',tf.r1,tf.r2)}
                ${barHtml('판단 J','인식 P',jp.r1,jp.r2)}
            </div>
            <button class="restart-btn" onclick="location.reload()">↺ 다시 테스트하기</button>
        </div>`;
}
</script>
</body>
</html>
        </div>`;
}
</script>
</body>
</html>
</body>
</html>
