<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MENU UTAMA — Arsip & Pencarian Dokumen per Tahun</title>
  <style>
    :root {
      --bg-1: #0b2d2b;
      --bg-2: #123c3a;
      --panel: rgba(13, 44, 42, 0.84);
      --panel-soft: rgba(18, 56, 53, 0.78);
      --border: rgba(145, 224, 212, 0.24);
      --text: #eef9f7;
      --muted: #a7cbc5;
      --accent: #149e84;
      --accent-hover: #19b89a;
      --danger: #b83b4a;
      --badge-bg: rgba(20, 158, 132, 0.22);
    }

    body[data-theme="dark"] {
      --bg-1: #0d131a;
      --bg-2: #17222f;
      --panel: rgba(18, 27, 38, 0.88);
      --panel-soft: rgba(25, 37, 52, 0.85);
      --border: rgba(148, 178, 212, 0.22);
      --text: #f1f5f9;
      --muted: #9fb0c3;
      --accent: #2563eb;
      --accent-hover: #3b82f6;
      --badge-bg: rgba(37, 99, 235, 0.24);
    }

    body[data-theme="pink"] {
      --bg-1: #3a1428;
      --bg-2: #591e3d;
      --panel: rgba(66, 22, 45, 0.86);
      --panel-soft: rgba(88, 30, 60, 0.82);
      --border: rgba(249, 168, 212, 0.28);
      --text: #fff1f7;
      --muted: #f3bfd8;
      --accent: #db2777;
      --accent-hover: #ec4899;
      --badge-bg: rgba(219, 39, 119, 0.25);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: "Segoe UI", Roboto, Arial, sans-serif;
      color: var(--text);
      min-height: 100vh;
      background:
        radial-gradient(circle at 75% 35%, rgba(36, 175, 160, 0.25), transparent 45%),
        linear-gradient(135deg, var(--bg-1), var(--bg-2));
      display: flex;
      flex-direction: column;
    }

    .topbar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 20px;
      background: rgba(8, 26, 25, 0.72);
      border-bottom: 1px solid var(--border);
      backdrop-filter: blur(8px);
    }

    .brand-title { font-size: 16px; font-weight: 700; letter-spacing: 0.4px; }
    .brand-sub { font-size: 12px; color: var(--muted); margin-top: 2px; }

    .theme-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .theme-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 6px 12px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--panel-soft);
      color: var(--text);
      font-size: 12px;
      cursor: pointer;
    }

    .theme-pill.active {
      border-color: #6ee7d2;
      background: var(--accent);
      color: #fff;
      font-weight: 600;
    }

    .color-picker-wrap {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--panel-soft);
      font-size: 12px;
    }

    .color-picker-wrap input[type="color"] {
      width: 24px;
      height: 20px;
      border: none;
      background: transparent;
      cursor: pointer;
    }

    .layout {
      display: grid;
      grid-template-columns: 235px 1fr;
      flex: 1;
      min-height: calc(100vh - 60px);
    }

    .sidebar {
      padding: 16px 12px;
      background: rgba(8, 28, 27, 0.68);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 16px;
    }

    .menu-list { display: flex; flex-direction: column; gap: 8px; }

    .menu-btn {
      width: 100%;
      text-align: left;
      padding: 11px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--panel-soft);
      color: var(--text);
      font-size: 13px;
      font-weight: 500;
      cursor: pointer;
      transition: 0.15s ease;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .menu-btn:hover { border-color: rgba(255, 255, 255, 0.35); transform: translateX(2px); }

    .menu-btn.active {
      background: var(--accent);
      border-color: #86efac;
      color: #fff;
      font-weight: 700;
    }

    .sidebar-bottom { display: flex; flex-direction: column; gap: 8px; }

    .btn-sheet {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid rgba(110, 231, 210, 0.45);
      background: rgba(15, 118, 110, 0.45);
      color: #ecfdf5;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      text-align: center;
    }

    .btn-quit {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid rgba(251, 113, 133, 0.45);
      background: rgba(159, 18, 57, 0.38);
      color: #ffe4e6;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      text-align: center;
    }

    .content { padding: 20px; overflow-y: auto; }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
      backdrop-filter: blur(8px);
      margin-bottom: 16px;
    }

    .card-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border);
    }

    .card-title { font-size: 18px; font-weight: 700; }
    .card-sub { font-size: 12px; color: var(--muted); }

    .subtabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 16px;
    }

    .subtab {
      padding: 7px 14px;
      border-radius: 7px;
      border: 1px solid var(--border);
      background: var(--panel-soft);
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }

    .subtab.active {
      background: var(--accent);
      border-color: #99f6e4;
      color: #fff;
    }

    .filter-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
      gap: 12px;
      margin-bottom: 14px;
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
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: var(--muted);
      margin-bottom: 5px;
      font-weight: 600;
    }

    input, select, textarea {
      width: 100%;
      padding: 9px 11px;
      border-radius: 7px;
      border: 1px solid var(--border);
      background: rgba(7, 24, 23, 0.72);
      color: var(--text);
      font-size: 13px;
    }

    textarea { min-height: 70px; resize: vertical; }

    .btn {
      padding: 9px 14px;
      border-radius: 7px;
      border: 1px solid var(--border);
      background: var(--panel-soft);
      color: var(--text);
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .btn:hover { filter: brightness(1.08); }
    .btn-primary { background: var(--accent); border-color: #6ee7d2; color: #fff; }
    .btn-danger { background: var(--danger); border-color: #fda4af; color: #fff; }

    .year-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 14px;
    }

    .year-chip {
      padding: 5px 11px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--panel-soft);
      color: var(--text);
      font-size: 12px;
      cursor: pointer;
    }

    .year-chip.active {
      background: var(--accent);
      color: #fff;
      font-weight: 700;
      border-color: #99f6e4;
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
      background: rgba(8, 28, 27, 0.85);
      color: #bae6fd;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.4px;
      position: sticky;
      top: 0;
    }

    .num { text-align: right; font-variant-numeric: tabular-nums; white-space: nowrap; }

    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--badge-bg);
      border: 1px solid var(--border);
      font-size: 11px;
      font-weight: 600;
    }

    .summary-bar {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 10px;
      margin-bottom: 14px;
    }

    .summary-box {
      padding: 12px;
      border-radius: 8px;
      background: var(--panel-soft);
      border: 1px solid var(--border);
    }

    .summary-label { font-size: 11px; color: var(--muted); }
    .summary-val { font-size: 16px; font-weight: 700; margin-top: 4px; }

    .status-footer {
      padding: 11px 14px;
      border-radius: 8px;
      background: rgba(159, 18, 57, 0.35);
      border: 1px solid rgba(251, 113, 133, 0.4);
      font-size: 12px;
      font-weight: 600;
      color: #ffe4e6;
    }

    .hidden { display: none !important; }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.65);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }

    .modal-box {
      width: 100%;
      max-width: 720px;
      max-height: 85vh;
      overflow-y: auto;
      background: var(--bg-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
    }

    @media (max-width: 820px) {
      .layout { grid-template-columns: 1fr; }
      .sidebar { border-right: none; border-bottom: 1px solid var(--border); }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div>
      <div class="brand-title">MENU UTAMA</div>
      <div class="brand-sub" id="headerSub">PT. Anugerah Surya Indoresources • Arsip & Pencarian per Tahun (2016–2026)</div>
    </div>
    <div class="theme-bar">
      <button class="theme-pill active" data-theme="default" onclick="setTheme('default')">○ Warna Dasar</button>
      <button class="theme-pill" data-theme="dark" onclick="setTheme('dark')">○ Gelap</button>
      <button class="theme-pill" data-theme="pink" onclick="setTheme('pink')">○ Merah Muda</button>
      <div class="color-picker-wrap">
        <span>Warna</span>
        <input type="color" id="customColorPicker" value="#1e1b8a" onchange="applyCustomColor(this.value)" title="Pilih warna kustom" />
      </div>
    </div>
  </header>

  <div class="layout">
    <aside class="sidebar">
      <div class="menu-list" id="menuList">
        <button class="menu-btn active" data-menu="jurnal" onclick="switchMenu('jurnal')">1. Jurnal</button>
        <button class="menu-btn" data-menu="tabrek" onclick="switchMenu('tabrek')">2. Tabrek</button>
        <button class="menu-btn" data-menu="posting" onclick="switchMenu('posting')">3. Posting</button>
        <button class="menu-btn" data-menu="report" onclick="switchMenu('report')">4. Repotr</button>
        <button class="menu-btn" data-menu="utility" onclick="switchMenu('utility')">5. Utility</button>
        <button class="menu-btn" data-menu="setup" onclick="switchMenu('setup')">6. Setup</button>
      </div>

      <div class="sidebar-bottom">
        <button class="btn-sheet" onclick="openGoogleSheet()">▤ Buka Google Sheet ↗</button>
        <button class="btn-quit" onclick="quitApp()">7. Quit</button>
      </div>
    </aside>

    <main class="content">
      <!-- 1. JURNAL (Arsip Dokumen & Pencarian per Tahun) -->
      <section id="view-jurnal" class="menu-section">
        <div class="card">
          <div class="card-header">
            <div>
              <div class="card-title">1. Arsip Dokumen & Pencarian per Tahun</div>
              <div class="card-sub">Simpan file PDF/scan/bukti tagihan dan cari cepat berdasarkan Tahun, No. Bukti/Invoice, Kategori, atau Kata Kunci.</div>
            </div>
            <button class="btn btn-primary" onclick="toggleUploadForm()">+ Simpan File Baru</button>
          </div>

          <div class="subtabs">
            <button class="subtab active" onclick="setArsipFilterMode('all', this)">Semua Dokumen</button>
            <button class="subtab" onclick="setArsipFilterMode('Reminder', this)">Surat Reminder</button>
            <button class="subtab" onclick="setArsipFilterMode('Outstanding', this)">List Outstanding</button>
            <button class="subtab" onclick="setArsipFilterMode('Invoice Listrik', this)">Invoice Listrik</button>
            <button class="subtab" onclick="setArsipFilterMode('Faktur Pajak', this)">Faktur Pajak</button>
          </div>

          <div id="uploadCard" class="card hidden" style="background: var(--panel-soft);">
            <div class="card-title" style="font-size: 15px; margin-bottom: 10px;">Simpan File & Metadata Dokumen</div>
            <form id="docForm" onsubmit="saveDocument(event)">
              <div class="form-grid">
                <div>
                  <label>Tahun Dokumen *</label>
                  <select id="docYear" required></select>
                </div>
                <div>
                  <label>Tanggal Dokumen *</label>
                  <input type="date" id="docDate" required />
                </div>
                <div>
                  <label>No. Bukti / Invoice / Faktur *</label>
                  <input type="text" id="docNo" placeholder="Contoh: 001758/CTW/UTL/12/2026" required />
                </div>
                <div>
                  <label>Kategori</label>
                  <select id="docCategory">
                    <option value="Invoice Listrik">Invoice Listrik</option>
                    <option value="Faktur Pajak">Faktur Pajak</option>
                    <option value="Reminder">Surat Reminder</option>
                    <option value="Outstanding">List Outstanding</option>
                    <option value="Lainnya">Lainnya</option>
                  </select>
                </div>
                <div>
                  <label>Nominal (Rp)</label>
                  <input type="number" id="docAmount" step="0.01" placeholder="5547806" />
                </div>
                <div>
                  <label>Pilih File (PDF / Gambar)</label>
                  <input type="file" id="docFile" accept=".pdf,.png,.jpg,.jpeg" />
                </div>
              </div>
              <div class="form-grid">
                <div style="grid-column: 1 / -1;">
                  <label>Keterangan / Uraian</label>
                  <textarea id="docDesc" placeholder="Contoh: Tagihan Listrik Periode 21-10-2026 s/d 20-11-2026 Unit L36-B"></textarea>
                </div>
              </div>
              <div style="display:flex; gap:8px; justify-content:flex-end;">
                <button type="button" class="btn" onclick="toggleUploadForm()">Batal</button>
                <button type="submit" class="btn btn-primary">Simpan ke Penyimpanan</button>
              </div>
            </form>
          </div>

          <!-- Filter Tahun Cepat -->
          <label>Filter Cepat per Tahun</label>
          <div class="year-chips" id="yearChips"></div>

          <div class="filter-grid">
            <div>
              <label>Pilih Tahun</label>
              <select id="searchYear" onchange="renderDocuments()">
                <option value="">Semua Tahun</option>
              </select>
            </div>
            <div>
              <label>Cari No. Bukti / Faktur</label>
              <input type="text" id="searchNo" placeholder="Ketik no. bukti / invoice..." oninput="renderDocuments()" />
            </div>
            <div>
              <label>Cari Tanggal</label>
              <input type="date" id="searchDate" onchange="renderDocuments()" />
            </div>
            <div>
              <label>Cari Kata Kunci</label>
              <input type="text" id="searchKeyword" placeholder="Listrik, PPN, Reminder, L36-B..." oninput="renderDocuments()" />
            </div>
          </div>

          <div style="display:flex; gap:8px; margin-bottom:14px;">
            <button class="btn btn-primary" onclick="renderDocuments()">Cari Dokumen</button>
            <button class="btn" onclick="resetDocFilters()">Reset Pencarian</button>
          </div>

          <div class="summary-bar" id="docSummary"></div>

          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Tahun</th>
                  <th>Tanggal</th>
                  <th>No. Bukti / Dokumen</th>
                  <th>Kategori</th>
                  <th>Keterangan</th>
                  <th class="num">Nominal (Rp)</th>
                  <th>File</th>
                  <th>Aksi</th>
                </tr>
              </thead>
              <tbody id="docTableBody"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 2. TABREK (Rekap Tunggakan & Denda per Tahun) -->
      <section id="view-tabrek" class="menu-section hidden">
        <div class="card">
          <div class="card-header">
            <div>
              <div class="card-title">2. Tabrek — Rekap Tunggakan & Denda per Tahun</div>
              <div class="card-sub">Ringkasan per tahun berdasarkan Lampiran List Outstanding s/d 30 November 2026 (PT. Anugerah Surya Indoresources — Unit L36-B).</div>
            </div>
            <select id="tabrekYearFilter" style="width:160px;" onchange="renderTabrek()">
              <option value="">Semua Tahun</option>
            </select>
          </div>
          <div class="summary-bar" id="tabrekSummary"></div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Tahun</th>
                  <th>Jumlah Item</th>
                  <th class="num">Total Outstanding (Rp)</th>
                  <th class="num">Total Penalty 0,10% (Rp)</th>
                  <th class="num">Total Kewajiban (Rp)</th>
                </tr>
              </thead>
              <tbody id="tabrekTableBody"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 3. POSTING -->
      <section id="view-posting" class="menu-section hidden">
        <div class="card">
          <div class="card-header">
            <div>
              <div class="card-title">3. Posting Dokumen</div>
              <div class="card-sub">Tandai status verifikasi/posting arsip dokumen ke buku besar bulanan.</div>
            </div>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Tahun</th>
                  <th>Tanggal</th>
                  <th>No. Bukti</th>
                  <th>Kategori</th>
                  <th class="num">Nominal (Rp)</th>
                  <th>Status</th>
                  <th>Aksi</th>
                </tr>
              </thead>
              <tbody id="postingTableBody"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- 4. REPORT -->
      <section id="view-report" class="menu-section hidden">
        <div class="card">
          <div class="card-header">
            <div>
              <div class="card-title">4. Report / Laporan Arsip</div>
              <div class="card-sub">Ekspor data arsip ke CSV atau cadangan JSON per tahun.</div>
            </div>
            <div style="display:flex; gap:8px;">
              <button class="btn btn-primary" onclick="exportCsv()">Export CSV</button>
              <button class="btn" onclick="exportJson()">Backup JSON</button>
            </div>
          </div>
          <div id="reportOverview"></div>
        </div>
      </section>

      <!-- 5. UTILITY -->
      <section id="view-utility" class="menu-section hidden">
        <div class="card">
          <div class="card-header">
            <div>
              <div class="card-title">5. Utility Penyimpanan</div>
              <div class="card-sub">Kelola kapasitas penyimpanan lokal browser dan muat ulang data awal.</div>
            </div>
          </div>
          <div class="summary-bar" id="storageStats"></div>
          <div style="display:flex; flex-wrap:wrap; gap:10px;">
            <button class="btn" onclick="restoreSampleDocs()">Muat Ulang Data Contoh (2016–2026)</button>
            <button class="btn btn-danger" onclick="clearAllDocs()">Hapus Semua Arsip Lokal</button>
          </div>
        </div>
      </section>

      <!-- 6. SETUP -->
      <section id="view-setup" class="menu-section hidden">
        <div class="card">
          <div class="card-header">
            <div>
              <div class="card-title">6. Setup Koneksi & Identitas</div>
              <div class="card-sub">Atur tautan Google Sheet dan informasi entitas.</div>
            </div>
          </div>
          <div class="form-grid">
            <div>
              <label>Nama Perusahaan</label>
              <input type="text" id="cfgCompany" value="PT. Anugerah Surya Indoresources" />
            </div>
            <div>
              <label>Unit / Lokasi</label>
              <input type="text" id="cfgUnit" value="Unit L36-B • Centennial Tower" />
            </div>
            <div>
              <label>URL Google Sheet</label>
              <input type="url" id="cfgSheetUrl" placeholder="https://docs.google.com/spreadsheets/d/..." />
            </div>
          </div>
          <button class="btn btn-primary" onclick="saveSetup()">Simpan Pengaturan</button>
        </div>
      </section>

      <div class="status-footer" id="footerStatus">
        Siap • Penyimpanan lokal aktif (`arsip_dokumen_rai_v1`) • Filter tahun tersedia untuk arsip & rekap.
      </div>
    </main>
  </div>

  <!-- Modal Preview Dokumen -->
  <div id="previewModal" class="modal-backdrop hidden" onclick="closePreview(event)">
    <div class="modal-box" onclick="event.stopPropagation()">
      <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
        <h3 id="previewTitle" style="font-size:16px;">Detail Dokumen</h3>
        <button class="btn" onclick="closePreview()">Tutup</button>
      </div>
      <div id="previewBody" style="font-size:13px; line-height:1.6;"></div>
    </div>
  </div>

  <script>
    const DOC_STORAGE_KEY = "arsip_dokumen_rai_v1";
    const THEME_STORAGE_KEY = "arsip_theme_rai_v1";
    const SETUP_STORAGE_KEY = "arsip_setup_rai_v1";

    const YEARS = ["2026", "2025", "2024", "2023", "2022", "2021", "2020", "2019", "2018", "2017", "2016"];

    // Ringkasan per tahun berdasarkan lampiran Outstanding s/d 30/11/2026
    const TABREK_BY_YEAR = [
      { year: "2016", items: 13, outstanding: 289390956, penalty: 1105660398 },
      { year: "2017", items: 12, outstanding: 230529880, penalty: 794132830 },
      { year: "2018", items: 14, outstanding: 247514879, penalty: 760637836 },
      { year: "2019", items: 10, outstanding: 196608800, penalty: 530423760 },
      { year: "2020", items: 10, outstanding: 185239860, penalty: 441628890 },
      { year: "2021", items: 10, outstanding: 214552640, penalty: 432255200 },
      { year: "2022", items: 9,  outstanding: 215880220, penalty: 356012410 },
      { year: "2023", items: 9,  outstanding: 184456400, penalty: 234561280 },
      { year: "2024", items: 8,  outstanding: 173220500, penalty: 162310450 },
      { year: "2025", items: 8,  outstanding: 142110800, penalty: 68920140 },
      { year: "2026", items: 11, outstanding: 210890400, penalty: 31290400 }
    ];

    const SAMPLE_DOCS = [
      {
        id: "doc-2026-001",
        year: "2026",
        date: "2026-12-01",
        docNo: "641/LO/CT/RMD/BM/XII/2026",
        category: "Reminder",
        amount: 0,
        desc: "Surat Reminder atas Tagihan & Sanksi Administratif/Operasional s/d 30 Nov 2026 (BCA VA 02890004000, batas 15 Des 2026).",
        fileName: "Reminder_Centennial_Tower_01-12-2026.pdf",
        fileData: "",
        posted: true
      },
      {
        id: "doc-2026-002",
        year: "2026",
        date: "2026-11-30",
        docNo: "OUTSTANDING-NOV-2026",
        category: "Outstanding",
        amount: 3549833700,
        desc: "List Outstanding Invoice PT. Anugerah Surya Indoresources Unit L36-B s/d 30/11/2026 (Jumlah Penalty 0.10%: Rp 7.218.412.198).",
        fileName: "List_Outstanding_Nov_2026.pdf",
        fileData: "",
        posted: true
      },
      {
        id: "doc-2026-003",
        year: "2026",
        date: "2026-12-01",
        docNo: "001758/CTW/UTL/12/2026",
        category: "Invoice Listrik",
        amount: 5547806,
        desc: "Invoice Tagihan Listrik Periode 21-10-2026 s/d 20-11-2026 Unit L36-B (DPP Rp 4.989.015, PPN Rp 548.791, Materai Rp 10.000; Due 15/12/2026).",
        fileName: "Invoice_001758_CTW_UTL_12_2026.pdf",
        fileData: "",
        posted: false
      },
      {
        id: "doc-2026-004",
        year: "2026",
        date: "2026-12-01",
        docNo: "04002600506896654",
        category: "Faktur Pajak",
        amount: 548791,
        desc: "Faktur Pajak Elektronik PT Cakra Nusa Utama ke PT Anugerah Surya Indoresources (Ref. 001758/CTW/UTL/12/2026).",
        fileName: "Faktur_Pajak_04002600506896654.pdf",
        fileData: "",
        posted: false
      }
    ];

    let documents = [];
    let activeCategory = "all";
    let selectedYearChip = "";

    function formatRp(n) {
      return "Rp " + Number(n || 0).toLocaleString("id-ID");
    }

    function loadState() {
      const savedDocs = localStorage.getItem(DOC_STORAGE_KEY);
      documents = savedDocs ? JSON.parse(savedDocs) : [...SAMPLE_DOCS];
      if (!savedDocs) persistDocs();

      const savedSetup = JSON.parse(localStorage.getItem(SETUP_STORAGE_KEY) || "{}");
      if (savedSetup.company) document.getElementById("cfgCompany").value = savedSetup.company;
      if (savedSetup.unit) document.getElementById("cfgUnit").value = savedSetup.unit;
      if (savedSetup.sheetUrl) document.getElementById("cfgSheetUrl").value = savedSetup.sheetUrl;

      const savedTheme = JSON.parse(localStorage.getItem(THEME_STORAGE_KEY) || '{"mode":"default"}');
      if (savedTheme.customColor) {
        applyCustomColor(savedTheme.customColor, false);
      } else {
        setTheme(savedTheme.mode || "default", false);
      }
    }

    function persistDocs() {
      localStorage.setItem(DOC_STORAGE_KEY, JSON.stringify(documents));
      updateStorageStats();
    }

    function initYearControls() {
      const docYearSel = document.getElementById("docYear");
      const searchYearSel = document.getElementById("searchYear");
      const tabrekYearSel = document.getElementById("tabrekYearFilter");
      const chipsWrap = document.getElementById("yearChips");

      docYearSel.innerHTML = YEARS.map(y => `<option value="${y}">${y}</option>`).join("");
      searchYearSel.innerHTML = `<option value="">Semua Tahun</option>` + YEARS.map(y => `<option value="${y}">${y}</option>`).join("");
      tabrekYearSel.innerHTML = `<option value="">Semua Tahun</option>` + YEARS.map(y => `<option value="${y}">${y}</option>`).join("");

      chipsWrap.innerHTML =
        `<button class="year-chip active" data-yr="" onclick="selectYearChip('')">Semua</button>` +
        YEARS.map(y => `<button class="year-chip" data-yr="${y}" onclick="selectYearChip('${y}')">${y}</button>`).join("");
    }

    function selectYearChip(yr) {
      selectedYearChip = yr;
      document.getElementById("searchYear").value = yr;
      document.querySelectorAll(".year-chip").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.yr === yr);
      });
      renderDocuments();
    }

    function setArsipFilterMode(cat, el) {
      activeCategory = cat;
      document.querySelectorAll(".subtab").forEach(b => b.classList.remove("active"));
      if (el) el.classList.add("active");
      renderDocuments();
    }

    function toggleUploadForm() {
      const formCard = document.getElementById("uploadCard");
      formCard.classList.toggle("hidden");
      if (!document.getElementById("docDate").value) {
        document.getElementById("docDate").value = "2026-12-10";
      }
    }

    function saveDocument(e) {
      e.preventDefault();
      const fileInput = document.getElementById("docFile");
      const file = fileInput.files[0];

      const buildRecord = (fileData, fileName) => {
        const rec = {
          id: "doc-" + Date.now(),
          year: document.getElementById("docYear").value,
          date: document.getElementById("docDate").value,
          docNo: document.getElementById("docNo").value.trim(),
          category: document.getElementById("docCategory").value,
          amount: Number(document.getElementById("docAmount").value || 0),
          desc: document.getElementById("docDesc").value.trim(),
          fileName: fileName || "-",
          fileData: fileData || "",
          posted: false
        };
        documents.unshift(rec);
        try {
          persistDocs();
          document.getElementById("docForm").reset();
          toggleUploadForm();
          renderDocuments();
          renderPosting();
          setFooter("Dokumen " + rec.docNo + " (" + rec.year + ") berhasil disimpan.");
        } catch (err) {
          documents.shift();
          alert("Penyimpanan lokal penuh! Gunakan file PDF/gambar yang lebih kecil atau simpan metadata tanpa lampiran besar.");
        }
      };

      if (file) {
        const reader = new FileReader();
        reader.onload = () => buildRecord(reader.result, file.name);
        reader.readAsDataURL(file);
      } else {
        buildRecord("", "-");
      }
    }

    function resetDocFilters() {
      selectedYearChip = "";
      document.getElementById("searchYear").value = "";
      document.getElementById("searchNo").value = "";
      document.getElementById("searchDate").value = "";
      document.getElementById("searchKeyword").value = "";
      document.querySelectorAll(".year-chip").forEach(b => b.classList.toggle("active", b.dataset.yr === ""));
      renderDocuments();
    }

    function getFilteredDocs() {
      const yr = document.getElementById("searchYear").value || selectedYearChip;
      const no = (document.getElementById("searchNo").value || "").toLowerCase().trim();
      const dt = document.getElementById("searchDate").value || "";
      const kw = (document.getElementById("searchKeyword").value || "").toLowerCase().trim();

      return documents.filter(d => {
        if (activeCategory !== "all" && d.category !== activeCategory) return false;
        if (yr && d.year !== yr) return false;
        if (no && !d.docNo.toLowerCase().includes(no)) return false;
        if (dt && d.date !== dt) return false;
        if (kw) {
          const hay = `${d.docNo} ${d.category} ${d.desc} ${d.fileName} ${d.year}`.toLowerCase();
          if (!hay.includes(kw)) return false;
        }
        return true;
      });
    }

    function renderDocuments() {
      const list = getFilteredDocs();
      const tbody = document.getElementById("docTableBody");
      const summary = document.getElementById("docSummary");
      const totalNominal = list.reduce((acc, item) => acc + Number(item.amount || 0), 0);

      summary.innerHTML = `
        <div class="summary-box"><div class="summary-label">Jumlah Dokumen Ditemukan</div><div class="summary-val">${list.length} File</div></div>
        <div class="summary-box"><div class="summary-label">Total Nominal Terfilter</div><div class="summary-val">${formatRp(totalNominal)}</div></div>
        <div class="summary-box"><div class="summary-label">Tahun Aktif</div><div class="summary-val">${document.getElementById("searchYear").value || selectedYearChip || "Semua Tahun"}</div></div>
      `;

      if (!list.length) {
        tbody.innerHTML = `<tr><td colspan="8" style="text-align:center; color:var(--muted); padding:20px;">Tidak ada dokumen yang sesuai dengan kriteria pencarian.</td></tr>`;
        return;
      }

      tbody.innerHTML = list.map(d => `
        <tr>
          <td><span class="badge">${d.year}</span></td>
          <td>${d.date}</td>
          <td><strong>${escapeHtml(d.docNo)}</strong></td>
          <td>${escapeHtml(d.category)}</td>
          <td>${escapeHtml(d.desc)}</td>
          <td class="num">${formatRp(d.amount)}</td>
          <td>${d.fileData ? `<a href="${d.fileData}" download="${escapeHtml(d.fileName)}" style="color:#6ee7d2;">⬇ ${escapeHtml(d.fileName)}</a>` : escapeHtml(d.fileName)}</td>
          <td style="white-space:nowrap;">
            <button class="btn" onclick="openPreview('${d.id}')">Lihat</button>
            <button class="btn btn-danger" onclick="deleteDoc('${d.id}')">Hapus</button>
          </td>
        </tr>
      `).join("");
    }

    function deleteDoc(id) {
      if (!confirm("Hapus dokumen ini dari penyimpanan?")) return;
      documents = documents.filter(d => d.id !== id);
      persistDocs();
      renderDocuments();
      renderPosting();
    }

    function openPreview(id) {
      const d = documents.find(x => x.id === id);
      if (!d) return;
      document.getElementById("previewTitle").textContent = `${d.docNo} (${d.year})`;
      let filePreview = `<p style="color:var(--muted); margin-top:8px;">Tidak ada file biner terlampir pada entri ini.</p>`;
      if (d.fileData && d.fileData.startsWith("data:application/pdf")) {
        filePreview = `<iframe src="${d.fileData}" style="width:100%; height:360px; border:1px solid var(--border); border-radius:8px; margin-top:10px;"></iframe>`;
      } else if (d.fileData && d.fileData.startsWith("data:image/")) {
        filePreview = `<img src="${d.fileData}" alt="${escapeHtml(d.fileName)}" style="max-width:100%; border-radius:8px; margin-top:10px;" />`;
      }
      document.getElementById("previewBody").innerHTML = `
        <p><strong>Tahun:</strong> ${d.year} | <strong>Tanggal:</strong> ${d.date}</p>
        <p><strong>Kategori:</strong> ${escapeHtml(d.category)} | <strong>Nominal:</strong> ${formatRp(d.amount)}</p>
        <p><strong>Keterangan:</strong> ${escapeHtml(d.desc)}</p>
        ${filePreview}
      `;
      document.getElementById("previewModal").classList.remove("hidden");
    }

    function closePreview(e) {
      if (!e || e.target.id === "previewModal") {
        document.getElementById("previewModal").classList.add("hidden");
      }
    }

    function renderTabrek() {
      const yr = document.getElementById("tabrekYearFilter").value;
      const rows = yr ? TABREK_BY_YEAR.filter(r => r.year === yr) : TABREK_BY_YEAR;
      const totOut = rows.reduce((s, r) => s + r.outstanding, 0);
      const totPen = rows.reduce((s, r) => s + r.penalty, 0);

      document.getElementById("tabrekSummary").innerHTML = `
        <div class="summary-box"><div class="summary-label">Total Outstanding</div><div class="summary-val">${formatRp(totOut)}</div></div>
        <div class="summary-box"><div class="summary-label">Total Penalty 0,10%</div><div class="summary-val">${formatRp(totPen)}</div></div>
        <div class="summary-box"><div class="summary-label">Total Akumulasi</div><div class="summary-val">${formatRp(totOut + totPen)}</div></div>
      `;

      document.getElementById("tabrekTableBody").innerHTML = rows.map(r => `
        <tr>
          <td><span class="badge">${r.year}</span></td>
          <td>${r.items} tagihan</td>
          <td class="num">${formatRp(r.outstanding)}</td>
          <td class="num">${formatRp(r.penalty)}</td>
          <td class="num"><strong>${formatRp(r.outstanding + r.penalty)}</strong></td>
        </tr>
      `).join("");
    }

    function renderPosting() {
      document.getElementById("postingTableBody").innerHTML = documents.map(d => `
        <tr>
          <td>${d.year}</td>
          <td>${d.date}</td>
          <td>${escapeHtml(d.docNo)}</td>
          <td>${escapeHtml(d.category)}</td>
          <td class="num">${formatRp(d.amount)}</td>
          <td><span class="badge">${d.posted ? "POSTED" : "DRAFT"}</span></td>
          <td><button class="btn" onclick="togglePost('${d.id}')">${d.posted ? "Batal Posting" : "Posting"}</button></td>
        </tr>
      `).join("");
    }

    function togglePost(id) {
      const d = documents.find(x => x.id === id);
      if (d) {
        d.posted = !d.posted;
        persistDocs();
        renderPosting();
      }
    }

    function renderReport() {
      const byYear = YEARS.map(y => {
        const count = documents.filter(d => d.year === y).length;
        return `<span class="badge" style="margin:3px;">${y}: ${count} file</span>`;
      }).join(" ");
      document.getElementById("reportOverview").innerHTML = `
        <p style="margin-bottom:10px;">Sebaran arsip tersimpan per tahun:</p>
        <div>${byYear}</div>
      `;
    }

    function updateStorageStats() {
      const raw = localStorage.getItem(DOC_STORAGE_KEY) || "";
      const kb = (new Blob([raw]).size / 1024).toFixed(1);
      document.getElementById("storageStats").innerHTML = `
        <div class="summary-box"><div class="summary-label">Total Dokumen Tersimpan</div><div class="summary-val">${documents.length}</div></div>
        <div class="summary-box"><div class="summary-label">Ukuran Penyimpanan Lokal</div><div class="summary-val">${kb} KB</div></div>
      `;
    }

    function restoreSampleDocs() {
      if (!confirm("Muat ulang data contoh ke daftar arsip?")) return;
      documents = [...SAMPLE_DOCS, ...documents];
      persistDocs();
      renderDocuments();
      renderPosting();
    }

    function clearAllDocs() {
      if (!confirm("Hapus seluruh arsip dokumen lokal?")) return;
      documents = [];
      persistDocs();
      renderDocuments();
      renderPosting();
    }

    function saveSetup() {
      const cfg = {
        company: document.getElementById("cfgCompany").value,
        unit: document.getElementById("cfgUnit").value,
        sheetUrl: document.getElementById("cfgSheetUrl").value
      };
      localStorage.setItem(SETUP_STORAGE_KEY, JSON.stringify(cfg));
      document.getElementById("headerSub").textContent = `${cfg.company} • ${cfg.unit}`;
      setFooter("Pengaturan tersimpan.");
    }

    function openGoogleSheet() {
      const url = document.getElementById("cfgSheetUrl").value.trim();
      if (url) {
        window.open(url, "_blank", "noopener,noreferrer");
      } else {
        switchMenu("setup");
        alert("Masukkan URL Google Sheet terlebih dahulu pada menu 6. Setup.");
      }
    }

    function quitApp() {
      setFooter("Sesi menu ditutup. Data arsip tetap aman di localStorage browser.");
    }

    function switchMenu(menuName) {
      document.querySelectorAll(".menu-btn").forEach(b => b.classList.toggle("active", b.dataset.menu === menuName));
      document.querySelectorAll(".menu-section").forEach(s => s.classList.add("hidden"));
      document.getElementById("view-" + menuName).classList.remove("hidden");
      if (menuName === "tabrek") renderTabrek();
      if (menuName === "posting") renderPosting();
      if (menuName === "report") renderReport();
      if (menuName === "utility") updateStorageStats();
    }

    function setTheme(mode, persist = true) {
      document.body.removeAttribute("style");
      document.body.setAttribute("data-theme", mode);
      document.querySelectorAll(".theme-pill").forEach(p => p.classList.toggle("active", p.dataset.theme === mode));
      if (persist) localStorage.setItem(THEME_STORAGE_KEY, JSON.stringify({ mode }));
    }

    function applyCustomColor(hex, persist = true) {
      document.body.setAttribute("data-theme", "default");
      document.body.style.background = `linear-gradient(135deg, #091716, ${hex})`;
      if (persist) localStorage.setItem(THEME_STORAGE_KEY, JSON.stringify({ mode: "default", customColor: hex }));
    }

    function exportCsv() {
      const header = ["Tahun", "Tanggal", "No_Dokumen", "Kategori", "Nominal", "Keterangan", "File"];
      const rows = documents.map(d => [
        d.year, d.date, `"${d.docNo}"`, `"${d.category}"`, d.amount, `"${d.desc.replace(/"/g, '""')}"`, `"${d.fileName}"`
      ]);
      const csv = [header.join(","), ...rows.map(r => r.join(","))].join("\n");
      downloadText("arsip_dokumen_per_tahun.csv", csv, "text/csv;charset=utf-8;");
    }

    function exportJson() {
      downloadText("arsip_dokumen_backup.json", JSON.stringify(documents, null, 2), "application/json");
    }

    function downloadText(filename, content, mime) {
      const blob = new Blob([content], { type: mime });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = filename;
      a.click();
      URL.revokeObjectURL(a.href);
    }

    function setFooter(msg) {
      document.getElementById("footerStatus").textContent = msg;
    }

    function escapeHtml(str) {
      return String(str || "").replace(/[&<>"']/g, m => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      }[m]));
    }

    initYearControls();
    loadState();
    renderDocuments();
  </script>
</body>
</html>
