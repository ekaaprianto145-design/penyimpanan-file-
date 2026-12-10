<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Penyimpanan File Dokumen — Lihat & Cari per Tahun</title>
  <style>
    :root {
      --bg-1: #0b2429;
      --bg-2: #123842;
      --panel: rgba(14, 41, 49, 0.88);
      --panel-soft: rgba(20, 56, 66, 0.82);
      --border: rgba(125, 211, 252, 0.24);
      --text: #f0f9ff;
      --muted: #9ec5d8;
      --accent: #0ea5e9;
      --accent-hover: #38bdf8;
      --danger: #e11d48;
      --success: #10b981;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: "Segoe UI", Roboto, Arial, sans-serif;
      background: linear-gradient(135deg, var(--bg-1), var(--bg-2));
      color: var(--text);
      min-height: 100vh;
      padding: 20px;
    }

    .container {
      max-width: 1200px;
      margin: 0 auto;
    }

    .header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
      padding: 16px 20px;
      border-radius: 12px;
      background: var(--panel);
      border: 1px solid var(--border);
    }

    .header h1 { font-size: 19px; font-weight: 700; }
    .header p { font-size: 12.5px; color: var(--muted); margin-top: 3px; }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
      margin-bottom: 18px;
    }

    .card-title {
      font-size: 15px;
      font-weight: 700;
      margin-bottom: 12px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border);
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 12px;
      margin-bottom: 12px;
    }

    label {
      display: block;
      font-size: 11.5px;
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
      background: rgba(7, 22, 27, 0.78);
      color: var(--text);
      font-size: 13px;
    }

    textarea { min-height: 64px; resize: vertical; }

    .btn {
      padding: 9px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--panel-soft);
      color: var(--text);
      font-size: 12.5px;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
    }

    .btn:hover { filter: brightness(1.1); }
    .btn-primary { background: var(--accent); border-color: #7dd3fc; color: #fff; }
    .btn-success { background: var(--success); border-color: #6ee7b7; color: #fff; }
    .btn-danger { background: var(--danger); border-color: #fda4af; color: #fff; }

    .year-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 14px;
    }

    .year-btn {
      padding: 5px 12px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--panel-soft);
      color: var(--text);
      font-size: 12px;
      cursor: pointer;
    }

    .year-btn.active {
      background: var(--accent);
      border-color: #bae6fd;
      color: #fff;
      font-weight: 700;
    }

    .stats {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 10px;
      margin-bottom: 14px;
    }

    .stat-box {
      padding: 12px 14px;
      border-radius: 9px;
      background: var(--panel-soft);
      border: 1px solid var(--border);
    }

    .stat-label { font-size: 11px; color: var(--muted); }
    .stat-val { font-size: 16px; font-weight: 700; margin-top: 3px; }

    .table-wrap { overflow-x: auto; }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }

    th, td {
      padding: 10px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      text-align: left;
      vertical-align: top;
    }

    th {
      background: rgba(8, 26, 32, 0.9);
      color: #bae6fd;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.4px;
    }

    .badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 999px;
      background: rgba(14, 165, 233, 0.22);
      border: 1px solid rgba(125, 211, 252, 0.35);
      font-size: 11.5px;
      font-weight: 600;
    }

    /* Viewer Panel */
    .viewer-box {
      margin-top: 14px;
      border: 1px solid var(--border);
      border-radius: 10px;
      background: rgba(6, 19, 24, 0.85);
      padding: 14px;
    }

    .viewer-header {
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
      height: 540px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: #0b161a;
    }

    .viewer-img {
      max-width: 100%;
      max-height: 540px;
      display: block;
      margin: 0 auto;
      border-radius: 8px;
    }

    .hidden { display: none !important; }
    .status-text { font-size: 12px; color: var(--muted); }
  </style>
</head>
<body>
  <div class="container">
    <div class="header">
      <div>
        <h1>Penyimpanan File Dokumen</h1>
        <p>Simpan file (PDF, JPG, PNG), lihat file langsung di layar, dan cari arsip sesuai tahun.</p>
      </div>
      <div class="status-text" id="dbStatus">Memuat IndexedDB...</div>
    </div>

    <!-- Form Simpan File -->
    <div class="card">
      <div class="card-title">Simpan File Dokumen Baru</div>
      <form id="uploadForm" onsubmit="handleSaveFile(event)">
        <div class="form-grid">
          <div>
            <label>Tahun Dokumen *</label>
            <select id="inputYear" required></select>
          </div>
          <div>
            <label>Tanggal Dokumen *</label>
            <input type="date" id="inputDate" required />
          </div>
          <div>
            <label>Judul / No. Dokumen *</label>
            <input type="text" id="inputTitle" placeholder="Contoh: 001758/CTW/UTL/12/2026" required />
          </div>
          <div>
            <label>Kategori</label>
            <select id="inputCategory">
              <option value="Invoice">Invoice</option>
              <option value="Faktur Pajak">Faktur Pajak</option>
              <option value="Surat / Reminder">Surat / Reminder</option>
              <option value="Laporan / Rekap">Laporan / Rekap</option>
              <option value="Lainnya">Lainnya</option>
            </select>
          </div>
          <div>
            <label>Pilih File Dokumen *</label>
            <input type="file" id="inputFile" accept=".pdf,.png,.jpg,.jpeg,.webp" required />
          </div>
        </div>

        <div class="form-grid">
          <div style="grid-column: 1 / -1;">
            <label>Catatan / Keterangan</label>
            <textarea id="inputNotes" placeholder="Tambahkan catatan singkat agar mudah dicari..."></textarea>
          </div>
        </div>

        <div style="display:flex; gap:8px; justify-content:flex-end;">
          <button type="reset" class="btn">Bersihkan</button>
          <button type="submit" class="btn btn-primary">Simpan Dokumen</button>
        </div>
      </form>
    </div>

    <!-- Pencarian Sesuai Tahun -->
    <div class="card">
      <div class="card-title">Pencarian Dokumen per Tahun</div>

      <label>Pilih Tahun Cepat</label>
      <div class="year-bar" id="yearButtons"></div>

      <div class="form-grid">
        <div>
          <label>Filter Tahun</label>
          <select id="filterYear" onchange="syncYearButtonsAndSearch()">
            <option value="">Semua Tahun</option>
          </select>
        </div>
        <div>
          <label>Kategori</label>
          <select id="filterCategory" onchange="renderFileList()">
            <option value="">Semua Kategori</option>
            <option value="Invoice">Invoice</option>
            <option value="Faktur Pajak">Faktur Pajak</option>
            <option value="Surat / Reminder">Surat / Reminder</option>
            <option value="Laporan / Rekap">Laporan / Rekap</option>
            <option value="Lainnya">Lainnya</option>
          </select>
        </div>
        <div>
          <label>Cari Judul / No. Dokumen / Nama File</label>
          <input type="text" id="filterKeyword" placeholder="Ketik kata kunci..." oninput="renderFileList()" />
        </div>
        <div style="display:flex; align-items:flex-end;">
          <button type="button" class="btn" style="width:100%; justify-content:center;" onclick="resetFilters()">Reset Pencarian</button>
        </div>
      </div>

      <div class="stats" id="statsBar"></div>

      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>Tahun</th>
              <th>Tanggal</th>
              <th>Judul / No. Dokumen</th>
              <th>Kategori</th>
              <th>Nama File & Ukuran</th>
              <th>Catatan</th>
              <th>Aksi</th>
            </tr>
          </thead>
          <tbody id="fileTableBody"></tbody>
        </table>
      </div>

      <!-- Panel Penampil File (Viewer) -->
      <div id="viewerPanel" class="viewer-box hidden">
        <div class="viewer-header">
          <div>
            <strong id="viewerTitle">Pratinjau File</strong>
            <div class="status-text" id="viewerMeta"></div>
          </div>
          <div style="display:flex; gap:8px;">
            <a id="viewerDownloadBtn" class="btn btn-success" download>Unduh File</a>
            <button type="button" class="btn btn-danger" onclick="closeViewer()">Tutup File</button>
          </div>
        </div>
        <div id="viewerContent"></div>
      </div>
    </div>
  </div>

  <script>
    const DB_NAME = "ArsipDokumenDB_v1";
    const STORE_NAME = "dokumen";
    const YEARS = ["2026", "2025", "2024", "2023", "2022", "2021", "2020", "2019", "2018", "2017", "2016"];

    let db = null;
    let allDocs = [];
    let currentObjectUrl = null;

    function openDatabase() {
      return new Promise((resolve, reject) => {
        const req = indexedDB.open(DB_NAME, 1);
        req.onupgradeneeded = (e) => {
          const database = e.target.result;
          if (!database.objectStoreNames.contains(STORE_NAME)) {
            const store = database.createObjectStore(STORE_NAME, { keyPath: "id" });
            store.createIndex("year", "year", { unique: false });
            store.createIndex("date", "date", { unique: false });
          }
        };
        req.onsuccess = (e) => resolve(e.target.result);
        req.onerror = (e) => reject(e.target.error);
      });
    }

    function getAllDocsFromDb() {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readonly");
        const store = tx.objectStore(STORE_NAME);
        const req = store.getAll();
        req.onsuccess = () => resolve(req.result || []);
        req.onerror = () => reject(req.error);
      });
    }

    function addDocToDb(record) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readwrite");
        const store = tx.objectStore(STORE_NAME);
        const req = store.add(record);
        req.onsuccess = () => resolve();
        req.onerror = () => reject(req.error);
      });
    }

    function deleteDocFromDb(id) {
      return new Promise((resolve, reject) => {
        const tx = db.transaction(STORE_NAME, "readwrite");
        const store = tx.objectStore(STORE_NAME);
        const req = store.delete(id);
        req.onsuccess = () => resolve();
        req.onerror = () => reject(req.error);
      });
    }

    function initYearSelects() {
      const inputYear = document.getElementById("inputYear");
      const filterYear = document.getElementById("filterYear");
      const yearButtons = document.getElementById("yearButtons");

      inputYear.innerHTML = YEARS.map(y => `<option value="${y}">${y}</option>`).join("");
      filterYear.innerHTML = `<option value="">Semua Tahun</option>` + YEARS.map(y => `<option value="${y}">${y}</option>`).join("");

      yearButtons.innerHTML =
        `<button type="button" class="year-btn active" data-year="" onclick="pickYear('')">Semua</button>` +
        YEARS.map(y => `<button type="button" class="year-btn" data-year="${y}" onclick="pickYear('${y}')">${y}</button>`).join("");

      document.getElementById("inputDate").value = new Date().toISOString().slice(0, 10);
    }

    function pickYear(year) {
      document.getElementById("filterYear").value = year;
      highlightYearButton(year);
      renderFileList();
    }

    function syncYearButtonsAndSearch() {
      const year = document.getElementById("filterYear").value;
      highlightYearButton(year);
      renderFileList();
    }

    function highlightYearButton(year) {
      document.querySelectorAll(".year-btn").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.year === year);
      });
    }

    function resetFilters() {
      document.getElementById("filterYear").value = "";
      document.getElementById("filterCategory").value = "";
      document.getElementById("filterKeyword").value = "";
      highlightYearButton("");
      renderFileList();
    }

    async function handleSaveFile(e) {
      e.preventDefault();
      const fileInput = document.getElementById("inputFile");
      const file = fileInput.files[0];
      if (!file) return;

      const record = {
        id: "doc_" + Date.now() + "_" + Math.random().toString(36).slice(2, 7),
        year: document.getElementById("inputYear").value,
        date: document.getElementById("inputDate").value,
        title: document.getElementById("inputTitle").value.trim(),
        category: document.getElementById("inputCategory").value,
        notes: document.getElementById("inputNotes").value.trim(),
        fileName: file.name,
        fileType: file.type || "application/octet-stream",
        fileSize: file.size,
        blob: file,
        createdAt: new Date().toISOString()
      };

      await addDocToDb(record);
      allDocs = await getAllDocsFromDb();
      document.getElementById("uploadForm").reset();
      document.getElementById("inputDate").value = new Date().toISOString().slice(0, 10);
      renderFileList();
      document.getElementById("dbStatus").textContent = `Tersimpan: ${record.fileName} (${record.year})`;
    }

    function getFilteredDocs() {
      const year = document.getElementById("filterYear").value;
      const category = document.getElementById("filterCategory").value;
      const kw = (document.getElementById("filterKeyword").value || "").toLowerCase().trim();

      return allDocs
        .filter(d => {
          if (year && String(d.year) !== String(year)) return false;
          if (category && d.category !== category) return false;
          if (kw) {
            const hay = `${d.year} ${d.date} ${d.title} ${d.category} ${d.fileName} ${d.notes}`.toLowerCase();
            if (!hay.includes(kw)) return false;
          }
          return true;
        })
        .sort((a, b) => (b.date || "").localeCompare(a.date || ""));
    }

    function formatSize(bytes) {
      if (!bytes) return "0 KB";
      if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + " KB";
      return (bytes / (1024 * 1024)).toFixed(2) + " MB";
    }

    function renderFileList() {
      const list = getFilteredDocs();
      const tbody = document.getElementById("fileTableBody");
      const statsBar = document.getElementById("statsBar");
      const activeYear = document.getElementById("filterYear").value || "Semua Tahun";
      const totalBytes = list.reduce((sum, item) => sum + (item.fileSize || 0), 0);

      statsBar.innerHTML = `
        <div class="stat-box"><div class="stat-label">Tahun Pencarian</div><div class="stat-val">${escapeHtml(activeYear)}</div></div>
        <div class="stat-box"><div class="stat-label">Jumlah Dokumen</div><div class="stat-val">${list.length} File</div></div>
        <div class="stat-box"><div class="stat-label">Total Ukuran File</div><div class="stat-val">${formatSize(totalBytes)}</div></div>
      `;

      if (!list.length) {
        tbody.innerHTML = `<tr><td colspan="7" style="text-align:center; color:var(--muted); padding:22px;">Belum ada file dokumen yang cocok dengan pencarian tahun/filter ini.</td></tr>`;
        return;
      }

      tbody.innerHTML = list.map(d => `
        <tr>
          <td><span class="badge">${escapeHtml(d.year)}</span></td>
          <td>${escapeHtml(d.date)}</td>
          <td><strong>${escapeHtml(d.title)}</strong></td>
          <td>${escapeHtml(d.category)}</td>
          <td>${escapeHtml(d.fileName)}<br><span class="status-text">${formatSize(d.fileSize)}</span></td>
          <td>${escapeHtml(d.notes || "-")}</td>
          <td style="white-space:nowrap;">
            <button type="button" class="btn btn-primary" onclick="viewFile('${d.id}')">Lihat File</button>
            <button type="button" class="btn btn-danger" onclick="removeFile('${d.id}')">Hapus</button>
          </td>
        </tr>
      `).join("");
    }

    function viewFile(id) {
      const doc = allDocs.find(x => x.id === id);
      if (!doc || !doc.blob) return;

      if (currentObjectUrl) {
        URL.revokeObjectURL(currentObjectUrl);
      }
      currentObjectUrl = URL.createObjectURL(doc.blob);

      const panel = document.getElementById("viewerPanel");
      const content = document.getElementById("viewerContent");
      const downloadBtn = document.getElementById("viewerDownloadBtn");

      document.getElementById("viewerTitle").textContent = `${doc.title} — ${doc.fileName}`;
      document.getElementById("viewerMeta").textContent = `Tahun: ${doc.year} • Tanggal: ${doc.date} • Kategori: ${doc.category}`;
      downloadBtn.href = currentObjectUrl;
      downloadBtn.download = doc.fileName;

      if (doc.fileType.includes("pdf") || doc.fileName.toLowerCase().endsWith(".pdf")) {
        content.innerHTML = `<iframe class="viewer-frame" src="${currentObjectUrl}" title="Pratinjau PDF"></iframe>`;
      } else if (doc.fileType.startsWith("image/")) {
        content.innerHTML = `<img class="viewer-img" src="${currentObjectUrl}" alt="${escapeHtml(doc.fileName)}" />`;
      } else {
        content.innerHTML = `<p class="status-text">Pratinjau langsung hanya tersedia untuk PDF dan gambar. Silakan klik <strong>Unduh File</strong> untuk membuka ${escapeHtml(doc.fileName)}.</p>`;
      }

      panel.classList.remove("hidden");
      panel.scrollIntoView({ behavior: "smooth", block: "nearest" });
    }

    function closeViewer() {
      document.getElementById("viewerPanel").classList.add("hidden");
      document.getElementById("viewerContent").innerHTML = "";
      if (currentObjectUrl) {
        URL.revokeObjectURL(currentObjectUrl);
        currentObjectUrl = null;
      }
    }

    async function removeFile(id) {
      if (!confirm("Hapus file dokumen ini dari penyimpanan?")) return;
      await deleteDocFromDb(id);
      allDocs = await getAllDocsFromDb();
      renderFileList();
    }

    function escapeHtml(str) {
      return String(str || "").replace(/[&<>"']/g, m => ({
        "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;"
      }[m]));
    }

    (async function boot() {
      initYearSelects();
      try {
        db = await openDatabase();
        allDocs = await getAllDocsFromDb();
        document.getElementById("dbStatus").textContent = `Penyimpanan Aktif • ${allDocs.length} Dokumen`;
        renderFileList();
      } catch (err) {
        document.getElementById("dbStatus").textContent = "Gagal membuka penyimpanan browser";
      }
    })();
  </script>
</body>
</html>
