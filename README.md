<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Pixly — Image Converter</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet"/>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --ink: #1a1410;
      --cream: #f5f0e8;
      --warm: #e8dfd0;
      --accent: #c8572a;
      --accent2: #7a4f2e;
      --gold: #c9a84c;
      --shadow: rgba(26,20,16,0.12);
      --radius: 2px;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: 'DM Mono', monospace;
      background: var(--cream);
      color: var(--ink);
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* --- Grain overlay --- */
    body::before {
      content: '';
      position: fixed; inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 9999;
      opacity: 0.5;
    }

    /* --- Header --- */
    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 2rem 4rem;
      border-bottom: 1px solid rgba(26,20,16,0.12);
      position: relative;
    }

    .logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2rem;
      font-weight: 600;
      letter-spacing: -0.02em;
      color: var(--ink);
    }
    .logo span { color: var(--accent); font-style: italic; }

    .tagline {
      font-size: 0.7rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent2);
      opacity: 0.8;
    }

    /* --- Hero --- */
    .hero {
      text-align: center;
      padding: 5rem 2rem 3rem;
      position: relative;
    }

    .hero-eyebrow {
      font-size: 0.65rem;
      letter-spacing: 0.35em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 1.2rem;
      display: block;
    }

    .hero h1 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(3rem, 8vw, 6.5rem);
      font-weight: 300;
      line-height: 1.0;
      color: var(--ink);
      letter-spacing: -0.03em;
    }
    .hero h1 em {
      font-style: italic;
      color: var(--accent);
    }

    .hero-sub {
      margin-top: 1.5rem;
      font-size: 0.75rem;
      letter-spacing: 0.1em;
      color: var(--accent2);
      opacity: 0.8;
    }

    /* --- Decorative line --- */
    .divider {
      display: flex;
      align-items: center;
      gap: 1.5rem;
      margin: 3rem auto;
      max-width: 600px;
      padding: 0 2rem;
    }
    .divider::before, .divider::after {
      content: '';
      flex: 1;
      height: 1px;
      background: linear-gradient(to right, transparent, var(--accent2), transparent);
      opacity: 0.3;
    }
    .divider-icon {
      font-size: 0.9rem;
      color: var(--gold);
      opacity: 0.7;
    }

    /* --- Main Card --- */
    .converter-section {
      max-width: 860px;
      margin: 0 auto;
      padding: 0 2rem 6rem;
    }

    .card {
      background: #faf6ef;
      border: 1px solid rgba(26,20,16,0.1);
      border-radius: 4px;
      box-shadow: 0 4px 40px var(--shadow), 0 1px 0 rgba(255,255,255,0.6) inset;
      overflow: hidden;
    }

    .card-header {
      background: var(--ink);
      color: var(--cream);
      padding: 1.4rem 2rem;
      display: flex;
      align-items: center;
      gap: 1rem;
    }

    .card-header-dots {
      display: flex; gap: 6px;
    }
    .dot {
      width: 10px; height: 10px;
      border-radius: 50%;
      background: rgba(255,255,255,0.15);
    }
    .dot:nth-child(1) { background: #ff5f56; }
    .dot:nth-child(2) { background: #ffbd2e; }
    .dot:nth-child(3) { background: #27c93f; }

    .card-title {
      font-size: 0.7rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: rgba(245,240,232,0.6);
    }

    .card-body { padding: 2.5rem 2rem; }

    /* --- Drop zone --- */
    .dropzone {
      border: 2px dashed rgba(26,20,16,0.2);
      border-radius: 4px;
      padding: 3.5rem 2rem;
      text-align: center;
      cursor: pointer;
      transition: all 0.3s ease;
      position: relative;
      background: rgba(200,87,42,0.02);
    }
    .dropzone:hover, .dropzone.drag-over {
      border-color: var(--accent);
      background: rgba(200,87,42,0.05);
      transform: translateY(-2px);
      box-shadow: 0 8px 30px rgba(200,87,42,0.1);
    }

    .dropzone input[type="file"] {
      position: absolute; inset: 0;
      opacity: 0; cursor: pointer; width: 100%; height: 100%;
    }

    .drop-icon {
      font-size: 3rem;
      margin-bottom: 1rem;
      display: block;
      transition: transform 0.3s ease;
    }
    .dropzone:hover .drop-icon { transform: translateY(-4px) scale(1.05); }

    .drop-title {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.5rem;
      font-weight: 400;
      color: var(--ink);
      margin-bottom: 0.5rem;
    }
    .drop-sub {
      font-size: 0.68rem;
      letter-spacing: 0.1em;
      color: var(--accent2);
      opacity: 0.7;
    }

    /* --- Format selector --- */
    .format-row {
      display: flex;
      gap: 1rem;
      margin: 2rem 0;
    }

    .format-btn {
      flex: 1;
      padding: 1rem;
      border: 1.5px solid rgba(26,20,16,0.15);
      background: transparent;
      border-radius: 3px;
      cursor: pointer;
      font-family: 'DM Mono', monospace;
      font-size: 0.7rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--ink);
      transition: all 0.25s ease;
      position: relative;
      overflow: hidden;
    }
    .format-btn::after {
      content: '';
      position: absolute; inset: 0;
      background: var(--accent);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.3s ease;
      z-index: -1;
    }
    .format-btn:hover::after { transform: scaleX(1); }
    .format-btn:hover { color: var(--cream); border-color: var(--accent); }

    .format-btn.active {
      background: var(--ink);
      color: var(--cream);
      border-color: var(--ink);
    }
    .format-btn .btn-icon { font-size: 1.2rem; display: block; margin-bottom: 0.3rem; }

    /* --- JPG Quality --- */
    .quality-row {
      display: none;
      align-items: center;
      gap: 1.5rem;
      margin-bottom: 1.5rem;
      padding: 1rem 1.2rem;
      background: rgba(26,20,16,0.03);
      border-radius: 3px;
      border: 1px solid rgba(26,20,16,0.08);
    }
    .quality-row.visible { display: flex; }
    .quality-label {
      font-size: 0.65rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--accent2);
      white-space: nowrap;
    }
    input[type="range"] {
      flex: 1;
      -webkit-appearance: none;
      height: 3px;
      background: linear-gradient(to right, var(--accent) 0%, var(--accent) var(--val, 80%), rgba(26,20,16,0.15) var(--val, 80%));
      border-radius: 2px;
      outline: none;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      width: 16px; height: 16px;
      border-radius: 50%;
      background: var(--ink);
      border: 2px solid var(--cream);
      box-shadow: 0 0 0 2px var(--ink);
      cursor: pointer;
      transition: transform 0.2s;
    }
    input[type="range"]::-webkit-slider-thumb:hover { transform: scale(1.2); }
    .quality-val {
      font-size: 0.75rem;
      font-weight: 500;
      color: var(--accent);
      min-width: 2.5ch;
      text-align: right;
    }

    /* --- Convert button --- */
    .convert-btn {
      width: 100%;
      padding: 1.2rem 2rem;
      background: var(--accent);
      color: var(--cream);
      border: none;
      border-radius: 3px;
      font-family: 'DM Mono', monospace;
      font-size: 0.75rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      cursor: pointer;
      transition: all 0.3s ease;
      position: relative;
      overflow: hidden;
    }
    .convert-btn::before {
      content: '';
      position: absolute; inset: 0;
      background: var(--ink);
      transform: translateY(100%);
      transition: transform 0.3s ease;
    }
    .convert-btn:hover::before { transform: translateY(0); }
    .convert-btn span { position: relative; z-index: 1; }
    .convert-btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }
    .convert-btn:disabled::before { display: none; }

    /* --- Preview Grid --- */
    .preview-section {
      margin-top: 2.5rem;
      display: none;
    }
    .preview-section.visible { display: block; }

    .preview-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 1.2rem;
    }
    .preview-label {
      font-size: 0.65rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent2);
    }
    .clear-btn {
      font-family: 'DM Mono', monospace;
      font-size: 0.65rem;
      letter-spacing: 0.1em;
      background: none;
      border: 1px solid rgba(26,20,16,0.2);
      color: var(--ink);
      padding: 0.3rem 0.8rem;
      border-radius: 2px;
      cursor: pointer;
      transition: all 0.2s;
    }
    .clear-btn:hover { background: var(--ink); color: var(--cream); }

    .preview-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
      gap: 1rem;
    }

    .preview-item {
      border: 1px solid rgba(26,20,16,0.1);
      border-radius: 3px;
      overflow: hidden;
      background: white;
      box-shadow: 0 2px 12px var(--shadow);
      animation: slideUp 0.4s ease forwards;
      opacity: 0;
      transform: translateY(10px);
    }
    @keyframes slideUp {
      to { opacity: 1; transform: translateY(0); }
    }

    .preview-img-wrap {
      aspect-ratio: 1;
      overflow: hidden;
      background: var(--warm);
    }
    .preview-img-wrap img {
      width: 100%; height: 100%;
      object-fit: cover;
      transition: transform 0.4s ease;
    }
    .preview-item:hover .preview-img-wrap img { transform: scale(1.05); }

    .preview-info {
      padding: 0.6rem 0.7rem;
      border-top: 1px solid rgba(26,20,16,0.07);
    }
    .preview-name {
      font-size: 0.6rem;
      letter-spacing: 0.05em;
      color: var(--ink);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      margin-bottom: 0.2rem;
    }
    .preview-size {
      font-size: 0.55rem;
      color: var(--accent2);
      opacity: 0.7;
    }

    /* --- Output section --- */
    .output-section {
      margin-top: 2.5rem;
      display: none;
    }
    .output-section.visible { display: block; }

    .output-header {
      font-size: 0.65rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent2);
      margin-bottom: 1rem;
    }

    .output-list { display: flex; flex-direction: column; gap: 0.6rem; }

    .output-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0.9rem 1.1rem;
      background: rgba(26,20,16,0.03);
      border: 1px solid rgba(26,20,16,0.08);
      border-radius: 3px;
      animation: slideUp 0.35s ease forwards;
      opacity: 0;
    }

    .output-item-left {
      display: flex; align-items: center; gap: 0.8rem;
    }
    .output-badge {
      font-size: 0.6rem;
      letter-spacing: 0.15em;
      font-weight: 500;
      padding: 0.2rem 0.5rem;
      border-radius: 2px;
      text-transform: uppercase;
    }
    .badge-pdf { background: rgba(200,87,42,0.12); color: var(--accent); }
    .badge-jpg { background: rgba(122,79,46,0.12); color: var(--accent2); }

    .output-filename {
      font-size: 0.7rem;
      color: var(--ink);
    }

    .download-btn {
      font-family: 'DM Mono', monospace;
      font-size: 0.65rem;
      letter-spacing: 0.1em;
      background: var(--ink);
      color: var(--cream);
      border: none;
      padding: 0.45rem 1rem;
      border-radius: 2px;
      cursor: pointer;
      transition: all 0.2s;
      text-decoration: none;
      display: inline-block;
    }
    .download-btn:hover { background: var(--accent); }

    /* --- Status bar --- */
    .status-bar {
      display: none;
      align-items: center;
      gap: 0.8rem;
      margin-top: 1.5rem;
      padding: 0.9rem 1.2rem;
      background: rgba(39,201,63,0.07);
      border: 1px solid rgba(39,201,63,0.2);
      border-radius: 3px;
      font-size: 0.68rem;
      letter-spacing: 0.1em;
      color: #1a6b20;
    }
    .status-bar.visible { display: flex; }
    .status-bar.error {
      background: rgba(200,87,42,0.07);
      border-color: rgba(200,87,42,0.2);
      color: var(--accent);
    }

    /* --- Footer --- */
    footer {
      text-align: center;
      padding: 3rem 2rem;
      border-top: 1px solid rgba(26,20,16,0.08);
      font-size: 0.62rem;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent2);
      opacity: 0.6;
    }

    /* --- Responsive --- */
    @media (max-width: 600px) {
      header { padding: 1.5rem; }
      .hero { padding: 3rem 1.5rem 2rem; }
      .format-row { flex-direction: column; }
      .card-body { padding: 1.5rem 1.2rem; }
    }
  </style>
</head>
<body>

<header>
  <div class="logo">Pix<span>ly</span></div>
  <div class="tagline">Image Conversion Studio</div>
</header>

<section class="hero">
  <span class="hero-eyebrow">✦ Free · Fast · Private</span>
  <h1>Convert your<br/><em>images</em> instantly</h1>
  <p class="hero-sub">PNG · JPEG · WEBP · GIF → PDF or JPG &nbsp;·&nbsp; All processing done in your browser</p>
</section>

<div class="divider">
  <span class="divider-icon">◆</span>
</div>

<section class="converter-section">
  <div class="card">
    <div class="card-header">
      <div class="card-header-dots">
        <div class="dot"></div><div class="dot"></div><div class="dot"></div>
      </div>
      <span class="card-title">/ converter.app</span>
    </div>
    <div class="card-body">

      <!-- Drop Zone -->
      <div class="dropzone" id="dropzone">
        <input type="file" id="fileInput" multiple accept="image/*" />
        <span class="drop-icon">🖼</span>
        <div class="drop-title">Drop images here</div>
        <div class="drop-sub">or click to browse &nbsp;·&nbsp; PNG, JPG, WEBP, GIF, BMP</div>
      </div>

      <!-- Format select -->
      <div class="format-row">
        <button class="format-btn active" id="btn-pdf" onclick="setFormat('pdf')">
          <span class="btn-icon">📄</span>
          PDF
        </button>
        <button class="format-btn" id="btn-jpg" onclick="setFormat('jpg')">
          <span class="btn-icon">🖼</span>
          JPG
        </button>
      </div>

      <!-- JPG Quality -->
      <div class="quality-row" id="quality-row">
        <span class="quality-label">Quality</span>
        <input type="range" id="quality" min="10" max="100" value="90"
               oninput="updateQuality(this.value)" style="--val:90%"/>
        <span class="quality-val" id="quality-val">90</span>
      </div>

      <!-- Convert Button -->
      <button class="convert-btn" id="convertBtn" onclick="convert()" disabled>
        <span id="btnText">Select images to begin</span>
      </button>

      <!-- Status -->
      <div class="status-bar" id="statusBar"></div>

      <!-- Preview -->
      <div class="preview-section" id="previewSection">
        <div class="preview-header">
          <span class="preview-label">Selected images</span>
          <button class="clear-btn" onclick="clearAll()">Clear all</button>
        </div>
        <div class="preview-grid" id="previewGrid"></div>
      </div>

      <!-- Output -->
      <div class="output-section" id="outputSection">
        <div class="output-header">✦ Converted files</div>
        <div class="output-list" id="outputList"></div>
      </div>

    </div>
  </div>
</section>

<footer>Pixly &nbsp;·&nbsp; All files processed locally &nbsp;·&nbsp; Nothing uploaded to servers</footer>

<script>
  let selectedFiles = [];
  let currentFormat = 'pdf';

  // --- Drag & Drop ---
  const dz = document.getElementById('dropzone');
  dz.addEventListener('dragover', e => { e.preventDefault(); dz.classList.add('drag-over'); });
  dz.addEventListener('dragleave', () => dz.classList.remove('drag-over'));
  dz.addEventListener('drop', e => {
    e.preventDefault();
    dz.classList.remove('drag-over');
    handleFiles([...e.dataTransfer.files].filter(f => f.type.startsWith('image/')));
  });
  document.getElementById('fileInput').addEventListener('change', e => {
    handleFiles([...e.target.files]);
  });

  function handleFiles(files) {
    if (!files.length) return;
    selectedFiles = [...selectedFiles, ...files];
    renderPreviews();
    updateBtn();
    // hide old output
    document.getElementById('outputSection').classList.remove('visible');
    document.getElementById('statusBar').classList.remove('visible');
  }

  function renderPreviews() {
    const grid = document.getElementById('previewGrid');
    grid.innerHTML = '';
    selectedFiles.forEach((f, i) => {
      const url = URL.createObjectURL(f);
      const item = document.createElement('div');
      item.className = 'preview-item';
      item.style.animationDelay = `${i * 0.05}s`;
      item.innerHTML = `
        <div class="preview-img-wrap"><img src="${url}" alt="${f.name}"/></div>
        <div class="preview-info">
          <div class="preview-name">${f.name}</div>
          <div class="preview-size">${(f.size/1024).toFixed(1)} KB</div>
        </div>`;
      grid.appendChild(item);
    });
    document.getElementById('previewSection').classList.add('visible');
  }

  function clearAll() {
    selectedFiles = [];
    document.getElementById('previewGrid').innerHTML = '';
    document.getElementById('previewSection').classList.remove('visible');
    document.getElementById('outputSection').classList.remove('visible');
    document.getElementById('statusBar').classList.remove('visible');
    document.getElementById('fileInput').value = '';
    updateBtn();
  }

  function setFormat(fmt) {
    currentFormat = fmt;
    document.getElementById('btn-pdf').classList.toggle('active', fmt === 'pdf');
    document.getElementById('btn-jpg').classList.toggle('active', fmt === 'jpg');
    document.getElementById('quality-row').classList.toggle('visible', fmt === 'jpg');
    updateBtn();
  }

  function updateQuality(val) {
    document.getElementById('quality-val').textContent = val;
    const pct = val + '%';
    document.getElementById('quality').style.setProperty('--val', pct);
  }

  function updateBtn() {
    const btn = document.getElementById('convertBtn');
    const txt = document.getElementById('btnText');
    if (!selectedFiles.length) {
      btn.disabled = true;
      txt.textContent = 'Select images to begin';
    } else {
      btn.disabled = false;
      txt.textContent = `Convert ${selectedFiles.length} image${selectedFiles.length > 1 ? 's' : ''} to ${currentFormat.toUpperCase()}`;
    }
  }

  function showStatus(msg, isError = false) {
    const bar = document.getElementById('statusBar');
    bar.textContent = (isError ? '✕  ' : '✓  ') + msg;
    bar.className = 'status-bar visible' + (isError ? ' error' : '');
  }

  // --- CONVERSION ---
  async function convert() {
    if (!selectedFiles.length) return;
    const btn = document.getElementById('convertBtn');
    const txt = document.getElementById('btnText');
    btn.disabled = true;
    txt.textContent = 'Converting…';

    const outputList = document.getElementById('outputList');
    outputList.innerHTML = '';

    try {
      if (currentFormat === 'pdf') {
        await convertToPDF();
      } else {
        await convertToJPG();
      }
      document.getElementById('outputSection').classList.add('visible');
    } catch(err) {
      showStatus('Conversion failed: ' + err.message, true);
    }

    btn.disabled = false;
    updateBtn();
  }

  async function convertToPDF() {
    const { jsPDF } = window.jspdf;

    // All images → ONE single PDF, each image on its own page
    let doc = null;

    for (let i = 0; i < selectedFiles.length; i++) {
      const file = selectedFiles[i];
      const dataUrl = await fileToDataUrl(file);
      const img = await loadImage(dataUrl);
      const w = img.naturalWidth, h = img.naturalHeight;
      const orientation = w >= h ? 'l' : 'p';

      if (i === 0) {
        // Create the doc with the first image's dimensions
        doc = new jsPDF({ orientation, unit: 'px', format: [w, h], compress: true });
      } else {
        // Add a new page sized to this image
        doc.addPage([w, h], orientation);
      }

      doc.addImage(dataUrl, 'JPEG', 0, 0, w, h);
    }

    const blob = doc.output('blob');
    const outName = 'converted_images.pdf';
    renderOutputItems([{ blob, name: outName }], 'pdf');
    showStatus(`${selectedFiles.length} image${selectedFiles.length > 1 ? 's' : ''} merged into one PDF — ready to download.`);
  }

  async function convertToJPG() {
    const quality = parseInt(document.getElementById('quality').value) / 100;
    const results = [];
    for (const file of selectedFiles) {
      const dataUrl = await fileToDataUrl(file);
      const img = await loadImage(dataUrl);
      const canvas = document.createElement('canvas');
      canvas.width = img.naturalWidth;
      canvas.height = img.naturalHeight;
      const ctx = canvas.getContext('2d');
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.drawImage(img, 0, 0);
      const jpegDataUrl = canvas.toDataURL('image/jpeg', quality);
      const blob = dataUrlToBlob(jpegDataUrl);
      const outName = file.name.replace(/\.[^.]+$/, '') + '.jpg';
      results.push({ blob, name: outName });
    }
    renderOutputItems(results, 'jpg');
    showStatus(`${results.length} JPG file${results.length > 1 ? 's' : ''} ready for download.`);
  }

  function renderOutputItems(results, format) {
    const list = document.getElementById('outputList');
    results.forEach((r, i) => {
      const url = URL.createObjectURL(r.blob);
      const item = document.createElement('div');
      item.className = 'output-item';
      item.style.animationDelay = `${i * 0.07}s`;
      item.innerHTML = `
        <div class="output-item-left">
          <span class="output-badge badge-${format}">${format.toUpperCase()}</span>
          <span class="output-filename">${r.name}</span>
        </div>
        <a class="download-btn" href="${url}" download="${r.name}">↓ Download</a>`;
      list.appendChild(item);
    });
  }

  // --- Helpers ---
  function fileToDataUrl(file) {
    return new Promise((res, rej) => {
      const r = new FileReader();
      r.onload = () => res(r.result);
      r.onerror = rej;
      r.readAsDataURL(file);
    });
  }

  function loadImage(src) {
    return new Promise((res, rej) => {
      const img = new Image();
      img.onload = () => res(img);
      img.onerror = rej;
      img.src = src;
    });
  }

  function dataUrlToBlob(dataUrl) {
    const [header, data] = dataUrl.split(',');
    const mime = header.match(/:(.*?);/)[1];
    const bin = atob(data);
    const arr = new Uint8Array(bin.length);
    for (let i = 0; i < bin.length; i++) arr[i] = bin.charCodeAt(i);
    return new Blob([arr], { type: mime });
  }
</script>
</body>
</html># sumit__11
