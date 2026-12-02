# VidDown
Download vidio
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="color-scheme" content="dark">
<title>VidDown</title>
<style>
:root{--bg:#0a0e1d;--card:rgba(255,255,255,.04);--line:rgba(255,255,255,.13);--ink:#eef1fb;--mute:#a4adc8;--a:#6d5cf6;--b:#17b8d6;--g:#35d6a0;--gold:#f2c46b;
 box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px);color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;color:var(--ink);font:16px/1.6 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:radial-gradient(800px 480px at 85% -5%,#2d1b6e 0%,transparent 60%),radial-gradient(700px 500px at -10% 40%,#0d3552 0%,transparent 55%),var(--bg);min-height:100vh}
button{font:inherit;color:inherit;cursor:pointer}
button:focus-visible,input:focus-visible,a:focus-visible{outline:3px solid var(--b);outline-offset:2px}
.wrap{max-width:640px;margin:0 auto;padding:0 16px 40px}
header{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:14px 0}
.pill{border:1px solid var(--line);border-radius:14px;padding:8px 14px;background:var(--card);font-variant-numeric:tabular-nums;color:var(--b);font-weight:600}
.brand{display:flex;align-items:center;gap:8px;font-weight:800;font-size:1.25rem}
.brand i{width:42px;height:42px;border-radius:12px;background:linear-gradient(135deg,var(--a),var(--b));display:grid;place-items:center}
.brand svg{width:22px;height:22px;stroke:#fff;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.donate{border:1px solid #6b4a1c;background:#2b1f10;color:var(--gold);font-weight:700;border-radius:14px;padding:8px 14px}
.badge{border:1px solid var(--line);border-radius:999px;padding:12px 20px;text-align:center;background:var(--card);margin:10px 0 24px;font-size:.95rem}
h1{font-size:clamp(2.1rem,8vw,3rem);line-height:1.12;text-align:center;margin:0 0 14px;font-weight:800}
h1 em{font-style:normal;background:linear-gradient(90deg,var(--a),var(--b));-webkit-background-clip:text;background-clip:text;color:transparent}
.lead{text-align:center;color:var(--mute);margin:0 0 28px}
.card{border:1px solid var(--line);background:var(--card);border-radius:24px;padding:18px}
.lab{display:flex;justify-content:space-between;align-items:center;gap:10px;font-size:.8rem;letter-spacing:.06em;text-transform:uppercase;color:var(--mute);font-weight:700;margin-bottom:12px}
.lab button{background:none;border:0;color:var(--b);text-decoration:underline;text-transform:none;letter-spacing:0;font-size:.85rem;padding:0;font-weight:500}
.field{border:2px solid var(--line);border-radius:18px;padding:12px;background:rgba(0,0,0,.25)}
.field .in{display:flex;align-items:center;gap:10px;padding:4px 6px 10px}
input{flex:1;min-width:0;background:none;border:0;color:var(--ink);font-size:1.05rem}
.x{background:#555c70;border:0;border-radius:50%;width:24px;height:24px;line-height:24px;padding:0;color:#111;font-weight:800;visibility:hidden}
.paste{width:100%;border:1px solid var(--line);border-radius:12px;background:rgba(255,255,255,.07);padding:11px;font-size:1rem}
.err{min-height:1.3em;color:var(--gold);font-size:.9rem;margin:8px 4px 0}
.next{display:block;width:100%;margin-top:14px;border:0;border-radius:16px;padding:16px;font-weight:800;font-size:1.1rem;color:#fff;background:linear-gradient(90deg,var(--a),var(--b))}
.next:disabled{opacity:.45;cursor:not-allowed}
.hide{display:none}
#prev{margin-top:22px}
.frame{position:relative;width:100%;aspect-ratio:16/9;border-radius:16px;overflow:hidden;background:#000;border:2px solid var(--line)}
.frame.tall{max-width:340px;margin:0 auto}
.media,.media iframe,.media video{position:absolute;inset:0;width:100%;height:100%;border:0;background:#000}
.ph{position:absolute;inset:0;display:none;place-items:center;text-align:center;padding:16px;color:var(--mute);font-size:.95rem}
.tag{position:absolute;left:10px;top:10px;z-index:2;background:rgba(0,0,0,.6);border:1px solid var(--line);border-radius:10px;padding:3px 10px;font-size:.78rem;font-weight:700;color:var(--g);pointer-events:none}
.wm{position:absolute;left:10px;bottom:10px;z-index:2;background:rgba(0,0,0,.5);color:#fff;font-weight:700;padding:2px 8px;border-radius:4px;font-size:.9rem;pointer-events:none;display:none}
.frame.wmon .wm{display:block}
.row{display:flex;justify-content:space-between;gap:10px;margin:10px 2px 0;font-size:.92rem;color:var(--g);flex-wrap:wrap}
.row a{color:var(--b)}
.chips{display:flex;gap:10px;align-items:center;margin-top:14px;font-size:.9rem;color:var(--g)}
.chips b{background:#252a55;color:#aab4ff;border:1px solid #3b4290;border-radius:999px;padding:2px 12px;font-weight:600}
h2{font-size:1.5rem;line-height:1.25;margin:10px 0 4px}
.src{color:var(--mute);font-size:.9rem;overflow-wrap:anywhere;margin:0}
#opts{margin-top:20px}
.opt{display:block;width:100%;text-align:left;border:1px solid var(--line);border-radius:18px;background:rgba(255,255,255,.03);padding:16px;margin-top:12px}
.opt .ic{width:44px;height:44px;border-radius:12px;display:grid;place-items:center;margin-bottom:10px;background:#25285a}
.opt svg{width:22px;height:22px;stroke:#aab4ff;fill:none;stroke-width:2;stroke-linecap:round;stroke-linejoin:round}
.opt b{display:block;font-size:1.02rem}
.opt span{color:var(--mute);font-size:.92rem}
.opt:nth-child(2) .ic{background:#12394a}.opt:nth-child(2) svg{stroke:var(--b)}
.opt:nth-child(3) .ic{background:#10382f}.opt:nth-child(3) svg{stroke:var(--g)}
.opt.sel,.opt:hover{border-color:var(--b)}
.status{color:var(--gold);font-size:.92rem;margin-top:14px;min-height:1.4em}
.steps{margin-top:34px;display:grid;gap:14px}
.steps .card h3{margin:10px 0 6px;font-size:1.1rem}
.steps p{margin:0;color:var(--mute)}
.n{width:40px;height:40px;border-radius:10px;display:grid;place-items:center;font-weight:800;background:#25285a;color:#aab4ff}
.steps .card:nth-child(2) .n{background:#12394a;color:var(--b)}
.steps .card:nth-child(3) .n{background:#10382f;color:var(--g)}
footer{margin-top:40px;border-top:1px solid var(--line);padding-top:26px}
.who{display:flex;gap:14px;align-items:center}
.av{width:48px;height:48px;border-radius:50%;background:linear-gradient(135deg,var(--a),var(--b));display:grid;place-items:center;font-weight:800;font-size:1.3rem}
.who small{display:block;color:var(--mute);letter-spacing:.06em;text-transform:uppercase;font-size:.78rem}
.who strong{font-size:1.3rem}.who strong em{font-style:normal;color:var(--b)}
.date{display:inline-block;border:1px solid var(--line);border-radius:12px;padding:6px 14px;margin:16px 0;font-size:.92rem}
footer h4{margin:6px 0 8px;font-size:.85rem;letter-spacing:.06em;text-transform:uppercase;color:var(--mute)}
footer p{margin:0 0 10px;font-size:1.05rem}
dialog{background:#12172e;color:var(--ink);border:1px solid var(--line);border-radius:18px;max-width:400px;width:calc(100% - 32px);padding:20px;text-align:center}
dialog::backdrop{background:rgba(0,0,0,.65)}
dialog h3{margin:0 0 10px}
dialog img{width:100%;max-height:68vh;object-fit:contain;background:#fff;border-radius:10px}
dialog p{color:var(--mute);margin:10px 0 14px;font-size:.95rem}
dialog button{border:1px solid var(--line);background:none;border-radius:12px;padding:9px 22px}
</style>
</head>
<body>
<div class="wrap">
<header>
  <div class="pill" id="clock">--:--:--</div>
  <div class="brand"><i><svg
