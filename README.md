[index.html](https://github.com/user-attachments/files/29875847/index.html)
# hardcover-calc<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>方背精裝封面計算機</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  :root {
    --bg: #f5f1e8;
    --surface: #ffffff;
    --surface-alt: #faf7f2;
    --border: #e0dbcd;
    --text: #2c2c2a;
    --text-muted: #6b6a63;
    --accent: #185fa5;
    --highlight-bg: #fff4d9;
    --highlight-border: #f0c86c;
    --highlight-text: #7a5008;
  }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.6;
    padding: 24px 16px 48px;
    -webkit-font-smoothing: antialiased;
  }
  .container { max-width: 500px; margin: 0 auto; }
  header { margin-bottom: 24px; }
  h1 { font-size: 22px; font-weight: 500; margin-bottom: 6px; }
  .subtitle { color: var(--text-muted); font-size: 14px; }
  .card {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 18px 20px;
    margin-bottom: 14px;
  }
  .card h2 {
    font-size: 12px;
    font-weight: 500;
    color: var(--text-muted);
    letter-spacing: 0.08em;
    text-transform: uppercase;
    margin-bottom: 12px;
  }
  .row {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 6px 0;
  }
  .row + .row { border-top: 1px solid var(--border); padding-top: 12px; margin-top: 6px; }
  .row label { flex: 1; font-size: 15px; }
  .row label .var {
    color: var(--text-muted);
    font-family: "SF Mono", Menlo, Consolas, monospace;
    font-size: 13px;
    margin-left: 4px;
  }
  .row input {
    width: 96px;
    padding: 8px 12px;
    border: 1px solid var(--border);
    border-radius: 8px;
    font-size: 16px;
    text-align: right;
    background: var(--surface-alt);
    font-family: inherit;
    color: var(--text);
    -moz-appearance: textfield;
  }
  .row input::-webkit-outer-spin-button,
  .row input::-webkit-inner-spin-button { -webkit-appearance: none; margin: 0; }
  .row input:focus {
    outline: none;
    border-color: var(--accent);
    background: var(--surface);
  }
  .row .unit { color: var(--text-muted); font-size: 14px; min-width: 26px; }
  .result-row {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    padding: 10px 0;
    gap: 12px;
  }
  .result-row + .result-row { border-top: 1px solid var(--border); }
  .result-row .label { font-size: 14px; color: var(--text-muted); flex: 1; }
  .result-row .value {
    font-size: 18px;
    font-weight: 500;
    font-variant-numeric: tabular-nums;
    text-align: right;
  }
  .card.highlight {
    background: var(--highlight-bg);
    border-color: var(--highlight-border);
  }
  .card.highlight h2 { color: var(--highlight-text); }
  .card.highlight .result-row .value { color: var(--highlight-text); }
  details { margin-bottom: 14px; }
  details summary {
    cursor: pointer;
    color: var(--accent);
    font-size: 14px;
    padding: 10px 4px;
    list-style: none;
    user-select: none;
  }
  details summary::-webkit-details-marker { display: none; }
  details summary::before {
    content: "▸";
    display: inline-block;
    margin-right: 6px;
    transition: transform 0.15s;
  }
  details[open] summary::before { transform: rotate(90deg); }
  .content-panel {
    padding: 14px 16px;
    background: var(--surface-alt);
    border: 1px solid var(--border);
    border-radius: 8px;
    margin-top: 4px;
    font-size: 13px;
    color: var(--text-muted);
    line-height: 1.9;
  }
  .content-panel code {
    font-family: "SF Mono", Menlo, Consolas, monospace;
    color: var(--text);
    font-size: 12px;
    background: var(--surface);
    padding: 1px 5px;
    border-radius: 3px;
  }
  .diagram { text-align: center; padding: 8px 0; }
  .diagram svg { max-width: 100%; height: auto; }
  footer {
    text-align: center;
    color: var(--text-muted);
    font-size: 12px;
    margin-top: 28px;
    padding: 16px 8px;
    border-top: 1px solid var(--border);
    line-height: 1.7;
  }
  @media (max-width: 380px) {
    .row input { width: 84px; }
    h1 { font-size: 20px; }
    body { padding: 20px 12px 40px; }
  }
</style>
</head>
<body>
<div class="container">
  <header>
    <h1>方背精裝封面計算機</h1>
    <p class="subtitle">輸入書芯尺寸，即時算出三塊硬紙板與書皮的裁切尺寸。</p>
  </header>

  <div class="card">
    <h2>書芯尺寸</h2>
    <div class="row">
      <label for="x">書芯寬<span class="var">x</span></label>
      <input type="number" id="x" value="150" min="0" step="1" inputmode="decimal">
      <span class="unit">mm</span>
    </div>
    <div class="row">
      <label for="y">書芯高<span class="var">y</span></label>
      <input type="number" id="y" value="210" min="0" step="1" inputmode="decimal">
      <span class="unit">mm</span>
    </div>
    <div class="row">
      <label for="z">書背厚<span class="var">z</span></label>
      <input type="number" id="z" value="20" min="0" step="1" inputmode="decimal">
      <span class="unit">mm</span>
    </div>
  </div>

  <details>
    <summary>調整裝訂參數（飄口、溝、折入）</summary>
    <div class="card" style="margin-top:8px;">
      <div class="row">
        <label for="piao">飄口</label>
        <input type="number" id="piao" value="3" min="0" step="1" inputmode="decimal">
        <span class="unit">mm</span>
      </div>
      <div class="row">
        <label for="gou">溝</label>
        <input type="number" id="gou" value="10" min="0" step="1" inputmode="decimal">
        <span class="unit">mm</span>
      </div>
      <div class="row">
        <label for="fold">折入</label>
        <input type="number" id="fold" value="20" min="0" step="1" inputmode="decimal">
        <span class="unit">mm</span>
      </div>
    </div>
  </details>

  <div class="card">
    <h2>硬紙板裁切</h2>
    <div class="result-row">
      <span class="label">封面／封底<br><small style="font-size:11px;">（各 1 片，共 2 片）</small></span>
      <span class="value" id="r-cover">—</span>
    </div>
    <div class="result-row">
      <span class="label">書背<br><small style="font-size:11px;">（1 片）</small></span>
      <span class="value" id="r-spine">—</span>
    </div>
  </div>

  <div class="card highlight">
    <h2>書皮裁切總尺寸</h2>
    <div class="result-row">
      <span class="label">寬 × 高</span>
      <span class="value" id="r-skin">—</span>
    </div>
  </div>

  <details>
    <summary>展開示意圖</summary>
    <div class="content-panel">
      <div class="diagram">
        <svg viewBox="0 0 400 210" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="方背精裝封面展開示意">
          <rect x="10" y="30" width="380" height="160" fill="#faf7f2" stroke="#2c2c2a" stroke-width="1"/>
          <rect x="30" y="50" width="340" height="120" fill="none" stroke="#a5a094" stroke-width="0.5" stroke-dasharray="4 3"/>
          <rect x="40" y="60" width="130" height="100" fill="#e6f1fb" stroke="#185fa5" stroke-width="0.5"/>
          <text x="105" y="105" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#0c447c" font-weight="500">封底</text>
          <text x="105" y="122" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#0c447c">(x+3) × (y+6)</text>
          <text x="180" y="108" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#6b6a63">溝</text>
          <text x="180" y="120" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#6b6a63">10</text>
          <rect x="190" y="60" width="30" height="100" fill="#faeeda" stroke="#ba7517" stroke-width="0.5"/>
          <text x="205" y="105" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#7a5008" font-weight="500">書背</text>
          <text x="205" y="120" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#7a5008">z×(y+6)</text>
          <text x="230" y="108" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#6b6a63">溝</text>
          <text x="230" y="120" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#6b6a63">10</text>
          <rect x="240" y="60" width="130" height="100" fill="#e6f1fb" stroke="#185fa5" stroke-width="0.5"/>
          <text x="305" y="105" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#0c447c" font-weight="500">封面</text>
          <text x="305" y="122" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#0c447c">(x+3) × (y+6)</text>
          <text x="15" y="22" font-family="sans-serif" font-size="10" fill="#6b6a63">書皮（含四邊折入 20mm）</text>
          <text x="390" y="203" text-anchor="end" font-family="sans-serif" font-size="9" fill="#6b6a63">虛線 = 折入摺邊</text>
        </svg>
      </div>
    </div>
  </details>

  <details>
    <summary>公式說明</summary>
    <div class="content-panel">
      封面／封底 = <code>(x + 飄口) × (y + 2×飄口)</code><br>
      書背 = <code>z × (y + 2×飄口)</code><br>
      書皮寬 = <code>2(x + 飄口) + z + 2×溝 + 2×折入</code><br>
      書皮高 = <code>(y + 2×飄口) + 2×折入</code>
    </div>
  </details>

  <details>
    <summary>名詞說明</summary>
    <div class="content-panel">
      <strong style="color:var(--text);">飄口</strong>：硬紙板比書芯的天／地／口各多出的量，讓封面探出書芯保護書口。<br>
      <strong style="color:var(--text);">溝</strong>：書背板與封面板之間的縫，讓書能開闔翻動。<br>
      <strong style="color:var(--text);">折入</strong>：書皮四邊多留的量，用來包覆折進紙板背面收邊。
    </div>
  </details>

  <footer>
    公式參考傳統方背精裝規格<br>
    實際裁切請以工坊需求為準
  </footer>
</div>

<script>
  function calc() {
    const val = id => parseFloat(document.getElementById(id).value) || 0;
    const x = val('x'), y = val('y'), z = val('z');
    const p = val('piao'), g = val('gou'), f = val('fold');

    const boardW = x + p;
    const boardH = y + p * 2;
    const skinW  = 2 * (x + p) + z + 2 * g + 2 * f;
    const skinH  = (y + p * 2) + 2 * f;

    const fmt = (a, b) => `${a} × ${b} mm`;

    document.getElementById('r-cover').textContent = fmt(boardW, boardH);
    document.getElementById('r-spine').textContent = fmt(z, boardH);
    document.getElementById('r-skin').textContent  = fmt(skinW, skinH);
  }

  document.querySelectorAll('input').forEach(i => i.addEventListener('input', calc));
  calc();
</script>
</body>
</html>
