# ⚡ Elkostnad

Vad kostar elen hemma? Dra i reglagen för spotpris, elhandelns rörliga kostnader och utetemperatur.

<style>
.ek {
  --ek-border: var(--md-default-fg-color--lightest);
  --ek-muted: var(--md-default-fg-color--light);
  --s1: #257de0; --s2: #f47230; --s3: #00b894; --s4: #f2a600; --s5: #ee7fac; --s6: #008a17; --s7: #6a4ce2;
  border: 1px solid var(--ek-border); border-radius: 10px; padding: 16px 18px; margin: 1.2em 0;
  font-size: .8rem; font-variant-numeric: tabular-nums;
}
.ek * { box-sizing: border-box; }
.ek .ek-row { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; margin: 4px 0 10px; }
.ek .ek-row label { min-width: 300px; }
.ek input[type=range] { flex: 1; min-width: 180px; accent-color: var(--md-accent-fg-color); }
.ek .ek-out { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin: 14px 0 12px; }
@media (max-width: 600px) { .ek .ek-out { grid-template-columns: 1fr; } .ek .ek-row label { min-width: 0; } }
.ek .ek-box { border: 1px solid var(--ek-border); border-radius: 8px; padding: 10px 12px; }
.ek .ek-lbl { font-size: .68rem; text-transform: uppercase; letter-spacing: .05em; color: var(--ek-muted); }
.ek .ek-big { font-size: 1.35rem; font-weight: 700; line-height: 1.3; }
.ek .ek-muted { color: var(--ek-muted); font-size: .72rem; }
.ek table.ek-tab { display: table; width: 100%; border-collapse: collapse; margin: 0; font-size: .75rem; }
.ek .ek-tab th, .ek .ek-tab td { padding: 4px 6px; border: none; border-bottom: 1px solid var(--ek-border); text-align: right; background: none; }
.ek .ek-tab th:first-child, .ek .ek-tab td:first-child { text-align: left; }
.ek .ek-tab th { font-weight: 600; color: var(--ek-muted); }
.ek .ek-tab tr.sum td { font-weight: 700; border-bottom: none; }
.ek .sw { display: inline-block; width: 10px; height: 10px; border-radius: 2px; margin-right: 6px; }
</style>

<div class="ek">
<div class="ek-row"><label for="ekSpot">Spotpris SE3: <b id="ekSpotL"></b> öre/kWh exkl. moms</label><input type="range" id="ekSpot" min="-50" max="300" step="1" value="80"></div>
<div class="ek-row"><label for="ekPa">Rörliga kostnader: <b id="ekPaL"></b> öre/kWh exkl. moms</label><input type="range" id="ekPa" min="0" max="20" step="0.5" value="11"></div>
<div class="ek-row"><label for="ekUte">Utetemperatur (dygnsmedel): <b id="ekUteL"></b> °C</label><input type="range" id="ekUte" min="-20" max="25" step="1" value="0"></div>
<div class="ek-out">
<div class="ek-box"><div class="ek-lbl">Pris per kWh</div><div class="ek-big" id="ekKwh"></div><div class="ek-muted">inkl. moms, nät och skatt</div></div>
<div class="ek-box"><div class="ek-lbl">Per dygn</div><div class="ek-big" id="ekDag"></div><div class="ek-muted" id="ekDagS"></div></div>
<div class="ek-box"><div class="ek-lbl">Per månad (30 d)</div><div class="ek-big" id="ekMan"></div><div class="ek-muted" id="ekManS"></div></div>
</div>
<table class="ek-tab" id="ekTab"></table>
</div>

<script>
(function () {
  const MOMS = 1.25, OVERF = 24.50, SKATT = 36.00, FAST = 446.50;
  const BAS = 15.5, A = -2.984, B = 52.12;
  const model = t => Math.max(BAS, B + A * t);
  const $ = id => document.getElementById(id);
  const fmt = (v, d = 1) => v.toLocaleString("sv-SE", { minimumFractionDigits: d, maximumFractionDigits: d });
  const kr = v => fmt(v, 2) + " kr";
  function upd() {
    const s = +$("ekSpot").value, p = +$("ekPa").value, t = +$("ekUte").value;
    $("ekSpotL").textContent = fmt(s, 0);
    $("ekPaL").textContent = fmt(p, 1);
    $("ekUteL").textContent = (t > 0 ? "+" : "") + t;
    const parts = [
      ["Spotpris", s * MOMS, "--s1"],
      ["Rörliga kostnader", p * MOMS, "--s2"],
      ["Elöverföring", OVERF * MOMS, "--s3"],
      ["Energiskatt", SKATT * MOMS, "--s4"],
    ];
    const ore = parts.reduce((a, x) => a + x[1], 0), pris = ore / 100;
    const kwh = model(t), varme = kwh - BAS, fastDag = FAST / 30;
    const dag = kwh * pris + fastDag;
    $("ekKwh").textContent = kr(pris);
    $("ekDag").textContent = kr(dag);
    $("ekDagS").textContent = fmt(kwh, 0) + " kWh + " + fmt(fastDag, 0) + " kr fasta";
    $("ekMan").textContent = fmt(dag * 30, 0) + " kr";
    $("ekManS").textContent = fmt(kwh * 30, 0) + " kWh + " + fmt(FAST, 0) + " kr fasta";
    const row = (n, c, a, b, d) => "<tr><td>" + (c ? '<span class="sw" style="background:var(' + c + ')"></span>' : "") + n + "</td><td>" + a + "</td><td>" + b + "</td><td>" + d + "</td></tr>";
    $("ekTab").innerHTML =
      "<tr><th>Del av kWh-priset</th><th>öre/kWh</th><th>kr/dygn</th><th>kr/månad</th></tr>" +
      parts.map(x => row(x[0], x[2], fmt(x[1]), kr(x[1] / 100 * kwh), fmt(x[1] / 100 * kwh * 30, 0) + " kr")).join("") +
      row("Fasta avgifter", "--s5", "–", kr(fastDag), fmt(FAST, 0) + " kr") +
      '<tr class="sum"><td>Summa</td><td>' + fmt(ore) + "</td><td>" + kr(dag) + "</td><td>" + fmt(dag * 30, 0) + " kr</td></tr>" +
      "<tr><th>Förbrukning</th><th>kWh/dygn</th><th></th><th>kWh/månad</th></tr>" +
      row("Grundnivå", "--s6", fmt(BAS), "", fmt(BAS * 30, 0)) +
      row("Uppvärmning", "--s7", fmt(varme), "", fmt(varme * 30, 0));
  }
  ["ekSpot", "ekPa", "ekUte"].forEach(id => $(id).addEventListener("input", upd));
  upd();
})();
</script>

## Så räknas det

- **Pris per kWh** = (spotpris + rörliga kostnader + elöverföring 24,50 öre + energiskatt 36,00 öre) × 1,25 i moms.
- **Förbrukning** enligt husets egen modell (utan elbil): 15,5 kWh/dygn i grundnivå plus 3,0 kWh för varje grad under ca +12 °C.
- **Fasta avgifter** 446,50 kr/månad (elnät och elhandel), utslaget per dygn.

Alla belopp är inkl. 25 % moms. Siffrorna kommer från elräkningarna juli–oktober 2026 (elområde SE3).
