<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dashboard • Upload Dokumen • Pencarian per Tahun</title>
  <style>
    :root {
      --bg: #0c242b;
      --bg-2: #133944;
      --card: rgba(15, 42, 51, 0.9);
      --card-soft: rgba(21, 58, 70, 0.85);
      --border: rgba(125, 211, 252, 0.24);
      --text: #f0f9ff;
      --muted: #9ec5d8;
      --accent: #0ea5e9;
      --accent-2: #10b981;
      --danger: #e11d48;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: "Segoe UI", Roboto, Arial, sans-serif;
      background: linear-gradient(135deg, var(--bg), var(--bg-2));
      color: var(--text);
      min-height: 100vh;
      padding: 18px;
    }

    .app {
      max-width: 1220px;
      margin: 0 auto;
    }

    .topbar {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 18px;
      margin-bottom: 14px;
    }

    .topbar h1 { font-size: 18px; font-weight: 700; }
    .topbar p { font-size: 12px; color: var(--muted); margin-top: 2px; }

    /* Navigasi Terpisah: Dashboard | Upload Dokumen | Pencarian Dokumen */
    .nav-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 16px;
    }

    .nav-tab {
      padding: 10px 18px;
      border-radius: 9px;
      border: 1px solid var(--border);
      background: var(--card);
      color: var(--text);
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      transition: 0.15s ease;
    }

    .nav-tab.active {
      background: var(--accent);
      border-color: #bae6fd;
      color: #fff;
      font-weight: 700;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
      margin-bottom: 16px;
    }

    .card-title {
      font-size: 15.5px;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .card-sub {
      font-size: 12px;
      color: var(--muted);
      margin-bottom: 14px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border);
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 12px;
      margin-bottom: 16px;
    }

    .kpi-box {
      background: var(--card-soft);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 14px;
    }

    .kpi-label { font-size: 11px; color: var(--muted); text-transform: uppercase; }
    .kpi-val { font-size: 18px; font-weight: 700; margin-top: 4px; }
    .kpi-note { font-size: 11.5px; color: var(--muted); margin-top: 4px; }

    /* Kartu Kop Dokumen Referensi sesuai Foto */
    .doc-ref-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 14px;
    }

    .ref-box {
      background: #ffffff;
      color: #111827;
      border-radius: 10px;
      padding: 16px;
      border: 1px solid #cbd5e1;
      font-size: 12.5px;
      line-height: 1.45;
    }

    .ref-top {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
      border-bottom: 1px solid #e2e8f0;
      padding-bottom: 10px;
      margin-bottom: 10px;
    }

    .ref-brand-ctw {
      font-weight: 800;
      color: #1e3a8a;
      font-size: 12px;
      letter-spacing: 0.4px;
    }

    .ref-brand-cw {
      text-align: right;
      font-size: 10.5px;
      font-weight: 700;
      color: #b91c1c;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 12px;
      margin-bottom: 12px;
    }

    label {
      display: block;
      font-size: 11px;
      font-weight: 600;
      color: var(--muted);
      margin-bottom: 5px;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    input, select, textarea {
      width: 100%;
      padding: 9px 11px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: rgba(7, 22, 28, 0.82);
      color: var(--text);
      font-size: 13px;
    }

    textarea { min-height: 68px; resize: vertical; }

    .btn {
      padding: 9px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--card-soft);
      color: var(--text);
      font-size: 12.5px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
    }

    .btn-primary { background: var(--accent); border-color: #7dd3fc; color: #fff; }
    .btn-success { background: var(--accent-2); border-color: #6ee7b7; color: #fff; }
    .btn-danger { background: var(--danger); border-color: #fda4af; color: #fff; }

    .year-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 14px;
    }

    .year-chip {
      padding: 5px 12px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--card-soft);
      color: var(--text);
      font-size: 12px;
      cursor: pointer;
    }

    .year-chip.active {
      background: var(--accent);
      border-color: #bae6fd;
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
      padding: 10px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      text-align: left;
      vertical-align: top;
    }

    th {
      background: rgba(8, 25, 31, 0.92);
      color: #bae6fd;
      font-size: 11px;
      text-transform: uppercase;
    }

    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(14, 165, 233, 0.22);
      border: 1px solid rgba(125, 211, 252, 0.35);
      font-size: 11px;
      font-weight: 600;
    }

    .viewer-box {
      margin-top: 16px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: rgba(6, 19, 24, 0.88);
      padding: 14px;
    }

    .viewer-head {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
    }

    .viewer-frame {
      width: 100%;
      height: 520px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: #0b161a;
    }

    .viewer-img {
      max-width: 100%;
      max-height: 520px;
      display: block;
      margin: 0 auto;
      border-radius: 8px;
    }

    .hidden { display: none !important; }
    .muted { font-size: 12px; color: var(--muted); }
  </style>
</head>
<body>
  <div class="app">
    <header class="topbar">
      <div>
        <h1>Sistem Penyimpanan & Arsip Dokumen</h1>
        <p>PT. ANUGERAH SURYA INDORESOURCES • Gd. Equity Tower Lt. 19 Unit E,F,G,H, SCBD Lot 9 Kav. 52-53, Kebayoran Baru, Jakarta Selatan</p>
      </div>
      <div class="muted" id="dbStatus">Menyiapkan penyimpanan...</div>
    </header>

    <!-- Menu Terpisah (Tidak Menjadi Satu) -->
    <nav class="nav-tabs" role="tablist">
      <button type="button" class="nav-tab active" data-section="dashboard" onclick="openSection('dashboard')">
        1. Dashboard
      </button>
      <button type="button" class="nav-tab" data-section="upload" onclick="openSection('upload')">
        2. Upload Dokumen
      </button>
      <button type="button" class="nav-tab" data-section="search" onclick="openSection('search')">
        3. Pencarian Dokumen (per Tahun)
      </button>
    </nav>

    <!-- HALAMAN 1: DASHBOARD -->
    <section id="section-dashboard" class="page-section">
      <div class="card">
        <div class="card-title">Dashboard Ringkasan Arsip & Dokumen</div>
        <div class="card-sub">Pantau jumlah file tersimpan, sebaran per tahun, dan data acuan dokumen dari foto.</div>

        <div class="kpi-grid" id="dashboardKpis"></div>

        <div class="card-title" style="font-size:14px; margin-bottom:10px;">Acuan Data Dokumen Sesuai Foto</div>
        <div class="doc-ref-grid">
          <div class="ref-box">
            <div class="ref-top">
              <div class="ref-brand-ctw">CENTENNIAL TOWER</div>
              <div class="ref-brand-cw">Property Management<br/>CUSHMAN &amp; WAKEFIELD</div>
            </div>
            <div><strong>Ref.:</strong> 641/LO/CT/RMD/BM/XII/2026</div>
            <div><strong>Tanggal:</strong> Jakarta, 1 Desember 2026</div>
            <div style="margin-top:6px;">
              <strong>Kepada Yth:</strong><br/>
              PT. ANUGERAH SURYA INDORESOURCES<br/>
              Gd. Equity Tower Lt. 19 Unit E,F,G,H<br/>
              SCBD lot9 Kav.52-53 Senayan<br/>
              Kebayoran Baru, Jakarta Selatan<br/>
              <strong>u.p:</strong> Bag.Keuangan
            </div>
          </div>

          <div class="ref-box">
            <div class="ref-top">
              <div>
                <div class="ref-brand-ctw">CENTENNIAL TOWER</div>
                <div style="font-size:10.5px; color:#334155;">
                  PT. Cakra Nusa Utama • Building Management<br/>
                  Centennial Tower, Lantai 6, Jl. Gatot Subroto Kav. 24 &amp; 25, Jakarta 12930
                </div>
              </div>
              <div class="ref-brand-cw">Property Management:<br/>CUSHMAN &amp; WAKEFIELD</div>
            </div>
            <div><strong>INVOICE No.:</strong> 001758/CTW/UTL/12/2026</div>
            <div><strong>ISSUE DATE:</strong> 01/12/2026</div>
            <div><strong>DUE DATE:</strong> 15/12/2026</div>
            <div style="margin-top:6px;">
              <strong>Kepada:</strong> ANUGERAH SURYA INDORESOURCES, PT.<br/>
              Gd Equity Tower Lt.19 Unit E,F,G,H SCBD lot9 Kav.52-53 Senayan, Kebayoran Baru, Jakarta Selatan / 12190<br/>
              <strong>Unit:</strong> L36-B
            </div>
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-title">Rekap Jumlah Dokumen per Tahun</div>
        <div class="card-sub">Klik tahun untuk langsung membuka halaman Pencarian Dokumen pada tahun tersebut.</div>
        <div id="dashboardYearBreakdown" class="year-chips"></div>
      </div>
    </section>

    <!-- HALAMAN 2: TEMPAT UPLOAD DOKUMEN (TERPISAH) -->
    <section id="section-upload" class="page-section hidden">
      <div class="card">
        <div class="card-title">Upload & Simpan File Dokumen</div>
        <div class="card-sub">Halaman khusus untuk mengunggah file (PDF, JPG, PNG, WebP) beserta metadata tahun dan nomor dokumen.</div>

        <form id="uploadForm" onsubmit="saveUploadedDoc(event)">
          <div class="form-grid">
            <div>
              <label>Tahun Dokumen *</label>
              <select id="upYear" required></select>
            </div>
            <div>
              <label>Tanggal Dokumen *</label>
              <input type="date" id="upDate" required />
            </div>
            <div>
              <label>No. Ref / No. Invoice *</label>
              <input type="text" id="upDocNo" placeholder="Contoh: 001758/CTW/UTL/12/2026" required />
            </div>
            <div>
              <label>Jenis Dokumen</label>
              <select id="upCategory">
                <option value="Invoice">Invoice</option>
                <option value="Surat Reminder">Surat Reminder</option>
                <option value="Faktur Pajak">Faktur Pajak</option>
                <option value="Outstanding">List Outstanding</option>
                <option value="Lainnya">Lainnya</option>
              </select>
            </div>
            <div>
              <label>Unit / Tujuan</label>
              <input type="text" id="upUnit" value="L36-B • Bag.Keuangan" />
            </div>
            <div>
              <label>Pilih File Dokumen *</label>
              <input type="file" id="upFile" accept=".pdf,.png,.jpg,.jpeg,.webp" required />
            </div>
          </div>

          <div class="form-grid">
            <div style="grid-column: 1 / -1;">
              <label>Keterangan / Uraian</label>
              <textarea id="upNotes" placeholder="Contoh: Tagihan / Reminder Centennial Tower — PT. Anugerah Surya Indoresources"></textarea>
            </div>
          </div>

          <div style="display:flex; gap:10px; justify-content:flex-end;">
            <button type="reset" class="btn">Reset Form</button>
            <button type="submit" class="btn btn-primary">Simpan File Dokumen</button>
          </div>
        </form>

        <div id="uploadFeedback" class="muted" style="margin-top:12px;"></div>
      </div>
    </section>

    <!-- HALAMAN 3: TEMPAT PENCARIAN DOKUMEN (TERPISAH) -->
    <section id="section-search" class="page-section hidden">
      <div class="card">
        <div class="card-title">Pencarian Dokumen sesuai Tahun</div>
        <div class="card-sub">Halaman khusus untuk mencari, menyaring berdasarkan tahun, melihat file, atau mengunduh dokumen tersimpan.</div>

        <label>Filter Cepat Tahun</label>
        <div class="year-chips" id="searchYearChips"></div>

        <div class="form-grid">
          <div>
            <label>Tahun</label>
            <select id="qYear" onchange="syncYearChipFromSelect()">
              <option value="">Semua Tahun</option>
            </select>
          </div>
          <div>
            <label>Jenis Dokumen</label>
            <select id="qCategory" onchange="renderSearchResults()">
              <option value="">Semua Jenis</option>
              <option value="Invoice">Invoice</option>
              <option value="Surat Reminder">Surat Reminder</option>
              <option value="Faktur Pajak">Faktur Pajak</option>
              <option value="Outstanding">List Outstanding</option>
              <option value="Lainnya">Lainnya</option>
            </select>
          </div>
          <div>
            <label>Cari No. Dokumen / Nama File / Kata Kunci</label>
            <input type="text" id="qKeyword" placeholder="Ketik 001758, 641/LO, L36-B, dll..." oninput="renderSearchResults()" />
          </div>
          <div style="display:flex; align-items:flex-end;">
            <button type="button" class="btn" style="width:100%; justify-content:center;" onclick="resetSearchFilters()">Reset Pencarian</button>
          </div>
        </div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>Tahun</th>
                <th>Tanggal</th>
                <th>No. Dokumen</th>
                <th>Jenis</th>
                <th>Unit / U.P</th>
                <th>File</th>
                <th>Keterangan</th>
                <th>Aksi</th>
              </tr>
            </thead>
            <tbody id="searchResultBody"></tbody>
          </table>
        </div>

        <!-- Penampil File Dokumen -->
        <div id="fileViewer" class="viewer-box hidden">
          <div class="viewer-head">
            <div>
              <strong id="viewerDocTitle">Pratinjau File</strong>
              <div class="muted" id="viewerDocMeta"></div>
            </div>
            <div style="display:flex; gap:8px;">
              <a id="viewerDownload" class="btn btn-success" download>Unduh File</a>
              <button type="button" class="btn btn-danger" onclick="closeFileViewer()">Tutup</button>
            </div>
          </div>
          <div id="viewerBody"></div>
        </div>
      </div>
    </section>
  </div>

  <script>
    const DB_NAME = "PenyimpananDokumenTerpisah_v1";
    const STORE_NAME = "arsip_file";
    const YEARS = ["2026", "2025", "2024", "2023", "2022", "2021", "2020", "2019", "2018", "2017", "2016"];

    let db;
    let docs = [];
    let activeBlobUrl = null;

    function openDb() {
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

    function dbGetAll() {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readonly");
        const req = tx.objectStore(STORE_NAME).getAll();
        req.onsuccess = () => resolve(req.result || []);
        req.onerror = () => reject(req.error);
      });
    }

    function dbPut(item) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readwrite");
        const req = tx.objectStore(STORE_NAME).put(item);
        req.onsuccess = () => resolve();
        req.onerror = () => reject(req.error);
      });
    }

    function dbDelete(id) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readwrite");
        const req = tx.objectStore(STORE_NAME).delete(id);
        req.onsuccess = () => resolve();
        req.onerror = () => reject(req.error);
      });
    }

    function initYears() {
      const upYear = document.getElementById("upYear");
      const qYear = document.getElementById("qYear");
      const chips = document.getElementById("searchYearChips");

      upYear.innerHTML = YEARS.map(y => `<option value="${y}">${y}</option>`).join("");
      qYear.innerHTML = `<option value="">Semua Tahun</option>` + YEARS.map(y => `<option value="${y}">${y}</option>`).join("");

      chips.innerHTML =
        `<button type="button" class="year-chip active" data-y="" onclick="pickSearchYear('')">Semua Tahun</button>` +
        YEARS.map(y => `<button type="button" class="year-chip" data-y="${y}" onclick="pickSearchYear('${y}')">${y}</button>`).join("");

      document.getElementById("upDate").value = "2026-12-01";
    }

    function openSection(sectionName) {
      document.querySelectorAll(".nav-tab").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.section === sectionName);
      });
      document.querySelectorAll(".page-section").forEach(sec => {
        sec.classList.toggle("hidden", sec.id !== "section-" + sectionName);
      });
      if (sectionName === "dashboard") renderDashboard();
      if (sectionName === "search") renderSearchResults();
    }

    function pickSearchYear(year) {
      document.getElementById("qYear").value = year;
      updateChipState(year);
      renderSearchResults();
    }

    function syncYearChipFromSelect() {
      const y = document.getElementById("qYear").value;
      updateChipState(y);
      renderSearchResults();
    }

    function updateChipState(year) {
      document.querySelectorAll("#searchYearChips .year-chip").forEach(b => {
        b.classList.toggle("active", b.dataset.y === year);
      });
    }

    function resetSearchFilters() {
      document.getElementById("qYear").value = "";
      document.getElementById("qCategory").value = "";
      document.getElementById("qKeyword").value = "";
      updateChipState("");
      renderSearchResults();
    }

    async function saveUploadedDoc(e) {
      e.preventDefault();
      const file = document.getElementById("upFile").files[0];
      if (!file) return;

      const record = {
        id: "doc_" + Date.now() + "_" + Math.random().toString(36).slice(2, 6),
        year: document.getElementById("upYear").value,
        date: document.getElementById("upDate").value,
        docNo: document.getElementById("upDocNo").value.trim(),
        category: document.getElementById("upCategory").value,
        unit: document.getElementById("upUnit").value.trim(),
        notes: document.getElementById("upNotes").value.trim(),
        fileName: file.name,
        fileType: file.type || "application/octet-stream",
        fileSize: file.size,
        blob: file
      };

      await dbPut(record);
      docs = await dbGetAll();
      document.getElementById("uploadForm").reset();
      document.getElementById("upDate").value = "2026-12-01";
      document.getElementById("upUnit").value = "L36-B • Bag.Keuangan";
      document.getElementById("uploadFeedback").textContent =
        `File "${record.fileName}" (${record.docNo} • Tahun ${record.year}) berhasil disimpan. Silakan buka tab "3. Pencarian Dokumen" untuk melihat file.`;
      updateStatus();
      renderDashboard();
    }

    function formatBytes(b) {
      if (!b) return "0 KB";
      if (b < 1024 * 1024) return (b / 1024).toFixed(1) + " KB";
      return (b / (1024 * 1024)).toFixed(2) + " MB";
    }

    function renderDashboard() {
      const totalFiles = docs.length;
      const totalSize = docs.reduce((s, d) => s + (d.fileSize || 0), 0);
      const count2026 = docs.filter(d => String(d.year) === "2026").length;
      const activeYears = new Set(docs.map(d => String(d.year))).size;

      document.getElementById("dashboardKpis").innerHTML = `
        <div class="kpi-box">
          <div class="kpi-label">Total File Tersimpan</div>
          <div class="kpi-val">${totalFiles} Dokumen</div>
          <div class="kpi-note">Tersimpan di penyimpanan browser</div>
        </div>
        <div class="kpi-box">
          <div class="kpi-label">Dokumen Tahun 2026</div>
          <div class="kpi-val">${count2026} File</div>
          <div class="kpi-note">Ref. 641/LO/CT/RMD/BM/XII/2026 &amp; Inv. 001758</div>
        </div>
        <div class="kpi-box">
          <div class="kpi-label">Tahun Tercatat</div>
          <div class="kpi-val">${activeYears} Tahun</div>
          <div class="kpi-note">Rentang filter tersedia: 2016–2026</div>
        </div>
        <div class="kpi-box">
          <div class="kpi-label">Total Kapasitas File</div>
          <div class="kpi-val">${formatBytes(totalSize)}</div>
          <div class="kpi-note">PDF &amp; gambar terarsip</div>
        </div>
      `;

      document.getElementById("dashboardYearBreakdown").innerHTML = YEARS.map(y => {
        const n = docs.filter(d => String(d.year) === y).length;
        return `<button type="button" class="year-chip" onclick="jumpToSearchYear('${y}')">${y} (${n})</button>`;
      }).join("");
    }

    function jumpToSearchYear(year) {
      openSection("search");
      pickSearchYear(year);
    }

    function renderSearchResults() {
      const year = document.getElementById("qYear").value;
      const category = document.getElementById("qCategory").value;
      const kw = (document.getElementById("qKeyword").value || "").toLowerCase().trim();

      const filtered = docs
        .filter(d => {
          if (year && String(d.year) !== String(year)) return false;
          if (category && d.category !== category) return false;
          if (kw) {
            const hay = `${d.year} ${d.date} ${d.docNo} ${d.category} ${d.unit} ${d.fileName} ${d.notes}`.toLowerCase();
            if (!hay.includes(kw)) return false;
          }
          return true;
        })
        .sort((a, b) => (b.date || "").localeCompare(a.date || ""));

      const tbody = document.getElementById("searchResultBody");
      if (!filtered.length) {
        tbody.innerHTML = `<tr><td colspan="8" style="text-align:center; color:var(--muted); padding:22px;">Tidak ada dokumen ditemukan untuk filter yang dipilih.</td></tr>`;
        return;
      }

      tbody.innerHTML = filtered.map(d => `
        <tr>
          <td><span class="badge">${esc(d.year)}</span></td>
          <td>${esc(d.date)}</td>
          <td><strong>${esc(d.docNo)}</strong></td>
          <td>${esc(d.category)}</td>
          <td>${esc(d.unit || "-")}</td>
          <td>${esc(d.fileName)}<br><span class="muted">${formatBytes(d.fileSize)}</span></td>
          <td>${esc(d.notes || "-")}</td>
          <td style="white-space:nowrap;">
            <button type="button" class="btn btn-primary" onclick="previewDoc('${d.id}')">Lihat File</button>
            <button type="button" class="btn btn-danger" onclick="deleteDoc('${d.id}')">Hapus</button>
          </td>
        </tr>
      `).join("");
    }

    function previewDoc(id) {
      const item = docs.find(d => d.id === id);
      if (!item || !item.blob) return;

      if (activeBlobUrl) URL.revokeObjectURL(activeBlobUrl);
      activeBlobUrl = URL.createObjectURL(item.blob);

      document.getElementById("viewerDocTitle").textContent = `${item.docNo} — ${item.fileName}`;
      document.getElementById("viewerDocMeta").textContent =
        `Tahun: ${item.year} • Tanggal: ${item.date} • Jenis: ${item.category} • Unit: ${item.unit || "-"}`;

      const dl = document.getElementById("viewerDownload");
      dl.href = activeBlobUrl;
      dl.download = item.fileName;

      const body = document.getElementById("viewerBody");
      if (item.fileType.includes("pdf") || item.fileName.toLowerCase().endsWith(".pdf")) {
        body.innerHTML = `<iframe class="viewer-frame" src="${activeBlobUrl}" title="Pratinjau PDF"></iframe>`;
      } else if (item.fileType.startsWith("image/")) {
        body.innerHTML = `<img class="viewer-img" src="${activeBlobUrl}" alt="${esc(item.fileName)}" />`;
      } else {
        body.innerHTML = `<p class="muted">Pratinjau langsung tersedia untuk file PDF dan gambar. Gunakan tombol <strong>Unduh File</strong> untuk membuka file ini.</p>`;
      }

      document.getElementById("fileViewer").classList.remove("hidden");
      document.getElementById("fileViewer").scrollIntoView({ behavior: "smooth", block: "nearest" });
    }

    function closeFileViewer() {
      document.getElementById("fileViewer").classList.add("hidden");
      document.getElementById("viewerBody").innerHTML = "";
      if (activeBlobUrl) {
        URL.revokeObjectURL(activeBlobUrl);
        activeBlobUrl = null;
      }
    }

    async function deleteDoc(id) {
      if (!confirm("Hapus dokumen ini dari penyimpanan?")) return;
      await dbDelete(id);
      docs = await dbGetAll();
      updateStatus();
      renderDashboard();
      renderSearchResults();
    }

    function updateStatus() {
      document.getElementById("dbStatus").textContent = `Penyimpanan Aktif • ${docs.length} File`;
    }

    function esc(s) {
      return String(s || "").replace(/[&<>"']/g, c => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      }[c]));
    }

    (async function init() {
      initYears();
      db = await openDb();
      docs = await dbGetAll();
      updateStatus();
      renderDashboard();
      renderSearchResults();
    })();
  </script>
</body>
</html>
