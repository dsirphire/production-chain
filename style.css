/* Production Chain - English workspace */
(function () {
  "use strict";
  const CFG = window.APP_CONFIG || {};
  const $app = document.getElementById("app");
  const $nav = document.getElementById("nav");
  const $toast = document.getElementById("toast");
  const $modal = document.getElementById("modal");
  const $print = document.getElementById("print-area");

  // ---------- helpers ----------
  const esc = (s) => String(s == null ? "" : s).replace(/[&<>"']/g, (c) =>
    ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
  const stageDisplay = x => ({"Stock Nikalna":"Stock Picking","Stock nikalna":"Stock Picking","Models check":"Model Verification","Models Check":"Model Verification","Cover printing":"Cover Printing","Tempered glass":"Tempered Glass","Label printing":"Label Printing"}[x] || x || "Unassigned");
  const store = {
    get(k) { try { return JSON.parse(localStorage.getItem(k)); } catch (e) { return null; } },
    set(k, v) { try { localStorage.setItem(k, JSON.stringify(v)); } catch (e) {} },
    del(k) { try { localStorage.removeItem(k); } catch (e) {} },
  };
  function fmtTime(t) {
    if (!t) return "";
    const d = new Date(t);
    return d.toLocaleString("en-IN", { day: "numeric", month: "short", hour: "numeric", minute: "2-digit" });
  }
  function ago(t) {
    if (!t) return "";
    const m = Math.floor((Date.now() - new Date(t).getTime()) / 60000);
    if (m < 1) return "just now";
    if (m < 60) return m + " min";
    const h = Math.floor(m / 60);
    if (h < 24) return h + " hours";
    return Math.floor(h / 24) + " days " + (h % 24) + " hours";
  }
  let toastTimer;
  function toast(msg) {
    $toast.textContent = msg; $toast.hidden = false;
    clearTimeout(toastTimer); toastTimer = setTimeout(() => ($toast.hidden = true), 2600);
  }
  let audioCtx;
  function beep(kind) {
    try {
      audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
      const tones = kind === "ok" ? [[880, 0.12]] : kind === "warn" ? [[520, 0.12], [520, 0.12]] : [[200, 0.35]];
      let t = audioCtx.currentTime;
      tones.forEach(([f, d]) => {
        const o = audioCtx.createOscillator(), g = audioCtx.createGain();
        o.frequency.value = f; o.connect(g); g.connect(audioCtx.destination);
        g.gain.setValueAtTime(0.25, t); o.start(t); o.stop(t + d); t += d + 0.08;
      });
      if (navigator.vibrate) navigator.vibrate(kind === "ok" ? 80 : kind === "warn" ? [80, 60, 80] : 300);
    } catch (e) {}
  }

  function englishError(message){return String(message||"").replace("Admin se stage assign karwao","Ask your administrator to assign a stage").replace("Order admin ke batch me nahi hai","Order is not in an admin batch").replace("Unknown order: admin batch me add kare","Unknown order: ask the admin to add it to a batch").replace("Is stage par pehle scan ho chuka hai","Already scanned at this stage").replace("Wrong stage: just now ","Wrong stage: current stage is ").replace("Wrong stage: abhi ","Wrong stage: current stage is ").replace("Previous stage ka scan zaroori hai.","The previous stage must be scanned first.").replace("Admin override alag hai.","Admin override is separate.").replace("Order next stage par ja chuka hai","Order has moved to the next stage");}
  async function rpc(fn, args) {
    if (!CFG.SUPABASE_URL || CFG.SUPABASE_URL.includes("YOUR-PROJECT")) {
      throw new Error("Configure the Supabase URL and key in config.js");
    }
    const headers = { "Content-Type": "application/json", apikey: CFG.SUPABASE_ANON_KEY };
    if (/^eyJ/.test(CFG.SUPABASE_ANON_KEY)) headers.Authorization = "Bearer " + CFG.SUPABASE_ANON_KEY;
    let res;
    try {
      res = await fetch(CFG.SUPABASE_URL.replace(/\/$/, "") + "/rest/v1/rpc/" + fn, {
        method: "POST", headers, body: JSON.stringify(args || {}),
      });
    } catch (e) { throw new Error("Unable to reach the server. Check your connection."); }
    const txt = await res.text();
    let data = null;
    try { data = txt ? JSON.parse(txt) : null; } catch (e) { data = txt; }
    if (!res.ok) {
      const msg = (data && data.message) || "Request failed (" + res.status + ")";
      if (msg.indexOf("LOGIN_REQUIRED") >= 0) { doLogout(true); throw new Error("Please sign in again"); }
      throw new Error(englishError(msg));
    }
    if(data && typeof data === "object" && typeof data.message === "string") data.message=englishError(data.message);
    return data;
  }

  // ---------- session ----------
  let session = store.get("session"); // {token, user}
  const T = () => session && session.token;
  function setSession(s) { session = s; store.set("session", s); }
  function doLogout(silent) {
    if (session && !silent) rpc("logout", { p_token: T() }).catch(() => {});
    session = null; store.del("session"); stopCam();
    lastResult = null; batchList = []; store.del("batchList"); batchSession = null; batchData = null; store.del("batchSession"); mode = "single";
    location.hash = "#login"; render();
  }

  // ---------- nav ----------
  const ICONS = {
    scan: '<path d="M3 7V4h3M21 7V4h-3M3 17v3h3M21 17v3h-3M7 12h10"/>',
    dash: '<path d="M4 20V10M10 20V4M16 20v-7M22 20H2"/>',
    search: '<circle cx="11" cy="11" r="7"/><path d="M21 21l-4-4"/>',
    admin: '<circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6s8 2 8 6"/>',
  };
  function tabsFor(u) {
    const t = [["scan", "Scan"]];
    if (u.role === "admin" || u.role === "supervisor") t.push(["dash", "Dashboard"]);
    t.push(["search", "Search"], ["chain", "Chain"], ["employees", "Employees"]);
    t.push(["overview", "Overview"], ["chat", "Chat"]);
    if (u.role === "admin") t.push(["analytics", "Analytics"], ["admin", "Admin"]);
    return t;
  }
  function renderNav(view) {
    if (!session) { $nav.hidden = true; return; }
    $nav.hidden = false;
    $nav.innerHTML = tabsFor(session.user).map(([k, l]) =>
      `<a href="#${k}" class="${k === view ? "on" : ""}"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true">${ICONS[k] || '<path d="M4 6h16M4 12h16M4 18h16"/>'}</svg>${l}</a>`
    ).join("");
  }

  // ---------- router ----------
  let refreshTimer;
  async function render() {
    clearInterval(refreshTimer); closeModal();
    let view = (location.hash || "#scan").slice(1);
    if (!session) {
      stopCam(); renderNav(null);
      let needs = false;
      try { needs = await rpc("needs_setup"); } catch (e) { return showError(e); }
      return needs ? viewSetup() : viewLogin();
    }
    const allowed = tabsFor(session.user).map((t) => t[0]);
    if (!allowed.includes(view)) view = "scan";
    if (view !== "scan") stopCam();
    renderNav(view);
    if (view === "scan") return viewScan();
    if (view === "dash") return viewDash();
    if (view === "search") return viewSearch();
    if (view === "admin") return viewAdmin();
    if (view === "overview" || view === "analytics") return viewOverview(view === "analytics");
    if (view === "chat") return viewTeamChat();
    if (view === "chain" || view === "employees") return viewChain(view === "employees");
  }
  window.addEventListener("hashchange", render);
  function showError(e) {
    $app.innerHTML = `<div class="card" style="margin-top:20px"><b>Error</b><p class="muted">${esc(e.message)}</p>
      <button onclick="location.reload()">Retry</button></div>`;
  }

  // ---------- setup / login ----------
  function viewSetup() {
    $app.innerHTML = `
      <h1 style="margin-top:20px">Initial setup</h1>
      <p class="muted">Create the master administrator account. This is a one-time setup.</p>
      <form id="f" class="card">
        <label for="n">Name</label><input id="n" required>
        <label for="p">Mobile number</label><input id="p" inputmode="numeric" required>
        <label for="pin">PIN (4-6 digit)</label><input id="pin" type="password" inputmode="numeric" required>
        <div style="height:14px"></div><button class="primary big">Create admin account</button>
      </form>`;
    document.getElementById("f").onsubmit = async (ev) => {
      ev.preventDefault();
      try {
        const r = await rpc("setup_admin", { p_name: val("n"), p_phone: val("p"), p_pin: val("pin") });
        setSession(r); location.hash = "#admin"; render();
      } catch (e) { toast(e.message); }
    };
  }
  function viewLogin() {
    $app.innerHTML = `
      <div style="text-align:center;margin:40px 0 20px"><img src="icon.svg" width="64" height="64" alt="">
      <h1 style="margin-top:10px">Production Chain</h1></div>
      <form id="f" class="card">
        <label for="p">Mobile number</label><input id="p" inputmode="numeric" autocomplete="username" required>
        <label for="pin">PIN</label><input id="pin" type="password" inputmode="numeric" autocomplete="current-password" required>
        <div style="height:14px"></div><button class="primary big">Login</button>
      </form>`;
    document.getElementById("f").onsubmit = async (ev) => {
      ev.preventDefault();
      try {
        const r = await rpc("login", { p_phone: val("p"), p_pin: val("pin") });
        setSession(r); location.hash = "#scan"; render();
      } catch (e) { toast(e.message); }
    };
  }
  const val = (id) => document.getElementById(id).value.trim();

  // ---------- scan ----------
  let qr = null, busy = false, lastCode = "", lastAt = 0;
  let mode = "single";            // single | batch
  let batchList = store.get("batchList") || [];
  let lastResult = null;
  let batchSession = store.get("batchSession") || null; // jo batch just now receive ho raha hai
  let batchData = null;

  async function viewScan() {
    stopCam();
    try { session.user = await rpc("me", { p_token: T() }); setSession(session); } catch (e) { return showError(e); }
    const u = session.user;
    if (u.role !== "admin") mode = "single";
    $app.innerHTML = `
      <div class="row between">
        <div><div class="muted">Welcome,</div><h1>${esc(u.name)}</h1></div>
        <div style="text-align:right">
          ${u.stage_name ? `<span class="chip">Stage ${esc(u.stage_position)} · ${esc(stageDisplay(u.stage_name))}</span>` : `<span class="chip gray">Unassigned</span>`}
          <div><button class="link" id="logout">Logout</button></div>
        </div>
      </div>
      ${u.stage_id ? "" : `<div class="alert amber">No stage assigned. Scanning is unavailable. ${u.role === "admin" ? "Assign your stage in Admin > Users." : "Contact your administrator."}</div>`}
      <a class="pc-work-link" href="#chain">My batch work · Received / Done / Pending / Not received</a><div class="seg" style="margin-top:14px">
        <button id="m1" class="${mode === "single" ? "on" : ""}">Single order</button>
        <button id="m2" ${u.role === "admin" ? "" : "hidden"} class="${mode === "batch" ? "on" : ""}">Create batch</button>
      </div>
      <p class="muted" style="margin:8px 2px">${mode === "single"
        ? (batchSession ? "Batch " + esc(batchSession) + " is open. Scan orders in this batch." : "Scan an order barcode or batch slip.")
        : "Scan the tray orders, create the batch and print its slip."}</p>
      <div id="reader"><div class="cam-off"><button class="primary" id="camBtn">Start camera</button></div></div>
      <form id="mf" class="row" style="margin-top:10px">
        <label for="mcode" style="position:absolute;left:-9999px">Order ID or AWB</label>
        <input id="mcode" placeholder="Enter order ID / AWB" autocomplete="off" class="grow">
        <button class="primary">${mode === "single" ? "Scan" : "Add"}</button>
      </form>
      <div id="prio"></div>
      <div id="res"></div>
      <div id="batchBox"></div><div id="myBatches"></div>
      <div id="sum"></div>`;
    document.getElementById("logout").onclick = () => doLogout();
    document.getElementById("m1").onclick = () => { mode = "single"; viewScan(); };
    document.getElementById("m2").onclick = () => { mode = "batch"; viewScan(); };
    document.getElementById("camBtn").onclick = startCam;
    document.getElementById("mf").onsubmit = (ev) => {
      ev.preventDefault();
      const c = val("mcode"); if (!c) return;
      document.getElementById("mcode").value = "";
      handleCode(c, true);
    };
    if (store.get("camOn")) startCam();
    renderLastResult(); renderBatchBox(); loadSummary(); loadBatchPicker();
    if (mode === "single" && batchSession) refreshBatch();
    clearInterval(refreshTimer); refreshTimer=setInterval(()=>{if(!document.hidden && $modal.hidden && document.getElementById("sum")){loadSummary();loadBatchPicker();}},15000);
  }

  async function startCam() {
    if (!window.Html5Qrcode) return toast("Scanner unavailable. Check your connection.");
    if (qr) return;
    const el = document.getElementById("reader"); if (!el) return;
    el.innerHTML = "";
    const F = window.Html5QrcodeSupportedFormats;
    try {
      qr = new Html5Qrcode("reader", {
        verbose: false,
        formatsToSupport: [F.CODE_128, F.CODE_39, F.CODE_93, F.EAN_13, F.EAN_8, F.UPC_A, F.ITF, F.CODABAR, F.QR_CODE],
        experimentalFeatures: { useBarCodeDetectorIfSupported: true },
      });
      await qr.start({ facingMode: "environment" },
        { fps: 15, qrbox: (w, h) => ({ width: Math.floor(w * 0.9), height: Math.floor(Math.min(h * 0.6, 160)) }) },
        (text) => handleCode(text, false), () => {});
      store.set("camOn", true);
    } catch (e) {
      qr = null; store.set("camOn", false);
      el.innerHTML = `<div class="cam-off" style="flex-direction:column;gap:8px;color:#fff;padding:16px;text-align:center">
        Camera unavailable. Allow browser camera permission and use HTTPS.
        <button class="primary" id="camBtn">Retry</button></div>`;
      document.getElementById("camBtn").onclick = startCam;
    }
  }
  function stopCam() {
    if (!qr) return;
    const q = qr; qr = null;
    q.stop().then(() => q.clear()).catch(() => {});
  }

  async function handleCode(raw, manual) {
    const code = String(raw).trim().toUpperCase();
    if (!code) return;
    const now = Date.now();
    if (!manual && code === lastCode && now - lastAt < 3000) return; // same barcode baar baar na pade
    lastCode = code; lastAt = now;
    if (busy) return;

    // --- Create batch mode: label list me jodo (pehle check karo ki is stage pe pehle scan to nahi hua) ---
    if (mode === "batch") {
      if (code.startsWith("B-")) {
        // Batch slip scan hui: receive mode me chale jao
        mode = "single"; batchSession = code; store.set("batchSession", code); batchData = null;
        lastResult = null; beep("ok"); viewScan(); return;
      }
      if (batchList.includes(code)) { beep("err"); toast(code + " is already in the list"); return; }
      busy = true;
      try {
        const c = await rpc("batch_precheck", { p_token: T(), p_code: code });
        if (c.status === "blocked") { beep("err"); lastResult = { type: "error", code, message: c.message }; renderLastResult(); return; }
      } catch (e) { beep("err"); toast(e.message); return; }
      finally { busy = false; }
      lastResult = null; renderLastResult();
      batchList.unshift(code); store.set("batchList", batchList); beep("ok");
      renderBatchBox(); return;
    }

    busy = true;
    try {
      if (code.startsWith("B-")) {
        // Batch slip: batch open, orders apne aap aage nahi jaate
        const r = await rpc("scan", { p_token: T(), p_code: code });
        batchSession = r.code; store.set("batchSession", batchSession);
        batchData = r; lastResult = null; beep("ok");
        renderLastResult(); renderBatchSession(); setHint();
        return;
      }
      const r = batchSession
        ? await rpc("batch_scan", { p_token: T(), p_batch_code: batchSession, p_code: code })
        : await rpc("scan", { p_token: T(), p_code: code });
      lastResult = r;
      beep(r.status === "ok" ? "ok" : r.status === "warn" ? "warn" : "err");
    } catch (e) {
      lastResult = { type: "error", message: e.message, code };
      beep("err");
    } finally { busy = false; }
    renderLastResult(); loadSummary();
    if (batchSession) refreshBatch();
  }

  function setHint() {
    const p = document.querySelector("#app > p.muted");
    if (p && mode === "single") p.textContent = batchSession
      ? "Batch " + batchSession + " is open. Scan orders in this batch."
      : "Scan an order barcode or batch slip.";
  }

  // Code ke aakhri 4 digit bade dikhao, taaki tray me label jaldi mil jaye
  function lastDigits(code) {
    const c = String(code || "");
    return `<span class="muted">${esc(c.slice(0, -4))}</span><span class="last4">${esc(c.slice(-4))}</span>`;
  }

  function remarksHtml(list) {
    if (!list || !list.length) return "";
    return `<div class="remarks">${list.map((r) => `<div>
        <div><b>${esc(r.person || "")}</b> <span class="muted">${esc(r.stage || "")} · ${esc(fmtTime(r.created_at))}${r.batch ? " · " + esc(r.batch) : ""}</span></div>
        <div>${esc(r.text)}</div>${session.user.role === "admin" && r.id ? `<button class="link danger" data-delete-remark="${Number(r.id)}">Delete message</button>` : ""}</div>`).join("")}</div>`;
  }
  function remarkForm(code, placeholder) {
    return `<form class="row remark-form" data-code="${esc(code)}" style="margin-top:8px">
        <label style="position:absolute;left:-9999px" for="rm-${esc(code)}">Remark</label>
        <input id="rm-${esc(code)}" class="grow" maxlength="500" placeholder="${esc(placeholder || "Write a note for the next stage…")}">
        <button class="primary">Send</button></form>`;
  }
  function bindRemarkForms(root, after) {
    root.querySelectorAll(".remark-form").forEach((f) => f.onsubmit = async (ev) => {
      ev.preventDefault();
      const inp = f.querySelector("input"); const text = inp.value.trim(); if (!text) return;
      try {
        await rpc("add_remark", { p_token: T(), p_code: f.dataset.code, p_text: text });
        toast("Remark sent"); inp.value = "";
        if (after) after(text);
      } catch (e) { toast(e.message); }
    });
  }

  function renderLastResult() {
    const box = document.getElementById("res"); if (!box) return;
    const r = lastResult;
    if (!r) { box.innerHTML = ""; return; }
    if (r.type === "error") {
      box.innerHTML = `<div class="result err"><div class="t">${esc(r.code)}</div><div>${esc(r.message)}</div></div>`;
      return;
    }
    const cls = r.status === "blocked" ? "err" : r.status;
    const title = r.status === "ok" ? "Order scanned successfully" : r.status === "warn" ? "Scanned with warning"
      : r.status === "already" ? "Already scanned" : "Not scanned";
    const moved = r.status === "ok" || r.status === "warn";
    box.innerHTML = `<div class="result ${cls}">
        ${r.priority ? `<div class="prio-banner">PRIORITY${r.priority_note ? " – " + esc(r.priority_note) : ""} – process first</div>` : ""}
        <div class="row between"><div class="t">${esc(r.order_no)}</div><span class="muted">${esc(title)}</span></div>
        ${r.details ? `<div>${esc(r.details)}</div>` : ""}
        ${r.status !== "ok" ? `<div style="margin-top:4px">${esc(r.message)}</div>` : ""}
        ${moved ? `<div class="muted" style="margin-top:6px">${r.prev_stage ? `Previous: ${esc(r.prev_stage)} (${esc(r.prev_user || "")}) · ${esc(fmtTime(r.prev_time))}` : "First scan recorded"}</div>` : ""}
        ${(r.remarks || []).length ? `<div style="margin-top:10px;font-weight:600">Remarks</div>${remarksHtml(r.remarks)}` : ""}
        ${moved ? `<div class="flags">
          ${["Stock unavailable", "Wrong model", "Printing issue", "Glass unavailable"].map((f) => `<button data-flag="${esc(f)}">${esc(f)}</button>`).join("")}
        </div>` : ""}
        ${remarkForm(r.order_no)}
      </div>
      ${moved ? `<div class="row" style="margin-top:8px"><button id="undo" class="grow">Undo scan</button></div>` : ""}`;
    box.querySelectorAll("[data-flag]").forEach((b) => b.onclick = async () => {
      const reason = b.dataset.flag;
      try { await rpc("flag_order", { p_token: T(), p_code: r.order_no, p_reason: reason }); toast("Issue reported: " + reason); b.disabled = true; }
      catch (e) { toast(e.message); }
    });
    bindRemarkForms(box, (text) => {
      r.remarks = [{ text, person: session.user.name, stage: session.user.stage_name, created_at: new Date().toISOString() }].concat(r.remarks || []);
      renderLastResult();
    });
    const u = document.getElementById("undo");
    if (u) u.onclick = async () => {
      try {
        const x = await rpc("undo_last", { p_token: T() });
        toast(x.undone + " scan(s) undone"); lastResult = null; renderLastResult(); loadSummary();
        if (batchSession) refreshBatch();
      } catch (e) { toast(e.message); }
    };
  }

  // ---------- batch receive ----------
  async function refreshBatch() {
    if (!batchSession) return;
    try { batchData = await rpc("batch_open", { p_token: T(), p_code: batchSession }); }
    catch (e) { toast(e.message); batchSession = null; batchData = null; store.del("batchSession"); }
    renderBatchSession();
  }
  function closeBatch() {
    batchSession = null; batchData = null; store.del("batchSession");
    lastResult = null; renderLastResult(); renderBatchSession(); setHint();
  }

  // ---- 500+ labels wale batch ke liye: dropdown + last digits search + limited rows ----
  const SHOW_ROWS = 50;
  let pendOpen = true, pendQ = "";
  const isAdmin = () => session && session.user.role === "admin";
  const isBoss = () => session && ["admin", "supervisor"].includes(session.user.role);
  function filterList(list, q) {
    q = String(q || "").trim().toUpperCase();
    if (!q) return list;
    return list.filter((x) => String(x.order_no || "").toUpperCase().includes(q) || String(x.awb || "").toUpperCase().includes(q) || String(x.details || "").toUpperCase().includes(q));
  }
  const prioBadge = (x) => (x.priority ? ` <span class="prio-badge">PRIORITY</span>` : "");
  function pendRowsHtml(pend) {
    const f = filterList(pend, pendQ), shown = f.slice(0, SHOW_ROWS);
    return (shown.map((x) => `<div class="${x.priority ? "prio-row" : ""}">
        <div class="grow"><div>${esc(x.order_no)} <span class="ns-badge">NOT SCANNED</span>${prioBadge(x)}</div>
          <div class="muted">${x.awb && x.awb !== x.order_no ? "AWB …" + esc(String(x.awb).slice(-4)) + " · " : ""}${esc(x.details || "")} · ${esc(x.person || "")}</div></div>
        <span class="muted">Scan barcode</span></div>`).join("")
      || `<div class="muted" style="background:#fff">"${esc(pendQ)}" — no matching label</div>`)
      + (f.length > SHOW_ROWS ? `<div class="muted" style="background:#fff">+ ${f.length - SHOW_ROWS} more labels. Search by last digits.</div>` : "");
  }
  function bindAddButtons(root) {
    root.querySelectorAll("[data-add]").forEach((b) => b.onclick = () => handleCode(b.dataset.add, true));
  }

  function renderBatchSession() {
    const box = document.getElementById("batchBox"); if (!box || mode !== "single") return;
    const d = batchData;
    if (!batchSession || !d) { box.innerHTML = ""; return; }
    const pend = d.pending || [], recv = d.received || [], behind = d.behind || [];
    const behindN = behind.reduce((a, x) => a + x.n, 0);
    box.innerHTML = `
      <div class="card" style="margin-top:12px;border:2px solid #2563EB">
        <div class="row between"><div><div class="muted">Active scanning batch</div><h1>${esc(d.code)}</h1></div>
          <button id="bsClose">Close scanning session</button></div>
        <div class="muted" style="margin-top:4px"><b style="color:#111827">${d.total} order batch</b> created · ${esc(d.created_by || "")}${d.created_stage ? " (" + esc(d.created_stage) + ")" : ""} · ${esc(fmtTime(d.created_at))}</div>
        <div class="grid3" style="margin-top:12px">
          <div class="card stat" style="background:#ECFDF5"><b style="color:#047857">${recv.length + Number(d.ahead || 0)}</b><span>Stage reached (incl. ahead)</span></div>
          <div class="card stat" style="background:#FEF2F2"><b style="color:#B91C1C">${pend.length}</b><span>Not scanned</span></div>
          <div class="card stat" style="background:#F3F4F6"><b>${d.ahead}</b><span>Moved ahead</span></div>
        </div>
        ${behindN ? `<details class="alert amber">
            <summary><b>${behindN} labels waiting upstream</b> – not ready for your stage (view)</summary>
            ${behind.map((x) => `<div style="margin-top:6px"><b>${esc(x.person || x.stage)}</b> (${esc(x.stage)}) holds ${x.n}:
              <div class="muted">${(x.orders || []).slice(0, 100).map(esc).join(", ")}${x.n > 100 ? " … +" + (x.n - 100) + " more" : ""}</div></div>`).join("")}
          </details>` : ""}
        ${pend.length ? `
          <details class="nsbox" id="nsbox" ${pendOpen ? "open" : ""}>
            <summary><span class="ns-dot"></span>${pend.length} label NOT SCANNED <span class="muted">(${pendOpen ? "close" : "open"})</span></summary>
            <p class="muted" style="margin:8px 0 6px">${esc(d.prev_stage || "Previous stage")} labels. Search by the <b>last 4 digits</b> to locate a label.</p>
            <label for="pendQ" style="position:absolute;left:-9999px">Find label</label>
            <input id="pendQ" inputmode="search" placeholder="Search order, AWB or model" value="${esc(pendQ)}" autocomplete="off">
            <div class="list notscanned" id="pendList" style="margin-top:8px;max-height:380px;overflow:auto">${pendRowsHtml(pend)}</div>
          </details>
          <div style="height:10px"></div>
          <p class="muted">Each order must be scanned individually.</p>`
        : `<div class="result ok"><div class="t">${recv.length ? "No ready orders remaining" : "No labels ready for your stage yet"}</div></div>`}
        ${recv.length ? `<details style="margin-top:10px"><summary class="muted">Currently recorded at my stage (${recv.length}) view</summary>
            <div class="list" style="margin-top:6px;border:1px solid #F0F1F3;max-height:300px;overflow:auto">${recv.slice(0, 100).map((x) => `<div><span class="grow">${esc(x.order_no)}${prioBadge(x)}</span><span class="muted">${esc(x.person || "")}</span></div>`).join("")}
            ${recv.length > 100 ? `<div class="muted">+ ${recv.length - 100} more</div>` : ""}</div></details>` : ""}
        ${isAdmin() ? `<button id="bsManage" style="margin-top:10px;width:100%">Manage batch orders</button>` : ""}
        <div style="margin-top:14px;font-weight:600">Batch remarks</div>
        ${remarksHtml(d.remarks) || `<div class="muted">No remarks yet</div>`}
        ${remarkForm(d.code, "Write a batch update…")}
      </div>`;
    document.getElementById("bsClose").onclick = () => { pendQ = ""; closeBatch(); };
    bindAddButtons(box);
    const ns = document.getElementById("nsbox");
    if (ns) ns.addEventListener("toggle", () => {
      pendOpen = ns.open;
      const hint = ns.querySelector("summary .muted"); if (hint) hint.textContent = "(" + (pendOpen ? "close" : "open") + ")";
    });
    const pq = document.getElementById("pendQ");
    if (pq) pq.oninput = () => {
      pendQ = pq.value;
      const pl = document.getElementById("pendList"); pl.innerHTML = pendRowsHtml(pend); bindAddButtons(pl);
    };
    const all = document.getElementById("bsAll");
    if (all) all.onclick = async () => {
      if (!confirm(`Receive ${pend.length} labels without scanning?`)) return;
      try { const x = await rpc("batch_receive_all", { p_token: T(), p_batch_code: d.code }); toast(x.received + " labels received"); beep("ok"); refreshBatch(); loadSummary(); }
      catch (e) { toast(e.message); }
    };
    const mg = document.getElementById("bsManage");
    if (mg) mg.onclick = () => openBatchManage(d.code, () => refreshBatch());
    bindRemarkForms(box, () => refreshBatch());
  }

  // ---------- batch banao ----------
  function renderBatchBox() {
    const box = document.getElementById("batchBox"); if (!box) return;
    if (mode !== "batch") { if (!batchSession) box.innerHTML = ""; return; }
    const shown = batchList.slice(0, 30);
    box.innerHTML = `
      <div class="card" style="margin-top:12px">
        <details ${batchList.length <= 30 ? "open" : ""}>
          <summary class="row between" style="display:flex"><b>${batchList.length} labels scanned</b><span class="muted">View list</span></summary>
          <div class="list" style="margin-top:8px;max-height:300px;overflow:auto;border:1px solid #F0F1F3">
            ${shown.map((c) => `<div><span class="grow">${esc(c)}</span><button class="link danger" data-x="${esc(c)}" aria-label="Remove ${esc(c)}">✕</button></div>`).join("") || `<div class="muted">No labels yet</div>`}
            ${batchList.length > 30 ? `<div class="muted">+ ${batchList.length - 30} more labels in the list</div>` : ""}
          </div>
          ${batchList.length ? `<button class="link danger" id="bclear" style="margin-top:6px">Clear all</button>` : ""}
        </details>
        <div style="height:10px"></div>
        <button class="primary big" id="bmake" ${batchList.length ? "" : "disabled"}>${batchList.length} order batch — create</button>
      </div>`;
    box.querySelectorAll("[data-x]").forEach((b) => b.onclick = () => {
      batchList = batchList.filter((c) => c !== b.dataset.x); store.set("batchList", batchList); renderBatchBox();
    });
    const clr = document.getElementById("bclear");
    if (clr) clr.onclick = () => { if (confirm("Clear all labels from the list?")) { batchList = []; store.set("batchList", batchList); renderBatchBox(); } };
    document.getElementById("bmake").onclick = async () => {
      try {
        const r = await rpc("create_batch", { p_token: T(), p_codes: batchList });
        batchList = []; store.set("batchList", batchList); renderBatchBox(); loadSummary();
        showSlip(r.code, r.count, r.skipped || []); loadBatchPicker();
      } catch (e) { toast(e.message); }
    };
  }

  function slipSvg(code) {
    const svg = document.createElementNS("http://www.w3.org/2000/svg", "svg");
    try { window.JsBarcode(svg, code, { format: "CODE128", height: 70, width: 2.4, fontSize: 18, margin: 8 }); } catch (e) {}
    return svg.outerHTML;
  }
  function showSlip(code, count, skipped) {
    const u = session.user;
    const html = `<div class="slip"><div style="font-size:22px;font-weight:700">${esc(code)}</div>
      ${slipSvg(code)}<div style="font-size:20px;font-weight:700">${count} order batch</div>
      <div>${esc(u.name)} · Order Received · ${esc(fmtTime(new Date()))}</div></div>`;
    $modal.innerHTML = `<div class="sheet"><h1>${count} order batch created</h1>
      <p class="muted">Print this slip for the tray. The next stage can scan it to open the batch.</p>
      ${skipped.length ? `<div class="alert amber"><b>${skipped.length} labels not added:</b>${skipped.map((s) => `<div>${esc(s.order_no)} – ${esc(s.message)}</div>`).join("")}</div>` : ""}
      ${html}
      <div class="grid2" style="margin-top:14px"><button id="pclose">Close</button><button class="primary" id="pprint">Print slip</button></div></div>`;
    $modal.hidden = false;
    document.getElementById("pclose").onclick = () => { $modal.hidden = true; };
    document.getElementById("pprint").onclick = () => { $print.innerHTML = html; window.print(); };
  }

  async function loadSummary() {
    const box = document.getElementById("sum"); if (!box) return;
    const pbox = document.getElementById("prio");
    try {
      const s = await rpc("my_summary", { p_token: T() });
      const pr = s.priority || [];
      if (pbox) pbox.innerHTML = pr.length ? `<div class="prio-box">
          <div class="row between"><b>PRIORITY orders (${pr.length}) – process these first</b></div>
          ${pr.slice(0, 10).map((x) => `<div class="prio-item">
            <div>${lastDigits(x.order_no)}</div>
            <div class="muted">${x.here ? "<b style='color:#B91C1C'>At your stage</b>" : "Incoming · " + esc(x.stage || "Not scanned") + (x.person ? " – " + esc(x.person) : "")}${x.priority_note ? " · " + esc(x.priority_note) : ""}</div>
          </div>`).join("")}
          ${pr.length > 10 ? `<div class="muted">+ ${pr.length - 10} more</div>` : ""}</div>` : "";
      box.innerHTML = `
        <div class="grid2" style="margin-top:14px">
          <div class="card stat"><b>${s.taken_today}</b><span>Scanned today</span></div>
          <div class="card stat"><b style="color:#B45309">${s.with_me}</b><span>Last recorded with me</span></div>
        </div>
        <p><a href="#chain">View my pending orders and models</a></p><h2>Recent scans</h2>
        <div class="list">${(s.recent || []).map((x) => `<div><div class="grow"><b>${esc(x.order_no)}</b>
          <div class="muted">${esc(x.details || "")}${x.batch ? " · " + esc(x.batch) : ""}</div></div>
          <span class="muted">${esc(fmtTime(x.created_at))}</span></div>`).join("") || `<div class="muted">No scans yet</div>`}</div>`;
    } catch (e) { box.innerHTML = `<p class="muted">${esc(e.message)}</p>`; }
  }

  // ---------- admin / supervisor control ----------
  // Default: jis stage pe just now hai uske baad wala stage
  function nextStageId(stages, curName) {
    const i = stages.findIndex((s) => s.name === curName);
    const n = stages[i + 1] || stages[i] || stages[0];
    return n ? n.id : null;
  }
  function stageOptions(stages, sel) {
    return stages.map((s) => `<option value="${s.id}" ${s.id === sel ? "selected" : ""}>${esc(stageDisplay(s.name))}</option>`).join("");
  }
  async function doAdminMove(codes, stageVal, note, batchCode) {
    if (!isAdmin()) throw new Error("Admin only");
    if (!note || !note.trim()) throw new Error("Override reason required");
    const isCancel = stageVal === "cancel";
    const what = codes.length === 1 ? codes[0] : codes.length + " orders";
    if (!confirm(isCancel ? `${what} — cancel these orders?` : `${what} — move to the selected stage?`)) return false;
    const r = await rpc("admin_move", { p_token: T(), p_codes: codes, p_stage_id: isCancel ? null : Number(stageVal),
      p_note: note || null, p_batch_code: batchCode || null });
    toast(r.moved + " orders updated" + ((r.missing || []).length ? " · not found: " + r.missing.join(", ") : ""));
    return true;
  }
  function closeModal() { clearInterval(journeyTimer); journeyGeneration++; $modal.hidden = true; $modal.innerHTML = ""; }

  async function loadBatchPicker(){
    const box=document.getElementById("myBatches"); if(!box)return;
    try { const rows=await rpc("chain_batches",{p_token:T()}); if(!box.isConnected)return;
      const oldDate=box.querySelector("#batchDateFilter")?.value||"";
      box.innerHTML=`<h2>Day-wise batches</h2><div class="card"><input id="batchDateFilter" type="date"><div id="batchPickerRows"></div></div>`;
      const draw=()=>{const date=box.querySelector("#batchDateFilter").value; const list=box.querySelector("#batchPickerRows");
        list.innerHTML=rows.filter(b=>!date||new Intl.DateTimeFormat("en-CA",{timeZone:"Asia/Kolkata",year:"numeric",month:"2-digit",day:"2-digit"}).format(new Date(b.created_at))===date).map(b=>`<div class="card"><b>${esc(b.code)}</b> · ${esc(fmtTime(b.created_at))}<div>${b.total} total · ${b.shipped} shipped · ${b.total-b.shipped} pending</div><button data-progress="${esc(b.code)}">Done / Pending journey</button> ${b.finished_at?"Finished":`<button data-open-batch="${esc(b.code)}">Open for scanning</button>`}</div>`).join("")||"No batches";
        list.querySelectorAll("[data-progress]").forEach(b=>b.onclick=()=>openBatchManage(b.dataset.progress));
        list.querySelectorAll("[data-open-batch]").forEach(b=>b.onclick=()=>{mode="single";batchSession=b.dataset.openBatch;store.set("batchSession",batchSession);batchData=null;viewScan();});};
      box.querySelector("#batchDateFilter").value=oldDate;box.querySelector("#batchDateFilter").onchange=draw;draw();
    }catch(e){box.textContent=e.message;}
  }
  // Read-only batch journey; current holder and historical scans are separate.
  function journeyState(o,s) {
    if (s.position===1) return "imported";
    if(o.position>=s.position) return o.scanned.includes(s.id)?"scanned":"override";
    return o.position===s.position-1?"ready":"waiting";
  }
  let journeyTimer, journeyGeneration=0;
  async function openBatchManage(code, after, initialStage, initialFilter) {
    clearInterval(journeyTimer); const gen=++journeyGeneration;
    let v; try{v=await rpc("chain_batch_progress",{p_token:T(),p_code:code});}catch(e){return toast(e.message);}
    if(gen!==journeyGeneration)return;
    const stage=initialStage||v.my_stage||v.stages[0].id;
    $modal.innerHTML=`<div class="sheet journey"><div class="row between"><h1>${esc(v.code)}</h1><button id="mclose">Close</button></div><p class="muted">${esc(fmtTime(v.created_at))} · Original batch: <b>${v.total} orders</b> · ${v.finished_at?"Finished":"Active"}</p><div id="journeyLive" class="muted"></div><div id="progressCounts"></div><h2>Order details</h2><label>Stage</label><select id="progressStage">${v.stages.map(s=>`<option value="${s.id}" ${s.id===stage?"selected":""}>${esc(stageDisplay(s.name))}</option>`).join("")}</select><label>Filter</label><select id="progressFilter">${[["pending","Pending (all)"],["ready","Ready to scan"],["waiting","Waiting previous stage"],["done","Done (including overrides)"],["scanned","Physical scans"],["override","Admin override / bypass"],["held","Currently at stage"],["all","All orders"]].map(([k,l])=>`<option value="${k}">${l}</option>`).join("")}</select><label>Scanned by (for done list)</label><select id="journeyPerson"><option value="">All employees</option></select><input id="progressQuery" placeholder="Search model, order, AWB, holder"><div id="progressRows"></div>${isAdmin()&&!v.finished_at?`<h2>Admin override</h2><input id="overrideCodes" placeholder="Order ID / AWB (comma separated)"><select id="overrideStage">${stageOptions(v.stages)}</select><input id="overrideReason" placeholder="Reason required"><button id="overrideGo" class="primary">Override selected orders</button>`:""}</div>`;
    $modal.hidden=false; const get=id=>document.getElementById(id); get("mclose").onclick=closeModal; get("progressFilter").value=initialFilter||"pending";
    const done=st=>["scanned","override","imported"].includes(st);
    function people(){const sel=get("journeyPerson"),old=sel.value,s=v.stages.find(s=>s.id===Number(get("progressStage").value));const names=new Map();v.orders.forEach(o=>(o.history||[]).filter(e=>!e.undone&&e.stage_id===s.id).forEach(e=>names.set(e.user_id,e.person)));sel.innerHTML='<option value="">All employees</option>'+Array.from(names,([id,n])=>`<option value="${id}">${esc(n)}</option>`).join("");if(names.has(Number(old)))sel.value=old;}
    function draw(){const s=v.stages.find(s=>s.id===Number(get("progressStage").value));if(!s)return;const f=get("progressFilter").value,q=get("progressQuery").value.toLowerCase(),person=get("journeyPerson").value;const rows=v.orders.filter(o=>{const st=journeyState(o,s);return (f==="all"||f===st||(f==="pending"&&!done(st))||(f==="done"&&done(st))||(f==="held"&&o.position===s.position&&!o.done))&&(!person||(o.history||[]).some(e=>!e.undone&&e.stage_id===s.id&&String(e.user_id)===person))&&JSON.stringify(o).toLowerCase().includes(q);});get("progressRows").innerHTML=`<h2>${rows.length} orders · ${esc(stageDisplay(s.name))}</h2>`+rows.map(o=>`<div class="card journey-order"><button class="link" data-journey-order="${esc(o.code)}"><b>${esc(o.code)}</b></button> · ${esc(o.details||"Model not imported")}<div class="muted">AWB: ${esc(o.awb||"—")} · ${esc(journeyState(o,s))}</div><div>Last recorded: ${esc(o.stage||"Unscanned")} · ${esc(o.holder||"Unassigned")} · ${esc(fmtTime(o.stage_since))}</div><details><summary>Full order journey</summary>${(o.history||[]).map(e=>`<div class="journey-event"><b>${esc((v.stages.find(t=>t.id===e.stage_id)||{}).name||"Stage")}</b> · ${esc(e.person)}<div class="muted">${esc(fmtTime(e.at))} · ${e.undone?"Undone":e.override?"Admin override":(v.stages.find(t=>t.id===e.stage_id)||{}).position===1?"Automatic import":"Barcode scan"}</div></div>`).join("")||"No history"}</details></div>`).join("")||`<p class="muted">No matching orders</p>`;get("progressRows").querySelectorAll("[data-journey-order]").forEach(b=>b.onclick=()=>{closeModal();goSearch(b.dataset.journeyOrder);});}
    function counts(){get("progressCounts").innerHTML=v.stages.map(s=>{const n=v.orders.filter(o=>done(journeyState(o,s))).length,r=v.orders.filter(o=>journeyState(o,s)==="ready").length,w=v.total-n-r,ov=v.orders.filter(o=>journeyState(o,s)==="override").length;const actors=new Map((s.people||[]).map(p=>[p.id,{name:p.name,assigned:true,codes:new Set()}]));v.orders.forEach(o=>(o.history||[]).filter(e=>e.stage_id===s.id&&!e.undone&&!e.override).forEach(e=>{if(!actors.has(e.user_id))actors.set(e.user_id,{name:e.person,codes:new Set()});actors.get(e.user_id).codes.add(o.code);}));return `<div class="journey-step"><div class="journey-number">${s.position}</div><div class="card journey-card"><b>${esc(stageDisplay(s.name))}</b><div class="muted">${s.position===1?"Automatic batch import":esc(s.assigned||"Not assigned")} · Original total ${v.total}</div><div class="journey-track"><i style="width:${v.total?100*n/v.total:0}%"></i></div><div class="journey-actions">${[["done",n,"Done"],["pending",v.total-n,"Pending"],["ready",r,"Ready"],["waiting",w,"Waiting"],["held",v.orders.filter(o=>o.position===s.position&&!o.done).length,"Here"],["override",ov,"Override"]].map(([k,c,l])=>`<button data-js="${s.id}" data-jf="${k}"><b>${c}</b> ${l}</button>`).join("")}</div>${Array.from(actors,([id,p])=>`<div class="journey-person"><b>${esc(p.name)}</b> · ${p.assigned?"Assigned":"Past scanner"} · <button class="link" data-js="${s.id}" data-jf="done" data-jp="${id}">${p.codes.size} recorded</button>${p.assigned?` · <button class="link" data-js="${s.id}" data-jf="pending">${v.total-n} shared stage pending</button>`:""}</div>`).join("")}</div></div>`;}).join("");get("progressCounts").querySelectorAll("[data-js]").forEach(b=>b.onclick=()=>{get("progressStage").value=b.dataset.js;get("progressFilter").value=b.dataset.jf;people();get("journeyPerson").value=b.dataset.jp||"";draw();get("progressRows").scrollIntoView({block:"start",behavior:"smooth"});});}
    get("progressStage").onchange=()=>{people();draw();};get("progressFilter").onchange=()=>{get("journeyPerson").value="";draw();};get("journeyPerson").onchange=draw;get("progressQuery").oninput=draw;people();counts();draw();get("journeyLive").textContent="Updated: "+fmtTime(new Date());
    let busy=false;async function refresh(){if(busy||gen!==journeyGeneration||$modal.hidden)return;busy=true;try{const next=await rpc("chain_batch_progress",{p_token:T(),p_code:code});if(gen!==journeyGeneration||$modal.hidden)return;const changed=JSON.stringify(next)!==JSON.stringify(v);v=next;if(changed){people();counts();draw();}get("journeyLive").textContent="Live · "+fmtTime(new Date());}catch(e){if(gen===journeyGeneration&&get("journeyLive"))get("journeyLive").textContent="Refresh failed — last data shown";}finally{busy=false;}}
    if(initialFilter)get("progressRows").scrollIntoView({block:"start"});
    journeyTimer=setInterval(()=>{if(!document.hidden)refresh();},10000);
    if(get("overrideGo"))get("overrideGo").onclick=async()=>{try{const codes=get("overrideCodes").value.toUpperCase().split(/[,\s]+/).filter(Boolean);if(!codes.length)return toast("Enter order ID / AWB");if(await doAdminMove(codes,get("overrideStage").value,get("overrideReason").value,v.code)){if(after)after();await refresh();}}catch(e){toast(e.message);}};
  }
  function goSearch(code) {
    store.set("lastSearch", code);
    if ((location.hash || "").slice(1) === "search") viewSearch(); else location.hash = "#search";
  }

  // ---------- dashboard ----------
  async function viewDash() {
    $app.innerHTML = `<div class="center muted">Loading…</div>`;
    let selectedBatch="", selectedDate="", batchMode="active", busy=false;
    const load = async () => {
      if(busy)return; busy=true;
      try {
      let d;
      try { d = await rpc("dashboard", { p_token: T() }); } catch (e) { return showError(e); }
      if ((location.hash || "").slice(1) !== "dash") return;
      const pr = d.priority || [];
      $app.innerHTML = `
        <div class="row between"><div><div class="muted">Live · ${esc(fmtTime(new Date()))}</div><h1>Production</h1></div>
          <button id="rf">Refresh</button></div>
        <div class="grid3" style="margin-top:14px">
          <div class="card stat" style="background:#111827;color:#fff"><b>${d.in_progress}</b><span style="color:#D1D5DB">In production</span></div>
          <div class="card stat"><b style="color:#047857">${d.packed_today}</b><span>Shipped today</span></div>
          <div class="card stat"><b style="color:#B91C1C">${d.stuck}</b><span>Delayed</span></div>
        </div>
        <h2>Priority orders (${pr.length})</h2>
        <div class="prio-box" style="margin-top:0">
          ${pr.map((x) => `<div class="prio-item row">
              <div class="grow"><button class="link" style="padding:0" data-go="${esc(x.order_no)}"><b>${esc(x.order_no)}</b></button>
                <div class="muted">${esc(x.stage || "Not scanned")}${x.person ? " – " + esc(x.person) : ""}${x.stage_since ? " · " + esc(ago(x.stage_since)) + " ago" : ""}${x.priority_note ? " · " + esc(x.priority_note) : ""}</div></div>
              <button class="link danger" data-unprio="${esc(x.order_no)}">Remove</button></div>`).join("") || `<div class="muted">No priority orders</div>`}
          <form id="pf" class="row" style="margin-top:10px;flex-wrap:wrap">
            <label for="pcode" style="position:absolute;left:-9999px">Order ID</label>
            <input id="pcode" class="grow" placeholder="Order ID / AWB (comma separated)">
            <input id="pnote" class="grow" placeholder="Reason (optional)">
            <button class="primary">Set priority</button></form>
        </div>
        <section class="card dash-progress"><div class="row between"><div><h1>Batch progress</h1><div class="muted">Original quantity · stage completion · pending orders</div></div><a href="#chain">Full chain</a></div>
        <div class="dash-filters"><label>Batch date (IST)<input type="date" id="dashDate"></label><label>Show<select id="dashMode"><option value="active">Active batches</option><option value="all">All batches</option></select></label><label>Batch<select id="dashBatch"></select></label></div>
        <div id="dashProgressLive" class="muted" role="status"></div><div id="dashProgressRows"></div></section>
        <section class="card dash-current"><h2>Pending at each stage</h2><p class="muted">Orders ready for this stage, not yet scanned. Selected batch only.</p><div id="dashPendingIds">Select a batch above.</div></section>
        ${d.stuck_list.length ? `<h2>Delayed orders</h2><div class="list">${d.stuck_list.map((x) => `<div>
            <div class="grow"><button class="link" style="padding:0" data-go="${esc(x.order_no)}"><b>${esc(x.order_no)}</b></button><div class="muted">${esc(x.stage)} · ${esc(x.person || "")}</div></div>
            <span style="color:#B91C1C;font-size:13px">${esc(ago(x.stage_since))}</span></div>`).join("")}</div>` : ""}
        ${d.flags.length ? `<h2>Problems (flags)</h2><div class="list">${d.flags.map((f) => `<div>
            <div class="grow"><button class="link" style="padding:0" data-go="${esc(f.order_no)}"><b>${esc(f.order_no)}</b></button> · ${esc(f.reason)}<div class="muted">${esc(f.person || "")} · ${esc(fmtTime(f.created_at))}</div></div>
            <button class="link" data-res="${f.id}">Solve</button></div>`).join("")}</div>` : ""}
        <h2>Team conversation</h2>
        <div class="card">${remarksHtml((d.remarks || []).map((r) => Object.assign({}, r, { batch: r.target }))) || `<div class="muted">No remarks yet</div>`}</div>`;
      const dateEl=document.getElementById("dashDate"), modeEl=document.getElementById("dashMode"), batchEl=document.getElementById("dashBatch"), rowsEl=document.getElementById("dashProgressRows"), liveEl=document.getElementById("dashProgressLive");
      dateEl.value=selectedDate; modeEl.value=batchMode;
      let progressSeq=0, batches=[];
      async function drawProgress(){
        const seq=++progressSeq, code=selectedBatch;
        if(!code){document.getElementById("dashPendingIds").textContent="No matching batches";rowsEl.innerHTML='<p class="muted">No matching batches</p>';return;}
        liveEl.textContent="Updating batch…";
        try{
          const v=await rpc("chain_batch_progress",{p_token:T(),p_code:code});
          if(seq!==progressSeq||!rowsEl.isConnected)return;
          const doneState=o=>["imported","scanned","override"].includes(o);
          const total=v.total, shipped=v.orders.filter(o=>o.done).length;
          rowsEl.innerHTML=`<div class="row between dash-batch-title"><div><h1>${esc(v.code)}</h1><div class="muted">${esc(fmtTime(v.created_at))} · ${v.finished_at?"Finished":"Active"}</div></div><button id="dashFullJourney">Full journey</button></div>
          <div class="grid3 dash-totals"><div class="stat"><b>${total}</b><span>Active batch orders</span></div><div class="stat"><b class="dash-green">${shipped}</b><span>Shipped</span></div><div class="stat"><b class="dash-red">${total-shipped}</b><span>Remaining</span></div></div>
          ${v.stages.map(st=>{const n=v.orders.filter(o=>doneState(journeyState(o,st))).length,ready=v.orders.filter(o=>journeyState(o,st)==="ready").length,waiting=total-n-ready,ov=v.orders.filter(o=>journeyState(o,st)==="override").length,pct=total?Math.round(n*100/total):0;return `<div class="dash-stage"><div class="row between"><div class="grow"><b>${st.position}. ${esc(stageDisplay(st.name))}</b><div class="muted">${st.position===1?"Admin · Automatic import":esc(st.assigned||"Not assigned")}</div></div><b>${pct}%</b></div><div class="journey-track" role="progressbar" aria-label="${esc(stageDisplay(st.name))} completion" aria-valuenow="${pct}" aria-valuemin="0" aria-valuemax="100"><i style="width:${pct}%"></i></div><div class="dash-metrics">${[["done",n,"Done"],["pending",total-n,"Pending"],["ready",ready,"Ready to scan"],["waiting",waiting,"Previous pending"]].map(([f,num,label])=>`<button data-dstage="${st.id}" data-dfilter="${f}" class="dash-metric ${f}"><b>${num}</b><span>${label}</span></button>`).join("")}</div>${ov?`<div class="muted">${ov} admin bypass / override included in Done</div>`:""}</div>`;}).join("")}`;
          const pendingBox=document.getElementById("dashPendingIds");if(pendingBox){pendingBox.innerHTML=v.stages.map(st=>{const ready=v.orders.filter(o=>journeyState(o,st)==="ready");return `<details class="ov-accordion" data-pending-stage="${st.id}"><summary>${esc(stageDisplay(st.name))} · ${esc(st.assigned||"Unassigned")} <b>${ready.length}</b></summary><div class="ov-id-list">${ready.map(o=>`<button class="link" data-pending-code="${esc(o.code)}">${esc(o.code)}</button>`).join("")||'<span class="muted">No ready orders</span>'}</div></details>`;}).join("");pendingBox.querySelectorAll("[data-pending-code]").forEach(b=>b.onclick=()=>goSearch(b.dataset.pendingCode));}
          rowsEl.querySelector("#dashFullJourney").onclick=()=>openBatchManage(code,load);
          rowsEl.querySelectorAll("[data-dstage]").forEach(b=>b.onclick=()=>openBatchManage(code,load,Number(b.dataset.dstage),b.dataset.dfilter));
          liveEl.textContent="Live · "+fmtTime(new Date());
        }catch(e){if(seq===progressSeq&&rowsEl.isConnected)liveEl.textContent="Batch update failed: "+e.message;}
      }
      function choose(){const filtered=batches.filter(b=>(batchMode==="all"||!b.finished_at)&&(!selectedDate||new Intl.DateTimeFormat("en-CA",{timeZone:"Asia/Kolkata",year:"numeric",month:"2-digit",day:"2-digit"}).format(new Date(b.created_at))===selectedDate));if(!filtered.some(b=>b.code===selectedBatch))selectedBatch=filtered[0]?.code||"";batchEl.innerHTML=filtered.map(b=>`<option value="${esc(b.code)}">${esc(b.label?b.label+" · "+b.code:b.code)} · ${b.total} orders</option>`).join("")||'<option value="">No batches</option>';batchEl.value=selectedBatch;drawProgress();}
      dateEl.onchange=()=>{selectedDate=dateEl.value;choose();};modeEl.onchange=()=>{batchMode=modeEl.value;choose();};batchEl.onchange=()=>{selectedBatch=batchEl.value;drawProgress();};
      try{batches=await rpc("chain_batches",{p_token:T()});if(rowsEl.isConnected)choose();}catch(e){if(rowsEl.isConnected)liveEl.textContent=e.message;}
      document.getElementById("rf").onclick = load;
      $app.querySelectorAll("[data-res]").forEach((b) => b.onclick = async () => {
        try { await rpc("resolve_flag", { p_token: T(), p_flag_id: Number(b.dataset.res) }); load(); } catch (e) { toast(e.message); }
      });
      $app.querySelectorAll("[data-go]").forEach((b) => b.onclick = () => goSearch(b.dataset.go));
      $app.querySelectorAll("[data-manage]").forEach((b) => b.onclick = () => openBatchManage(b.dataset.manage, load));
      $app.querySelectorAll("[data-unprio]").forEach((b) => b.onclick = async () => {
        try { await rpc("set_priority", { p_token: T(), p_codes: [b.dataset.unprio], p_on: false, p_note: null }); toast("Priority removed"); load(); }
        catch (e) { toast(e.message); }
      });
      document.getElementById("pf").onsubmit = async (ev) => {
        ev.preventDefault();
        const codes = val("pcode").split(/[,\s]+/).filter(Boolean); if (!codes.length) return;
        try { const r = await rpc("set_priority", { p_token: T(), p_codes: codes, p_on: true, p_note: val("pnote") || null }); toast(r.updated + " orders prioritized"); load(); }
        catch (e) { toast(e.message); }
      };
      } finally {busy=false;}
    };
    await load();
    if((location.hash||"").slice(1)==="dash")refreshTimer = setInterval(() => { if (!document.hidden && $modal.hidden && !document.activeElement.matches("input,select,textarea") && !$app.querySelector(".ov-accordion[open]")) load(); }, 15000);
  }

  function downloadChain(name,data,type) { const a=document.createElement("a"); a.href=URL.createObjectURL(new Blob([data],{type})); a.download=name; a.click(); setTimeout(()=>URL.revokeObjectURL(a.href),1000); }
  document.addEventListener("click",async e=>{const b=e.target.closest("[data-delete-remark]");if(!b)return;if(!confirm("Permanently delete this message?"))return;try{await rpc("delete_chain_remark",{p_token:T(),p_id:Number(b.dataset.deleteRemark)});b.parentElement.remove();toast("Message deleted");}catch(err){toast(err.message);}});
  async function viewChain(employeeMode=false){
    $app.innerHTML=`<section class="pc-hero"><div class="pc-kicker">PRODUCTION WORKSPACE</div><h1>Batch journey</h1><p>Track every order, stage and employee.</p><div id="pcIdentity"></div></section><section class="card pc-controls"><label>Batch date (IST)<input type="date" id="pcDate"></label><label>Batch<select id="pcBatch"></select></label><label>Stage view<select id="pcStage"></select></label><button id="pcRefresh">Refresh</button></section><div id="pcLive" role="status" class="muted"></div><div id="pcBody">Loading…</div><section class="card pc-orders"><div class="row between"><h1>Order details</h1><button id="pcExport">Export CSV</button></div><div class="pc-controls"><label>Status<select id="pcFilter"><option value="all">All orders</option><option value="done">Done</option><option value="pending">Pending</option><option value="eligible">Previous stage cleared</option><option value="ready">Ready to scan</option><option value="waiting">Not received from previous stage</option><option value="mine">Scanned by me</option><option value="override">Admin override</option></select></label><label>Search<input id="pcQuery" placeholder="Order ID, AWB, model, employee"></label></div><div id="pcRows"></div></section>`;
    const el=id=>document.getElementById(id), root=el("pcBody"); let batches=[],v=null,shown=[],busy=false,queued=false,seq=0,selected="",stage="",filter="all",personFilter="";
    const orderSection=el("pcRows").closest("section"); const dialog=document.createElement("dialog");dialog.className="pc-details-dialog";dialog.innerHTML='<div class="row between"><h2>Order details</h2><button type="button" id="pcDialogClose">Close</button></div>';orderSection.before(dialog);dialog.append(orderSection);el("pcDialogClose").onclick=()=>dialog.close();dialog.addEventListener("click",e=>{if(e.target===dialog)dialog.close();});
    function showDetails(s,f,p=""){stage=String(s);personFilter=p;el("pcStage").value=stage;el("pcFilter").value=f;el("pcQuery").value="";drawRows();if(!dialog.open)dialog.showModal();}

    const done=x=>["imported","scanned","override"].includes(x);
    const day=t=>new Intl.DateTimeFormat("en-CA",{timeZone:"Asia/Kolkata",year:"numeric",month:"2-digit",day:"2-digit"}).format(new Date(t));
    const stageLabel=stageDisplay;
    function mine(o,st){return (o.history||[]).some(e=>!e.undone&&!e.override&&e.stage_id===st.id&&String(e.user_id)===String(session.user.id));}
    function drawRows(){if(!v||!root.isConnected)return;const st=v.stages.find(x=>String(x.id)===stage);if(!st)return;const f=el("pcFilter").value,q=el("pcQuery").value.trim().toLowerCase();shown=v.orders.filter(o=>{const x=journeyState(o,st);return (f==="all"||f===x||(f==="done"&&done(x))||(f==="pending"&&!done(x))||(f==="mine"&&mine(o,st))||(f==="eligible"&&(done(x)||x==="ready")))&&(!personFilter||(o.history||[]).some(e=>!e.undone&&!e.override&&e.stage_id===st.id&&String(e.user_id)===personFilter))&&JSON.stringify(o).toLowerCase().includes(q);});el("pcRows").innerHTML=`<p class="muted">${shown.length} orders · ${esc(stageLabel(st.name))}${personFilter?" · Individual recorded scans":""}</p>`+shown.map(o=>{const x=journeyState(o,st),next=v.stages.find(t=>t.position===o.position+1);return `<article class="pc-order"><div class="row between"><button class="link" data-pc-order="${esc(o.code)}">#${esc(o.code)}</button><span class="pc-tag ${done(x)?"good":x==="ready"?"warn":""}">${esc(({imported:"Imported",scanned:"Stage done",override:"Admin override",ready:"Ready to scan",waiting:"Not received"})[x])}</span></div><b>${esc(o.details||"Model details not imported")}</b><div class="muted">AWB: ${esc(o.awb||"Not available")} · ${esc(v.code)}</div><div class="pc-order-meta"><div><small>Last recorded stage</small><b>${esc(stageLabel(o.stage))}</b><span>${esc(o.holder||"Unassigned")} · ${esc(fmtTime(o.stage_since))}</span></div><div><small>Next stage</small><b>${o.done?"Shipped":esc(stageLabel(next?.name))}</b><span>${o.done?"Complete":esc(next?.assigned||"Not assigned")}</span></div></div><details><summary>Scan history</summary>${(o.history||[]).map(e=>`<div class="journey-event"><b>${esc(stageLabel(v.stages.find(t=>t.id===e.stage_id)?.name))}</b> · ${esc(e.person)}<div class="muted">${esc(fmtTime(e.at))} · ${e.undone?"Undone":e.override?"Admin override":v.stages.find(t=>t.id===e.stage_id)?.position===1?"Automatic import":"Barcode scan"}</div></div>`).join("")||"No recorded history"}</details></article>`;}).join("")||'<p class="muted">No matching orders.</p>';el("pcRows").querySelectorAll("[data-pc-order]").forEach(b=>b.onclick=()=>{dialog.close();goSearch(b.dataset.pcOrder);});}
    function draw(){if(!v||!root.isConnected)return;const my=v.stages.find(t=>t.id===v.my_stage), st=v.stages.find(t=>String(t.id)===stage)||my||v.stages[0];if(!st)return;stage=String(st.id);el("pcStage").innerHTML=v.stages.map(t=>`<option value="${t.id}">${esc(stageLabel(t.name))}${t.id===v.my_stage?" (my stage)":""}</option>`).join("");el("pcStage").value=stage;const total=v.orders.length, shipped=v.orders.filter(o=>o.done).length;const metric=(t,k,n,l)=>`<button class="pc-metric ${k}" data-pc-stage="${t.id}" data-pc-filter="${k}"><strong>${n}</strong><span>${l}</span></button>`;const card=t=>{const n=v.orders.filter(o=>done(journeyState(o,t))).length,r=v.orders.filter(o=>journeyState(o,t)==="ready").length,w=total-n-r,m=v.orders.filter(o=>mine(o,t)).length,pct=total?Math.round(n*100/total):0;return `<article class="pc-stage ${String(t.id)===stage?"selected":""}"><div class="row between"><div><div class="pc-kicker">STAGE ${t.position}</div><h2>${esc(stageLabel(t.name))}</h2><div class="muted">${t.position===1?"Automatic batch import":esc(t.assigned||"Not assigned")}</div></div><strong>${pct}%</strong></div><div class="journey-track"><i style="width:${pct}%"></i></div><div class="pc-metrics">${metric(t,"all",total,"Active batch total")}${metric(t,"eligible",n+r,"Available to stage*")}${metric(t,"done",n,"Stage done")}${metric(t,"pending",total-n,"Stage pending")}${metric(t,"ready",r,"Ready to scan")}${metric(t,"waiting",w,"Not received")}${t.id===v.my_stage&&t.position!==1?metric(t,"mine",m,"Scanned by me"):""}</div>${t.position===1?'<p class="muted">No manual scan required.</p>':`<p class="muted">*Logical availability: orders already at or beyond this stage, plus those ready to scan. Physical handover is not separately recorded. ${t.people?.length>1?"Pending is shared by assigned employees; individual scan counts are not individual allocations.":""}</p>`}${(t.people||[]).map(a=>{const count=v.orders.filter(o=>(o.history||[]).some(e=>!e.undone&&!e.override&&e.stage_id===t.id&&String(e.user_id)===String(a.id))).length;return `<div class="pc-person"><b>${esc(a.name)}</b><span>${count} ${t.position===1?"imports recorded":"physical scans recorded"}</span></div>`;}).join("")}</article>`;};const employeeCards=()=>v.stages.map(t=>{const actors=new Map((t.people||[]).map(a=>[String(a.id),{name:a.name,assigned:true}]));v.orders.forEach(o=>(o.history||[]).filter(e=>!e.undone&&!e.override&&e.stage_id===t.id).forEach(e=>{if(!actors.has(String(e.user_id)))actors.set(String(e.user_id),{name:e.person,assigned:false});}));const n=v.orders.filter(o=>done(journeyState(o,t))).length,r=v.orders.filter(o=>journeyState(o,t)==="ready").length,w=total-n-r;return `<h2>${t.position}. ${esc(stageLabel(t.name))}</h2>${actors.size?Array.from(actors,([id,a])=>{const personal=v.orders.filter(o=>(o.history||[]).some(e=>!e.undone&&!e.override&&e.stage_id===t.id&&String(e.user_id)===id)).length;return `<article class="pc-stage"><div class="row between"><div><h2>${esc(a.name)}</h2><div class="muted">${a.assigned?"Assigned employee":"Previous scanner"}</div></div><b>${total} batch orders</b></div><div class="pc-metrics">${metric(t,"eligible",n+r,"Available to stage")}${`<button class="pc-metric done" data-person="${id}" data-pc-stage="${t.id}" data-pc-filter="done"><strong>${personal}</strong><span>${t.position===1?"Imported by employee":"Scanned by employee"}</span></button>`}${metric(t,"pending",total-n,"Stage pending")}${metric(t,"ready",r,"Ready to scan")}${metric(t,"waiting",w,"Not received")}</div><p class="muted">Stage totals are shared; individual pending allocation and physical handover are not recorded.</p></article>`;}).join(""):`<article class="pc-stage"><b>Not assigned</b><div class="pc-metrics">${metric(t,"done",n,"Stage done")}${metric(t,"pending",total-n,"Stage pending")}${metric(t,"ready",r,"Ready")}</div></article>`}`;}).join("");root.innerHTML=`<div class="pc-batch"><div class="row between"><div><h1>${esc(v.label||v.code)}</h1><p class="muted">${v.label?esc(v.code)+" · ":""}${esc(fmtTime(v.created_at))} · ${v.finished_at?"Finished":"Active"}</p></div><button id="pcJourney">Full journey</button></div><div class="pc-metrics"><div class="pc-metric"><strong>${total}</strong><span>Active batch orders</span></div><div class="pc-metric done"><strong>${shipped}</strong><span>Shipped</span></div><div class="pc-metric pending"><strong>${total-shipped}</strong><span>In production</span></div></div><p class="muted">Initially imported: ${total+(v.removed_count||0)} · Removed: ${v.removed_count||0}</p></div>${employeeMode?employeeCards():`${my?`<h2>My work · ${esc(session.user.name)}</h2>${card(my)}`:'<p class="alert amber">No stage assigned. Contact your administrator.</p>'}<h2>Full production journey</h2><div class="pc-timeline">${v.stages.map(card).join("")}</div>`}`;root.querySelector("#pcJourney").onclick=()=>openBatchManage(v.code,undefined,Number(stage),["mine","eligible"].includes(el("pcFilter").value)?"all":el("pcFilter").value);root.querySelectorAll("[data-pc-stage]").forEach(b=>b.onclick=()=>{showDetails(b.dataset.pcStage,b.dataset.pcFilter,b.dataset.person||"");});drawRows();}
    async function load(){if(!root.isConnected)return;if(busy){queued=true;return;}busy=true;const n=++seq;try{const user=await rpc("me",{p_token:T()});if(!root.isConnected)return;session.user=user;setSession(session);el("pcIdentity").textContent=user.name+" · "+stageLabel(user.stage_name);batches=await rpc("chain_batches",{p_token:T()});if(!root.isConnected)return;const date=el("pcDate").value, options=batches.filter(b=>!date||day(b.created_at)===date);if(!options.some(b=>b.code===selected))selected=options[0]?.code||"";el("pcBatch").innerHTML=options.map(b=>`<option value="${esc(b.code)}">${esc(b.label?b.label+" · "+b.code:b.code)} · ${b.total} orders</option>`).join("")||'<option value="">No batches</option>';el("pcBatch").value=selected;if(!selected){v=null;root.textContent="No matching batches";el("pcRows").innerHTML="";if(dialog.open)dialog.close();return;}const next=await rpc("chain_batch_progress",{p_token:T(),p_code:selected});if(n!==seq||!root.isConnected)return; if(next.code!==selected)return;const changed=JSON.stringify(next)!==JSON.stringify(v);v=next;if(changed)draw();el("pcLive").textContent="Live · "+fmtTime(new Date());}catch(e){if(root.isConnected)el("pcLive").textContent="Update failed: "+e.message;}finally{busy=false;if(queued){queued=false;load();}}}
    el("pcBatch").onchange=()=>{selected=el("pcBatch").value;personFilter="";stage="";v=null;root.textContent="Updating batch…";el("pcRows").innerHTML="";load();};el("pcDate").onchange=()=>{selected="";personFilter="";stage="";v=null;root.textContent="Updating batch…";el("pcRows").innerHTML="";load();};el("pcStage").onchange=()=>showDetails(el("pcStage").value,"all");el("pcFilter").onchange=()=>{personFilter="";drawRows();};el("pcQuery").oninput=drawRows;el("pcRefresh").onclick=load;el("pcExport").onclick=()=>{const csv=x=>'"'+String(x??"").replace(/^[=+@-]/,"'$&").replace(/"/g,'""')+'"';downloadChain("production-orders.csv",[["Order","AWB","Details","Last stage","Last scanner","Batch"],...shown.map(o=>[o.code,o.awb,o.details,o.stage,o.holder,v?.code])].map(r=>r.map(csv).join(",")).join("\n"),"text/csv");};await load();if(root.isConnected)refreshTimer=setInterval(()=>{if(!document.hidden&&$modal.hidden&&!document.activeElement?.matches("input,select,textarea"))load();},15000);
  }

  function viewSearch() {
    const last = store.get("lastSearch") || "";
    $app.innerHTML = `
      <h1>Order search</h1>
      <form id="sf" class="row" style="margin-top:12px">
        <label for="q" style="position:absolute;left:-9999px">Order ID or AWB</label>
        <input id="q" class="grow" placeholder="Order ID or AWB" value="${esc(last)}" autocomplete="off">
        <button class="primary">Search</button>
      </form><div id="sr"></div>`;
    const go = async () => {
      const q = val("q"); if (!q) return;
      store.set("lastSearch", q);
      const box = document.getElementById("sr");
      box.innerHTML = `<div class="center muted">Searching…</div>`;
      try {
        const o = await rpc("order_search", { p_token: T(), p_code: q });
        const ev = o.events || [], code = o.order_no || o.awb;
        const status = o.cancelled ? `<span class="chip" style="background:#FEF2F2;color:#B91C1C">Cancelled</span>`
          : `<span class="chip ${o.done ? "" : "blue"}">${o.done ? "Shipped" : "Last stage: " + esc(stageDisplay(o.current_stage))}</span>`;
        box.innerHTML = `
          <div class="card" style="margin-top:14px">
            ${o.priority ? `<div class="prio-banner">PRIORITY${o.priority_note ? " – " + esc(o.priority_note) : ""}</div>` : ""}
            <div class="row between"><h1>${esc(code)}</h1>${status}</div>
            <div class="muted" style="margin-top:4px">${o.awb ? "AWB " + esc(o.awb) : ""} ${o.details ? "· " + esc(o.details) : ""}</div>
            ${o.current_user && !o.cancelled ? `<div style="margin-top:8px">Last recorded with: <b>${esc(o.current_user)}</b> · ${esc(ago(o.stage_since))} ago</div>` : ""}
          </div>
          ${isAdmin() ? `<div class="card" style="margin-top:10px;border:1px solid #DDD6FE">
              <b style="color:#5B21B6">Admin control</b>
              <div class="row" style="margin-top:8px;flex-wrap:wrap">
                <label for="as" style="position:absolute;left:-9999px">Target stage</label>
                <select id="as" class="grow">${stageOptions(o.all_stages || [], nextStageId(o.all_stages || [], o.current_stage))}</select>
                <input id="an" class="grow" placeholder="Override reason required">
                <button class="primary" id="ago">Send</button></div>
              <div class="row" style="margin-top:8px">
                <button id="aprio" class="grow">${o.priority ? "Remove priority" : "Set priority"}</button></div>
            </div>` : ""}
          <h2>Timeline</h2>
          <div class="card timeline">${ev.map((e, i) => `<div>
              <div><div class="dot ${i === ev.length - 1 && !o.done ? "now" : ""}"></div>${i < ev.length - 1 ? '<div class="bar"></div>' : ""}</div>
              <div class="item"><b>${esc(stageDisplay(e.stage))} – ${esc(e.person)}</b>
                <div class="muted">${esc(fmtTime(e.created_at))}${e.batch ? " · " + esc(e.batch) : ""}</div></div></div>`).join("") || `<div class="muted">No scans yet</div>`}</div>
          ${(o.batches || []).length ? `<p class="muted">Batch: ${o.batches.map(esc).join(", ")}</p>` : ""}
          <h2>Remarks</h2>
          <div class="card">${remarksHtml(o.remarks) || `<div class="muted">No remarks</div>`}${remarkForm(code, "Write an order remark…")}</div>
          ${(o.flags || []).length ? `<h2>Flags</h2><div class="list">${o.flags.map((f) => `<div><div class="grow">${esc(f.reason)}
            <div class="muted">${esc(f.person || "")} · ${esc(fmtTime(f.created_at))}</div></div>
            <span class="muted">${f.resolved ? "Solved" : "Open"}</span></div>`).join("")}</div>` : ""}`;
        bindRemarkForms(box, () => go());
        const ag = document.getElementById("ago");
        if (ag) ag.onclick = async () => {
          try { if (await doAdminMove([code], val("as"), val("an"), null)) go(); } catch (e) { toast(e.message); }
        };
        const ap = document.getElementById("aprio");
        if (ap) ap.onclick = async () => {
          try {
            await rpc("set_priority", { p_token: T(), p_codes: [code], p_on: !o.priority, p_note: o.priority ? null : (val("an") || null) });
            toast(o.priority ? "Priority removed" : "Priority set"); go();
          } catch (e) { toast(e.message); }
        };
      } catch (e) { box.innerHTML = `<div class="result err">${esc(e.message)}</div>`; }
    };
    document.getElementById("sf").onsubmit = (ev) => { ev.preventDefault(); go(); };
    if (last) go();
  }

  // ---------- admin ----------
  let adminTab = "stages";
  async function viewAdmin() {
    let d;
    try { d = await rpc("admin_data", { p_token: T() }); } catch (e) { return showError(e); }
    $app.innerHTML = `
      <div class="muted" style="font-weight:600;color:#5B21B6">MASTER ADMIN</div>
      <h1>${adminTab === "stages" ? "Stages" : adminTab === "users" ? "Users" : adminTab === "control" ? "Batch & Reset" : adminTab === "manage" ? "Batch Management" : "Orders import"}</h1>
      <div class="seg" style="grid-template-columns:repeat(5,minmax(0,1fr));margin-top:12px">
        <button data-t="stages" class="${adminTab === "stages" ? "on" : ""}">Stages</button>
        <button data-t="users" class="${adminTab === "users" ? "on" : ""}">Users</button>
        <button data-t="import" class="${adminTab === "import" ? "on" : ""}">Import</button>
        <button data-t="manage" class="${adminTab === "manage" ? "on" : ""}">Batches</button><button data-t="control" class="${adminTab === "control" ? "on" : ""}">Reset</button>
      </div><div id="ab"></div>`;
    $app.querySelectorAll("[data-t]").forEach((b) => b.onclick = () => { adminTab = b.dataset.t; viewAdmin(); });
    if (adminTab === "stages") adminStages(d);
    else if (adminTab === "users") adminUsers(d);
    else if (adminTab === "control") adminControl();
    else if (adminTab === "manage") adminManageBatches();
    else adminImport();
  }

  async function adminControl() {
    const box = document.getElementById("ab");
    box.innerHTML = `<h2>Active batches</h2><div id="activeBatchList">Loading…</div>
      <h2>Complete Reset</h2><div class="card"><p>Permanently delete active orders, batches, scans, remarks, flags and priorities. Removal archive, duplicate blocks, users and stages are retained. All devices will be signed out. Stop scanning and download a backup first.</p>
      <button id="backupChain">Download backup JSON</button> <button id="resetAll" class="danger">Complete Reset</button></div>`;
    document.getElementById("backupChain").onclick = async () => { try { downloadChain("production-backup.json",JSON.stringify(await rpc("chain_backup",{p_token:T()}),null,2),"application/json"); } catch(e){toast(e.message);} };
    document.getElementById("resetAll").onclick = async function () {
      if (!confirm("Backup downloaded and team scanning stopped? This permanently deletes operational data.")) return;
      const word = prompt("Type RESET ALL to confirm");
      if (word !== "RESET ALL") return;
      this.disabled = true;
      try { await rpc("complete_tracker_reset", {p_token:T(),p_confirm:word}); store.del("lastSearch"); doLogout(true); toast("Reset complete. Please sign in again."); }
      catch(e) { toast(e.message); this.disabled=false; }
    };
    try {
      const rows = await rpc("active_batches_admin", {p_token:T()});
      const list = box.querySelector("#activeBatchList");
      list.innerHTML = rows.map(b => `<div class="card row between"><div><b>${esc(b.code)}</b><div class="muted">${b.total} orders · ${b.pending} unfinished · ${esc(fmtTime(b.created_at))}</div></div><button data-finish="${esc(b.code)}">Finish Batch</button></div>`).join("") || `<p class="muted">No active batches.</p>`;
      list.querySelectorAll("[data-finish]").forEach(btn => btn.onclick = async () => {
        const b = rows.find(x => x.code === btn.dataset.finish);
        if (!confirm(b.code + " — finish batch? " + b.pending + " unfinished orders. Finished batches cannot be scanned.")) return;
        btn.disabled=true;
        try { await rpc("finish_batch", {p_token:T(),p_code:b.code}); if(batchSession===b.code) closeBatch(); toast("Batch finished"); adminControl(); }
        catch(e) { toast(e.message); btn.disabled=false; }
      });
    } catch(e) { box.querySelector("#activeBatchList").textContent=e.message; }
  }

  async function adminManageBatches(){
    const box=document.getElementById("ab");box.innerHTML='<h2>Manage batches</h2><p class="muted">Remove an individual order or delete a batch without resetting the system. Removed orders are archived and cannot be imported again.</p><div id="manageRows">Loading…</div><h2>Removal history</h2><button id="removedExport">Export removal history</button><div id="removedRows">Loading…</div>';
    try{const [batches,archive]=await Promise.all([rpc("chain_batches",{p_token:T()}),rpc("admin_removed_list",{p_token:T()})]);if(!box.isConnected)return;
      const list=box.querySelector("#manageRows");list.innerHTML=batches.map(b=>`<article class="card"><h2>${esc(b.label||b.code)}</h2><p class="muted">${esc(b.code)} · ${esc(fmtTime(b.created_at))} · ${b.total} active orders · ${b.finished_at?"Finished":"Open"}</p><div class="pc-admin-actions"><button data-name="${esc(b.code)}">Rename</button><button data-remove="${esc(b.code)}">Remove order</button><button class="danger" data-delete="${esc(b.code)}">Delete batch</button></div></article>`).join("")||"No batches";
      const action=async(b,whole)=>{const order=whole?null:prompt("Order ID or AWB to remove from "+b);if(!whole&&!order?.trim())return;const reason=prompt("Reason for removal (required)");if(!reason?.trim())return;if(!confirm(whole?"Delete this batch and archive all its orders?":"Remove order "+order+" from this batch and archive it?"))return;try{await rpc("admin_remove_from_chain",{p_token:T(),p_code:b,p_order:order,p_reason:reason,p_whole:whole});toast("Removal saved");adminManageBatches();}catch(e){toast(e.message);}};
      list.querySelectorAll("[data-remove]").forEach(b=>b.onclick=()=>action(b.dataset.remove,false));list.querySelectorAll("[data-delete]").forEach(b=>b.onclick=()=>action(b.dataset.delete,true));list.querySelectorAll("[data-name]").forEach(b=>b.onclick=async()=>{const name=prompt("Batch display name");if(!name?.trim())return;try{await rpc("admin_batch_label",{p_token:T(),p_code:b.dataset.name,p_label:name});adminManageBatches();}catch(e){toast(e.message);}});
      box.querySelector("#removedRows").innerHTML='<h3>Removed orders ('+archive.orders.length+')</h3>'+archive.orders.map(o=>`<article class="card"><b>#${esc(o.order_no||o.awb)}</b> · ${esc(o.action)}<p>${esc(o.details||"Model not imported")}</p><p>${esc(o.batch_label||o.batch_code)} · ${esc(o.actor_name)} · ${esc(fmtTime(o.removed_at))}</p><p>Reason: ${esc(o.reason)}</p></article>`).join("")+'<h3>Deleted batches ('+archive.batches.length+')</h3>'+archive.batches.map(b=>`<article class="card"><b>${esc(b.batch_label||b.batch_code)}</b><p>${esc(b.actor_name)} · ${esc(fmtTime(b.removed_at))}</p><p>Reason: ${esc(b.reason)}</p></article>`).join("");box.querySelector("#removedExport").onclick=()=>downloadChain("removal-history.json",JSON.stringify(archive,null,2),"application/json");
    }catch(e){if(box.isConnected)box.querySelector("#manageRows").textContent=e.message;}
  }
  function adminStages(d) {
    const box = document.getElementById("ab");
    box.innerHTML = `
      <h2>Production sequence</h2><p class="muted">Reorder the middle stages between batches. Order Received is first and Shipped is last. Finish or remove all active batches before saving.</p><div id="sequenceEditor"></div>
      <div class="list">${d.stages.map((s, i) => `<div style="${s.active ? "" : "opacity:.5"}">
          <span class="badge">${i + 1}</span>
          <div class="grow"><b>${esc(stageDisplay(s.name))}</b><div class="muted">Limit ${esc(s.limit_hours)} hours${s.active ? "" : " · Inactive"}</div></div>
          
          
          <button class="link" data-edit="${s.id}">Edit</button></div>`).join("")}</div>
      <form id="sf" class="card" style="margin-top:14px">
        <b id="sfTitle">Select a stage above to edit its time limit</b>
        <input type="hidden" id="sid">
        <label for="sname">Name</label><input id="sname" required readonly>
        <label for="slimit">Delay threshold (hours)</label><input id="slimit" type="number" step="0.5" value="24">
        <label class="row" style="color:var(--ink)"><input id="sactive" type="checkbox" checked disabled style="width:20px;min-height:20px"> Active</label>
        <div class="grid2" style="margin-top:10px"><button type="button" id="sreset">Clear</button><button class="primary">Save</button></div>
      </form>`;
    const sequence=d.stages.filter(s=>s.active).sort((a,b)=>a.position-b.position);const editor=box.querySelector("#sequenceEditor");function renderSequence(){editor.innerHTML=sequence.map((s,i)=>`<div class="pc-seq-row"><b>${i+1}. ${esc(stageDisplay(s.name))}</b><button data-seq="${i}" data-dir="-1" ${i<=1||i===sequence.length-1?"disabled":""}>↑</button><button data-seq="${i}" data-dir="1" ${i===0||i>=sequence.length-2?"disabled":""}>↓</button></div>`).join("")+'<button id="saveSequence" class="primary">Save stage sequence</button>';editor.querySelectorAll("[data-seq]").forEach(b=>b.onclick=()=>{const i=Number(b.dataset.seq),j=i+Number(b.dataset.dir);if(j<=0||j>=sequence.length-1||i<=0||i>=sequence.length-1)return;[sequence[i],sequence[j]]=[sequence[j],sequence[i]];renderSequence();});editor.querySelector("#saveSequence").onclick=async()=>{if(!confirm("Apply this sequence to future batches?"))return;try{await rpc("admin_stage_sequence",{p_token:T(),p_ids:sequence.map(s=>s.id)});toast("Sequence saved");viewAdmin();}catch(e){toast(e.message);}};}renderSequence();
    const move = async (id, dir) => { try { await rpc("move_stage", { p_token: T(), p_id: id, p_dir: dir }); viewAdmin(); } catch (e) { toast(e.message); } };
    box.querySelectorAll("[data-up]").forEach((b) => b.onclick = () => move(Number(b.dataset.up), -1));
    box.querySelectorAll("[data-down]").forEach((b) => b.onclick = () => move(Number(b.dataset.down), 1));
    box.querySelectorAll("[data-edit]").forEach((b) => b.onclick = () => {
      const s = d.stages.find((x) => x.id === Number(b.dataset.edit));
      document.getElementById("sfTitle").textContent = "Edit: " + s.name;
      document.getElementById("sid").value = s.id; document.getElementById("sname").value = s.name;
      document.getElementById("slimit").value = s.limit_hours; document.getElementById("sactive").checked = s.active;
      document.getElementById("sf").scrollIntoView({ behavior: "smooth" });
    });
    document.getElementById("sreset").onclick = () => viewAdmin();
    document.getElementById("sf").onsubmit = async (ev) => {
      ev.preventDefault();
      const id = val("sid"); if(!id)return toast("Select an existing stage first");
      try {
        await rpc("save_stage", { p_token: T(), p_id: id ? Number(id) : null, p_name: val("sname"),
          p_limit: Number(val("slimit") || 24), p_active: document.getElementById("sactive").checked });
        toast("Stage saved"); viewAdmin();
      } catch (e) { toast(e.message); }
    };
  }

  function adminUsers(d) {
    const box = document.getElementById("ab");
    const roleName = { admin: "Master admin", supervisor: "Supervisor", member: "Member" };
    box.innerHTML = `
      <h2>Employee stage assignments</h2><p class="muted">Select a stage for any employee and save. Changes apply to subsequent scans.</p>
      <div class="list">${d.users.map((u) => `<div style="${u.active ? "" : "opacity:.5"}">
          <div class="grow"><b>${esc(u.name)}</b><div class="muted">${esc(stageDisplay(u.stage_name))} · ${esc(roleName[u.role])} · ${esc(u.phone)}${u.active ? "" : " · Inactive"}</div></div>
          <div class="pc-assign"><select aria-label="Stage for ${esc(u.name)}" data-assign="${u.id}"><option value="">Unassigned</option>${d.stages.filter(t=>t.active).map(t=>`<option value="${t.id}" ${t.id===u.stage_id?"selected":""}>${esc(stageDisplay(t.name))}</option>`).join("")}</select><button data-save-assign="${u.id}">Save stage</button><button class="link" data-edit="${u.id}">Edit</button></div></div>`).join("")}</div>
      <form id="uf" class="card" style="margin-top:14px">
        <b id="ufTitle">New employee</b>
        <input type="hidden" id="uid">
        <label for="uname">Name</label><input id="uname" required>
        <label for="uphone">Mobile number (login)</label><input id="uphone" inputmode="numeric" required>
        <label for="upin">PIN <span id="pinHint">(4-6 digit)</span></label><input id="upin" type="password" inputmode="numeric">
        <label for="urole">Role</label>
        <select id="urole"><option value="member">Member – scan</option><option value="supervisor">Supervisor – scan + dashboard</option><option value="admin">Administrator – full access</option></select>
        <label for="ustage">Stage</label>
        <select id="ustage"><option value="">Unassigned</option>${d.stages.filter((s) => s.active).map((s) => `<option value="${s.id}">${esc(stageDisplay(s.name))}</option>`).join("")}</select>
        <label class="row" style="color:var(--ink)"><input id="uactive" type="checkbox" checked style="width:20px;min-height:20px"> Active (inactive users cannot sign in)</label>
        <div class="grid2" style="margin-top:10px"><button type="button" id="ureset">Clear</button><button class="primary">Save</button></div>
      </form>`;
    box.querySelectorAll("[data-edit]").forEach((b) => b.onclick = () => {
      const u = d.users.find((x) => x.id === Number(b.dataset.edit));
      document.getElementById("ufTitle").textContent = "Edit: " + u.name;
      document.getElementById("uid").value = u.id; document.getElementById("uname").value = u.name;
      document.getElementById("uphone").value = u.phone; document.getElementById("upin").value = "";
      document.getElementById("pinHint").textContent = "(leave blank to keep existing PIN)";
      document.getElementById("urole").value = u.role; document.getElementById("ustage").value = u.stage_id || "";
      document.getElementById("uactive").checked = u.active;
      document.getElementById("uf").scrollIntoView({ behavior: "smooth" });
    });
    box.querySelectorAll("[data-save-assign]").forEach(b=>b.onclick=async()=>{const u=d.users.find(x=>String(x.id)===b.dataset.saveAssign);const value=box.querySelector(`[data-assign="${u.id}"]`).value;b.disabled=true;try{await rpc("save_user",{p_token:T(),p_id:u.id,p_name:u.name,p_phone:u.phone,p_pin:null,p_role:u.role,p_stage_id:value?Number(value):null,p_active:u.active});toast("Stage assignment saved");viewAdmin();}catch(e){toast(e.message);b.disabled=false;}});
    document.getElementById("ureset").onclick = () => viewAdmin();
    document.getElementById("uf").onsubmit = async (ev) => {
      ev.preventDefault();
      const id = val("uid"), stage = val("ustage");
      try {
        await rpc("save_user", { p_token: T(), p_id: id ? Number(id) : null, p_name: val("uname"), p_phone: val("uphone"),
          p_pin: val("upin") || null, p_role: val("urole"), p_stage_id: stage ? Number(stage) : null,
          p_active: document.getElementById("uactive").checked });
        toast("Employee saved");
        if (id && Number(id) === session.user.id) { session.user = await rpc("me", { p_token: T() }); setSession(session); }
        viewAdmin();
      } catch (e) { toast(e.message); }
    };
  }

  function parseCsv(text) {
    const rows = []; let row = [], cell = "", q = false;
    for (let i = 0; i < text.length; i++) {
      const ch = text[i];
      if (q) {
        if (ch === '"' && text[i + 1] === '"') { cell += '"'; i++; }
        else if (ch === '"') q = false; else cell += ch;
      } else if (ch === '"') q = true;
      else if (ch === "," || ch === "\t") { row.push(cell); cell = ""; }
      else if (ch === "\n" || ch === "\r") {
        if (ch === "\r" && text[i + 1] === "\n") i++;
        row.push(cell); cell = ""; if (row.some((c) => c.trim())) rows.push(row); row = [];
      } else cell += ch;
    }
    row.push(cell); if (row.some((c) => c.trim())) rows.push(row);
    return rows;
  }
  function adminImport() {
    const box = document.getElementById("ab");
    box.innerHTML = `
      <p class="muted" style="margin-top:12px">Export a CSV from Shiprocket and upload it here, or paste CSV text.
      Import creates a batch and automatically completes Order Received. Only batch orders can be scanned.</p>
      <div class="card">
        <label for="batchName">Batch name (optional)</label><input id="batchName" maxlength="100" placeholder="e.g. 07 December – Morning Shift"><label for="file">CSV file</label><input id="file" type="file" accept=".csv,text/csv" style="padding-top:10px">
        <label for="csv">Or paste CSV (order_id, awb, details — one order per row)</label>
        <textarea id="csv" placeholder="SP1001, 1234567890, iPhone 15 Black x2"></textarea>
        <div style="height:10px"></div><button class="primary big" id="imp">Import</button>
        <div id="impr" class="muted" style="margin-top:8px"></div>
      </div>`;
    document.getElementById("file").onchange = (ev) => {
      const f = ev.target.files[0]; if (!f) return;
      const rd = new FileReader(); rd.onload = () => { document.getElementById("csv").value = rd.result; }; rd.readAsText(f);
    };
    document.getElementById("imp").onclick = async () => {
      const rows = parseCsv(document.getElementById("csv").value);
      if (!rows.length) return toast("No data found");
      const head = rows[0].map((h) => h.toLowerCase().trim().replace(/[_-]+/g," "));
      const find = (re) => head.findIndex((h) => re.test(h));
      let iNo = find(/order\s*(id|no|number)|channel order/), iAwb = find(/awb/),
          iDet = find(/product\s*name|item|sku|product/);
      let data = rows;
      if (iNo >= 0 || iAwb >= 0) { data = rows.slice(1); } else { iNo = 0; iAwb = 1; iDet = 2; }
      const items = data.map((r) => ({ order_no: (r[iNo] || "").trim(), awb: iAwb >= 0 ? (r[iAwb] || "").trim() : "",
        details: [iDet,...head.map((h,i)=>/^(mobile model|model|brand|design|cover type|sku|quantity|qty|details)$/.test(h)?i:-1)].filter((i,j,a)=>i>=0&&a.indexOf(i)===j).map(i=>(r[i]||"").trim()).filter(Boolean).join(" · ") })).filter((x) => x.order_no || x.awb);
      const out = document.getElementById("impr");
      if (!items.length) return toast("No valid orders found");
      const btn = document.getElementById("imp");
      btn.disabled = true;
      try {
        out.textContent = `Importing… ${items.length} rows`;
        const r = await rpc("import_named_batch", { p_token: T(), p_rows: items, p_label: val("batchName") });
        out.textContent = `Batch: ${r.code || "No new batch"} · ${r.count} orders received · ${r.new} new · ${r.updated} existing · ${r.skipped} already linked`;
      } catch (e) { out.textContent = e.message; }
      finally { btn.disabled = false; }
    };
  }

  // Overview uses the existing authenticated batch RPCs, without changing scan rules.
  async function viewOverview(analytics=false){
    if(analytics&&!isAdmin())return viewScan();
    $app.innerHTML=`<section class="pc-hero"><div class="pc-kicker">PRODUCTION WORKSPACE</div><h1>${analytics?'Analytics':'My overview'}</h1><p>${analytics?'Order-level stage and employee reporting':'Your scans, remaining work and handover queue'}</p></section><section class="card pc-controls"><label>Batch date (IST)<input type="date" id="ovDate"></label><label>Batch<select id="ovBatch"></select></label>${analytics?'<label>Stage<select id="ovStage"></select></label><label>Employee<select id="ovPerson"></select></label>':''}<label>Status<select id="ovStatus"><option value="ready">Ready to scan</option><option value="done">Done</option><option value="pending">All pending</option><option value="waiting">Not received</option><option value="held">Awaiting next stage</option><option value="all">All orders</option></select></label><label>Search<input id="ovSearch" placeholder="Order ID or employee"></label><button id="ovRefresh">Refresh</button></section><p id="ovLive" class="muted" role="status"></p><div id="ovSummary"></div><section class="card"><h2 id="ovTitle">Orders</h2><div id="ovRows"></div></section>`;
    const el=id=>document.getElementById(id),root=el('ovRows'); let batches=[],data=[],busy=false,queue=false,selected='',stage='',person='';
    const day=t=>new Intl.DateTimeFormat('en-CA',{timeZone:'Asia/Kolkata',year:'numeric',month:'2-digit',day:'2-digit'}).format(new Date(t));
    const done=x=>['imported','scanned','override'].includes(x);
    function records(){return data.flatMap(v=>{const stages=analytics?v.stages.filter(s=>!stage||String(s.id)===stage):v.stages.filter(s=>s.id===v.my_stage);return stages.flatMap(s=>v.orders.map(o=>{const state=journeyState(o,s),events=(o.history||[]).filter(e=>!e.undone&&e.stage_id===s.id),event=events[events.length-1],next=v.stages.find(t=>t.position===o.position+1);const employee=done(state)?(event?.person||(state==='imported'?'Automatic import':'Admin override')):(s.assigned||'Unassigned');return {v,s,o,state,event,employee,next,held:o.position===s.position&&!o.done};}));});}
    function draw(){if(!root.isConnected)return;let rows=records();if(analytics&&person)rows=rows.filter(r=>done(r.state)?String(r.event?.user_id)===person:(r.s.people||[]).some(p=>String(p.id)===person));const q=el('ovSearch').value.toLowerCase(),f=el('ovStatus').value;const unique=new Set(rows.map(r=>r.v.code+'|'+r.o.code)).size;const n=rows.filter(r=>done(r.state)).length,r=rows.filter(r=>r.state==='ready').length,w=rows.filter(r=>r.state==='waiting').length,h=rows.filter(r=>r.held).length,m=rows.filter(r=>r.event&&!r.event.override&&String(r.event.user_id)===String(session.user.id)&&r.s.position!==1).length;
      el('ovSummary').innerHTML=`<div class="ov-grid">${[['all',unique,'Orders'],['done',n,'Stage done'],['pending',r+w,'Pending'],['ready',r,'Ready to scan'],['waiting',w,'Not received'],['held',h,'Awaiting next stage']].map(([k,c,l])=>`<button class="card ov-tile ${k}" data-ov="${k}"><strong>${c}</strong><span>${l}</span></button>`).join('')}</div><p class="muted">${analytics?'Counts are stage-order records when All stages is selected.':'My recorded scans: '+m+' · Stage counts are shared if multiple employees are assigned.'} Availability is based on scans, not confirmed physical handover.</p>`;
      el('ovSummary').querySelectorAll('[data-ov]').forEach(b=>b.onclick=()=>{el('ovStatus').value=b.dataset.ov;draw();});
      rows=rows.filter(x=>(f==='all'||(f==='done'&&done(x.state))||(f==='pending'&&!done(x.state))||(f==='held'&&x.held)||f===x.state)&&[x.o.code,x.o.awb,x.employee,x.s.name,x.o.holder].join(' ').toLowerCase().includes(q));el('ovTitle').textContent=rows.length+' matching '+(analytics?'stage records':'orders');root.innerHTML=rows.map(x=>`<div class="ov-line"><button class="link" data-ov-order="${esc(x.o.code)}">${esc(x.o.code)}</button><div><b>${esc(x.employee)}</b><div class="muted">${esc(stageDisplay(x.s.name))} · ${esc(x.v.label||x.v.code)}${x.event?' · '+esc(fmtTime(x.event.at)):''}</div>${!done(x.state)?`<div class="muted">Last recorded: ${esc(x.o.holder||'Unassigned')} · ${esc(stageDisplay(x.o.stage))}</div>`:''}</div><span class="pc-tag ${done(x.state)?'good':'warn'}">${({imported:'Imported',scanned:'Done',override:'Override',ready:'Ready',waiting:'Not received'})[x.state]}</span></div>`).join('')||'<p class="muted">No matching orders.</p>';root.querySelectorAll('[data-ov-order]').forEach(b=>b.onclick=()=>goSearch(b.dataset.ovOrder));}
    async function load(){if(!root.isConnected)return;if(busy){queue=true;return;}busy=true;try{batches=await rpc('chain_batches',{p_token:T()});if(!root.isConnected)return;const date=el('ovDate').value,opts=batches.filter(b=>!date||day(b.created_at)===date);if(selected&&!opts.some(b=>b.code===selected))selected='';el('ovBatch').innerHTML='<option value="">All matching batches</option>'+opts.map(b=>`<option value="${esc(b.code)}">${esc(b.label||b.code)} · ${b.total}</option>`).join('');el('ovBatch').value=selected;const chosen=opts.filter(b=>!selected||b.code===selected);let next=[];for(let i=0;i<chosen.length;i+=5){next.push(...await Promise.all(chosen.slice(i,i+5).map(b=>rpc('chain_batch_progress',{p_token:T(),p_code:b.code}))));if(!root.isConnected)return;}data=next;if(analytics){const sm=new Map(),pm=new Map();data.forEach(v=>v.stages.forEach(s=>{sm.set(String(s.id),s.name);(s.people||[]).forEach(p=>pm.set(String(p.id),p.name));v.orders.forEach(o=>(o.history||[]).forEach(e=>{if(e.user_id!=null)pm.set(String(e.user_id),e.person);}));}));el('ovStage').innerHTML='<option value="">All stages</option>'+Array.from(sm,([id,n])=>`<option value="${esc(id)}">${esc(stageDisplay(n))}</option>`).join('');el('ovPerson').innerHTML='<option value="">All employees</option>'+Array.from(pm,([id,n])=>`<option value="${esc(id)}">${esc(n)}</option>`).join('');if(!sm.has(stage))stage='';if(!pm.has(person))person='';el('ovStage').value=stage;el('ovPerson').value=person;}draw();el('ovLive').textContent='Live · '+fmtTime(new Date());}catch(e){if(root.isConnected)el('ovLive').textContent='Update failed: '+e.message;}finally{busy=false;if(queue){queue=false;load();}}}
    el('ovDate').onchange=()=>{selected='';load();};el('ovBatch').onchange=()=>{selected=el('ovBatch').value;load();};el('ovStatus').onchange=draw;el('ovSearch').oninput=draw;el('ovRefresh').onclick=load;if(analytics){el('ovStage').onchange=()=>{stage=el('ovStage').value;draw();};el('ovPerson').onchange=()=>{person=el('ovPerson').value;draw();};}await load();if(root.isConnected)refreshTimer=setInterval(()=>{if(!document.hidden&&!document.activeElement?.matches('input,select,textarea'))load();},15000);
  }
  async function viewTeamChat(){
    $app.innerHTML=`<section class="pc-hero"><h1>Team chat</h1><p>Team messages and direct conversations</p></section><section class="card chat-shell"><label>Conversation<select id="chatPeer"><option value="">Team group</option></select></label><p id="chatLive" class="muted"></p><button id="chatOlder">Load older messages</button><div id="chatMessages" class="chat-messages"></div><form id="chatForm"><label>Message <span class="muted">(choose a person above for direct chat)</span></label><textarea id="chatText" maxlength="2000" required placeholder="Write a message…"></textarea><button class="primary" id="chatSend">Send</button></form></section>`;
    const el=id=>document.getElementById(id),root=el('chatMessages');let peer='',busy=false,version=0,history=[],latest=[];const arg=()=>peer===''?null:Number(peer);
    function paint(scroll=false){const rows=Array.from(new Map([...history,...latest].map(m=>[m.id,m])).values()).sort((a,b)=>a.id-b.id);root.innerHTML=rows.map(m=>`<article class="chat-bubble ${String(m.sender_id)===String(session.user.id)?'mine':''}"><div class="row between"><b>${esc(m.sender)}</b><button class="link" data-chat-tag="${esc(m.sender)}" data-chat-person="${m.sender_id}">Reply</button></div>${m.recipient?`<small>To ${esc(m.recipient)}</small>`:''}<p>${esc(m.body)}</p><small>${esc(fmtTime(m.created_at))}</small>${isAdmin()?` <button class="link danger" data-chat-delete="${m.id}">Delete</button>`:''}</article>`).join('')||'<p class="muted">No messages yet.</p>';root.querySelectorAll('[data-chat-delete]').forEach(b=>b.onclick=async()=>{if(!confirm('Delete this message?'))return;try{await rpc('team_chat_delete',{p_token:T(),p_id:Number(b.dataset.chatDelete)});history=[];await load(true);}catch(e){toast(e.message);}});root.querySelectorAll('[data-chat-tag]').forEach(b=>b.onclick=()=>{el('chatText').value='@'+b.dataset.chatTag+' '+el('chatText').value;el('chatText').focus();});if(scroll)root.scrollTop=root.scrollHeight;}
    async function load(force=false){if(!root.isConnected||busy&&!force)return;busy=true;const g=++version,p=arg();try{const d=await rpc('team_chat_read',{p_token:T(),p_peer:p,p_before:null});if(g!==version||!root.isConnected)return;const near=root.scrollHeight-root.scrollTop-root.clientHeight<80;el('chatPeer').innerHTML='<option value="">Team group</option>'+d.people.map(x=>`<option value="${x.id}">${esc(x.name)}</option>`).join('')+(isAdmin()?'<option value="0">Admin · All conversations</option>':'');el('chatPeer').value=peer;if(JSON.stringify(latest)!==JSON.stringify(d.messages)||force){latest=d.messages;paint(near||force);}el('chatLive').textContent='Live · '+fmtTime(new Date());el('chatSend').disabled=peer==='0';}catch(e){if(root.isConnected)el('chatLive').textContent=e.message;}finally{if(g===version)busy=false;}}
    el('chatPeer').onchange=()=>{peer=el('chatPeer').value;history=[];latest=[];root.innerHTML='';load(true);};el('chatOlder').onclick=async()=>{const ids=[...history,...latest].map(m=>m.id);if(!ids.length)return;const g=version;try{const d=await rpc('team_chat_read',{p_token:T(),p_peer:arg(),p_before:Math.min(...ids)});if(g!==version||!root.isConnected)return;history=[...d.messages,...history];paint();}catch(e){toast(e.message);}};el('chatForm').onsubmit=async e=>{e.preventDefault();if(peer==='0')return;const text=el('chatText').value.trim();if(!text)return;el('chatSend').disabled=true;try{await rpc('team_chat_send',{p_token:T(),p_peer:arg(),p_body:text});if(root.isConnected){el('chatText').value='';await load(true);}}catch(e){toast(e.message);}finally{if(root.isConnected)el('chatSend').disabled=peer==='0';}};await load(true);if(root.isConnected)refreshTimer=setInterval(()=>{if(!document.hidden)load();},5000);
  }

  render();
})();
