<!doctype html><html><head><meta charset=utf8><meta name=viewport content="width=device-width,initial-scale=1,viewport-fit=cover"><style>:root{color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}html{scroll-padding-top:env(safe-area-inset-top,0px)}body{margin:0;padding:0;font:14px -apple-system,BlinkMacSystemFont,sans-serif;background:#fff;color:#000}img{max-width:100%}[hidden]:not([hidden=until-found i]){display:none!important}</style></head><body>
<title>Nhịp Ngày</title>
<meta name="claude:search" content="Ứng dụng quản lý thời gian trong ngày bằng tiếng Việt: timeline theo giờ và danh sách việc có giờ bắt đầu, giờ kết thúc, checklist tick hoàn thành, ghi chú cuối ngày, lịch tháng, thống kê tiến độ và mục tiêu. Giao diện pastel, dùng tốt trên điện thoại. Giống daily planner, time blocking, to-do list.">
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700&family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700&display=swap">
<style>
/* Layout: một cột rộng tối đa 560px, thanh tiêu đề dính trên, thanh tab cố định dưới (kiểu app điện thoại).
   Màu: nền xanh xám rất nhạt, mực xanh navy; ba nhóm việc dùng ba màu pastel riêng (xanh dương, cam đào, xanh bạc hà). */
:root{
  --bg:#F1F5FA; --surface:#FFFFFF; --surface2:#F6F8FC; --ink:#1B2740; --muted:#667388; --line:#DDE5F0;
  --accent:#2D4B86; --accent-ink:#FFFFFF; --accent-soft:#E1E9F7;
  --ok:#2E8B64; --ok-soft:#D9F0E4; --chk-ink:#FFFFFF; --now:#E04F5F;
  --work-bg:#D9E7FC; --work-bd:#B3CCF3; --work-fg:#24508F;
  --study-bg:#FFE5D2; --study-bd:#F7C9A8; --study-fg:#9C4D14;
  --other-bg:#DCF2E6; --other-bd:#B6E0CA; --other-fg:#27704F;
  --ph-bg:#FFDCE0; --ph-fg:#A82C3B; --pm-bg:#FFF0C4; --pm-fg:#7C5800; --pl-bg:#E6EBF3; --pl-fg:#566378;
  --scrim:rgba(14,22,40,.45);
  --shadow:0 1px 2px rgba(27,39,64,.06),0 8px 24px rgba(27,39,64,.06);
  --font-body:"Be Vietnam Pro",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;
  --font-display:"Bricolage Grotesque","Be Vietnam Pro",system-ui,sans-serif;
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){
    --bg:#0F1626; --surface:#172036; --surface2:#1B2640; --ink:#E8EEFA; --muted:#9AA7BF; --line:#2A3753;
    --accent:#8FB0F0; --accent-ink:#0F1A33; --accent-soft:#22304F;
    --ok:#5CCB9B; --ok-soft:#1D3A2E; --chk-ink:#0F2A1F; --now:#FF7A88;
    --work-bg:#22385F; --work-bd:#34518A; --work-fg:#BBD3FA;
    --study-bg:#4A3220; --study-bd:#6E4A2F; --study-fg:#FFCBA6;
    --other-bg:#1F4034; --other-bd:#2F5E4C; --other-fg:#BDE8D1;
    --ph-bg:#4D2229; --ph-fg:#FFB7BF; --pm-bg:#46390F; --pm-fg:#F6DC8A; --pl-bg:#26334B; --pl-fg:#A9B6CC;
    --scrim:rgba(0,0,0,.6); --shadow:0 1px 2px rgba(0,0,0,.3);
    color-scheme:dark;
  }
}
:root[data-theme="dark"]{
  --bg:#0F1626; --surface:#172036; --surface2:#1B2640; --ink:#E8EEFA; --muted:#9AA7BF; --line:#2A3753;
  --accent:#8FB0F0; --accent-ink:#0F1A33; --accent-soft:#22304F;
  --ok:#5CCB9B; --ok-soft:#1D3A2E; --chk-ink:#0F2A1F; --now:#FF7A88;
  --work-bg:#22385F; --work-bd:#34518A; --work-fg:#BBD3FA;
  --study-bg:#4A3220; --study-bd:#6E4A2F; --study-fg:#FFCBA6;
  --other-bg:#1F4034; --other-bd:#2F5E4C; --other-fg:#BDE8D1;
  --ph-bg:#4D2229; --ph-fg:#FFB7BF; --pm-bg:#46390F; --pm-fg:#F6DC8A; --pl-bg:#26334B; --pl-fg:#A9B6CC;
  --scrim:rgba(0,0,0,.6); --shadow:0 1px 2px rgba(0,0,0,.3);
  color-scheme:dark;
}
*{box-sizing:border-box}
html{-webkit-text-size-adjust:100%}
body{
  background:var(--bg); color:var(--ink); font-family:var(--font-body); font-size:15px; line-height:1.5;
  padding-block:0 calc(92px + env(safe-area-inset-bottom,0px));
  padding-left:max(16px,env(safe-area-inset-left,0px)); padding-right:max(16px,env(safe-area-inset-right,0px));
  font-variant-numeric:tabular-nums;
}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:30}
button,input,textarea{font:inherit;color:inherit}
button{cursor:pointer;background:none;border:0;padding:0}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
.wrap{max-width:560px;margin:0 auto}
.appbar{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--bg);display:flex;align-items:center;justify-content:space-between;padding:12px 0 10px;gap:12px}
.brand{display:flex;align-items:center;gap:10px;font-family:var(--font-display);font-weight:700;font-size:19px;letter-spacing:-.01em}
.brand svg{flex:none}
.status{display:inline-flex;align-items:center;gap:6px;font-size:12px;color:var(--muted);background:var(--surface);border:1px solid var(--line);border-radius:99px;padding:3px 10px;white-space:nowrap}
.status i{width:7px;height:7px;border-radius:50%;background:var(--muted)}
.status.sync i{background:var(--ok)} .status.saving i{background:#E0A526} .status.err i{background:var(--now)}
main{display:flex;flex-direction:column;gap:14px;padding-bottom:8px}
h1,h2,h3{margin:0;font-family:var(--font-display);font-weight:700;letter-spacing:-.01em}
h2{font-size:17px}
.card{background:var(--surface);border:1px solid var(--line);border-radius:16px;padding:16px;box-shadow:var(--shadow)}
.card>h2{margin-bottom:10px}
.muted{color:var(--muted)}
.small{font-size:12.5px}
/* Đầu ngày */
.dayhead{display:flex;align-items:center;justify-content:space-between;gap:10px}
.dayhead h1{font-size:28px;line-height:1.1}
.dayhead .sub{color:var(--muted);font-size:14px;display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-top:2px}
.navbtns{display:flex;gap:6px;flex:none}
.ib{width:40px;height:40px;border-radius:12px;background:var(--surface);border:1px solid var(--line);display:grid;place-items:center}
.ib:active{background:var(--accent-soft)}
.tb{height:40px;padding:0 14px;border-radius:12px;background:var(--surface);border:1px solid var(--line);font-weight:600;font-size:13px}
.chip{display:inline-flex;align-items:center;border-radius:99px;padding:2px 9px;font-size:12px;font-weight:600;border:1px solid transparent;white-space:nowrap}
.c-work{background:var(--work-bg);border-color:var(--work-bd);color:var(--work-fg)}
.c-study{background:var(--study-bg);border-color:var(--study-bd);color:var(--study-fg)}
.c-other{background:var(--other-bg);border-color:var(--other-bd);color:var(--other-fg)}
.chip.today{background:var(--accent);color:var(--accent-ink)}
.pill{display:inline-flex;align-items:center;border-radius:6px;padding:1px 7px;font-size:11.5px;font-weight:600;white-space:nowrap}
.p-high{background:var(--ph-bg);color:var(--ph-fg)} .p-mid{background:var(--pm-bg);color:var(--pm-fg)} .p-low{background:var(--pl-bg);color:var(--pl-fg)}
/* Tóm tắt */
.sum-top{display:flex;align-items:flex-end;justify-content:space-between;gap:12px;margin-bottom:12px}
.big{font-family:var(--font-display);font-size:34px;font-weight:700;line-height:1}
.big span{font-size:20px;color:var(--muted);font-weight:500}
.pct{font-family:var(--font-display);font-size:34px;font-weight:700;color:var(--ok);line-height:1}
.prog{height:9px;border-radius:99px;background:var(--line);overflow:hidden}
.prog>i{display:block;height:100%;border-radius:99px;background:var(--ok);transition:width .3s}
.prog.c-work>i{background:var(--work-fg)} .prog.c-study>i{background:var(--study-fg)} .prog.c-other>i{background:var(--other-fg)}
.prog.c-work,.prog.c-study,.prog.c-other{background:var(--line);border:0}
.sumline{display:flex;justify-content:space-between;gap:10px;margin-top:10px;font-size:13px;color:var(--muted);flex-wrap:wrap}
/* Đang diễn ra */
.nowcard{background:var(--accent-soft);border:1px solid var(--line);border-radius:16px;padding:14px 16px;display:flex;flex-direction:column;gap:8px}
.nowcard .eyebrow{font-size:11.5px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;color:var(--accent);display:flex;align-items:center;gap:8px}
.nowcard .eyebrow i{width:8px;height:8px;border-radius:50%;background:var(--now);animation:pulse 1.8s ease-in-out infinite}
@keyframes pulse{50%{opacity:.35}}
.nowcard .nt{font-weight:600;font-size:17px;line-height:1.3;min-width:0;overflow-wrap:anywhere}
.nowrow{display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.cd{font-family:var(--font-display);font-weight:700;font-size:22px}
.nowcard .prog{background:var(--surface)}
.btn{height:40px;border-radius:12px;padding:0 16px;font-weight:600;background:var(--accent);color:var(--accent-ink);display:inline-flex;align-items:center;gap:8px;justify-content:center}
.btn.ghost{background:var(--surface);color:var(--ink);border:1px solid var(--line)}
.btn.danger{background:var(--ph-bg);color:var(--ph-fg)}
.btn.sm{height:34px;font-size:13px;padding:0 12px}
/* Chuyển đổi */
.viewbar{display:flex;align-items:center;justify-content:space-between;gap:10px}
.toggle{display:inline-flex;background:var(--surface);border:1px solid var(--line);border-radius:12px;padding:3px}
.toggle button{padding:6px 14px;border-radius:9px;font-size:13.5px;font-weight:600;color:var(--muted)}
.toggle button[aria-pressed="true"]{background:var(--accent);color:var(--accent-ink)}
/* Checkbox */
.chk{width:26px;height:26px;border-radius:50%;border:2px solid currentColor;display:grid;place-items:center;flex:none;color:inherit;opacity:.85}
.chk svg{opacity:0}
.done .chk{background:var(--ok);border-color:var(--ok);color:var(--chk-ink);opacity:1}
.done .chk svg{opacity:1}
/* Timeline */
.tl{position:relative;margin-top:4px}
.tl .hr{position:absolute;left:0;right:0;border-top:1px solid var(--line)}
.tl .hl{position:absolute;left:0;top:-9px;width:38px;font-size:11.5px;color:var(--muted);background:var(--bg)}
.blk{position:absolute;border-radius:12px;border:1px solid;padding:5px 8px;display:flex;gap:8px;align-items:flex-start;overflow:hidden;cursor:pointer;min-width:0}
.blk .chk{width:22px;height:22px;margin-top:1px}
.blk .bt{min-width:0;display:flex;flex-direction:column;flex:1}
.blk .t{font-weight:600;font-size:13.5px;line-height:1.25;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.blk .m{font-size:11.5px;opacity:.85}
.blk .pill{align-self:flex-start;margin-top:2px}
.blk.done{opacity:.6}
.blk.done .t,.item.done .tt{text-decoration:line-through}
.blk.cur,.item.cur{box-shadow:0 0 0 2px var(--accent)}
.nowline{position:absolute;left:38px;right:0;height:2px;background:var(--now);z-index:5;pointer-events:none}
.nowline::before{content:"";position:absolute;left:-4px;top:-3px;width:8px;height:8px;border-radius:50%;background:var(--now)}
.nowline b{position:absolute;right:0;top:-18px;font-size:11px;color:var(--now);font-weight:700;background:var(--bg);padding:0 4px;border-radius:4px}
/* Danh sách */
.list{display:flex;flex-direction:column;gap:8px}
.item{display:flex;gap:12px;align-items:center;background:var(--surface);border:1px solid var(--line);border-radius:14px;padding:12px;cursor:pointer;min-width:0}
.item .chk{color:var(--muted)}
.item.done .chk{color:var(--chk-ink)}
.item .tm{display:flex;flex-direction:column;align-items:flex-start;font-size:13px;line-height:1.25;width:46px;flex:none}
.item .tm b{font-size:14.5px}
.item .tm span{color:var(--muted)}
.item .tx{min-width:0;flex:1}
.item .tt{font-weight:600;line-height:1.3;overflow-wrap:anywhere}
.item.done{opacity:.65}
.item .mt{display:flex;gap:6px;flex-wrap:wrap;align-items:center;margin-top:5px}
.item .du{font-size:12px;color:var(--muted)}
.empty{background:var(--surface);border:1px dashed var(--line);border-radius:16px;padding:22px 16px;text-align:center;color:var(--muted);display:flex;flex-direction:column;gap:12px;align-items:center}
/* Ghi chú */
label.lb{display:block;font-weight:600;font-size:13.5px;margin:12px 0 6px}
label.lb:first-of-type{margin-top:0}
textarea,input[type=text],input[type=time],input[type=date]{width:100%;background:var(--surface2);border:1px solid var(--line);border-radius:12px;padding:10px 12px;line-height:1.5}
textarea{resize:vertical;min-height:92px}
input[type=time],input[type=date]{min-height:44px}
.dayactions{display:flex;gap:8px;flex-wrap:wrap}
/* Tháng */
.mhead{display:flex;align-items:center;justify-content:space-between;gap:10px}
.mhead h1{font-size:24px}
.grid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:4px}
.wdh{font-size:12px;color:var(--muted);text-align:center;font-weight:600;padding:4px 0}
.cell{aspect-ratio:1/1.12;border-radius:12px;border:1px solid var(--line);background:color-mix(in srgb,var(--ok-soft) calc(var(--p,0) * 1%),var(--surface));display:flex;flex-direction:column;align-items:center;justify-content:space-between;padding:5px 2px 4px;min-width:0}
.cell.blank{border:0;background:none;pointer-events:none}
.cell .n{font-weight:600;font-size:14px;line-height:1}
.cell.today{outline:2px solid var(--accent);outline-offset:-1px}
.cell .dots{display:flex;gap:3px;height:6px}
.cell .dots i{width:6px;height:6px;border-radius:50%}
.d-work{background:var(--work-fg)} .d-study{background:var(--study-fg)} .d-other{background:var(--other-fg)}
.cell .pc{font-size:10px;color:var(--muted);line-height:1;height:10px}
.legend{display:flex;gap:12px;flex-wrap:wrap;font-size:12.5px;color:var(--muted);margin-top:12px}
.legend span{display:inline-flex;gap:6px;align-items:center}
.legend i{width:8px;height:8px;border-radius:50%}
/* Thống kê */
.stats{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}
.stat{background:var(--surface2);border:1px solid var(--line);border-radius:14px;padding:12px}
.stat b{display:block;font-family:var(--font-display);font-size:26px;line-height:1.1}
.stat span{font-size:12.5px;color:var(--muted)}
.bars{display:flex;flex-direction:column;gap:12px}
.bar .bh{display:flex;justify-content:space-between;font-size:13.5px;margin-bottom:5px;gap:8px}
.goal{padding:12px 0;border-top:1px solid var(--line);display:flex;flex-direction:column;gap:6px;cursor:default}
.goal:first-of-type{border-top:0;padding-top:0}
.goal .gt{font-weight:600;overflow-wrap:anywhere}
.goal .gm{display:flex;justify-content:space-between;gap:8px;font-size:13px;color:var(--muted);flex-wrap:wrap}
.diary{display:flex;flex-direction:column;gap:10px}
.entry{background:var(--surface2);border:1px solid var(--line);border-radius:14px;padding:12px;text-align:left;width:100%;display:block}
.entry .ed{font-weight:700;font-size:13.5px;margin-bottom:4px;display:flex;justify-content:space-between;gap:8px}
.entry p{margin:0;white-space:pre-wrap;overflow-wrap:anywhere;font-size:14px}
.entry .nx{margin-top:8px;padding-top:8px;border-top:1px solid var(--line);color:var(--muted);font-size:13.5px}
/* Cài đặt */
.rrow{display:flex;gap:12px;align-items:center;padding:10px 0;border-top:1px solid var(--line);width:100%;text-align:left}
.rrow:first-of-type{border-top:0}
.rrow .tm{font-size:13px;width:92px;flex:none;font-weight:600}
.rrow .rt{min-width:0;flex:1;overflow-wrap:anywhere}
.head-actions{display:flex;justify-content:space-between;align-items:center;gap:8px;margin-bottom:6px}
.head-actions h2{margin:0}
/* Thanh tab */
.tabs{position:fixed;left:0;right:0;bottom:0;z-index:25;background:var(--surface);border-top:1px solid var(--line);padding:6px max(10px,env(safe-area-inset-left,0px)) calc(6px + env(safe-area-inset-bottom,0px)) max(10px,env(safe-area-inset-right,0px))}
.tabs div{max-width:560px;margin:0 auto;display:grid;grid-template-columns:repeat(4,1fr);gap:4px}
.tabs button{display:flex;flex-direction:column;align-items:center;gap:2px;padding:6px 2px;border-radius:12px;font-size:11.5px;font-weight:600;color:var(--muted)}
.tabs button[aria-current="page"]{color:var(--accent);background:var(--accent-soft)}
/* Hộp thoại */
.scrim{position:fixed;inset:0;background:var(--scrim);z-index:40}
.sheet{position:fixed;left:0;right:0;bottom:0;z-index:41;max-width:560px;margin:0 auto;background:var(--surface);border-radius:22px 22px 0 0;max-height:92vh;overflow:auto;
  padding:18px max(16px,env(safe-area-inset-left,0px)) calc(18px + env(safe-area-inset-bottom,0px)) max(16px,env(safe-area-inset-right,0px));box-shadow:0 -10px 40px rgba(0,0,0,.2)}
.sheet h2{font-size:20px;margin-bottom:14px}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.seg{display:flex;gap:6px;flex-wrap:wrap}
.seg label{position:relative;flex:1 1 auto}
.seg input{position:absolute;opacity:0;inset:0;width:100%;height:100%;margin:0;cursor:pointer}
.seg span{display:flex;justify-content:center;align-items:center;min-height:42px;padding:0 10px;border-radius:12px;border:1px solid var(--line);background:var(--surface2);font-weight:600;font-size:13.5px;text-align:center}
.seg input:checked+span{background:var(--accent);color:var(--accent-ink);border-color:var(--accent)}
.seg input:checked+span.c-work{background:var(--work-bg);color:var(--work-fg);border-color:var(--work-fg)}
.seg input:checked+span.c-study{background:var(--study-bg);color:var(--study-fg);border-color:var(--study-fg)}
.seg input:checked+span.c-other{background:var(--other-bg);color:var(--other-fg);border-color:var(--other-fg)}
.seg input:focus-visible+span{outline:2px solid var(--accent);outline-offset:2px}
.check{display:flex;gap:10px;align-items:center;margin-top:14px;font-size:14px}
.check input{width:20px;height:20px;accent-color:var(--accent)}
.err{color:var(--ph-fg);background:var(--ph-bg);border-radius:10px;padding:8px 12px;font-size:13.5px;margin-top:12px}
.sheetbtns{display:flex;gap:8px;margin-top:18px;flex-wrap:wrap}
.sheetbtns .btn{flex:1 1 auto}
.toast{position:fixed;left:50%;transform:translateX(-50%);bottom:calc(84px + env(safe-area-inset-bottom,0px));background:var(--ink);color:var(--bg);padding:10px 16px;border-radius:12px;font-size:13.5px;z-index:50;max-width:calc(100% - 32px)}
.fab{position:fixed;z-index:24;right:max(16px,env(safe-area-inset-right,0px));bottom:calc(80px + env(safe-area-inset-bottom,0px));width:56px;height:56px;border-radius:18px;background:var(--accent);color:var(--accent-ink);display:grid;place-items:center;box-shadow:0 8px 24px rgba(20,40,90,.3)}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>

<div class="wrap">
  <header class="appbar">
    <div class="brand">
      <svg width="28" height="28" viewBox="0 0 28 28" aria-hidden="true"><rect width="28" height="28" rx="9" fill="var(--accent)"/><path d="M14 7.5V14l4.2 2.6" fill="none" stroke="var(--accent-ink)" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/><circle cx="14" cy="14" r="8" fill="none" stroke="var(--accent-ink)" stroke-width="1.6" opacity=".55"/></svg>
      Nhịp Ngày
    </div>
    <span class="status" id="status" role="status"><i></i><span>Lưu trên thiết bị</span></span>
  </header>
  <main id="main"></main>
</div>
<button class="fab" id="fab" data-act="add" aria-label="Thêm việc mới"><svg width="26" height="26" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round"><path d="M12 5v14M5 12h14"/></svg></button>
<nav class="tabs" aria-label="Điều hướng"><div id="tabs"></div></nav>
<div id="sheet"></div>
<div id="toast" class="toast" hidden></div>

<script>
(function(){
'use strict';
var CATS={work:'Công việc',study:'Học tập',other:'Nhóm khác'};
var PRIOS={high:'Cao',mid:'Vừa',low:'Thấp'};
var WD=['Chủ nhật','Thứ hai','Thứ ba','Thứ tư','Thứ năm','Thứ sáu','Thứ bảy'];
var WDS=['T2','T3','T4','T5','T6','T7','CN'];
var LS='nhipngay.v1';

function $(s){return document.querySelector(s)}
function esc(s){return String(s==null?'':s).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]})}
function pad(n){return String(n).padStart(2,'0')}
function keyOf(d){return d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate())}
function parseKey(k){var p=k.split('-').map(Number);return new Date(p[0],p[1]-1,p[2])}
function addDays(k,n){var d=parseKey(k);d.setDate(d.getDate()+n);return keyOf(d)}
function todayKey(){return keyOf(new Date())}
function toMin(t){var p=t.split(':').map(Number);return p[0]*60+p[1]}
function fmtT(m){return pad(Math.floor(m/60))+':'+pad(m%60)}
function dur(m){var h=Math.floor(m/60),r=m%60;return h?(r?h+'g '+r+'p':h+'g'):r+'p'}
function uid(){return Math.random().toString(36).slice(2,9)}
function nowMin(){var d=new Date();return d.getHours()*60+d.getMinutes()}
function fmtDate(k){var d=parseKey(k);return d.getDate()+' tháng '+(d.getMonth()+1)+', '+d.getFullYear()}
function isKey(k){return /^\d{4}-\d{2}-\d{2}$/.test(k)}

/* ---------- Dữ liệu ---------- */
function cleanTask(t,keepDone){
  if(!t||typeof t!=='object')return null;
  var s=String(t.start||''),e=String(t.end||'');
  if(!/^\d{2}:\d{2}$/.test(s)||!/^\d{2}:\d{2}$/.test(e))return null;
  var a=toMin(s),b=toMin(e);
  if(!(a>=0&&b<=1440&&b>a))return null;
  var o={id:String(t.id||uid()).slice(0,40),title:String(t.title||'').slice(0,120),start:s,end:e,
    cat:CATS[t.cat]?t.cat:'other',prio:PRIOS[t.prio]?t.prio:'mid'};
  if(keepDone)o.done=!!t.done;
  if(t.rid)o.rid=String(t.rid).slice(0,40);
  return o;
}
function cleanDay(d){
  d=d&&typeof d==='object'?d:{};
  return {tasks:(Array.isArray(d.tasks)?d.tasks:[]).map(function(t){return cleanTask(t,true)}).filter(Boolean),
    note:String(d.note||'').slice(0,5000),next:String(d.next||'').slice(0,3000),u:Number(d.u)||0};
}
function cleanSettings(s){
  s=s&&typeof s==='object'?s:{};
  var goals=(Array.isArray(s.goals)?s.goals:[]).map(function(g){
    if(!g||typeof g!=='object'||!String(g.title||'').trim())return null;
    return {id:String(g.id||uid()).slice(0,40),title:String(g.title).slice(0,120),
      date:isKey(String(g.date||''))?String(g.date):'',from:isKey(String(g.from||''))?String(g.from):'',
      cat:CATS[g.cat]?g.cat:'other'};
  }).filter(Boolean);
  return {routine:(Array.isArray(s.routine)?s.routine:[]).map(function(t){return cleanTask(t,false)}).filter(Boolean),goals:goals,u:Number(s.u)||0};
}
function defaultSettings(){
  var R=function(id,s,e,title,cat,prio){return {id:id,start:s,end:e,title:title,cat:cat,prio:prio}};
  return {u:0,routine:[
    R('r1','08:00','08:30','Thức dậy, vệ sinh, ăn sáng','other','low'),
    R('r2','08:30','09:15','Tiếng Anh: luyện nghe (shadowing)','study','high'),
    R('r3','09:15','11:30','SEO: làm việc cho khách hàng','work','high'),
    R('r4','11:30','12:00','Rà soát tiến độ, trả lời khách','work','mid'),
    R('r5','12:00','13:30','Ăn trưa và nghỉ ngơi','other','low'),
    R('r6','13:30','16:00','SEO: dự án và báo cáo','work','high'),
    R('r7','16:00','16:45','Từ vựng chuyên ngành SEO','study','mid'),
    R('r8','17:00','18:00','Kinh doanh online: các bước đầu','work','mid'),
    R('r9','18:00','19:30','Ăn tối, vận động nhẹ','other','low'),
    R('r10','19:30','20:15','Tiếng Anh: nghe tài liệu dự án','study','high'),
    R('r11','20:15','21:00','Tổng kết ngày và ghi chú','other','mid'),
    R('r12','21:00','22:30','Thư giãn, chuẩn bị đi ngủ','other','low'),
    R('r13','22:30','23:00','Đi ngủ','other','high')
  ],goals:[
    {id:'g1',title:'Nghe hiểu dự án bằng tiếng Anh chuyên ngành, mở rộng từ vựng',date:'2027-02-09',from:'2026-12-09',cat:'study'},
    {id:'g2',title:'Khởi động kinh doanh online (các bước đầu)',date:'',from:'2026-12-09',cat:'work'}
  ]};
}
var S={settings:defaultSettings(),days:{}};
try{
  var raw=localStorage.getItem(LS);
  if(raw){var o=JSON.parse(raw);
    if(o&&o.settings)S.settings=cleanSettings(o.settings);
    if(o&&o.days)Object.keys(o.days).forEach(function(k){if(isKey(k))S.days[k]=cleanDay(o.days[k])});
  }
}catch(e){}

function ensureDay(k){
  if(!S.days[k]){
    S.days[k]={tasks:S.settings.routine.map(function(r){return {id:uid(),title:r.title,start:r.start,end:r.end,cat:r.cat,prio:r.prio,done:false,rid:r.id}}),note:'',next:'',u:0,gen:true};
  }
  return S.days[k];
}
function sorted(d){return d.tasks.slice().sort(function(a,b){return toMin(a.start)-toMin(b.start)||toMin(a.end)-toMin(b.end)})}
function dayStats(d){
  var st={total:d.tasks.length,done:0,plan:0,doneMin:0,high:0,cat:{work:{p:0,d:0},study:{p:0,d:0},other:{p:0,d:0}}};
  d.tasks.forEach(function(t){
    var m=toMin(t.end)-toMin(t.start);
    st.plan+=m;st.cat[t.cat].p+=m;
    if(t.done){st.done++;st.doneMin+=m;st.cat[t.cat].d+=m}
    else if(t.prio==='high')st.high++;
  });
  st.pct=st.total?Math.round(st.done*100/st.total):0;
  return st;
}

/* ---------- Lưu trữ ---------- */
var col=null,mode='local',timers={},busy={},again={};
function lsSave(){
  try{
    var days={};
    Object.keys(S.days).forEach(function(k){if(!S.days[k].gen)days[k]=S.days[k]});
    localStorage.setItem(LS,JSON.stringify({settings:S.settings,days:days}));
  }catch(e){}
}
function docBody(key){
  var b=key==='settings'?{routine:S.settings.routine,goals:S.settings.goals,u:S.settings.u}
    :(function(){var d=S.days[key.slice(2)];return {tasks:d.tasks,note:d.note,next:d.next,u:d.u}})();
  return JSON.parse(JSON.stringify(b));
}
function setStatus(){
  var el=$('#status');if(!el)return;
  var txt={local:'Lưu trên thiết bị',sync:'Đã đồng bộ',saving:'Đang lưu…',err:'Chưa đồng bộ được'}[mode];
  el.className='status '+({local:'',sync:'sync',saving:'saving',err:'err'}[mode]);
  el.lastChild.textContent=txt;
}
function pushKey(key){
  if(!col)return;
  if(busy[key]){again[key]=true;return}
  busy[key]=true;mode='saving';setStatus();
  var ok=true;
  Promise.resolve().then(function(){return col.doc(key).set(docBody(key))}).catch(function(){ok=false}).then(function(){
    busy[key]=false;
    if(again[key]){again[key]=false;pushKey(key);return}
    mode=ok?'sync':'err';setStatus();
  });
}
function queue(key){
  if(!col)return;
  clearTimeout(timers[key]);
  timers[key]=setTimeout(function(){pushKey(key)},700);
}
function persistDay(k){lsSave();queue('d_'+k)}
function persistSettings(){S.settings.u=Date.now();lsSave();queue('settings')}
function initStore(){
  var c=window.claude;if(!c||!c.use)return;
  var wait=function(ms){return new Promise(function(_,rej){setTimeout(function(){rej(new Error('timeout'))},ms)})};
  Promise.race([Promise.all([c.use('db'),c.use('user')]),wait(10000)]).then(function(r){
    var db=r[0],user=r[1];
    if(!db||!user)throw new Error('none');
    return Promise.resolve(user.id()).then(function(id){
      if(!id)throw new Error('noid');
      col=db.collection('data/users/'+id);
      return Promise.race([col.get(),wait(10000)]);
    });
  }).then(function(snap){
    var remote={};
    snap.docs.forEach(function(ds){
      if(!ds.exists)return;
      var id=ds.id,data=ds.data()||{};remote[id]=true;
      if(id==='settings'){
        var u=Number(data.u)||0;
        if(u>(S.settings.u||0))S.settings=cleanSettings(data);
        else if((S.settings.u||0)>u)queue('settings');
      }else if(id.indexOf('d_')===0&&isKey(id.slice(2))){
        var k=id.slice(2),rd=cleanDay(data),l=S.days[k];
        if(!l||l.gen||rd.u>l.u)S.days[k]=rd;
        else if(l.u>rd.u)queue(id);
      }
    });
    Object.keys(S.days).forEach(function(k){if(!S.days[k].gen&&!remote['d_'+k])queue('d_'+k)});
    if(S.settings.u>0&&!remote.settings)queue('settings');
    lsSave();mode='sync';setStatus();render();
  }).catch(function(){col=null;mode='local';setStatus()});
}

/* ---------- Giao diện ---------- */
var t0=new Date();
var ui={tab:'day',date:todayKey(),view:'timeline',y:t0.getFullYear(),m:t0.getMonth(),sheet:null,clearArm:false};
try{var sv=localStorage.getItem(LS+'.view');if(sv==='list'||sv==='timeline')ui.view=sv}catch(e){}

var ICON={
  check:'<svg viewBox="0 0 24 24" width="14" height="14" aria-hidden="true"><path d="M5 12.5l4.5 4.5L19 7.5" fill="none" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round"/></svg>',
  prev:'<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M15 5l-7 7 7 7"/></svg>',
  next:'<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><path d="M9 5l7 7-7 7"/></svg>',
  day:'<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="8.5"/><path d="M12 7.5V12l3 2"/></svg>',
  month:'<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3.5" y="5" width="17" height="15" rx="3"/><path d="M3.5 10h17M8 3v4M16 3v4"/></svg>',
  log:'<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 20V6a2 2 0 012-2h11v16H7a2 2 0 00-2 0z"/><path d="M9 8.5h6M9 12h6"/></svg>',
  set:'<svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 7h10M18 7h2M4 17h2M10 17h10"/><circle cx="16" cy="7" r="2"/><circle cx="8" cy="17" r="2"/></svg>'
};
var TABS=[['day','Hôm nay',ICON.day],['month','Tháng',ICON.month],['log','Nhật ký',ICON.log],['set','Cài đặt',ICON.set]];

function chipH(c){return '<span class="chip c-'+c+'">'+CATS[c]+'</span>'}
function pillH(p){return '<span class="pill p-'+p+'">Ưu tiên '+PRIOS[p].toLowerCase()+'</span>'}
function chkH(t){return '<button class="chk" data-act="toggle" data-id="'+esc(t.id)+'" aria-pressed="'+(t.done?'true':'false')+'" aria-label="'+esc((t.done?'Bỏ đánh dấu xong: ':'Đánh dấu xong: ')+t.title)+'">'+ICON.check+'</button>'}

function lanes(tasks){
  var res=[],cluster=[],laneEnds=[],clusterEnd=-1;
  function flush(){
    if(!cluster.length)return;
    var n=Math.max.apply(null,cluster.map(function(c){return c.lane}))+1;
    cluster.forEach(function(c){c.n=n});res=res.concat(cluster);cluster=[];
  }
  tasks.forEach(function(t){
    var s=toMin(t.start),e=toMin(t.end);
    if(s>=clusterEnd){flush();laneEnds=[];clusterEnd=-1}
    var l=-1;for(var i=0;i<laneEnds.length;i++){if(laneEnds[i]<=s){l=i;break}}
    if(l<0){l=laneEnds.length;laneEnds.push(e)}else laneEnds[l]=e;
    clusterEnd=Math.max(clusterEnd,e);cluster.push({t:t,lane:l});
  });
  flush();return res;
}
function currentTask(d){
  var n=nowMin(),list=sorted(d).filter(function(t){return toMin(t.start)<=n&&n<toMin(t.end)});
  return list.find(function(t){return !t.done})||list[0]||null;
}

function timelineH(d,isToday){
  var tasks=sorted(d);
  if(!tasks.length)return emptyH();
  var h0=6,h1=23;
  tasks.forEach(function(t){h0=Math.min(h0,Math.floor(toMin(t.start)/60));h1=Math.max(h1,Math.ceil(toMin(t.end)/60))});
  h1=Math.min(h1,24);
  var PX=64,H=(h1-h0)*PX,out='<div class="tl" style="height:'+H+'px">';
  for(var h=h0;h<=h1;h++){out+='<div class="hr" style="top:'+((h-h0)*PX)+'px"><span class="hl">'+pad(h%24)+':00</span></div>'}
  var cur=isToday?currentTask(d):null;
  lanes(tasks).forEach(function(o){
    var t=o.t,s=toMin(t.start),e=toMin(t.end);
    var top=(s-h0*60)*PX/60,ht=Math.max((e-s)*PX/60,34);
    var style='top:'+top+'px;height:'+ht+'px;left:calc(46px + (100% - 46px) * '+o.lane+' / '+o.n+');width:calc((100% - 46px) / '+o.n+' - 4px)';
    out+='<div class="blk c-'+t.cat+(t.done?' done':'')+(cur&&cur.id===t.id?' cur':'')+'" style="'+style+'" data-act="edit" data-id="'+esc(t.id)+'" role="button" tabindex="0" aria-label="Sửa: '+esc(t.title)+'">'
      +chkH(t)+'<div class="bt"><span class="t">'+esc(t.title)+'</span>'
      +(ht>=48?'<span class="m">'+t.start+' – '+t.end+' · '+dur(e-s)+'</span>':'')
      +'</div>'+(t.prio==='high'&&ht>=48&&o.n===1?'<span class="pill p-high">Cao</span>':'')+'</div>';
  });
  if(isToday){
    var n=nowMin();
    if(n>=h0*60&&n<=h1*60)out+='<div class="nowline" style="top:'+((n-h0*60)*PX/60)+'px"><b>'+fmtT(n)+'</b></div>';
  }
  return out+'</div>';
}
function listH(d,isToday){
  var tasks=sorted(d);
  if(!tasks.length)return emptyH();
  var cur=isToday?currentTask(d):null;
  return '<div class="list">'+tasks.map(function(t){
    var m=toMin(t.end)-toMin(t.start);
    return '<div class="item'+(t.done?' done':'')+(cur&&cur.id===t.id?' cur':'')+'" data-act="edit" data-id="'+esc(t.id)+'" role="button" tabindex="0" aria-label="Sửa: '+esc(t.title)+'">'
      +chkH(t)+'<div class="tm"><b>'+t.start+'</b><span>'+t.end+'</span></div>'
      +'<div class="tx"><div class="tt">'+esc(t.title)+'</div><div class="mt">'+chipH(t.cat)+pillH(t.prio)+'<span class="du">'+dur(m)+'</span></div></div></div>';
  }).join('')+'</div>';
}
function emptyH(){
  return '<div class="empty"><div>Ngày này chưa có việc nào.</div><div class="dayactions"><button class="btn" data-act="add">Thêm việc</button><button class="btn ghost" data-act="loadRoutine">Nạp lịch mẫu</button></div></div>';
}
function nowH(d,k){
  if(k!==todayKey())return '';
  var tasks=sorted(d);if(!tasks.length)return '';
  var n=nowMin(),cur=currentTask(d);
  if(cur){
    var s=toMin(cur.start),e=toMin(cur.end),p=Math.max(0,Math.min(100,Math.round((n-s)*100/(e-s))));
    return '<div class="nowcard"><div class="eyebrow"><i></i>Đang diễn ra</div><div class="nt">'+esc(cur.title)+'</div>'
      +'<div class="nowrow"><div><div class="cd">còn '+dur(e-n)+'</div><div class="muted small">'+cur.start+' – '+cur.end+'</div></div>'
      +'<button class="btn sm'+(cur.done?' ghost':'')+'" data-act="toggle" data-id="'+esc(cur.id)+'">'+(cur.done?'Đã xong, bỏ tick':'Hoàn thành')+'</button></div>'
      +'<div class="prog" role="progressbar" aria-valuenow="'+p+'" aria-valuemin="0" aria-valuemax="100"><i style="width:'+p+'%"></i></div></div>';
  }
  var nx=tasks.find(function(t){return toMin(t.start)>n&&!t.done})||tasks.find(function(t){return toMin(t.start)>n});
  if(nx){
    return '<div class="nowcard"><div class="eyebrow">Tiếp theo</div><div class="nt">'+esc(nx.title)+'</div>'
      +'<div class="nowrow"><div><div class="cd">sau '+dur(toMin(nx.start)-n)+'</div><div class="muted small">'+nx.start+' – '+nx.end+'</div></div></div></div>';
  }
  return '<div class="nowcard"><div class="eyebrow">Hết lịch hôm nay</div><div class="nt">Đã qua giờ của việc cuối cùng. Hãy viết ghi chú cuối ngày bên dưới.</div></div>';
}

function renderDay(){
  var k=ui.date,d=ensureDay(k),isToday=k===todayKey(),st=dayStats(d),dt=parseKey(k);
  var line1='Đã làm '+dur(st.doneMin)+' · Kế hoạch '+dur(st.plan);
  var line2=st.total&&st.done===st.total?'Hoàn thành cả ngày':(st.high?st.high+' việc ưu tiên cao chưa xong':(st.total?'Không còn việc ưu tiên cao':''));
  return '<section class="dayhead"><div style="min-width:0"><h1>'+WD[dt.getDay()]+'</h1><div class="sub">'+fmtDate(k)+(isToday?' <span class="chip today">Hôm nay</span>':'')+'</div></div>'
    +'<div class="navbtns"><button class="ib" data-act="prevDay" aria-label="Ngày trước">'+ICON.prev+'</button>'
    +(isToday?'':'<button class="tb" data-act="today">Hôm nay</button>')
    +'<button class="ib" data-act="nextDay" aria-label="Ngày sau">'+ICON.next+'</button></div></section>'
    +'<section class="card"><div class="sum-top"><div><div class="big">'+st.done+'<span>/'+st.total+'</span></div><div class="muted small">việc đã hoàn thành</div></div><div class="pct">'+st.pct+'%</div></div>'
    +'<div class="prog" role="progressbar" aria-valuenow="'+st.pct+'" aria-valuemin="0" aria-valuemax="100"><i style="width:'+st.pct+'%"></i></div>'
    +'<div class="sumline"><span>'+line1+'</span><span>'+line2+'</span></div></section>'
    +'<div id="nowslot">'+nowH(d,k)+'</div>'
    +'<div class="viewbar"><h2>Lịch trong ngày</h2><div class="toggle" role="group" aria-label="Kiểu hiển thị">'
    +'<button data-act="view" data-v="timeline" aria-pressed="'+(ui.view==='timeline')+'">Timeline</button>'
    +'<button data-act="view" data-v="list" aria-pressed="'+(ui.view==='list')+'">Danh sách</button></div></div>'
    +'<div id="viewslot">'+(ui.view==='timeline'?timelineH(d,isToday):listH(d,isToday))+'</div>'
    +'<section class="card"><h2>Ghi chú cuối ngày</h2>'
    +'<label class="lb" for="note-done">Hôm nay mình đã làm gì?</label>'
    +'<textarea id="note-done" data-note="note" rows="4" placeholder="Viết nhanh những gì đã hoàn thành, điều học được, điều chưa làm được...">'+esc(d.note)+'</textarea>'
    +'<label class="lb" for="note-next">Việc cần nhớ cho ngày mai</label>'
    +'<textarea id="note-next" data-note="next" rows="3" placeholder="Việc dở dang, việc cần ưu tiên...">'+esc(d.next)+'</textarea>'
    +'<div class="muted small" id="note-saved" style="margin-top:8px" aria-live="polite"></div></section>'
    +'<div class="dayactions"><button class="btn ghost sm" data-act="loadRoutine">Nạp lịch mẫu vào ngày này</button>'
    +'<button class="btn ghost sm" data-act="clearDay">'+(ui.clearArm?'Bấm lại để xóa hết việc':'Xóa hết việc của ngày')+'</button></div>';
}

/* Tháng */
function monthNavH(){
  var lbl='Tháng '+(ui.m+1)+', '+ui.y;
  return '<div class="mhead"><h1>'+lbl+'</h1><div class="navbtns"><button class="ib" data-act="mPrev" aria-label="Tháng trước">'+ICON.prev+'</button>'
    +'<button class="tb" data-act="mToday">Hôm nay</button><button class="ib" data-act="mNext" aria-label="Tháng sau">'+ICON.next+'</button></div></div>';
}
function monthAgg(){
  var n=new Date(ui.y,ui.m+1,0).getDate(),agg={days:0,total:0,done:0,plan:0,doneMin:0,pctSum:0,cat:{work:{p:0,d:0},study:{p:0,d:0},other:{p:0,d:0}},notes:[]};
  for(var i=1;i<=n;i++){
    var k=ui.y+'-'+pad(ui.m+1)+'-'+pad(i),d=S.days[k];
    if(!d||d.gen)continue;
    var st=dayStats(d);
    if(st.total){agg.days++;agg.total+=st.total;agg.done+=st.done;agg.plan+=st.plan;agg.doneMin+=st.doneMin;agg.pctSum+=st.pct;
      Object.keys(CATS).forEach(function(c){agg.cat[c].p+=st.cat[c].p;agg.cat[c].d+=st.cat[c].d})}
    if(d.note.trim()||d.next.trim())agg.notes.push(k);
  }
  agg.avg=agg.days?Math.round(agg.pctSum/agg.days):0;
  return agg;
}
function renderMonth(){
  var first=new Date(ui.y,ui.m,1),off=(first.getDay()+6)%7,n=new Date(ui.y,ui.m+1,0).getDate(),tk=todayKey(),cells='';
  for(var b=0;b<off;b++)cells+='<div class="cell blank"></div>';
  for(var i=1;i<=n;i++){
    var k=ui.y+'-'+pad(ui.m+1)+'-'+pad(i),d=S.days[k],has=d&&!d.gen&&d.tasks.length,st=has?dayStats(d):null,dots='';
    if(has){var seen={};d.tasks.forEach(function(t){seen[t.cat]=1});dots=Object.keys(CATS).filter(function(c){return seen[c]}).map(function(c){return '<i class="d-'+c+'"></i>'}).join('')}
    cells+='<button class="cell'+(k===tk?' today':'')+'" style="--p:'+(has?st.pct*0.9:0)+'" data-act="openDay" data-k="'+k+'" aria-label="Ngày '+i+' tháng '+(ui.m+1)+(has?', hoàn thành '+st.pct+' phần trăm':'')+'">'
      +'<span class="n">'+i+'</span><span class="dots">'+dots+'</span><span class="pc">'+(has?st.pct+'%':'')+'</span></button>';
  }
  var a=monthAgg();
  return monthNavH()
    +'<section class="card"><div class="grid">'+WDS.map(function(w){return '<div class="wdh">'+w+'</div>'}).join('')+cells+'</div>'
    +'<div class="legend"><span><i class="d-work"></i>Công việc</span><span><i class="d-study"></i>Học tập</span><span><i class="d-other"></i>Nhóm khác</span></div>'
    +'<p class="muted small" style="margin:10px 0 0">Màu xanh đậm hơn nghĩa là ngày đó hoàn thành nhiều việc hơn. Chạm vào một ngày để xem hoặc chỉnh lịch.</p></section>'
    +'<section class="card"><h2>Tóm tắt tháng</h2><div class="stats">'
    +'<div class="stat"><b>'+a.avg+'%</b><span>hoàn thành trung bình</span></div>'
    +'<div class="stat"><b>'+a.done+'/'+a.total+'</b><span>việc đã xong</span></div>'
    +'<div class="stat"><b>'+dur(a.doneMin)+'</b><span>thời gian đã làm</span></div>'
    +'<div class="stat"><b>'+a.days+'</b><span>ngày có lịch ghi nhận</span></div></div></section>';
}

/* Nhật ký */
function streak(){
  var k=todayKey(),d=S.days[k],c=0;
  if(!(d&&!d.gen&&dayStats(d).pct>=70))k=addDays(k,-1);
  for(var i=0;i<800;i++){
    d=S.days[k];
    if(!(d&&!d.gen&&d.tasks.length&&dayStats(d).pct>=70))break;
    c++;k=addDays(k,-1);
  }
  return c;
}
function goalH(g){
  var tk=todayKey(),meta='Không đặt hạn',p=null;
  if(g.date){
    var left=Math.round((parseKey(g.date)-parseKey(tk))/864e5);
    meta=left>0?'Còn '+left+' ngày, đến '+fmtDate(g.date):(left===0?'Đến hạn hôm nay':'Đã quá hạn '+(-left)+' ngày');
    if(g.from){var tot=Math.round((parseKey(g.date)-parseKey(g.from))/864e5);if(tot>0)p=Math.max(0,Math.min(100,Math.round((tot-left)*100/tot)))}
  }
  return '<div class="goal"><div class="gt">'+esc(g.title)+'</div><div class="gm"><span>'+chipH(g.cat)+'</span><span>'+meta+'</span></div>'
    +(p!==null?'<div class="prog c-'+g.cat+'" role="progressbar" aria-valuenow="'+p+'" aria-valuemin="0" aria-valuemax="100"><i style="width:'+p+'%"></i></div><div class="muted small">Đã đi qua '+p+'% thời gian dự kiến</div>':'')+'</div>';
}
function renderLog(){
  var a=monthAgg(),sk=streak();
  var bars=Object.keys(CATS).map(function(c){
    var v=a.cat[c],p=v.p?Math.round(v.d*100/v.p):0;
    return '<div class="bar"><div class="bh"><span>'+chipH(c)+'</span><span class="muted">'+dur(v.d)+' / '+dur(v.p)+'</span></div>'
      +'<div class="prog c-'+c+'" role="progressbar" aria-valuenow="'+p+'" aria-valuemin="0" aria-valuemax="100"><i style="width:'+p+'%"></i></div></div>';
  }).join('');
  var notes=a.notes.slice().sort().reverse().map(function(k){
    var d=S.days[k],dt=parseKey(k);
    return '<button class="entry" data-act="openDay" data-k="'+k+'"><div class="ed"><span>'+WD[dt.getDay()]+', '+dt.getDate()+'/'+(dt.getMonth()+1)+'</span><span class="muted">'+dayStats(d).pct+'%</span></div>'
      +(d.note.trim()?'<p>'+esc(d.note)+'</p>':'')
      +(d.next.trim()?'<p class="nx">Ngày mai: '+esc(d.next)+'</p>':'')+'</button>';
  }).join('');
  return monthNavH()
    +'<section class="card"><h2>Tiến độ tháng</h2><div class="stats">'
    +'<div class="stat"><b>'+a.avg+'%</b><span>hoàn thành trung bình</span></div>'
    +'<div class="stat"><b>'+sk+'</b><span>ngày liên tiếp đạt từ 70%</span></div></div>'
    +'<div class="bars" style="margin-top:16px">'+bars+'</div></section>'
    +'<section class="card"><h2>Mục tiêu</h2>'+(S.settings.goals.length?S.settings.goals.map(goalH).join(''):'<p class="muted" style="margin:0">Chưa có mục tiêu. Thêm trong tab Cài đặt.</p>')+'</section>'
    +'<section class="card"><h2>Nhật ký cuối ngày</h2>'
    +(notes?'<div class="diary">'+notes+'</div>':'<p class="muted" style="margin:0">Tháng này chưa có ghi chú. Cuối ngày hãy viết vài dòng ở tab Hôm nay, chúng sẽ hiện ở đây.</p>')+'</section>';
}

/* Cài đặt */
function renderSet(){
  var rows=S.settings.routine.slice().sort(function(a,b){return toMin(a.start)-toMin(b.start)}).map(function(r){
    return '<button class="rrow" data-act="rEdit" data-id="'+esc(r.id)+'"><span class="tm">'+r.start+' – '+r.end+'</span><span class="rt">'+esc(r.title)+'</span>'+chipH(r.cat)+'</button>';
  }).join('');
  var goals=S.settings.goals.map(function(g){
    return '<button class="rrow" data-act="gEdit" data-id="'+esc(g.id)+'"><span class="rt">'+esc(g.title)+'<div class="muted small">'+(g.date?'Hạn '+fmtDate(g.date):'Không đặt hạn')+'</div></span>'+chipH(g.cat)+'</button>';
  }).join('');
  var where=mode==='sync'?'Dữ liệu được lưu trong tài khoản của bạn và đồng bộ giữa các thiết bị. Chỉ bạn xem được.':'Dữ liệu đang lưu trên thiết bị này. Đăng nhập tài khoản Claude khi mở trang để đồng bộ giữa điện thoại và máy tính.';
  return '<h1 style="font-size:26px">Cài đặt</h1>'
    +'<section class="card"><div class="head-actions"><h2>Lịch mẫu hằng ngày</h2><button class="btn sm" data-act="rAdd">Thêm</button></div>'
    +'<p class="muted small" style="margin:0 0 6px">Các việc này tự có trong mỗi ngày bạn mở. Với ngày đã có lịch, bấm Nạp lịch mẫu ở tab Hôm nay. Ngày nào khác thường, cứ sửa riêng ngày đó.</p>'+rows+'</section>'
    +'<section class="card"><div class="head-actions"><h2>Mục tiêu</h2><button class="btn sm" data-act="gAdd">Thêm</button></div>'+(goals||'<p class="muted" style="margin:0">Chưa có mục tiêu.</p>')+'</section>'
    +'<section class="card"><h2>Lưu trữ</h2><p class="muted" style="margin:0">'+where+'</p></section>';
}

/* Hộp thoại thêm/sửa */
function segH(name,map,val,cls){
  return '<div class="seg" role="radiogroup">'+Object.keys(map).map(function(k){
    return '<label><input type="radio" name="'+name+'" value="'+k+'"'+(k===val?' checked':'')+'><span'+(cls?' class="c-'+k+'"':'')+'>'+map[k]+'</span></label>';
  }).join('')+'</div>';
}
function openSheet(cfg){ui.sheet=cfg;drawSheet();var f=$('#f-title');if(f)f.focus()}
function closeSheet(){ui.sheet=null;$('#sheet').innerHTML=''}
function drawSheet(){
  var s=ui.sheet,el=$('#sheet');if(!s){el.innerHTML='';return}
  var v=s.draft,h='<div class="scrim" data-act="closeSheet"></div><div class="sheet" role="dialog" aria-modal="true" aria-label="'+esc(s.title)+'"><h2>'+esc(s.title)+'</h2>';
  h+='<label class="lb" for="f-title">'+(s.mode==='goal'?'Mục tiêu':'Tên công việc')+'</label><input type="text" id="f-title" maxlength="120" value="'+esc(v.title)+'" placeholder="'+(s.mode==='goal'?'VD: Nghe hiểu họp dự án bằng tiếng Anh':'VD: SEO: audit website khách hàng')+'" autocomplete="off">';
  if(s.mode==='goal'){
    h+='<label class="lb" for="f-date">Hạn hoàn thành (không bắt buộc)</label><input type="date" id="f-date" value="'+esc(v.date)+'">';
  }else{
    h+='<div class="two"><div><label class="lb" for="f-start">Bắt đầu</label><input type="time" id="f-start" value="'+esc(v.start)+'"></div><div><label class="lb" for="f-end">Kết thúc</label><input type="time" id="f-end" value="'+esc(v.end)+'"></div></div>';
  }
  h+='<div class="lb">Nhóm</div>'+segH('cat',CATS,v.cat,true);
  if(s.mode!=='goal')h+='<div class="lb">Mức ưu tiên</div>'+segH('prio',PRIOS,v.prio,false);
  if(s.mode==='task'&&!s.id)h+='<label class="check"><input type="checkbox" id="f-repeat"> Lặp lại mỗi ngày (thêm vào lịch mẫu)</label>';
  h+='<div id="f-err" aria-live="polite"></div><div class="sheetbtns"><button class="btn" data-act="saveSheet">Lưu</button><button class="btn ghost" data-act="closeSheet">Hủy</button>'
    +(s.id?'<button class="btn danger" data-act="delSheet">Xóa</button>':'')+'</div></div>';
  el.innerHTML=h;
}
function sheetErr(m){$('#f-err').innerHTML='<div class="err">'+esc(m)+'</div>'}
function radio(n){var r=document.querySelector('input[name="'+n+'"]:checked');return r?r.value:''}
function newTimes(){
  var s=540;
  if(ui.date===todayKey()){s=Math.min(Math.ceil((nowMin()+1)/30)*30,22*60)}
  return {start:fmtT(s),end:fmtT(Math.min(s+60,1440-1))};
}
function saveSheet(){
  var s=ui.sheet;if(!s)return;
  var title=$('#f-title').value.trim();
  if(!title)return sheetErr('Nhập tên trước khi lưu.');
  var cat=radio('cat')||'other';
  if(s.mode==='goal'){
    var date=$('#f-date').value;
    if(s.id){var g=S.settings.goals.find(function(x){return x.id===s.id});if(g){g.title=title;g.date=date;g.cat=cat}}
    else S.settings.goals.push({id:uid(),title:title,date:date,from:todayKey(),cat:cat});
    persistSettings();closeSheet();render();return;
  }
  var st=$('#f-start').value,en=$('#f-end').value,prio=radio('prio')||'mid';
  if(!st||!en)return sheetErr('Chọn giờ bắt đầu và giờ kết thúc.');
  if(toMin(en)<=toMin(st))return sheetErr('Giờ kết thúc phải sau giờ bắt đầu.');
  if(s.mode==='routine'){
    if(s.id){var r=S.settings.routine.find(function(x){return x.id===s.id});if(r){r.title=title;r.start=st;r.end=en;r.cat=cat;r.prio=prio}}
    else S.settings.routine.push({id:uid(),title:title,start:st,end:en,cat:cat,prio:prio});
    persistSettings();closeSheet();render();return;
  }
  var k=ui.date,rep=$('#f-repeat')&&$('#f-repeat').checked,rid=null;
  if(rep){rid=uid();S.settings.routine.push({id:rid,title:title,start:st,end:en,cat:cat,prio:prio});persistSettings()}
  mutate(k,function(d){
    if(s.id){var t=d.tasks.find(function(x){return x.id===s.id});if(t){t.title=title;t.start=st;t.end=en;t.cat=cat;t.prio=prio}}
    else{var o={id:uid(),title:title,start:st,end:en,cat:cat,prio:prio,done:false};if(rid)o.rid=rid;d.tasks.push(o)}
  },false);
  closeSheet();render();
}
function delSheet(){
  var s=ui.sheet;if(!s||!s.id)return;
  if(s.mode==='goal'){S.settings.goals=S.settings.goals.filter(function(g){return g.id!==s.id});persistSettings()}
  else if(s.mode==='routine'){S.settings.routine=S.settings.routine.filter(function(r){return r.id!==s.id});persistSettings()}
  else mutate(ui.date,function(d){d.tasks=d.tasks.filter(function(t){return t.id!==s.id})},false);
  closeSheet();render();
}

function mutate(k,fn,rr){
  var d=ensureDay(k);fn(d);delete d.gen;d.u=Date.now();persistDay(k);
  if(rr!==false)render();
}
function toast(m){
  var el=$('#toast');el.textContent=m;el.hidden=false;
  clearTimeout(toast.t);toast.t=setTimeout(function(){el.hidden=true},2400);
}

/* ---------- Vẽ ---------- */
function render(){
  var y=window.scrollY;
  var main=$('#main');
  main.innerHTML=ui.tab==='day'?renderDay():ui.tab==='month'?renderMonth():ui.tab==='log'?renderLog():renderSet();
  $('#tabs').innerHTML=TABS.map(function(t){return '<button data-act="tab" data-t="'+t[0]+'"'+(ui.tab===t[0]?' aria-current="page"':'')+'>'+t[2]+'<span>'+t[1]+'</span></button>'}).join('');
  $('#fab').hidden=ui.tab!=='day';
  window.scrollTo(0,y);
}
function tick(){
  if(ui.tab!=='day'||ui.sheet)return;
  var k=ui.date;if(k!==todayKey())return;
  var d=ensureDay(k),a=$('#nowslot'),b=$('#viewslot');
  if(a)a.innerHTML=nowH(d,k);
  if(b)b.innerHTML=ui.view==='timeline'?timelineH(d,true):listH(d,true);
}

/* ---------- Sự kiện ---------- */
function act(a,el){
  var id=el.dataset.id,k=ui.date;
  switch(a){
    case 'tab':ui.tab=el.dataset.t;ui.clearArm=false;render();window.scrollTo(0,0);break;
    case 'prevDay':ui.date=addDays(k,-1);ui.clearArm=false;render();break;
    case 'nextDay':ui.date=addDays(k,1);ui.clearArm=false;render();break;
    case 'today':ui.date=todayKey();render();break;
    case 'view':ui.view=el.dataset.v;try{localStorage.setItem(LS+'.view',ui.view)}catch(e){}render();break;
    case 'toggle':mutate(k,function(d){var t=d.tasks.find(function(x){return x.id===id});if(t)t.done=!t.done});break;
    case 'edit':{
      var t=ensureDay(k).tasks.find(function(x){return x.id===id});
      if(t)openSheet({mode:'task',id:t.id,title:'Sửa công việc',draft:{title:t.title,start:t.start,end:t.end,cat:t.cat,prio:t.prio}});
      break}
    case 'add':{
      var nt=newTimes();
      openSheet({mode:'task',title:'Thêm công việc',draft:{title:'',start:nt.start,end:nt.end,cat:'work',prio:'mid'}});break}
    case 'closeSheet':closeSheet();break;
    case 'saveSheet':saveSheet();break;
    case 'delSheet':delSheet();break;
    case 'loadRoutine':{
      var added=0;
      mutate(k,function(d){
        S.settings.routine.forEach(function(r){
          if(!d.tasks.some(function(t){return t.rid===r.id})){d.tasks.push({id:uid(),title:r.title,start:r.start,end:r.end,cat:r.cat,prio:r.prio,done:false,rid:r.id});added++}
        });
      });
      toast(added?'Đã nạp '+added+' việc từ lịch mẫu':'Lịch mẫu đã có đủ trong ngày này');break}
    case 'clearDay':
      if(!ui.clearArm){ui.clearArm=true;render();setTimeout(function(){if(ui.clearArm){ui.clearArm=false;if(ui.tab==='day')render()}},3500)}
      else{ui.clearArm=false;mutate(k,function(d){d.tasks=[]})}
      break;
    case 'mPrev':ui.m--;if(ui.m<0){ui.m=11;ui.y--}render();break;
    case 'mNext':ui.m++;if(ui.m>11){ui.m=0;ui.y++}render();break;
    case 'mToday':{var n=new Date();ui.y=n.getFullYear();ui.m=n.getMonth();render();break}
    case 'openDay':ui.date=el.dataset.k;ui.tab='day';ui.clearArm=false;render();window.scrollTo(0,0);break;
    case 'rAdd':openSheet({mode:'routine',title:'Thêm vào lịch mẫu',draft:{title:'',start:'09:00',end:'10:00',cat:'work',prio:'mid'}});break;
    case 'rEdit':{
      var r=S.settings.routine.find(function(x){return x.id===id});
      if(r)openSheet({mode:'routine',id:r.id,title:'Sửa lịch mẫu',draft:{title:r.title,start:r.start,end:r.end,cat:r.cat,prio:r.prio}});break}
    case 'gAdd':openSheet({mode:'goal',title:'Thêm mục tiêu',draft:{title:'',date:'',cat:'study'}});break;
    case 'gEdit':{
      var g=S.settings.goals.find(function(x){return x.id===id});
      if(g)openSheet({mode:'goal',id:g.id,title:'Sửa mục tiêu',draft:{title:g.title,date:g.date,cat:g.cat}});break}
  }
}
document.addEventListener('click',function(e){
  var b=e.target.closest('[data-act]');if(!b)return;
  e.preventDefault();act(b.dataset.act,b);
});
document.addEventListener('keydown',function(e){
  if(e.key==='Escape'&&ui.sheet){closeSheet();return}
  if(e.key==='Enter'||e.key===' '){
    var b=e.target.closest&&e.target.closest('[data-act]');
    if(b&&b===e.target&&b.tagName!=='BUTTON'){e.preventDefault();act(b.dataset.act,b)}
  }
});
var noteTimer=null;
document.addEventListener('input',function(e){
  var f=e.target.dataset&&e.target.dataset.note;if(!f)return;
  var k=ui.date,val=e.target.value;
  clearTimeout(noteTimer);
  var sv=$('#note-saved');if(sv)sv.textContent='Đang gõ…';
  noteTimer=setTimeout(function(){
    mutate(k,function(d){d[f]=val.slice(0,f==='note'?5000:3000)},false);
    var s2=$('#note-saved');if(s2)s2.textContent='Đã lưu lúc '+fmtT(nowMin());
  },500);
});

render();setStatus();initStore();
setInterval(tick,30000);
document.addEventListener('visibilitychange',function(){if(!document.hidden)tick()});
})();
</script>

</body></html>
