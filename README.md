<!DOCTYPE html>
<html lang="zh-Hant" data-theme="dark">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="飲控分析">
<meta name="theme-color" content="#0E0D0B" id="meta-theme">
<title>飲控分析 · 健康連動</title>
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' rx='24' fill='%230E0D0B'/%3E%3Ccircle cx='50' cy='50' r='31' fill='none' stroke='%23292620' stroke-width='10'/%3E%3Ccircle cx='50' cy='50' r='31' fill='none' stroke='%234CD99A' stroke-width='10' stroke-linecap='round' stroke-dasharray='145 200' transform='rotate(-90 50 50)'/%3E%3Ccircle cx='50' cy='50' r='9' fill='%23DFC287'/%3E%3C/svg%3E">
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Crect width='180' height='180' rx='40' fill='%230E0D0B'/%3E%3Ccircle cx='90' cy='90' r='56' fill='none' stroke='%23292620' stroke-width='16'/%3E%3Ccircle cx='90' cy='90' r='56' fill='none' stroke='%234CD99A' stroke-width='16' stroke-linecap='round' stroke-dasharray='260 360' transform='rotate(-90 90 90)'/%3E%3Ccircle cx='90' cy='90' r='16' fill='%23DFC287'/%3E%3C/svg%3E">
<style>
:root{
  --bg:#0E0D0B;--card:#191815;--card2:#22201C;--line:rgba(255,248,230,.08);
  --text:#F5F1E8;--muted:#9A9488;--dim:#645F55;
  --gold:#DFC287;--gold-ink:#14120E;--gold-soft:rgba(223,194,135,.15);
  --mint:#4CD99A;--mint-soft:rgba(76,217,154,.14);
  --amber:#FF9F38;--amber-soft:rgba(255,159,56,.15);
  --purple:#A78BFA;--deep:#4F7CF7;--core:#38BDF8;
  --danger:#F26D6D;--danger-soft:rgba(242,109,109,.15);
  --track:#2B2822;--nav-bg:rgba(16,15,12,.92);--shadow:0 10px 30px rgba(0,0,0,.45);
}
[data-theme="light"]{
  --bg:#F5F2EB;--card:#FFFFFF;--card2:#EFEBE2;--line:rgba(28,25,20,.09);
  --text:#1D1B17;--muted:#6C6558;--dim:#9E9689;
  --gold:#C59B42;--gold-ink:#FFFFFF;--gold-soft:rgba(197,155,66,.15);
  --mint:#1FA671;--mint-soft:rgba(31,166,113,.13);
  --amber:#E07B12;--amber-soft:rgba(224,123,18,.13);
  --purple:#7C5CE0;--deep:#3B63D6;--core:#0E94CE;
  --danger:#D94848;--danger-soft:rgba(217,72,72,.12);
  --track:#E5E0D5;--nav-bg:rgba(252,250,245,.94);--shadow:0 10px 28px rgba(29,27,23,.12);
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;padding:0;background:var(--bg);color:var(--text);font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","PingFang TC","Noto Sans TC",sans-serif;overscroll-behavior-y:none}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;border:0;background:none;padding:0}
input,select,textarea{background:var(--card2);border:1px solid var(--line);border-radius:12px;padding:10px 12px;width:100%;outline:none;font-size:14px}
input:focus,select:focus,textarea:focus{border-color:var(--gold)}
.hidden{display:none!important}
.app{max-width:480px;margin:0 auto;min-height:100dvh;position:relative;padding-top:env(safe-area-inset-top)}
.topbar{position:sticky;top:0;z-index:20;display:flex;align-items:center;justify-content:space-between;padding:12px 16px 10px;background:color-mix(in srgb,var(--bg) 88%,transparent);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px)}
.icon-btn{width:38px;height:38px;border-radius:50%;background:var(--card);border:1px solid var(--line);display:flex;align-items:center;justify-content:center;color:var(--text);font-size:16px;transition:transform .12s}
.icon-btn:active{transform:scale(.93)}
.top-right{display:flex;gap:8px;align-items:center}
.top-center{text-align:center;line-height:1.25}
.top-title{font-size:17px;font-weight:700;letter-spacing:.3px}
.top-sub{font-size:12px;color:var(--muted);margin-top:2px}
main{padding:4px 16px calc(158px + env(safe-area-inset-bottom))}
.card{background:var(--card);border:1px solid var(--line);border-radius:22px;padding:16px;margin-bottom:12px}
.hero{padding:18px 16px 16px;text-align:center}
.ring-wrap{position:relative;width:208px;height:208px;margin:0 auto}
.ring-wrap svg{width:100%;height:100%;display:block}
.ring-center{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;pointer-events:none}
.ring-kicker{font-size:13px;color:var(--muted);margin-bottom:2px}
.ring-val{font-size:44px;font-weight:800;letter-spacing:-1px;line-height:1.08;color:var(--mint)}
.ring-val.over{color:var(--danger)}
.ring-unit{font-size:12px;color:var(--muted);margin-top:4px}
.status-pill{display:inline-flex;align-items:center;gap:6px;margin:10px auto 14px;padding:7px 14px;border-radius:999px;background:var(--card2);border:1px solid var(--line);font-size:12.5px;color:var(--text)}
.status-pill.warn{background:var(--amber-soft);color:var(--amber);border-color:transparent}
.status-pill.over{background:var(--danger-soft);color:var(--danger);border-color:transparent}
.hero-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;border-top:1px solid var(--line);padding-top:14px}
.stat-num{font-size:21px;font-weight:700;letter-spacing:-.3px}
.stat-lbl{font-size:11.5px;color:var(--muted);margin-top:2px}
.row-between{display:flex;align-items:center;justify-content:space-between;gap:8px}
.card-title{font-size:15px;font-weight:700;display:flex;align-items:center;gap:7px}
.badge{font-size:11px;padding:3px 8px;border-radius:999px;background:var(--gold-soft);color:var(--gold);font-weight:600;white-space:nowrap}
.badge.mint{background:var(--mint-soft);color:var(--mint)}
.badge.amber{background:var(--amber-soft);color:var(--amber)}
.badge.danger{background:var(--danger-soft);color:var(--danger)}
.macro-list{margin-top:12px;display:flex;flex-direction:column;gap:11px}
.macro-head{display:flex;justify-content:space-between;font-size:13px;margin-bottom:5px}
.macro-head span:first-child{color:var(--muted)}
.macro-val{font-weight:600;font-variant-numeric:tabular-nums}
.delta-tag{font-size:11px;margin-left:5px;font-weight:600}
.delta-tag.up{color:var(--mint)}
.delta-tag.down{color:var(--amber)}
.bar-track{height:6px;border-radius:999px;background:var(--track);overflow:hidden}
.bar-fill{height:100%;border-radius:999px;background:var(--gold);transition:width .35s ease}
.bar-fill.p{background:var(--mint)}.bar-fill.f{background:var(--amber)}.bar-fill.c{background:var(--gold)}.bar-fill.over{background:var(--danger)}
.dyn-meta{margin-top:12px;padding-top:10px;border-top:1px solid var(--line);font-size:11.5px;color:var(--muted);display:flex;flex-wrap:wrap;gap:6px 10px;align-items:center}
.sim-strip{display:flex;gap:6px;overflow-x:auto;margin-top:10px;padding-bottom:2px;scrollbar-width:none}
.sim-strip::-webkit-scrollbar{display:none}
.chip{flex:0 0 auto;font-size:11.5px;padding:6px 10px;border-radius:999px;background:var(--card2);border:1px solid var(--line);color:var(--muted);transition:all .15s}
.chip.active,.chip:active{background:var(--gold-soft);border-color:var(--gold);color:var(--gold)}
.pair-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:12px}
.pair-grid .card{margin-bottom:0;padding:14px 16px}
.mini-lbl{font-size:12px;color:var(--muted);display:flex;align-items:center;gap:5px}
.mini-big{font-size:28px;font-weight:800;margin-top:6px;letter-spacing:-.5px;font-variant-numeric:tabular-nums}
.mini-unit{font-size:13px;font-weight:500;color:var(--muted);margin-left:3px}
.mini-sub{font-size:11px;color:var(--dim);margin-top:2px}
.sec-head{display:flex;justify-content:space-between;align-items:center;margin:16px 4px 10px}
.sec-title{font-size:15px;font-weight:700}
.sec-count{font-size:12px;color:var(--muted)}
.metric-row{display:flex;align-items:center;justify-content:space-between;gap:10px;margin-top:8px}
.metric-big{font-size:24px;font-weight:800;font-variant-numeric:tabular-nums}
.metric-note{font-size:12px;color:var(--muted);margin-left:4px;font-weight:400}
.sleep-legend{font-size:11.5px;color:var(--muted);margin-top:3px}
.sleep-bar{display:flex;height:10px;border-radius:999px;overflow:hidden;background:var(--track);margin-top:12px;gap:2px}
.sleep-seg{height:100%;border-radius:4px}
.log-card{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:13px 14px;background:var(--card);border:1px solid var(--line);border-radius:18px;margin-bottom:9px}
.log-name{font-size:14px;font-weight:600;display:flex;align-items:center;gap:6px;flex-wrap:wrap}
.log-sub{font-size:11.5px;color:var(--muted);margin-top:3px}
.log-kcal{font-size:16px;font-weight:700;color:var(--gold);white-space:nowrap;text-align:right}
.empty-box{border:1px dashed var(--line);border-radius:18px;padding:22px 16px;text-align:center;color:var(--muted);font-size:13.5px;background:color-mix(in srgb,var(--card) 60%,transparent)}
.fab-snap{position:fixed;left:16px;right:16px;bottom:calc(74px + env(safe-area-inset-bottom));max-width:448px;margin:0 auto;z-index:28;height:50px;border-radius:999px;background:var(--gold);color:var(--gold-ink);font-size:16px;font-weight:800;display:flex;align-items:center;justify-content:center;gap:8px;box-shadow:var(--shadow);letter-spacing:.4px;transition:transform .12s}
.fab-snap:active{transform:scale(.97)}
.bottom-nav{position:fixed;left:0;right:0;bottom:0;z-index:30;background:var(--nav-bg);border-top:1px solid var(--line);backdrop-filter:blur(16px);-webkit-backdrop-filter:blur(16px);padding:8px 8px calc(8px + env(safe-area-inset-bottom))}
.nav-inner{max-width:480px;margin:0 auto;display:grid;grid-template-columns:repeat(5,1fr);align-items:center}
.nav-btn{display:flex;flex-direction:column;align-items:center;gap:3px;font-size:10.5px;color:var(--muted);padding:4px 0}
.nav-btn svg{width:22px;height:22px}
.nav-btn.active{color:var(--gold);font-weight:700}
.nav-plus{width:44px;height:44px;border-radius:50%;background:var(--gold);color:var(--gold-ink);display:flex;align-items:center;justify-content:center;margin:0 auto;box-shadow:0 4px 14px rgba(223,194,135,.35)}
.seg{display:grid;grid-template-columns:repeat(3,1fr);gap:4px;background:var(--card2);padding:4px;border-radius:14px;margin-bottom:12px}
.seg.two{grid-template-columns:1fr 1fr}
.seg button{padding:8px 6px;border-radius:10px;font-size:13px;font-weight:600;color:var(--muted)}
.seg button.active{background:var(--card);color:var(--text);box-shadow:0 2px 6px rgba(0,0,0,.2)}
.btn{display:inline-flex;align-items:center;justify-content:center;gap:6px;padding:11px 14px;border-radius:14px;background:var(--gold);color:var(--gold-ink);font-weight:700;font-size:14px;width:100%}
.btn.sec{background:var(--card2);color:var(--text);border:1px solid var(--line)}
.btn.mint{background:var(--mint);color:#0B1F16}
.btn.danger{background:var(--danger-soft);color:var(--danger)}
.btn.sm{padding:8px 11px;font-size:12.5px;width:auto;border-radius:10px}
.btn:disabled{opacity:.5}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:8px}
.field label{display:block;font-size:11.5px;color:var(--muted);margin:0 0 4px 2px}
.hint{font-size:12px;color:var(--muted);line-height:1.5;margin:6px 0 0}
.code-box{background:var(--card2);border:1px solid var(--line);border-radius:12px;padding:10px;font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:11px;word-break:break-all;color:var(--gold);margin:8px 0;max-height:92px;overflow:auto}
.food-item{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:11px 0;border-bottom:1px solid var(--line)}
.food-item:last-child{border-bottom:0}
.stage-item{background:var(--card2);border:1px solid var(--line);border-radius:14px;padding:11px;margin-bottom:8px}
.mult-row{display:flex;gap:6px;margin-top:8px;flex-wrap:wrap;align-items:center}
.preview-img{width:100%;max-height:220px;object-fit:cover;border-radius:14px;margin:10px 0;border:1px solid var(--line)}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:6px;text-align:center;margin-top:10px}
.cal-cell{padding:7px 2px;border-radius:10px;font-size:12px;color:var(--muted);position:relative}
.cal-cell.head{font-size:10.5px;color:var(--dim);padding:2px}
.cal-cell.today{border:1px solid var(--gold);color:var(--text);font-weight:700}
.cal-cell.sel{background:var(--gold);color:var(--gold-ink);font-weight:800}
.cal-dot{width:5px;height:5px;border-radius:50%;margin:3px auto 0;background:transparent}
.cal-dot.ok{background:var(--mint)}.cal-dot.over{background:var(--danger)}.cal-dot.log{background:var(--amber)}
.modal{position:fixed;inset:0;z-index:60;background:rgba(0,0,0,.64);display:flex;align-items:flex-end;justify-content:center;backdrop-filter:blur(4px);-webkit-backdrop-filter:blur(4px)}
.sheet{background:var(--bg);border-top:1px solid var(--line);border-radius:24px 24px 0 0;width:100%;max-width:480px;max-height:90dvh;overflow-y:auto;padding:16px 16px calc(22px + env(safe-area-inset-bottom))}
.sheet-handle{width:38px;height:4px;border-radius:99px;background:var(--dim);opacity:.5;margin:0 auto 12px}
.toast{position:fixed;left:50%;bottom:calc(136px + env(safe-area-inset-bottom));transform:translateX(-50%) translateY(16px);background:var(--card2);color:var(--text);border:1px solid var(--gold);padding:10px 16px;border-radius:999px;font-size:12.5px;z-index:90;opacity:0;pointer-events:none;transition:all .22s;max-width:92vw;text-align:center;box-shadow:var(--shadow)}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
.toggle{position:relative;width:44px;height:25px;flex:0 0 auto;border-radius:999px;background:var(--track);transition:background .2s}
.toggle::after{content:"";position:absolute;top:3px;left:3px;width:19px;height:19px;border-radius:50%;background:#fff;transition:transform .2s}
.toggle.on{background:var(--mint)}
.toggle.on::after{transform:translateX(19px)}
.prog-wrap{height:6px;border-radius:999px;background:var(--track);overflow:hidden;margin-top:8px}
.prog-bar{height:100%;background:var(--mint);width:0;transition:width .15s}
</style>
</head>
<body>
<div class="app">
  <header class="topbar">
    <button class="icon-btn" id="btn-theme" title="切換淺色/深色">☾</button>
    <div class="top-center">
      <div class="top-title" id="hdr-title">今天</div>
      <div class="top-sub" id="hdr-sub"></div>
    </div>
    <div class="top-right">
      <button class="icon-btn" id="btn-cal" title="選擇日期">📅</button>
      <button class="icon-btn" id="btn-top-add" title="快速新增">＋</button>
    </div>
  </header>

  <main>
    <section id="view-today"></section>
    <section id="view-trends" class="hidden"></section>
    <section id="view-foods" class="hidden"></section>
    <section id="view-settings" class="hidden"></section>
  </main>
</div>

<button class="fab-snap" id="fab-snap">
  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
  飯前一拍
</button>

<nav class="bottom-nav">
  <div class="nav-inner">
    <button class="nav-btn active" data-tab="today">
      <svg viewBox="0 0 24 24" fill="currentColor"><path d="M12 3 3 10.5V20a1 1 0 0 0 1 1h5v-6h6v6h5a1 1 0 0 0 1-1v-9.5L12 3z"/></svg>
      <span>今天</span>
    </button>
    <button class="nav-btn" data-tab="trends">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><path d="M3 17l6-6 4 4 8-8"/><path d="M14 7h7v7"/></svg>
      <span>趨勢</span>
    </button>
    <button class="nav-plus" id="btn-nav-plus" title="記飲食">
      <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg>
    </button>
    <button class="nav-btn" data-tab="foods">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><path d="M4 6h16M4 12h16M4 18h10"/></svg>
      <span>飲食庫</span>
    </button>
    <button class="nav-btn" data-tab="settings">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 1 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 1 1-4 0v-.09a1.65 1.65 0 0 0-1-1.51 1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 1 1-2.83-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 1 1 0-4h.09a1.65 1.65 0 0 0 1.51-1 1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 1 1 2.83-2.83l.06.06a1.65 1.65 0 0 0 1.82.33h.01a1.65 1.65 0 0 0 1-1.51V3a2 2 0 1 1 4 0v.09a1.65 1.65 0 0 0 1 1.51h.01a1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 1 1 2.83 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82v.01a1.65 1.65 0 0 0 1.51 1H21a2 2 0 1 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
      <span>設定</span>
    </button>
  </div>
</nav>

<div id="modal-root"></div>
<div class="toast" id="toast"></div>

<script>
(() => {
'use strict';

const STORE_KEY = 'diet_health_app_v3';
const WEEK_CH = ['日','一','二','三','四','五','六'];

const BASE_FOODS = [
  {id:'f1',name:'水煮蛋',unit:'顆',g:55,kcal:78,p:6.3,f:5.3,c:0.6,st:0},
  {id:'f2',name:'茶葉蛋',unit:'顆',g:55,kcal:75,p:6.5,f:4.9,c:0.8,st:0},
  {id:'f3',name:'荷包蛋(少油)',unit:'顆',g:55,kcal:105,p:6.3,f:8.5,c:0.6,st:0},
  {id:'f4',name:'無糖黑咖啡',unit:'杯',g:350,kcal:5,p:0.3,f:0,c:0.8,st:0},
  {id:'f5',name:'無糖綠茶',unit:'杯',g:500,kcal:0,p:0,f:0,c:0,st:0},
  {id:'f6',name:'無糖豆漿',unit:'瓶',g:400,kcal:140,p:14.4,f:6.4,c:6,st:0},
  {id:'f7',name:'無糖拿鐵(中)',unit:'杯',g:360,kcal:135,p:7.5,f:7.2,c:10,st:0},
  {id:'f8',name:'香蕉(中)',unit:'根',g:115,kcal:105,p:1.3,f:0.3,c:27,st:1},
  {id:'f9',name:'烤地瓜(中)',unit:'條',g:150,kcal:185,p:2.5,f:0.4,c:43,st:1},
  {id:'f10',name:'蒸地瓜(小)',unit:'條',g:100,kcal:124,p:1.8,f:0.3,c:29,st:1},
  {id:'f11',name:'綜合堅果(無調味)',unit:'份',g:25,kcal:152,p:4.8,f:13.2,c:4.8,st:0},
  {id:'f12',name:'舒肥雞胸肉',unit:'份',g:100,kcal:115,p:23,f:1.8,c:0.5,st:0},
  {id:'f13',name:'雞胸肉(超商單包)',unit:'包',g:120,kcal:138,p:26,f:2.4,c:1.5,st:0},
  {id:'f14',name:'烤雞腿排(去皮)',unit:'片',g:130,kcal:205,p:28,f:9.5,c:1,st:0},
  {id:'f15',name:'滷雞腿(去皮)',unit:'支',g:140,kcal:225,p:29,f:11,c:2,st:0},
  {id:'f16',name:'鹽水雞胸',unit:'份',g:120,kcal:155,p:28,f:4.2,c:1,st:0},
  {id:'f17',name:'鮭魚排(煎/烤)',unit:'份',g:120,kcal:240,p:24,f:16,c:0,st:0},
  {id:'f18',name:'鯖魚(烤)',unit:'片',g:120,kcal:258,p:23,f:18,c:0,st:0},
  {id:'f19',name:'燙白蝦(去殼)',unit:'份',g:100,kcal:99,p:21,f:1.2,c:0.2,st:0},
  {id:'f20',name:'板腱牛排(烤)',unit:'份',g:150,kcal:265,p:31,f:15,c:0,st:0},
  {id:'f21',name:'涮牛肉片(低脂)',unit:'份',g:100,kcal:175,p:21,f:10,c:0,st:0},
  {id:'f22',name:'涮豬里肌肉片',unit:'份',g:100,kcal:145,p:21.5,f:6,c:0,st:0},
  {id:'f23',name:'毛豆莢(無鹽)',unit:'份',g:100,kcal:125,p:11.5,f:5,c:9.5,st:0},
  {id:'f24',name:'嫩豆腐',unit:'盒',g:300,kcal:153,p:15.3,f:8.1,c:4.8,st:0},
  {id:'f25',name:'板豆腐',unit:'塊',g:100,kcal:88,p:8.5,f:4.8,c:2.7,st:0},
  {id:'f26',name:'豆干(滷)',unit:'份',g:100,kcal:185,p:18,f:10.5,c:4.5,st:0},
  {id:'f27',name:'燙青菜(少油)',unit:'份',g:150,kcal:65,p:3,f:3.5,c:6,st:0},
  {id:'f28',name:'四季沙拉(無醬)',unit:'份',g:120,kcal:30,p:1.8,f:0.4,c:5.5,st:0},
  {id:'f29',name:'花椰菜(燙)',unit:'份',g:150,kcal:45,p:3.8,f:0.4,c:8,st:0},
  {id:'f30',name:'小黃瓜',unit:'條',g:100,kcal:16,p:0.8,f:0.2,c:3.2,st:0},
  {id:'f31',name:'牛番茄',unit:'顆',g:150,kcal:28,p:1.3,f:0.3,c:6,st:0},
  {id:'f32',name:'白飯',unit:'碗',g:160,kcal:230,p:4.2,f:0.5,c:51,st:1},
  {id:'f33',name:'糙米飯',unit:'碗',g:160,kcal:218,p:4.6,f:1.6,c:46,st:1},
  {id:'f34',name:'紫米飯',unit:'碗',g:160,kcal:224,p:4.8,f:1.5,c:47,st:1},
  {id:'f35',name:'燕麥片(乾)',unit:'份',g:40,kcal:152,p:5.4,f:2.6,c:27,st:1},
  {id:'f36',name:'全麥吐司',unit:'片',g:38,kcal:98,p:4,f:1.6,c:17,st:1},
  {id:'f37',name:'BLT烤雞堡(去醬)',unit:'顆',g:220,kcal:345,p:27,f:10.5,c:34,st:1},
  {id:'f38',name:'BLT安格斯牛堡(去醬)',unit:'顆',g:240,kcal:435,p:28,f:21,c:33,st:1},
  {id:'f39',name:'炭燒醬烤雞腿堡',unit:'顆',g:210,kcal:380,p:23,f:15,c:38,st:1},
  {id:'f40',name:'鮪魚御飯糰',unit:'顆',g:105,kcal:205,p:6.5,f:5.5,c:32,st:1},
  {id:'f41',name:'鮭魚御飯糰',unit:'顆',g:105,kcal:195,p:6.2,f:3.5,c:34,st:1},
  {id:'f42',name:'無糖希臘式優格',unit:'份',g:100,kcal:96,p:8.5,f:5,c:4.2,st:0},
  {id:'f43',name:'乳清蛋白(一份)',unit:'匙',g:32,kcal:125,p:24,f:1.8,c:3,st:0},
  {id:'f44',name:'蘋果(中)',unit:'顆',g:180,kcal:95,p:0.5,f:0.3,c:25,st:0},
  {id:'f45',name:'芭樂(去籽)',unit:'顆',g:200,kcal:76,p:1.8,f:0.6,c:18,st:0},
  {id:'f46',name:'奇異果',unit:'顆',g:80,kcal:48,p:0.9,f:0.4,c:11,st:0},
  {id:'f47',name:'味噌湯',unit:'碗',g:250,kcal:52,p:3.5,f:1.8,c:5.5,st:0},
  {id:'f48',name:'蛋花湯',unit:'碗',g:250,kcal:68,p:4.5,f:3.8,c:3.5,st:0},
  {id:'f49',name:'燙菇類綜合',unit:'份',g:120,kcal:38,p:3.2,f:0.4,c:6.5,st:0},
  {id:'f50',name:'滷海帶',unit:'份',g:80,kcal:28,p:1.2,f:0.3,c:5.8,st:0},
  {id:'f51',name:'烤玉米筍',unit:'份',g:100,kcal:36,p:2.6,f:0.4,c:6.8,st:0},
  {id:'f52',name:'健康餐盒(雞胸少飯)',unit:'盒',g:420,kcal:460,p:38,f:10,c:52,st:1}
];

function pad(n){return String(n).padStart(2,'0');}
function fmtDate(d){return `${d.getFullYear()}-${pad(d.getMonth()+1)}-${pad(d.getDate())}`;}
function todayStr(){return fmtDate(new Date());}
function shiftDate(ds,delta){const [y,m,d]=ds.split('-').map(Number);const dt=new Date(y,m-1,d+delta);return fmtDate(dt);}
function dateLabel(ds){const [y,m,d]=ds.split('-').map(Number);const dt=new Date(y,m-1,d);return `${m}月${d}日週${WEEK_CH[dt.getDay()]}`;}
function num(v,def=0){const n=parseFloat(String(v??'').replace(/[^\d.\-]/g,''));return Number.isFinite(n)?n:def;}
function r1(v){return Math.round(v*10)/10;}
function esc(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));}
function uid(){return Date.now().toString(36)+Math.random().toString(36).slice(2,6);}

function seedDays(){
  const t = todayStr();
  const days = {};
  const hist = [
    {d:-6,w:72.3,bf:31.2,sl:6.8,de:1.2,co:3.9,re:1.7,ak:240,st:6100,logs:[{name:'水煮蛋＋黑咖啡＋香蕉',meal:'早餐',kcal:266,p:14,f:11,c:29,hasStarch:1},{name:'健康餐盒(雞胸少飯)',meal:'午餐',kcal:460,p:38,f:10,c:52,hasStarch:1},{name:'舒肥雞胸＋燙青菜＋豆干',meal:'晚餐',kcal:480,p:56,f:17,c:14,hasStarch:0}]},
    {d:-5,w:72.1,bf:31.1,sl:7.1,de:1.4,co:4.0,re:1.7,ak:180,st:5200,logs:[{name:'茶葉蛋2顆＋無糖豆漿',meal:'早餐',kcal:290,p:27,f:16,c:8,hasStarch:0},{name:'烤雞腿排＋糙米飯半碗',meal:'午餐',kcal:435,p:33,f:12,c:47,hasStarch:1},{name:'涮牛肉片＋毛豆＋青菜',meal:'晚餐',kcal:470,p:42,f:21,c:20,hasStarch:0}]},
    {d:-4,w:71.9,bf:31.0,sl:5.6,de:0.9,co:3.2,re:1.5,ak:310,st:7850,logs:[{name:'水煮蛋2顆＋烤地瓜',meal:'早餐',kcal:341,p:15,f:11,c:44,hasStarch:1},{name:'BLT烤雞堡(去醬)＋四季沙拉',meal:'午餐',kcal:375,p:29,f:11,c:40,hasStarch:1},{name:'鮭魚排＋花椰菜＋豆腐',meal:'晚餐',kcal:438,p:43,f:24,c:13,hasStarch:0}]},
    {d:-3,w:72.0,bf:31.0,sl:6.5,de:1.1,co:3.7,re:1.7,ak:205,st:5920,logs:[{name:'無糖希臘優格＋堅果＋咖啡',meal:'早餐',kcal:253,p:14,f:18,c:10,hasStarch:0},{name:'健康餐盒(雞胸少飯)',meal:'午餐',kcal:460,p:38,f:10,c:52,hasStarch:1},{name:'鹽水雞胸＋滷蛋＋菇類',meal:'晚餐',kcal:395,p:44,f:14,c:15,hasStarch:0}]},
    {d:-2,w:71.8,bf:30.9,sl:6.9,de:1.3,co:3.8,re:1.8,ak:290,st:7430,logs:[{name:'水煮蛋2顆＋香蕉＋黑咖啡',meal:'早餐',kcal:266,p:14,f:11,c:29,hasStarch:1},{name:'烤雞腿排＋白飯半碗',meal:'午餐',kcal:435,p:32,f:11,c:52,hasStarch:1},{name:'板腱牛排＋四季沙拉＋毛豆',meal:'晚餐',kcal:420,p:44,f:20,c:15,hasStarch:0}]},
    {d:-1,w:71.6,bf:30.8,sl:7.2,de:1.4,co:4.0,re:1.8,ak:260,st:6880,logs:[{name:'水煮蛋2顆＋蒸地瓜＋豆漿',meal:'早餐',kcal:420,p:29,f:17,c:36,hasStarch:1},{name:'舒肥雞胸＋鮪魚御飯糰',meal:'午餐',kcal:343,p:33,f:8,c:34,hasStarch:1},{name:'涮豬里肌＋嫩豆腐＋燙青菜',meal:'晚餐',kcal:425,p:43,f:19,c:16,hasStarch:0}]},
    {d:0,w:71.5,bf:30.8,sl:6.0,de:1.0,co:3.3,re:1.8,ak:109,st:1734,logs:[]}
  ];
  hist.forEach(h => {
    const ds = shiftDate(t, h.d);
    days[ds] = {
      weight:h.w, bodyFat:h.bf, sleep:h.sl, deep:h.de, core:h.co, rem:h.re,
      activeKcal:h.ak, steps:h.st, syncedAt: h.d===0?'示範資料':null,
      sleepEst:false, logs: h.logs.map(l=>({...l,id:uid(),time:'12:00'}))
    };
  });
  return days;
}

const DEFAULT_STATE = () => ({
  theme:'dark',
  selectedDate: todayStr(),
  trendRange: 7,
  profile:{
    mode:'dynamic', // 'dynamic' (Katch-McArdle) or 'fixed'
    gender:'F', age:32, height:160, baseWeight:71.5, baseBodyFat:30.8,
    baseMult:1.2, deficit:400,
    fixedBase:1285,
    proteinMode:'ratio', // 'ratio' (g/kg LBM) or 'fixed'
    proteinPerLbm:2.3, fixedProtein:122,
    fatPct:28,
    eatBackRatio:0.5, // 0, 0.5, 0.75, 1
    eatBackAlloc:'balanced', // 'balanced' | 'carb' | 'protein'
    sleepProtect:true, sleepThreshold:6.0, sleepBonus:80,
    dinnerNoStarch:true
  },
  sync:{
    cloudUrl:'', autoFetch:false, lastFetchAt:0, lastSource:'', lastSummary:''
  },
  ai:{
    apiKey:'', model:'gemini-2.5-flash'
  },
  customFoods:[],
  days: seedDays()
});

let state = loadState();
let activeTab = 'today';
let simOverride = null; // {label, activeKcal?, weight?, sleep?}
let stagingItems = [];
let addMode = 'photo';
let pendingImgB64 = '';
let pendingImgMime = 'image/jpeg';

function loadState(){
  try{
    const raw = localStorage.getItem(STORE_KEY);
    if(!raw) return DEFAULT_STATE();
    const p = JSON.parse(raw);
    const base = DEFAULT_STATE();
    return {
      ...base, ...p,
      profile:{...base.profile, ...(p.profile||{})},
      sync:{...base.sync, ...(p.sync||{})},
      ai:{...base.ai, ...(p.ai||{})},
      customFoods: Array.isArray(p.customFoods)?p.customFoods:[],
      days: p.days && typeof p.days==='object' ? p.days : base.days
    };
  }catch{return DEFAULT_STATE();}
}
function saveState(){try{localStorage.setItem(STORE_KEY,JSON.stringify(state));}catch(e){showToast('儲存空間已滿，建議先匯出備份');}}

function getDay(ds){
  if(!state.days[ds]){
    const prev = getLatestMetric(ds);
    state.days[ds] = {weight:prev.weight, bodyFat:prev.bodyFat, sleep:0, deep:0, core:0, rem:0, activeKcal:0, steps:0, syncedAt:null, sleepEst:false, logs:[]};
  }
  return state.days[ds];
}
function getLatestMetric(beforeDate){
  const keys = Object.keys(state.days).filter(k=>k<=beforeDate).sort().reverse();
  let weight = state.profile.baseWeight || 70;
  let bodyFat = state.profile.baseBodyFat || 30;
  let wf=false, bf=false;
  for(const k of keys){
    const d=state.days[k];
    if(!wf && d.weight>0){weight=d.weight;wf=true;}
    if(!bf && d.bodyFat>0){bodyFat=d.bodyFat;bf=true;}
    if(wf && bf) break;
  }
  return {weight, bodyFat};
}

function effectiveDay(ds){
  const d = getDay(ds);
  if(ds===state.selectedDate && simOverride){
    return {...d, ...simOverride};
  }
  return d;
}

function calcBudget(dayObj){
  const p = state.profile;
  const w = dayObj.weight>0 ? dayObj.weight : (p.baseWeight||70);
  const bf = dayObj.bodyFat>0 ? dayObj.bodyFat : 0;
  const lbm = bf>0 ? w*(1 - bf/100) : w*0.72;
  let bmr, method;
  if(bf>0){
    bmr = 370 + 21.6 * lbm;
    method = 'Katch-McArdle';
  } else {
    bmr = 10*w + 6.25*(p.height||160) - 5*(p.age||32) + (p.gender==='M'?5:-161);
    method = 'Mifflin-St Jeor';
  }
  const baseKcal = p.mode==='fixed'
    ? Math.max(1000, Math.round(p.fixedBase||1285))
    : Math.max(1100, Math.round(bmr*(p.baseMult||1.2) - (p.deficit||400)));

  const baseP = p.proteinMode==='fixed'
    ? Math.round(p.fixedProtein||120)
    : Math.max(60, Math.round(lbm*(p.proteinPerLbm||2.3)));
  const baseF = Math.max(35, Math.round(baseKcal*(p.fatPct||28)/100/9));
  const baseC = Math.max(25, Math.round((baseKcal - baseP*4 - baseF*9)/4));

  const exBonus = Math.round((dayObj.activeKcal||0) * (p.eatBackRatio ?? 0.5));
  const lowSleep = Boolean(p.sleepProtect && dayObj.sleep>0 && dayObj.sleep < (p.sleepThreshold||6));
  const sleepBonus = lowSleep ? Math.round(p.sleepBonus||0) : 0;
  const total = Math.max(1000, baseKcal + exBonus + sleepBonus);

  let addP=0, addF=0, addC=0;
  const extra = exBonus + sleepBonus;
  if(extra!==0){
    if(p.eatBackAlloc==='carb'){
      addC = Math.round(extra*0.7/4);
      addP = Math.round(extra*0.3/4);
    } else if(p.eatBackAlloc==='protein'){
      addP = Math.round(extra*0.5/4);
      addC = Math.round(extra*0.35/4);
      addF = Math.round(extra*0.15/9);
    } else {
      addF = Math.round(extra*(p.fatPct||28)/100/9);
      addP = Math.round(extra*0.3/4);
      addC = Math.round((extra - addP*4 - addF*9)/4);
    }
  }
  const prot = Math.max(50, baseP + addP + (lowSleep?4:0));
  const fat = Math.max(30, baseF + addF);
  const carb = Math.max(20, Math.round((total - prot*4 - fat*9)/4));

  return {
    base:baseKcal, exBonus, sleepBonus, total,
    p:prot, f:fat, c:carb,
    pBase:baseP, fBase:baseF, cBase:baseC,
    dp:prot-baseP, df:fat-baseF, dc:carb-baseC,
    bmr:Math.round(bmr), lbm:r1(lbm), lowSleep, method
  };
}

function sumLogs(logs){
  return (logs||[]).reduce((a,x)=>({kcal:a.kcal+num(x.kcal),p:a.p+num(x.p),f:a.f+num(x.f),c:a.c+num(x.c)}),{kcal:0,p:0,f:0,c:0});
}

function showToast(msg, ms=3000){
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(showToast._t);
  showToast._t = setTimeout(()=>el.classList.remove('show'), ms);
}

/* ====== APPLE HEALTH ONE-WAY READ ENGINE ====== */
function pickAlias(obj, keys){
  for(const k of keys){
    for(const ok of Object.keys(obj)){
      if(ok.toLowerCase()===k.toLowerCase() && obj[ok]!==undefined && obj[ok]!==null && String(obj[ok]).trim()!==''){
        return obj[ok];
      }
    }
  }
  return undefined;
}
function cleanPositive(v){
  if(v===undefined||v===null) return null;
  const s = String(v).trim();
  if(!s || /^\{.*\}$/.test(s) || /^<.*>$/.test(s)) return null;
  const n = parseFloat(s.replace(/[^\d.\-]/g,''));
  return Number.isFinite(n) && n>0 ? n : null;
}

function applyHealthPayload(raw, sourceLabel='Apple 健康', opts={}){
  if(!raw || typeof raw!=='object') return 0;
  const dsRaw = pickAlias(raw,['date','d','day','日期']);
  let ds = state.selectedDate || todayStr();
  if(dsRaw && /^\d{4}-\d{2}-\d{2}/.test(String(dsRaw))) ds = String(dsRaw).slice(0,10);

  const day = getDay(ds);
  const beforeB = calcBudget(day);

  const w = cleanPositive(pickAlias(raw,['weight','wt','kg','bodyMass','體重']));
  let bf = cleanPositive(pickAlias(raw,['bodyFat','bodyfat','bf','fat_pct','bodyFatPercentage','體脂','體脂率']));
  if(bf!==null && bf>0 && bf<1) bf = r1(bf*100);

  let slMin = cleanPositive(pickAlias(raw,['sleep_min','sleepMin','sleepMinutes']));
  let sl = cleanPositive(pickAlias(raw,['sleep','sleepHours','sleep_h','睡眠']));
  if(slMin!==null) sl = r1(slMin/60);
  else if(sl!==null && sl>24) sl = r1(sl/60);

  let de = cleanPositive(pickAlias(raw,['deep','deep_h','deep_min','深睡']));
  let co = cleanPositive(pickAlias(raw,['core','core_h','core_min','核心']));
  let re = cleanPositive(pickAlias(raw,['rem','rem_h','rem_min','快速眼動']));
  if(de!==null && de>12) de = r1(de/60);
  if(co!==null && co>12) co = r1(co/60);
  if(re!==null && re>12) re = r1(re/60);

  const ak = cleanPositive(pickAlias(raw,['active','activeKcal','activeEnergy','burn','exercise','workout','kcal_out','活動能量','動態熱量','運動消耗']));
  const st = cleanPositive(pickAlias(raw,['steps','step','stepCount','步數']));

  const changed = [];
  if(w!==null && w>=25 && w<=300){ day.weight = r1(w); changed.push(`體重 ${day.weight}kg`); }
  if(bf!==null && bf>=3 && bf<=70){ day.bodyFat = r1(bf); changed.push(`體脂 ${day.bodyFat}%`); }
  if(sl!==null && sl<=24){
    day.sleep = r1(sl);
    if(de!==null||co!==null||re!==null){
      day.deep = de!==null?r1(de):0;
      day.core = co!==null?r1(co):0;
      day.rem = re!==null?r1(re):0;
      day.sleepEst = false;
    } else {
      day.deep = r1(day.sleep*0.18);
      day.core = r1(day.sleep*0.55);
      day.rem = r1(Math.max(0, day.sleep - day.deep - day.core));
      day.sleepEst = true;
    }
    changed.push(`睡眠 ${day.sleep}h`);
  }
  if(ak!==null){
    day.activeKcal = opts.force ? Math.round(ak) : Math.max(day.activeKcal||0, Math.round(ak));
    changed.push(`運動 ${day.activeKcal}kcal`);
  }
  if(st!==null){
    day.steps = opts.force ? Math.round(st) : Math.max(day.steps||0, Math.round(st));
    changed.push(`步數 ${day.steps}`);
  }
  if(!changed.length) return 0;

  day.syncedAt = new Date().toLocaleTimeString('zh-TW',{hour:'2-digit',minute:'2-digit',hour12:false});
  state.sync.lastSource = sourceLabel;
  state.sync.lastSummary = `${ds} · ${changed.join('、')}`;
  state.selectedDate = ds;
  simOverride = null;
  saveState();

  const afterB = calcBudget(day);
  const diff = afterB.total - beforeB.total;
  const diffTxt = diff===0 ? '預算維持' : `預算 ${diff>0?'+':''}${diff} kcal`;
  showToast(`已連動 ${sourceLabel}：${changed.join('、')}（${diffTxt}）`, 4200);
  renderAll();
  return changed.length;
}

function parseHealthFromUrl(){
  const pairs = {};
  const collect = (qs) => {
    if(!qs) return;
    const sp = new URLSearchParams(qs);
    for(const [k,v] of sp.entries()) pairs[k]=v;
  };
  if(location.search) collect(location.search.slice(1));
  if(location.hash){
    const h = location.hash.slice(1);
    const qi = h.indexOf('?');
    if(qi>=0) collect(h.slice(qi+1));
    else if(h.includes('=')) collect(h);
  }
  if(!Object.keys(pairs).length) return;
  const n = applyHealthPayload(pairs,'iOS 捷徑連動');
  if(n>0 && history.replaceState){
    history.replaceState(null,'',location.pathname);
  }
}

async function fetchCloudJson(silent=false){
  const url = (state.sync.cloudUrl||'').trim();
  if(!url){ if(!silent) showToast('請先填入雲端 JSON 網址'); return; }
  try{
    const sep = url.includes('?')?'&':'?';
    const res = await fetch(`${url}${sep}_t=${Date.now()}`,{cache:'no-store'});
    if(!res.ok) throw new Error('HTTP '+res.status);
    const data = await res.json();
    state.sync.lastFetchAt = Date.now();
    let count = 0;
    if(Array.isArray(data)){
      data.forEach(item=>{ count += applyHealthPayload(item,'雲端 JSON'); });
    } else if(data.days && typeof data.days==='object'){
      Object.entries(data.days).forEach(([k,v])=>{ count += applyHealthPayload({...v,date:k},'雲端 JSON'); });
    } else {
      count = applyHealthPayload(data,'雲端 JSON');
    }
    if(!count && !silent) showToast('已連線，但沒有新的健康數值');
    saveState();
  }catch(e){
    if(!silent) showToast('雲端拉取失敗：'+e.message);
  }
}

function importExportXml(file){
  const prog = document.getElementById('xml-prog');
  const txt = document.getElementById('xml-status');
  if(!file) return;
  const CHUNK = 4 * 1024 * 1024;
  let offset = 0, carry = '';
  const cutoff = shiftDate(todayStr(), -60);
  const agg = {};
  const ensure = (d)=>{if(!agg[d]) agg[d]={w:null,wTs:'',bf:null,bfTs:'',ak:0,st:0,deep:0,core:0,rem:0,slOther:0};return agg[d];};
  const reTag = /<Record\s+([^>]+)\/?>/g;
  const getAttr = (s,k)=>{const m=s.match(new RegExp(k+'="([^"]*)"'));return m?m[1]:'';};

  const readNext = ()=>{
    if(offset >= file.size){
      let updated = 0;
      Object.keys(agg).sort().forEach(ds=>{
        const a = agg[ds];
        const payload = {date:ds};
        if(a.w) payload.weight = a.w;
        if(a.bf) payload.bodyFat = a.bf;
        if(a.ak>0) payload.activeKcal = Math.round(a.ak);
        if(a.st>0) payload.steps = Math.round(a.st);
        const totSl = a.deep+a.core+a.rem+a.slOther;
        if(totSl>0){
          payload.sleep = r1(totSl);
          if(a.deep+a.core+a.rem>0){
            payload.deep = r1(a.deep); payload.core = r1(a.core); payload.rem = r1(a.rem);
          }
        }
        if(Object.keys(payload).length>1){ applyHealthPayload(payload,'export.xml'); updated++; }
      });
      if(prog) prog.style.width='100%';
      if(txt) txt.textContent = `掃描完成：共匯入近 60 天內 ${updated} 天紀錄`;
      showToast(`export.xml 匯入完成（${updated} 天）`);
      return;
    }
    const slice = file.slice(offset, Math.min(offset+CHUNK, file.size));
    const fr = new FileReader();
    fr.onload = (ev)=>{
      const text = carry + ev.target.result;
      const lastEnd = text.lastIndexOf('>');
      const process = lastEnd>=0 ? text.slice(0,lastEnd+1) : text;
      carry = lastEnd>=0 ? text.slice(lastEnd+1) : '';
      let m;
      while((m=reTag.exec(process))!==null){
        const attrs = m[1];
        const type = getAttr(attrs,'type');
        if(!type) continue;
        const isW = type==='HKQuantityTypeIdentifierBodyMass';
        const isB = type==='HKQuantityTypeIdentifierBodyFatPercentage';
        const isA = type==='HKQuantityTypeIdentifierActiveEnergyBurned';
        const isS = type==='HKQuantityTypeIdentifierStepCount';
        const isSl = type==='HKCategoryTypeIdentifierSleepAnalysis';
        if(!isW && !isB && !isA && !isS && !isSl) continue;

        const sd = getAttr(attrs,'startDate');
        const ed = getAttr(attrs,'endDate');
        const keyDate = (isSl && ed ? ed : sd).slice(0,10);
        if(!keyDate || keyDate < cutoff) continue;
        const rec = ensure(keyDate);

        if(isW){
          let v = parseFloat(getAttr(attrs,'value'));
          if(getAttr(attrs,'unit')==='lb') v *= 0.453592;
          if(v>0 && sd>=rec.wTs){rec.w=r1(v);rec.wTs=sd;}
        } else if(isB){
          let v = parseFloat(getAttr(attrs,'value'));
          if(v>0 && v<1) v*=100;
          if(v>0 && sd>=rec.bfTs){rec.bf=r1(v);rec.bfTs=sd;}
        } else if(isA){
          let v = parseFloat(getAttr(attrs,'value'));
          if(getAttr(attrs,'unit')==='cal') v/=1000;
          if(v>0) rec.ak += v;
        } else if(isS){
          const v = parseFloat(getAttr(attrs,'value'));
          if(v>0) rec.st += v;
        } else if(isSl){
          const val = getAttr(attrs,'value');
          const hrs = (Date.parse(ed.replace(' ','T')) - Date.parse(sd.replace(' ','T'))) / 3600000;
          if(hrs>0 && hrs<14){
            if(/AsleepDeep/.test(val)) rec.deep += hrs;
            else if(/AsleepCore/.test(val)) rec.core += hrs;
            else if(/AsleepREM/.test(val)) rec.rem += hrs;
            else if(/Asleep/.test(val)) rec.slOther += hrs;
          }
        }
      }
      offset += CHUNK;
      const pct = Math.min(99, Math.round(offset/file.size*100));
      if(prog) prog.style.width = pct+'%';
      if(txt) txt.textContent = `掃描中 ${pct}%（只取近 60 天）…`;
      setTimeout(readNext, 0);
    };
    fr.onerror = ()=>{ if(txt) txt.textContent='讀取失敗，請確認檔案已解壓縮為 export.xml'; };
    fr.readAsText(slice);
  };
  if(txt) txt.textContent='準備掃描…';
  readNext();
}

/* ====== AI & FOOD DATABASE ====== */
function allFoods(){return [...state.customFoods, ...BASE_FOODS];}

function chToNum(s){
  const map={'半':0.5,'一':1,'二':2,'兩':2,'三':3,'四':4,'五':5,'六':6};
  return map[s] ?? (parseFloat(s)||1);
}

function parseTextOffline(input){
  const foods = allFoods().sort((a,b)=>b.name.length-a.name.length);
  const segs = input.split(/[\n,，、+＋;；]+|\s+(?:和|配|跟|還有|以及)\s+|\s{1,}/).map(s=>s.trim()).filter(Boolean);
  const results = [];
  segs.forEach(seg=>{
    let clean = seg.replace(/^(早餐|午餐|晚餐|點心|宵夜|今天|吃了?|喝了?|配|去醬|無醬|少油|不加醬)/g,'').trim();
    if(!clean) return;
    let mult = 1;
    let gramMatch = clean.match(/(\d+(?:\.\d+)?)\s*(?:g|克|公克)/i);
    const qtyLead = clean.match(/^(半|一|二|兩|三|四|五|六|\d+(?:\.\d+)?)\s*(?:顆|條|根|碗|杯|份|包|片|支|盒|塊|瓶|匙)?/);
    const qtyTrail = clean.match(/(半|一|二|兩|三|四|五|六|\d+(?:\.\d+)?)\s*(?:顆|條|根|碗|杯|份|包|片|支|盒|塊|瓶|匙)$/);
    let hit = foods.find(f=>{
      const core = f.name.replace(/\(.*?\)/g,'');
      return clean.includes(f.name) || clean.includes(core) || (core.length>=2 && clean.includes(core.slice(0,2)));
    });
    if(hit){
      if(gramMatch && hit.g>0) mult = parseFloat(gramMatch[1]) / hit.g;
      else if(qtyLead) mult = chToNum(qtyLead[1]);
      else if(qtyTrail) mult = chToNum(qtyTrail[1]);
      mult = Math.max(0.25, Math.min(8, r1(mult*4)/4));
      results.push({
        id:uid(), name:hit.name, mult, baseKcal:hit.kcal, baseP:hit.p, baseF:hit.f, baseC:hit.c,
        kcal:Math.round(hit.kcal*mult), p:r1(hit.p*mult), f:r1(hit.f*mult), c:r1(hit.c*mult),
        hasStarch:hit.st?1:0, source:'離線庫'
      });
    }
  });
  return results;
}

async function callGeminiFood(parts){
  const key = (state.ai.apiKey||'').trim();
  if(!key) throw new Error('NO_KEY');
  const model = (state.ai.model||'gemini-2.5-flash').trim();
  const url = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(model)}:generateContent?key=${encodeURIComponent(key)}`;
  const res = await fetch(url,{
    method:'POST',
    headers:{'Content-Type':'application/json'},
    body:JSON.stringify({
      contents:[{parts}],
      generationConfig:{responseMimeType:'application/json',temperature:0.2}
    })
  });
  if(!res.ok){
    const errTxt = await res.text().catch(()=>'');
    throw new Error(`API ${res.status}: ${errTxt.slice(0,90)}`);
  }
  const data = await res.json();
  let raw = data?.candidates?.[0]?.content?.parts?.[0]?.text || '';
  raw = raw.replace(/```json|```/gi,'').trim();
  const parsed = JSON.parse(raw);
  const arr = Array.isArray(parsed)?parsed:(parsed.items||[]);
  return arr.map(x=>{
    const kcal = Math.round(num(x.kcal));
    const p = r1(num(x.protein ?? x.p));
    const f = r1(num(x.fat ?? x.f));
    const c = r1(num(x.carbs ?? x.c));
    return {
      id:uid(), name:String(x.name||'餐點').trim(), mult:1,
      baseKcal:kcal, baseP:p, baseF:f, baseC:c, kcal, p, f, c,
      hasStarch:x.hasStarch?1:0, source:'Gemini AI'
    };
  });
}

function compressImage(file){
  return new Promise((resolve,reject)=>{
    const img = new Image();
    const reader = new FileReader();
    reader.onload = e => { img.src = e.target.result; };
    reader.onerror = reject;
    img.onload = ()=>{
      const max = 1024;
      let w = img.width, h = img.height;
      if(w>max || h>max){
        if(w>h){h=Math.round(h*max/w);w=max;}else{w=Math.round(w*max/h);h=max;}
      }
      const cv = document.createElement('canvas');
      cv.width=w; cv.height=h;
      cv.getContext('2d').drawImage(img,0,0,w,h);
      const dataUrl = cv.toDataURL('image/jpeg',0.78);
      resolve({dataUrl, b64:dataUrl.split(',')[1], mime:'image/jpeg'});
    };
    img.onerror = reject;
    reader.readAsDataURL(file);
  });
}

async function searchOFF(q){
  const res = await fetch(`https://world.openfoodfacts.org/cgi/search.pl?search_terms=${encodeURIComponent(q)}&search_simple=1&action=process&json=1&page_size=8`);
  if(!res.ok) throw new Error('HTTP '+res.status);
  const data = await res.json();
  return (data.products||[]).filter(p=>p.product_name && p.nutriments).map(p=>{
    const n = p.nutriments;
    return {
      id:'off_'+uid(), name:p.product_name.slice(0,26), unit:'100g', g:100,
      kcal:Math.round(num(n['energy-kcal_100g'])),
      p:r1(num(n.proteins_100g)), f:r1(num(n.fat_100g)), c:r1(num(n.carbohydrates_100g)),
      st:num(n.carbohydrates_100g)>=15?1:0, source:'OFF'
    };
  }).filter(x=>x.kcal>0);
}

/* ====== SVG CHARTS ====== */
function svgMainRing(ratio, isOver){
  const r = 84, C = 2*Math.PI*r;
  const clamped = Math.max(0, Math.min(1, ratio));
  const dash = clamped * C;
  const col = isOver ? 'var(--danger)' : 'var(--mint)';
  return `<svg viewBox="0 0 208 208">
    <circle cx="104" cy="104" r="${r}" fill="none" stroke="var(--track)" stroke-width="18"/>
    <circle cx="104" cy="104" r="${r}" fill="none" stroke="${col}" stroke-width="18" stroke-linecap="round" stroke-dasharray="${dash.toFixed(1)} ${C.toFixed(1)}" transform="rotate(-90 104 104)"/>
  </svg>`;
}
function svgMiniRing(ratio){
  const r=15, C=2*Math.PI*r, d=Math.max(0,Math.min(1,ratio))*C;
  return `<svg width="38" height="38" viewBox="0 0 38 38"><circle cx="19" cy="19" r="${r}" fill="none" stroke="var(--track)" stroke-width="4.5"/><circle cx="19" cy="19" r="${r}" fill="none" stroke="var(--amber)" stroke-width="4.5" stroke-linecap="round" stroke-dasharray="${d.toFixed(1)} ${C.toFixed(1)}" transform="rotate(-90 19 19)"/></svg>`;
}
function svgHourlyBars(activeKcal){
  const weights = [0,0,0,0,0,0,0.04,0.14,0.28,0.18,0.11,0.06,0.09,0.05,0,0,0,0,0,0,0,0,0,0];
  const maxW = Math.max(...weights);
  const bars = weights.map((w,i)=>{
    const x = 2 + i*13.2;
    const h = activeKcal>0 && w>0 ? Math.max(4, (w/maxW)*28*(Math.min(1.2,activeKcal/180))) : 2;
    const y = 32 - h;
    const fill = activeKcal>0 && w>0 ? 'var(--amber)' : 'var(--track)';
    return `<rect x="${x.toFixed(1)}" y="${y.toFixed(1)}" width="6" height="${h.toFixed(1)}" rx="3" fill="${fill}"/>`;
  }).join('');
  return `<svg viewBox="0 0 320 34" style="width:100%;height:34px;margin-top:10px;display:block">${bars}</svg>`;
}
function svgWeightChart(daysArr){
  const pts = daysArr.filter(d=>d.weight>0);
  if(pts.length<2) return `<div class="hint" style="text-align:center;padding:24px 0">累積至少 2 天體重後顯示趨勢線</div>`;
  const ws = pts.map(p=>p.weight);
  const minW = Math.floor((Math.min(...ws)-0.6)*10)/10;
  const maxW = Math.ceil((Math.max(...ws)+0.6)*10)/10;
  const W=320, H=130, P=22;
  const x = i => P + (pts.length===1?0:i*(W-P*2)/(pts.length-1));
  const y = v => H-P - ((v-minW)/Math.max(0.5,maxW-minW))*(H-P*2);
  const path = pts.map((p,i)=>`${i?'L':'M'}${x(i).toFixed(1)},${y(p.weight).toFixed(1)}`).join(' ');
  const dots = pts.map((p,i)=>`<circle cx="${x(i).toFixed(1)}" cy="${y(p.weight).toFixed(1)}" r="3.5" fill="var(--mint)"/>`).join('');
  const lbls = `<text x="${P}" y="13" fill="var(--muted)" font-size="10">${maxW.toFixed(1)}kg</text><text x="${P}" y="${H-5}" fill="var(--muted)" font-size="10">${minW.toFixed(1)}kg</text><text x="${W-P}" y="${H-5}" text-anchor="end" fill="var(--muted)" font-size="10">${pts[pts.length-1].ds.slice(5)}</text>`;
  return `<svg viewBox="0 0 ${W} ${H}" style="width:100%;height:auto;display:block">
    <line x1="${P}" y1="${y(minW)}" x2="${W-P}" y2="${y(minW)}" stroke="var(--line)" stroke-dasharray="3 3"/>
    <line x1="${P}" y1="${y(maxW)}" x2="${W-P}" y2="${y(maxW)}" stroke="var(--line)" stroke-dasharray="3 3"/>
    <path d="${path}" fill="none" stroke="var(--mint)" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/>
    ${dots}${lbls}
  </svg>`;
}
function svgCalBars(daysArr){
  const W=320, H=130, P=20;
  const maxV = Math.max(1600, ...daysArr.map(d=>Math.max(d.intake,d.budget)));
  const bw = Math.max(6, (W-P*2)/daysArr.length - 4);
  const bars = daysArr.map((d,i)=>{
    const x = P + i*((W-P*2)/daysArr.length) + 2;
    const h = (d.intake/maxV)*(H-P*2);
    const by = H-P - (d.budget/maxV)*(H-P*2);
    const col = d.intake===0 ? 'var(--track)' : (d.intake>d.budget ? 'var(--danger)' : 'var(--gold)');
    return `<rect x="${x.toFixed(1)}" y="${(H-P-h).toFixed(1)}" width="${bw.toFixed(1)}" height="${Math.max(2,h).toFixed(1)}" rx="3" fill="${col}"/>
            <line x1="${x.toFixed(1)}" y1="${by.toFixed(1)}" x2="${(x+bw).toFixed(1)}" y2="${by.toFixed(1)}" stroke="var(--mint)" stroke-width="1.5"/>`;
  }).join('');
  return `<svg viewBox="0 0 ${W} ${H}" style="width:100%;height:auto;display:block">${bars}
    <text x="${P}" y="12" fill="var(--muted)" font-size="10">${Math.round(maxV)} kcal（綠線＝當日動態預算）</text>
  </svg>`;
}
function svgMacroDonut(p,f,c){
  const tot = Math.max(1, p*4+f*9+c*4);
  const r=42, C=2*Math.PI*r;
  const dp = (p*4/tot)*C, df = (f*9/tot)*C, dc = (c*4/tot)*C;
  return `<svg width="110" height="110" viewBox="0 0 110 110">
    <circle cx="55" cy="55" r="${r}" fill="none" stroke="var(--track)" stroke-width="14"/>
    <circle cx="55" cy="55" r="${r}" fill="none" stroke="var(--mint)" stroke-width="14" stroke-dasharray="${dp.toFixed(1)} ${C.toFixed(1)}" transform="rotate(-90 55 55)"/>
    <circle cx="55" cy="55" r="${r}" fill="none" stroke="var(--amber)" stroke-width="14" stroke-dasharray="${df.toFixed(1)} ${C.toFixed(1)}" stroke-dashoffset="${(-dp).toFixed(1)}" transform="rotate(-90 55 55)"/>
    <circle cx="55" cy="55" r="${r}" fill="none" stroke="var(--gold)" stroke-width="14" stroke-dasharray="${dc.toFixed(1)} ${C.toFixed(1)}" stroke-dashoffset="${(-(dp+df)).toFixed(1)}" transform="rotate(-90 55 55)"/>
  </svg>`;
}

/* ====== RENDERERS ====== */
function renderHeader(){
  const ds = state.selectedDate;
  document.getElementById('hdr-title').textContent = ds===todayStr()?'今天':ds.slice(5);
  document.getElementById('hdr-sub').textContent = dateLabel(ds);
  document.getElementById('btn-theme').textContent = state.theme==='dark'?'☾':'☀';
}

function renderToday(){
  const ds = state.selectedDate;
  const day = effectiveDay(ds);
  const b = calcBudget(day);
  const s = sumLogs(day.logs);
  const remain = Math.round(b.total - s.kcal);
  const over = remain < 0;
  const ratio = b.total>0 ? s.kcal/b.total : 0;

  let statusCls='', statusTxt='保持得很好，繼續加油！';
  if(over){statusCls='over'; statusTxt=`超出預算 ${Math.abs(remain)} kcal，下一餐輕食控醣`;}
  else if(b.lowSleep){statusCls='warn'; statusTxt=`睡眠偏短（${day.sleep}h），已啟動恢復模式`;}
  else if(s.kcal===0){statusTxt='準備好記錄今天第一餐了嗎？';}

  const fmtDelta = d => d===0?'':`<span class="delta-tag ${d>0?'up':'down'}">${d>0?'+':''}${d}</span>`;
  const deep = day.deep||0, core = day.core||0, rem = day.rem||0;
  const slTot = Math.max(0.01, deep+core+rem || day.sleep || 1);
  const dPct = (deep/slTot)*100, cPct = (core/slTot)*100, rPct = (rem/slTot)*100;

  const logsHtml = (day.logs&&day.logs.length) ? day.logs.map(l=>`
    <div class="log-card" data-edit-log="${l.id}">
      <div>
        <div class="log-name">${esc(l.name)}<span class="badge">${esc(l.meal||'餐點')}</span>${state.profile.dinnerNoStarch && l.meal==='晚餐' && l.hasStarch ? '<span class="badge amber">含澱粉</span>':''}</div>
        <div class="log-sub">蛋白 ${l.p}g · 脂肪 ${l.f}g · 碳水 ${l.c}g</div>
      </div>
      <div class="log-kcal">${Math.round(l.kcal)}<div style="font-size:10px;color:var(--muted);font-weight:400">kcal</div></div>
    </div>`).join('')
    : `<div class="empty-box" id="empty-snap">今天還沒有紀錄，拍一張吧</div>`;

  const simActive = simOverride?.activeKcal ? 'active':'';
  const simWt = simOverride?.weight ? 'active':'';
  const simSl = simOverride?.sleep ? 'active':'';

  document.getElementById('view-today').innerHTML = `
    <div class="card hero">
      <div class="ring-wrap">
        ${svgMainRing(ratio, over)}
        <div class="ring-center">
          <div class="ring-kicker">${over?'今日超出':'今日結餘'}</div>
          <div class="ring-val ${over?'over':''}">${Math.abs(remain).toLocaleString()}</div>
          <div class="ring-unit">${over?'kcal 超額':'還可吃 kcal'}</div>
        </div>
      </div>
      <div class="status-pill ${statusCls}">${statusTxt}</div>
      <div class="hero-stats">
        <div><div class="stat-num">${Math.round(s.kcal).toLocaleString()}</div><div class="stat-lbl">攝入</div></div>
        <div><div class="stat-num">${b.total.toLocaleString()}</div><div class="stat-lbl">預算</div></div>
        <div><div class="stat-num">${Math.round(day.activeKcal||0).toLocaleString()}</div><div class="stat-lbl">運動</div></div>
      </div>
    </div>

    <div class="card">
      <div class="row-between">
        <div class="card-title">今日營養</div>
        <span class="badge ${simOverride?'amber':'mint'}">${simOverride?'模擬預覽中':(b.exBonus+b.sleepBonus>0?`動態 +${b.exBonus+b.sleepBonus}`:b.method)}</span>
      </div>
      <div class="macro-list">
        <div>
          <div class="macro-head"><span>蛋白${fmtDelta(b.dp)}</span><span class="macro-val">${r1(s.p)}/${b.p}</span></div>
          <div class="bar-track"><div class="bar-fill p" style="width:${Math.min(100,(s.p/Math.max(1,b.p))*100)}%"></div></div>
        </div>
        <div>
          <div class="macro-head"><span>脂肪${fmtDelta(b.df)}</span><span class="macro-val">${r1(s.f)}/${b.f}</span></div>
          <div class="bar-track"><div class="bar-fill f" style="width:${Math.min(100,(s.f/Math.max(1,b.f))*100)}%"></div></div>
        </div>
        <div>
          <div class="macro-head"><span>碳水${fmtDelta(b.dc)}</span><span class="macro-val">${r1(s.c)}/${b.c}</span></div>
          <div class="bar-track"><div class="bar-fill c" style="width:${Math.min(100,(s.c/Math.max(1,b.c))*100)}%"></div></div>
        </div>
      </div>
      <div class="dyn-meta">
        <span>基礎 ${b.base}</span>
        <span>· 運動回饋 ${b.exBonus>=0?'+':''}${b.exBonus}</span>
        <span>· 睡眠調整 +${b.sleepBonus}</span>
        ${day.syncedAt?`<span>· 同步 ${esc(day.syncedAt)}</span>`:''}
      </div>
      <div class="sim-strip">
        <button class="chip ${simActive}" data-sim="workout">模擬 +250kcal 運動</button>
        <button class="chip ${simWt}" data-sim="weight">模擬 -0.5kg</button>
        <button class="chip ${simSl}" data-sim="sleep">模擬 睡5.2h</button>
        ${simOverride?'<button class="chip active" data-sim="reset">還原</button>':''}
      </div>
    </div>

    <div class="pair-grid">
      <div class="card" id="card-weight" style="cursor:pointer">
        <div class="mini-lbl">體重 kg</div>
        <div class="mini-big">${day.weight>0?day.weight.toFixed(1):'--'}</div>
        <div class="mini-sub">${day.bodyFat>0?`體脂 ${day.bodyFat}%`:'點此手動輸入'}</div>
      </div>
      <div class="card" id="card-sleep" style="cursor:pointer">
        <div class="mini-lbl">☾ 睡眠</div>
        <div class="mini-big">${day.sleep>0?day.sleep.toFixed(1):'--'}<span class="mini-unit">h</span></div>
        <div class="mini-sub">${day.sleep>0?(day.sleepEst?'依總時長估算':'已同步階段'):'點此手動輸入'}</div>
      </div>
    </div>

    <div class="sec-head">
      <div class="sec-title">今日紀錄</div>
      <div class="sec-count">${(day.logs||[]).length} 條</div>
    </div>

    <div class="card">
      <div class="row-between">
        <div class="card-title"><span style="color:var(--amber)">●</span> 運動</div>
        <span style="color:var(--dim);font-size:13px" id="btn-edit-act">編輯 ›</span>
      </div>
      <div class="metric-row">
        <div>
          <div class="metric-big">${Math.round(day.activeKcal||0)}<span class="metric-note">kcal · 全天活動</span></div>
          <div class="sleep-legend">步數 ${(day.steps||0).toLocaleString()} 步</div>
        </div>
        ${svgMiniRing((day.activeKcal||0)/400)}
      </div>
      ${svgHourlyBars(day.activeKcal||0)}
    </div>

    <div class="card">
      <div class="row-between">
        <div class="card-title"><span style="color:var(--purple)">☾</span> 睡眠</div>
        <span style="color:var(--dim);font-size:12px">${day.sleep>0?(b.lowSleep?'偏短':'正常'):'未同步'}</span>
      </div>
      <div class="metric-row">
        <div class="metric-big">${day.sleep>0?day.sleep.toFixed(1):'0.0'}<span class="metric-note">深睡 ${deep.toFixed(1)}h · 核心 ${core.toFixed(1)}h · 快速眼動 ${rem.toFixed(1)}h</span></div>
      </div>
      <div class="sleep-bar">
        ${day.sleep>0?`<div class="sleep-seg" style="width:${dPct.toFixed(1)}%;background:var(--deep)"></div><div class="sleep-seg" style="width:${cPct.toFixed(1)}%;background:var(--core)"></div><div class="sleep-seg" style="width:${rPct.toFixed(1)}%;background:var(--purple)"></div>`:''}
      </div>
    </div>

    ${logsHtml}
  `;

  document.getElementById('card-weight')?.addEventListener('click', openMetricModal);
  document.getElementById('card-sleep')?.addEventListener('click', openMetricModal);
  document.getElementById('btn-edit-act')?.addEventListener('click', openMetricModal);
  document.getElementById('empty-snap')?.addEventListener('click', ()=>openAddModal('photo'));
  document.querySelectorAll('[data-sim]').forEach(btn=>{
    btn.addEventListener('click',()=>{
      const k = btn.dataset.sim;
      const baseD = getDay(ds);
      if(k==='reset'){ simOverride = null; }
      else if(k==='workout'){ simOverride = {activeKcal:(baseD.activeKcal||0)+250}; }
      else if(k==='weight'){ simOverride = {weight:Math.max(35,r1((baseD.weight||70)-0.5))}; }
      else if(k==='sleep'){ simOverride = {sleep:5.2,deep:0.8,core:3.0,rem:1.4,sleepEst:true}; }
      renderToday();
    });
  });
  document.querySelectorAll('[data-edit-log]').forEach(el=>{
    el.addEventListener('click',()=>openEditLog(el.dataset.editLog));
  });
}

function renderTrends(){
  const n = state.trendRange || 7;
  const arr = [];
  for(let i=n-1;i>=0;i--){
    const ds = shiftDate(state.selectedDate, -i);
    const d = state.days[ds];
    const b = d ? calcBudget(d) : calcBudget(getDay(state.selectedDate));
    const s = d ? sumLogs(d.logs) : {kcal:0,p:0,f:0,c:0};
    arr.push({ds, weight:d?.weight||0, bf:d?.bodyFat||0, intake:Math.round(s.kcal), budget:b.total, p:s.p, f:s.f, c:s.c});
  }
  const logged = arr.filter(x=>x.intake>0);
  const avgK = logged.length ? Math.round(logged.reduce((a,x)=>a+x.intake,0)/logged.length) : 0;
  const avgP = logged.length ? r1(logged.reduce((a,x)=>a+x.p,0)/logged.length) : 0;
  const avgF = logged.length ? r1(logged.reduce((a,x)=>a+x.f,0)/logged.length) : 0;
  const avgC = logged.length ? r1(logged.reduce((a,x)=>a+x.c,0)/logged.length) : 0;
  const ws = arr.filter(x=>x.weight>0);
  const avgW = ws.length ? r1(ws.reduce((a,x)=>a+x.weight,0)/ws.length) : 0;
  const totCalM = Math.max(1, avgP*4+avgF*9+avgC*4);

  document.getElementById('view-trends').innerHTML = `
    <div class="seg two">
      <button class="${n===7?'active':''}" data-tr="7">近 7 天</button>
      <button class="${n===30?'active':''}" data-tr="30">近 30 天</button>
    </div>
    <div class="pair-grid">
      <div class="card"><div class="mini-lbl">平均體重</div><div class="mini-big">${avgW||'--'}<span class="mini-unit">kg</span></div><div class="mini-sub">以週均趨勢為準</div></div>
      <div class="card"><div class="mini-lbl">平均攝入</div><div class="mini-big">${avgK||'--'}<span class="mini-unit">kcal</span></div><div class="mini-sub">已記 ${logged.length} 天</div></div>
    </div>
    <div class="card">
      <div class="row-between"><div class="card-title">體重變化曲線</div><span class="badge mint">減脂趨勢</span></div>
      <div style="margin-top:10px">${svgWeightChart(arr)}</div>
    </div>
    <div class="card">
      <div class="row-between"><div class="card-title">每日攝入 vs 動態預算</div></div>
      <div style="margin-top:10px">${svgCalBars(arr)}</div>
    </div>
    <div class="card">
      <div class="card-title" style="margin-bottom:10px">平均三大營養素比例</div>
      <div style="display:flex;align-items:center;gap:18px">
        ${svgMacroDonut(avgP,avgF,avgC)}
        <div style="font-size:13px;line-height:1.9">
          <div><span style="color:var(--mint)">●</span> 蛋白質 ${avgP}g（${Math.round(avgP*4/totCalM*100)}%）</div>
          <div><span style="color:var(--amber)">●</span> 脂肪 ${avgF}g（${Math.round(avgF*9/totCalM*100)}%）</div>
          <div><span style="color:var(--gold)">●</span> 碳水 ${avgC}g（${Math.round(avgC*4/totCalM*100)}%）</div>
        </div>
      </div>
    </div>
    <div class="card">
      <div class="card-title">本月達標點陣</div>
      ${buildCalendarHtml(state.selectedDate, false)}
    </div>
  `;
  document.querySelectorAll('[data-tr]').forEach(b=>b.addEventListener('click',()=>{state.trendRange=Number(b.dataset.tr);saveState();renderTrends();}));
}

function buildCalendarHtml(ds, clickable){
  const [y,m] = ds.split('-').map(Number);
  const firstDow = new Date(y,m-1,1).getDay();
  const dim = new Date(y,m,0).getDate();
  const t = todayStr();
  let html = `<div class="cal-grid">${WEEK_CH.map(w=>`<div class="cal-cell head">${w}</div>`).join('')}`;
  for(let i=0;i<firstDow;i++) html += `<div></div>`;
  for(let d=1;d<=dim;d++){
    const k = `${y}-${pad(m)}-${pad(d)}`;
    const rec = state.days[k];
    let dot = '';
    if(rec && rec.logs && rec.logs.length){
      const tot = sumLogs(rec.logs).kcal;
      dot = tot<=calcBudget(rec).total ? 'ok' : 'over';
    }
    const cls = ['cal-cell', k===t?'today':'', k===state.selectedDate&&clickable?'sel':''].join(' ');
    html += `<div class="${cls}" ${clickable?`data-pick-date="${k}" style="cursor:pointer"`:''}>${d}<div class="cal-dot ${dot}"></div></div>`;
  }
  return html + `</div>`;
}

function renderFoods(){
  const list = allFoods();
  document.getElementById('view-foods').innerHTML = `
    <div class="card">
      <div class="row-between" style="margin-bottom:10px">
        <div class="card-title">台灣常見食物庫（${list.length} 筆）</div>
        <button class="btn sm" id="btn-new-food">＋ 自訂</button>
      </div>
      <input id="food-lib-q" placeholder="搜尋食物，例如：雞胸、地瓜、無糖…">
      <div id="food-lib-list" style="margin-top:8px"></div>
    </div>
  `;
  const paint = (q)=>{
    const kw = (q||'').trim().toLowerCase();
    const hit = kw ? list.filter(f=>f.name.toLowerCase().includes(kw)) : list;
    document.getElementById('food-lib-list').innerHTML = hit.slice(0,80).map(f=>`
      <div class="food-item">
        <div>
          <div style="font-size:14px;font-weight:600">${esc(f.name)} ${f.st?'<span class="badge amber">含澱粉</span>':''}</div>
          <div style="font-size:11.5px;color:var(--muted)">${f.unit||'份'}(${f.g||100}g) · P${f.p} F${f.f} C${f.c}</div>
        </div>
        <button class="btn sm sec" data-quick-food="${f.id}">${f.kcal} kcal</button>
      </div>`).join('') || `<div class="hint" style="padding:14px 0;text-align:center">找不到符合項目，可點右上角「＋ 自訂」新增</div>`;
    document.querySelectorAll('[data-quick-food]').forEach(btn=>{
      btn.addEventListener('click',()=>{
        const f = list.find(x=>x.id===btn.dataset.quickFood);
        if(!f) return;
        stagingItems = [{id:uid(),name:f.name,mult:1,baseKcal:f.kcal,baseP:f.p,baseF:f.f,baseC:f.c,kcal:f.kcal,p:f.p,f:f.f,c:f.c,hasStarch:f.st?1:0,source:'食物庫'}];
        openAddModal('review');
      });
    });
  };
  paint('');
  document.getElementById('food-lib-q').addEventListener('input',e=>paint(e.target.value));
  document.getElementById('btn-new-food').addEventListener('click', openCustomFoodModal);
}

function renderSettings(){
  const p = state.profile;
  const s = state.sync;
  const day = getDay(state.selectedDate);
  const b = calcBudget(day);
  const baseUrl = location.origin && location.origin!=='null' ? location.origin+location.pathname : 'https://你的帳號.github.io/diet-app/';
  const tpl = `${baseUrl}?weight={體重}&bf={體脂}&sleep={睡眠時數}&active={活動能量}&steps={步數}`;

  document.getElementById('view-settings').innerHTML = `
    <div class="card">
      <div class="row-between">
        <div class="card-title">Apple 健康單向連動</div>
        <span class="badge mint">不寫回健康</span>
      </div>
      <div class="hint">支援啟動時自動解析網址參數（<code>?</code> 或 <code>#</code>）與別名，自動將分鐘轉小時、體脂小數轉百分比，並依較大值安全累計運動消耗與步數。</div>
      <div class="hint" style="margin-top:8px;color:var(--text)">最近同步：${esc(s.lastSummary||'尚未同步真實數據')}</div>
      <div style="margin-top:10px;font-size:12px;color:var(--muted)">iOS 捷徑網址模板（複製後將大括號換成捷徑變數）：</div>
      <div class="code-box" id="tpl-url">${esc(tpl)}</div>
      <div style="display:flex;gap:8px">
        <button class="btn sm" id="btn-copy-tpl">複製捷徑模板</button>
        <button class="btn sm sec" id="btn-sim-sync">測試連動一次</button>
      </div>
    </div>

    <div class="card">
      <div class="card-title">雲端 JSON 背景自動拉取（選填）</div>
      <div class="hint">每次開啟或從背景切回此網頁時自動讀取最新 JSON。</div>
      <div class="field" style="margin-top:8px">
        <input id="set-cloud-url" value="${esc(s.cloudUrl)}" placeholder="https://.../health.json">
      </div>
      <div class="row-between" style="margin-top:10px">
        <span style="font-size:13px">切回前景自動更新</span>
        <button class="toggle ${s.autoFetch?'on':''}" id="tog-autofetch"></button>
      </div>
      <button class="btn sec sm" style="margin-top:10px" id="btn-fetch-now">立即拉取一次</button>
    </div>

    <div class="card">
      <div class="card-title">匯入 export.xml / JSON 快貼</div>
      <div class="hint">使用 4MB 分塊串流解析，手機讀取近 60 天體重、體脂、睡眠階段與運動消耗不易閃退。</div>
      <label class="btn sec" style="margin-top:10px;cursor:pointer">
        選擇 export.xml 檔案
        <input type="file" id="inp-xml" accept=".xml,text/xml" class="hidden">
      </label>
      <div class="prog-wrap"><div class="prog-bar" id="xml-prog"></div></div>
      <div class="hint" id="xml-status"></div>
      <div class="field" style="margin-top:12px">
        <label>JSON 快貼（例：{"weight":71.2,"activeKcal":280,"sleep":6.5}）</label>
        <textarea id="inp-json-paste" rows="2" placeholder='{"weight":71.2,"bodyFat":30.5,"sleep":6.8,"activeKcal":220}'></textarea>
      </div>
      <button class="btn sec sm" style="margin-top:8px" id="btn-apply-json">匯入 JSON</button>
    </div>

    <div class="card">
      <div class="row-between">
        <div class="card-title">動態熱量與營養素設定</div>
        <span class="badge">${b.bmr} BMR</span>
      </div>
      <div class="form-grid">
        <div class="field"><label>計算模式</label>
          <select id="p-mode"><option value="dynamic" ${p.mode==='dynamic'?'selected':''}>動態(Katch-McArdle)</option><option value="fixed" ${p.mode==='fixed'?'selected':''}>固定基礎熱量</option></select>
        </div>
        <div class="field"><label>固定基礎熱量</label><input type="number" id="p-fixedBase" value="${p.fixedBase}"></div>
        <div class="field"><label>性別(無體脂備援)</label>
          <select id="p-gender"><option value="F" ${p.gender==='F'?'selected':''}>女</option><option value="M" ${p.gender==='M'?'selected':''}>男</option></select>
        </div>
        <div class="field"><label>身高 (cm)</label><input type="number" id="p-height" value="${p.height}"></div>
        <div class="field"><label>年齡</label><input type="number" id="p-age" value="${p.age}"></div>
        <div class="field"><label>活動係數</label><input type="number" step="0.05" id="p-mult" value="${p.baseMult}"></div>
        <div class="field"><label>目標赤字 (kcal)</label><input type="number" id="p-deficit" value="${p.deficit}"></div>
        <div class="field"><label>運動回饋比例</label>
          <select id="p-eatback">
            <option value="0" ${p.eatBackRatio==0?'selected':''}>0% 不補回</option>
            <option value="0.5" ${p.eatBackRatio==0.5?'selected':''}>50% 建議</option>
            <option value="0.75" ${p.eatBackRatio==0.75?'selected':''}>75%</option>
            <option value="1" ${p.eatBackRatio==1?'selected':''}>100%</option>
          </select>
        </div>
        <div class="field"><label>蛋白模式</label>
          <select id="p-pmode"><option value="ratio" ${p.proteinMode==='ratio'?'selected':''}>g/kg 瘦體重</option><option value="fixed" ${p.proteinMode==='fixed'?'selected':''}>固定克數</option></select>
        </div>
        <div class="field"><label>${p.proteinMode==='fixed'?'固定蛋白 (g)':'蛋白倍率 (g/kg)'}</label>
          <input type="number" step="0.1" id="p-pval" value="${p.proteinMode==='fixed'?p.fixedProtein:p.proteinPerLbm}">
        </div>
        <div class="field"><label>脂肪比例 (%)</label><input type="number" id="p-fat" value="${p.fatPct}"></div>
        <div class="field"><label>回饋分配</label>
          <select id="p-alloc">
            <option value="balanced" ${p.eatBackAlloc==='balanced'?'selected':''}>均衡分配</option>
            <option value="carb" ${p.eatBackAlloc==='carb'?'selected':''}>偏重碳水</option>
            <option value="protein" ${p.eatBackAlloc==='protein'?'selected':''}>蛋白優先</option>
          </select>
        </div>
        <div class="field"><label>缺覺門檻 (h)</label><input type="number" step="0.5" id="p-slth" value="${p.sleepThreshold}"></div>
        <div class="field"><label>缺覺恢復加成 (kcal)</label><input type="number" id="p-slb" value="${p.sleepBonus}"></div>
      </div>
      <div class="row-between" style="margin-top:12px">
        <span style="font-size:13px">缺覺保護模式</span>
        <button class="toggle ${p.sleepProtect?'on':''}" id="tog-sleepp"></button>
      </div>
      <div class="row-between" style="margin-top:10px">
        <span style="font-size:13px">晚餐無澱粉提醒</span>
        <button class="toggle ${p.dinnerNoStarch?'on':''}" id="tog-nostarch"></button>
      </div>
      <button class="btn" style="margin-top:12px" id="btn-save-profile">儲存設定並重算</button>
    </div>

    <div class="card">
      <div class="card-title">AI 拍照 / 文字辨識金鑰（選填）</div>
      <div class="hint">金鑰僅存在您手機的瀏覽器裡，不會上傳至 GitHub。未填寫時仍可使用離線台灣食物庫智慧斷詞。</div>
      <div class="field" style="margin-top:8px"><label>Gemini API Key</label><input type="password" id="ai-key" value="${esc(state.ai.apiKey)}" placeholder="AIza..."></div>
      <div class="field" style="margin-top:8px"><label>模型名稱</label><input id="ai-model" value="${esc(state.ai.model||'gemini-2.5-flash')}"></div>
      <button class="btn sec sm" style="margin-top:10px" id="btn-save-ai">儲存 AI 設定</button>
    </div>

    <div class="card">
      <div class="card-title">備份、匯出與資料管理</div>
      <div style="display:flex;gap:8px;flex-wrap:wrap;margin-top:10px">
        <button class="btn sm sec" id="btn-exp-json">下載 JSON 備份</button>
        <label class="btn sm sec" style="cursor:pointer">還原 JSON<input type="file" id="inp-imp-json" accept=".json,application/json" class="hidden"></label>
        <button class="btn sm sec" id="btn-exp-csv">匯出飲食 CSV</button>
        <button class="btn sm danger" id="btn-clear-demo">清空並重設示範</button>
      </div>
    </div>
  `;

  document.getElementById('btn-copy-tpl').addEventListener('click',()=>{
    navigator.clipboard?.writeText(tpl).then(()=>showToast('已複製 iOS 捷徑模板')).catch(()=>showToast('請長按上方網址複製'));
  });
  document.getElementById('btn-sim-sync').addEventListener('click',()=>{
    const cur = getDay(state.selectedDate);
    applyHealthPayload({weight:r1((cur.weight||71.5)-0.2),sleep:6.8,activeKcal:(cur.activeKcal||100)+140,steps:(cur.steps||1700)+2100},'模擬測試');
  });
  document.getElementById('tog-autofetch').addEventListener('click',()=>{state.sync.autoFetch=!state.sync.autoFetch;saveState();renderSettings();});
  document.getElementById('btn-fetch-now').addEventListener('click',()=>{state.sync.cloudUrl=document.getElementById('set-cloud-url').value.trim();saveState();fetchCloudJson(false);});
  document.getElementById('set-cloud-url').addEventListener('change',e=>{state.sync.cloudUrl=e.target.value.trim();saveState();});
  document.getElementById('inp-xml').addEventListener('change',e=>{if(e.target.files?.[0]) importExportXml(e.target.files[0]);});
  document.getElementById('btn-apply-json').addEventListener('click',()=>{
    try{
      const obj = JSON.parse(document.getElementById('inp-json-paste').value.trim());
      if(!applyHealthPayload(obj,'JSON 快貼',{force:true})) showToast('沒有可辨識的健康欄位');
    }catch(e){showToast('JSON 格式錯誤');}
  });
  document.getElementById('tog-sleepp').addEventListener('click',()=>{state.profile.sleepProtect=!state.profile.sleepProtect;saveState();renderSettings();});
  document.getElementById('tog-nostarch').addEventListener('click',()=>{state.profile.dinnerNoStarch=!state.profile.dinnerNoStarch;saveState();renderSettings();});
  document.getElementById('p-pmode').addEventListener('change',e=>{state.profile.proteinMode=e.target.value;renderSettings();});
  document.getElementById('btn-save-profile').addEventListener('click',()=>{
    const pr = state.profile;
    pr.mode = document.getElementById('p-mode').value;
    pr.fixedBase = num(document.getElementById('p-fixedBase').value,1285);
    pr.gender = document.getElementById('p-gender').value;
    pr.height = num(document.getElementById('p-height').value,160);
    pr.age = num(document.getElementById('p-age').value,32);
    pr.baseMult = num(document.getElementById('p-mult').value,1.2);
    pr.deficit = num(document.getElementById('p-deficit').value,400);
    pr.eatBackRatio = num(document.getElementById('p-eatback').value,0.5);
    pr.proteinMode = document.getElementById('p-pmode').value;
    const pval = num(document.getElementById('p-pval').value,pr.proteinMode==='fixed'?120:2.3);
    if(pr.proteinMode==='fixed') pr.fixedProtein = pval; else pr.proteinPerLbm = pval;
    pr.fatPct = num(document.getElementById('p-fat').value,28);
    pr.eatBackAlloc = document.getElementById('p-alloc').value;
    pr.sleepThreshold = num(document.getElementById('p-slth').value,6);
    pr.sleepBonus = num(document.getElementById('p-slb').value,80);
    saveState(); renderAll(); showToast('設定已更新，每日預算已重算');
  });
  document.getElementById('btn-save-ai').addEventListener('click',()=>{
    state.ai.apiKey = document.getElementById('ai-key').value.trim();
    state.ai.model = document.getElementById('ai-model').value.trim() || 'gemini-2.5-flash';
    saveState(); showToast('AI 設定已儲存');
  });
  document.getElementById('btn-exp-json').addEventListener('click',()=>{
    const safe = {...state, ai:{apiKey:'',model:state.ai.model}};
    downloadFile(`diet-backup-${todayStr()}.json`, JSON.stringify(safe,null,2), 'application/json');
  });
  document.getElementById('inp-imp-json').addEventListener('change',e=>{
    const f = e.target.files?.[0]; if(!f) return;
    const fr = new FileReader();
    fr.onload = ()=>{
      try{
        const d = JSON.parse(fr.result);
        state = {...DEFAULT_STATE(), ...d, ai:state.ai};
        saveState(); renderAll(); showToast('已還原 JSON 備份');
      }catch{showToast('備份檔格式錯誤');}
    };
    fr.readAsText(f);
  });
  document.getElementById('btn-exp-csv').addEventListener('click',()=>{
    const rows = ['\uFEFF日期,餐別,品項,熱量kcal,蛋白g,脂肪g,碳水g,含澱粉'];
    Object.keys(state.days).sort().forEach(ds=>{
      (state.days[ds].logs||[]).forEach(l=>{
        rows.push([ds,l.meal||'',`"${String(l.name||'').replace(/"/g,'""')}"`,Math.round(l.kcal),l.p,l.f,l.c,l.hasStarch?'是':'否'].join(','));
      });
    });
    downloadFile(`diet-logs-${todayStr()}.csv`, rows.join('\n'), 'text/csv;charset=utf-8');
  });
  let armReset = false;
  document.getElementById('btn-clear-demo').addEventListener('click',e=>{
    if(!armReset){armReset=true; e.target.textContent='再點一次確認重設'; setTimeout(()=>{armReset=false;e.target.textContent='清空並重設示範';},3000); return;}
    localStorage.removeItem(STORE_KEY);
    state = DEFAULT_STATE();
    state.days = {[todayStr()]:{weight:0,bodyFat:0,sleep:0,deep:0,core:0,rem:0,activeKcal:0,steps:0,syncedAt:null,logs:[]}};
    saveState(); renderAll(); showToast('已清空為空白紀錄');
  });
}

function downloadFile(name,content,mime){
  const a = document.createElement('a');
  a.href = URL.createObjectURL(new Blob([content],{type:mime}));
  a.download = name; a.click();
  setTimeout(()=>URL.revokeObjectURL(a.href),1500);
}

/* ====== MODALS ====== */
function closeModal(){document.getElementById('modal-root').innerHTML='';}
function defaultMealByHour(){
  const h = new Date().getHours();
  if(h<10) return '早餐'; if(h<15) return '午餐'; if(h<21) return '晚餐'; return '點心';
}

function openAddModal(mode='photo'){
  addMode = mode;
  const root = document.getElementById('modal-root');
  const mealDef = defaultMealByHour();
  root.innerHTML = `<div class="modal" id="m-bg"><div class="sheet">
    <div class="sheet-handle"></div>
    <div class="row-between" style="margin-bottom:10px">
      <div style="font-size:17px;font-weight:800">記錄飲食</div>
      <select id="m-meal" style="width:auto;padding:6px 10px;border-radius:999px">
        ${['早餐','午餐','晚餐','點心'].map(m=>`<option ${m===mealDef?'selected':''}>${m}</option>`).join('')}
      </select>
    </div>
    <div class="seg">
      <button data-am="photo" class="${mode==='photo'?'active':''}">拍照辨識</button>
      <button data-am="text" class="${mode==='text'?'active':''}">文字分析</button>
      <button data-am="search" class="${mode==='search'?'active':''}">搜尋資料庫</button>
    </div>
    <div id="add-body"></div>
    <div id="stage-box" style="margin-top:14px"></div>
  </div></div>`;
  document.getElementById('m-bg').addEventListener('click',e=>{if(e.target.id==='m-bg') closeModal();});
  document.querySelectorAll('[data-am]').forEach(b=>b.addEventListener('click',()=>{addMode=b.dataset.am;renderAddBody();}));
  document.getElementById('m-meal').addEventListener('change',renderStage);
  renderAddBody(); renderStage();
}

function renderAddBody(){
  document.querySelectorAll('[data-am]').forEach(b=>b.classList.toggle('active',b.dataset.am===addMode));
  const box = document.getElementById('add-body');
  if(!box) return;
  if(addMode==='photo'){
    box.innerHTML = `
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px">
        <label class="btn" style="cursor:pointer">📷 拍攝餐點<input type="file" id="inp-cam" accept="image/*" capture="environment" class="hidden"></label>
        <label class="btn sec" style="cursor:pointer">從相簿選取<input type="file" id="inp-alb" accept="image/*" class="hidden"></label>
      </div>
      <div id="img-prev-wrap">${pendingImgB64?`<img class="preview-img" src="data:${pendingImgMime};base64,${pendingImgB64}">`:''}</div>
      <button class="btn mint" id="btn-run-vision" ${pendingImgB64?'':'disabled'}>AI 辨識熱量與營養素</button>
      <div class="hint" id="vision-msg">${state.ai.apiKey?'拍下整份餐點，自動估算卡路里、蛋白、脂肪與碳水。':'提示：需在「設定」填入 Gemini API 金鑰才會啟用拍照 AI，或先切換至「文字分析／搜尋資料庫」。'}</div>
    `;
    const onFile = async e=>{
      const f = e.target.files?.[0]; if(!f) return;
      const c = await compressImage(f);
      pendingImgB64 = c.b64; pendingImgMime = c.mime;
      renderAddBody();
    };
    document.getElementById('inp-cam').addEventListener('change',onFile);
    document.getElementById('inp-alb').addEventListener('change',onFile);
    document.getElementById('btn-run-vision').addEventListener('click',async()=>{
      const msg = document.getElementById('vision-msg');
      msg.textContent='辨識中…';
      try{
        const prompt = '請辨識圖片中所有食物與台灣常見份量，只回傳純 JSON 陣列（不要其他文字）：[{"name":"品名","kcal":數字,"protein":數字,"fat":數字,"carbs":數字,"hasStarch":0或1}]';
        const items = await callGeminiFood([{text:prompt},{inline_data:{mime_type:pendingImgMime,data:pendingImgB64}}]);
        stagingItems.push(...items);
        msg.textContent=`已辨識 ${items.length} 項，請在下方確認份量後加入。`;
        renderStage();
      }catch(err){
        msg.textContent = err.message==='NO_KEY' ? '尚未設定 Gemini API 金鑰，請至右下角「設定」填寫。' : `辨識失敗：${err.message}`;
      }
    });
  } else if(addMode==='text'){
    box.innerHTML = `
      <textarea id="txt-desc" rows="3" placeholder="例如：2顆水煮蛋、1根香蕉、無糖黑咖啡&#10;或：舒肥雞胸肉 四季沙拉 去醬"></textarea>
      <button class="btn mint" style="margin-top:8px" id="btn-run-text">分析這餐營養</button>
      <div class="hint" id="text-msg">${state.ai.apiKey?'已啟用 Gemini AI 結構化解析（失敗時自動切換離線食物庫）。':'未填 API 金鑰，會自動使用內建台灣食物庫智慧斷詞解析。'}</div>
    `;
    document.getElementById('btn-run-text').addEventListener('click',async()=>{
      const val = document.getElementById('txt-desc').value.trim();
      if(!val) return;
      const msg = document.getElementById('text-msg');
      msg.textContent='解析中…';
      let items = [];
      if(state.ai.apiKey){
        try{
          const prompt = `請分析這段台灣飲食描述並估算總熱量與營養素，只回傳純 JSON 陣列：[{"name":"品名","kcal":數字,"protein":數字,"fat":數字,"carbs":數字,"hasStarch":0或1}]。描述：${val}`;
          items = await callGeminiFood([{text:prompt}]);
        }catch{items = parseTextOffline(val);}
      } else {
        items = parseTextOffline(val);
      }
      if(!items.length){msg.textContent='找不到對應項目，試著寫更明確的品名或改用「搜尋資料庫」。'; return;}
      stagingItems.push(...items);
      msg.textContent=`已解析 ${items.length} 項，請在下方微調倍率並加入。`;
      renderStage();
    });
  } else if(addMode==='search'){
    box.innerHTML = `
      <div style="display:flex;gap:8px">
        <input id="srch-q" placeholder="搜尋台灣食物或包裝食品…">
        <button class="btn sm sec" id="btn-off" style="white-space:nowrap">線上查</button>
      </div>
      <div id="srch-res" style="max-height:200px;overflow:auto;margin-top:8px"></div>
    `;
    const draw = (items)=>{
      document.getElementById('srch-res').innerHTML = items.map(f=>`
        <div class="food-item">
          <div>
            <div style="font-size:13.5px;font-weight:600">${esc(f.name)} ${f.source==='OFF'?'<span class="badge">線上</span>':''}</div>
            <div style="font-size:11px;color:var(--muted)">${f.kcal} kcal · P${f.p} F${f.f} C${f.c}</div>
          </div>
          <button class="btn sm" data-pick-f="${f.id}">＋</button>
        </div>`).join('') || `<div class="hint" style="text-align:center;padding:12px">無符合結果</div>`;
      document.querySelectorAll('[data-pick-f]').forEach(btn=>{
        btn.addEventListener('click',()=>{
          const f = items.find(x=>x.id===btn.dataset.pickF);
          if(!f) return;
          stagingItems.push({id:uid(),name:f.name,mult:1,baseKcal:f.kcal,baseP:f.p,baseF:f.f,baseC:f.c,kcal:f.kcal,p:f.p,f:f.f,c:f.c,hasStarch:f.st?1:0,source:f.source||'食物庫'});
          renderStage();
        });
      });
    };
    const filterLocal = q => {
      const kw = (q||'').trim().toLowerCase();
      return allFoods().filter(f=>!kw||f.name.toLowerCase().includes(kw)).slice(0,25);
    };
    draw(filterLocal(''));
    document.getElementById('srch-q').addEventListener('input',e=>draw(filterLocal(e.target.value)));
    document.getElementById('btn-off').addEventListener('click',async()=>{
      const q = document.getElementById('srch-q').value.trim(); if(!q) return;
      document.getElementById('srch-res').innerHTML='<div class="hint">查詢 Open Food Facts 中…</div>';
      try{const res = await searchOFF(q); draw(res);}catch{document.getElementById('srch-res').innerHTML='<div class="hint">線上查詢失敗，請改用離線食物庫</div>';}
    });
  } else {
    box.innerHTML = `<div class="hint">已選擇品項，可直接在下方確認倍率後加入。</div>`;
  }
}

function renderStage(){
  const box = document.getElementById('stage-box');
  if(!box) return;
  if(!stagingItems.length){box.innerHTML='';return;}
  const meal = document.getElementById('m-meal')?.value || '餐點';
  const sum = sumLogs(stagingItems);
  const warnStarch = state.profile.dinnerNoStarch && meal==='晚餐' && stagingItems.some(x=>x.hasStarch);
  box.innerHTML = `
    <div style="border-top:1px solid var(--line);padding-top:12px">
      <div class="row-between" style="margin-bottom:8px">
        <strong style="font-size:14px">辨識結果確認（${stagingItems.length}）</strong>
        <span style="font-size:12.5px;color:var(--gold);font-weight:700">${Math.round(sum.kcal)} kcal · P${r1(sum.p)}</span>
      </div>
      ${warnStarch?'<div class="status-pill warn" style="width:100%;justify-content:center;margin:0 0 8px">⚠️ 晚餐無澱粉提醒：清單中有含澱粉品項</div>':''}
      ${stagingItems.map(x=>`
        <div class="stage-item">
          <div class="row-between">
            <div style="font-weight:600;font-size:13.5px">${esc(x.name)} ${x.hasStarch?'<span class="badge amber">澱粉</span>':''}</div>
            <button style="color:var(--danger);font-size:13px" data-rm-st="${x.id}">移除</button>
          </div>
          <div class="hint">${Math.round(x.kcal)} kcal · P${x.p}g / F${x.f}g / C${x.c}g</div>
          <div class="mult-row">
            ${[0.5,1,1.5,2].map(m=>`<button class="chip ${x.mult===m?'active':''}" data-ml-id="${x.id}" data-ml-v="${m}">${m}×</button>`).join('')}
          </div>
        </div>`).join('')}
      <button class="btn" id="btn-commit-logs">加入今日紀錄（${Math.round(sum.kcal)} kcal）</button>
    </div>
  `;
  document.querySelectorAll('[data-rm-st]').forEach(b=>b.addEventListener('click',()=>{stagingItems=stagingItems.filter(x=>x.id!==b.dataset.rmSt);renderStage();}));
  document.querySelectorAll('[data-ml-id]').forEach(b=>b.addEventListener('click',()=>{
    const it = stagingItems.find(x=>x.id===b.dataset.mlId); if(!it) return;
    const m = parseFloat(b.dataset.mlV); it.mult=m;
    it.kcal=Math.round(it.baseKcal*m); it.p=r1(it.baseP*m); it.f=r1(it.baseF*m); it.c=r1(it.baseC*m);
    renderStage();
  }));
  document.getElementById('btn-commit-logs').addEventListener('click',()=>{
    const day = getDay(state.selectedDate);
    const tStr = new Date().toLocaleTimeString('zh-TW',{hour:'2-digit',minute:'2-digit',hour12:false});
    stagingItems.forEach(x=>day.logs.push({id:uid(),meal,name:x.name,kcal:x.kcal,p:x.p,f:x.f,c:x.c,hasStarch:x.hasStarch,time:tStr}));
    stagingItems=[]; pendingImgB64='';
    saveState(); closeModal(); renderAll(); showToast(`已加入 ${meal} 紀錄`);
  });
}

function openMetricModal(){
  const d = getDay(state.selectedDate);
  document.getElementById('modal-root').innerHTML = `<div class="modal" id="m-bg"><div class="sheet">
    <div class="sheet-handle"></div>
    <div style="font-size:17px;font-weight:800;margin-bottom:8px">手動更新今日身體數據</div>
    <div class="form-grid">
      <div class="field"><label>體重 (kg)</label><input type="number" step="0.1" id="ed-w" value="${d.weight||''}"></div>
      <div class="field"><label>體脂率 (%)</label><input type="number" step="0.1" id="ed-bf" value="${d.bodyFat||''}"></div>
      <div class="field"><label>睡眠 (h)</label><input type="number" step="0.1" id="ed-sl" value="${d.sleep||''}"></div>
      <div class="field"><label>活動能量 (kcal)</label><input type="number" id="ed-ak" value="${d.activeKcal||''}"></div>
      <div class="field"><label>步數</label><input type="number" id="ed-st" value="${d.steps||''}"></div>
    </div>
    <div style="display:flex;gap:8px;margin-top:14px">
      <button class="btn sec" id="ed-cancel">取消</button>
      <button class="btn" id="ed-save">更新並重算</button>
    </div>
  </div></div>`;
  document.getElementById('m-bg').addEventListener('click',e=>{if(e.target.id==='m-bg') closeModal();});
  document.getElementById('ed-cancel').addEventListener('click',closeModal);
  document.getElementById('ed-save').addEventListener('click',()=>{
    const w=num(document.getElementById('ed-w').value), bf=num(document.getElementById('ed-bf').value),
          sl=num(document.getElementById('ed-sl').value), ak=num(document.getElementById('ed-ak').value),
          st=num(document.getElementById('ed-st').value);
    if(w>0) d.weight=r1(w);
    if(bf>0) d.bodyFat=r1(bf);
    if(sl>0){d.sleep=r1(sl); d.deep=r1(sl*0.18); d.core=r1(sl*0.55); d.rem=r1(sl*0.27); d.sleepEst=true;}
    if(ak>=0) d.activeKcal=Math.round(ak);
    if(st>=0) d.steps=Math.round(st);
    d.syncedAt='手動'; simOverride=null;
    saveState(); closeModal(); renderAll(); showToast('已更新並重算每日預算');
  });
}

function openEditLog(id){
  const d = getDay(state.selectedDate);
  const it = d.logs.find(x=>x.id===id); if(!it) return;
  document.getElementById('modal-root').innerHTML = `<div class="modal" id="m-bg"><div class="sheet">
    <div class="sheet-handle"></div>
    <div style="font-size:17px;font-weight:800;margin-bottom:8px">編輯餐點紀錄</div>
    <div class="field"><label>品項名稱</label><input id="el-name" value="${esc(it.name)}"></div>
    <div class="form-grid">
      <div class="field"><label>餐別</label><select id="el-meal">${['早餐','午餐','晚餐','點心'].map(m=>`<option ${m===it.meal?'selected':''}>${m}</option>`).join('')}</select></div>
      <div class="field"><label>熱量 (kcal)</label><input type="number" id="el-k" value="${Math.round(it.kcal)}"></div>
      <div class="field"><label>蛋白 (g)</label><input type="number" step="0.1" id="el-p" value="${it.p}"></div>
      <div class="field"><label>脂肪 (g)</label><input type="number" step="0.1" id="el-f" value="${it.f}"></div>
      <div class="field"><label>碳水 (g)</label><input type="number" step="0.1" id="el-c" value="${it.c}"></div>
    </div>
    <div style="display:flex;gap:8px;margin-top:14px">
      <button class="btn danger" id="el-del">刪除</button>
      <button class="btn" id="el-save">儲存</button>
    </div>
  </div></div>`;
  document.getElementById('m-bg').addEventListener('click',e=>{if(e.target.id==='m-bg') closeModal();});
  document.getElementById('el-del').addEventListener('click',()=>{d.logs=d.logs.filter(x=>x.id!==id);saveState();closeModal();renderAll();});
  document.getElementById('el-save').addEventListener('click',()=>{
    it.name=document.getElementById('el-name').value.trim()||it.name;
    it.meal=document.getElementById('el-meal').value;
    it.kcal=Math.round(num(document.getElementById('el-k').value));
    it.p=r1(num(document.getElementById('el-p').value));
    it.f=r1(num(document.getElementById('el-f').value));
    it.c=r1(num(document.getElementById('el-c').value));
    saveState(); closeModal(); renderAll();
  });
}

function openCustomFoodModal(){
  document.getElementById('modal-root').innerHTML = `<div class="modal" id="m-bg"><div class="sheet">
    <div class="sheet-handle"></div>
    <div style="font-size:17px;font-weight:800;margin-bottom:8px">新增自訂食物</div>
    <div class="field"><label>食物名稱</label><input id="cf-name" placeholder="例：公司自助餐滷雞腿"></div>
    <div class="form-grid">
      <div class="field"><label>熱量 (kcal)</label><input type="number" id="cf-k" value="0"></div>
      <div class="field"><label>蛋白 (g)</label><input type="number" step="0.1" id="cf-p" value="0"></div>
      <div class="field"><label>脂肪 (g)</label><input type="number" step="0.1" id="cf-f" value="0"></div>
      <div class="field"><label>碳水 (g)</label><input type="number" step="0.1" id="cf-c" value="0"></div>
    </div>
    <div class="row-between" style="margin-top:10px">
      <span style="font-size:13px">含澱粉（晚餐提醒）</span>
      <button class="toggle" id="cf-st"></button>
    </div>
    <button class="btn" style="margin-top:14px" id="cf-save">儲存到食物庫</button>
  </div></div>`;
  let st=0;
  document.getElementById('m-bg').addEventListener('click',e=>{if(e.target.id==='m-bg') closeModal();});
  document.getElementById('cf-st').addEventListener('click',e=>{st=st?0:1;e.target.classList.toggle('on',!!st);});
  document.getElementById('cf-save').addEventListener('click',()=>{
    const name=document.getElementById('cf-name').value.trim(); if(!name) return;
    state.customFoods.unshift({id:'c_'+uid(),name,unit:'份',g:100,kcal:Math.round(num(document.getElementById('cf-k').value)),p:r1(num(document.getElementById('cf-p').value)),f:r1(num(document.getElementById('cf-f').value)),c:r1(num(document.getElementById('cf-c').value)),st});
    saveState(); closeModal(); renderFoods(); showToast('已新增自訂食物');
  });
}

function openCalendarModal(){
  document.getElementById('modal-root').innerHTML = `<div class="modal" id="m-bg"><div class="sheet">
    <div class="sheet-handle"></div>
    <div class="row-between">
      <div style="font-size:16px;font-weight:800">${state.selectedDate.slice(0,7)}</div>
      <button class="btn sm sec" id="cal-today">回到今天</button>
    </div>
    ${buildCalendarHtml(state.selectedDate, true)}
    <div class="hint" style="margin-top:10px;text-align:center">綠點＝當日達標 · 紅點＝當日超出預算</div>
  </div></div>`;
  document.getElementById('m-bg').addEventListener('click',e=>{if(e.target.id==='m-bg') closeModal();});
  document.getElementById('cal-today').addEventListener('click',()=>{state.selectedDate=todayStr();simOverride=null;closeModal();renderAll();});
  document.querySelectorAll('[data-pick-date]').forEach(el=>el.addEventListener('click',()=>{
    state.selectedDate=el.dataset.pickDate; simOverride=null; closeModal(); renderAll();
  }));
}

function applyTheme(){
  document.documentElement.setAttribute('data-theme', state.theme||'dark');
  document.getElementById('meta-theme').content = state.theme==='dark'?'#0E0D0B':'#F5F2EB';
}

function switchTab(t){
  activeTab = t;
  ['today','trends','foods','settings'].forEach(k=>{
    document.getElementById('view-'+k).classList.toggle('hidden', k!==t);
  });
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.toggle('active', b.dataset.tab===t));
  document.getElementById('fab-snap').classList.toggle('hidden', t==='settings' || t==='foods');
  renderAll();
}

function renderAll(){
  applyTheme();
  renderHeader();
  if(activeTab==='today') renderToday();
  else if(activeTab==='trends') renderTrends();
  else if(activeTab==='foods') renderFoods();
  else if(activeTab==='settings') renderSettings();
}

/* ====== INIT ====== */
document.getElementById('btn-theme').addEventListener('click',()=>{state.theme=state.theme==='dark'?'light':'dark';saveState();renderAll();});
document.getElementById('btn-cal').addEventListener('click',openCalendarModal);
document.getElementById('btn-top-add').addEventListener('click',()=>openAddModal('text'));
document.getElementById('btn-nav-plus').addEventListener('click',()=>openAddModal('text'));
document.getElementById('fab-snap').addEventListener('click',()=>openAddModal('photo'));
document.querySelectorAll('.nav-btn').forEach(b=>b.addEventListener('click',()=>switchTab(b.dataset.tab)));

window.addEventListener('hashchange', parseHealthFromUrl);
document.addEventListener('visibilitychange',()=>{
  if(document.visibilityState==='visible' && state.sync.autoFetch && state.sync.cloudUrl && Date.now()-(state.sync.lastFetchAt||0)>60000){
    fetchCloudJson(true);
  }
});

parseHealthFromUrl();
if(state.sync.autoFetch && state.sync.cloudUrl) fetchCloudJson(true);
switchTab('today');
})();
</script>
</body>
</html>
