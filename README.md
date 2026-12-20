<!DOCTYPE html>
<!--
  ============================================================
  ТОЧКА ИИ · Страница сферы: МО русского языка и литературы
  Движок каталога (index.html). Меняются только данные:
  MO, TABS, CONTENT, CONS и этот комментарий.
  ============================================================
  СКРИНШОТЫ (положить в папку images/ рядом с index.html):
    shot-rus-1.png — Рабочий лист «Н и НН в суффиксах прилагательных»:
                     три уровня заданий и ключи (вкладка «Уроки и материалы»)
    shot-rus-2.png — Слайд презентации Gamma: образы помещиков
                     в «Мёртвых душах», 9 класс (вкладка «Уроки и материалы»)
    shot-rus-3.png — Разбор типичной ошибки: пунктуация в сложном
                     предложении, тренажёр ОГЭ (вкладка «ЕГЭ, ОГЭ и ВПР»)
  Пока файл не загружен, карточка показывает заглушку с именем файла.
  ============================================================
-->
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#1d1d1f">
<title>Точка ИИ</title>
<meta name="description" content="">
<style>
:root{
  --bg:#f2f2f2;
  --surface:#ffffff;
  --surface-2:#f7f7f8;
  --ink:#1c1c1e;
  --muted:#63636b;
  --line:#e2e2e6;
  --coal:#1d1d1f;
  --coal-2:#2b2b2e;
  --hero-acc:#0a84ff;
  --zoom:1;
  --ok:#30d158;
  --warn:#ff9f0a;
  --danger:#ff375f;
  --info:#0a84ff;
  --r:16px;
  --r-s:12px;
  --shadow:0 1px 2px rgba(18,18,24,.05),0 10px 28px rgba(18,18,24,.07);
  --acc:var(--hero-acc);
}
body.dark{
  --bg:#161616;
  --surface:#1f1f22;
  --surface-2:#252528;
  --ink:#f1f1f3;
  --muted:#a3a3ab;
  --line:#333338;
  --shadow:0 1px 2px rgba(0,0,0,.45),0 12px 32px rgba(0,0,0,.5);
}
*{margin:0;padding:0;box-sizing:border-box}
html{font-size:calc(16px * var(--zoom));scroll-behavior:smooth}
*{scrollbar-width:thin;scrollbar-color:color-mix(in srgb,var(--hero-acc) 50%,var(--line)) transparent}
::-webkit-scrollbar{width:10px;height:10px}
::-webkit-scrollbar-track{background:transparent}
::-webkit-scrollbar-thumb{border-radius:8px;background:color-mix(in srgb,var(--hero-acc) 45%,var(--line));border:2px solid var(--bg)}
::-webkit-scrollbar-thumb:hover{background:var(--hero-acc)}
body{
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Helvetica Neue",Arial,sans-serif;
  background:
    radial-gradient(900px 420px at 88% -60px, color-mix(in srgb,var(--hero-acc) 7%,transparent), transparent 70%),
    radial-gradient(760px 380px at -8% 30%, color-mix(in srgb,var(--danger) 5%,transparent), transparent 70%),
    var(--bg);
  color:var(--ink);
  line-height:1.6;
  min-height:100vh;
  display:flex;flex-direction:column;
  transition:background .35s ease,color .35s ease;
  -webkit-font-smoothing:antialiased;
}
body::before{
  content:"";position:fixed;inset:0;pointer-events:none;z-index:0;opacity:.05;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='140' height='140'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2'/%3E%3C/filter%3E%3Crect width='140' height='140' filter='url(%23n)' opacity='.6'/%3E%3C/svg%3E");
}
body.dark::before{opacity:.07}
body.lb-lock{overflow:hidden}
.wrap{width:100%;max-width:1120px;margin:0 auto;padding:0 24px;position:relative;z-index:1}
a{color:var(--hero-acc)}
button{font:inherit}
svg{display:block}

/* ---------- Шапка (угольная) ---------- */
header{
  position:sticky;top:0;z-index:60;
  background:linear-gradient(180deg,var(--coal-2),var(--coal));
  color:#f5f5f7;
  box-shadow:0 6px 22px rgba(0,0,0,.28);
}
header::after{content:"";display:block;height:2px;background:linear-gradient(90deg,var(--hero-acc),#5e5ce6,var(--danger))}
.head-in{display:flex;align-items:center;gap:14px;min-height:58px}
.brand{display:flex;align-items:center;gap:10px;color:#fff;text-decoration:none;font-weight:800;letter-spacing:.2px;white-space:nowrap}
.brand .b-dot{width:10px;height:10px;border-radius:50%;background:var(--hero-acc);box-shadow:0 0 12px var(--hero-acc)}
.head-name{color:#c9c9cf;font-size:.86rem;font-weight:600;overflow:hidden;text-overflow:ellipsis;white-space:nowrap;border-left:1px solid rgba(255,255,255,.18);padding-left:14px}
.head-sp{flex:1}
.theme-btn{
  display:inline-flex;align-items:center;gap:8px;cursor:pointer;
  background:rgba(255,255,255,.08);color:#f5f5f7;border:1px solid rgba(255,255,255,.22);
  padding:8px 14px;border-radius:999px;font-size:.84rem;font-weight:600;
  transition:background .2s,transform .15s,border-color .2s;white-space:nowrap;
}
.theme-btn:hover{background:rgba(255,255,255,.16);transform:translateY(-1px);border-color:var(--hero-acc)}
.theme-btn svg{width:16px;height:16px}

/* ---------- Hero (компактный) ---------- */
.hero{padding:26px 0 16px}
.hero-in{display:grid;grid-template-columns:1fr auto;gap:22px;align-items:center}
.kicker{display:flex;align-items:center;gap:8px;font-size:.72rem;font-weight:800;letter-spacing:.14em;text-transform:uppercase;color:var(--muted)}
.kicker::before{content:"";width:7px;height:7px;border-radius:50%;background:var(--hero-acc);box-shadow:0 0 10px var(--hero-acc)}
h1{
  margin-top:8px;font-size:clamp(1.45rem,3.4vw,2.1rem);font-weight:800;line-height:1.16;letter-spacing:-.01em;
  border-left:4px solid var(--hero-acc);padding-left:14px;
}
.hero-sub{margin-top:8px;color:var(--muted);font-size:.94rem;line-height:1.5}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:12px}
.chip{
  display:inline-flex;align-items:center;gap:6px;padding:6px 12px;border-radius:999px;
  background:var(--surface);border:1px solid var(--line);color:var(--ink);
  font-size:.78rem;font-weight:600;box-shadow:0 1px 2px rgba(0,0,0,.04);
}
.chip.acc{background:color-mix(in srgb,var(--hero-acc) 12%,var(--surface));border-color:color-mix(in srgb,var(--hero-acc) 40%,var(--line));color:color-mix(in srgb,var(--hero-acc) 80%,var(--ink))}
.emblem{
  justify-self:end;align-self:center;width:92px;height:92px;border-radius:50%;
  display:grid;place-items:center;color:#fff;flex-shrink:0;
  background:radial-gradient(circle at 32% 28%, color-mix(in srgb,var(--hero-acc) 70%,#fff) 0%, var(--hero-acc) 55%, color-mix(in srgb,var(--hero-acc) 72%,#000) 100%);
  box-shadow:0 0 0 6px color-mix(in srgb,var(--hero-acc) 14%,transparent),0 14px 30px color-mix(in srgb,var(--hero-acc) 35%,transparent);
  animation:float 7s ease-in-out infinite;
}
.emblem svg{width:44px;height:44px}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-5px)}}

/* ---------- Вкладки-плитки: равная ширина, ряд = ширина контента ---------- */
.tabs{display:flex;flex-wrap:wrap;gap:10px;padding-top:4px}
.tab{
  --tc:var(--hero-acc);
  flex:1 1 0;min-width:0;
  display:inline-flex;align-items:center;justify-content:center;gap:9px;cursor:pointer;
  padding:10px 14px;border-radius:14px;border:1px solid var(--line);
  background:var(--surface);color:var(--ink);font-weight:700;font-size:.9rem;text-align:center;
  box-shadow:0 1px 2px rgba(0,0,0,.04);
  transition:transform .16s ease,background .2s,border-color .2s,box-shadow .2s,color .2s;
}
.tab .dot{width:8px;height:8px;border-radius:50%;background:var(--tc);flex-shrink:0;transition:background .2s}
.tab .emo{font-size:1.02rem;line-height:1;flex-shrink:0}
.tab:hover{transform:translateY(-2px);border-color:var(--tc)}
.tab:focus-visible{outline:2px solid var(--tc);outline-offset:2px}
.tab[aria-selected="true"]{
  background:var(--tc);border-color:transparent;color:#fff;
  box-shadow:0 8px 20px color-mix(in srgb,var(--tc) 38%,transparent);
}
.tab[aria-selected="true"] .dot{background:#fff}

/* ---------- Панель вкладки ---------- */
.panel{margin-top:12px;padding-bottom:52px;flex:1}
.intro{
  text-align:justify;hyphens:auto;
  background:var(--surface);border:1px solid var(--line);border-left:3px solid var(--acc);
  border-radius:var(--r-s);padding:13px 16px;margin-bottom:16px;
  color:var(--muted);font-size:.95rem;line-height:1.66;box-shadow:var(--shadow);
}
/* Карточки: одна колонка, друг за другом, на всю ширину ряда вкладок */
.cards{display:grid;grid-template-columns:1fr;gap:16px;align-items:start}
.card{
  background:var(--surface);border:1px solid var(--line);border-radius:var(--r);
  box-shadow:var(--shadow);overflow:hidden;position:relative;
  animation:rise .5s cubic-bezier(.2,.7,.3,1) both;animation-delay:calc(var(--i) * 70ms);
  transition:transform .18s ease,box-shadow .2s ease;
}
.card:hover{transform:translateY(-3px);box-shadow:0 2px 4px rgba(18,18,24,.06),0 16px 36px rgba(18,18,24,.12)}
body.dark .card:hover{box-shadow:0 2px 4px rgba(0,0,0,.5),0 18px 40px rgba(0,0,0,.6)}
.card::before{content:"";display:block;height:4px;background:var(--acc)}
@keyframes rise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}
.c-in{padding:18px 20px 20px}
.c-head{display:flex;align-items:center;gap:12px}
.c-ico{
  width:40px;height:40px;border-radius:12px;flex-shrink:0;display:grid;place-items:center;
  background:color-mix(in srgb,var(--acc) 13%,var(--surface));color:var(--acc);
  border:1px solid color-mix(in srgb,var(--acc) 26%,var(--line));
}
.c-ico svg{width:21px;height:21px}
.c-title{font-size:1.05rem;font-weight:800;line-height:1.3}
.c-desc{margin-top:10px;color:var(--muted);font-size:.92rem;line-height:1.62}
.c-desc b{color:var(--ink)}

.steps{list-style:none;margin-top:14px;display:grid;gap:11px}
.steps li{display:grid;grid-template-columns:26px 1fr;gap:11px;font-size:.92rem;line-height:1.55}
.steps .n{
  width:26px;height:26px;border-radius:50%;background:var(--acc);color:#fff;
  font-weight:800;font-size:.78rem;display:flex;align-items:center;justify-content:center;
  margin-top:calc((1.55em - 26px) / 2);
  box-shadow:0 3px 8px color-mix(in srgb,var(--acc) 35%,transparent);
}
.steps b{color:var(--ink)}

.terms{margin-top:14px;display:grid;gap:8px}
.term{border:1px solid var(--line);border-radius:12px;background:var(--surface-2);overflow:hidden}
.term summary{
  padding:10px 13px;font-weight:700;font-size:.9rem;cursor:pointer;list-style:none;
  display:flex;align-items:center;justify-content:space-between;gap:10px;
}
.term summary::-webkit-details-marker{display:none}
.term summary::after{content:"+";color:var(--acc);font-weight:800;font-size:1.05rem;transition:transform .2s}
.term[open] summary::after{transform:rotate(45deg)}
.term-b{padding:0 13px 12px;color:var(--muted);font-size:.88rem;line-height:1.58}

.links{display:flex;flex-wrap:wrap;gap:8px;margin-top:15px}
.lnk{
  display:inline-flex;align-items:center;gap:8px;padding:9px 14px;border-radius:11px;
  background:var(--acc);color:#fff;text-decoration:none;font-weight:700;font-size:.84rem;
  box-shadow:0 5px 14px color-mix(in srgb,var(--acc) 32%,transparent);
  transition:filter .15s,transform .15s;
}
.lnk:hover{filter:brightness(1.08);transform:translateY(-1px)}
.lnk svg{width:15px;height:15px}
.lnk.ghost{background:var(--surface-2);color:var(--acc);border:1px solid color-mix(in srgb,var(--acc) 40%,var(--line));box-shadow:none}

.pr{margin-top:15px;border:1px dashed color-mix(in srgb,var(--acc) 45%,var(--line));border-radius:12px;background:color-mix(in srgb,var(--acc) 5%,var(--surface));overflow:hidden}
.pr-t{
  width:100%;display:flex;align-items:center;justify-content:space-between;gap:10px;
  padding:11px 13px;background:none;border:0;cursor:pointer;
  color:var(--acc);font-weight:800;font-size:.86rem;text-align:left;
}
.pr-t svg{width:16px;height:16px;transition:transform .25s}
.pr.open .pr-t svg{transform:rotate(180deg)}
.pr-b{display:grid;grid-template-rows:0fr;transition:grid-template-rows .3s ease}
.pr.open .pr-b{grid-template-rows:1fr}
.pr-in{overflow:hidden}
pre{
  margin:0;padding:13px 14px;white-space:pre-wrap;word-break:break-word;
  font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace;
  font-size:.79rem;line-height:1.62;color:var(--ink);
  background:var(--surface-2);border-top:1px solid var(--line);
  max-height:340px;overflow:auto;
}
pre::-webkit-scrollbar{width:8px}
.pr-a{display:flex;flex-wrap:wrap;gap:8px;padding:11px 13px}
.btn{
  display:inline-flex;align-items:center;gap:7px;cursor:pointer;
  padding:8px 13px;border-radius:10px;font-weight:700;font-size:.82rem;
  background:var(--surface);color:var(--ink);border:1px solid var(--line);
  transition:background .2s,color .2s,border-color .2s,transform .15s,filter .15s;
}
.btn svg{width:15px;height:15px}
.btn:hover{transform:translateY(-1px);border-color:var(--acc)}
.btn.acc{background:var(--acc);border-color:transparent;color:#fff;box-shadow:0 4px 12px color-mix(in srgb,var(--acc) 30%,transparent)}
.btn.acc:hover{filter:brightness(1.08)}
.btn.ok{background:var(--ok);border-color:transparent;color:#fff}

.shot{margin-top:15px;cursor:zoom-in}
.shot img{width:100%;display:block;border-radius:12px;border:1px solid var(--line)}
.shot-ph{
  aspect-ratio:16/9;border-radius:12px;padding:14px;text-align:center;
  border:1.5px dashed color-mix(in srgb,var(--acc) 50%,var(--line));
  background:repeating-linear-gradient(45deg,color-mix(in srgb,var(--acc) 6%,var(--surface)) 0 12px,var(--surface-2) 12px 24px);
  display:grid;place-content:center;justify-items:center;gap:5px;color:var(--muted);font-size:.78rem;
}
.shot-ph svg{width:26px;height:26px;color:var(--acc);opacity:.8}
.shot-ph b{color:var(--acc);font-family:ui-monospace,Menlo,Consolas,monospace;font-size:.82rem}
.shot.ph{cursor:default}
figcaption{margin-top:7px;font-size:.79rem;color:var(--muted)}

/* ---------- Конструктор ---------- */
.cons{margin-top:20px;background:var(--surface);border:1px solid var(--line);border-radius:var(--r);box-shadow:var(--shadow);overflow:hidden;animation:rise .5s .2s both}
.cons::before{content:"";display:block;height:4px;background:var(--acc)}
.cons-in{padding:18px 20px}
.cons-head{display:flex;align-items:center;gap:12px}
.cons-head .c-ico{width:42px;height:42px}
.cons-title{font-size:1.05rem;font-weight:800}
.cons-hint{color:var(--muted);font-size:.85rem;margin-top:2px}
.cons-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin-top:16px}
.field label{display:block;font-size:.7rem;font-weight:800;letter-spacing:.1em;text-transform:uppercase;color:var(--muted);margin-bottom:6px}
.sel{position:relative}
.sel select{
  width:100%;appearance:none;-webkit-appearance:none;cursor:pointer;
  padding:10px 34px 10px 12px;border-radius:11px;border:1px solid var(--line);
  background:var(--surface-2);color:var(--ink);font:inherit;font-size:.87rem;font-weight:600;
  transition:border-color .2s,box-shadow .2s;
}
.sel select:focus{outline:none;border-color:var(--acc);box-shadow:0 0 0 3px color-mix(in srgb,var(--acc) 20%,transparent)}
.sel::after{content:"";position:absolute;right:13px;top:50%;width:8px;height:8px;border-right:2px solid var(--acc);border-bottom:2px solid var(--acc);transform:translateY(-70%) rotate(45deg);pointer-events:none}
.cons-out{margin-top:16px;border:1px solid var(--line);border-radius:12px;overflow:hidden}
.cons-meta{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:9px 13px;background:color-mix(in srgb,var(--acc) 8%,var(--surface));font-size:.76rem;font-weight:800;color:var(--acc);letter-spacing:.06em;text-transform:uppercase}
.cons-out pre{border-top:1px solid var(--line);max-height:300px}
.cons-out pre.flash{animation:flash .5s ease}
@keyframes flash{0%{background:color-mix(in srgb,var(--acc) 16%,var(--surface-2))}100%{background:var(--surface-2)}}
.cons-a{display:flex;flex-wrap:wrap;gap:8px;padding:12px 13px;border-top:1px solid var(--line)}

/* ---------- Футер ---------- */
footer{background:var(--coal);color:#c9c9cf;padding:22px 0;margin-top:auto;position:relative;z-index:1}
footer::before{content:"";display:block;height:2px;background:linear-gradient(90deg,var(--danger),#5e5ce6,var(--hero-acc));margin-bottom:20px}
.foot{text-align:center;font-size:.82rem;line-height:1.7}
.foot a{color:color-mix(in srgb,var(--hero-acc) 70%,#fff);text-decoration:none;font-weight:700}
.foot a:hover{text-decoration:underline}
.foot .sep{margin:0 8px;opacity:.5}

/* ---------- Лайтбокс ---------- */
.lb{position:fixed;inset:0;z-index:100;display:none;place-items:center;padding:20px;background:rgba(10,10,13,.88);backdrop-filter:blur(6px)}
.lb.open{display:grid}
.lb-in{position:relative;display:inline-block;max-width:min(92vw,1000px);animation:lbpop .25s ease}
@keyframes lbpop{from{opacity:0;transform:scale(.96)}to{opacity:1;transform:scale(1)}}
.lb-in img{display:block;max-width:100%;max-height:80vh;border-radius:14px;box-shadow:0 30px 80px rgba(0,0,0,.6)}
.lb-cap{margin-top:10px;text-align:center;color:#e8e8ec;font-size:.85rem}
.lb-x{
  position:absolute;top:10px;right:10px;width:34px;height:34px;border-radius:50%;cursor:pointer;
  background:rgba(20,20,24,.82);color:#fff;border:1px solid rgba(255,255,255,.3);
  display:grid;place-items:center;transition:background .2s,transform .15s;
}
.lb-x:hover{background:var(--danger);transform:scale(1.06)}
.lb-x svg{width:16px;height:16px}

/* ---------- Тост ---------- */
.toast{
  position:fixed;left:50%;bottom:26px;transform:translate(-50%,80px);z-index:120;
  background:var(--coal);color:#fff;padding:11px 18px;border-radius:999px;
  font-size:.84rem;font-weight:700;box-shadow:0 14px 34px rgba(0,0,0,.4);
  border:1px solid rgba(255,255,255,.16);opacity:0;pointer-events:none;
  transition:transform .3s cubic-bezier(.2,.8,.3,1.2),opacity .3s;max-width:88vw;text-align:center;
}
.toast.show{transform:translate(-50%,0);opacity:1}

/* ---------- Адаптив ---------- */
@media (max-width:980px){
  .tab{flex:1 1 calc(50% - 10px)}
}
@media (max-width:860px){
  .cons-grid{grid-template-columns:1fr}
}
@media (max-width:720px){
  .wrap{padding:0 16px}
  .head-name{display:none}
  .hero{padding:20px 0 12px}
  .hero-in{gap:14px}
  .emblem{width:64px;height:64px;box-shadow:0 0 0 4px color-mix(in srgb,var(--hero-acc) 14%,transparent),0 10px 22px color-mix(in srgb,var(--hero-acc) 32%,transparent)}
  .emblem svg{width:30px;height:30px}
  .tabs{gap:8px}
  .tab{flex:1 1 calc(50% - 8px);padding:10px 10px;font-size:.84rem}
  .panel{margin-top:10px}
  .c-in{padding:16px 16px 18px}
  .foot .sep{display:none}
  .foot .fl{display:block}
}
@media (max-width:480px){
  .tab{flex:1 1 100%}
}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation:none!important;transition:none!important}
  html{scroll-behavior:auto}
}
</style>
</head>
<body>

<header>
  <div class="wrap head-in">
    <a class="brand" href="https://mmmaslikov.github.io/tpg/" aria-label="Точка ИИ — главная каталога">
      <span class="b-dot"></span>Точка&nbsp;ИИ
    </a>
    <span class="head-name" id="headName"></span>
    <span class="head-sp"></span>
    <button class="theme-btn" id="themeBtn" type="button" aria-label="Переключить тему"></button>
  </div>
</header>

<section class="hero">
  <div class="wrap hero-in">
    <div>
      <div class="kicker" id="kicker"></div>
      <h1 id="heroTitle"></h1>
      <div class="hero-sub" id="heroSub"></div>
      <div class="chips" id="chips"></div>
    </div>
    <div class="emblem" id="emblem" aria-hidden="true"></div>
  </div>
</section>

<main class="wrap" style="flex:1;display:flex;flex-direction:column">
  <div class="tabs" id="tabs" role="tablist" aria-label="Разделы страницы сферы"></div>
  <div class="panel" id="panel" role="tabpanel"></div>
</main>

<footer>
  <div class="wrap foot" id="foot"></div>
</footer>

<div class="lb" id="lb" role="dialog" aria-modal="true" aria-label="Просмотр скриншота">
  <div class="lb-in">
    <img id="lbImg" src="" alt="">
    <button class="lb-x" id="lbX" type="button" aria-label="Закрыть"></button>
    <div class="lb-cap" id="lbCap"></div>
  </div>
</div>

<div class="toast" id="toast" role="status" aria-live="polite"></div>

<noscript><div style="padding:24px;text-align:center">Для работы страницы включите JavaScript.</div></noscript>

<script>
/* ================= ICONS ================= */
const I=p=>'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">'+p+'</svg>';
const ICONS={
  pen:I('<path d="M17 3a2.83 2.83 0 1 1 4 4L7.5 20.5 2 22l1.5-5.5L17 3z"/>'),
  book:I('<path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/>'),
  check:I('<path d="M20 6L9 17l-5-5"/>'),
  shield:I('<path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>'),
  target:I('<circle cx="12" cy="12" r="9"/><circle cx="12" cy="12" r="5"/><circle cx="12" cy="12" r="1.2" fill="currentColor" stroke="none"/>'),
  chart:I('<path d="M18 20V10M12 20V4M6 20v-6"/>'),
  trophy:I('<path d="M6 9H4.5a2.5 2.5 0 0 1 0-5H6"/><path d="M18 9h1.5a2.5 2.5 0 0 0 0-5H18"/><path d="M4 22h16"/><path d="M10 14.66V17c0 .55-.47.98-.97 1.21C7.85 18.75 7 20.24 7 22"/><path d="M14 14.66V17c0 .55.47.98.97 1.21C16.15 18.75 17 20.24 17 22"/><path d="M18 2H6v7a6 6 0 0 0 12 0V2z"/>'),
  rocket:I('<path d="M4.5 16.5c-1.5 1.26-2 5-2 5s3.74-.5 5-2c.71-.84.7-2.13-.09-2.91a2.18 2.18 0 0 0-2.91-.09z"/><path d="M12 15l-3-3a22 22 0 0 1 2-3.95A12.88 12.88 0 0 1 22 2c0 2.72-.78 7.5-6 11a22.35 22.35 0 0 1-4 2z"/><path d="M9 12H4s.55-3.03 2-4c1.62-1.08 5 0 5 0"/><path d="M12 15v5s3.03-.55 4-2c1.08-1.62 0-5 0-5"/>'),
  star:I('<polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26"/>'),
  bulb:I('<path d="M9 18h6M10 22h4"/><path d="M12 2a7 7 0 0 0-4 12.7c.6.5 1 1.4 1 2.3h6c0-.9.4-1.8 1-2.3A7 7 0 0 0 12 2z"/>'),
  doc:I('<path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6M16 13H8M16 17H8"/>'),
  chat:I('<path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/>'),
  link:I('<path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"/><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"/>'),
  spark:I('<path d="M12 3l1.9 5.8L20 10l-6.1 1.2L12 17l-1.9-5.8L4 10l6.1-1.2L12 3z"/><path d="M19 15l.7 2.1L22 18l-2.3.9L19 21l-.7-2.1L16 18l2.3-.9L19 15z"/>'),
  users:I('<path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87M16 3.13a4 4 0 0 1 0 7.75"/>'),
  copy:I('<rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"/>'),
  ext:I('<path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><path d="M15 3h6v6M10 14L21 3"/>'),
  arrow:I('<path d="M5 12h14M12 5l7 7-7 7"/>'),
  chev:I('<path d="M6 9l6 6 6-6"/>'),
  sun:I('<circle cx="12" cy="12" r="4"/><path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4"/>'),
  moon:I('<path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>'),
  close:I('<path d="M18 6L6 18M6 6l12 12"/>'),
  image:I('<rect x="3" y="3" width="18" height="18" rx="2"/><circle cx="8.5" cy="8.5" r="1.5"/><path d="M21 15l-5-5L5 21"/>'),
  dice:I('<rect x="3" y="3" width="18" height="18" rx="3"/><path d="M8 8h.01M16 8h.01M12 12h.01M8 16h.01M16 16h.01"/>'),
  calc:I('<rect x="4" y="2" width="16" height="20" rx="2"/><path d="M8 6h8M8 12h.01M12 12h.01M16 12h.01M8 16h.01M12 16h.01M16 16h.01"/>'),
  flask:I('<path d="M9 3h6M10 3v6l-5.5 9.5A2 2 0 0 0 6.2 21h11.6a2 2 0 0 0 1.7-2.5L14 9V3"/><path d="M7.5 15h9"/>'),
  gear:I('<circle cx="12" cy="12" r="3"/><path d="M12 2v3M12 19v3M2 12h3M19 12h3M4.9 4.9l2.1 2.1M17 17l2.1 2.1M4.9 19.1L7 17M17 7l2.1-2.1"/>'),
  globe:I('<circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3a15 15 0 0 1 0 18M12 3a15 15 0 0 0 0 18"/>'),
  palette:I('<circle cx="12" cy="12" r="9"/><circle cx="8.5" cy="10" r="1" fill="currentColor" stroke="none"/><circle cx="12" cy="7.5" r="1" fill="currentColor" stroke="none"/><circle cx="15.5" cy="10" r="1" fill="currentColor" stroke="none"/><path d="M12 21a3 3 0 0 0 0-6h-1"/>'),
  music:I('<path d="M9 18V5l12-2v13"/><circle cx="6" cy="18" r="3"/><circle cx="18" cy="16" r="3"/>'),
  heart:I('<path d="M20.8 4.6a5.5 5.5 0 0 0-7.8 0L12 5.6l-1-1a5.5 5.5 0 0 0-7.8 7.8l1 1L12 21.2l7.8-7.8 1-1a5.5 5.5 0 0 0 0-7.8z"/>'),
  code:I('<path d="M16 18l6-6-6-6M8 6l-6 6 6 6"/>'),
  leaf:I('<path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.5 19 2c1 2 2 4.2 2 8 0 5.5-4.8 10-10 10z"/><path d="M2 21c0-3 1.9-5.5 5-6"/>'),
  ball:I('<circle cx="12" cy="12" r="9"/><path d="M12 3v18M3 12h18M5.6 5.6c3 3 9.8 3 12.8 0M5.6 18.4c3-3 9.8-3 12.8 0"/>')
};

/* ================= PAL (палитра каталога, не менять) ================= */
const PAL={
  red:"#ff375f",
  orange:"#ff9f0a",
  yellow:"#ffd60a",
  green:"#30d158",
  teal:"#40c8e0",
  blue:"#0a84ff",
  indigo:"#5e5ce6",
  purple:"#bf5af2"
};

/* ================= MO — данные сферы ================= */
const MO={
  id:"rus",
  title:"Русский язык и литература",
  full:"МО русского языка и литературы",
  sub:["Методическое объединение ЧОУ «Точка будущего»","Страница каталога «Точка ИИ»"],
  head:"Нелепова Светлана",
  icon:"pen",
  color:"#ff375f",
  colorDark:"#ff5a7a",
  chips:"Промты, уроки, подготовка к экзаменам"
};

/* ================= TABS ================= */
const TABS=[
  {id:"start",  name:"С чего начать",     emo:"🚦", c:PAL.green},
  {id:"prompts",name:"Промты и сервисы",  emo:"🎯", c:PAL.red, cons:true},
  {id:"lessons",name:"Уроки и материалы", emo:"📚", c:PAL.blue},
  {id:"exams",  name:"ЕГЭ, ОГЭ и ВПР",    emo:"🏆", c:PAL.orange}
];

/* ================= CONTENT ================= */
const CONTENT={

start:{
intro:"Добро пожаловать! Это страница МО русского языка и литературы: здесь нейросеть становится помощником словесника — анализирует произведения, проверяет работы, собирает сочинения, уроки, рабочие листы, отчёты и тренажёры к ЕГЭ, ОГЭ и ВПР. Опыт работы с ИИ не нужен: начните с трёх карточек ниже — словарь, правила хорошей просьбы и границы безопасности. Дальше — готовые промты и материалы, которые экономят вечера.",
cards:[
{icon:"bulb",title:"Знакомство: ИИ в работе словесника",
 desc:"Наше МО закрывает восемь ежедневных задач: <b>анализ текстов</b>, <b>проверку орфографии и пунктуации</b>, сочинения и творческие задания, планы уроков и презентации, рабочие листы, дифференцированные задания, отчётность и подготовку к ГИА. Ниже — пять слов, которые встретятся на каждой вкладке. Нажмите на термин, чтобы раскрыть определение.",
 terms:[
  ["Нейросеть","Программа, обученная на миллионах текстов. Понимает вопрос на обычном русском языке и отвечает связным текстом — черновиком, который проверяет учитель."],
  ["Чат-бот","Окно диалога с нейросетью: пишете вопрос — получаете ответ. Примеры: Qwen, ChatGPT. Диалог можно продолжать: «сделай проще», «добавь примеры», «оформи таблицей»."],
  ["Промт","Ваша просьба к нейросети, техзадание. Хороший промт = роль + задача + формат + ограничения. Чем точнее просьба, тем полезнее ответ."],
  ["Генерация","Создание нового материала по запросу: вариант заданий, план урока, рабочий лист, комментарий к ошибке. Это черновик, а не готовый документ."],
  ["Сервис","Сайт или приложение с нейросетью внутри: Qwen — для текстов и промтов, Gamma — для презентаций. У каждого сервиса своя сильная сторона."]
 ]},
{icon:"target",title:"Три правила хорошей просьбы",
 desc:"Промт — это техзадание. Проверьте свою просьбу по трём пунктам — и ответ станет заметно полезнее.",
 steps:[
  "<b>Кто вы и для кого.</b> «Я учитель русского языка, готовлю девятиклассников к ОГЭ» — нейросеть подстроит лексику, сложность и критерии под класс и задачу.",
  "<b>Что именно сделать.</b> Не «помоги с сочинением», а «составь план сочинения-рассуждения 9.3 по тексту о дружбе и приведи два аргумента из литературы».",
  "<b>Пример или ограничение.</b> «Оформи таблицей: ошибка — правило — исправление», «не более 150 слов», «без терминов для 5 класса». Формат экономит время на переделку."
 ]},
{icon:"shield",title:"Три «нельзя» по безопасности",
 desc:"Нейросеть — внешний сервис. Эти границы защищают учеников, родителей и вас.",
 steps:[
  "<b>Нельзя передавать персональные данные:</b> ФИО, оценки, фото и диагнозы учеников. Обезличивайте: «ученик 7 класса», «работа А».",
  "<b>Нельзя публиковать работы и изображения детей без согласия родителей.</b> Даже красивый сгенерированный пост сначала проходит согласование.",
  "<b>Нельзя отдавать результат без проверки.</b> Нейросеть может ошибиться в правиле или цитате — финальное слово всегда за учителем."
 ],
 links:[{label:"Раздел «Безопасность» на главной",url:"https://mmmaslikov.github.io/mift/#safety",same:true}]}
]},

prompts:{
intro:"Готовые техзадания для нейросети: скопируйте промт, вставьте свой текст вместо скобок [ ] — и получите разбор произведения, сочинение или комментарии к ошибкам. Разноуровневые тренажёры к ЕГЭ, ОГЭ и ВПР собраны на вкладке «ЕГЭ, ОГЭ и ВПР». Внизу страницы — конструктор: соберите промт под свою задачу за три клика, результат обновляется сразу.",
cards:[
{icon:"book",title:"Анализ текста и сочинение",
 desc:"Один промт закрывает два запроса МО: <b>глубокий разбор произведения</b> и <b>творческие задания</b> — тему сочинения, план, тезисы и вопросы для обсуждения.",
 prompt:"Ты — учитель-методист литературы с 20-летней практикой и эксперт по сочинениям ОГЭ/ЕГЭ.\n\nИСХОДНЫЕ ДАННЫЕ (заполните перед отправкой):\n— Произведение или фрагмент: [АВТОР, НАЗВАНИЕ / вставьте текст]\n— Класс и уровень: [например, 9 класс, базовый]\n— Формат работы: [анализ на уроке / сочинение-рассуждение 9.3 / итоговое сочинение]\n\nРЕЗУЛЬТАТ — строго по пунктам:\n1. Тема и идея произведения: 2–3 предложения, без пересказа.\n2. Проблематика: 3 проблемы в форме вопросов («Почему…?», «Как…?»).\n3. Ключевые герои: краткая характеристика + 1 точная цитата на каждого.\n4. Средства выразительности: таблица «приём — пример из текста — зачем автору» (5 строк).\n5. Лестница вопросов для обсуждения: 3 вопроса от простого к сложному.\n6. Творческий блок: тема сочинения по произведению, развёрнутый план из 5 пунктов и банк из 3 тезисов-аргументов.\n\nТРЕБОВАНИЯ:\n— цитаты только точные; если не уверен в дословности — пометь [ПРОВЕРИТЬ ПО ТЕКСТУ];\n— язык соответствует указанному классу, термины поясняй одним предложением;\n— опирайся на логику критериев ФИПИ для указанного формата;\n— не выдумывай факты биографии автора и сюжетные детали.\n\nВ конце добавь два блока: «Чек-лист самопроверки сочинения для ученика (5 пунктов)» и «Подсказка учителю: типичная ошибка класса при анализе этого текста»."},
{icon:"check",title:"Автопроверка: орфография и пунктуация",
 desc:"Не просто исправляет, а объясняет: <b>таблица ошибок с правилами</b>, сводка по типам и доброжелательный комментарий ученику — без оценок и ФИО.",
 prompt:"Ты — методист по русскому языку, проверяешь работы бережно и точно.\n\nИСХОДНЫЕ ДАННЫЕ:\n— Текст ученика (обезличенный, без ФИО): [ВСТАВЬТЕ ТЕКСТ]\n— Класс: [например, 7 класс]\n— Что проверяем: [орфография и пунктуация / только пунктуация]\n\nРЕЗУЛЬТАТ — строго по пунктам:\n1. Таблица разбора: «Фрагмент с ошибкой — Тип (орфография/пунктуация) — Правило простыми словами — Исправленный вариант».\n2. Сводка: сколько ошибок каждого типа; какие 3 правила встречаются чаще всего.\n3. Мини-тренировка: по каждому из 3 правил — одно предложение-пример с пропусками и ответом.\n4. Комментарий ученику: 3–4 предложения, доброжелательно, отметь 2 сильные стороны работы и зону роста. Без оценок и сравнений с другими.\n5. Заметка учителю: какие темы стоит вынести на ближайшую пятиминутку.\n\nТРЕБОВАНИЯ:\n— отличай ошибку от опечатки и авторской пунктуации; спорные случаи помечай [СПОРНО] и объясняй оба варианта;\n— не переписывай стиль ученика, исправляй только заявленное;\n— правило формулируй так, чтобы понял ученик указанного класса;\n— если ошибок нет — похвали и предложи одно усложнённое задание.\n\nВ конце добавь: «Тема для пятиминутки на следующем уроке + 3 предложения для разбора»."},
{icon:"link",title:"Сервисы под рукой",
 desc:"Где выполнять промты и чем собирать презентации. Тренажёры и площадки практики — на вкладке «ЕГЭ, ОГЭ и ВПР».",
 links:[
  {label:"Qwen — промты и тексты",url:"https://chat.qwen.ai"},
  {label:"Gamma — презентации к урокам",url:"https://gamma.app"},
  {label:"Тренажёры → «ЕГЭ, ОГЭ и ВПР»",url:"#exams",same:true}
 ]}
]},

lessons:{
intro:"Материалы, которые экономят вечера: презентации в Gamma, печатные рабочие листы и аналитика для отчётов МО. Каждый инструмент — с алгоритмом или готовым промтом; скриншоты показывают, как выглядит результат. Всё, что генерирует нейросеть, проходит вашу проверку перед выдачей ученикам.",
cards:[
{icon:"spark",title:"Презентации к урокам в Gamma",
 desc:"Мультимедийная презентация за 10 минут: опишите тему — Gamma соберёт слайды со структурой и визуалом. Останется расставить педагогические акценты.",
 steps:[
  "Откройте gamma.app и создайте аккаунт (вход через Google или почту).",
  "Нажмите «Create new» → «Generate» и выберите тип «Presentation».",
  "Вставьте описание: «Презентация к уроку литературы в 9 классе: поэма Н. В. Гоголя „Мёртвые души“, образы помещиков, 10 слайдов, на русском языке».",
  "Выберите тему оформления и дождитесь генерации — 10–15 слайдов со структурой и изображениями.",
  "Проверьте факты и цитаты, добавьте свои вопросы для обсуждения и домашнее задание.",
  "Экспортируйте в PDF/PPTX или показывайте прямо из браузера."
 ],
 links:[{label:"Открыть Gamma",url:"https://gamma.app"}],
 shots:[{file:"shot-rus-2.png",cap:"Слайд презентации Gamma: образы помещиков в «Мёртвых душах», 9 класс"}]},
{icon:"doc",title:"Рабочие листы по русскому языку",
 desc:"Промт собирает <b>печатный лист А4</b>: правило, разноуровневые упражнения, творческое задание и ключи — готово к раздаче.",
 prompt:"Ты — методист-разработчик дидактических материалов по русскому языку.\n\nИСХОДНЫЕ ДАННЫЕ:\n— Тема: [например, Н и НН в суффиксах прилагательных]\n— Класс: [например, 7 класс]\n— Время на лист: [15–20 минут]\n\nРЕЗУЛЬТАТ — рабочий лист строго по блокам:\n1. Шапка: тема, класс, строка «Имя: ______ Дата: ______», цель одним предложением.\n2. Правило в 3 предложениях + 1 разобранный пример.\n3. Уровень «База»: 6 заданий на узнавание и вставку пропущенных букв/знаков.\n4. Уровень «Практика»: 4 задания на применение — найди и исправь ошибку, объясни выбор.\n5. Уровень «Творчество»: 1 задание — составь 3 собственных предложения с изучаемой орфограммой/пунктограммой.\n6. Ключи для самопроверки — отдельным блоком в конце, мелким шрифтом.\n7. Поле самооценки: «Понял правило / Могу объяснить / Могу научить другого».\n\nТРЕБОВАНИЯ:\n— лист печатается на одном А4, без «воды», формулировки короткие;\n— примеры бери из школьной программы и литературы, лексика по возрасту;\n— задания не повторяют один и тот же тип действия;\n— ключи полные, без пропусков.\n\nВ конце добавь: «Адаптация для ОВЗ: два приёма упрощения этого листа».",
 shots:[{file:"shot-rus-1.png",cap:"Рабочий лист «Н и НН в суффиксах прилагательных»: три уровня и ключи"}]},
{icon:"chart",title:"Аналитика и отчётность МО",
 desc:"Справка к педсовету без вечернего марафона: дайте <b>обезличенные цифры</b> — промт соберёт структуру, таблицы и выводы.",
 prompt:"Ты — руководитель методического объединения учителей русского языка и литературы, опытный автор аналитических справок.\n\nИСХОДНЫЕ ДАННЫЕ (только обезличенные, без ФИО учеников и учителей):\n— Период: [четверть / полугодие / год]\n— Мероприятия МО: [список: открытые уроки, недели литературы, олимпиады…]\n— Результаты срезов: [классы и проценты качества/успеваемости, без имён]\n— Проблемные зоны: [например, пунктуация в сложных предложениях, 7-е классы]\n\nРЕЗУЛЬТАТ — аналитическая справка по разделам:\n1. Цели и задачи МО на отчётный период (3–4 пункта).\n2. Качество знаний: таблица «Класс — было — стало — динамика», 2 вывода по цифрам.\n3. Мероприятия и результаты: что проведено, что дало эффект.\n4. Методическая работа: открытые уроки, взаимопосещения, курсы повышения квалификации.\n5. Проблемы и причины: 3 пункта, каждый с гипотезой причины.\n6. Выводы и план: 3 измеримых шага на следующий период (что, кто, срок).\n\nТРЕБОВАНИЯ:\n— официально-деловой стиль без канцелярита, объём 2–3 страницы А4;\n— используй только переданные цифры; недостающие помечай [УТОЧНИТЬ], не выдумывай;\n— никаких персональных данных, только классы и проценты.\n\nВ конце добавь: «Приложения: перечень таблиц для сборки» и «3 тезиса для выступления на педсовете (по 1 предложению)»."},
{icon:"link",title:"Ресурсы и библиотека МО",
 desc:"Где брать готовое и куда складывать своё. Библиотека рабочих листов МО пополняется материалами с этой страницы.",
 links:[
  {label:"Gamma — презентации",url:"https://gamma.app"},
  {label:"Инфоурок — материалы и рабочие листы",url:"https://infourok.ru"},
  {label:"Библиотека рабочих листов МО",url:"#",same:true}
 ]}
]},

exams:{
intro:"Системная подготовка к ГИА и мониторингам: генерация вариантов в формате экзамена, разбор типовых ошибок и банк разноуровневых тренажёров — от базового до олимпиадного. Готовые площадки для практики со статистикой — в карточке «Кабинет подготовки». Форматы и критерии сверяйте с актуальными демоверсиями ФИПИ.",
cards:[
{icon:"trophy",title:"Генерация вариантов и анализ ошибок",
 desc:"Мини-вариант в формате <b>ЕГЭ / ОГЭ / ВПР</b> со спецификацией и ключами + разбор типовых ошибок с правилами и приёмами.",
 prompt:"Ты — эксперт по подготовке к государственной итоговой аттестации по русскому языку.\n\nИСХОДНЫЕ ДАННЫЕ:\n— Экзамен: [ЕГЭ / ОГЭ / ВПР]\n— Класс: [9 / 11 / 5–8 для ВПР]\n— Темы или номера заданий: [например, задания 4–8 ЕГЭ: орфография]\n\nРЕЗУЛЬТАТ — строго по пунктам:\n1. Мини-вариант из 8–10 заданий в актуальном формате выбранного экзамена: точные формулировки, нумерация как в демоверсии.\n2. Ключи и спецификация: таблица «№ — проверяемое умение — уровень (база/повышенный) — ответ».\n3. Разбор типовых ошибок: 7 позиций в формате «пример ошибки — нарушенное правило — приём, как не ошибиться».\n4. Тайминг: сколько минут отвести на каждый блок и в каком порядке решать.\n\nТРЕБОВАНИЯ:\n— формат и формулировки — в логике актуальной демоверсии ФИПИ; если не уверен в изменениях текущего года, помечай [СВЕРИТЬ С ДЕМО];\n— тексты заданий — из школьной программы, без персональных данных;\n— сложность возрастает внутри варианта;\n— ключи однозначные, спорные — с пояснением.\n\nВ конце добавь: «Памятка ученику на экзамен: 5 правил самопроверки».",
 shots:[{file:"shot-rus-3.png",cap:"Разбор типичной ошибки: пунктуация в сложном предложении, тренажёр ОГЭ"}]},
{icon:"star",title:"Разноуровневые тренажёры",
 desc:"Банк <b>дифференцированных заданий</b>: три уровня с подсказками и ключами плюс карта перехода — для индивидуальной траектории каждого ученика.",
 prompt:"Ты — методист по системной подготовке к ЕГЭ, ОГЭ и ВПР по русскому языку.\n\nИСХОДНЫЕ ДАННЫЕ:\n— Экзамен и класс: [например, ОГЭ, 9 класс]\n— Тема: [например, знаки препинания в сложном предложении]\n— Диапазон учеников: [от пробелов в базе до претендентов на высокий балл]\n\nРЕЗУЛЬТАТ — банк заданий по уровням:\n1. Уровень А (база): 8 заданий на узнавание и применение по образцу; к каждому — подсказка с правилом.\n2. Уровень B (уверенный): 8 заданий на применение без подсказок; краткое решение к каждому.\n3. Уровень C (продвинутый): 6 заданий на анализ и конструирование (составь схему, найди закономерность, отредактируй текст); развёрнутый разбор.\n4. Ключи — отдельным блоком по уровням.\n5. Карта прогресса: при каком результате ученик переходит на следующий уровень (например, 7 из 8 без подсказок).\n\nТРЕБОВАНИЯ:\n— типы заданий не повторяются внутри уровня, сложность растёт;\n— материал — школьная программа, формулировки в логике выбранного экзамена;\n— на каждый уровень — не более 20 минут работы;\n— без персональных данных; спорные ответы поясняй.\n\nВ конце добавь: «Индивидуальный маршрут: как комбинировать уровни для трёх типов учеников (пробелы / норма / высокий балл)»."},
{icon:"rocket",title:"Кабинет подготовки",
 desc:"Проверенные площадки с вариантами и статистикой: давайте ученикам ссылки на практику, а себе — готовые каталоги заданий.",
 links:[
  {label:"Решу ЕГЭ — русский язык",url:"https://ege.sdamgia.ru"},
  {label:"Решу ОГЭ — русский язык",url:"https://oge.sdamgia.ru"},
  {label:"Решу ВПР — русский язык",url:"https://vpr.sdamgia.ru"}
 ]}
]}
};

/* ================= CONS — конструктор промтов ================= */
const CONS={
  title:"Конструктор промтов",
  hint:"Соберите техзадание под свою задачу за три клика — промт обновляется сразу.",
  subjects:[
    "Сочинение-рассуждение (ОГЭ/ЕГЭ)",
    "Анализ литературного произведения",
    "Правило пунктуации",
    "Орфографический разбор",
    "Методическая разработка урока"
  ],
  formats:[
    "Таблица с комментариями",
    "Пошаговый план (алгоритм)",
    "Критериальный чек-лист",
    "Текст с развернутыми пояснениями",
    "Банк тестовых заданий"
  ],
  outputs:[
    "Для ученика 5–7 классов",
    "Для ученика 9–11 классов (подготовка к экзаменам)",
    "Для печати как рабочий лист",
    "Для методического отчета или педсовета",
    "Для сообщения родителям"
  ]
};

/* ================= ДВИЖОК ================= */
const $=s=>document.querySelector(s);
const esc=s=>String(s).replace(/&/g,"&amp;").replace(/</g,"&lt;").replace(/>/g,"&gt;");
const state={tab:TABS[0].id};
let toastTimer=null;

function toast(msg){
  const t=$("#toast");
  t.textContent=msg;t.classList.add("show");
  clearTimeout(toastTimer);
  toastTimer=setTimeout(()=>t.classList.remove("show"),2200);
}

/* --- Тема --- */
function applyTheme(dark){
  document.body.classList.toggle("dark",dark);
  $("#themeBtn").innerHTML=(dark?ICONS.sun:ICONS.moon)+"<span>"+(dark?"Светлая":"Тёмная")+"</span>";
  try{localStorage.setItem("mift-theme",dark?"dark":"light");}catch(e){}
}
function initTheme(){
  let saved=null;
  try{saved=localStorage.getItem("mift-theme");}catch(e){}
  const dark=saved?saved==="dark":window.matchMedia("(prefers-color-scheme: dark)").matches;
  applyTheme(dark);
}

/* --- Карточка --- */
function cardBlock(c,i){
  let h='<article class="card" style="--i:'+i+'"><div class="c-in">';
  h+='<div class="c-head"><span class="c-ico">'+(ICONS[c.icon]||ICONS.doc)+'</span><h3 class="c-title">'+c.title+'</h3></div>';
  if(c.desc)h+='<p class="c-desc">'+c.desc+'</p>';
  if(c.steps){
    h+='<ol class="steps">'+c.steps.map((s,n)=>'<li><span class="n">'+(n+1)+'</span><span>'+s+'</span></li>').join("")+'</ol>';
  }
  if(c.terms){
    h+='<div class="terms">'+c.terms.map(t=>'<details class="term"><summary>'+t[0]+'</summary><div class="term-b">'+t[1]+'</div></details>').join("")+'</div>';
  }
  if(c.links){
    h+='<div class="links">'+c.links.map(l=>{
      const ext=!l.same;
      return '<a class="lnk'+(l.same?' ghost':'')+'" href="'+l.url+'"'+(ext?' target="_blank" rel="noopener noreferrer"':'')+'>'+
        (ext?ICONS.ext:ICONS.arrow)+'<span>'+l.label+'</span></a>';
    }).join("")+'</div>';
  }
  if(c.prompt){
    h+='<div class="pr">'+
      '<button class="pr-t" type="button" data-act="pr" aria-expanded="false"><span class="pr-label">✦ Показать промт</span>'+ICONS.chev+'</button>'+
      '<div class="pr-b"><div class="pr-in"><pre>'+esc(c.prompt)+'</pre>'+
      '<div class="pr-a">'+
      '<button class="btn" type="button" data-act="copy">'+ICONS.copy+'<span>Скопировать</span></button>'+
      '<button class="btn acc" type="button" data-act="qwen">'+ICONS.chat+'<span>Открыть в Qwen</span></button>'+
      '</div></div></div></div>';
  }
  if(c.shots&&c.shots.length){
    h+=c.shots.map(s=>'<figure class="shot" data-act="shot" data-file="'+s.file+'" data-cap="'+esc(s.cap)+'">'+
      '<img src="images/'+s.file+'" alt="'+esc(s.cap)+'" loading="lazy">'+
      '<figcaption>'+s.cap+'</figcaption></figure>').join("");
  }
  h+='</div></article>';
  return h;
}

/* --- Заглушка скриншота --- */
function phHTML(file){
  return '<div class="shot-ph">'+ICONS.image+'<span>Скриншот появится после загрузки файла</span><b>'+file+'</b><span>Положите его в папку images/</span></div>';
}

/* --- Конструктор --- */
function consBlock(){
  const opt=a=>a.map((v,i)=>'<option value="'+i+'">'+v+'</option>').join("");
  return '<section class="cons"><div class="cons-in">'+
    '<div class="cons-head"><span class="c-ico">'+ICONS.spark+'</span><div><div class="cons-title">'+CONS.title+'</div><div class="cons-hint">'+CONS.hint+'</div></div></div>'+
    '<div class="cons-grid">'+
    '<div class="field"><label>Предмет задачи</label><div class="sel"><select data-cons="subject">'+opt(CONS.subjects)+'</select></div></div>'+
    '<div class="field"><label>Формат результата</label><div class="sel"><select data-cons="format">'+opt(CONS.formats)+'</select></div></div>'+
    '<div class="field"><label>Адресат</label><div class="sel"><select data-cons="output">'+opt(CONS.outputs)+'</select></div></div>'+
    '</div>'+
    '<div class="cons-out"><div class="cons-meta"><span>Готовый промт</span><span data-cons="count"></span></div>'+
    '<pre data-cons="pre"></pre>'+
    '<div class="cons-a">'+
    '<button class="btn" type="button" data-act="copy">'+ICONS.copy+'<span>Скопировать</span></button>'+
    '<button class="btn acc" type="button" data-act="qwen">'+ICONS.chat+'<span>Открыть в Qwen</span></button>'+
    '<button class="btn" type="button" data-act="cons-rand">'+ICONS.dice+'<span>Случайный набор</span></button>'+
    '</div></div></div></section>';
}
function consGen(){
  const p=$("#panel");
  const s=p.querySelector('[data-cons="subject"]'),f=p.querySelector('[data-cons="format"]'),o=p.querySelector('[data-cons="output"]');
  if(!s)return;
  const subject=CONS.subjects[+s.value],format=CONS.formats[+f.value],output=CONS.outputs[+o.value];
  const text=
"Ты — опытный учитель русского языка и литературы и методист.\n\n"+
"ЗАДАЧА: "+subject+".\n"+
"ФОРМАТ РЕЗУЛЬТАТА: "+format+".\n"+
"АДРЕСАТ: "+output+".\n\n"+
"Выполни по шагам:\n"+
"1. Уточни задачу одним предложением: что делаем и зачем.\n"+
"2. Дай основной результат строго в формате «"+format+"».\n"+
"3. Подбери 2 точных примера из школьной программы по теме «"+subject+"».\n"+
"4. Добавь чек-лист самопроверки для ученика (4–5 пунктов).\n\n"+
"ТРЕБОВАНИЯ:\n"+
"— язык и сложность соответствуют адресату «"+output+"»;\n"+
"— терминология и критерии — в логике актуальных демоверсий ФИПИ;\n"+
"— без персональных данных учеников; спорные места помечай [ПРОВЕРИТЬ];\n"+
"— объём компактный, результат готов к использованию на уроке.\n\n"+
"В конце добавь: «Рекомендация учителю: как встроить результат в урок за 10 минут».";
  const pre=p.querySelector('[data-cons="pre"]');
  pre.textContent=text;
  pre.classList.remove("flash");void pre.offsetWidth;pre.classList.add("flash");
  p.querySelector('[data-cons="count"]').textContent=text.length+" символов";
}

/* --- Вкладки --- */
function switchTab(id,push){
  const tab=TABS.find(t=>t.id===id)||TABS[0];
  state.tab=tab.id;
  document.querySelectorAll(".tab").forEach(b=>{
    const on=b.dataset.id===tab.id;
    b.setAttribute("aria-selected",on?"true":"false");
    b.tabIndex=on?0:-1;
  });
  const panel=$("#panel");
  panel.style.setProperty("--acc",tab.c);
  panel.setAttribute("aria-labelledby","tab-"+tab.id);
  const data=CONTENT[tab.id];
  let h='<p class="intro">'+data.intro+'</p><div class="cards">'+data.cards.map((c,i)=>cardBlock(c,i)).join("")+'</div>';
  if(tab.cons)h+=consBlock();
  panel.innerHTML=h;
  if(tab.cons)consGen();
  if(push!==false){try{history.replaceState(null,"","#"+tab.id);}catch(e){}}
}

/* --- Копирование / Qwen --- */
function copyText(text,btn){
  const done=()=>{
    if(btn){
      const span=btn.querySelector("span"),old=span?span.textContent:"";
      btn.classList.add("ok");if(span)span.textContent="Скопировано ✓";
      setTimeout(()=>{btn.classList.remove("ok");if(span)span.textContent=old;},1600);
    }
    toast("Промт скопирован в буфер обмена");
  };
  if(navigator.clipboard&&navigator.clipboard.writeText){
    navigator.clipboard.writeText(text).then(done).catch(()=>fallback());
  }else fallback();
  function fallback(){
    const ta=document.createElement("textarea");
    ta.value=text;ta.style.position="fixed";ta.style.opacity="0";
    document.body.appendChild(ta);ta.select();
    try{document.execCommand("copy");done();}catch(e){toast("Не удалось скопировать — выделите текст вручную");}
    ta.remove();
  }
}
function openQwen(text){
  window.open("https://chat.qwen.ai/?q="+encodeURIComponent(text),"_blank","noopener");
}

/* --- Лайтбокс --- */
function openLB(src,cap){
  $("#lbImg").src=src;$("#lbImg").alt=cap;$("#lbCap").textContent=cap;
  $("#lb").classList.add("open");document.body.classList.add("lb-lock");
  $("#lbX").focus();
}
function closeLB(){
  $("#lb").classList.remove("open");document.body.classList.remove("lb-lock");
}

/* --- Сборка страницы --- */
function renderApp(){
  document.title=MO.full+" · Точка ИИ";
  const md=document.querySelector('meta[name="description"]');
  if(md)md.setAttribute("content",MO.full+" — страница каталога «Точка ИИ». "+MO.chips+". Куратор: "+MO.head+".");
  $("#headName").textContent=MO.full;
  $("#kicker").textContent="Точка ИИ · применение ИИ по сферам";
  $("#heroTitle").textContent=MO.title;
  $("#heroSub").innerHTML=MO.sub.map(esc).join("<br>");
  $("#chips").innerHTML=
    '<span class="chip">👩‍🏫 '+esc(MO.head)+'</span>'+
    '<span class="chip">ЧОУ «Точка будущего»</span>'+
    '<span class="chip acc">'+esc(MO.chips)+'</span>';
  $("#emblem").innerHTML=ICONS[MO.icon]||ICONS.pen;
  $("#lbX").innerHTML=ICONS.close;

  $("#tabs").innerHTML=TABS.map(t=>
    '<button class="tab" type="button" role="tab" id="tab-'+t.id+'" data-id="'+t.id+'" style="--tc:'+t.c+'" aria-selected="false" aria-controls="panel" tabindex="-1">'+
    '<span class="dot"></span><span class="emo">'+t.emo+'</span><span>'+t.name+'</span></button>').join("");

  $("#foot").innerHTML=
    '<span class="fl">© 2026 ЧОУ «Точка будущего» · <a href="https://mmmaslikov.github.io/tpg/">Каталог «Точка ИИ»</a></span>'+
    '<span class="sep">·</span>'+
    '<span class="fl">'+esc(MO.full)+' · Куратор: '+esc(MO.head)+'</span>';

  /* Клики по вкладкам */
  $("#tabs").addEventListener("click",e=>{
    const b=e.target.closest(".tab");if(b)switchTab(b.dataset.id);
  });
  /* Клавиатурная навигация вкладок */
  $("#tabs").addEventListener("keydown",e=>{
    const btns=[...document.querySelectorAll(".tab")];
    const i=btns.findIndex(b=>b.dataset.id===state.tab);
    let n=null;
    if(e.key==="ArrowRight")n=(i+1)%btns.length;
    else if(e.key==="ArrowLeft")n=(i-1+btns.length)%btns.length;
    else if(e.key==="Home")n=0;
    else if(e.key==="End")n=btns.length-1;
    if(n!==null){e.preventDefault();switchTab(btns[n].dataset.id);btns[n].focus();}
  });

  /* Делегирование действий в панели */
  const panel=$("#panel");
  panel.addEventListener("click",e=>{
    const el=e.target.closest("[data-act]");if(!el)return;
    const act=el.dataset.act;
    if(act==="pr"){
      const pr=el.closest(".pr");const open=pr.classList.toggle("open");
      el.setAttribute("aria-expanded",open?"true":"false");
      el.querySelector(".pr-label").textContent=open?"✦ Скрыть промт":"✦ Показать промт";
    }else if(act==="copy"){
      const scope=el.closest(".pr")||el.closest(".cons");
      const pre=scope&&scope.querySelector("pre");
      if(pre)copyText(pre.textContent,el);
    }else if(act==="qwen"){
      const scope=el.closest(".pr")||el.closest(".cons");
      const pre=scope&&scope.querySelector("pre");
      if(pre)openQwen(pre.textContent);
    }else if(act==="cons-rand"){
      const rnd=a=>Math.floor(Math.random()*a.length);
      panel.querySelector('[data-cons="subject"]').value=rnd(CONS.subjects);
      panel.querySelector('[data-cons="format"]').value=rnd(CONS.formats);
      panel.querySelector('[data-cons="output"]').value=rnd(CONS.outputs);
      consGen();toast("Случайный набор собран");
    }else if(act==="shot"){
      if(el.classList.contains("ph")){toast("Файл ещё не загружен: "+el.dataset.file);return;}
      openLB("images/"+el.dataset.file,el.dataset.cap);
    }
  });
  panel.addEventListener("change",e=>{
    if(e.target.matches("[data-cons]"))consGen();
  });
  /* Заглушки скриншотов (error не всплывает — ловим в capture) */
  panel.addEventListener("error",e=>{
    const img=e.target;
    if(img.tagName==="IMG"&&img.closest(".shot")){
      const fig=img.closest(".shot");
      fig.classList.add("ph");
      img.outerHTML=phHTML(fig.dataset.file);
    }
  },true);

  /* Лайтбокс */
  $("#lb").addEventListener("click",e=>{if(e.target.id==="lb")closeLB();});
  $("#lbX").addEventListener("click",closeLB);
  document.addEventListener("keydown",e=>{if(e.key==="Escape")closeLB();});

  /* Тема */
  $("#themeBtn").addEventListener("click",()=>applyTheme(!document.body.classList.contains("dark")));

  /* Hash-вкладки */
  const fromHash=()=>{
    const id=location.hash.replace("#","");
    if(TABS.some(t=>t.id===id))switchTab(id,false);
  };
  window.addEventListener("hashchange",fromHash);
  const initId=location.hash.replace("#","");
  switchTab(TABS.some(t=>t.id===initId)?initId:TABS[0].id,false);
}

initTheme();
renderApp();
</script>
</body>
</html>
