<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MENU UTAMA — Penyimpanan & Pencarian File per Tahun</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
  <script>
    if (window.pdfjsLib) {
      pdfjsLib.GlobalWorkerOptions.workerSrc =
        "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";
    }
  </script>
  <style>
    :root {
      --bg-a: #0a2826;
      --bg-b: #123b38;
      --panel: rgba(12, 42, 40, 0.86);
      --panel-2: rgba(18, 56, 53, 0.82);
      --border: rgba(134, 239, 172, 0.22);
      --text: #ecfdf5;
      --muted: #99c2b6;
      --accent: #0d9488;
      --accent-hover: #14b8a6;
      --danger: #be123c;
      --ok: #059669;
    }

    body[data-theme="dark"] {
      --bg-a: #0c1219;
      --bg-b: #162230;
      --panel: rgba(17, 26, 37, 0.88);
      --panel-2: rgba(24, 37, 52, 0.84);
      --border: rgba(148, 163, 184, 0.24);
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #2563eb;
      --accent-hover: #3b82f6;
    }

    body[data-theme="pink"] {
      --bg-a: #381226;
      --bg-b: #571c3b;
      --panel: rgba(63, 20, 43, 0.88);
      --panel-2: rgba(84, 28, 57, 0.84);
      --border: rgba(244, 114, 182, 0.28);
      --text: #fdf2f8;
      --muted: #f5b8d8;
      --accent: #db2777;
      --accent-hover: #ec4899;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: "Segoe UI", Roboto, Arial, sans-serif;
      color: var(--text);
      min-height: 100vh;
      background:
        radial-gradient(circle at 78% 36%, rgba(20, 184, 166, 0.22), transparent 45%),
        linear-gradient(135deg, var(--bg-a), var(--bg-b));
      display: flex;
      flex-direction: column;
    }

    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 10px 18px;
      background: rgba(7, 24, 23, 0.78);
      border-bottom: 1px solid var(--border);
    }

    .topbar-left { font-size: 13px; color: var(--muted); }
    .topbar-left strong { color: var(--text); }

    .theme-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .theme-btn {
      padding: 5px 12px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--text);
      font-size: 12px;
      cursor: pointer;
    }

    .theme-btn.active {
      background: var(--accent);
      border-color: #99f6e4;
      color: #fff;
      font-weight: 600;
    }

    .color-box {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 3px 9px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--panel-2);
      font-size: 12px;
    }

    .color-box input[type="color"] {
      width: 24px;
      height: 20px;
      border: none;
      background: transparent;
      cursor: pointer;
    }

    .shell {
      display: grid;
      grid-template-columns: 230px 1fr;
      flex: 1;
      min-height: calc(100vh - 52px);
    }

    .sidebar {
      background: rgba(7, 25, 24, 0.72);
      border-right: 1px solid var(--border);
      padding: 16px 12px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 16px;
    }

    .menu-heading {
      font-size: 15px;
      font-weight: 800;
      letter-spacing: 0.5px;
      padding: 0 6px 10px;
      border-bottom: 1px solid var(--border);
      margin-bottom: 10px;
    }

    .menu-sub {
      font-size: 11px;
      color: var(--muted);
      padding: 0 6px 10px;
    }

    .nav-list { display: flex; flex-direction: column; gap: 7px; }

    .nav-item {
      width: 100%;
      text-align: left;
      padding: 10px 13px;
      border-radius: 7px;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--text);
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      transition: 0.14s ease;
    }

    .nav-item:hover { border-color: rgba(255, 255, 255, 0.35); }

    .nav-item.active {
      background: var(--accent);
      border-color: #99f6e4;
      color: #fff;
      font-weight: 700;
    }

    .sidebar-actions { display: flex; flex-direction: column; gap: 8px; }

    .btn-gs {
      width: 100%;
      padding: 10px 12px;
      border-radius: 7px;
      border: 1px solid rgba(110, 231, 183, 0.45);
      background: rgba(6, 95, 70, 0.55);
      color: #ecfdf5;
      font-size: 12.5px;
      font-weight: 600;
      cursor: pointer;
    }

    .btn-exit {
      width: 100%;
      padding: 10px 12px;
      border-radius: 7px;
      border: 1px solid rgba(251, 113, 133, 0.45);
      background: rgba(159, 18, 57, 0.45);
      color: #ffe4e6;
      font-size: 12.5px;
      font-weight: 600;
      cursor: pointer;
    }

    .main-area {
      padding: 18px 20px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      overflow-y: auto;
    }

    .panel {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px 18px;
    }

    .panel-title { font-size: 17px; font-weight: 700; }
    .panel-desc { font-size: 12px; color: var(--muted); margin-top: 2px; margin-bottom: 14px; }

    .grid-cols {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(195px, 1fr));
      gap: 12px;
      margin-bottom: 12px;
    }

    label {
      display: block;
      font-size: 11px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.4px;
      color: var(--muted);
      margin-bottom: 5px;
    }

    input, select, textarea {
      width: 100%;
      padding: 8px 10px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: rgba(6, 20, 19, 0.8);
      color: var(--text);
      font-size: 13px;
    }

    textarea { min-height: 60px; resize: vertical; }

    .btn {
      padding: 8px 13px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      text-decoration: none;
    }

    .btn-primary { background: var(--accent); border-color: #99f6e4; color: #fff; }
    .btn-ok { background: var(--ok); border-color: #6ee7b7; color: #fff; }
    .btn-danger { background: var(--danger); border-color: #fda4af; color: #fff; }

    .year-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 12px;
    }

    .yr-chip {
      padding: 4px 11px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--text);
      font-size: 12px;
      cursor: pointer;
    }

    .yr-chip.active {
      background: var(--accent);
      border-color: #99f6e4;
      color: #fff;
      font-weight: 700;
    }

    .table-wrap { overflow-x: auto; }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 12.5px;
    }

    th, td {
      padding: 9px 10px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      text-align: left;
      vertical-align: top;
    }

    th {
      background: rgba(7, 24, 23, 0.92);
      color: #a7f3d0;
      font-size: 11px;
      text-transform: uppercase;
    }

    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(13, 148, 136, 0.25);
      border: 1px solid rgba(153, 246, 228, 0.35);
      font-size: 11px;
      font-weight: 600;
    }

    .file-viewer {
      margin-top: 14px;
      padding: 12px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: rgba(5, 17, 16, 0.88);
    }

    .file-viewer-bar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      margin-bottom: 10px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
    }

    .pdf-frame {
      width: 100%;
      height: 500px;
      border: 1px solid var(--border);
      border-radius: 6px;
      background: #091212;
    }

    .img-preview {
      max-width: 100%;
      max-height: 500px;
      display: block;
      margin: 0 auto;
      border-radius: 6px;
    }

    .alert-bar {
      padding: 10px 14px;
      border-radius: 7px;
      background: rgba(159, 18, 57, 0.42);
      border: 1px solid rgba(251, 113, 133, 0.45);
      color: #ffe4e6;
      font-size: 12px;
      font-weight: 600;
    }

    .muted { font-size: 12px; color: var(--muted); }
    .hidden { display: none !important; }

    @media (max-width: 820px) {
      .shell { grid-template-columns: 1fr; }
      .sidebar { border-right: none; border-bottom: 1px solid var(--border); }
    }
  </style>
</head>
<body>
  <div class="topbar">
    <div class="topbar-left">
      <strong>Sistem Penyimpanan Dokumen</strong> • Pencarian per Tahun &amp; Pratinjau File
    </div>
    <div class="theme-controls">
      <button type="button" class="theme-btn active" data-theme="default" onclick="setThemeMode('default')">○ Warna Dasar</button>
      <button type="button" class="theme-btn" data-theme="dark" onclick="setThemeMode('dark')">○ Gelap</button>
      <button type="button" class="theme-btn" data-theme="pink" onclick="setThemeMode('pink')">○ Merah Muda</button>
      <div class="color-box">
        <span>Warna</span>
        <input type="color" id="customBgColor" value="#1e1b8a" onchange="setCustomThemeColor(this.value)" />
      </div>
    </div>
  </div>

  <div class="shell">
    <aside class="sidebar">
      <div>
        <div class="menu-heading">MENU UTAMA</div>
        <div class="menu-sub" id="sidebarMeta">Arsip Dokumen • Tahun 2016–2026</div>
        <div class="nav-list">
          <button type="button" class="nav-item active" data-tab="jurnal" onclick="selectTab('jurnal')">1. Jurnal</button>
          <button type="button" class="nav-item" data-tab="tabrek" onclick="selectTab('tabrek')">2. Tabrek</button>
          <button type="button" class="nav-item" data-tab="posting" onclick="selectTab('posting')">3. Posting</button>
          <button type="button" class="nav-item" data-tab="report" onclick="selectTab('report')">4. Repotr</button>
          <button type="button" class="nav-item" data-tab="utility" onclick="selectTab('utility')">5. Utility</button>
          <button type="button" class="nav-item" data-tab="setup" onclick="selectTab('setup')">6. Setup</button>
        </div>
      </div>

      <div class="sidebar-actions">
        <button type="button" class="btn-gs" onclick="openSheetLink()">▤ Buka Google Sheet ↗</button>
        <button type="button" class="btn-exit" onclick="exitSession()">7. Quit</button>
      </div>
    </aside>

    <main class="main-area">
      <!-- 1. JURNAL: Simpan File Otomatis No. Ref/Invoice & Pencarian Sesuai Tahun -->
      <section id="tab-jurnal" class="tab-view">
        <div class="panel">
          <div class="panel-title">1. Penyimpanan File Dokumen (Otomatis No. Ref / No. Invoice)</div>
          <div class="panel-desc">Pilih file PDF atau gambar—No. Ref / No. Invoice, Tahun, dan Tanggal akan terisi otomatis tanpa mengetik manual.</div>

          <form id="docUploadForm" onsubmit="saveFileRecord(event)">
            <div class="grid-cols">
              <div>
                <label>Pilih File (PDF / Gambar) *</label>
                <input type="file" id="fileInput" accept=".pdf,.png,.jpg,.jpeg,.webp" required />
              </div>
              <div>
                <label>No. Ref / No. Invoice (Otomatis)</label>
                <input type="text" id="docNumber" placeholder="Terisi otomatis dari file..." required />
              </div>
              <div>
                <label>Tahun (Otomatis)</label>
                <select id="docYear" required></select>
              </div>
              <div>
                <label>Tanggal (Otomatis)</label>
                <input type="date" id="docDate" required />
              </div>
              <div>
                <label>Kategori</label>
                <select id="docCategory">
                  <option value="Invoice">Invoice</option>
                  <option value="Surat Reminder">Surat Reminder</option>
                  <option value="Faktur Pajak">Faktur Pajak</option>
                  <option value="Outstanding">List Outstanding</option>
                  <option value="Lainnya">Lainnya</option>
                </select>
              </div>
            </div>

            <div class="grid-cols">
              <div style="grid-column: 1 / -1;">
                <label>Keterangan / Catatan</label>
                <textarea id="docNotes" placeholder="Keterangan dokumen..."></textarea>
              </div>
            </div>

            <div style="display:flex; gap:8px; justify-content:flex-end;">
              <button type="reset" class="btn" onclick="resetAutoStatus()">Bersihkan</button>
              <button type="submit" class="btn btn-primary">Simpan File</button>
            </div>
          </form>
          <div id="autoDetectStatus" class="muted" style="margin-top:8px;">Menunggu file dipilih...</div>
        </div>

        <div class="panel">
          <div class="panel-title">Pencarian File Sesuai Tahun &amp; Lihat File</div>
          <div class="panel-desc">Klik tahun atau gunakan kolom pencarian untuk menyaring file dan membukanya langsung.</div>

          <div class="year-row" id="yearFilterChips"></div>

          <div class="grid-cols">
            <div>
              <label>Filter Tahun</label>
              <select id="filterYearSelect" onchange="syncYearFilter()">
                <option value="">Semua Tahun</option>
              </select>
            </div>
            <div>
              <label>Cari No. Ref / No. Invoice / Nama File</label>
              <input type="text" id="filterTextInput" placeholder="Ketik nomor atau kata kunci..." oninput="renderDocsTable()" />
            </div>
            <div style="display:flex; align-items:flex-end;">
              <button type="button" class="btn" style="width:100%; justify-content:center;" onclick="clearSearch()">Reset Filter</button>
            </div>
          </div>

          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Tahun</th>
                  <th>Tanggal</th>
                  <th>No. Ref / No. Invoice</th>
                  <th>Kategori</th>
                  <th>Nama File</th>
                  <th>Keterangan</th>
                  <th>Aksi</th>
                </tr>
              </thead>
              <tbody id="docsTableBody"></tbody>
            </table>
          </div>

          <div id="viewerBox" class="file-viewer hidden">
            <div class="file-viewer-bar">
              <div>
                <strong id="viewerTitle">Pratinjau Dokumen</strong>
                <div class="muted" id="viewerInfo"></div>
              </div>
              <div style="display:flex; gap:8px;">
                <a id="viewerDownloadLink" class="btn btn-ok" download>Unduh File</a>
                <button type="button" class="btn btn-danger" onclick="closeViewerBox()">Tutup</button>
              </div>
            </div>
            <div id="viewerStage"></div>
          </div>
        </div>
      </section>

      <!-- 2. TABREK -->
      <section id="tab-tabrek" class="tab-view hidden">
        <div class="panel">
          <div class="panel-title">2. Tabrek — Rekap Dokumen per Tahun</div>
          <div class="panel-desc">Ringkasan jumlah file tersimpan pada setiap tahun.</div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Tahun</th>
                  <th>Jumlah File</th>
                  <th>Aksi</th>
                </tr>
              </thead>
              <tbody id="tabrekBody"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 3. POSTING -->
      <section id="tab-posting" class="tab-view hidden">
        <div class="panel">
          <div class="panel-title">3. Posting Dokumen</div>
          <div class="panel-desc">Tandai dokumen yang sudah diperiksa/diposting.</div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Tahun</th>
                  <th>No. Ref / No. Invoice</th>
                  <th>Nama File</th>
                  <th>Status</th>
                  <th>Aksi</th>
                </tr>
              </thead>
              <tbody id="postingBody"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 4. REPORT -->
      <section id="tab-report" class="tab-view hidden">
        <div class="panel">
          <div class="panel-title">4. Repotr / Ekspor Daftar File</div>
          <div class="panel-desc">Unduh daftar metadata arsip dalam format CSV (UTF-8 BOM untuk Excel) atau JSON.</div>
          <div style="display:flex; gap:10px; flex-wrap:wrap;">
            <button type="button" class="btn btn-primary" onclick="exportCsvBom()">Export CSV (Excel UTF-8 BOM)</button>
            <button type="button" class="btn" onclick="exportJsonBackup()">Export JSON</button>
          </div>
        </div>
      </section>

      <!-- 5. UTILITY -->
      <section id="tab-utility" class="tab-view hidden">
        <div class="panel">
          <div class="panel-title">5. Utility Penyimpanan</div>
          <div class="panel-desc" id="utilitySummary">Memeriksa kapasitas penyimpanan...</div>
          <button type="button" class="btn btn-danger" onclick="wipeAllFiles()">Hapus Semua File Tersimpan</button>
        </div>
      </section>

      <!-- 6. SETUP -->
      <section id="tab-setup" class="tab-view hidden">
        <div class="panel">
          <div class="panel-title">6. Setup</div>
          <div class="panel-desc">Atur tautan Google Sheet dan label identitas pada menu.</div>
          <div class="grid-cols">
            <div>
              <label>Label Identitas Menu</label>
              <input type="text" id="cfgLabel" value="Arsip Dokumen • Tahun 2016–2026" />
            </div>
            <div>
              <label>URL Google Sheet</label>
              <input type="url" id="cfgSheet" placeholder="https://docs.google.com/spreadsheets/d/..." />
            </div>
          </div>
          <button type="button" class="btn btn-primary" onclick="saveConfig()">Simpan Setup</button>
        </div>
      </section>

      <div class="alert-bar" id="statusBar">
        Siap • Penyimpanan IndexedDB aktif • No. Ref / No. Invoice otomatis terisi saat file dipilih.
      </div>
    </main>
  </div>

  <script>
    const DB_NAME = "PenyimpananFileMenuUtama_v1";
    const STORE_NAME = "files";
    const THEME_KEY = "menu_utama_theme_v1";
    const CFG_KEY = "menu_utama_cfg_v1";
    const YEARS = ["2026", "2025", "2024", "2023", "2022", "2021", "2020", "2019", "2018", "2017", "2016"];

    const REF_PATTERNS = [
      /\b\d{4,6}\/[A-Z]{2,5}\/[A-Z]{2,5}\/\d{1,2}\/\d{4}\b/i,
      /\b\d{2,6}\/[A-Z]{2,4}\/[A-Z]{2,4}\/[A-Z]{2,4}\/[A-Z]{2,4}\/[IVX]+\/\d{4}\b/i,
      /\b(?:INV|INVOICE|REF|NO\.?\s*FAKTUR)[\s:.-]*([A-Z0-9\/.-]{5,30})\b/i,
      /\b\d{17}\b/
    ];

    let db;
    let records = [];
    let currentUrl = null;

    function initDb() {
      return new Promise((resolve, reject) => {
        const req = indexedDB.open(DB_NAME, 1);
        req.onupgradeneeded = (e) => {
          const d = e.target.result;
          if (!d.objectStoreNames.contains(STORE_NAME)) {
            const store = d.createObjectStore(STORE_NAME, { keyPath: "id" });
            store.createIndex("year", "year", { unique: false });
          }
        };
        req.onsuccess = (e) => resolve(e.target.result);
        req.onerror = (e) => reject(e.target.error);
      });
    }

    function fetchAllRecords() {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readonly");
        const req = tx.objectStore(STORE_NAME).getAll();
        req.onsuccess = () => resolve(req.result || []);
        req.onerror = () => reject(req.error);
      });
    }

    function putRecord(rec) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readwrite");
        const req = tx.objectStore(STORE_NAME).put(rec);
        req.onsuccess = () => resolve();
        req.onerror = () => reject(req.error);
      });
    }

    function deleteRecord(id) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readwrite");
        const req = tx.objectStore(STORE_NAME).delete(id);
        req.onsuccess = () => resolve();
        req.onerror = () => reject(req.error);
      });
    }

    function clearStore() {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readwrite");
        const req = tx.objectStore(STORE_NAME).clear();
        req.onsuccess = () => resolve();
        req.onerror = () => reject(req.error);
      });
    }

    function setupYearDropdownsAndChips() {
      const docYear = document.getElementById("docYear");
      const filterYear = document.getElementById("filterYearSelect");
      const chips = document.getElementById("yearFilterChips");

      docYear.innerHTML = YEARS.map(y => `<option value="${y}">${y}</option>`).join("");
      filterYear.innerHTML = `<option value="">Semua Tahun</option>` + YEARS.map(y => `<option value="${y}">${y}</option>`).join("");
      chips.innerHTML =
        `<button type="button" class="yr-chip active" data-yr="" onclick="pickYearChip('')">Semua Tahun</button>` +
        YEARS.map(y => `<button type="button" class="yr-chip" data-yr="${y}" onclick="pickYearChip('${y}')">${y}</button>`).join("");

      document.getElementById("docDate").value = new Date().toISOString().slice(0, 10);
    }

    async function readPdfText(file) {
      if (!window.pdfjsLib) return "";
      const buf = await file.arrayBuffer();
      const pdf = await pdfjsLib.getDocument({ data: buf }).promise;
      const pages = Math.min(pdf.numPages, 3);
      let out = "";
      for (let i = 1; i <= pages; i++) {
        const page = await pdf.getPage(i);
        const content = await page.getTextContent();
        out += " " + content.items.map(it => it.str).join(" ");
      }
      return out;
    }

    function parseRefNumber(text, fileName) {
      const candidates = [text || "", fileName.replace(/[_-]+/g, " ")];
      for (const src of candidates) {
        for (const pat of REF_PATTERNS) {
          const m = src.match(pat);
          if (m) return (m[1] || m[0]).trim();
        }
      }
      return fileName.replace(/\.[^/.]+$/, "").replace(/[_-]+/g, " ").trim() || ("REF-" + Date.now());
    }

    function parseDateAndYear(text, fileName) {
      const all = `${text || ""} ${fileName || ""}`;
      let iso = "";
      let yr = "";

      const dmy = all.match(/\b(0[1-9]|[12]\d|3[01])[\/\-](0[1-9]|1[0-2])[\/\-](201[6-9]|202[0-6])\b/);
      if (dmy) {
        iso = `${dmy[3]}-${dmy[2]}-${dmy[1]}`;
        yr = dmy[3];
      }

      if (!iso) {
        const ymd = all.match(/\b(201[6-9]|202[0-6])[\/\-](0[1-9]|1[0-2])[\/\-](0[1-9]|[12]\d|3[01])\b/);
        if (ymd) {
          iso = `${ymd[1]}-${ymd[2]}-${ymd[3]}`;
          yr = ymd[1];
        }
      }

      if (!yr) {
        const ym = all.match(/\b(201[6-9]|202[0-6])\b/);
        if (ym) yr = ym[1];
      }

      return { iso, yr };
    }

    function parseCategory(text, fileName) {
      const s = `${text || ""} ${fileName || ""}`.toLowerCase();
      if (s.includes("reminder") || s.includes("rmd")) return "Surat Reminder";
      if (s.includes("faktur pajak") || s.includes("ppn")) return "Faktur Pajak";
      if (s.includes("outstanding")) return "Outstanding";
      if (s.includes("invoice") || s.includes("utl") || s.includes("tagihan")) return "Invoice";
      return "Lainnya";
    }

    async function handleFileSelected(e) {
      const file = e.target.files && e.target.files[0];
      if (!file) return;

      const statusEl = document.getElementById("autoDetectStatus");
      statusEl.textContent = `Membaca "${file.name}" secara otomatis...`;

      let pdfText = "";
      if (file.type === "application/pdf" || file.name.toLowerCase().endsWith(".pdf")) {
        try {
          pdfText = await readPdfText(file);
        } catch (_) {
          pdfText = "";
        }
      }

      const refNo = parseRefNumber(pdfText, file.name);
      const { iso, yr } = parseDateAndYear(pdfText, file.name);
      const cat = parseCategory(pdfText, file.name);

      document.getElementById("docNumber").value = refNo;
      if (yr) document.getElementById("docYear").value = yr;
      if (iso) document.getElementById("docDate").value = iso;
      document.getElementById("docCategory").value = cat;
      if (!document.getElementById("docNotes").value.trim()) {
        document.getElementById("docNotes").value = `File: ${file.name}`;
      }

      statusEl.textContent = `Otomatis terdeteksi → No: ${refNo} | Tahun: ${yr || document.getElementById("docYear").value} | Kategori: ${cat}`;
    }

    function resetAutoStatus() {
      document.getElementById("autoDetectStatus").textContent = "Menunggu file dipilih...";
    }

    async function saveFileRecord(e) {
      e.preventDefault();
      const file = document.getElementById("fileInput").files[0];
      if (!file) return;

      const rec = {
        id: "f_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
        docNumber: document.getElementById("docNumber").value.trim(),
        year: document.getElementById("docYear").value,
        date: document.getElementById("docDate").value,
        category: document.getElementById("docCategory").value,
        notes: document.getElementById("docNotes").value.trim(),
        fileName: file.name,
        fileType: file.type || "application/octet-stream",
        fileSize: file.size,
        blob: file,
        posted: false
      };

      await putRecord(rec);
      records = await fetchAllRecords();
      document.getElementById("docUploadForm").reset();
      document.getElementById("docDate").value = new Date().toISOString().slice(0, 10);
      document.getElementById("autoDetectStatus").textContent = `Tersimpan: ${rec.docNumber} (${rec.year})`;
      renderDocsTable();
      updateBar(`File "${rec.fileName}" (${rec.docNumber}) tersimpan ke tahun ${rec.year}.`);
    }

    function pickYearChip(yr) {
      document.getElementById("filterYearSelect").value = yr;
      highlightChip(yr);
      renderDocsTable();
    }

    function syncYearFilter() {
      highlightChip(document.getElementById("filterYearSelect").value);
      renderDocsTable();
    }

    function highlightChip(yr) {
      document.querySelectorAll(".yr-chip").forEach(b => b.classList.toggle("active", b.dataset.yr === yr));
    }

    function clearSearch() {
      document.getElementById("filterYearSelect").value = "";
      document.getElementById("filterTextInput").value = "";
      highlightChip("");
      renderDocsTable();
    }

    function renderDocsTable() {
      const yr = document.getElementById("filterYearSelect").value;
      const kw = (document.getElementById("filterTextInput").value || "").toLowerCase().trim();

      const filtered = records
        .filter(r => {
          if (yr && String(r.year) !== String(yr)) return false;
          if (kw) {
            const hay = `${r.year} ${r.date} ${r.docNumber} ${r.category} ${r.fileName} ${r.notes}`.toLowerCase();
            if (!hay.includes(kw)) return false;
          }
          return true;
        })
        .sort((a, b) => (b.date || "").localeCompare(a.date || ""));

      const tbody = document.getElementById("docsTableBody");
      if (!filtered.length) {
        tbody.innerHTML = `<tr><td colspan="7" style="text-align:center; color:var(--muted); padding:20px;">Belum ada file yang sesuai pencarian tahun/kata kunci.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered.map(r => `
        <tr>
          <td><span class="badge">${esc(r.year)}</span></td>
          <td>${esc(r.date)}</td>
          <td><strong>${esc(r.docNumber)}</strong></td>
          <td>${esc(r.category)}</td>
          <td>${esc(r.fileName)}</td>
          <td>${esc(r.notes || "-")}</td>
          <td style="white-space:nowrap;">
            <button type="button" class="btn btn-primary" onclick="viewStoredFile('${r.id}')">Lihat File</button>
            <button type="button" class="btn btn-danger" onclick="removeStoredFile('${r.id}')">Hapus</button>
          </td>
        </tr>
      `).join("");
    }

    function viewStoredFile(id) {
      const rec = records.find(x => x.id === id);
      if (!rec || !rec.blob) return;

      if (currentUrl) URL.revokeObjectURL(currentUrl);
      currentUrl = URL.createObjectURL(rec.blob);

      document.getElementById("viewerTitle").textContent = `${rec.docNumber} — ${rec.fileName}`;
      document.getElementById("viewerInfo").textContent = `Tahun: ${rec.year} | Tanggal: ${rec.date} | Kategori: ${rec.category}`;

      const dl = document.getElementById("viewerDownloadLink");
      dl.href = currentUrl;
      dl.download = rec.fileName;

      const stage = document.getElementById("viewerStage");
      if (rec.fileType.includes("pdf") || rec.fileName.toLowerCase().endsWith(".pdf")) {
        stage.innerHTML = `<iframe class="pdf-frame" src="${currentUrl}" title="Pratinjau PDF"></iframe>`;
      } else if (rec.fileType.startsWith("image/")) {
        stage.innerHTML = `<img class="img-preview" src="${currentUrl}" alt="${esc(rec.fileName)}" />`;
      } else {
        stage.innerHTML = `<p class="muted">Pratinjau langsung mendukung PDF dan gambar. Klik <strong>Unduh File</strong> untuk membuka file ini.</p>`;
      }

      document.getElementById("viewerBox").classList.remove("hidden");
      document.getElementById("viewerBox").scrollIntoView({ behavior: "smooth", block: "nearest" });
    }

    function closeViewerBox() {
      document.getElementById("viewerBox").classList.add("hidden");
      document.getElementById("viewerStage").innerHTML = "";
      if (currentUrl) {
        URL.revokeObjectURL(currentUrl);
        currentUrl = null;
      }
    }

    async function removeStoredFile(id) {
      if (!confirm("Hapus file ini dari penyimpanan?")) return;
      await deleteRecord(id);
      records = await fetchAllRecords();
      renderDocsTable();
      updateBar("File dihapus.");
    }

    function renderTabrek() {
      document.getElementById("tabrekBody").innerHTML = YEARS.map(y => {
        const count = records.filter(r => String(r.year) === y).length;
        return `
          <tr>
            <td><span class="badge">${y}</span></td>
            <td>${count} file</td>
            <td><button type="button" class="btn" onclick="goYearSearch('${y}')">Buka di Jurnal</button></td>
          </tr>
        `;
      }).join("");
    }

    function goYearSearch(yr) {
      selectTab("jurnal");
      pickYearChip(yr);
    }

    function renderPosting() {
      document.getElementById("postingBody").innerHTML = records.map(r => `
        <tr>
          <td>${esc(r.year)}</td>
          <td>${esc(r.docNumber)}</td>
          <td>${esc(r.fileName)}</td>
          <td><span class="badge">${r.posted ? "POSTED" : "DRAFT"}</span></td>
          <td><button type="button" class="btn" onclick="toggleRecordPost('${r.id}')">${r.posted ? "Batal" : "Posting"}</button></td>
        </tr>
      `).join("");
    }

    async function toggleRecordPost(id) {
      const rec = records.find(x => x.id === id);
      if (!rec) return;
      rec.posted = !rec.posted;
      await putRecord(rec);
      records = await fetchAllRecords();
      renderPosting();
    }

    function exportCsvBom() {
      const headers = ["Tahun", "Tanggal", "No_Dokumen", "Kategori", "Nama_File", "Status", "Keterangan"];
      const rows = records.map(r => [
        r.year,
        r.date,
        csvCell(r.docNumber),
        csvCell(r.category),
        csvCell(r.fileName),
        r.posted ? "POSTED" : "DRAFT",
        csvCell(r.notes)
      ]);
      const csv = "\uFEFF" + [headers.join(","), ...rows.map(row => row.join(","))].join("\r\n");
      triggerDownload("arsip_dokumen_per_tahun.csv", csv, "text/csv;charset=utf-8;");
    }

    function exportJsonBackup() {
      const metaOnly = records.map(({ blob, ...rest }) => rest);
      triggerDownload("arsip_dokumen_metadata.json", JSON.stringify(metaOnly, null, 2), "application/json");
    }

    function csvCell(v) {
      let s = String(v || "");
      if (/^[=+\-@]/.test(s)) s = "'" + s;
      if (/[",\r\n]/.test(s)) return '"' + s.replace(/"/g, '""') + '"';
      return s;
    }

    function triggerDownload(name, content, mime) {
      const blob = new Blob([content], { type: mime });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = name;
      a.click();
      URL.revokeObjectURL(a.href);
    }

    async function renderUtility() {
      const totalBytes = records.reduce((s, r) => s + (r.fileSize || 0), 0);
      const mb = (totalBytes / (1024 * 1024)).toFixed(2);
      document.getElementById("utilitySummary").textContent =
        `Total ${records.length} file tersimpan di IndexedDB (${mb} MB).`;
    }

    async function wipeAllFiles() {
      if (!confirm("Hapus seluruh file tersimpan?")) return;
      await clearStore();
      records = [];
      renderDocsTable();
      renderUtility();
      updateBar("Semua file telah dihapus.");
    }

    function saveConfig() {
      const cfg = {
        label: document.getElementById("cfgLabel").value,
        sheet: document.getElementById("cfgSheet").value
      };
      localStorage.setItem(CFG_KEY, JSON.stringify(cfg));
      document.getElementById("sidebarMeta").textContent = cfg.label;
      updateBar("Pengaturan setup disimpan.");
    }

    function loadConfig() {
      const cfg = JSON.parse(localStorage.getItem(CFG_KEY) || "{}");
      if (cfg.label) {
        document.getElementById("cfgLabel").value = cfg.label;
        document.getElementById("sidebarMeta").textContent = cfg.label;
      }
      if (cfg.sheet) {
        document.getElementById("cfgSheet").value = cfg.sheet;
      }
    }

    function openSheetLink() {
      const url = document.getElementById("cfgSheet").value.trim();
      if (url) {
        window.open(url, "_blank", "noopener,noreferrer");
      } else {
        selectTab("setup");
        alert("Isi URL Google Sheet pada menu 6. Setup terlebih dahulu.");
      }
    }

    function exitSession() {
      updateBar("Sesi ditutup. Seluruh file tetap aman tersimpan di browser.");
    }

    function selectTab(name) {
      document.querySelectorAll(".nav-item").forEach(b => b.classList.toggle("active", b.dataset.tab === name));
      document.querySelectorAll(".tab-view").forEach(v => v.classList.add("hidden"));
      document.getElementById("tab-" + name).classList.remove("hidden");
      if (name === "tabrek") renderTabrek();
      if (name === "posting") renderPosting();
      if (name === "utility") renderUtility();
    }

    function setThemeMode(mode, persist = true) {
      document.body.removeAttribute("style");
      document.body.setAttribute("data-theme", mode);
      document.querySelectorAll(".theme-btn").forEach(b => b.classList.toggle("active", b.dataset.theme === mode));
      if (persist) localStorage.setItem(THEME_KEY, JSON.stringify({ mode }));
    }

    function setCustomThemeColor(hex, persist = true) {
      document.body.setAttribute("data-theme", "default");
      document.body.style.background = `linear-gradient(135deg, #091716, ${hex})`;
      if (persist) localStorage.setItem(THEME_KEY, JSON.stringify({ mode: "default", custom: hex }));
    }

    function loadTheme() {
      const t = JSON.parse(localStorage.getItem(THEME_KEY) || '{"mode":"default"}');
      if (t.custom) {
        setCustomThemeColor(t.custom, false);
      } else {
        setThemeMode(t.mode || "default", false);
      }
    }

    function updateBar(msg) {
      document.getElementById("statusBar").textContent = msg;
    }

    function esc(s) {
      return String(s || "").replace(/[&<>"']/g, c => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      }[c]));
    }

    (async function boot() {
      setupYearDropdownsAndChips();
      loadTheme();
      loadConfig();
      document.getElementById("fileInput").addEventListener("change", handleFileSelected);
      db = await initDb();
      records = await fetchAllRecords();
      renderDocsTable();
      updateBar(`Siap • ${records.length} file tersimpan • No. Ref / No. Invoice otomatis terisi saat pilih file.`);
    })();
  </script>
</body>
</html>
