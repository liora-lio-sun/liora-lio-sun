<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
<title>N2 / N3 语法卡片 · 228 张</title>
<style>
  :root{--bg1:#eef4ff;--bg2:#f8fbff;--bg3:#eefaf6;--ink:#1f2937;--muted:#64748b;--line:#dbeafe;--line2:#bfdbfe;--blue:#2563eb;--deep:#1e3a8a;--soft:#eff6ff;--cyan:#0891b2;--green:#059669;--amber:#d97706;--sh:0 18px 45px rgba(30,64,175,.13),0 2px 8px rgba(15,23,42,.06)}
  *{box-sizing:border-box}html,body{height:100%}
  body{margin:0;font-family:-apple-system,BlinkMacSystemFont,"Segoe UI","PingFang SC","Hiragino Sans GB","Microsoft YaHei",sans-serif;background:linear-gradient(135deg,var(--bg1),var(--bg2) 50%,var(--bg3));color:var(--ink);padding:20px;-webkit-font-smoothing:antialiased;overscroll-behavior-y:contain;overflow-anchor:none}
  .app{max-width:920px;margin:0 auto}
  header{text-align:center;margin-bottom:16px}header h1{margin:0 0 6px;font-size:26px;letter-spacing:1px}header p{margin:0;color:var(--muted);font-size:14px}

  /* 工具栏 */
  .toolbar{display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:center;background:rgba(255,255,255,.78);border:1px solid var(--line);border-radius:16px;padding:12px;margin-bottom:10px;backdrop-filter:blur(8px)}
  .toolbar select,.toolbar input,.toolbar button{font:inherit;border-radius:10px;border:1px solid #cbd5e1;background:#fff;padding:8px 11px;outline:none;transition:border-color .18s ease,box-shadow .18s ease}
  .toolbar select:focus,.toolbar input:focus{border-color:var(--line2);box-shadow:0 0 0 3px rgba(37,99,235,.12)}
  .toolbar input{min-width:180px}
  .toolbar button{cursor:pointer;background:var(--soft);border-color:var(--line2);color:#1d4ed8;font-weight:600}
  .toolbar button:hover{background:#dbeafe}
  .toolbar button.danger{color:#b91c1c;background:#fef2f2;border-color:#fecaca}
  .toolbar button.danger:hover{background:#fee2e2}
  .toolbar label.cloze{display:flex;align-items:center;gap:6px;font-size:13px;color:#475569;cursor:pointer;background:#fff;border:1px solid #cbd5e1;border-radius:10px;padding:8px 11px;user-select:none;transition:border-color .18s ease,box-shadow .18s ease}
  .toolbar label.cloze:hover{border-color:var(--line2);box-shadow:0 2px 10px rgba(30,64,175,.08)}
  .toolbar label.cloze input{accent-color:var(--blue)}

  /* 操作栏 */
  .actions{display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:center;margin-bottom:12px}
  .actions button{font:inherit;cursor:pointer;border-radius:12px;padding:10px 18px;font-weight:700;background:#fff;color:#1e40af;border:1px solid var(--line2);box-shadow:0 2px 8px rgba(30,64,175,.06)}
  .actions button:hover{background:var(--soft)}
  .actions button.primary{background:linear-gradient(135deg,var(--blue),var(--cyan));color:#fff;border:none;padding:10px 24px}
  .actions button.mb{color:var(--green);border-color:#a7f3d0;background:#ecfdf5}
  .actions button.mb:hover{background:#d1fae5}
  .actions button.ub{color:var(--amber);border-color:#fde68a;background:#fffbeb}
  .actions button.ub:hover{background:#fef3c7}

  /* 按钮通用 */
  .toolbar button,.actions button{
    position:relative;overflow:hidden;
    transition:transform .18s cubic-bezier(.34,1.56,.64,1),box-shadow .22s ease,background .18s ease,color .18s ease,border-color .18s ease;
    will-change:transform;
  }
  .toolbar button:hover{transform:translateY(-2px);box-shadow:0 8px 18px rgba(30,64,175,.14)}
  .toolbar button:active{transform:translateY(0) scale(.95);box-shadow:0 2px 6px rgba(30,64,175,.10)}
  .actions button:hover{transform:translateY(-2px);box-shadow:0 10px 22px rgba(30,64,175,.17)}
  .actions button:active{transform:translateY(0) scale(.95);box-shadow:0 2px 6px rgba(30,64,175,.10)}
  .ripple{position:absolute;border-radius:50%;pointer-events:none;background:currentColor;opacity:.30;transform:scale(0);animation:rippleOut .62s cubic-bezier(.22,1,.36,1) forwards}
  @keyframes rippleOut{to{transform:scale(1);opacity:0}}

  /* 状态行 */
  .status-row{display:flex;align-items:center;gap:12px;max-width:780px;margin:0 auto 10px;font-size:13px;color:#475569}
  .status-row .dot{position:relative;width:8px;height:8px;border-radius:50%;background:var(--green);flex-shrink:0}
  .status-row .dot::after{content:"";position:absolute;inset:0;border-radius:50%;background:var(--green);animation:breathe 2.1s cubic-bezier(.2,.7,.4,1) infinite}
  @keyframes breathe{0%{transform:scale(1);opacity:.55}70%,100%{transform:scale(2.8);opacity:0}}
  .progress-wrap{flex:1;height:8px;border-radius:999px;background:#dbeafe;overflow:hidden}
  .progress-bar{position:relative;height:100%;width:0;background:linear-gradient(90deg,#3b82f6,#06b6d4);border-radius:999px;overflow:hidden;transition:width .55s cubic-bezier(.22,1,.36,1)}
  .progress-bar::after{content:"";position:absolute;inset:0;transform:translateX(-100%);background:linear-gradient(90deg,transparent,rgba(255,255,255,.8),transparent);animation:shine 2.4s cubic-bezier(.45,0,.55,1) infinite}
  @keyframes shine{0%{transform:translateX(-100%)}55%,100%{transform:translateX(100%)}}

  /* 阶段激励条 */
  .stage-row{
    display:flex;align-items:center;gap:10px;max-width:780px;margin:0 auto 12px;
    padding:9px 12px;background:rgba(255,255,255,.78);border:1px solid var(--line);
    border-radius:14px;backdrop-filter:blur(8px);font-size:12.5px;color:#475569;
  }
  .stage-badge{
    flex-shrink:0;font-weight:800;font-size:12px;color:#fff;letter-spacing:.5px;
    background:linear-gradient(135deg,var(--blue),var(--cyan));
    border-radius:999px;padding:5px 11px;
    box-shadow:0 3px 10px rgba(37,99,235,.28);
    transition:background .3s ease,box-shadow .3s ease,color .3s ease;
  }
  .stage-badge.locked{background:#e2e8f0;color:#94a3b8;box-shadow:none}
  .stage-meta{flex:1;min-width:0}
  .stage-name{font-size:12px;color:#64748b;margin-bottom:4px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
  .stage-name b{color:#1d4ed8}
  .stage-bar{height:6px;border-radius:999px;background:#e2e8f0;overflow:hidden}
  .stage-bar-fill{height:100%;width:0;border-radius:999px;background:linear-gradient(90deg,var(--blue),var(--cyan),var(--green));transition:width .55s cubic-bezier(.22,1,.36,1)}
  .stage-count{flex-shrink:0;font-variant-numeric:tabular-nums;font-weight:700;color:#1e40af;font-size:12px}

  /* 卡片舞台 */
  .scene{position:relative;width:100%;max-width:780px;height:540px;margin:0 auto;perspective:1400px}
  .glow{position:absolute;inset:0;border-radius:22px;pointer-events:none;z-index:5;opacity:0}
  .glow.run.good{animation:glowGood .82s cubic-bezier(.22,1,.36,1) forwards}
  .glow.run.bad{animation:glowBad .82s cubic-bezier(.22,1,.36,1) forwards}
  @keyframes glowGood{
    0%{opacity:1;box-shadow:0 0 0 0 rgba(16,185,129,.62),inset 0 0 0 0 rgba(16,185,129,.45)}
    55%{opacity:1;box-shadow:0 0 0 14px rgba(16,185,129,0),inset 0 0 58px 6px rgba(16,185,129,.22)}
    100%{opacity:0;box-shadow:0 0 0 28px rgba(16,185,129,0),inset 0 0 90px 10px rgba(16,185,129,0)}
  }
  @keyframes glowBad{
    0%{opacity:1;box-shadow:0 0 0 0 rgba(217,119,6,.60),inset 0 0 0 0 rgba(217,119,6,.42)}
    55%{opacity:1;box-shadow:0 0 0 14px rgba(217,119,6,0),inset 0 0 58px 6px rgba(217,119,6,.20)}
    100%{opacity:0;box-shadow:0 0 0 28px rgba(217,119,6,0),inset 0 0 90px 10px rgba(217,119,6,0)}
  }
  .tilt{width:100%;height:100%;transform-style:preserve-3d;transform:rotateX(0deg) rotateY(0deg);transition:transform .8s cubic-bezier(.34,1.45,.64,1);will-change:transform}

  .inner{position:relative;width:100%;height:100%;transition:transform .68s cubic-bezier(.2,.85,.25,1.06);transform-style:preserve-3d;cursor:pointer}
  .inner.flipped{transform:rotateY(180deg)}
  .face{position:absolute;inset:0;backface-visibility:hidden;-webkit-backface-visibility:hidden;border-radius:22px;padding:28px;background:#fff;box-shadow:var(--sh);border:1px solid rgba(191,219,254,.9);overflow-y:auto}
  .front{display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;background:radial-gradient(circle at top left,rgba(59,130,246,.10),transparent 38%),radial-gradient(circle at bottom right,rgba(16,185,129,.10),transparent 38%),#fff}
  .back{transform:rotateY(180deg);text-align:left}
  .g{font-size:clamp(28px,5vw,46px);line-height:1.35;font-weight:800;color:var(--deep);margin-bottom:14px;word-break:break-word}
  .q{font-size:17px;color:#475569;margin-bottom:22px}.hint{font-size:13px;color:#94a3b8;margin-top:14px}
  .tags{display:flex;flex-wrap:wrap;gap:7px;justify-content:center;margin-top:16px}
  .tag{font-size:12px;color:#0369a1;background:#e0f2fe;border:1px solid #bae6fd;border-radius:999px;padding:4px 9px}
  .tag.m{background:#d1fae5;border-color:#a7f3d0;color:#047857}
  .bt{font-size:24px;font-weight:800;color:var(--deep);margin:0 0 16px;padding-bottom:12px;border-bottom:1px dashed #cbd5e1}
  .s{margin-bottom:14px}.sl{display:inline-block;font-size:12px;font-weight:700;color:#1d4ed8;background:var(--soft);border-radius:6px;padding:3px 7px;margin-bottom:5px}
  .sc{font-size:15px;line-height:1.75;color:#334155}
  .ej{font-size:16px;font-weight:600;color:#0f172a;line-height:1.8;margin-bottom:4px}.ec{color:var(--muted);font-size:14px}
  .mn{background:#fefce8;border:1px solid #fde68a;color:#854d0e;border-radius:10px;padding:9px 12px;font-weight:600}
  .blank{display:inline-block;min-width:3.2em;border-bottom:2px solid #3b82f6;color:transparent;cursor:pointer;user-select:none;transition:color .2s,border-color .2s;text-align:center;padding:0 2px}
  .blank.revealed{color:#1e3a8a;border-bottom-color:#10b981;background:#f0fdf4;border-radius:4px;animation:blankPop .45s cubic-bezier(.34,1.56,.64,1)}
  @keyframes blankPop{0%{transform:scale(1)}40%{transform:scale(1.22)}70%{transform:scale(.96)}100%{transform:scale(1)}}
  .blank-hint{font-size:12px;color:#94a3b8;margin-top:4px}
  .kt{text-align:center;color:#94a3b8;font-size:12px;margin-top:14px}
  .kt kbd{display:inline-block;font-family:ui-monospace,Menlo,monospace;font-size:11px;padding:1px 6px;border-radius:5px;background:#fff;border:1px solid #cbd5e1;color:#475569}
  .empty{display:flex;align-items:center;justify-content:center;height:100%;color:var(--muted);font-size:16px;text-align:center;padding:30px}
  .toast{position:fixed;left:50%;bottom:26px;transform:translateX(-50%) translateY(20px);background:#0f172a;color:#fff;font-size:14px;padding:10px 16px;border-radius:10px;opacity:0;pointer-events:none;transition:all .25s;z-index:999}.toast.show{opacity:.95;transform:translateX(-50%) translateY(0)}

  /* 背面答案逐条浮现 */
  @keyframes riseIn{from{opacity:0;transform:translateY(9px)}to{opacity:1;transform:translateY(0)}}
  .inner.flipped .back .reveal{animation:riseIn .46s cubic-bezier(.22,1,.36,1) both;animation-delay:calc(.14s + var(--i,0) * .055s)}

  /* 彩纸 */
  .confetti{position:fixed;width:8px;height:12px;border-radius:2px;pointer-events:none;z-index:1200;will-change:transform,opacity}

  /* 顶部胶囊 */
  .capsule{
    position:fixed;left:50%;top:0;z-index:1300;pointer-events:none;
    transform:translateX(-50%) translateY(-130%);
    background:linear-gradient(135deg,#1e3a8a,#2563eb 55%,#0891b2);
    color:#fff;font-size:13px;font-weight:700;letter-spacing:.3px;
    padding:10px 18px;border-radius:0 0 16px 16px;
    box-shadow:0 12px 30px rgba(37,99,235,.35);
    transition:transform .45s cubic-bezier(.22,1,.36,1);
    max-width:calc(100vw - 24px);white-space:nowrap;
  }
  .capsule.show{transform:translateX(-50%) translateY(0)}

  /* ===== 动态烟花画布 ===== */
  .fw-canvas{
    position:fixed;inset:0;
    width:100%;height:100%;
    pointer-events:none;
    z-index:1400;
  }

  /* ===== 里程碑弹窗 ===== */
  .milestone-pop{
    position:fixed;inset:0;z-index:1450;pointer-events:none;
    display:flex;align-items:center;justify-content:center;
    opacity:0;transition:opacity .3s ease;
  }
  .milestone-pop.show{opacity:1}
  .mp-card{
    width:min(340px,84vw);
    background:rgba(255,255,255,.96);
    border:1px solid rgba(191,219,254,.9);
    border-radius:22px;
    box-shadow:0 30px 70px rgba(30,64,175,.28),inset 0 0 0 1px rgba(255,255,255,.6);
    padding:26px 22px 22px;text-align:center;
    transform:scale(.88) translateY(14px);
    transition:transform .45s cubic-bezier(.34,1.56,.64,1);
  }
  .milestone-pop.show .mp-card{transform:scale(1) translateY(0)}
  .mp-icon{font-size:40px;line-height:1;margin-bottom:6px;filter:drop-shadow(0 6px 14px rgba(37,99,235,.3))}
  .mp-tier{font-size:11px;font-weight:700;letter-spacing:2px;color:#0891b2;margin-bottom:4px}
  .mp-title{font-size:24px;font-weight:900;color:var(--deep);letter-spacing:2px;margin-bottom:10px}
  .mp-msg{font-size:13.5px;color:#475569;line-height:1.7;margin-bottom:16px}
  .mp-bar{height:8px;border-radius:999px;background:#e2e8f0;overflow:hidden;margin-bottom:8px}
  .mp-bar-fill{height:100%;width:0;border-radius:999px;background:linear-gradient(90deg,var(--blue),var(--cyan),var(--green));transition:width .7s cubic-bezier(.22,1,.36,1) .15s}
  .mp-count{font-size:12px;color:#64748b;font-variant-numeric:tabular-nums}

  /* ============ 手机端 ============ */
  @media (max-width: 700px){
    body{padding:10px;overflow-x:hidden}
    header{margin-bottom:10px}
    header h1{font-size:19px;letter-spacing:0}
    header p{font-size:11.5px;line-height:1.5}

    .toolbar{
      display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;
      padding:9px;border-radius:13px;margin-bottom:8px;
    }
    .toolbar select,.toolbar input{grid-column:1 / -1;min-width:0;width:100%;font-size:14px;padding:9px 10px}
    .toolbar button,.toolbar label.cloze{font-size:12.5px;padding:8px 4px;justify-content:center;text-align:center;white-space:nowrap}

    .actions{
      display:grid;grid-template-columns:1fr 1.4fr 1fr;gap:8px;
      margin-bottom:10px;
    }
    .actions button{padding:11px 4px;font-size:13px;border-radius:11px;font-weight:700;box-shadow:0 2px 6px rgba(30,64,175,.05)}
    .actions button.primary{font-size:14px;padding:11px 4px}
    .actions .nav-btn{display:none}
    #unknownBtn{order:1}
    #flipBtn{order:2}
    #masteredBtn{order:3}
    #prevBtn,#nextBtn{display:none}

    .status-row{font-size:11.5px;gap:8px;margin-bottom:8px}
    .status-row .dot{display:none}

    .stage-row{font-size:11.5px;gap:8px;padding:8px 10px;margin-bottom:8px;border-radius:12px}
    .stage-badge{font-size:11px;padding:4px 9px}
    .stage-name{font-size:11px}
    .stage-count{font-size:11px}
    .stage-bar{height:5px}

    .scene{height:auto;max-width:none;perspective:none;margin-bottom:0;will-change:auto}
    .glow{border-radius:16px}
    .tilt{height:auto;transform:none;transition:none;transform-style:flat;will-change:auto}

    .inner{
      position:relative;display:block;width:100%;height:auto;
      min-height:260px;
      transform-style:flat;
      cursor:pointer;-webkit-tap-highlight-color:transparent;touch-action:pan-y;
      transform:translate3d(0,0,0);
      opacity:1;
      transition:transform .26s cubic-bezier(.22,1,.36,1),opacity .26s ease;
    }
    .inner.flipped{transform:translate3d(0,0,0)}

    .face{
      position:relative;inset:auto;
      transform:none;
      border-radius:16px;padding:18px 16px;
      max-height:none;overflow:visible;
      box-shadow:0 8px 24px rgba(30,64,175,.10),0 1px 4px rgba(15,23,42,.05);
      backface-visibility:visible;-webkit-backface-visibility:visible;
    }
    .front{display:flex;min-height:200px;justify-content:center}
    .back{display:none;transform:none}
    .inner.flipped .front{display:none}
    .inner.flipped .back{display:block}

    .g{font-size:26px;margin-bottom:10px}
    .q{font-size:14px;margin-bottom:14px}
    .hint{font-size:12px;margin-top:10px}
    .bt{font-size:19px;margin-bottom:12px;padding-bottom:9px}
    .sl{font-size:11px}
    .sc{font-size:14px;line-height:1.7}
    .ej{font-size:15px;line-height:1.85}
    .ec{font-size:13px}
    .mn{font-size:14px;padding:8px 10px}
    .s{margin-bottom:12px}
    .tags{gap:6px;margin-top:12px}
    .tag{font-size:11px;padding:3px 8px}
    .blank{min-width:2.6em}

    .inner.flipped .back .reveal{animation:none}

    .kt{display:none}
    .toast{bottom:26px;font-size:13px}

    .mp-card{padding:22px 18px 18px;border-radius:18px;width:min(300px,86vw)}
    .mp-icon{font-size:34px}
    .mp-title{font-size:20px;letter-spacing:1.5px}
    .mp-msg{font-size:12.5px;margin-bottom:14px}
    .mp-tier{font-size:10px}
    .capsule{font-size:12px;padding:8px 14px}
  }
  @media (max-width: 380px){
    .actions button{font-size:12px;padding:10px 2px}
    .actions button.primary{font-size:13px}
    .g{font-size:23px}
    .stage-name{display:none}
  }

  @media (prefers-reduced-motion: reduce){
    *,*::before,*::after{
      animation-duration:.001ms !important;
      animation-delay:0ms !important;
      animation-iteration-count:1 !important;
      transition-duration:.001ms !important;
      scroll-behavior:auto !important;
    }
  }
</style>
</head>
<body>
<div class="app">
  <header>
    <h1>N2 / N3 语法卡片</h1>
    <p>共 228 张 · 例句挖空 · 含 N3 敬语体系</p>
  </header>

  <div class="toolbar">
    <select id="tagFilter">
      <option value="全部">全部标签</option>
      <optgroup label="级别">
        <option value="N2高频">N2高频</option>
        <option value="N2复合助词">N2复合助词</option>
        <option value="N2剩余">N2剩余</option>
        <option value="N3高频">N3高频</option>
        <option value="N3核心">N3核心</option>
        <option value="N3扩充">N3扩充</option>
        <option value="N3助词">N3助词</option>
        <option value="N3敬语">N3敬语</option>
      </optgroup>
      <optgroup label="功能">
        <option value="逆接">逆接</option><option value="时间">时间</option><option value="程度">程度</option>
        <option value="依据">依据</option><option value="原因">原因</option><option value="意志">意志</option>
        <option value="对比">对比</option><option value="推量">推量</option><option value="变化">变化</option>
        <option value="条件">条件</option><option value="限定">限定</option><option value="感情">感情</option>
        <option value="基础">基础</option><option value="倾向">倾向</option><option value="难易">难易</option>
      </optgroup>
      <optgroup label="助词 / 敬语">
        <option value="复合助词">复合助词</option>
        <option value="格助词辨析">格助词辨析</option>
        <option value="副助词">副助词</option>
        <option value="易混辨析">易混辨析</option>
        <option value="固定搭配">固定搭配</option>
        <option value="尊敬语">尊敬语</option>
        <option value="谦让语">谦让语</option>
        <option value="郑重语">郑重语</option>
        <option value="敬语句型">敬语句型</option>
        <option value="敬语特殊动词">敬语特殊动词</option>
      </optgroup>
    </select>
    <input id="searchInput" type="search" placeholder="搜索语法 / 意思 / 例句" />
    <label class="cloze"><input type="checkbox" id="clozeToggle" checked /> 挖空</label>
    <button id="shuffleBtn">随机</button>
    <button id="resetBtn" class="danger">重置</button>
  </div>

  <div class="actions">
    <button id="prevBtn" class="nav-btn">← 上一张</button>
    <button id="flipBtn" class="primary">翻转 / 显示答案</button>
    <button id="nextBtn" class="nav-btn">下一张 →</button>
    <button id="unknownBtn" class="ub">没掌握</button>
    <button id="masteredBtn" class="mb">已掌握</button>
  </div>

  <div class="status-row">
    <span class="dot"></span>
    <span id="countLabel">共 228 张</span>
    <div class="progress-wrap"><div class="progress-bar" id="progressBar"></div></div>
    <span id="indexLabel">1 / 228</span>
  </div>

  <div class="stage-row">
    <span class="stage-badge locked" id="stageBadge">待解锁</span>
    <div class="stage-meta">
      <div class="stage-name" id="stageName">距离 <b>「初露锋芒」</b> 还差 10 张</div>
      <div class="stage-bar"><div class="stage-bar-fill" id="stageBarFill"></div></div>
    </div>
    <span class="stage-count" id="stageCount">0 / 10</span>
  </div>

  <div class="scene" id="sceneEl">
    <div class="glow" id="glowEl"></div>
    <div class="tilt" id="tiltEl">
      <div class="inner" id="cardInner">
        <div class="face front" id="cardFront"></div>
        <div class="face back" id="cardBack"></div>
      </div>
    </div>
  </div>

  <div class="kt"><kbd>←</kbd><kbd>→</kbd> 切换 · <kbd>空格</kbd> 翻转 · <kbd>M</kbd> 掌握 · <kbd>U</kbd> 未掌握</div>
</div>

<div class="toast" id="toast"></div>
<div class="capsule" id="capsule"></div>
<canvas class="fw-canvas" id="fwCanvas"></canvas>

<script id="cardData" type="text/plain">
n2_01|～うちに／～ないうちに|趁着……；在……之前|V辞书形／Vている／Vない形＋うちに；Nの＋うちに|忘れないうちに、メモしておこう。|趁着还没忘，先记下来吧。|状态变化前完成动作；N3起源N2复现|考过8次以上|趁还没变，赶紧做|N2高频,时间,核心
n2_02|～くらい／～ぐらい|到……程度；大约……|普通形＋くらい／ぐらい；N＋くらい／ぐらい|泣きたいくらい、悔しかった。|后悔到想哭的程度。|常与～てしまう呼应表极端程度|考过7次以上|程度到A|N2高频,程度,核心
n2_03|～によって／～によっては|由于……；根据……；通过……|N＋によって／によっては／による|国によって、習慣が大きく違う。|根据国家不同，习惯差异很大。|原因/手段/根据/差异；によっては表根据情况|考过7次|因A而异／靠A实现|N2高频,依据,原因,核心
n2_04|～ようにする／～ようにしている|尽量做到……；努力保持……|V辞书形／Vない形＋ようにする／ようにしている|毎日、少しでも日本語に触れるようにしている。|每天尽量让自己接触一点日语。|ようにする＝努力做到；ようになる＝能力/状态变化|N2高频|努力养成A|N2高频,意志,核心
n2_05|～ものの|虽然……但是……|Nである／Naな／A普通形／V普通形＋ものの|申し込んだものの、まだ返事がない。|虽然报名了，但还没回音。|承认前项事实，后项多与预想不符；书面转折|N2高频|先认A，再转B|N2高频,逆接,核心
n2_06|～ながらも|虽然……但是……|Vます形词干／N／Na词干／A词干＋ながらも|小さいながらも、よく働く会社だ。|虽然规模小，但是一家很能干的公司。|书面语，前后项对比；近义けれども但更正式|N2高频|虽小也A|N2高频,逆接,核心
n2_07|～どころか|岂止……；非但不……反而……|N／Naな／A普通形／V普通形＋どころか|漢字どころか、ひらがなも読めない。|别说汉字了，连平假名都不会读。|完全否定前项，后项更极端；反向递进|高频|别说A，连B都|N2高频,逆接,核心
n2_08|～に対して|与……相对；对于……|N＋に対して|兄は活発なのに対して、弟はおとなしい。|哥哥活泼，弟弟相反很文静。|表对比或动作/态度指向对象；与について不同|N2高频|A如此，B却那样|N2高频,对比,核心
n2_09|～一方で|一方面……另一方面……|V／A／Naな／Nの＋一方で|便利な一方で、費用がかかる。|方便的一面是，成本也高。|同一事物两面性；与に対して对比不同主体时区分|N2高频|一面A，另一面B|N2高频,对比,核心
n2_10|～に反して|与……相反|N＋に反して|予想に反して、試験は簡単だった。|与预想相反，考试很简单。|多接予想／期待／意志等|N2高频|违背A|N2高频,对比,核心
n2_11|～とはいえ|虽说……|N／Na（だ）／A普通形／V普通形＋とはいえ|春とはいえ、朝はまだ寒い。|虽说是春天，早上还很冷。|承认前项，后项提出限制/例外|N2高频|虽说A，仍B|N2高频,逆接,核心
n2_12|～に違いない|一定……；肯定……|普通形＋に違いない|電気がついているから、誰かがいるに違いない。|灯开着，肯定有人。|基于客观线索的强推断；比はずだ确信度更高|高频|一定A|N2高频,推量,核心
n2_13|～はずがない|不可能……；不会……|普通形＋はずがない|あの人が嘘をつくはずがない。|那个人不可能撒谎。|强烈否定可能性；与わけがない近义|N2高频|绝不可能A|N2高频,推量,核心
n2_14|～わけではない|并不是……|普通形＋わけではない|嫌いなわけではないが、あまり食べない。|并不是讨厌，只是不太吃。|部分否定，不是全面否定|N2高频|不是A（但也不一定B）|N2高频,推量,核心
n2_15|～わけだ|难怪……；也就是说……|普通形＋わけだ|十年住んでいたのか。日本語が上手なわけだ。|住了十年啊，难怪日语好。|基于事实得出理所当然的结论|N2高频|难怪A|N2高频,推量,核心
n2_16|～おそれがある|有……的危险；恐怕会……|Nの／V辞书形＋おそれがある|台風が上陸するおそれがある。|台风有登陆的危险。|多接负面后果；书面/新闻语体|N2高频|恐怕会A（坏事）|N2高频,推量,核心
n2_17|～次第|一……就马上……|Vます形词干＋次第|結果が分かり次第、連絡します。|一知道结果就联系你。|接动词表立即；接名词表取决于|N2高频|A一完成，马上B|N2高频,时间,核心
n2_18|～に伴って|随着……；伴随……|N／V辞书形＋に伴って|人口の増加に伴って、住宅問題が深刻になった。|随着人口增加，住房问题变严重了。|两件事同时变化；近义とともに|N2高频|A变，B也跟着变|N2高频,变化,核心
n2_19|～に応じて|根据……；响应……|N＋に応じて|経験に応じて給料を決める。|根据经验决定工资。|根据前项不同灵活对应；比によって更强调适应性|N2高频|根据A调整B|N2高频,依据,核心
n2_20|～に基づいて|基于……；根据……|N＋に基づいて|調査に基づいて報告書を書いた。|基于调查写了报告。|以某依据为基础做某事；书面语|N2高频|以A为基础|N2高频,依据,核心
n2_21|～からには|既然……就……|普通形＋からには|やると決めたからには、最後までやり抜く。|既然决定做，就坚持到底。|前项既定事实，后项表决心/义务/推断|高频|既然A，就一定B|N2高频,条件,核心
n2_22|～上は|既然……就……|V辞书形／Vた形＋上は|引き受けた上は、責任をもってやる。|既然接下了，就负责任地做。|比からには更书面、更正式|N2高频|既然已A，就B|N2高频,条件,核心
n2_23|～以上は|既然……就……|普通形＋以上は|学生である以上は、勉強を優先すべきだ。|既然是学生，就该优先学习。|与からには近义，书面/口语均可用|N2高频|既然A，理应B|N2高频,条件,核心
n2_24|～たところで|即使……也（没用）|Vた形＋ところで|今から急いだところで、間に合わない。|现在再急也来不及了。|后项多为否定/无意义结果|N2高频|就算A，也白搭|N2高频,逆接,核心
n2_25|～に限って|偏偏……；唯独……|N＋に限って|急いでいるときに限って、バスが来ない。|偏偏着急的时候公交不来。|表偏偏在某种情况下或只有……例外|高频|偏偏A|N2高频,限定,核心
n2_26|～ない限り|除非……否则……|Vない形＋限り|許可がない限り、入ってはいけない。|除非有许可，否则不能进。|前项是后项成立的唯一条件|N2高频|除非A，否则B|N2高频,条件,限定,核心
n2_27|～だけに|正因为……|普通形＋だけに|期待していただけに、失望も大きかった。|正因为期待过，失望也更大。|前项原因自然导致后项结果，常含果然/格外|N2高频|正因为A，才B|N2高频,原因,核心
n2_28|～あまり|因为过度……而……|Nの／Vた形＋あまり|嬉しさのあまり、涙が出た。|因为太高兴，眼泪都出来了。|前项为过度感情/状态，后项为自然结果|N2高频|太A以至于B|N2高频,原因,核心
n2_29|～ざるを得ない|不得不……|Vない形（去ない）＋ざるを得ない；する→せざるを得ない|上司の命令なので、従わざるを得ない。|因为是上司命令，不得不服从。|书面语，表没有其他选择|高频|不得不A|N2高频,意志,核心
n2_30|～ことなく|不……就……|V辞书形＋ことなく|彼は一度も休むことなく、働き続けた。|他一次也没休息，一直工作。|书面语，相当于～ないで|N2高频|没有A就B|N2高频,时间,核心
n2_31|～つつある|正在……|Vます形词干＋つつある|少子化が進みつつある。|少子化正在加剧。|表某变化正在进行中，书面/新闻语体|N2高频|正在A的过程中|N2高频,变化,核心
n2_32|～かけだ／～かけの|做到一半……|Vます形词干＋かけだ／かけの／かけた|食べかけのケーキがテーブルに置いてある。|桌上放着吃了一半的蛋糕。|表动作开始后未完成的状态|N2高频|A到一半|N2高频,时间,核心
n2_33|～最中に|正在……的时候|Nの／Vている＋最中に|会議の最中に、電話が鳴った。|正在开会时电话响了。|强调动作进行的高峰期，常带打扰意味|N2高频|正A到一半时|N2高频,时间,核心
n2_34|～ずにはいられない|不由得……；忍不住……|Vない形（去ない）＋ずにはいられない；する→せずにはいられない|その映画を見ると、泣かずにはいられない。|看那部电影就忍不住哭。|表感情/冲动无法抑制|高频|忍不住A|N2高频,感情,核心
n2_35|～てたまらない|……得不得了|Aて形／Naで＋たまらない|暑くてたまらない。|热得受不了。|表强烈感觉/感情，多用于生理或心理|N2高频|A得受不了|N2高频,感情,核心
n2_36|～てしょうがない|……得没办法|Aて形／Naで＋しょうがない|眠くてしょうがない。|困得不行。|与てたまらない近义，口语感更强|N2高频|A得没辙|N2高频,感情,核心
n2_37|～てならない|不由得……；……得不得了|Aて形／Naで／Vて＋ならない|合格したことが嬉しくてならない。|考上这件事让我高兴得不得了。|多用于自然涌现的感情/感觉，书面感较强|N2高频|不由得A|N2高频,感情,核心
n2_38|～に決まっている|一定……；肯定……|普通形＋に決まっている|そんな話は嘘に決まっている。|那种话肯定是假的。|口语中表强烈断定|N2高频|肯定是A|N2高频,推量,核心
n2_39|～っこない|不可能……|Vます形词干＋っこない|一日で全部覚えられるっこない。|一天不可能全记住。|口语，强烈否定可能性|N2高频|绝对不可能A|N2高频,推量,核心
n2_40|～ものだから|因为……|普通形＋ものだから／もんだから|道が混んでいたものだから、遅れてしまった。|因为路上堵，所以迟到了。|口语中表原因，常带辩解/解释语气|N2高频|因为A嘛|N2高频,原因,核心
n2_41|～おかげで|多亏……|Nの／Naな／A普通形／V普通形＋おかげで|先生のおかげで、合格できた。|多亏老师，我考上了。|后项多为好结果；与せいで相反|N2高频|多亏A，好结果|N2高频,原因,核心
n2_42|～せいで|都怪……|Nの／Naな／A普通形／V普通形＋せいで|寝不足のせいで、集中できない。|因为睡眠不足，无法集中。|后项多为坏结果；与おかげで形成好坏对比|N2高频|都怪A，坏结果|N2高频,原因,核心
n2_43|～かわりに|代替……；作为交换……|Nの／V辞书形＋かわりに|部長のかわりに、会議に出た。|代替部长出席了会议。|表代替或交换条件；也可表虽然……但……|N2高频|用A换B／替A做B|N2高频,对比,核心
n2_44|～くせに|明明……却……|Nの／Naな／A普通形／V普通形＋くせに|知っているくせに、教えてくれない。|明明知道却不告诉我。|带责备/不满语气，主语通常同一人|N2高频|明明A却B（不满）|N2高频,逆接,核心
n2_45|～ばかりか|不仅……而且……|普通形＋ばかりか|彼は英語ばかりか、フランス語も話せる。|他不仅会英语，还会法语。|后项程度更高，常与も／まで呼应|N2高频|不只A，连B都|N2高频,限定,核心
n2_46|～はもちろん|……当然……|N＋はもちろん|彼は英語はもちろん、中国語も話せる。|他英语当然不用说，还会中文。|前项自不必说，后项更进一步|N2高频|A不用说，B也是|N2高频,限定,核心
n2_47|～を問わず|不论……|N＋を問わず|年齢を問わず、誰でも参加できる。|不论年龄，谁都能参加。|后项不受前项限制；书面语|N2高频|不论A都B|N2高频,限定,核心
n2_48|～にかかわらず|不论……；不管……|N／V辞书形＋にかかわらず|天候にかかわらず、試合は行われる。|不管天气如何，比赛都举行。|与を問わず近义，更强调不受影响|N2高频|不管A，都B|N2高频,限定,核心
n2_49|～について|关于……（锁定单一话题）|N＋について（＋のN）|日本の歴史について調べる。|调查日本历史本身。|后项常接話す／調べる／考える／説明する；聚焦话题核心，不扩展到周边|N2复合助词核心|围绕话题A本身→について|N2复合助词,复合助词,依据
n2_50|～に関して|关于……（涵盖周边相关，书面）|N＋に関して（＋のN）|この事件に関して知っていること。|与此事件有关的一切所知。|比について范围更大，涵盖主题及周边条件/影响/延伸；商业书信、新闻、规章高频|N2复合助词|涉及A周边一切→に関して|N2复合助词,复合助词,书面
n2_51|～に対して|①对……（态度/动作指向对象）②与……相对（对比）|N＋に対して；普通形＋の＋に対して（对比）|お客様に対して丁寧な言葉を使う。／兄は活発なのに対して、弟は静かだ。|对客人使用礼貌用语。／哥哥活泼，弟弟相反安静。|①后项为动词/态度；②前后对比。与にとって的评价用法严格区分|N2复合助词核心|对谁做/什么态度→に対して|N2复合助词,复合助词,对比
n2_52|～にとって|对……来说（站在某人立场评价）|人/组织N＋にとって＋评价性谓语|私にとって家族が一番大切だ。|对我来说家人最重要。|后项必须是评价（大切だ／難しい／必要だ），不能是动作|N2复合助词核心|站谁的角度评价→にとって|N2复合助词,复合助词,依据
n2_53|～によって|①原因 ②手段 ③被动主体 ④因人而异|N＋によって／により；N＋による＋N|台風によって橋が壊れた。／人によって考え方が違う。|因为台风桥断了。／想法因人而异。|用法最广。核心四用法：原因、手段、被动施事者、个别差异|N2复合助词最高频|原因/手段/被动/差异→によって|N2复合助词,复合助词,依据
n2_54|～をめぐって|围绕……（多方争论/对立/讨论）|N＋をめぐって／をめぐる|遺産をめぐって親族が争っている。|亲属围绕遗产起争执。|后项常接議論する／争う／対立する；强调多方围绕争议焦点，与について的单向话题不同|N2复合助词|多方围绕焦点争→をめぐって|N2复合助词,复合助词,对比
n2_55|～にわたって|历经……；横跨……（时间/空间/次数跨度大）|N＋にわたって／にわたる|10年にわたって研究を続けた。|历经十年持续研究。|强调范围/规模之大，有从A到B整体跨度的印象|N2复合助词|跨度很大→にわたって|N2复合助词,复合助词,时间
n2_56|～において|在……（场所/时间/领域），书面语|N＋において|日本において、この習慣は一般的だ。|在日本，这个习惯很普遍。|で的书面/正式版，可表场所、时间、领域；阅读中常见，口语不用|N2复合助词|で的书面高级版→において|N2复合助词,复合助词,书面
n2_57|～にかけて（は）|在……方面（能力/领域）|N＋にかけて（は）|彼は数学にかけては天才だ。|在数学方面他是天才。|表在某领域内，后项多接评价；与について不同，不表关于|N2复合助词|在哪方面厉害→にかけて|N2复合助词,复合助词,对比
n2_58|～を通して／～を通じて|通过……（媒介/手段）；整个……期间|N＋を通して／を通じて|インターネットを通して情報を得る。／一年を通じて暖かい。|通过网络获取信息。／全年温暖。|既可表媒介手段，也可表整个时间/空间范围；与によって（手段）区分|N2复合助词|通过媒介/整个期间→を通して/を通じて|N2复合助词,复合助词,依据
n2_59|～を中心に（して）|以……为中心|N＋を中心に（して）／を中心として|10代20代の若者を中心に客が集まっていた。|以十几二十岁的年轻人为中心，聚集了客人。|固定搭配，选项常混入に／で／と，唯一正解是を。必须整块记忆|N2复合助词固定搭配|以A为中心固定用を|N2复合助词,复合助词,固定搭配
n2_60|～に基づいて|基于……；根据……|N＋に基づいて／に基づく|調査に基づいて報告書を書いた。|基于调查写了报告。|以某依据为基础做某事，书面语；更强调“以……为根基”|N2复合助词|以A为基础→に基づいて|N2复合助词,复合助词,依据
n2_61|～に応じて|根据……；响应……|N＋に応じて|経験に応じて給料を決める。|根据经验决定工资。|根据前项不同而灵活对应；更强调“适应性/响应”|N2复合助词|根据A灵活调整B→に応じて|N2复合助词,复合助词,依据
n2_62|～に先立って|在……之前（正式准备）|N＋に先立って|会議に先立って、資料を配った。|开会前发了资料。|表正式/重要事前准备，书面语；比前に更正式|N2复合助词|正式场合“在A之前”→に先立って|N2复合助词,复合助词,时间
n2_63|～を契機に|以……为契机|N＋を契機に／を契機として|その事件を契機に、法律が変わった。|以那起事件为契机，法律变了。|表变化开始的触发点，书面语；与をきっかけに近义但更正式|N2复合助词|以A为转折点→を契機に|N2复合助词,复合助词,变化
n2_64|～に加えて|加上……；再加上……|N＋に加えて|大雨に加えて、風も強くなってきた。|除了大雨，风也变强了。|表追加/累加，后项在前项基础上进一步|N2复合助词|A之上再加B→に加えて|N2复合助词,复合助词,累加
n2_65|～をはじめ|以……为首；……以及|N＋をはじめ|日本をはじめ、アジア各国から参加者が集まった。|以日本为首，亚洲各国都有人参加。|举出代表性例子，暗示同类还有很多；强调“代表”而非“核心”|N2复合助词|举一个代表→をはじめ|N2复合助词,复合助词,代表
n2_66|～に比べて|与……相比|N＋に比べて|去年に比べて、今年の夏は涼しい。|与去年相比，今年夏天凉快。|以前项为比较基准，说明后项程度差异|N2复合助词|拿A当基准比→に比べて|N2复合助词,复合助词,对比
n2_67|～について vs ～に関して|话题锁定 vs 周边涵盖|について＝单一话题；に関して＝周边一切（书面）|日本の歴史について調べる。／この事件に関して知っていること。|调查日本历史本身。／与此事件有关的一切所知。|について把思考/言语直接附着在话题核心；に関して扩展到周边条件/影响/延伸信息，正式书面|N2复合助词易混|话题本身→について；周边一切→に関して|N2复合助词,复合助词,易混辨析
n2_68|～に対して vs ～にとって|动作/态度对象 vs 评价立场|に対して＋动词/态度；にとって＋评价词|先生に対して失礼なことを言った。／私にとって家族が大切だ。|对老师说了失礼的话。／对我来说家人很重要。|に対して后项是动作或态度；にとって后项是评价，不能是动作|N2复合助词易混|对谁做→に対して；对谁来说怎样→にとって|N2复合助词,复合助词,易混辨析
n2_69|～からといって|不能仅因为……就……|普通形＋からといって|安いからといって、品質が悪いとは限らない。|不能因为便宜就说质量差。|后项必须是否定/限制（とは限らない／わけではない），不能直接接肯定结论；完形高频陷阱|N2剩余核心|仅因为A就B？后项必须否定|N2剩余,原因,逆接
n2_70|～上で|在……过程中；为了……|Nの／V辞书形＋上で|契約する上で、注意すべき点がある。|签约时需要注意的点。|表“在做A的过程中/为了A”，后项多为必要/注意/重要事项|N2剩余|做A时要注意B|N2剩余,依据,时间
n2_71|～かねない|有可能……（坏结果）|Vます形词干＋かねない|そんなに働いたら、体を壊しかねない。|那样工作的话，可能会搞坏身体。|只能接负面结果；与おそれがある近义，但更口语、更直接|N2剩余,推量,高频
n2_72|～に限らず|不限于……|N＋に限らず|学生に限らず、社会人も利用できる。|不限于学生，社会人也能用。|前项只是举例，后项扩展到其他同类；与をはじめ（代表例）不同|N2剩余,限定,高频
n2_73|～たところ|做了……结果发现……|Vた形＋ところ|電話したところ、ちょうど家にいた。|打电话过去，正好在家。|表“做了A之后，得到了B（新发现/结果）”，后项多为过去时|N2剩余,时间
n2_74|～かと思うと|刚一……就……|Vた形＋かと思うと|泣いたかと思うと、もう笑っている。|刚哭完就又笑了。|表急促变化/交替，前后项多为相反动作|N2剩余,时间
n2_75|～あげく|结果……（漫长过程后，多负面）|Nの／Vた形＋あげく（に）|さんざん迷ったあげく、買わないことにした。|犹豫半天，结果决定不买了。|前项是长时间纠结/努力，后项多为消极结果|N2剩余,时间,原因
n2_76|～末に|经过……最终……|Nの／Vた形＋末に|考えた末に、留学を決めた。|想了很久，最终决定留学。|与あげく近义，但末に可中性/积极，あげく多负面|N2剩余,时间
n2_77|～っぱなし|一直保持……状态|Vます形词干＋っぱなし|窓を開けっぱなしにしないでください。|请不要一直开着窗。|表本应改变的状态一直持续，多带负面评价|N2剩余,时间,倾向
n2_78|～つつ|一边……一边……；虽然……但……|Vます形词干＋つつ|音楽を聞きつつ、勉強する。／悪いと知りつつ、やめられない。|一边听音乐一边学习。／虽然知道不好，却戒不掉。|书面语；①同时进行②逆接（＝つつも）|N2剩余,时间,逆接
n2_79|～つつも|虽然……但是……|Vます形词干＋つも|やるべきだと分かっていつつも、なかなかできない。|虽然知道该做，却怎么也做不到。|つつの逆接用法强化版，书面语|N2剩余,逆接
n2_80|～ぬきで|省去……；没有……|N＋ぬきで／ぬきに|冗談ぬきで話してください。|请别开玩笑地说。|表“把A去掉/不包含A”|N2剩余,限定
n2_81|～をこめて|倾注……|N＋をこめて|心をこめて手紙を書いた。|倾注心意写了信。|多接心／気持ち／愛等，表投入感情|N2剩余,感情
n2_82|～わりに（は）|与……相比（不相称）|Nの／Naな／A普通形／V普通形＋わりに（は）|この店は値段のわりに、料理がおいしい。|这家店相对价格来说菜很好吃。|前后项存在不平衡/意外感；与に比べて的客观比较不同|N2剩余,对比
n2_83|～だけあって|不愧是……|N／普通形＋だけあって|さすがプロだけあって、仕事が早い。|不愧是专业的，工作很快。|前项身份/经历与后项高度匹配，含赞叹|N2剩余,程度,评价
n2_84|～だけのことはある|值得……；到底是……|N／普通形＋だけのことはある|高いだけのことはあって、味がいい。|贵有贵的道理，味道很好。|与だけあって近义，更强调“具备相应价值”|N2剩余,程度,评价
n2_85|～べく|为了……（书面）|V辞书形＋べく；する→すべく|留学すべく、貯金を始めた。|为了留学，开始存钱。|书面目的表达，比ために更正式|N2剩余,意志,书面
n2_86|～まい|不会……吧；决不……|V辞书形＋まい；する→するまい／しまい|もう彼には頼るまい。|不会再依赖他了。|否定意志/否定推测，书面/口语均可|N2剩余,推量,意志
n2_87|～に沿って|沿着……；按照……|N＋に沿って|会社の方針に沿って、計画を立てる。|按照公司方针制定计划。|多接方针／計画／川／道等，表沿着/依照|N2剩余,依据
n2_88|～が早いか|刚一……就……（书面）|Vた形＋が早いか|ベルが鳴るが早いか、学生たちは飛び出した。|铃刚一响，学生们就冲了出去。|书面语，表两个动作几乎同时发生，后项多为过去时|N2剩余,时间,书面
n3_01|～しかない|只能……|V辞书形＋しかない|バスがないので、歩いて帰るしかない。|没公交了，只能走回去。|表没有其他选择；口语常用|N3高频|只能A|N3高频,意志,基础
n3_02|～ておく|预先做好……|Vて形＋おく|会議の前に、資料を準備しておく。|开会前先把资料准备好。|表为将来做准备或保持状态|N3高频|提前A好|N3高频,时间,基础
n3_03|～てみる|试着……|Vて形＋みる|この靴を履いてみてもいいですか。|可以试穿这双鞋吗？|表尝试做某事看结果|N3高频|试着A看看|N3高频,意志,基础
n3_04|～てしまう|做完……；不小心……|Vて形＋しまう|財布を忘れてしまった。|把钱包忘了。|表完成或遗憾/无意结果|N3高频|A完了／糟了A了|N3高频,时间,感情,基础
n3_05|～てある|……着（状态存续）|他动词て形＋ある|窓が開けてある。|窗户开着。|表某人有意做后的结果状态|N3高频|A好后的状态|N3高频,时间,基础
n3_06|～ようになる|变得……；能够……|V辞书形／Vない形＋ようになる|日本語が話せるようになった。|变得会说日语了。|表能力或状态的变化|N3高频|变得A了|N3高频,变化,基础
n3_07|～ことになる|决定……；结果……|V辞书形／Vない形＋ことになる|来月、大阪へ転勤することになった。|下个月决定调去大阪。|表客观决定或结果，非个人意志|N3高频|（客观）决定A|N3高频,意志,基础
n3_08|～ことにする|决定……|V辞书形／Vない形＋ことにする|毎朝走ることにした。|决定每天早上跑步。|表个人主观决定|N3高频|（自己）决定A|N3高频,意志,基础
n3_09|～そうだ（样态）|看起来……|Vます形词干／A词干／Na＋そうだ|このケーキはおいしそうだ。|这个蛋糕看起来很好吃。|表视觉判断；与传闻そうだ区分|N3高频|看起来A|N3高频,推量,基础
n3_10|～らしい|好像……；像……|普通形／N＋らしい|明日は雨らしい。|明天好像要下雨。|表基于传闻/迹象的推断，也可表典型性|N3高频|好像A|N3高频,推量,基础
n3_11|～みたいだ|好像……；像……|普通形／N＋みたいだ|彼は病気みたいだ。|他好像病了。|口语，与らしい近义，更随意|N3高频|好像A似的|N3高频,推量,基础
n3_12|～かもしれない|也许……|普通形＋かもしれない|明日は雪かもしれない。|明天也许下雪。|表不确定推测，语气较弱|N3高频|也许A|N3高频,推量,基础
n3_13|～つもりだ|打算……|V辞书形／Vない形＋つもりだ|来年、日本へ留学するつもりだ。|打算明年去日本留学。|表个人意图/计划|N3高频|打算A|N3高频,意志,基础
n3_14|～ところだ|正要……／正在……／刚……|V辞书形＋ところだ／Vている＋ところだ／Vた形＋ところだ|今から出かけるところだ。|正准备出门。|按动词形式分别表正要/正在/刚刚|N3高频|正A的阶段|N3高频,时间,基础
n3_15|～ばかり|刚刚……；只有……|Vた形＋ばかり／N＋ばかり|今、帰ってきたばかりだ。|刚回来。|表动作刚完成或数量/范围限定|N3高频|刚A／净是A|N3高频,时间,限定,基础
n3_16|～のに|明明……却……|普通形＋のに|一生懸命勉強したのに、試験に落ちた。|明明拼命学了，却落榜了。|表逆接，常带不满/遗憾|N3高频|明明A却B|N3高频,逆接,基础
n3_17|～ても|即使……也……|Vて形／Aて形／Naで＋も|雨が降っても、試合は行われる。|即使下雨，比赛也举行。|表让步条件|N3高频|就算A，也B|N3高频,条件,基础
n3_18|～たら|如果……；一……就……|Vた形／Aかったら／Naだったら／Nだったら＋ら|時間があったら、遊びに来てください。|如果有时间，请来玩。|表假定条件或动作相继发生|N3高频|如果A就B|N3高频,条件,基础
n3_19|～ば|如果……|Vば形／Aければ／Naなら（ば）／Nなら（ば）|春になれば、桜が咲く。|到了春天，樱花就开。|表假定条件，后项多为自然/恒常结果|N3高频|一A就B|N3高频,条件,基础
n3_20|～ながら|一边……一边……|Vます形词干＋ながら|音楽を聞きながら、勉強する。|一边听音乐一边学习。|表两个动作同时进行；主语同一|N3高频|一边A一边B|N3高频,时间,基础
n3_21|～ので|因为……|普通形＋ので；Nな／Naな＋ので|風邪をひいたので、学校を休んだ。|因为感冒，请假了。|表客观原因，语气比から柔和|N3高频|因为A（客观）|N3高频,原因,基础
n3_22|～ために（原因）|因为……|普通形＋ために；Nの＋ために|病気のために、欠席した。|因为生病缺席了。|表客观原因，书面感强；与目的ために区分|N3高频|因为A（书面）|N3高频,原因,基础
n3_23|～ように（目的）|为了……|V辞书形／Vない形＋ように|忘れないように、メモする。|为了不忘，记下来。|表目的，前项多为非意志动词/可能形|N3高频|为了A能实现|N3高频,意志,基础
n3_24|～をめぐって|围绕……|N＋をめぐって|その問題をめぐって、意見が分かれた。|围绕那个问题，意见分歧。|表争论/讨论的中心；书面语|N3高频/N2复现|围绕A争论|N3高频,依据,基础
n3_25|～において|在……方面；在……|N＋において|日本において、この習慣は一般的だ。|在日本，这个习惯很普遍。|表场所/时间/领域，书面语|N3高频/N2复现|在A方面|N3高频,依据,基础
n3_26|～にわたって|历经……；横跨……|N＋にわたって|10年にわたって、研究を続けた。|历经十年持续研究。|表时间/空间范围之大；书面语|N3高频/N2复现|历经A|N3高频,时间,基础
n3_27|～を通じて／～を通して|通过……|N＋を通じて／を通して|インターネットを通じて、情報を得る。|通过网络获取信息。|表手段/媒介，也可表整个期间|N3高频/N2复现|通过A|N3高频,依据,基础
n3_28|～を契機に|以……为契机|N＋を契機に／を契機として|その事件を契機に、法律が変わった。|以那起事件为契机，法律变了。|表变化开始的触发点；书面语|N3高频/N2复现|以A为契机|N3高频,变化,基础
n3_29|～に先立って|在……之前|N＋に先立って|会議に先立って、資料を配った。|开会前发了资料。|表正式/重要事前准备；书面语|N3高频/N2复现|在A之前|N3高频,时间,基础
n3_30|～たびに|每当……|V辞书形／Nの＋たびに|この写真を見るたびに、故郷を思い出す。|每次看这张照片就想起故乡。|表反复出现的条件与结果|N3高频|每次A都B|N3高频,时间,基础
n3_31|～つもりで|当作……；就当……|V辞书形／Vた形／Nの＋つもりで|本番のつもりで、練習する。|当作正式考试来练习。|表假设/心理准备|N3高频|就当A一样|N3高频,意志,基础
n3_32|～を限りに|以……为限；到……为止|N＋を限りに|今日を限りに、タバコをやめる。|以今天为限，戒烟。|表某时间/次数为最后界限|N3高频/N2复现|以A为最后界限|N3高频,限定,基础
n3_33|～さえ|连……都……；只要……就……|N（+で）＋さえ；N＋さえ＋Vば／たら|漢字さえ書けないのに、作文なんて無理だ。|连汉字都不会写，更别说作文了。|举极端例子暗示其他更甚；接条件形表只要……就|N3高频|连A都这样，别的更不用说|N3核心,限定,高频
n3_34|～だけ|只……；仅……|N／普通形＋だけ|高い物だけがいいとは限らない。|并不是只有贵的东西才好。|表限定范围，中性客观；与ばかり负面语气不同|N3高频|限定A，就这些|N3核心,限定,基础
n3_35|～ばかり|净是……；刚刚……|N＋ばかり；Vて形＋ばかりいる；Vた形＋ばかり|彼は文句ばかり言っている。|他净是抱怨。|表限定或反复；Vたばかり表动作刚完成|N3高频|净是A／刚A完|N3核心,限定,时间,高频
n3_36|～ほど|到……程度；越……越……|N／普通形＋ほど；Vば＋Vる＋ほど|死ぬほど疲れた。|累得要死。|表程度或比例变化；～ば～ほど表越……越……|N3高频|程度到A／越A越B|N3核心,程度,基础
n3_37|～くらい／～ぐらい（N3再确认）|大约……；到……程度|N／普通形＋くらい／ぐらい|駅まで歩いて10分ぐらいだ。|走到车站大约10分钟。|N3阶段重点掌握大约和程度两大用法|N3高频|大约A／到A的程度|N3核心,程度,基础
n3_38|～ところだ|正要……／正在……／刚……|V辞书形＋ところだ；Vている＋ところだ；Vた形＋ところだ|今、昼ご飯を食べているところだ。|现在正在吃午饭。|按动词形式分别表正要/正在/刚刚；与たばかり区分|N3高频|A正要／正在／刚完成|N3核心,时间,高频
n3_39|～とおりに／～どおりに|按照……；正如……|V辞书形／Vた形＋とおりに；Nの＋とおりに；N＋どおりに|説明書のとおりに、組み立てた。|按照说明书组装了。|表按照前项所述/所计划的样子做；どおり多接名词|N3高频|照A的样子来|N3核心,依据,高频
n3_40|～について|关于……|N＋について|日本の歴史について調べている。|正在调查关于日本历史的内容。|表调查/思考/谈论的主题；与に対して/にとって区分|N3高频|关于A|N3核心,依据,基础
n3_41|～に比べて|与……相比|N＋に比べて|去年に比べて、今年の夏は涼しい。|与去年相比，今年夏天凉快。|以前项为比较基准，说明后项程度差异|N3高频|跟A比，B更……|N3核心,对比,高频
n3_42|～にとって|对于……来说|N＋にとって|学生にとって、一番大事なのは時間だ。|对学生来说，最重要的是时间。|接人或组织，后项多接评价；与に対して的对象用法区分|N3高频|从A的立场看|N3核心,依据,高频
n3_43|～に加えて|加上……；再加上……|N＋に加えて|大雨に加えて、風も強くなってきた。|除了大雨，风也变强了。|表追加，后项在前项基础上进一步|N3高频|A之上再加B|N3核心,限定,高频
n3_44|～をはじめ|以……为首；……以及|N＋をはじめ|日本をはじめ、アジア各国から参加者が集まった。|以日本为首，亚洲各国都有人参加。|举出代表性例子，暗示同类还有很多|N3高频|以A为代表|N3核心,限定,高频
n3_45|～ばかりか|不仅……而且……|普通形＋ばかりか|彼は英語ばかりか、フランス語もできる。|他不仅会英语，还会法语。|后项程度更进一步；与だけでなく近义但更书面|N3高频|不只A，连B都|N3核心,限定,高频
n3_46|～ながら（も）|虽然……但是……|Vます形词干／N／Na词干／A词干＋ながら（も）|小さいながらも、よく働く。|虽然小，但很能干。|表逆接或对比；ながらも更书面|N3高频|虽然A，却也B|N3核心,逆接,高频
n3_47|～のに|明明……却……|普通形＋のに|一生懸命勉強したのに、落ちてしまった。|明明拼命学了，却落榜了。|表逆接，常带不满/遗憾/意外；与ても的假定逆接区分|N3高频|明明A却B（不满）|N3核心,逆接,高频
n3_48|～ても／～でも|即使……也……|Vて形＋も；Aて形＋も；Naで＋も；N＋でも|雨が降っても、試合は行う。|即使下雨，也举行比赛。|表假定/让步条件；真题出现频率极高|N3最高频之一|就算A，也B|N3核心,条件,高频
n3_49|～ので／～から|因为……|普通形＋ので；普通形＋から|風邪をひいたので、休みます。|因为感冒了，所以休息。|ので偏客观柔和，から偏主观强调原因；真题高频|N3最高频之一|因为A（客观/主观）|N3核心,原因,高频
n3_50|～てくる／～ていく|……来／……去（方向·变化）|Vて形＋くる／いく|だんだん寒くなってきた。|渐渐冷起来了。|てくる表朝向现在/说话人的变化；ていく表远离/持续变化|N3高频|变化朝我而来/离我而去|N3核心,变化,时间,高频
n3_51|～てある|……着（状态存续）|他动词て形＋ある|窓が開けてある。|窗户开着。|表有意为之后的结果状态；与ている区分|N3高频|A好之后的状态留着|N3核心,时间,基础
n3_52|～ておく|预先做好……|Vて形＋おく|会議の前に資料を準備しておく。|开会前先把资料准备好。|表为将来做准备或保持状态；与てある区分|N3高频|提前A好|N3核心,时间,基础
n3_53|～てしまう|做完……；不小心……|Vて形＋しまう|財布を忘れてしまった。|把钱包忘了。|表完成或遗憾/无意结果；口语常约音为ちゃう|N3高频|A完了／糟了A了|N3核心,时间,感情,高频
n3_54|～てみる|试着……|Vて形＋みる|この靴を履いてみてもいいですか。|可以试穿这双鞋吗？|表尝试做某事看结果；与ようとする区分|N3高频|试着A看看|N3核心,意志,基础
n3_55|～てほしい／～てもらいたい|希望（别人）……|Vて形＋ほしい／もらいたい|早く来てほしい。|希望早点来。|表对他人行为的期望；主语是希望的对象|N3高频|希望别人A|N3核心,意志,基础
n3_56|～はずだ|应该……；按理说……|普通形＋はずだ|彼はもう着いているはずだ。|他应该已经到了。|基于逻辑/事实的推断；与わけだ的难怪区分|N3高频|按理应该A|N3核心,推量,高频
n3_57|～わけだ|难怪……；也就是说……|普通形＋わけだ|十年住んでいたのか。日本語が上手なわけだ。|住了十年啊，难怪日语好。|基于事实得出理所当然的结论；与はずだ的推测区分|N3高频|难怪A／也就是说A|N3核心,推量,高频
n3_58|～ようになっている|被设计成……；规定为……|V辞书形／Vない形＋ようになっている|この機械は自動で止まるようになっている。|这台机器被设计成自动停止。|表制度/机械/系统的既定状态，不是个人变化|N3高频|（系统/规定）设定为A|N3核心,推量,基础
n3_59|～ことにしている|（自己）坚持……|V辞书形／Vない形＋ことにしている|毎朝、新聞を読むことにしている。|坚持每天早上读报。|表个人长期保持的习惯/决定；与ことにする的一次性决定区分|N3高频|自己坚持A|N3核心,意志,基础
n3_60|～ことになっている|（客观）规定……|V辞书形／Vない形＋ことになっている|ここではタバコを吸ってはいけないことになっている。|这里规定不能吸烟。|表规则/惯例/集体决定，非个人意志|N3高频|（规定）定好A|N3核心,意志,基础
n3_61|～みたいだ|好像……；像……|普通形／N＋みたいだ|彼は病気みたいだ。|他好像病了。|口语推断/比喻；与らしい/ようだ语感不同|N3高频|好像A似的|N3核心,推量,基础
n3_62|～らしい|好像……；像……似的|普通形／N＋らしい|明日は雨らしい。|明天好像要下雨。|基于传闻/迹象的推断，也可表典型性|N3高频|好像A（传闻/迹象）|N3核心,推量,基础
n3_63|お＋Vます形词干＋になる|（尊敬语）对方做……|お＋Vます形词干＋になる|先生はもうお帰りになりました。|老师已经回去了。|尊敬语基本句型之一；敬语必考接续|N3敬语高频|对方动作→おVになる|N3扩充,敬语,基础
n3_64|お＋Vます形词干＋する／いたす|（自谦语）我为您做……|お＋Vます形词干＋する／いたす|お荷物をお持ちしましょうか。|我帮您拿行李吧？|自谦语基本句型；与尊敬语おVになる配对记忆|N3敬语高频|我动作→おVする|N3扩充,敬语,基础
n3_65|～つもりです|打算……|V辞书形／Vない形＋つもりです|来年、日本へ留学するつもりです。|打算明年去日本留学。|N3阶段最基础的意图表达；与つもりだ同义，です体更礼貌|N3基础高频|打算A|N3扩充,意志,基础
n3_66|～う（よう）と思う|我想……；打算……|V推量形（う／よう）＋と思う|週末は家でゆっくりしようと思います。|周末想在家好好休息。|表说话人当场形成的意志/打算；比つもり更即时|N3基础高频|我想A吧|N3扩充,意志,基础
n3_67|Nにする|选择……；决定为……|N＋にする|飲み物はコーヒーにします。|饮料选咖啡。|表从多个选项中做出选择/决定；与ことにする区分（后者接动词）|N3基础高频|就选A|N3扩充,意志,基础
n3_68|～ないで／～ずに|不……就……；没有……就……|Vない形＋で；Vない形（去ない）＋ずに（する→せずに）|兄は今日、鞄を持たずに家を出ました。|哥哥今天没带包就出门了。|表不做前项而做后项；ずに更书面|N3基础高频|没A就B|N3扩充,时间,基础
n3_69|～なければならない／～なくてはいけない|必须……；不得不……|Vない形（去ない）＋なければならない／なくてはいけない|借りた本は来週までに図書館に返さなくてはいけない。|借的书必须在下周之前还给图书馆。|表义务/必要性；なければならない更偏客观规则，なくてはいけない偏口语|N3基础高频|不A不行|N3扩充,义务,基础
n3_70|～てもいい／～なくてもいい|可以……／不……也可以|Vて形＋もいい；Vない形（去ない）＋なくてもいい|ここに座ってもいいですか。|可以坐这里吗？|表许可；否定形表不做也没关系|N3基础高频|A也行／不A也行|N3扩充,许可,基础
n3_71|～てはいけない／～てはだめだ|不可以……；禁止……|Vて形＋はいけない／だめだ|ここでタバコを吸ってはいけません。|这里不可以吸烟。|表禁止；与てもいい形成许可/禁止对照|N3基础高频|不许A|N3扩充,禁止,基础
n3_72|～てやる／～てあげる／～てさしあげる|（为他人）做……|Vて形＋やる／あげる／さしあげる|弟に本を読んでやった。|给弟弟读了书。|授受表现第一组：我方→他方；やる用于下对上或动植物，さしあげる最礼貌|N3授受高频|我给别人做A|N3扩充,授受,基础
n3_73|～てくれる／～てくださる|（别人）为我做……|Vて形＋くれる／くださる|友達が駅まで送ってくれた。|朋友送我到车站。|授受表现第二组：他方→我方；くださる是尊敬语|N3授受高频|别人为我做A|N3扩充,授受,基础
n3_74|～てもらう／～ていただく|请别人为我做……|Vて形＋もらう／いただく|先生に作文を直していただいた。|请老师帮我改了作文。|授受表现第三组：我方接受他方行为；いただく是自谦语|N3授受高频|我请别人做A|N3扩充,授受,基础
n3_75|～はじめる／～だす|开始……／……起来|Vます形词干＋はじめる／だす|雨が降りはじめた。|开始下雨了。|复合动词表开始；だす更强调突然性/外向性|N3基础高频|开始A了|N3扩充,时间,基础
n3_76|～すぎる|过于……|Vます形词干／A词干／Na词干＋すぎる|この問題は難しすぎる。|这个问题太难了。|表超过适度界限；高频结尾词|N3基础高频|太A了|N3扩充,程度,基础
n3_77|～たがる|（第三人称）想……|Vます形词干＋たがる|子どもは外で遊びたがっている。|孩子想在外面玩。|表第三人称的愿望；第一人称用たい|N3基础高频|他/她想A|N3扩充,意志,基础
n3_78|～ことがある／～たことがある|有时……／曾经……过|V辞书形＋ことがある；Vた形＋ことがある|たまに一人で映画を見ることがある。|偶尔会一个人看电影。|辞书形表有时，た形表曾经有过经历|N3基础高频|有时A／曾经A过|N3扩充,时间,基础
n3_79|～ことができる|能……；会……|V辞书形＋ことができる|私はピアノを弾くことができる。|我会弹钢琴。|表能力/可能性；与可能形近义，但更书面|N3基础高频|能够A|N3扩充,可能,基础
n3_80|～つづける／～おわる|继续……／做完……|Vます形词干＋つづける／おわる|彼は3時間走りつづけた。|他连续跑了3小时。|复合动词表持续/完成；与はじめる／だす构成开始—持续—完成链条|N3基础|继续A／A完了|N3扩充,时间,基础
n3_81|～やすい／～にくい|容易……／难以……|Vます形词干＋やすい／にくい|この辞書は使いやすい。|这本词典很好用。|表动作的难易程度；高频结尾词，与がたい区分|N3基础高频|好A／难A|N3扩充,难易,基础
n3_82|～かた（方）|……的方法|Vます形词干＋かた|この漢字の読み方を教えてください。|请告诉我这个汉字的读法。|表动作方法/做法；基础名词化句型|N3基础|A的方法|N3扩充,依据,基础
n3_83|～なさい|请……（轻微命令）|Vます形词干＋なさい|早く寝なさい。|早点睡。|表轻微命令，多用于父母对孩子、老师对学生|N3基础|请A（上对下）|N3扩充,命令,基础
n3_84|～てはじめて|……之后才……|Vて形＋はじめて|病気になってはじめて、健康の大切さを実感した。|生病之后才第一次体会到健康的重要。|表经历前项后才第一次认识/实现后项，常带领悟感|N3高频|A之后才第一次B|N3扩充,条件,时间,高频
n3_85|～てからでないと|不先……就不能……|Vて形＋からでないと＋否定|両親に相談してからでないと、お返事できません。|不先和父母商量，就不能答复。|表前项是后项的必要前提，后项多为否定|N3高频|不先A就不能B|N3扩充,条件,高频
n3_86|～ないことには|不……就（不能）……|Vない形＋ことには＋否定|実際に食べてみないことには、おいしいかどうかわからない。|不实际尝一尝，就不知道好不好吃。|从反面表必要条件，后项为否定/消极；与てからでないと侧重不同|N3高频|不A就无法B|N3扩充,条件,高频
n3_87|～がちだ|容易……；常常……（多负面）|Vます形词干／N＋がちだ|このバスはいつも遅れがちだ。|这条线路的公交总是晚点。|表某种不良倾向反复出现；多用于负面场合|N3高频|动不动就A（坏事）|N3扩充,倾向,高频
n3_88|～気味（ぎみ）|有点……；稍微……|Vます形词干／N＋気味|最近少し疲れ気味だ。|最近有点累。|表程度不强的轻微倾向；多接负面状态|N3高频|有点A的感觉|N3扩充,倾向,高频
n3_89|～っぽい|像……似的；容易……|N／Vます形词干＋っぽい|彼は子どもっぽいところがある。|他有些孩子气。|表某种感觉/倾向；口语常用，可接名词或动词|N3高频|有点A的味道|N3扩充,倾向,高频
n3_90|～がたい|难以……|Vます形词干＋がたい|彼の話は信じがたい。|他的话难以相信。|表心理上难以做到；多接信じる／想像する／許す等|N3高频|心理上难以A|N3扩充,难易,高频
n3_91|～ようだ|好像……；像……一样|普通形＋ようだ；Nの＋ようだ|外は雨が降っているようだ。|外面好像在下雨。|表基于感觉/迹象的推断，也可表比喻；与らしい/みたい区分|N3高频|好像A的样子|N3扩充,推量,高频
n3_92|～そうだ（传闻）|听说……|普通形＋そうだ|天気予報によると、明日は晴れるそうだ。|据天气预报，明天好像会晴。|表传闻，常与～によると呼应；与样态そうだ接续不同|N3高频|听说A|N3扩充,推量,高频
n3_93|に（认知/接收对象）|向……；对……（动作指向的接受者）|N＋に＋认知类动词（知る／わかる／教える／訊く／届く等）|料理の楽しさを子供たちに知ってほしい。|希望孩子们了解美食的乐趣。|高频陷阱：に标认知接收对象，を标动作直接作用对象|N3助词高频易错|让谁知道→に|N3助词,格助词辨析,高频易错
n3_94|で（动作场所vs存在场所）|在……（做某事）|场所N＋で＋动作动词|図書館で本を読みます。|在图书馆看书。|で标动作发生的场所；に标存在场所或动作落脚点；场所辨析必考|N3助词高频|动作在哪儿做→で|N3助词,格助词辨析,高频
n3_95|を（移动经过/离开的场所）|经过……；离开……|场所N＋を＋移动动词（歩く／飛ぶ／出る／卒業する等）|毎朝、公園を散歩する。|每天早上在公园散步。|を不只接他动词宾语，还可标移动经过/离开的场所；排序题高频|N3助词高频|穿过/离开某地→を|N3助词,格助词辨析,高频
n3_96|と（共同动作对象vs引用）|和……（一起做）；说/想/写……内容|人N＋と＋共同动作动词；普通形＋と＋言う／思う／書く|友達と映画を見に行った。／明日は晴れると思う。|和朋友去看了电影。／我觉得明天会晴。|と两大高频用法：共同动作对象、引用内容；选项常与に／を混排|N3助词高频|一起做→と；引内容→と|N3助词,格助词辨析,高频
n3_97|がvsは（新信息vs主题）|が提示主语（新信息/焦点）；は提示主题（已知/对比）|疑问词作主语时用が回答；已知主题用は|誰が来ましたか。／田中さんが来ました。|谁来了？／田中来了。|重点不是主语，而是信息结构：が引出新信息/焦点，は提示已知话题或对比|N3助词基础核心|新信息/焦点→が；已知/对比→は|N3助词,格助词辨析,基础核心
n3_98|～について|关于……；就……|N＋について（＋のN）|日本文化について調べています。|正在调查关于日本文化的内容。|限定话题进行阐述，后项常接話す／聞く／調べる／説明する／考える等；与にとって/に対して易混|N3复合助词必考|围绕话题A展开→について|N3助词,复合助词,必考
n3_99|～にとって|对……来说（从某立场评价）|人/组织N＋にとって＋评价性谓语|この本は私にとって大切だ。|这本书对我很重要。|后项必须是评价，不能是动作；这是与に対して的核心分界|N3复合助词必考|站谁的角度评价→にとって|N3助词,复合助词,必考
n3_100|～に対して|对……（动作/态度指向的对象）；与……相对（对比）|N＋に対して；普通形＋の＋に対して（对比）|先生に対して失礼なことを言った。|对老师说了失礼的话。|核心是动作/态度指向的对象，后项为动词或状态；也可表对比|N3复合助词必考|对谁做/什么态度→に対して|N3助词,复合助词,必考
n3_101|～によって／～による|由于……；通过……；由……；根据……不同|N＋によって／により；N＋による＋N|国によって習慣が違う。／この小説は魯迅によって書かれた。|习惯因国家而异。／这本小说是鲁迅写的。|用法最广、最易混。核心五用法：原因、手段、被动主体、依据、因…不同|N3复合助词最高频之一|原因/手段/被动/依据/差异，都归によって|N3助词,复合助词,最高频
n3_102|～として|作为……（身份/资格/立场）|N＋として（＋のN）|彼は留学生として日本へ来た。|他作为留学生来到日本。|标身份/资格/立场，与にとって（评价立场）不同|N3复合助词高频|以什么身份→として|N3助词,复合助词,高频
n3_103|～にかけて（は）|在……方面（能力/领域）|N＋にかけて（は）|彼は数学にかけては天才だ。|在数学方面他是天才。|表在某领域内，后项多接评价；与について不同，不表关于|N3复合助词高频|在哪方面厉害→にかけて|N3助词,复合助词,高频
n3_104|～を通して／～を通じて|通过……（媒介/手段）；整个……期间|N＋を通して／を通じて|インターネットを通して情報を得る。／一年を通じて暖かい。|通过网络获取信息。／全年温暖。|既可表媒介手段，也可表整个时间/空间范围|N3复合助词高频|通过媒介/整个期间→を通して/を通じて|N3助词,复合助词,高频
n3_105|～を中心に（して）|以……为中心|N＋を中心に（して）／を中心として|10代20代の若者を中心に客が集まっていた。|以十几二十岁的年轻人为中心，聚集了客人。|固定搭配，选项常混入に／で／と，唯一正解是を。必须整块记忆|N3固定搭配真题原题|以A为中心固定用を，不用に/で|N3助词,复合助词,真题固定搭配
n3_106|～にわたって|历经……；横跨……（时间/空间范围）|N＋にわたって|10年にわたって研究を続けた。|历经十年持续研究。|表范围之大/之久，书面语；更强调跨度|N3复合助词|跨度很大→にわたって|N3助词,复合助词,范围
n3_107|～において|在……（场所/时间/领域），书面语|N＋において|日本において、この習慣は一般的だ。|在日本，这个习惯很普遍。|で的书面/正式版，可表场所、时间、领域；阅读中常见，口语不用|N3复合助词|で的书面高级版→において|N3助词,复合助词,书面语
n3_108|～に比べて|与……相比|N＋に比べて|去年に比べて、今年の夏は涼しい。|与去年相比，今年夏天凉快。|以前项为比较基准；对比类复合助词核心|N3复合助词高频|拿A当基准比→に比べて|N3助词,复合助词,对比
n3_109|～に加えて|加上……；再加上……|N＋に加えて|大雨に加えて、風も強くなってきた。|除了大雨，风也变强了。|表追加/累加，后项在前项基础上进一步|N3复合助词|A之上再加B→に加えて|N3助词,复合助词,累加
n3_110|～をはじめ|以……为首；……以及|N＋をはじめ|日本をはじめ、アジア各国から参加者が集まった。|以日本为首，亚洲各国都有人参加。|举出代表性例子，暗示同类还有很多；强调代表|N3复合助词|举一个代表→をはじめ|N3助词,复合助词,代表
n3_111|～だけ（限定）|只……；仅……（客观限定）|N／普通形＋だけ|高い物だけがいいとは限らない。|并不是只有贵的东西才好。|中性客观限定，后项可肯定；与しか/ばかり区分|N3副助词核心|客观只→だけ（可肯定）|N3助词,副助词,限定辨析
n3_112|～しか～ない|只有……（后接否定）|N／普通形＋しか＋否定|バスがないので、歩いて帰るしかない。|没公交了，只能走回去。|必须与否定呼应，表除此之外别无选择，常带不满/遗憾|N3副助词核心|只有后面必须否定→しか…ない|N3助词,副助词,限定辨析
n3_113|～ばかり（限定/反复/刚）|净是……；刚刚……；反复……|N＋ばかり；Vて形＋ばかりいる；Vた形＋ばかり|彼は文句ばかり言っている。／今、帰ってきたばかりだ。|他净是抱怨。／刚回来。|三大用法：限定（多负面/反复）、反复、刚完成；与だけ的中性限定不同|N3副助词核心|负面/反复/刚完成→ばかり|N3助词,副助词,限定辨析
n3_114|～ぐらい／～くらい（程度/大致）|到……程度；大约……|N／普通形＋ぐらい／くらい|歩いて10分ぐらいの高校に通っている。|上的是步行大约10分钟的高中。|真题直接考过10分（ぐらいの）高校；后续名词时用ぐらいの＋N|N3副助词高频（真题原句）|大致数量/程度→ぐらい（の）|N3助词,副助词,程度辨析
n3_115|～ほど（程度/越…越…）|到……程度；越……越……|N／普通形＋ほど；Vば＋Vる＋ほど|死ぬほど疲れた。／見れば見るほど好きになる。|累得要死。／越看越喜欢。|表程度之高，或～ば～ほどの比例变化；比ぐらい程度感更强、更书面|N3副助词核心|程度更高/越A越B→ほど|N3助词,副助词,程度辨析
n3_116|～まで（甚至……；到……为止）|连……都……；到……为止|N＋まで；N＋まで＋V|子供まで知っている。|连小孩都知道。|表极端事例或时间/空间终点；常与さえ混考，まで偏程度之极|N3副助词|连…都/到…为止→まで|N3助词,副助词,程度/范围
n3_117|～さえ（连……都；只要……就）|连……都……（极端举例）；只要……就……|N＋さえ；N＋さえ＋Vば|漢字さえ書けない。／お金さえあれば大丈夫だ。|连汉字都不会写。／只要有钱就没问题。|极端举例暗示其他更甚；さえ～ば表唯一必要条件；强调最低限度都…|N3副助词高频|最低限度都…/只要…就…→さえ|N3助词,副助词,极端/条件
n3_118|～でも（极端举例）|连……也……；即使是……|N＋でも|子供でもわかる問題だ。|连小孩都懂的问题。|举出极端/低限度例子暗示一般情况；更偏让步举例|N3副助词|举极端例子也不意外→でも|N3助词,副助词,极端
n3_119|～とか／～やら|……啦……啦（列举，口语）|N／普通形＋とか；N／普通形＋やら|果物とかお菓子とかを買った。|买了水果啦点心啦什么的。|口语列举，暗示还有其他同类；やら语感更杂/不确定|N3副助词|随口列举→とか/やら|N3助词,副助词,列举
n3_120|～こそ（强调）|正是……；才是……|N＋こそ|今年こそ合格したい。|今年一定要考上。|强调正是这个，不是别的；常与からこそ/てこそ搭配出现|N3副助词|强调正是A→こそ|N3助词,副助词,强调
n3_121|～なんか／～など|……什么的（轻视/列举）|N＋なんか／など|彼なんか全然頼りにならない。|他那种人完全靠不住。|など中性列举/轻视；なんか口语，轻视/自谦语感更强|N3副助词|口语轻视/列举→なんか/など|N3助词,副助词,语感
n3_122|～きり／～っきり|只有……；自从……就（没）……|N＋きり；Vた形＋きり|二人きりで話した。／彼とは去年会ったきりだ。|只有两个人谈了。／和他去年见过之后就没再见过。|Nきり表限定只有；Vたきり表自从…之后（再没…），后项多为否定|N3副助词|只有/自从…就再没…→きり|N3助词,副助词,限定/时间
n3_123|いらっしゃる（尊敬）|在／去／来（尊敬语）|いる・行く・来る → いらっしゃる|先生は教室にいらっしゃいますか。|老师在教室吗？|尊敬语最核心特殊动词，覆盖いる/行く/来る三个意思|N3敬语核心|对方在/去/来 → いらっしゃる|N3敬语,敬语特殊动词,尊敬语
n3_124|参る（谦让）|去／来（谦让语）|行く・来る → 参る|明日、こちらへ参ります。|明天我去您那边。|谦让语，用于己方去/来；与伺う（更郑重）区分|N3敬语核心|我方去/来 → 参る|N3敬语,敬语特殊动词,谦让语
n3_125|伺う（谦让）|拜访／问／听（谦让语）|行く・訪ねる・聞く → 伺う|先生のお宅に伺いました。／ちょっと伺いたいことがあります。|拜访了老师家。／有点想请教的事。|谦让语，覆盖拜访/询问/听取；比参る更郑重|N3敬语核心|拜访/问 → 伺う|N3敬语,敬语特殊动词,谦让语
n3_126|おっしゃる（尊敬）|说（尊敬语）|言う → おっしゃる|先生がおっしゃったとおりです。|正如老师所说。|尊敬语，对方说|N3敬语核心|对方说 → おっしゃる|N3敬语,敬语特殊动词,尊敬语
n3_127|申す／申し上げる（谦让）|说（谦让语）|言う → 申す／申し上げる|その件について申し上げます。|关于那件事我来说一下。|申し上げる比申す更郑重|N3敬语核心|我说 → 申す/申し上げる|N3敬语,敬语特殊动词,谦让语
n3_128|召し上がる（尊敬）|吃／喝（尊敬语）|食べる・飲む → 召し上がる|どうぞ召し上がってください。|请用。|尊敬语，对方吃/喝|N3敬语核心|对方吃/喝 → 召し上がる|N3敬语,敬语特殊动词,尊敬语
n3_129|いただく（谦让）|吃／喝／领受（谦让语）|食べる・飲む・もらう → いただく|遠慮なくいただきます。／先生から本をいただきました。|那我就不客气了。／从老师那里领受了书。|谦让语，己方吃/喝/领受|N3敬语核心|我方吃/喝/领受 → いただく|N3敬语,敬语特殊动词,谦让语
n3_130|ご覧になる（尊敬）|看（尊敬语）|見る → ご覧になる|この写真をご覧になりましたか。|您看过这张照片吗？|尊敬语，对方看|N3敬语核心|对方看 → ご覧になる|N3敬语,敬语特殊动词,尊敬语
n3_131|拝見する（谦让）|看（谦让语）|見る → 拝見する|お手紙を拝見しました。|拜读了您的信。|谦让语，己方看|N3敬语核心|我方看 → 拝見する|N3敬语,敬语特殊动词,谦让语
n3_132|ご存じだ（尊敬）|知道（尊敬语）|知る → ご存じだ|この方をご存じですか。|您认识这位吗？|尊敬语，对方知道|N3敬语核心|对方知道 → ご存じだ|N3敬语,敬语特殊动词,尊敬语
n3_133|存じる（谦让）|知道／想（谦让语）|知る・思う → 存じる|その件は存じております。|那件事我知道。|谦让语，己方知道/认为|N3敬语核心|我方知道/想 → 存じる|N3敬语,敬语特殊动词,谦让语
n3_134|お＋Vます形词干＋になる|（尊敬）对方做……|お＋Vます形词干＋になる|先生はもうお帰りになりました。|老师已经回去了。|尊敬语句型，一般动词尊敬化；与特殊尊敬动词并存|N3敬语核心|对方动作 → おVになる|N3敬语,敬语句型,尊敬语
n3_135|お＋Vます形词干＋くださる|（尊敬）对方为我做……|お＋Vます形词干＋くださる|わざわざお越しくださいました。|特意前来。|尊敬语句型，对方为说话人做事|N3敬语核心|对方为我做 → おVくださる|N3敬语,敬语句型,尊敬语
n3_136|ご＋サ変词干＋ください|（尊敬）请对方做……|ご＋サ変词干＋ください|ご遠慮ください。|请勿（做）。|尊敬语句型，サ変动词的“请……”|N3敬语核心|请对方做 → ごVください|N3敬语,敬语句型,尊敬语
n3_137|お＋Vます形词干＋する／いたす|（谦让）我为您做……|お＋Vます形词干＋する／いたす|お荷物をお持ちしましょうか。|我帮您拿行李吧？|谦让语句型，己方为对方做事|N3敬语核心|我为对方做 → おVする|N3敬语,敬语句型,谦让语
n3_138|お＋Vます形词干＋申し上げる|（谦让）我为您做……（更郑重）|お＋Vます形词干＋申し上げる|お礼を申し上げます。|向您表示感谢。|比おVする更郑重的谦让句型|N3敬语核心|我郑重为对方做 → おV申し上げる|N3敬语,敬语句型,谦让语
n3_139|～（さ）せていただく|请允许我做……|V使役て形＋いただく|早速ですが、自己紹介させていただきます。|请允许我先做自我介绍。|谦让语，表“得到许可做某事”，商务/正式场合高频|N3敬语核心|请允许我做 → させていただく|N3敬语,敬语句型,谦让语
n3_140|ございます（郑重语）|有／是（郑重语）|ある・です → ございます|受付は3階にございます。|接待处在3楼。|郑重语，礼貌体；不是尊敬语也不是谦让语，但对听话人表示礼貌|N3敬语核心|礼貌地说有/是 → ございます|N3敬语,敬语句型,郑重语
</script>

<script>
const cards = (() => {
  return document.getElementById("cardData").textContent.trim().split(/\n+/).filter(Boolean).map(line => {
    const p = line.split("|");
    if(p.length < 10) return null;
    const [id, grammar, meaning, connection, example, exampleCn, analysis, frequency, mnemonic, tagStr] = p;
    return { id, grammar, meaning, connection, example, exampleCn, analysis, frequency, mnemonic, tags: tagStr.split(",").map(s => s.trim()).filter(Boolean) };
  }).filter(Boolean);
})();

const STORAGE_KEY = "jp-grammar-cards-v11-inline";
const isMobile = () => window.matchMedia("(max-width: 700px)").matches;

const reduceMQL = window.matchMedia("(prefers-reduced-motion: reduce)");
let reduced = reduceMQL.matches;
if(reduceMQL.addEventListener) reduceMQL.addEventListener("change", e => { reduced = e.matches; });
else if(reduceMQL.addListener) reduceMQL.addListener(e => { reduced = e.matches; });

const $ = id => document.getElementById(id);
const cardInner = $("cardInner"), cardFront = $("cardFront"), cardBack = $("cardBack");
const sceneEl = $("sceneEl"), tiltEl = $("tiltEl"), glowEl = $("glowEl");
const tagFilterEl = $("tagFilter"), searchInput = $("searchInput"), clozeToggle = $("clozeToggle");
const shuffleBtn = $("shuffleBtn"), resetBtn = $("resetBtn");
const countLabel = $("countLabel"), indexLabel = $("indexLabel"), progressBar = $("progressBar");
const prevBtn = $("prevBtn"), nextBtn = $("nextBtn"), flipBtn = $("flipBtn");
const unknownBtn = $("unknownBtn"), masteredBtn = $("masteredBtn"), toastEl = $("toast");
const capsuleEl = $("capsule");
const stageBadge = $("stageBadge"), stageName = $("stageName"), stageBarFill = $("stageBarFill"), stageCount = $("stageCount");

const state = { filterTag:"全部", keyword:"", order:cards.map(c=>c.id), currentId:cards[0].id, flipped:false, mastered:{}, cloze:true };

const esc = s => String(s).replaceAll("&","&amp;").replaceAll("<","&lt;").replaceAll(">","&gt;").replaceAll('"',"&quot;").replaceAll("'","&#039;");

/* ===== 阶段激励配置 ===== */
const MILESTONES = [
  { n: 10, title: "初露锋芒", msg: "10 张打底，语法地基已经稳了。" },
  { n: 20, title: "渐入佳境", msg: "20 张在手，语感正在悄悄长出来。" },
  { n: 30, title: "势如破竹", msg: "30 张突破，接下来会越来越顺。" },
  { n: 40, title: "融会贯通", msg: "40 张串联，相似语法开始分得清了。" },
  { n: 50, title: "出神入化", msg: "50 张过半，已经能举一反三。" },
  { n: 60, title: "炉火纯青", msg: "60 张精熟，考场陷阱看得更清楚。" },
  { n: 70, title: "登峰造极", msg: "70 张封顶，N2/N3 语法已成体系。" },
];
const FW_COLORS = ["#2563eb","#0891b2","#60a5fa","#34d399","#818cf8"];

function countMastered(){
  return Object.keys(state.mastered).filter(id => state.mastered[id]).length;
}

function getStageInfo(count){
  let idx = -1;
  for(let i = MILESTONES.length - 1; i >= 0; i--){
    if(count >= MILESTONES[i].n){ idx = i; break; }
  }
  if(idx === -1){
    return { tier: 0, title: "待解锁", current: null, next: MILESTONES[0], inTier: count, span: MILESTONES[0].n };
  }
  const current = MILESTONES[idx];
  const next = MILESTONES[idx + 1] || null;
  return { tier: idx + 1, title: current.title, msg: current.msg, current, next, inTier: count - current.n, span: next ? (next.n - current.n) : 10 };
}

function updateStageBar(){
  const count = countMastered();
  const info = getStageInfo(count);
  if(info.tier === 0){
    stageBadge.textContent = "待解锁";
    stageBadge.classList.add("locked");
    const remain = info.next.n - count;
    stageName.innerHTML = `距离 <b>「${info.next.title}」</b> 还差 ${remain} 张`;
    stageBarFill.style.width = `${(count / info.next.n) * 100}%`;
    stageCount.textContent = `${count} / ${info.next.n}`;
  } else if(info.next){
    stageBadge.textContent = info.title;
    stageBadge.classList.remove("locked");
    const remain = info.next.n - count;
    stageName.innerHTML = `下一档 <b>「${info.next.title}」</b> 还差 ${remain} 张`;
    stageBarFill.style.width = `${(info.inTier / info.span) * 100}%`;
    stageCount.textContent = `${info.inTier} / ${info.span}`;
  } else {
    stageBadge.textContent = info.title;
    stageBadge.classList.remove("locked");
    stageName.innerHTML = `已解锁全部称号 · 继续保持`;
    stageBarFill.style.width = "100%";
    stageCount.textContent = `${count} 张`;
  }
}

let capsuleTimer = 0;
function showCapsule(remain){
  if(!capsuleEl) return;
  capsuleEl.textContent = `再掌握 ${remain} 张，放下一场烟花`;
  capsuleEl.classList.remove("show");
  void capsuleEl.offsetWidth;
  capsuleEl.classList.add("show");
  clearTimeout(capsuleTimer);
  capsuleTimer = setTimeout(() => capsuleEl.classList.remove("show"), 2200);
}

/* ================= 动态烟花（Canvas） ================= */
const fwCanvas = $("fwCanvas");
const fwCtx = fwCanvas ? fwCanvas.getContext("2d") : null;
const FW_SPRITES = {};
let fwParticles = [];
let fwRaf = 0;
let fwLast = 0;
let fwIdle = 0;

function hexToRgb(hex){
  const m = hex.replace("#","");
  return {
    r: parseInt(m.slice(0,2),16),
    g: parseInt(m.slice(2,4),16),
    b: parseInt(m.slice(4,6),16)
  };
}

function makeSprite(hex){
  const S = 64;
  const c = document.createElement("canvas");
  c.width = c.height = S;
  const ctx = c.getContext("2d");
  const { r, g, b } = hexToRgb(hex);
  const grd = ctx.createRadialGradient(S/2, S/2, 0, S/2, S/2, S/2);
  grd.addColorStop(0,    "rgba(255,255,255,1)");
  grd.addColorStop(0.12, "rgba(255,255,255,0.9)");
  grd.addColorStop(0.28, `rgba(${r},${g},${b},0.85)`);
  grd.addColorStop(0.62, `rgba(${r},${g},${b},0.22)`);
  grd.addColorStop(1,    `rgba(${r},${g},${b},0)`);
  ctx.fillStyle = grd;
  ctx.beginPath();
  ctx.arc(S/2, S/2, S/2, 0, Math.PI*2);
  ctx.fill();
  return c;
}

function initFireworkCanvas(){
  if(!fwCtx) return;
  FW_COLORS.forEach(c => { if(!FW_SPRITES[c]) FW_SPRITES[c] = makeSprite(c); });
  if(!FW_SPRITES["#ffffff"]) FW_SPRITES["#ffffff"] = makeSprite("#ffffff");
  resizeFwCanvas();
}

function resizeFwCanvas(){
  if(!fwCanvas || !fwCtx) return;
  const dpr = Math.min(window.devicePixelRatio || 1, 2);
  const W = window.innerWidth, H = window.innerHeight;
  fwCanvas.width = Math.floor(W * dpr);
  fwCanvas.height = Math.floor(H * dpr);
  fwCtx.setTransform(dpr, 0, 0, dpr, 0, 0);
  fwCtx.clearRect(0, 0, W, H);
}

function ensureFwLoop(){
  if(!fwCtx || fwRaf) return;
  fwLast = 0;
  fwIdle = 0;
  fwRaf = requestAnimationFrame(fwLoop);
}

function explode(x, y, hexColor, rgb){
  const mobile = isMobile();
  const count = mobile ? 44 : 70;
  const baseSpeed = mobile ? 200 : 290;

  for(let i = 0; i < count; i++){
    const angle = (Math.PI * 2 * i) / count + (Math.random() - 0.5) * 0.22;
    const spd = baseSpeed * (0.42 + Math.random() * 1.0);
    fwParticles.push({
      type: "spark",
      x, y,
      vx: Math.cos(angle) * spd,
      vy: Math.sin(angle) * spd,
      life: 1,
      decay: 0.55 + Math.random() * 0.5,
      size: (mobile ? 10 : 14) * (0.65 + Math.random() * 0.8),
      sprite: FW_SPRITES[hexColor],
      gravity: 210,
      drag: 0.62,
      flicker: Math.random() * Math.PI * 2,
    });
  }

  const coreCount = mobile ? 12 : 20;
  for(let i = 0; i < coreCount; i++){
    const angle = Math.random() * Math.PI * 2;
    const spd = baseSpeed * (0.12 + Math.random() * 0.32);
    fwParticles.push({
      type: "spark",
      x, y,
      vx: Math.cos(angle) * spd,
      vy: Math.sin(angle) * spd,
      life: 1,
      decay: 1.0 + Math.random() * 0.5,
      size: (mobile ? 8 : 11) * (0.55 + Math.random() * 0.5),
      sprite: FW_SPRITES["#ffffff"],
      gravity: 150,
      drag: 0.7,
      flicker: Math.random() * Math.PI * 2,
    });
  }

  const glowCount = mobile ? 6 : 10;
  for(let i = 0; i < glowCount; i++){
    const angle = Math.random() * Math.PI * 2;
    const spd = baseSpeed * (0.1 + Math.random() * 0.25);
    fwParticles.push({
      type: "spark",
      x, y,
      vx: Math.cos(angle) * spd,
      vy: Math.sin(angle) * spd,
      life: 1,
      decay: 0.35 + Math.random() * 0.2,
      size: (mobile ? 30 : 42) * (0.7 + Math.random() * 0.6),
      sprite: FW_SPRITES[hexColor],
      gravity: 90,
      drag: 0.86,
      flicker: Math.random() * Math.PI * 2,
      soft: true,
    });
  }

  fwParticles.push({
    type: "shockwave",
    x, y, age: 0,
    dur: mobile ? 0.55 : 0.7,
    maxR: mobile ? 85 : 135,
    rgb,
  });

  fwParticles.push({
    type: "flash",
    x, y, age: 0,
    dur: 0.22,
    maxR: mobile ? 55 : 85,
    rgb,
  });
}

function launchFirework(hexColor, anchorEl){
  if(reduced || !fwCtx) return;
  const color = FW_SPRITES[hexColor] ? hexColor : FW_COLORS[0];
  const rgb = hexToRgb(color);

  let sx, sy;
  if(anchorEl){
    const r = anchorEl.getBoundingClientRect();
    sx = r.left + r.width / 2;
    sy = r.top + r.height / 2;
  } else {
    sx = window.innerWidth / 2;
    sy = window.innerHeight * 0.72;
  }
  const tx = window.innerWidth / 2 + (Math.random() - 0.5) * 60;
  const ty = window.innerHeight * 0.38 + (Math.random() - 0.5) * 40;

  fwParticles.push({
    type: "rocket",
    x: sx, y: sy, sx, sy, tx, ty,
    age: 0, dur: 0.36,
    color,
    rgb,
    sprite: FW_SPRITES[color],
  });
  ensureFwLoop();
}

function fwLoop(now){
  fwRaf = requestAnimationFrame(fwLoop);

  if(!fwLast) fwLast = now;
  let dt = (now - fwLast) / 1000;
  fwLast = now;
  if(dt > 0.05) dt = 0.05;
  if(dt <= 0) dt = 0.016;

  const W = window.innerWidth, H = window.innerHeight;

  // 拖尾：destination-out 按比例擦除
  fwCtx.globalCompositeOperation = "destination-out";
  const fade = 1 - Math.pow(0.86, dt * 60);
  fwCtx.globalAlpha = fade;
  fwCtx.fillStyle = "#000";
  fwCtx.fillRect(0, 0, W, H);
  fwCtx.globalAlpha = 1;

  fwCtx.globalCompositeOperation = "lighter";

  for(let i = fwParticles.length - 1; i >= 0; i--){
    const p = fwParticles[i];

    if(p.type === "rocket"){
      p.age += dt;
      const u = Math.min(1, p.age / p.dur);
      const e = 1 - Math.pow(1 - u, 3);
      p.x = p.sx + (p.tx - p.sx) * e;
      p.y = p.sy + (p.ty - p.sy) * e;

      const size = 14;
      fwCtx.globalAlpha = 1;
      fwCtx.drawImage(p.sprite, p.x - size/2, p.y - size/2, size, size);

      if(u >= 1){
        explode(p.tx, p.ty, p.color, p.rgb);
        fwParticles.splice(i, 1);
      }
      continue;
    }

    if(p.type === "spark"){
      p.vx *= Math.pow(p.drag, dt);
      p.vy *= Math.pow(p.drag, dt);
      p.vy += p.gravity * dt;
      p.x += p.vx * dt;
      p.y += p.vy * dt;
      p.life -= p.decay * dt;
      if(p.life <= 0){ fwParticles.splice(i, 1); continue; }

      const flick = 0.72 + Math.sin(p.flicker + now * 0.008) * 0.28;
      const a = Math.max(0, p.life) * flick * (p.soft ? 0.38 : 1);
      const size = p.size * (0.55 + p.life * 0.7);
      fwCtx.globalAlpha = a;
      fwCtx.drawImage(p.sprite, p.x - size/2, p.y - size/2, size, size);
      continue;
    }

    if(p.type === "shockwave"){
      p.age += dt;
      const u = Math.min(1, p.age / p.dur);
      if(u >= 1){ fwParticles.splice(i, 1); continue; }
      const eased = 1 - Math.pow(1 - u, 2.2);
      const rad = p.maxR * eased;
      const a = (1 - u) * 0.55;
      const grd = fwCtx.createRadialGradient(p.x, p.y, Math.max(0, rad * 0.65), p.x, p.y, rad);
      grd.addColorStop(0,   `rgba(${p.rgb.r},${p.rgb.g},${p.rgb.b},0)`);
      grd.addColorStop(0.7, `rgba(${p.rgb.r},${p.rgb.g},${p.rgb.b},${a})`);
      grd.addColorStop(1,   `rgba(${p.rgb.r},${p.rgb.g},${p.rgb.b},0)`);
      fwCtx.globalAlpha = 1;
      fwCtx.fillStyle = grd;
      fwCtx.beginPath();
      fwCtx.arc(p.x, p.y, rad, 0, Math.PI * 2);
      fwCtx.fill();
      continue;
    }

    if(p.type === "flash"){
      p.age += dt;
      const u = Math.min(1, p.age / p.dur);
      if(u >= 1){ fwParticles.splice(i, 1); continue; }
      const rad = p.maxR * (0.3 + u * 0.9);
      const a = (1 - u) * 0.9;
      const grd = fwCtx.createRadialGradient(p.x, p.y, 0, p.x, p.y, rad);
      grd.addColorStop(0,   `rgba(255,255,255,${a})`);
      grd.addColorStop(0.4, `rgba(${p.rgb.r},${p.rgb.g},${p.rgb.b},${a * 0.5})`);
      grd.addColorStop(1,   `rgba(${p.rgb.r},${p.rgb.g},${p.rgb.b},0)`);
      fwCtx.globalAlpha = 1;
      fwCtx.fillStyle = grd;
      fwCtx.beginPath();
      fwCtx.arc(p.x, p.y, rad, 0, Math.PI * 2);
      fwCtx.fill();
      continue;
    }
  }

  fwCtx.globalAlpha = 1;
  fwCtx.globalCompositeOperation = "source-over";

  if(fwParticles.length === 0){
    fwIdle++;
    if(fwIdle > 30){
      fwCtx.clearRect(0, 0, W, H);
      cancelAnimationFrame(fwRaf);
      fwRaf = 0;
      fwLast = 0;
      fwIdle = 0;
    }
  } else {
    fwIdle = 0;
  }
}

function clearFireworks(){
  fwParticles.length = 0;
  if(fwRaf){ cancelAnimationFrame(fwRaf); fwRaf = 0; }
  fwLast = 0;
  fwIdle = 0;
  if(fwCtx) fwCtx.clearRect(0, 0, window.innerWidth, window.innerHeight);
}

/* ===== 里程碑弹窗 ===== */
function showMilestonePopup(count, info){
  const pop = document.createElement("div");
  pop.className = "milestone-pop";
  pop.innerHTML = `
    <div class="mp-card">
      <div class="mp-icon">🎆</div>
      <div class="mp-tier">第 ${info.tier} 档</div>
      <div class="mp-title">${esc(info.title)}</div>
      <div class="mp-msg">${esc(info.msg || "")}</div>
      <div class="mp-bar"><div class="mp-bar-fill"></div></div>
      <div class="mp-count">已掌握 ${count} 张</div>
    </div>`;
  document.body.appendChild(pop);
  requestAnimationFrame(() => {
    pop.classList.add("show");
    const fill = pop.querySelector(".mp-bar-fill");
    if(fill) fill.style.width = "100%";
  });
  const ttl = reduced ? 900 : 2600;
  setTimeout(() => {
    pop.classList.remove("show");
    setTimeout(() => pop.remove(), 340);
  }, ttl);
}

function triggerMilestone(count, anchorEl){
  const info = getStageInfo(count);
  const color = FW_COLORS[Math.floor(Math.random() * FW_COLORS.length)];
  launchFirework(color, anchorEl || masteredBtn);
  showMilestonePopup(count, info);
  updateStageBar();
}

/* ===== 渲染 ===== */
function clozeKey(card){
  let base = card.grammar.replace(/^～/,"").split(/[／\/]/)[0].trim();
  if(!base) return null;
  if(base.includes(" ")) base = base.split(/\s+/)[0];
  base = base.replace(/（.*?）/g,"").replace(/\(.*?\)/g,"").trim();
  return base || null;
}

function makeExample(card){
  const raw = card.example;
  const plain = `<div class="ej">${esc(raw)}</div><div class="ec">${esc(card.exampleCn)}</div>`;
  if(!state.cloze) return plain;
  const key = clozeKey(card);
  if(!key || !raw.includes(key)) return plain;
  const parts = raw.split(key);
  let html = "";
  parts.forEach((part, i) => {
    html += esc(part);
    if(i < parts.length - 1) html += `<span class="blank" data-blank="1">${esc(key)}</span>`;
  });
  return `<div class="ej">${html}</div><div class="ec">${esc(card.exampleCn)}</div><div class="blank-hint">点击划线处显示答案</div>`;
}

function renderFront(card){
  const m = !!state.mastered[card.id];
  return `<div><div class="g">${esc(card.grammar)}</div><div class="q">意思和接续？</div><div class="tags">${card.tags.map(t=>`<span class="tag">${esc(t)}</span>`).join("")}${m?'<span class="tag m">已掌握</span>':""}</div><div class="hint">${isMobile()?'轻点翻转 · 左右滑动切换':'点击卡片或按空格查看答案'}</div></div>`;
}

function renderBack(card){
  const m = !!state.mastered[card.id];
  let i = 0;
  const row = (label, inner) => `<div class="s reveal" style="--i:${i++}"><div class="sl">${label}</div>${inner}</div>`;
  return `<div>
    <h2 class="bt reveal" style="--i:${i++}">${esc(card.grammar)}</h2>
    ${row("意思", `<div class="sc">${esc(card.meaning)}</div>`)}
    ${row("接续", `<div class="sc">${esc(card.connection)}</div>`)}
    ${row("例句", makeExample(card))}
    ${row("辨析 / 真题关联", `<div class="sc">${esc(card.analysis)}</div>`)}
    ${row("频率", `<div class="sc">${esc(card.frequency)}</div>`)}
    ${row("记忆口诀", `<div class="sc mn">${esc(card.mnemonic)}</div>`)}
    <div class="tags reveal" style="--i:${i++}">${card.tags.map(t=>`<span class="tag">${esc(t)}</span>`).join("")}${m?'<span class="tag m">已掌握</span>':""}</div>
  </div>`;
}

const getById = id => cards.find(c => c.id === id);

function getFiltered(){
  const tag = state.filterTag, kw = state.keyword.trim().toLowerCase();
  return state.order.map(getById).filter(Boolean).filter(card=>{
    if(tag !== "全部" && !card.tags.includes(tag)) return false;
    if(!kw) return true;
    return [card.grammar,card.meaning,card.connection,card.example,card.exampleCn,card.analysis,card.frequency,card.mnemonic,card.tags.join(" ")].join(" ").toLowerCase().includes(kw);
  });
}
function getCurrent(list){ return list.length ? (list.find(c=>c.id===state.currentId) || list[0]) : null; }

function scrollToCardTop(){
  if(!isMobile()) return;
  const rect = sceneEl.getBoundingClientRect();
  if(rect.top >= 8) return;
  const vh = window.innerHeight;
  const top = rect.top + window.scrollY - 8;
  const max = Math.max(0, document.documentElement.scrollHeight - vh);
  const target = Math.min(Math.max(0, top), max);
  if(Math.abs(window.scrollY - target) < 2) return;
  window.scrollTo({ top: target, behavior: reduced ? "auto" : "smooth" });
}

let mobileEnterTimer = 0;

function playEnter(dir){
  if(reduced) return;
  if(isMobile()) playEnterMobile(dir);
  else playEnterDesktop(dir);
}

function playEnterMobile(dir){
  const el = cardInner;
  const fromX = dir > 0 ? 24 : -24;
  clearTimeout(mobileEnterTimer);
  el.style.transition = "none";
  el.style.transform = `translate3d(${fromX}px,0,0)`;
  el.style.opacity = "0";
  void el.offsetWidth;
  el.style.transition = "transform .26s cubic-bezier(.22,1,.36,1), opacity .26s ease";
  el.style.transform = "translate3d(0,0,0)";
  el.style.opacity = "1";
  mobileEnterTimer = setTimeout(()=>{
    el.style.transition = "";
    el.style.transform = "";
    el.style.opacity = "";
  }, 300);
}

function playEnterDesktop(dir){
  const x = dir > 0 ? 78 : -78;
  const ry = dir > 0 ? -9 : 9;
  tiltEl.style.transition = "none";
  tiltEl.style.transform = "";
  void tiltEl.offsetWidth;
  tiltEl.style.transition = "";
  tiltEl.animate(
    [{ transform:`translate3d(${x}px,0,0) rotateY(${ry}deg) scale(.94)` },
     { transform:"translate3d(0,0,0) rotateY(0deg) scale(1)" }],
    { duration:540, easing:"cubic-bezier(.22,1,.36,1)" }
  );
  sceneEl.animate([{ opacity:.25 }, { opacity:1 }], { duration:330, easing:"ease-out" });
}

function render(){
  const list = getFiltered(), card = getCurrent(list);
  if(!card){
    cardFront.innerHTML = `<div class="empty">没有匹配的卡片。<br>请换个关键词或重置筛选。</div>`;
    cardBack.innerHTML = `<div class="empty">没有匹配的卡片。</div>`;
    cardInner.classList.remove("flipped");
    countLabel.textContent = "共 0 张"; indexLabel.textContent = "0 / 0"; progressBar.style.width = "0%";
    updateStageBar();
    return;
  }
  state.currentId = card.id;
  cardFront.innerHTML = renderFront(card);
  cardBack.innerHTML = renderBack(card);
  cardInner.classList.toggle("flipped", state.flipped);
  const idx = list.findIndex(c=>c.id===card.id), total = list.length;
  const masteredInView = list.filter(c=>state.mastered[c.id]).length;
  countLabel.textContent = isMobile() ? `${total} 张 · 掌握 ${masteredInView}` : `筛选 ${total} 张 · 已掌握 ${masteredInView} 张`;
  indexLabel.textContent = `${idx+1} / ${total}`;
  progressBar.style.width = `${((idx+1)/total)*100}%`;
  updateStageBar();
  saveState();
}

function go(offset){
  const list = getFiltered(); if(!list.length) return;
  let idx = list.findIndex(c=>c.id===state.currentId); if(idx===-1) idx=0;
  const n = (idx+offset+list.length)%list.length;
  state.currentId = list[n].id;
  state.flipped = false;
  render();
  scrollToCardTop();
  playEnter(offset > 0 ? 1 : -1);
}
const nextCard = () => go(1), prevCard = () => go(-1);

function flip(){
  if(!getFiltered().length) return;
  state.flipped = !state.flipped;
  render();
}

function pulseGlow(type){
  if(reduced || !glowEl) return;
  glowEl.className = "glow";
  void glowEl.offsetWidth;
  glowEl.classList.add("run", type);
}

const CONFETTI_COLORS = ["#10b981","#34d399","#6ee7b7","#fbbf24","#f59e0b","#3b82f6","#a78bfa"];
function burstConfetti(anchor){
  if(reduced || !anchor || !Element.prototype.animate) return;
  const r = anchor.getBoundingClientRect();
  const cx = r.left + r.width / 2;
  const cy = r.top;
  const n = 22;
  for(let i = 0; i < n; i++){
    const p = document.createElement("i");
    p.className = "confetti";
    p.style.background = CONFETTI_COLORS[i % CONFETTI_COLORS.length];
    p.style.left = cx + "px";
    p.style.top = cy + "px";
    document.body.appendChild(p);

    const ang = -Math.PI / 2 + (Math.random() - 0.5) * Math.PI * 1.15;
    const dist = 60 + Math.random() * 95;
    const dx = Math.cos(ang) * dist;
    const dy = Math.sin(ang) * dist;
    const rot = (Math.random() * 720 - 360) | 0;

    const anim = p.animate(
      [
        { transform:"translate(-50%,-50%) rotate(0deg) scale(1)", opacity:1 },
        { transform:`translate(calc(-50% + ${dx}px), calc(-50% + ${dy + 55}px)) rotate(${rot}deg) scale(.35)`, opacity:0 }
      ],
      { duration: 680 + Math.random() * 420, easing:"cubic-bezier(.16,.75,.3,1)" }
    );
    anim.onfinish = () => p.remove();
    anim.oncancel = () => p.remove();
  }
}

function markMastered(){
  const c = getCurrent(getFiltered()); if(!c) return;
  const wasMastered = !!state.mastered[c.id];
  const before = countMastered();
  state.mastered[c.id] = true;
  const after = countMastered();
  render();
  pulseGlow("good");
  burstConfetti(masteredBtn);
  toast(`已掌握：${c.grammar}`);

  if(!wasMastered && after > before){
    if(after >= 10 && after % 10 === 0){
      triggerMilestone(after, masteredBtn);
    } else {
      const remain = 10 - (after % 10);
      showCapsule(remain);
    }
  }

  setTimeout(()=>{ nextCard(); }, reduced ? 120 : 620);
}

function markUnknown(){
  const c = getCurrent(getFiltered()); if(!c) return;
  delete state.mastered[c.id];
  render();
  pulseGlow("bad");
  toast(`未掌握：${c.grammar}`);
}
function shuffle(){
  const ids = cards.map(c=>c.id);
  for(let i=ids.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); [ids[i],ids[j]]=[ids[j],ids[i]]; }
  state.order = ids; state.flipped = false; render(); scrollToCardTop(); playEnter(1); toast("已打乱顺序");
}
function resetAll(){
  if(!confirm("确定要清空筛选、排序和掌握标记吗？")) return;
  state.filterTag="全部"; state.keyword=""; state.order=cards.map(c=>c.id);
  state.currentId=cards[0].id; state.flipped=false; state.mastered={}; state.cloze=true;
  tagFilterEl.value="全部"; searchInput.value=""; clozeToggle.checked=true;
  try{ localStorage.removeItem(STORAGE_KEY); }catch(e){}
  clearFireworks();
  render(); scrollToCardTop(); toast("已重置");
}

function toast(msg){
  toastEl.textContent = msg;
  toastEl.classList.add("show");
  clearTimeout(toast._t);
  toast._t = setTimeout(()=>toastEl.classList.remove("show"), 1500);
}
function saveState(){
  try{
    localStorage.setItem(STORAGE_KEY, JSON.stringify({
      filterTag:state.filterTag, keyword:state.keyword, order:state.order,
      currentId:state.currentId, mastered:state.mastered, cloze:state.cloze
    }));
  }catch(e){}
}
function loadState(){
  try{
    const raw = localStorage.getItem(STORAGE_KEY); if(!raw) return;
    const d = JSON.parse(raw); if(!d || typeof d!=="object") return;
    state.filterTag = d.filterTag || "全部";
    state.keyword = d.keyword || "";
    state.mastered = d.mastered || {};
    if(typeof d.cloze === "boolean") state.cloze = d.cloze;
    if(Array.isArray(d.order)){
      const known = new Set(cards.map(c=>c.id));
      const kept = d.order.filter(id=>known.has(id));
      const missing = cards.map(c=>c.id).filter(id=>!kept.includes(id));
      state.order = [...kept, ...missing];
    }
    if(d.currentId && cards.some(c=>c.id===d.currentId)) state.currentId = d.currentId;
  }catch(e){}
}

/* 桌面端 3D 倾斜 */
const MAX_TILT = 7;
let tiltPending = null, tiltRaf = 0;

function applyTilt(){
  tiltRaf = 0;
  if(!tiltPending) return;
  const { rx, ry } = tiltPending;
  tiltPending = null;
  tiltEl.style.transform = `rotateX(${rx.toFixed(2)}deg) rotateY(${ry.toFixed(2)}deg)`;
}
function scheduleTilt(rx, ry){
  tiltPending = { rx, ry };
  if(tiltRaf) return;
  tiltRaf = requestAnimationFrame(applyTilt);
}
function resetTilt(){
  tiltPending = null;
  if(tiltRaf){ cancelAnimationFrame(tiltRaf); tiltRaf = 0; }
  tiltEl.style.transition = "transform .8s cubic-bezier(.34,1.45,.64,1)";
  tiltEl.style.transform = "rotateX(0deg) rotateY(0deg)";
}

sceneEl.addEventListener("pointermove", (e)=>{
  if(reduced || isMobile()) return;
  if(e.pointerType === "touch") return;
  const r = sceneEl.getBoundingClientRect();
  if(!r.width || !r.height) return;
  const px = (e.clientX - r.left) / r.width - 0.5;
  const py = (e.clientY - r.top) / r.height - 0.5;
  tiltEl.style.transition = "none";
  scheduleTilt(py * MAX_TILT * 2, -px * MAX_TILT * 2);
}, { passive: true });

sceneEl.addEventListener("pointerleave", ()=>{
  if(reduced || isMobile()) return;
  resetTilt();
});

document.addEventListener("pointerdown", (e)=>{
  if(reduced) return;
  const btn = e.target.closest("button");
  if(!btn) return;
  const r = btn.getBoundingClientRect();
  const size = Math.max(r.width, r.height) * 1.7;
  const s = document.createElement("span");
  s.className = "ripple";
  s.style.width = s.style.height = size + "px";
  s.style.left = (e.clientX - r.left - size / 2) + "px";
  s.style.top = (e.clientY - r.top - size / 2) + "px";
  btn.appendChild(s);
  s.addEventListener("animationend", ()=> s.remove(), { once:true });
});

cardBack.addEventListener("click", (e)=>{
  const blank = e.target.closest(".blank");
  if(!blank) return;
  e.stopPropagation();
  if(blank.classList.contains("revealed")) return;
  blank.classList.add("revealed");
});

cardInner.addEventListener("click", (e)=>{
  if(isMobile()) return;
  if(e.target.closest(".blank")) return;
  flip();
});

let swipeToken = 0;

function resetScene(animated){
  if(animated){
    sceneEl.style.transition = "transform .18s cubic-bezier(.2,.8,.2,1)";
    sceneEl.style.transform = "translate3d(0,0,0)";
    setTimeout(()=>{ sceneEl.style.transition = ""; }, 200);
  } else {
    sceneEl.style.transition = "";
    sceneEl.style.transform = "";
  }
}

function performSwipe(dir){
  if(reduced){
    if(dir === "left") nextCard(); else prevCard();
    return;
  }
  const token = ++swipeToken;
  const outX = dir === "left" ? -window.innerWidth * 0.6 : window.innerWidth * 0.6;

  sceneEl.style.transition = "transform .18s cubic-bezier(.4,0,.7,1), opacity .18s ease-out";
  sceneEl.style.transform = `translate3d(${outX}px,0,0)`;
  sceneEl.style.opacity = "0";

  setTimeout(()=>{
    if(token !== swipeToken) return;
    sceneEl.style.transition = "none";
    sceneEl.style.transform = "translate3d(0,0,0)";
    if(dir === "left") nextCard(); else prevCard();
    sceneEl.style.opacity = "1";
    sceneEl.style.transition = "";
    sceneEl.style.transform = "";
    sceneEl.style.opacity = "";
  }, 180);
}

let gesture = null;

cardInner.addEventListener("pointerdown", (e)=>{
  if(!isMobile() || e.pointerType === "mouse") return;
  if(e.target.closest(".blank")) return;
  gesture = { x: e.clientX, y: e.clientY, t: Date.now(), locked: null };
}, { passive: true });

cardInner.addEventListener("pointermove", (e)=>{
  if(!gesture) return;
  const dx = e.clientX - gesture.x, dy = e.clientY - gesture.y;
  if(!gesture.locked){
    if(Math.abs(dx) > 8 || Math.abs(dy) > 8){
      gesture.locked = Math.abs(dx) > Math.abs(dy) ? "h" : "v";
    }
  }
  if(gesture.locked === "h"){
    const damp = Math.max(-90, Math.min(90, dx * 0.4));
    sceneEl.style.transition = "none";
    sceneEl.style.transform = `translate3d(${damp}px,0,0)`;
  }
}, { passive: true });

cardInner.addEventListener("pointerup", (e)=>{
  if(!isMobile() || e.pointerType === "mouse") return;
  if(!gesture) return;
  const dx = e.clientX - gesture.x, dy = e.clientY - gesture.y;
  const dt = Date.now() - gesture.t;
  const g = gesture; gesture = null;

  if(Math.abs(dx) > 60 && Math.abs(dx) > Math.abs(dy) * 1.2){
    performSwipe(dx < 0 ? "left" : "right");
    return;
  }

  if(g.locked === "v"){
    resetScene(true);
    return;
  }

  if(Math.abs(dx) < 10 && Math.abs(dy) < 10 && dt < 500){
    resetScene(true);
    flip();
    return;
  }

  resetScene(true);
});

cardInner.addEventListener("pointercancel", ()=>{
  gesture = null;
  resetScene(true);
});

nextBtn.addEventListener("click", ()=>{ resetScene(false); nextCard(); });
prevBtn.addEventListener("click", ()=>{ resetScene(false); prevCard(); });
flipBtn.addEventListener("click", flip);
masteredBtn.addEventListener("click", markMastered);
unknownBtn.addEventListener("click", markUnknown);
shuffleBtn.addEventListener("click", shuffle);
resetBtn.addEventListener("click", resetAll);

tagFilterEl.addEventListener("change", ()=>{ state.filterTag = tagFilterEl.value; state.flipped = false; render(); scrollToCardTop(); });
clozeToggle.addEventListener("change", ()=>{ state.cloze = clozeToggle.checked; render(); toast(state.cloze ? "挖空已开启" : "挖空已关闭"); });

let st = null;
searchInput.addEventListener("input", ()=>{
  clearTimeout(st);
  st = setTimeout(()=>{ state.keyword = searchInput.value; state.flipped = false; render(); scrollToCardTop(); }, 140);
});

document.addEventListener("keydown", (e)=>{
  const t = (document.activeElement && document.activeElement.tagName) || "";
  if(t==="INPUT"||t==="SELECT"||t==="TEXTAREA") return;
  switch(e.key){
    case "ArrowRight": e.preventDefault(); resetScene(false); nextCard(); break;
    case "ArrowLeft": e.preventDefault(); resetScene(false); prevCard(); break;
    case " ": case "Enter": e.preventDefault(); flip(); break;
    case "m": case "M": e.preventDefault(); markMastered(); break;
    case "u": case "U": e.preventDefault(); markUnknown(); break;
  }
});

window.addEventListener("resize", ()=>{
  resetScene(false);
  resetTilt();
  resizeFwCanvas();
  clearFireworks();
});

/* 启动 */
initFireworkCanvas();
loadState();
tagFilterEl.value = state.filterTag;
searchInput.value = state.keyword;
clozeToggle.checked = state.cloze;
render();
</script>
</body>
</html>
