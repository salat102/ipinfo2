<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Geräteinformationen</title>
<style>
  :root{
    --bg:#f6f6f3;
    --card:#ffffff;
    --border:#e3e2dc;
    --text:#20201d;
    --muted:#76766e;
    --accent:#2f6f4f;
    --warn:#95681d;
    --err:#a0392e;
  }
  @media (prefers-color-scheme: dark){
    :root{
      --bg:#181817;
      --card:#202020;
      --border:#32322f;
      --text:#e5e5e0;
      --muted:#98988f;
      --accent:#7cbb92;
      --warn:#d2a558;
      --err:#dd8073;
    }
  }
  *{box-sizing:border-box}
  body{
    margin:0;
    background:var(--bg);
    color:var(--text);
    font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
    font-size:15px;
    line-height:1.55;
    -webkit-font-smoothing:antialiased;
  }
  .wrap{max-width:960px;margin:0 auto;padding:36px 20px 56px}
  header{margin-bottom:24px}
  h1{font-size:24px;font-weight:600;margin:0 0 6px;letter-spacing:-0.01em}
  .lead{color:var(--muted);font-size:14px;margin:0 0 10px;max-width:60ch}
  .byline{font-size:13px;color:var(--muted)}
  .byline a{color:var(--accent);text-decoration:none}
  .byline a:hover{text-decoration:underline}
  .status{font-size:13px;color:var(--muted);margin-top:8px}
  .grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(290px,1fr));
    gap:14px;
  }
  section{
    background:var(--card);
    border:1px solid var(--border);
    border-radius:8px;
    padding:16px 18px 12px;
  }
  section h2{
    font-size:14px;
    font-weight:600;
    color:var(--text);
    margin:0 0 10px;
  }
  .item{
    display:flex;
    justify-content:space-between;
    align-items:baseline;
    gap:14px;
    padding:5px 0;
    border-bottom:1px solid var(--border);
    font-size:14px;
  }
  .item:last-child{border-bottom:none}
  .item .label{color:var(--muted);flex:0 0 auto}
  .item .value{text-align:right;word-break:break-word;font-variant-numeric:tabular-nums}
  .value.ok{color:var(--accent)}
  .value.warn{color:var(--warn)}
  .value.err{color:var(--err)}
  #map{width:100%;height:200px;object-fit:cover;border-radius:6px;margin-top:10px;border:1px solid var(--border);display:none}
  footer{margin-top:28px;color:var(--muted);font-size:13px;text-align:center}
  footer a{color:var(--accent);text-decoration:none}
  footer a:hover{text-decoration:underline}
  @media (max-width:480px){
    .wrap{padding:22px 14px 36px}
    h1{font-size:21px}
  }
</style>
</head>
<body>
<div class="wrap">
  <header>
    <h1>gerätinfo</h1>
    <p class="lead">browser info</p>
    <p class="byline">erstellt von <a href="https://t.me/jirnyak_tg" target="_blank" rel="noopener">salat</a></p>
    <p class="status" id="status">Daten werden gesammelt …</p>
  </header>

  <div class="grid">
    <section>
      <h2>Verbindung</h2>
      <div class="item"><span class="label">IP-Adresse</span><span class="value" id="ip">…</span></div>
      <div class="item"><span class="label">Anbieter</span><span class="value" id="isp">…</span></div>
      <div class="item"><span class="label">Online</span><span class="value" id="online">…</span></div>
    </section>

    <section>
      <h2>Standort laut IP</h2>
      <div class="item"><span class="label">Land</span><span class="value" id="country">…</span></div>
      <div class="item"><span class="label">Region</span><span class="value" id="region">…</span></div>
      <div class="item"><span class="label">Stadt</span><span class="value" id="city">…</span></div>
      <div class="item"><span class="label">Koordinaten</span><span class="value" id="coords">…</span></div>
      <div class="item"><span class="label">Zeitzone</span><span class="value" id="tz">…</span></div>
      <img id="map" alt="Standort">
    </section>

    <section>
      <h2>Browser</h2>
      <div class="item"><span class="label">User-Agent</span><span class="value" id="ua">…</span></div>
      <div class="item"><span class="label">Plattform</span><span class="value" id="platform">…</span></div>
      <div class="item"><span class="label">Sprache</span><span class="value" id="lang">…</span></div>
      <div class="item"><span class="label">Alle Sprachen</span><span class="value" id="langs">…</span></div>
      <div class="item"><span class="label">Cookies</span><span class="value" id="cookies">…</span></div>
      <div class="item"><span class="label">Do Not Track</span><span class="value" id="dnt">…</span></div>
    </section>

    <section>
      <h2>Bildschirm</h2>
      <div class="item"><span class="label">Auflösung</span><span class="value" id="screen">…</span></div>
      <div class="item"><span class="label">Verfügbar</span><span class="value" id="avail">…</span></div>
      <div class="item"><span class="label">Fenster</span><span class="value" id="win">…</span></div>
      <div class="item"><span class="label">Pixeldichte</span><span class="value" id="dpr">…</span></div>
      <div class="item"><span class="label">Farbtiefe</span><span class="value" id="depth">…</span></div>
      <div class="item"><span class="label">Ausrichtung</span><span class="value" id="orient">…</span></div>
      <div class="item"><span class="label">Touch-Eingabe</span><span class="value" id="touch">…</span></div>
    </section>

    <section>
      <h2>Hardware</h2>
      <div class="item"><span class="label">CPU-Kerne</span><span class="value" id="cores">…</span></div>
      <div class="item"><span class="label">Arbeitsspeicher</span><span class="value" id="mem">…</span></div>
      <div class="item"><span class="label">GPU</span><span class="value" id="gpu">…</span></div>
      <div class="item"><span class="label">WebGL</span><span class="value" id="webgl">…</span></div>
    </section>

    <section>
      <h2>Akku</h2>
      <div class="item"><span class="label">Ladestand</span><span class="value" id="batt">…</span></div>
      <div class="item"><span class="label">Wird geladen</span><span class="value" id="charging">…</span></div>
    </section>

    <section>
      <h2>Zeit</h2>
      <div class="item"><span class="label">Lokal</span><span class="value" id="localtime">…</span></div>
      <div class="item"><span class="label">UTC</span><span class="value" id="utc">…</span></div>
      <div class="item"><span class="label">Versatz</span><span class="value" id="tzoff">…</span></div>
      <div class="item"><span class="label">Auf der Seite</span><span class="value" id="uptime">…</span></div>
    </section>

    <section>
      <h2>Fingerabdruck</h2>
      <div class="item"><span class="label">Canvas</span><span class="value" id="canvas">…</span></div>
      <div class="item"><span class="label">WebGL</span><span class="value" id="glhash">…</span></div>
      <div class="item"><span class="label">Schriften</span><span class="value" id="fonts">…</span></div>
    </section>
  </div>

  <footer>
    Lokal im browser.<br>
    erstellt von <a href="https://t.me/jirnyak_tg" target="_blank" rel="noopener">salat</a>
  </footer>
</div>

<script>
(function(){
  "use strict";
  const el = id => document.getElementById(id);
  function put(id, text, cls){
    const node = el(id);
    if(!node) return;
    node.textContent = text;
    node.className = "value" + (cls ? " " + cls : "");
  }
  function fnv1a(str){
    let h = 0x811c9dc5;
    for(let i=0;i<str.length;i++){ h ^= str.charCodeAt(i); h = Math.imul(h, 0x01000193); }
    return (h>>>0).toString(16).padStart(8,"0");
  }
  const startedAt = performance.now();

  put("ua", navigator.userAgent);
  put("platform", navigator.platform || "—");
  put("lang", navigator.language || "—");
  put("langs", (navigator.languages || []).join(", ") || "—");
  put("cookies", navigator.cookieEnabled ? "aktiviert" : "deaktiviert", navigator.cookieEnabled ? "ok" : "warn");
  put("dnt", navigator.doNotTrack || "—");
  put("online", navigator.onLine ? "ja" : "nein", navigator.onLine ? "ok" : "err");

  put("screen", screen.width + " × " + screen.height);
  put("avail", screen.availWidth + " × " + screen.availHeight);
  put("win", window.innerWidth + " × " + window.innerHeight);
  put("dpr", window.devicePixelRatio || 1);
  put("depth", screen.colorDepth + " Bit");
  put("orient", screen.orientation ? screen.orientation.type : "—");
  put("touch", ("ontouchstart" in window) ? "ja" : "nein");

  put("cores", navigator.hardwareConcurrency || "—");
  put("mem", navigator.deviceMemory ? navigator.deviceMemory + " GB" : "nicht angegeben");

  try{
    const canvas = document.createElement("canvas");
    const gl = canvas.getContext("webgl") || canvas.getContext("experimental-webgl");
    if(gl){
      const ext = gl.getExtension("WEBGL_debug_renderer_info");
      const gpu = ext ? gl.getParameter(ext.UNMASKED_RENDERER_WEBGL) : gl.getParameter(gl.RENDERER);
      put("gpu", gpu || "—");
      put("webgl", "verfügbar", "ok");
      put("glhash", fnv1a(String(gpu) + "|" + gl.getParameter(gl.VENDOR)));
    } else {
      put("gpu", "—");
      put("webgl", "nicht verfügbar", "warn");
    }
  }catch(e){
    put("gpu", "—");
    put("webgl", "Fehler", "err");
  }

  try{
    const c = document.createElement("canvas");
    c.width = 240; c.height = 70;
    const ctx = c.getContext("2d");
    ctx.textBaseline = "top";
    ctx.font = "16px sans-serif";
    ctx.fillStyle = "#f2f2f2";
    ctx.fillRect(0,0,240,70);
    ctx.fillStyle = "#333";
    ctx.fillText("Geräteinformationen — Fingerabdruck", 8, 12);
    ctx.fillStyle = "rgba(0,0,0,0.35)";
    ctx.fillText("Geräteinformationen — Fingerabdruck", 9, 13);
    put("canvas", fnv1a(c.toDataURL()));
  }catch(e){
    put("canvas", "—", "err");
  }

  try{
    const base = ["monospace","sans-serif","serif"];
    const candidates = ["Arial","Verdana","Times New Roman","Courier New","Georgia","Tahoma","Impact","Comic Sans MS","Consolas","Segoe UI"];
    const measure = (family) => {
      const span = document.createElement("span");
      span.style.cssText = "position:absolute;left:-9999px;font-size:72px;font-family:'" + family + "',monospace";
      span.textContent = "mmmmmmmmmmlli";
      document.body.appendChild(span);
      const width = span.offsetWidth;
      span.remove();
      return width;
    };
    const baseline = base.map(measure);
    const found = candidates.filter(name => {
      for(let i=0;i<base.length;i++){
        if(measure(name + "','" + base[i]) !== baseline[i]) return true;
      }
      return false;
    });
    put("fonts", found.length ? found.join(", ") : "Standardsatz");
  }catch(e){
    put("fonts", "—", "err");
  }

  if(navigator.getBattery){
    navigator.getBattery().then(b => {
      put("batt", Math.round(b.level * 100) + " %", b.level > 0.2 ? "ok" : "warn");
      put("charging", b.charging ? "ja" : "nein", b.charging ? "ok" : "");
      b.addEventListener("levelchange", () => {
        put("batt", Math.round(b.level * 100) + " %", b.level > 0.2 ? "ok" : "warn");
      });
    }).catch(() => {
      put("batt", "—");
      put("charging", "—");
    });
  } else {
    put("batt", "nicht unterstützt", "warn");
    put("charging", "—");
  }

  function tick(){
    const now = new Date();
    put("localtime", now.toLocaleString("de-DE"));
    put("utc", now.toUTCString());
    const offset = -now.getTimezoneOffset() / 60;
    put("tzoff", (offset >= 0 ? "+" : "") + offset + " Std.");
    put("uptime", ((performance.now() - startedAt) / 1000).toFixed(0) + " s");
  }
  tick();
  setInterval(tick, 1000);

  function flag(cc){
    if(!cc || cc.length !== 2) return "";
    return cc.toUpperCase().replace(/./g, ch => String.fromCodePoint(0x1F1E6 + ch.charCodeAt(0) - 65)) + " ";
  }

  const providers = [
    {
      url: "https://ipapi.co/json/",
      parse: d => ({
        ip: d.ip,
        country: d.country_name,
        code: d.country_code,
        region: d.region,
        city: d.city,
        lat: d.latitude,
        lon: d.longitude,
        isp: d.org,
        tz: d.timezone
      })
    },
    {
      url: "https://ipwho.is/",
      parse: d => ({
        ip: d.ip,
        country: d.country,
        code: d.country_code,
        region: d.region,
        city: d.city,
        lat: d.latitude,
        lon: d.longitude,
        isp: d.connection && d.connection.isp,
        tz: d.timezone && d.timezone.id
      })
    },
    {
      url: "https://ipinfo.io/json",
      parse: d => {
        const loc = (d.loc || "").split(",");
        return {
          ip: d.ip,
          country: d.country,
          code: d.country,
          region: d.region,
          city: d.city,
          lat: loc[0],
          lon: loc[1],
          isp: d.org,
          tz: d.timezone
        };
      }
    }
  ];

  async function loadNetwork(){
    for(const p of providers){
      try{
        const res = await fetch(p.url, {cache:"no-store"});
        if(!res.ok) continue;
        const data = p.parse(await res.json());
        if(!data.ip) continue;

        put("ip", data.ip, "ok");
        put("isp", data.isp || "—");
        put("country", data.country ? flag(data.code) + data.country : "—");
        put("region", data.region || "—");
        put("city", data.city || "—");
        put("coords", (data.lat && data.lon) ? Number(data.lat).toFixed(3) + ", " + Number(data.lon).toFixed(3) : "—");
        put("tz", data.tz || "—");

        if(data.lat && data.lon){
          const map = el("map");
          map.src = "https://staticmap.openstreetmap.de/staticmap.php?center=" +
                    data.lat + "," + data.lon + "&zoom=9&size=600x220&markers=" +
                    data.lat + "," + data.lon + ",red-pushpin";
          map.style.display = "block";
        }
        el("status").textContent = "Fertig.";
        return;
      }catch(e){ /* nächster Anbieter */ }
    }
    put("ip", "nicht verfügbar", "err");
    el("status").textContent = "Einige Daten konnten nicht abgerufen werden.";
  }
  loadNetwork();

  window.addEventListener("resize", () => {
    put("win", window.innerWidth + " × " + window.innerHeight);
    put("orient", screen.orientation ? screen.orientation.type : "—");
  });
})();
</script>
</body>
</html>