# arvind-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Marginalia — Notes on design, code & culture</title>
<meta name="description" content="A small magazine about the work behind the work — essays on interface design, front-end craft, focus, and reading closely.">
<script>
/* Set theme before first paint to avoid flash */
try{const t=localStorage.getItem('marginalia.theme');
if(t? t==='dark' : matchMedia('(prefers-color-scheme: dark)').matches)document.documentElement.classList.add('dark');}catch(e){}
</script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300..900;1,9..144,300..900&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
<style>
/* ============ Tokens ============ */
:root{
  --bg:#f6f1e7; --bg-soft:#efe8d9; --surface:#fffdf7;
  --ink:#211d15; --ink-2:#4f4838; --muted:#847a66;
  --line:#e2d9c6; --line-2:#d2c7ae;
  --accent:#bc4b22; --accent-ink:#fffdf7; --accent-soft:rgba(188,75,34,.12);
  --shadow:0 22px 48px -22px rgba(60,45,20,.28);
  --serif:"Fraunces", Georgia, serif;
  --sans:"Inter", -apple-system, sans-serif;
  --mono:"JetBrains Mono", ui-monospace, monospace;
  --code-bg:#1d1a14; --code-ink:#e9e1d1;
}
html.dark{
  --bg:#161310; --bg-soft:#1c1815; --surface:#211c17;
  --ink:#ece3d1; --ink-2:#c9bfa8; --muted:#96896f;
  --line:#2e2820; --line-2:#3c3528;
  --accent:#e5754a; --accent-ink:#1a120d; --accent-soft:rgba(229,117,74,.16);
  --shadow:0 22px 48px -20px rgba(0,0,0,.6);
  --code-bg:#100d0a; --code-ink:#d9d0bd;
}
/* ============ Base ============ */
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth;scroll-padding-top:96px}
body{
  font-family:var(--sans);font-size:16.5px;line-height:1.6;
  background:var(--bg);color:var(--ink);
  -webkit-font-smoothing:antialiased;
  transition:background .35s ease,color .35s ease;
}
[hidden]{display:none!important}
::selection{background:var(--accent);color:var(--accent-ink)}
a{color:inherit;text-decoration:none}
button{font:inherit;color:inherit;background:none;border:0;cursor:pointer}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px;border-radius:4px}
::-webkit-scrollbar{width:11px;height:11px}
::-webkit-scrollbar-thumb{background:var(--line-2);border-radius:99px;border:3px solid var(--bg)}
::-webkit-scrollbar-track{background:transparent}
.container{width:min(1160px,100% - 48px);margin-inline:auto}
.section{padding-block:clamp(52px,7vw,92px)}
.kicker{
  font-family:var(--mono);font-size:.72rem;font-weight:600;letter-spacing:.22em;
  text-transform:uppercase;color:var(--accent);
}
.head-rule{flex:1;height:1px;background:var(--line)}
/* reveal animation */
.reveal{opacity:0;transform:translateY(20px);transition:opacity .7s ease,transform .7s cubic-bezier(.2,.7,.2,1)}
.reveal.in{opacity:1;transform:none}
.grid.instant .reveal{opacity:1!important;transform:none!important;transition:none!important}
@media (prefers-reduced-motion:reduce){
  *,*::before,*::after{animation-duration:.001s!important;transition-duration:.001s!important}
  html{scroll-behavior:auto}
}
/* ============ Progress + header ============ */
.progress{position:fixed;top:0;left:0;height:3px;width:100%;background:var(--accent);
  transform:scaleX(0);transform-origin:left;z-index:80}
.site-header{position:sticky;top:0;z-index:60;border-bottom:1px solid var(--line);
  background:color-mix(in srgb,var(--bg) 82%,transparent);
  backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
  transition:box-shadow .3s,background .3s}
.site-header.scrolled{box-shadow:0 10px 30px -18px rgba(40,30,10,.35)}
.header-inner{display:flex;align-items:center;justify-content:space-between;height:66px;gap:16px}
.brand{display:flex;align-items:center;gap:10px;font-family:var(--serif);font-weight:700;font-size:1.35rem;letter-spacing:-.01em}
.brand .mark{width:20px;height:20px;color:var(--accent);transition:transform .5s cubic-bezier(.2,.8,.2,1)}
.brand:hover .mark{transform:rotate(90deg)}
.main-nav{display:flex;gap:6px}
.nav-link{padding:.45rem .85rem;border-radius:99px;font-size:.92rem;font-weight:500;color:var(--ink-2);transition:color .2s,background .2s}
.nav-link:hover{color:var(--ink);background:var(--accent-soft)}
.header-actions{display:flex;align-items:center;gap:4px}
.icon-btn{position:relative;display:grid;place-items:center;width:40px;height:40px;border-radius:12px;color:var(--ink-2);transition:color .2s,background .2s,transform .2s}
.icon-btn:hover{color:var(--ink);background:var(--accent-soft)}
.icon-btn:active{transform:scale(.92)}
.icon-btn svg{width:19px;height:19px}
.badge{position:absolute;top:2px;right:2px;min-width:17px;height:17px;padding:0 4px;border-radius:99px;
  background:var(--accent);color:var(--accent-ink);font-size:.62rem;font-weight:700;line-height:17px;text-align:center}
.badge.pulse{animation:pulse .4s ease}
@keyframes pulse{50%{transform:scale(1.45)}}
/* theme icons */
html:not(.dark) .icon-moon{display:none}
html.dark .icon-sun{display:none}
.menu-btn{display:none}
html:not(.dark) .icon-x{display:none}
html.dark .icon-x{display:none}
.site-header.nav-open .icon-menu{display:none}
.site-header.nav-open .icon-x{display:block}
/* mobile nav */
.mobile-nav{overflow:hidden;max-height:0;transition:max-height .4s cubic-bezier(.2,.7,.2,1);
  border-bottom:1px solid transparent;background:var(--bg)}
.site-header.nav-open + .mobile-nav{max-height:320px;border-bottom-color:var(--line)}
.mobile-nav a,.mobile-nav button{display:flex;width:100%;padding:14px 24px;font-family:var(--serif);font-size:1.15rem;border-top:1px solid var(--line);text-align:left}
/* ============ Hero ============ */
.hero{position:relative;overflow:hidden;padding:clamp(64px,9vw,116px) 0 clamp(40px,5vw,64px)}
.hero-mark{position:absolute;right:-6%;top:-8%;width:clamp(240px,32vw,440px);color:var(--accent);
  opacity:.1;animation:spin 70s linear infinite;pointer-events:none}
html.dark .hero-mark{opacity:.13}
@keyframes spin{to{transform:rotate(360deg)}}
.hero-inner{position:relative;z-index:1;max-width:820px}
.hero .kicker{display:inline-flex;align-items:center;gap:10px}
.hero h1{font-family:var(--serif);font-weight:600;font-size:clamp(2.5rem,6vw,4.4rem);
  line-height:1.04;letter-spacing:-.025em;margin:.45em 0 .4em}
.hero h1 em{font-style:italic;color:var(--accent)}
.hero-sub{max-width:56ch;font-size:1.08rem;color:var(--ink-2)}
.hero-cta{display:flex;flex-wrap:wrap;gap:14px;margin-top:30px}
.hero-stats{margin-top:44px;font-family:var(--mono);font-size:.75rem;letter-spacing:.06em;color:var(--muted)}
.hero-stats b{color:var(--ink);font-weight:600}
/* buttons */
.btn{display:inline-flex;align-items:center;gap:9px;padding:.72rem 1.35rem;border-radius:999px;
  font-weight:600;font-size:.95rem;transition:transform .25s,box-shadow .25s,background .25s,color .25s,border-color .25s}
.btn-primary{background:var(--ink);color:var(--bg)}
.btn-primary:hover{background:var(--accent);color:var(--accent-ink);transform:translateY(-2px);box-shadow:var(--shadow)}
.btn-ghost{border:1.5px solid var(--line-2);color:var(--ink)}
.btn-ghost:hover{border-color:var(--ink);transform:translateY(-2px)}
/* ============ Featured ============ */
.featured{display:grid;grid-template-columns:1.05fr 1fr;margin-top:26px;border-radius:24px;overflow:hidden;
  border:1px solid var(--line);background:var(--surface);cursor:pointer;
  transition:transform .35s cubic-bezier(.2,.7,.2,1),box-shadow .35s,border-color .35s}
.featured:hover{transform:translateY(-5px);box-shadow:var(--shadow);border-color:var(--line-2)}
.featured-cover{min-height:340px}
.featured-body{display:flex;flex-direction:column;justify-content:center;gap:16px;padding:clamp(26px,4vw,52px)}
.featured-title{font-family:var(--serif);font-weight:600;font-size:clamp(1.65rem,3vw,2.45rem);line-height:1.12;letter-spacing:-.02em}
.featured-excerpt{color:var(--ink-2);display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden}
.featured-meta{display:flex;align-items:center;gap:10px;font-size:.85rem;color:var(--muted)}
.featured-read{font-family:var(--serif);font-style:italic;color:var(--accent);font-size:1.05rem;margin-top:4px;transition:transform .3s}
.featured:hover .featured-read{transform:translateX(6px)}
/* ============ Section head / toolbar ============ */
.section-head{display:flex;align-items:baseline;gap:18px;flex-wrap:wrap;margin-bottom:8px}
.section-head h2{font-family:var(--serif);font-weight:600;font-size:clamp(1.7rem,3.4vw,2.3rem);letter-spacing:-.02em}
.count{font-family:var(--mono);font-size:.74rem;color:var(--muted);letter-spacing:.04em;margin-left:auto}
.divider{display:flex;align-items:center;gap:16px;margin:clamp(40px,5vw,60px) 0 22px}
.toolbar{display:flex;align-items:center;gap:16px;flex-wrap:wrap;margin-bottom:30px}
.chips{display:flex;gap:8px;flex:1;overflow-x:auto;padding-bottom:4px;scrollbar-width:none}
.chips::-webkit-scrollbar{display:none}
.chip{flex-shrink:0;display:inline-flex;align-items:center;gap:7px;padding:.5rem 1rem;border-radius:999px;
  border:1px solid var(--line);font-size:.86rem;font-weight:500;color:var(--ink-2);background:transparent;
  transition:border-color .2s,background .2s,color .2s,transform .2s}
.chip:hover{border-color:var(--ink);color:var(--ink);transform:translateY(-1px)}
.chip.active{background:var(--ink);border-color:var(--ink);color:var(--bg)}
.chip-n{font-family:var(--mono);font-size:.66rem;color:inherit;opacity:.55}
.tools{display:flex;gap:10px;flex-wrap:wrap}
.search-box{position:relative;display:flex;align-items:center}
.search-box svg{position:absolute;left:13px;width:16px;height:16px;color:var(--muted);pointer-events:none}
.search-box input{width:clamp(210px,26vw,320px);padding:.6rem 1rem .6rem 38px;border-radius:999px;
  border:1px solid var(--line);background:var(--surface);color:var(--ink);font:inherit;font-size:.92rem;
  transition:border-color .2s,box-shadow .2s}
.search-box input::placeholder{color:var(--muted)}
.search-box input:focus{outline:none;border-color:var(--accent);box-shadow:0 0 0 3px var(--accent-soft)}
.select{position:relative}
.select::after{content:"";position:absolute;right:15px;top:50%;width:7px;height:7px;
  border-right:1.6px solid var(--muted);border-bottom:1.6px solid var(--muted);
  transform:translateY(-70%) rotate(45deg);pointer-events:none}
.select select{appearance:none;-webkit-appearance:none;padding:.6rem 2.3rem .6rem 1.05rem;border-radius:999px;
  border:1px solid var(--line);background:var(--surface);color:var(--ink);font:inherit;font-size:.92rem;cursor:pointer}
.select select:focus{outline:none;border-color:var(--accent);box-shadow:0 0 0 3px var(--accent-soft)}
/* ============ Grid + cards ============ */
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:26px}
.post-card{display:flex;flex-direction:column;border-radius:20px;overflow:hidden;border:1px solid var(--line);
  background:var(--surface);cursor:pointer;
  transition:transform .35s cubic-bezier(.2,.7,.2,1),box-shadow .35s,border-color .35s}
.post-card:hover{transform:translateY(-5px);box-shadow:var(--shadow);border-color:var(--line-2)}
.cover{aspect-ratio:16/10;overflow:hidden;background:var(--bg-soft)}
.cover svg{width:100%;height:100%;display:block;transform:scale(1.01);transition:transform .7s cubic-bezier(.2,.8,.2,1)}
.post-card:hover .cover svg{transform:scale(1.07)}
.card-body{display:flex;flex-direction:column;flex:1;gap:10px;padding:20px 22px 24px}
.card-top{display:flex;align-items:center;justify-content:space-between}
.card-cat{font-family:var(--mono);font-size:.68rem;font-weight:600;letter-spacing:.16em;text-transform:uppercase;color:var(--accent)}
.bookmark{width:34px;height:34px;border-radius:10px;display:grid;place-items:center;color:var(--muted);transition:color .2s,background .2s,transform .15s}
.bookmark:hover{color:var(--accent);background:var(--accent-soft)}
.bookmark:active{transform:scale(.85)}
.bookmark svg{width:17px;height:17px}
.bookmark svg path{fill:transparent;transition:fill .2s}
.bookmark.saved{color:var(--accent)}
.bookmark.saved svg path{fill:currentColor}
.bookmark.saved svg{animation:pop .35s ease}
@keyframes pop{0%{transform:scale(.5)}60%{transform:scale(1.3)}100%{transform:scale(1)}}
.card-title{font-family:var(--serif);font-weight:600;font-size:1.32rem;line-height:1.22;letter-spacing:-.015em;
  display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical;overflow:hidden;transition:color .25s}
.post-card:hover .card-title{color:var(--accent)}
.card-excerpt{font-size:.93rem;color:var(--ink-2);display:-webkit-box;-webkit-line-clamp:3;-webkit-box-orient:vertical;overflow:hidden}
.card-meta{display:flex;align-items:center;gap:8px;margin-top:auto;padding-top:10px;font-size:.78rem;color:var(--muted)}
.card-meta .dot{opacity:.5}
.avatar{display:inline-grid;place-items:center;width:24px;height:24px;border-radius:50%;
  color:#fff;font-size:.58rem;font-weight:700;letter-spacing:.03em;flex-shrink:0}
.avatar-lg{width:46px;height:46px;font-size:.9rem}
.avatar-xl{width:64px;height:64px;font-size:1.2rem}
/* empty state */
.empty{text-align:center;padding:70px 20px;border:1.5px dashed var(--line-2);border-radius:22px}
.empty-mark{font-size:2.6rem;color:var(--accent);opacity:.5;font-family:var(--serif)}
.empty h3{font-family:var(--serif);font-size:1.5rem;margin:.5rem 0 .3rem}
.empty p{color:var(--muted);margin-bottom:1.4rem}
/* ============ Newsletter ============ */
.nl-card{max-width:760px;margin-inline:auto;text-align:center;background:var(--surface);
  border:1px solid var(--line);border-radius:26px;padding:clamp(34px,6vw,64px)}
.nl-card h2{font-family:var(--serif);font-weight:600;font-size:clamp(1.9rem,4vw,2.7rem);letter-spacing:-.02em;margin:.4rem 0 .7rem}
.nl-card h2 em{font-style:italic;color:var(--accent)}
.nl-card>p{color:var(--ink-2);max-width:52ch;margin-inline:auto}
.nl-row{display:flex;gap:10px;margin-top:28px;flex-wrap:wrap;justify-content:center}
.nl-row input{flex:1;min-width:230px;max-width:360px;padding:.85rem 1.2rem;border-radius:999px;
  border:1px solid var(--line);background:var(--bg);color:var(--ink);font:inherit}
.nl-row input:focus{outline:none;border-color:var(--accent);box-shadow:0 0 0 3px var(--accent-soft)}
.nl-row input.shake{animation:shake .45s ease}
@keyframes shake{20%,60%{transform:translateX(-6px)}40%,80%{transform:translateX(6px)}}
.nl-error{color:#c0392b;font-size:.85rem;margin-top:10px}
html.dark .nl-error{color:#ff9d80}
.nl-note{font-family:var(--mono);font-size:.7rem;letter-spacing:.04em;color:var(--muted);margin-top:16px}
.nl-success .nl-check{width:52px;height:52px;margin:0 auto 16px;display:grid;place-items:center;border-radius:50%;
  background:var(--accent);color:var(--accent-ink);font-size:1.4rem;animation:pop .5s ease}
/* ============ About ============ */
.about-grid{display:grid;grid-template-columns:1.15fr .85fr;gap:clamp(32px,5vw,60px);margin-top:26px}
.about-copy p{color:var(--ink-2);margin-bottom:1.1em;font-size:1.02rem}
.about-copy p:first-of-type{font-size:1.12rem;color:var(--ink)}
.masthead h3,.foot-h{font-family:var(--mono);font-size:.72rem;font-weight:600;letter-spacing:.2em;text-transform:uppercase;color:var(--muted);margin-bottom:14px}
.author-row{display:flex;align-items:center;gap:13px;width:100%;padding:13px 14px;border-radius:16px;
  border:1px solid var(--line);background:var(--surface);text-align:left;margin-bottom:10px;
  transition:border-color .2s,transform .2s,box-shadow .2s}
.author-row:hover{border-color:var(--line-2);transform:translateX(4px)}
.ar-name{font-family:var(--serif);font-weight:600;font-size:1.02rem}
.ar-role{font-size:.8rem;color:var(--muted)}
.ar-n{margin-left:auto;font-family:var(--mono);font-size:.68rem;color:var(--accent)}
.margins{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-top:clamp(36px,5vw,56px)}
.margin-item{padding:16px 18px;border-radius:16px;background:var(--bg-soft);border:1px solid var(--line)}
.mi-k{display:block;font-family:var(--mono);font-size:.64rem;letter-spacing:.18em;text-transform:uppercase;color:var(--accent);margin-bottom:7px}
.mi-v{font-family:var(--serif);font-style:italic;font-size:.95rem;line-height:1.4;color:var(--ink-2)}
/* ============ Article ============ */
.article{padding-top:clamp(28px,4vw,48px)}
.back-link{display:inline-flex;align-items:center;gap:9px;font-size:.9rem;font-weight:600;color:var(--muted);
  padding:.5rem .9rem .5rem .5rem;border-radius:99px;transition:color .2s,background .2s,transform .2s}
.back-link:hover{color:var(--ink);background:var(--accent-soft);transform:translateX(-3px)}
.back-link svg{width:17px;height:17px}
.article-head{max-width:780px;margin-top:clamp(22px,4vw,44px)}
.article-head .card-cat{font-size:.72rem}
.article-head h1{font-family:var(--serif);font-weight:600;font-size:clamp(2.1rem,5vw,3.4rem);
  line-height:1.06;letter-spacing:-.025em;margin:.35em 0 .4em}
.lede{font-family:var(--serif);font-style:italic;font-size:clamp(1.1rem,2.2vw,1.35rem);line-height:1.5;color:var(--ink-2)}
.article-meta{display:flex;align-items:center;gap:14px;margin-top:28px;flex-wrap:wrap}
.a-name{font-weight:600;font-size:.95rem}
.a-sub{font-size:.82rem;color:var(--muted)}
.article-meta .spacer{flex:1}
.article-cover{margin-top:clamp(28px,4vw,44px);border-radius:24px;overflow:hidden;aspect-ratio:21/9;
  min-height:240px;border:1px solid var(--line)}
.article-body{max-width:680px;margin:clamp(36px,5vw,56px) auto 0}
.article-body p{font-size:1.06rem;line-height:1.85;margin:1.35em 0;color:var(--ink)}
.article-body>p:first-of-type::first-letter{
  font-family:var(--serif);font-weight:600;font-size:3.5em;line-height:.85;float:left;
  padding:.06em .12em 0 0;color:var(--accent)}
.article-body h2{font-family:var(--serif);font-weight:600;font-size:1.65rem;letter-spacing:-.015em;
  margin:2.1em 0 .6em;line-height:1.25}
.article-body h2::before{content:"✳";font-size:.72em;color:var(--accent);margin-right:.55em}
.article-body blockquote{margin:2em 0;padding-left:1.4em;border-left:3px solid var(--accent)}
.article-body blockquote p{font-family:var(--serif);font-style:italic;font-size:1.38rem;line-height:1.5;margin:0;color:var(--ink)}
.article-body cite{display:block;margin-top:.7em;font-family:var(--mono);font-style:normal;font-size:.72rem;letter-spacing:.1em;color:var(--muted)}
.article-body ul{list-style:none;margin:1.4em 0}
.article-body li{position:relative;padding-left:1.7em;margin:.65em 0;font-size:1.02rem;line-height:1.7}
.article-body li::before{content:"—";position:absolute;left:0;color:var(--accent);font-weight:600}
.article-body pre{background:var(--code-bg);color:var(--code-ink);border-radius:16px;
  padding:1.3rem 1.5rem;overflow-x:auto;margin:1.6em 0;border:1px solid var(--line)}
.article-body code{font-family:var(--mono);font-size:.84rem;line-height:1.75}
.article-foot{max-width:680px;margin:clamp(44px,6vw,72px) auto 0}
.tags{display:flex;flex-wrap:wrap;gap:9px}
.tag{font-family:var(--mono);font-size:.74rem;padding:.4rem .85rem;border-radius:99px;
  border:1px solid var(--line);color:var(--ink-2);transition:border-color .2s,color .2s,background .2s}
.tag:hover{border-color:var(--accent);color:var(--accent);background:var(--accent-soft)}
.rule{height:1px;background:var(--line);margin:clamp(34px,5vw,48px) 0}
.author-card{display:flex;gap:18px;align-items:flex-start;padding:24px;border-radius:20px;
  background:var(--surface);border:1px solid var(--line)}
.author-name{font-family:var(--serif);font-weight:600;font-size:1.2rem}
.author-role{font-family:var(--mono);font-size:.68rem;letter-spacing:.14em;text-transform:uppercase;color:var(--accent);margin:2px 0 8px}
.author-bio{font-size:.92rem;color:var(--ink-2);margin-bottom:10px}
.link-btn{font-weight:600;font-size:.88rem;color:var(--accent);padding:0}
.link-btn:hover{text-decoration:underline;text-underline-offset:3px}
.mini-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.mini-card{display:flex;flex-direction:column;gap:12px;cursor:pointer;padding:14px;border-radius:18px;
  border:1px solid var(--line);background:var(--surface);transition:transform .3s,box-shadow .3s,border-color .3s}
.mini-card:hover{transform:translateY(-4px);box-shadow:var(--shadow);border-color:var(--line-2)}
.mini-cover{aspect-ratio:16/10;border-radius:10px;overflow:hidden}
.mini-cover svg{width:100%;height:100%;display:block}
.mini-card h4{font-family:var(--serif);font-weight:600;font-size:1.02rem;line-height:1.3}
.mini-cat{font-family:var(--mono);font-size:.62rem;letter-spacing:.14em;text-transform:uppercase;color:var(--accent)}
.mini-meta{font-size:.74rem;color:var(--muted)}
.post-nav{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:clamp(34px,5vw,52px)}
.post-nav-link{display:flex;flex-direction:column;gap:6px;padding:20px 22px;border-radius:18px;
  border:1px solid var(--line);background:var(--surface);transition:border-color .25s,transform .25s}
.post-nav-link:hover{border-color:var(--accent);transform:translateY(-3px)}
.post-nav-link.next{text-align:right;align-items:flex-end}
.pn-label{font-family:var(--mono);font-size:.66rem;letter-spacing:.16em;text-transform:uppercase;color:var(--muted)}
.pn-title{font-family:var(--serif);font-weight:600;font-size:1.08rem;line-height:1.3}
/* ============ Footer ============ */
footer{border-top:1px solid var(--line);padding:clamp(44px,6vw,64px) 0 30px;margin-top:clamp(30px,5vw,60px)}
.foot-grid{display:grid;grid-template-columns:1.4fr 1fr 1fr;gap:clamp(28px,5vw,56px)}
.foot-blurb{color:var(--muted);font-size:.92rem;max-width:34ch;margin-top:12px}
.foot-links{display:flex;flex-direction:column;gap:9px}
.foot-links button,.foot-links a{font-size:.92rem;color:var(--ink-2);text-align:left;transition:color .2s;width:fit-content}
.foot-links button:hover,.foot-links a:hover{color:var(--accent)}
.foot-bottom{display:flex;align-items:center;gap:16px;flex-wrap:wrap;margin-top:clamp(36px,5vw,54px);
  padding-top:22px;border-top:1px solid var(--line);font-family:var(--mono);font-size:.7rem;letter-spacing:.05em;color:var(--muted)}
.foot-bottom .spacer{flex:1}
/* ============ Toast / to-top ============ */
.toast{position:fixed;left:50%;bottom:26px;transform:translate(-50%,20px);z-index:90;
  display:flex;align-items:center;gap:10px;padding:.85rem 1.3rem;border-radius:14px;
  background:var(--ink);color:var(--bg);font-size:.9rem;font-weight:500;box-shadow:var(--shadow);
  opacity:0;pointer-events:none;transition:opacity .35s,transform .35s cubic-bezier(.2,.8,.2,1)}
.toast.show{opacity:1;transform:translate(-50%,0)}
.toast-ic{color:var(--accent);font-weight:700}
.to-top{position:fixed;right:22px;bottom:22px;z-index:70;width:46px;height:46px;border-radius:50%;
  display:grid;place-items:center;background:var(--ink);color:var(--bg);box-shadow:var(--shadow);
  opacity:0;transform:translateY(14px);pointer-events:none;transition:opacity .3s,transform .3s}
.to-top.show{opacity:1;transform:none;pointer-events:auto}
.to-top:hover{background:var(--accent);color:var(--accent-ink)}
.to-top svg{width:18px;height:18px}
/* ============ Responsive ============ */
@media (max-width:1020px){
  .grid{grid-template-columns:repeat(2,1fr)}
  .mini-grid{grid-template-columns:repeat(2,1fr)}
  .margins{grid-template-columns:repeat(2,1fr)}
}
@media (max-width:880px){
  .main-nav{display:none}
  .menu-btn{display:grid}
  .featured{grid-template-columns:1fr}
  .featured-cover{min-height:0;aspect-ratio:16/9}
  .about-grid{grid-template-columns:1fr}
  .foot-grid{grid-template-columns:1fr 1fr}
}
@media (max-width:640px){
  .search-btn{display:none}
  .grid{grid-template-columns:1fr}
  .post-nav{grid-template-columns:1fr}
  .post-nav-link.next{align-items:flex-start;text-align:left}
  .mini-grid{grid-template-columns:1fr}
  .foot-grid{grid-template-columns:1fr}
  .article-cover{aspect-ratio:16/10}
  .tools{width:100%}
  .search-box{flex:1}
  .search-box input{width:100%}
}
</style>
</head>
<body>

<div class="progress" id="progress"></div>

<!-- ======= Header ======= -->
<header class="site-header" id="siteHeader">
  <div class="header-inner container">
    <a class="brand" href="#" id="brandLink" aria-label="Marginalia — home">
      <svg class="mark" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"><line x1="12" y1="3" x2="12" y2="21"/><line x1="4.2" y1="7.5" x2="19.8" y2="16.5"/><line x1="19.8" y1="7.5" x2="4.2" y2="16.5"/></svg>
      Marginalia
    </a>
    <nav class="main-nav" aria-label="Main">
      <a class="nav-link" href="#latest">Essays</a>
      <a class="nav-link" href="#about">About</a>
      <a class="nav-link" href="#newsletter">Newsletter</a>
    </nav>
    <div class="header-actions">
      <button class="icon-btn search-btn" id="searchBtn" aria-label="Search essays">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
      </button>
      <button class="icon-btn" id="savedBtn" aria-label="Bookmarked essays" aria-pressed="false">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>
        <span class="badge" id="savedBadge" hidden>0</span>
      </button>
      <button class="icon-btn" id="themeToggle" aria-label="Toggle dark mode" aria-pressed="false">
        <svg class="icon-sun" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="12" cy="12" r="4"/><line x1="12" y1="2" x2="12" y2="4"/><line x1="12" y1="20" x2="12" y2="22"/><line x1="4.9" y1="4.9" x2="6.3" y2="6.3"/><line x1="17.7" y1="17.7" x2="19.1" y2="19.1"/><line x1="2" y1="12" x2="4" y2="12"/><line x1="20" y1="12" x2="22" y2="12"/><line x1="4.9" y1="19.1" x2="6.3" y2="17.7"/><line x1="17.7" y1="6.3" x2="19.1" y2="4.9"/></svg>
        <svg class="icon-moon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/></svg>
      </button>
      <button class="icon-btn menu-btn" id="menuBtn" aria-label="Menu">
        <svg class="icon-menu" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="4" y1="7" x2="20" y2="7"/><line x1="4" y1="12" x2="20" y2="12"/><line x1="4" y1="17" x2="20" y2="17"/></svg>
        <svg class="icon-x" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><line x1="6" y1="6" x2="18" y2="18"/><line x1="18" y1="6" x2="6" y2="18"/></svg>
      </button>
    </div>
  </div>
</header>
<div class="mobile-nav" id="mobileNav">
  <a class="nav-link" href="#latest">Essays</a>
  <a class="nav-link" href="#about">About</a>
  <a class="nav-link" href="#newsletter">Newsletter</a>
  <button data-action="saved">♥ Bookmarked</button>
</div>

<main>
  <!-- ======= Home ======= -->
  <div id="homeView">
    <section class="hero">
      <svg class="hero-mark" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><line x1="12" y1="2" x2="12" y2="22"/><line x1="3.3" y1="7" x2="20.7" y2="17"/><line x1="20.7" y1="7" x2="3.3" y2="17"/><line x1="3.3" y1="17" x2="20.7" y2="7" opacity=".4"/></svg>
      <div class="container hero-inner">
        <span class="kicker reveal" style="--d:0">✳ &nbsp;A journal of making things</span>
        <h1 class="reveal" style="--d:1">Notes on <em>design</em>, code &amp;<br>the craft of building things.</h1>
        <p class="hero-sub reveal" style="--d:2">Marginalia is a small magazine about the work behind the work — essays on interface design, front-end craft, focus, and reading closely. New pieces most Sundays.</p>
        <div class="hero-cta reveal" style="--d:3">
          <a class="btn btn-primary" href="#latest">Start reading
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
          </a>
          <a class="btn btn-ghost" href="#about">About the journal</a>
        </div>
        <p class="hero-stats reveal" style="--d:4" id="heroStats"></p>
      </div>
    </section>

    <section class="section" id="latest" style="padding-top:clamp(20px,3vw,40px)">
      <div class="container">
        <div id="featuredMount"></div>

        <div class="divider reveal">
          <span class="kicker">The archive</span>
          <span class="head-rule"></span>
        </div>
        <div class="section-head reveal">
          <h2>Latest writing</h2>
          <span class="count" id="gridCount"></span>
        </div>

        <div class="toolbar reveal">
          <div class="chips" id="chips" role="group" aria-label="Filter by topic"></div>
          <div class="tools">
            <label class="search-box">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>
              <input id="searchInput" type="search" placeholder="Search essays… (press /)" aria-label="Search essays">
            </label>
            <div class="select">
              <select id="sortSelect" aria-label="Sort essays">
                <option value="new">Newest first</option>
                <option value="old">Oldest first</option>
                <option value="long">Longest read</option>
                <option value="az">Title A–Z</option>
              </select>
            </div>
          </div>
        </div>

        <div class="grid" id="grid"></div>

        <div class="empty" id="emptyState" hidden>
          <div class="empty-mark">✳</div>
          <h3>Nothing in the margins</h3>
          <p id="emptyMsg">No essays match your filters.</p>
          <button class="btn btn-ghost" data-action="clear">Clear filters</button>
        </div>
      </div>
    </section>

    <section class="section" id="newsletter" style="padding-top:0">
      <div class="container">
        <div class="nl-card reveal">
          <span class="kicker">The newsletter</span>
          <h2>The Sunday <em>Margin.</em></h2>
          <p>One email, most Sundays: the week's essay, three good links, and a margin note worth stealing. Written by hand, sent with care.</p>
          <div id="nlWrap">
            <form id="nlForm" novalidate>
              <div class="nl-row">
                <input type="email" id="nlEmail" placeholder="you@example.com" aria-label="Email address" autocomplete="email">
                <button class="btn btn-primary" type="submit">Subscribe</button>
              </div>
              <p class="nl-error" id="nlError" hidden>Please enter a valid email address.</p>
            </form>
          </div>
          <p class="nl-note">Join 1,200+ readers · Free forever · Unsubscribe anytime</p>
        </div>
      </div>
    </section>

    <section class="section" id="about" style="padding-top:0">
      <div class="container">
        <div class="section-head reveal">
          <h2>A journal, not a feed.</h2>
        </div>
        <div class="about-grid">
          <div class="about-copy reveal">
            <p>Marginalia is written by four friends who make software and like to explain it. There is no algorithm here, no engagement metrics, no infinite scroll — just an archive you can wander through in any order, at any speed.</p>
            <p>Every piece is edited twice, set in a serif worth reading, and illustrated by a small generative system that draws a new cover for each essay. If something here is useful to you, steal the idea — attribution optional, margin notes welcome.</p>
            <p>The name is the mission: we believe the notes in the margins are often better than the text they annotate.</p>
          </div>
          <div class="masthead reveal">
            <h3>The masthead</h3>
            <div id="masthead"></div>
          </div>
        </div>
        <div class="margins reveal">
          <div class="margin-item"><span class="mi-k">Reading</span><span class="mi-v">The Elements of Typographic Style, again</span></div>
          <div class="margin-item"><span class="mi-k">Building</span><span class="mi-v">A tiny static-site engine, for the fun of it</span></div>
          <div class="margin-item"><span class="mi-k">Listening</span><span class="mi-v">Nils Frahm — All Melody, on loop</span></div>
          <div class="margin-item"><span class="mi-k">Convinced</span><span class="mi-v">Every tool deserves a keyboard shortcut</span></div>
        </div>
      </div>
    </section>
  </div>

  <!-- ======= Article ======= -->
  <div id="articleView" hidden></div>
</main>

<!-- ======= Footer ======= -->
<footer>
  <div class="container">
    <div class="foot-grid">
      <div>
        <a class="brand" href="#" data-action="home">
          <svg class="mark" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6" stroke-linecap="round"><line x1="12" y1="3" x2="12" y2="21"/><line x1="4.2" y1="7.5" x2="19.8" y2="16.5"/><line x1="19.8" y1="7.5" x2="4.2" y2="16.5"/></svg>
          Marginalia
        </a>
        <p class="foot-blurb">Independent writing on design, code &amp; culture. Published from a kitchen table, set in Fraunces &amp; Inter.</p>
      </div>
      <div class="foot-links">
        <span class="kicker" style="margin-bottom:8px">Explore</span>
        <a href="#latest">Latest essays</a>
        <button data-action="topic" data-cat="Design">Design</button>
        <button data-action="topic" data-cat="Technology">Technology</button>
        <button data-action="topic" data-cat="Essays">Essays</button>
        <button data-action="topic" data-cat="Productivity">Productivity</button>
        <button data-action="saved">♥ Bookmarked</button>
      </div>
      <div class="foot-links">
        <span class="kicker" style="margin-bottom:8px">Elsewhere</span>
        <a href="#about">About the journal</a>
        <a href="#newsletter">The Sunday Margin</a>
        <button data-action="rss">RSS feed</button>
        <button data-action="colophon">Colophon</button>
      </div>
    </div>
    <div class="foot-bottom">
      <span>© <span id="year"></span> Marginalia</span>
      <span class="spacer"></span>
      <span>Made by hand · No frameworks · One file</span>
    </div>
  </div>
</footer>

<button class="to-top" id="toTop" aria-label="Back to top">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="19" x2="12" y2="5"/><polyline points="5 12 12 5 19 12"/></svg>
</button>

<div class="toast" id="toast" role="status" aria-live="polite">
  <span class="toast-ic" id="toastIc">✓</span><span id="toastMsg"></span>
</div>

<script>
/* ==================================================================
   Marginalia — a single-file blog. Data, generative covers, routing.
================================================================== */
const $ = s => document.querySelector(s);

/* ---------- Data ---------- */
const AUTHORS = {
  'Mara Ellison': { initials:'ME', color:'#bc4b22', role:'Design & workflow',
    bio:'Designs interfaces by day and reorganizes her desk because of them by night. Writes on restraint, focus, and work that lasts.' },
  'Jon Reyes': { initials:'JR', color:'#2f9d8c', role:'Engineering',
    bio:'Engineer who ships small tools and writes about the honest, unglamorous parts of building software.' },
  'Priya Nair': { initials:'PN', color:'#5f5fd0', role:'Type & CSS',
    bio:'Type nerd and CSS appreciator. Believes every layout is an argument, and every argument deserves a grid.' },
  'Sam Whitaker': { initials:'SW', color:'#9a6a1c', role:'Essays & culture',
    bio:'Writes the essays about reading, the open web, and keeping small independent things alive.' },
};

const PALETTES = [
  ['#c9563a','#f3c6a5','#41221a'],
  ['#2f9d8c','#bfe3cf','#153b34'],
  ['#5f5fd0','#c3c6f2','#1c1c40'],
  ['#dd9b2f','#f6dfae','#46300f'],
  ['#c94f78','#f4c2d3','#3c1626'],
  ['#4e8c52','#c2deb4','#1a3a20'],
  ['#3c6ca8','#b7d2ec','#132540'],
  ['#8f58b8','#ddc1ee','#2a1440'],
];

const POSTS = [
{ id:1, featured:true, title:'The Quiet Power of Boring Design', category:'Design', author:'Mara Ellison',
  date:'2025-07-14', tags:['design','restraint','product'], art:{p:0,m:'monolith'},
  excerpt:'The best interfaces rarely announce themselves. On restraint, predictability, and why the most ambitious decision in product design is often to do less.',
  content:[
    ['p','There is a particular pleasure in opening an app and knowing, before you touch the screen, exactly what will happen. The button is where it was last Tuesday. The form forgives the same typo it forgave in March. Nothing glitters, nothing begs — the software simply stands there, steady as furniture, waiting to be useful.'],
    ['p','We call this boring design, and it is anything but lazy. Boring design is the result of a thousand small refusals: no to the third animation, no to the clever icon nobody understands, no to the modal that interrupts. It is what remains when a team has measured every flourish against one question — does this help the person on the other side of the glass?'],
    ['h2','Predictability is a feature'],
    ['p','We list performance, security, and reliability as features, but predictability rarely makes the spec sheet. It should. Every moment a user spends re-learning an interface is a tax on their attention, and attention is the scarcest resource in software. A predictable interface is fast in the way that matters most: it is fast to think about.'],
    ['p','There is a reason the most-loved tools of the last decade — the note apps, the writing apps, the terminal — look almost nothing like the trend cycles that produced them. Their teams spent their novelty budget in the first week and saved the rest for substance.'],
    ['quote','Confusion is the cost of cleverness. Boring design is simply the decision to stop paying it.','from the notebook'],
    ['h2','What boring actually buys you'],
    ['list',['Fewer errors, because users can predict the machine before the machine confirms it','Faster onboarding, because nothing needs a guided tour to be understood','Deeper trust, because steadiness reads as honesty','Easier maintenance, because a restrained surface has fewer moving parts to break']],
    ['p','None of this means designing without taste or joy. The typography can still sing, the empty states can still have wit. Boring is not beige. Boring is confident — it knows the real work happens in the user\u2019s head, not on the screen, and it clears the room so that work can begin.'],
    ['p','The next time a roadmap fills up with engagement mechanics and delight budgets, try the quieter question first: what if we simply made it obvious? The answer is rarely exciting. It is almost always better.'],
  ]},
{ id:2, title:'What Shipping a Side Project in 30 Days Taught Me', category:'Technology', author:'Jon Reyes',
  date:'2025-06-28', tags:['shipping','side-projects','process'], art:{p:1,m:'stripes'},
  excerpt:'Thirty days, one deadline, and a stubborn rule: something must exist by the end. Notes from the far side of a month of building in public.',
  content:[
    ['p','For years my side projects shared one life cycle: a surge of weekend energy, a folder of half-written files, and a quiet burial next to the domain I forgot to renew. So in May I gave myself a single rule — thirty days, one project, and by the last day something has to exist that a stranger can use. Not perfect. Existing.'],
    ['p','The rule changed everything, and it changed it early. On day two I wanted to spend the whole evening choosing a name. The deadline said no. I picked the first name that survived thirty seconds of saying it out loud and moved on. Most early decisions, it turns out, deserve exactly that much ceremony.'],
    ['h2','Scope is a budget, not a wish'],
    ['p','I wrote a feature list on day one and ranked it by a brutal standard: would the product still work without it? Everything below the line went into a file called later.txt — which, three weeks in, had become the most honest document in the repository.'],
    ['list',['Cut: accounts, teams, settings, a mobile app, dark mode','Kept: one core action, keyboard shortcuts, and a way to get data out','Regretted nothing — except one Tuesday, when dark mode felt personal']],
    ['h2','Shipping is a debugging tool'],
    ['p','Every plan survives contact with users the way a sketch survives the printer — imperfectly, and usefully. Within a day of the soft launch, people used the tool for something I had not considered, ignored the feature I was proudest of, and asked — politely, repeatedly — for something I had classified as obvious. The roadmap rewrote itself in forty-eight hours.'],
    ['quote','You can theorize for months, or you can ship a rough thing on a Friday and learn more by Monday.'],
    ['p','The project is not impressive. It does one small thing, and it looks like it was designed over thirty evenings — which it was. But it exists, strangers use it, and the folder graveyard has one fewer resident. The lesson I keep telling friends is embarrassingly simple: the deadline is not a constraint on the work. The deadline is the work.'],
  ]},
{ id:3, title:'Typography Is How a Product Speaks', category:'Design', author:'Priya Nair',
  date:'2025-06-09', tags:['typography','craft'], art:{p:2,m:'arcs'},
  excerpt:'Before anyone reads your copy, they read your type. On voice, hierarchy, and the quiet arguments happening inside every well-set paragraph.',
  content:[
    ['p','Say a product\u2019s name to ten designers and ask what it sounds like. You will get answers — a bank might be a low murmur, a children\u2019s app a bright chatter, a terminal a flat, confident monotone. None of that sound comes from audio. It comes from type: the weight of the headlines, the width of the letters, the patience of the line length.'],
    ['p','Typography is the first voice a product has. Long before the microcopy charms or the onboarding guides, the type has already told the user whether this thing is serious, friendly, expensive, or cheap. It is a first impression made entirely of shapes.'],
    ['h2','Hierarchy is empathy'],
    ['p','A well-set page is a series of decisions about what the reader\u2019s eye should do next, and each of those decisions is a small act of care. The heading that is slightly too bold, the caption slightly too close, the paragraph that runs three lines too long — each of these spends a little of the reader\u2019s goodwill. Good hierarchy refunds it.'],
    ['quote','Nobody reads a wall of text. They read a path through it — and typography is the path.'],
    ['h2','The details that carry the argument'],
    ['list',['Line length around 60–75 characters keeps the eye from losing its place','Line height near 1.5 gives dense paragraphs room to breathe','One type family, used well, beats three families used hopefully','Real content, set early, exposes problems that dummy text hides forever']],
    ['p','The test I use before shipping any page is to squint at it. Structure should survive the squint: the hierarchy should still be legible as pure shapes, the rhythm visible, the resting points clear. If a page only makes sense at full focus, it does not yet make sense.'],
    ['p','Type is easy to treat as decoration and hard to treat as infrastructure, but it is infrastructure — the load-bearing surface every word travels across. Set it with that respect and the product starts to speak in a voice people recognize and, more rarely, trust.'],
  ]},
{ id:4, title:'In Defense of the Personal Website', category:'Essays', author:'Sam Whitaker',
  date:'2025-05-21', tags:['web','independence','writing'], art:{p:5,m:'waves'},
  excerpt:'Feeds rent the room; a website owns it. A short case for keeping a small, strange, self-owned corner of the internet.',
  content:[
    ['p','Somewhere in the last decade, having a personal website started to feel quaint — a business card for a convention that moved online and forgot to invite us. Everything we write now flows into rented rooms: timelines that reorder our sentences, profiles formatted by someone else\u2019s idea of who we are.'],
    ['p','A personal website is the opposite arrangement. It is a room you own, however small and however strange. The typeface is yours. The archives load in any order you like. Nothing above your writing is an ad for anything, and nothing below it is a recommendation engineered by a model of your restlessness.'],
    ['h2','Small, strange, and durable'],
    ['p','The best personal sites I know are not ambitious. They are a handful of pages: an index, some essays, a list of projects with honest status labels, a photo from a walk. Their ambition is durability — they assume they will still be here in ten years, serving a reader who arrived by accident and stayed for an hour.'],
    ['quote','A feed optimizes for the next minute. A website, if you let it, can optimize for the next decade.'],
    ['h2','What the web loses when we stop building rooms'],
    ['list',['Serendipity: we discover pages by wandering, not by scrolling a ranked list','Variety: every site used to look like its author; feeds all look like the feed','Memory: an archive you control does not vanish when a company pivots','Craft: HTML and CSS remain the most generous publishing tools ever shipped']],
    ['p','This site — the one you are reading — is my own argument with myself about all of this. It is small, occasionally broken, and entirely mine. If you have a half-finished domain in a drawer somewhere, consider this a nudge. The internet does not need another room you rent. It needs more rooms that someone, somewhere, actually owns.'],
  ]},
{ id:5, title:'Deep Work in an Age of Infinite Tabs', category:'Productivity', author:'Mara Ellison',
  date:'2025-05-04', tags:['focus','workflow','attention'], art:{p:6,m:'orbits'},
  excerpt:'Attention does not fail all at once; it leaks. A practical system for protecting the long, quiet stretches where real work happens.',
  content:[
    ['p','No one decides to lose an afternoon. It happens in increments — a tab opened just to check, a reply that deserved two sentences and got twenty minutes, a notification that arrived like weather. Focus rarely breaks loudly. It leaks.'],
    ['p','The systems that helped me were not apps. They were agreements — with the calendar, with the tools, and mostly with myself — about what a working morning is allowed to contain.'],
    ['h2','The agreements'],
    ['list',['One deep block per day, ninety to a hundred twenty minutes, placed on the calendar before anything else can claim it','The browser gets one window per task; a new task is a new window, not a ninth tab','Decisions under two minutes happen now; everything else goes to a single inbox, triaged once, at a set time','The phone is a device for other people\u2019s priorities, and it spends mornings in another room']],
    ['h2','Why the block beats the willpower'],
    ['p','Willpower asks you to want focus at the moment you want it least. A calendar block moves the decision upstream: the debate happened on Sunday evening, calmly, and the Tuesday version of you just follows the paper trail. The less a system relies on in-the-moment virtue, the better it survives a bad week.'],
    ['quote','Depth is not a mood you fall into. It is an appointment you keep.'],
    ['p','Progress is invisible by design — deep work produces little to show for itself hour by hour. The trick is to measure inputs instead: blocks kept, not outcomes achieved. Streaks of kept appointments have a way of turning, quietly, into finished things.'],
  ]},
{ id:6, title:'The Anatomy of a Good Error Message', category:'Technology', author:'Jon Reyes',
  date:'2025-04-17', tags:['ux','writing','errors'], art:{p:3,m:'grid'},
  excerpt:'Errors are the most honest screens in your product — and the most neglected. What to say, what to omit, and how to stop apologizing vaguely.',
  content:[
    ['p','There is a genre of error message that has never helped anyone: something went wrong. It is the software equivalent of a doctor shrugging. Yet these messages ship constantly, because errors are written last, tested never, and read — this is the strange part — at the moment of maximum user stress.'],
    ['p','A good error message does three things in order: says what happened, in the user\u2019s language; says, if possible, what to do about it; and takes responsibility where the system failed, without theatrical apology.'],
    ['h2','Three messages, three grades'],
    ['list',['Bad: \u201cError 500 — something went wrong.\u201d A shrug in a dialog box.','Better: \u201cWe couldn\u2019t save your changes. Check your connection and try again.\u201d A cause and a next step.','Best: \u201cWe couldn\u2019t save your changes — your connection dropped for a few seconds. Your work is saved locally; retry when you\u2019re back online.\u201d Cause, remedy, and reassurance, in that order.']],
    ['h2','Rules I now write on the whiteboard'],
    ['quote','An error message is a moment of user trust asking to be spent. Spend it on the truth.'],
    ['list',['Never blame the user — \u201cinvalid input\u201d is the system\u2019s failure to explain, not the human\u2019s failure to guess','Name the state, not the code; nobody acts on 0x8007','If the data is safe, say so immediately — nothing lowers panic like \u201cyour work is not lost\u201d','If the failure is ours, say that. Users forgive failures faster than they forgive evasions']],
    ['p','The deeper point is that error handling is design, not cleanup. The best products treat failure states as part of the conversation — drafted with the same care as the marketing page, because that is precisely where care is most visible.'],
  ]},
{ id:7, title:'On Reading Twice', category:'Essays', author:'Sam Whitaker',
  date:'2025-03-29', tags:['reading','books','marginalia'], art:{p:7,m:'arcs'},
  excerpt:'The first reading gets the plot; the second gets the book. Notes on rereading, marginalia, and why slow books deserve slow attention.',
  content:[
    ['p','I used to treat rereading as failure — too many books, too little time, and here I was among the same sentences twice. The correction arrived via a battered novel I had read at twenty-two, reopened at thirty-five. Whole chapters had gone dark in my memory. Entire arguments I could confidently summarize were, it turned out, arguments I had invented.'],
    ['p','A first reading is a hunt: we read for what happens, skimming the surface for plot and verdicts. A second reading is a walk. The destination is known, so the eyes finally have time for the scenery — the sentence rhythm, the plantings and payoffs, the small cruelties a first pass forgave.'],
    ['h2','The case for marginalia'],
    ['p','This magazine is named for the habit. Marginalia are a conversation with a book rather than a consumption of it — the pencil is proof of attention. The notes you write at thirty are also messages to the fifty-year-old you, and I have received a few of those notes now, and they are uniformly humbling.'],
    ['quote','The first reading asks what the book says. The second asks what I brought to it — and what I have since outgrown, or failed to outgrow.'],
    ['h2','A modest practice'],
    ['list',['Keep a reread shelf: one book a month, chosen from old notes rather than new reviews','Read with a pencil; disagree in the margin; date everything','Before rereading, write three sentences on what you remember. After, three on what you had forgotten. The gap is the lesson']],
    ['p','None of this is a prescription against new books. It is a defense of depth in a culture that measures reading by completion. Some books are tickets — ride once, see the sights. Others are instruments. You do not finish an instrument. You get better at it.'],
  ]},
{ id:8, title:'CSS Grid Changed How I Think About Layout', category:'Technology', author:'Priya Nair',
  date:'2025-03-11', tags:['css','layout','frontend'], art:{p:2,m:'grid'},
  excerpt:'Layout used to be a negotiation with hacks. Grid made it declarative — and quietly rewired how I approach design problems altogether.',
  content:[
    ['p','For most of my career, layout meant arranging a negotiation. Floats, clearfixes, magic numbers, a flexbox child forced to pretend it was a column — every page was a small treaty between what the design wanted and what the hacks allowed.'],
    ['p','Grid ended the negotiation. The shift sounds technical — two-dimensional layout — but the real change is philosophical. Grid lets you describe the shape of the page as a fact, and put things in places, rather than coaxing boxes into position through a chain of side effects.'],
    ['code','/* One rule for the whole site, with declared exits. */\n.page {\n  display: grid;\n  grid-template-columns:\n    [full-start] minmax(1.5rem, 1fr)\n    [content-start] minmax(auto, 68ch)\n    [content-end] minmax(1.5rem, 1fr)\n    [full-end];\n}\n.page > *     { grid-column: content; }\n.page > .bleed { grid-column: full;   }'],
    ['p','That snippet — a named-line system that gives every page the same content column, with escape hatches for full-bleed elements — replaced a folder of utilities in everything I build. The design stops being a pile of exceptions and becomes one rule with declared exits.'],
    ['h2','The rewiring'],
    ['list',['Design in systems, not screens: a grid is a contract that components can rely on','Name the lines; the names become the design language — content, bleed, rail','Overlap on purpose: grid areas make layered layouts honest instead of absolute','Let the layout breathe: minmax and auto-fit handle responsiveness as physics, not breakpoints']],
    ['quote','Flexbox asks: how do these items share a row? Grid asks: what is the shape of the page? The second question produces sturdier answers.'],
    ['p','None of this is nostalgia for its own sake — the old hacks taught useful suspicion. But there is a particular pleasure in opening a stylesheet years later and finding a layout that reads like a sentence. Grid made that possible, and raised the standard for what understandable CSS means.'],
  ]},
{ id:9, title:'The Two-Hour Rule for Creative Work', category:'Productivity', author:'Mara Ellison',
  date:'2025-02-18', tags:['creativity','habits','writing'], art:{p:4,m:'waves'},
  excerpt:'Most creative work does not need more time. It needs a protected two hours, used the same way, every day. A small argument for ritual over inspiration.',
  content:[
    ['p','Ask writers when they work and the answers converge suspiciously: early, briefly, and at the same time daily. Ask them how long and the number hovers around two hours — sometimes three, rarely more. This is strange until you have tried it: creative work is not limited by hours available, but by hours of unbroken attention available.'],
    ['p','The two-hour rule is simple to state and boring to keep. Same start time. Same place. One project, defined the night before, so the morning begins with a decision already made rather than a decision to make.'],
    ['h2','Why two hours is the honest number'],
    ['p','The first half hour is warm-up — rereading yesterday\u2019s ending, clearing the desk, complaining internally. The next hour is the engine. The last half hour is where the quality hides, because you are finally deep enough to see the thing you are actually making. Push much past two hours and you are mostly just tired at a desk, typing.'],
    ['quote','Inspiration is a rumor spread by people who already have a schedule.'],
    ['h2','Keeping the rule when life disagrees'],
    ['list',['Guard the start time, not the duration — a rough thirty-minute session beats a mythical perfect one','End mid-sentence, or mid-problem; tomorrow\u2019s momentum is bought today','Track sessions kept, not words produced; the streak is the metric that matters','Protect the morning as if it belongs to someone else — because in a sense, it does']],
    ['p','The rule\u2019s real gift is what it removes: the daily negotiation with yourself about whether today counts. When the two hours are simply where you go, the question dissolves, and the work — quietly, imperfectly, most days — gets done.'],
  ]},
{ id:10, title:'Color Systems That Survive Dark Mode', category:'Design', author:'Priya Nair',
  date:'2025-01-27', tags:['color','theming','css'], art:{p:3,m:'monolith'},
  excerpt:'Dark mode is not your palette with the lights off. A practical system for colors that hold up — from tokens to contrast math to the traps in between.',
  content:[
    ['p','The fastest way to break a dark theme is to ship it as an inversion. Flip every color and you get glowing whites, mud where your grays used to be, and brand blues that vibrate against pure black. Dark mode is not the negative of a photograph. It is a different photograph of the same product.'],
    ['p','The fix is to stop thinking in colors and start thinking in roles. Background, surface, ink, muted, line, accent — a token per role, values per theme. The design keeps its meaning while the palette changes clothes.'],
    ['code','/* Roles, not hex codes. The design survives the theme. */\n:root {\n  --ink:     #1c1913;\n  --surface: #fffdf8;\n}\nhtml.dark {\n  --ink:     #ece5d8;\n  --surface: #1c1917;\n}'],
    ['h2','Rules that survive contact with dark themes'],
    ['list',['Never pure white on pure black — off-white ink on near-black cuts halation and glare','Desaturate your darks: shadows become surfaces, and large areas want lower contrast than text does','Accent colors usually need to lighten, not brighten — check contrast, not saturation','Test elevation, not just hue: in dark themes, a higher surface is lighter, which reverses your instincts']],
    ['p','One trap deserves its own warning: semantic colors. A success green that reads on white can fail on charcoal; an error red that whispers on light can scream on dark. Give every semantic color both a light and a dark value, and test them against the surfaces they will actually sit on.'],
    ['quote','A color system is finished not when everything is defined, but when the dark theme needs no exceptions.'],
    ['p','The reward for all this discipline is subtle: a product that feels like the same product at two in the morning. That feeling — continuity, not contrast — is the actual deliverable of dark mode, and it comes from systems, not hex codes.'],
  ]},
];

/* ---------- Derived data ---------- */
const strip = b => Array.isArray(b[1]) ? b[1].join(' ') : (typeof b[1] === 'string' ? b[1] : '');
POSTS.forEach(p => {
  const text = p.content.map(strip).join(' ');
  p.words = text.trim().split(/\s+/).length;
  p.readTime = Math.max(2, Math.round(p.words / 210));
  p.plain = text.toLowerCase();
});
const TOTAL_MIN = POSTS.reduce((s,p)=>s+p.readTime,0);
const TOTAL_WORDS = POSTS.reduce((s,p)=>s+p.words,0);

/* ---------- State ---------- */
const state = { category:'All', savedOnly:false, query:'', sort:'new' };
let saved;
try { saved = new Set(JSON.parse(localStorage.getItem('marginalia.saved') || '[]')); }
catch(e){ saved = new Set(); }
let homeScroll = 0, openedFromHome = false, uidSeq = 0, toastTimer;

/* ---------- Helpers ---------- */
const fmtDate = d => new Date(d + 'T12:00:00')
  .toLocaleDateString('en-US', { month:'short', day:'numeric', year:'numeric' });
const esc = s => String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
const debounce = (fn, ms) => { let t; return (...a) => { clearTimeout(t); t = setTimeout(()=>fn(...a), ms); }; };

function h2rgb(h){ h = h.replace('#',''); if (h.length === 3) h = [...h].map(x=>x+x).join('');
  const n = parseInt(h,16); return [n>>16&255, n>>8&255, n&255]; }
function mix(h1, h2, t){ const A = h2rgb(h1), B = h2rgb(h2);
  return '#' + A.map((v,i)=>Math.round(v+(B[i]-v)*t).toString(16).padStart(2,'0')).join(''); }
function mulberry32(a){ return function(){ a|=0; a=a+0x6D2B79F5|0;
  let t=Math.imul(a^a>>>15,1|a); t=t+Math.imul(t^t>>>7,61|t)^t; return ((t^t>>>14)>>>0)/4294967296; }; }

const ICON = {
  heart:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>',
  arrL:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="19" y1="12" x2="5" y2="12"/><polyline points="12 19 5 12 12 5"/></svg>',
  share:'<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>',
};

/* ---------- Generative cover art ---------- */
const MOTIFS = {
  orbits:(a,b,c)=>`
    <circle cx="585" cy="235" r="212" fill="none" stroke="${c}" stroke-width="2"/>
    <circle cx="585" cy="235" r="150" fill="none" stroke="${c}" stroke-width="2"/>
    <circle cx="585" cy="235" r="90" fill="${b}"/><circle cx="585" cy="235" r="34" fill="${c}"/>
    <circle cx="398" cy="102" r="9" fill="${c}"/><circle cx="760" cy="380" r="7" fill="${b}"/>
    <line x1="0" y1="442" x2="800" y2="442" stroke="${c}" stroke-width="2"/>
    <line x1="64" y1="470" x2="298" y2="470" stroke="${b}" stroke-width="6"/>`,
  arcs:(a,b,c)=>`
    ${[176,138,102,68].map((r,i)=>`<path d="M ${400-r} 500 A ${r} ${r} 0 0 1 ${400+r} 500" fill="none" stroke="${i%2?c:b}" stroke-width="${11-i*2}" opacity="${(0.95-i*0.15).toFixed(2)}"/>`).join('')}
    <circle cx="400" cy="196" r="42" fill="${b}"/><circle cx="400" cy="196" r="42" fill="none" stroke="${c}" stroke-width="2"/>
    <line x1="0" y1="330" x2="800" y2="330" stroke="${c}" stroke-width="1.5" opacity="0.55"/>
    <circle cx="118" cy="120" r="8" fill="${c}"/>`,
  stripes:(a,b,c)=>`
    <g transform="rotate(-22 400 250)" stroke="${c}" stroke-width="3" opacity="0.4">${Array.from({length:26},(_,i)=>`<line x1="${-320+i*56}" y1="-260" x2="${-320+i*56}" y2="960"/>`).join('')}</g>
    <circle cx="172" cy="138" r="74" fill="${b}"/><circle cx="646" cy="386" r="24" fill="${c}"/>`,
  grid:(a,b,c)=>{
    let dots=''; for(let x=52;x<=756;x+=44)for(let y=52;y<=452;y+=44)dots+=`<circle cx="${x}" cy="${y}" r="2.2"/>`;
    return `<g fill="${c}" opacity="0.5">${dots}</g>
    <circle cx="400" cy="246" r="118" fill="none" stroke="${b}" stroke-width="26"/>
    <circle cx="400" cy="246" r="44" fill="${b}"/><circle cx="483" cy="163" r="10" fill="${c}"/>`;},
  monolith:(a,b,c)=>`
    <rect x="478" y="118" width="142" height="312" fill="${b}"/>
    <rect x="478" y="118" width="142" height="312" fill="none" stroke="${c}" stroke-width="2"/>
    <circle cx="238" cy="176" r="62" fill="${c}"/>
    <line x1="0" y1="430" x2="800" y2="430" stroke="${c}" stroke-width="2"/>
    <rect x="64" y="404" width="54" height="26" fill="${b}" opacity="0.85"/>
    <rect x="126" y="378" width="34" height="26" fill="${c}" opacity="0.8"/>`,
  waves:(a,b,c)=>`
    <path d="M -60 306 Q 140 246 340 306 T 740 306 T 1140 306" fill="none" stroke="${b}" stroke-width="9"/>
    <path d="M -60 372 Q 140 316 340 372 T 740 372 T 1140 372" fill="none" stroke="${b}" stroke-width="7" opacity="0.7"/>
    <path d="M -60 436 Q 140 388 340 436 T 740 436 T 1140 436" fill="none" stroke="${c}" stroke-width="5" opacity="0.6"/>
    <circle cx="608" cy="128" r="42" fill="${b}"/><circle cx="608" cy="128" r="42" fill="none" stroke="${c}" stroke-width="2"/>
    <circle cx="196" cy="110" r="8" fill="${c}"/>`,
};
function coverArt(p){
  const [a,b,c] = PALETTES[p.art.p];
  const id = 'u' + (uidSeq++);
  const shapes = MOTIFS[p.art.m](a,b,c);
  return `<svg viewBox="0 0 800 500" preserveAspectRatio="xMidYMid slice" role="img" aria-label="Cover illustration for: ${esc(p.title)}">
    <defs>
      <linearGradient id="bg${id}" x1="0" y1="0" x2="0.9" y2="1">
        <stop offset="0" stop-color="${mix(a,'#ffffff',0.14)}"/><stop offset="1" stop-color="${mix(a,'#000000',0.08)}"/>
      </linearGradient>
      <radialGradient id="gl${id}" cx="0.3" cy="0.15" r="0.9">
        <stop offset="0" stop-color="${b}" stop-opacity="0.5"/><stop offset="1" stop-color="${b}" stop-opacity="0"/>
      </radialGradient>
      <filter id="gr${id}"><feTurbulence type="fractalNoise" baseFrequency="0.8" numOctaves="2" stitchTiles="stitch"/><feColorMatrix type="matrix" values="0 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 0.07 0"/></filter>
    </defs>
    <rect width="800" height="500" fill="url(#bg${id})"/>
    <rect width="800" height="500" fill="url(#gl${id})"/>
    ${shapes}
    <rect width="800" height="500" filter="url(#gr${id})"/>
  </svg>`;
}

/* ---------- Rendering ---------- */
const avatar = (name, cls='') => { const a = AUTHORS[name];
  return `<span class="avatar ${cls}" style="background:${a.color}" title="${esc(name)}">${a.initials}</span>`; };
const heartBtn = p => { const on = saved.has(String(p.id));
  return `<button class="bookmark ${on?'saved':''}" data-action="bookmark" data-id="${p.id}"
    aria-label="Bookmark this essay" aria-pressed="${on}">${ICON.heart}</button>`; };
const metaRow = p => `<span>${esc(p.author)}</span><span class="dot">·</span>
  <time datetime="${p.date}">${fmtDate(p.date)}</time><span class="dot">·</span><span>${p.readTime} min read</span>`;

function featuredHTML(p){
  return `<article class="featured reveal" data-action="open" data-id="${p.id}" tabindex="0" aria-label="Read featured essay: ${esc(p.title)}">
    <div class="featured-cover cover" style="aspect-ratio:auto">${coverArt(p)}</div>
    <div class="featured-body">
      <div style="display:flex;align-items:center;justify-content:space-between">
        <span class="card-cat">Featured essay · ${p.category}</span>${heartBtn(p)}
      </div>
      <h3 class="featured-title">${p.title}</h3>
      <p class="featured-excerpt">${p.excerpt}</p>
      <div class="featured-meta">${avatar(p.author)}${metaRow(p)}</div>
      <span class="featured-read">Read the essay →</span>
    </div>
  </article>`;
}
function cardHTML(p){
  return `<article class="post-card reveal" data-action="open" data-id="${p.id}" tabindex="0" aria-label="Read: ${esc(p.title)}">
    <div class="cover">${coverArt(p)}</div>
    <div class="card-body">
      <div class="card-top"><span class="card-cat">${p.category}</span>${heartBtn(p)}</div>
      <h3 class="card-title">${p.title}</h3>
      <p class="card-excerpt">${p.excerpt}</p>
      <div class="card-meta">${avatar(p.author)}${metaRow(p)}</div>
    </div>
  </article>`;
}
function blockHTML(b){
  switch(b[0]){
    case 'p': return `<p>${b[1]}</p>`;
    case 'h2': return `<h2>${b[1]}</h2>`;
    case 'quote': return `<blockquote><p>${b[1]}</p>${b[2]?`<cite>— ${b[2]}</cite>`:''}</blockquote>`;
    case 'list': return `<ul>${b[1].map(i=>`<li>${i}</li>`).join('')}</ul>`;
    case 'code': return `<pre><code>${esc(b[1])}</code></pre>`;
  }
  return '';
}
function articleHTML(p){
  const asc = [...POSTS].sort((x,y)=>x.date.localeCompare(y.date));
  const i = asc.findIndex(x=>x.id===p.id);
  const older = asc[i-1], newer = asc[i+1];
  let related = POSTS.filter(x=>x.id!==p.id && x.category===p.category);
  if (related.length < 3) related = related.concat(POSTS.filter(x=>x.id!==p.id && x.category!==p.category));
  related = related.slice(0,3);
  return `<div class="article container">
    <button class="back-link" data-action="back">${ICON.arrL} All essays</button>
    <div class="article-head reveal in">
      <span class="card-cat">${p.category}</span>
      <h1>${p.title}</h1>
      <p class="lede">${p.excerpt}</p>
      <div class="article-meta">
        ${avatar(p.author,'avatar-lg')}
        <div><div class="a-name">${p.author}</div>
          <div class="a-sub"><time datetime="${p.date}">${fmtDate(p.date)}</time> · ${p.readTime} min read · ${p.words.toLocaleString()} words</div></div>
        <span class="spacer"></span>
        ${heartBtn(p)}
        <button class="icon-btn" data-action="share" aria-label="Share this essay">${ICON.share}</button>
      </div>
    </div>
    <div class="article-cover reveal in">${coverArt(p)}</div>
    <div class="article-body reveal">${p.content.map(blockHTML).join('')}</div>
    <div class="article-foot">
      <div class="tags reveal">${p.tags.map(t=>`<button class="tag" data-action="tag" data-tag="${t}">#${t}</button>`).join('')}</div>
      <div class="rule"></div>
      <div class="author-card reveal">
        ${avatar(p.author,'avatar-xl')}
        <div>
          <div class="author-name">${p.author}</div>
          <div class="author-role">${AUTHORS[p.author].role}</div>
          <p class="author-bio">${AUTHORS[p.author].bio}</p>
          <button class="link-btn" data-action="author" data-author="${esc(p.author)}">More by ${p.author.split(' ')[0]} →</button>
        </div>
      </div>
      <div class="rule"></div>
      <h3 class="foot-h">Keep reading</h3>
      <div class="mini-grid">
        ${related.map(r=>`<article class="mini-card reveal" data-action="open" data-id="${r.id}" tabindex="0" aria-label="Read: ${esc(r.title)}">
          <div class="mini-cover">${coverArt(r)}</div>
          <span class="mini-cat">${r.category}</span><h4>${r.title}</h4>
          <span class="mini-meta">${fmtDate(r.date)} · ${r.readTime} min</span>
        </article>`).join('')}
      </div>
      <nav class="post-nav" aria-label="Post navigation">
        ${older?`<a class="post-nav-link" data-action="open" data-id="${older.id}" tabindex="0"><span class="pn-label">← Older</span><span class="pn-title">${older.title}</span></a>`:'<span></span>'}
        ${newer?`<a class="post-nav-link next" data-action="open" data-id="${newer.id}" tabindex="0"><span class="pn-label">Newer →</span><span class="pn-title">${newer.title}</span></a>`:'<span></span>'}
      </nav>
    </div>
  </div>`;
}

function renderFeatured(){
  const f = POSTS.find(p=>p.featured) || POSTS[0];
  $('#featuredMount').innerHTML = featuredHTML(f);
}
function renderMasthead(){
  $('#masthead').innerHTML = Object.keys(AUTHORS).map(name=>{
    const n = POSTS.filter(p=>p.author===name).length;
    return `<button class="author-row" data-action="author" data-author="${esc(name)}" title="Read essays by ${esc(name)}">
      ${avatar(name,'avatar-lg')}
      <span><span class="ar-name">${name}</span><br><span class="ar-role">${AUTHORS[name].role}</span></span>
      <span class="ar-n">${n} essay${n>1?'s':''}</span>
    </button>`;
  }).join('');
}
function renderChips(){
  const cats = ['All', ...new Set(POSTS.map(p=>p.category))];
  let html = cats.map(c=>{
    const n = c==='All' ? POSTS.length : POSTS.filter(p=>p.category===c).length;
    const on = !state.savedOnly && state.category===c;
    return `<button class="chip ${on?'active':''}" data-chip="${c}">${c} <span class="chip-n">${n}</span></button>`;
  }).join('');
  if (saved.size > 0){
    html += `<button class="chip ${state.savedOnly?'active':''}" data-chip="__saved">♥ Saved <span class="chip-n">${saved.size}</span></button>`;
  }
  $('#chips').innerHTML = html;
}
function getFiltered(){
  let list = POSTS.filter(p =>
    (state.savedOnly ? saved.has(String(p.id)) : state.category==='All' || p.category===state.category));
  if (state.query){
    const ws = state.query.toLowerCase().split(/\s+/).filter(Boolean);
    list = list.filter(p => ws.every(w =>
      [p.title,p.excerpt,p.category,p.author,(p.tags||[]).join(' '),p.plain].join(' ').toLowerCase().includes(w)));
  }
  const s = state.sort;
  if (s==='new')  list.sort((a,b)=>b.date.localeCompare(a.date));
  if (s==='old')  list.sort((a,b)=>a.date.localeCompare(b.date));
  if (s==='long') list.sort((a,b)=>b.readTime-a.readTime);
  if (s==='az')   list.sort((a,b)=>a.title.localeCompare(b.title));
  return list;
}
function renderGrid(instant=false){
  const list = getFiltered();
  const grid = $('#grid');
  grid.classList.toggle('instant', instant);
  grid.innerHTML = list.map(p=>cardHTML(p)).join('');
  grid.hidden = list.length===0;
  $('#emptyState').hidden = list.length>0;
  const unfiltered = !state.query && !state.savedOnly && state.category==='All';
  $('#gridCount').textContent = unfiltered
    ? `${POSTS.length} essays · ${TOTAL_WORDS.toLocaleString()} words`
    : `Showing ${list.length} of ${POSTS.length}`;
  if (!unfiltered){
    $('#emptyMsg').textContent = state.savedOnly && saved.size===0
      ? 'No bookmarks yet — tap the ♡ on any essay to keep it here.'
      : state.query
        ? `Nothing matches \u201c${state.query}\u201d. Try a different word, or clear the filters.`
        : 'No essays match your filters.';
  }
  if (!instant) watchReveals(grid);
}

/* ---------- Views & routing ---------- */
const homeView = $('#homeView'), articleView = $('#articleView');
function showHome(opts={}){
  const wasReading = document.body.classList.contains('reading');
  document.body.classList.remove('reading');
  articleView.hidden = true; homeView.hidden = false;
  articleView.innerHTML = '';
  document.title = 'Marginalia — Notes on design, code & culture';
  $('#progress').style.transform = 'scaleX(0)';
  if (opts.restore != null) requestAnimationFrame(()=>window.scrollTo(0, opts.restore));
  return wasReading;
}
function showArticle(p){
  if (!document.body.classList.contains('reading')) homeScroll = window.scrollY;
  document.body.classList.add('reading');
  homeView.hidden = true; articleView.hidden = false;
  articleView.innerHTML = articleHTML(p);
  window.scrollTo(0,0);
  watchReveals(articleView);
  document.title = p.title + ' — Marginalia';
  updateProgress();
}
function scrollToAnchor(id){
  const el = document.getElementById(id);
  if (el) el.scrollIntoView({ behavior:'smooth', block:'start' });
}
function goAnchor(id){
  closeNav();
  if (document.body.classList.contains('reading')) { location.hash = id; }
  else if (location.hash === '#'+id) { scrollToAnchor(id); }
  else location.hash = id;
}
function route(){
  const h = location.hash;
  const m = h.match(/^#\/post\/(\d+)$/);
  if (m){
    const p = POSTS.find(x=>x.id===+m[1]);
    if (p){ showArticle(p); return; }
  }
  const anchor = /^#[a-z]/.test(h) ? h.slice(1) : null;
  if (document.body.classList.contains('reading')){
    showHome({ restore: anchor ? null : homeScroll });
    if (anchor) requestAnimationFrame(()=>scrollToAnchor(anchor));
  } else if (anchor){
    scrollToAnchor(anchor);
  }
}
window.addEventListener('hashchange', route);

/* ---------- Bookmarks ---------- */
function persistSaved(){ try{ localStorage.setItem('marginalia.saved', JSON.stringify([...saved])); }catch(e){} }
function updateBadge(pulse){
  const b = $('#savedBadge');
  b.textContent = saved.size;
  b.hidden = saved.size===0;
  if (pulse){ b.classList.remove('pulse'); void b.offsetWidth; b.classList.add('pulse'); }
  $('#savedBtn').setAttribute('aria-pressed', state.savedOnly);
}
function toggleSave(id){
  const key = String(id);
  if (saved.has(key)){ saved.delete(key); toast('Removed from your bookmarks.'); }
  else { saved.add(key); toast('Saved — find it under ♥ Bookmarks.'); }
  persistSaved(); updateBadge(true); renderChips();
  document.querySelectorAll(`[data-action="bookmark"][data-id="${id}"]`).forEach(btn=>{
    btn.classList.toggle('saved', saved.has(key));
    btn.setAttribute('aria-pressed', saved.has(key));
  });
  if (state.savedOnly) renderGrid(true);
}
function applyAndJump(jumpTo='latest'){
  renderChips(); renderGrid(true);
  goAnchor(jumpTo);
}

/* ---------- Toast ---------- */
function toast(msg, ic='✓'){
  $('#toastMsg').textContent = msg;
  $('#toastIc').textContent = ic;
  const t = $('#toast');
  t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(()=>t.classList.remove('show'), 3200);
}

/* ---------- Reveal on scroll ---------- */
const io = new IntersectionObserver(entries=>{
  entries.forEach(en=>{ if(en.isIntersecting){ en.target.classList.add('in'); io.unobserve(en.target); } });
},{ threshold:.08, rootMargin:'0px 0px -30px' });
function watchReveals(root=document){
  root.querySelectorAll('.reveal:not(.in)').forEach(el=>{
    const d = el.style.getPropertyValue('--d');
    el.style.transitionDelay = d ? `calc(${d} * 110ms)` : '';
    io.observe(el);
  });
}

/* ---------- Actions (event delegation) ---------- */
function openPost(id){
  openedFromHome = document.body.classList.contains('reading') ? openedFromHome : true;
  const target = '#/post/' + id;
  if (location.hash === target) route(); else location.hash = target;
}
document.addEventListener('click', e=>{
  const el = e.target.closest('[data-action],[data-chip]');
  if (!el) return;
  const act = el.dataset.action || 'chip';
  switch(act){
    case 'chip': {
      const v = el.dataset.chip;
      if (v==='__saved'){ if(saved.size===0){ toast('Nothing saved yet — tap the ♡ on any essay.','♥'); break; }
        state.savedOnly = true; state.category='All'; }
      else { state.savedOnly = false; state.category = v; }
      renderChips(); renderGrid(true);
      break;
    }
    case 'open': openPost(+el.dataset.id); break;
    case 'bookmark': toggleSave(+el.dataset.id); break;
    case 'back':
      if (openedFromHome){ openedFromHome=false; history.back(); }
      else location.hash = '';
      break;
    case 'tag':
      state.query = el.dataset.tag; state.category='All'; state.savedOnly=false;
      $('#searchInput').value = state.query;
      applyAndJump(); break;
    case 'author':
      state.query = el.dataset.author; state.category='All'; state.savedOnly=false;
      $('#searchInput').value = state.query;
      applyAndJump();
      toast(`Showing essays by ${el.dataset.author}.`); break;
    case 'topic':
      state.category = el.dataset.cat; state.savedOnly=false; state.query='';
      $('#searchInput').value = '';
      applyAndJump(); break;
    case 'saved':
      if (saved.size===0){ toast('Nothing saved yet — tap the ♡ on any essay.','♥'); closeNav(); break; }
      state.savedOnly = true; state.category='All'; state.query='';
      $('#searchInput').value = '';
      applyAndJump(); break;
    case 'clear':
      state.query=''; state.category='All'; state.savedOnly=false;
      $('#searchInput').value = '';
      renderChips(); renderGrid(true); break;
    case 'share': {
      const data = { title: document.title, url: location.href };
      if (navigator.share) navigator.share(data).catch(()=>{});
      else if (navigator.clipboard) navigator.clipboard.writeText(location.href)
        .then(()=>toast('Link copied to clipboard')).catch(()=>toast('Copy failed — grab it from the address bar.'));
      else toast('Copy the link from your address bar.');
      break;
    }
    case 'rss': toast('The feed is not live yet — the Sunday letter is the reliable way in.','✳'); break;
    case 'colophon': toast('Built by hand: semantic HTML, modern CSS, vanilla JS. One file, zero trackers.','✳'); break;
    case 'home': e.preventDefault();
      if (document.body.classList.contains('reading')) location.hash = '';
      else window.scrollTo({ top:0, behavior:'smooth' });
      closeNav(); break;
  }
});
/* keyboard: open cards with Enter/Space, Escape to go back, "/" to search */
document.addEventListener('keydown', e=>{
  const tag = document.activeElement ? document.activeElement.tagName : '';
  if ((e.key==='Enter' || e.key===' ') && e.target instanceof Element &&
      e.target.matches('[data-action="open"]')){
    e.preventDefault(); e.target.click();
  }
  if (e.key==='Escape'){
    if ($('#siteHeader').classList.contains('nav-open')) closeNav();
    else if (document.body.classList.contains('reading'))
      openedFromHome ? (openedFromHome=false, history.back()) : (location.hash='');
  }
  if (e.key==='/' && !/INPUT|TEXTAREA|SELECT/.test(tag)){
    e.preventDefault(); focusSearch();
  }
});
function focusSearch(){
  if (document.body.classList.contains('reading')){ location.hash='latest'; }
  else goAnchor('latest');
  setTimeout(()=>{ const i=$('#searchInput'); if(i){ i.focus({preventScroll:true}); } }, 500);
}

/* ---------- Header / nav / theme ---------- */
 $('#searchBtn').addEventListener('click', focusSearch);
 $('#savedBtn').addEventListener('click', ()=>{
  const btn = document.querySelector('[data-action="saved"]');
  btn ? btn.click() : null;
});
function closeNav(){ $('#siteHeader').classList.remove('nav-open'); }
 $('#menuBtn').addEventListener('click', ()=> $('#siteHeader').classList.toggle('nav-open'));
document.querySelectorAll('.nav-link').forEach(a=>{
  a.addEventListener('click', e=>{ e.preventDefault(); goAnchor(a.getAttribute('href').slice(1)); });
});
const themeBtn = $('#themeToggle');
themeBtn.setAttribute('aria-pressed', document.documentElement.classList.contains('dark'));
themeBtn.addEventListener('click', ()=>{
  const dark = document.documentElement.classList.toggle('dark');
  try{ localStorage.setItem('marginalia.theme', dark?'dark':'light'); }catch(e){}
  themeBtn.setAttribute('aria-pressed', dark);
});
 $('#brandLink').addEventListener('click', e=>{ e.preventDefault();
  document.querySelector('[data-action="home"]')?.click(); });

/* ---------- Scroll effects ---------- */
const progress = $('#progress'), header = $('#siteHeader'), toTop = $('#toTop');
function updateProgress(){
  const max = document.documentElement.scrollHeight - innerHeight;
  progress.style.transform = `scaleX(${max>0 ? Math.min(1, scrollY/max) : 0})`;
}
addEventListener('scroll', ()=>{
  header.classList.toggle('scrolled', scrollY>10);
  toTop.classList.toggle('show', scrollY>700);
  if (document.body.classList.contains('reading')) updateProgress();
}, { passive:true });
toTop.addEventListener('click', ()=>window.scrollTo({ top:0, behavior:'smooth' }));

/* ---------- Search / sort ---------- */
const onSearch = debounce(()=>{
  state.query = $('#searchInput').value.trim();
  renderGrid(true);
}, 120);
 $('#searchInput').addEventListener('input', onSearch);
 $('#sortSelect').addEventListener('change', e=>{ state.sort = e.target.value; renderGrid(true); });

/* ---------- Newsletter ---------- */
 $('#nlForm').addEventListener('submit', e=>{
  e.preventDefault();
  const input = $('#nlEmail'), err = $('#nlError');
  const ok = /^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(input.value.trim());
  if (!ok){
    err.hidden = false;
    input.classList.remove('shake'); void input.offsetWidth; input.classList.add('shake');
    input.focus();
    return;
  }
  $('#nlWrap').innerHTML = `<div class="nl-success">
    <div class="nl-check">✓</div>
    <h3 style="font-family:var(--serif);font-size:1.6rem;margin-bottom:.4rem">You\u2019re on the list.</h3>
    <p style="color:var(--ink-2)">The next letter goes out Sunday morning. Until then, the archive is just below.</p>
  </div>`;
  toast('Subscribed — see you Sunday.');
});

/* ---------- Boot ---------- */
 $('#year').textContent = new Date().getFullYear();
 $('#heroStats').innerHTML =
  `<b>${POSTS.length}</b> essays &nbsp;·&nbsp; <b>${Object.keys(AUTHORS).length}</b> voices &nbsp;·&nbsp; ≈ <b>${TOTAL_MIN}</b> minutes of reading`;
renderFeatured();
renderMasthead();
renderChips();
renderGrid(true);
updateBadge(false);
watchReveals();
route();
</script>
</body>
</html>