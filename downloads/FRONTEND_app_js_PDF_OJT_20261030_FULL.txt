(() => {
  'use strict';

  const $ = id => document.getElementById(id);
  const VERSION = 'V1.0';
  const EXPECTED_BACKEND_BUILD = 'PDF-OJT-MATERIAL-TRACKING-V3-20261207';
  const SESSION_KEY = 'reserve_learning_v11_session';
  const LEGACY_SESSION_KEYS = ['reserve_cadre_stage4_2_session', 'learning_backup_v1_session'];
  const SYNC_INTERVAL_MS = 120000;
  const VIDEO_SYNC_INTERVAL_MS = 30000;
  const VIDEO_RANGE_MERGE_GAP_SECONDS = 1.25;
  const IDLE_LOGOUT_MS = 15 * 60 * 1000;
  const IDLE_WARNING_MS = 14 * 60 * 1000;
  const IDLE_ACTIVITY_KEY = 'reserve_learning_v1_last_activity';
  const SUBMISSION_CACHE_MS = 120000;
  const VIEW_KEY = 'reserve_learning_v11_view';
  const API_TIMING_KEY = 'reserve_learning_v1_api_timing';
  const FIRST_SCREEN_TIMEOUT_MS = 6500;
  const BACKGROUND_READ_TIMEOUT_MS = 12000;
  const LOGIN_REQUEST_TIMEOUT_MS = 8000;
  const LESSON_DETAIL_TIMEOUT_MS = 9000;
  const MUTATION_TIMEOUT_MS = 10000;
  const PDFJS_URL = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js';
  const PDFJS_WORKER = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  const XLSX_URL = 'https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js';

  const state = {
    token: '',
    user: null,
    mode: '',
    features: {},
    uploadConfig: { enabled: false, maxMb: 20, maxFilesPerBatch: 10, maxFilesPerSubmission: 20, allowedExtensions: [] },
    packages: [],
    adminOverview: [],
    adminCatalog: { packages: [], learners: [], assignments: [] },
    overviewDirty: false,
    activePackageId: '',
    activeLessonId: '',
    previewMode: false,
    tracker: null,
    youtubePlayers: new Map(),
    youtubeApiPromise: null,
    pdfJsPromise: null,
    xlsxPromise: null,
    pdfCache: new Map(),
    pdfPageObservers: new Set(),
    mediaObserver: null,
    adminTab: 'people',
    studentTab: 'courses',
    areaManagerView: 'tracking',
    manageOpenPackages: new Set(),
    manageOpenLessons: new Set(),
    selectedSubmissionFiles: [],
    activeSubmission: null,
    submissionCache: new Map(),
    submissionInflight: new Map(),
    adminSubmissions: { items: [], config: null, rootFolderUrl: '' },
    adminSubmissionsLoadedAt: 0,
    studentPackagesLoaded: false,
    adminCatalogLoaded: false,
    studentPackagesLoading: null,
    adminCatalogLoading: null,
    adminOverviewLoading: null,
    studentPackagesError: '',
    adminOverviewError: '',
    studentHomeRetryTimer: null,
    adminOverviewRetryTimer: null,
    studentLessonInflight: new Map(),
    adminTrackingDetailInflight: new Map(),
    adminPeopleRenderFrame: 0,
    adminCourseRenderFrame: 0,
    progressPending: new Map(),
    progressSaveInflight: new Map(),
    submissionDeleteChains: new Map(),
    apiConnected: false,
    connectionFailures: 0,
    lastApiSuccessAt: 0,
    healthCheckTimer: null,
    sessionRestoreInFlight: null,
    authGeneration: 0,
    selectedAdminContentFile: null,
    adminPeopleArea: '',
    adminPeopleCourseId: '',
    adminPeopleStatus: '',
    adminCourseId: '',
    adminCourseArea: '',
    adminCourseStatus: '',
    adminCourseStore: '',
    adminCourseSearch: '',
    adminCourseSort: 'attention',
    adminSubmissionSearch: '',
    adminSubmissionStatus: '',
    adminSubmissionArea: '',
    idleTimer: null,
    lastActivityAt: 0,
    lastActivityStoredAt: 0,
    idleWarned: false,
    loginPreflightPromise: null,
    loginPreflightDone: false,
    pendingLogoutToken: '',
    pendingLogoutTimer: null
  };

  const escapeHtml = (value = '') => String(value).replace(/[&<>"']/g, ch => ({
    '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
  }[ch]));
  const n = value => Number.isFinite(Number(value)) ? Number(value) : 0;
  const clean = value => String(value ?? '').trim();
  const normalize = value => clean(value).toLowerCase();
  const isAreaManagerUser = () => state.user?.roleKey === 'area_manager';
  const isTrackingUser = () => state.user?.roleKey === 'admin' || isAreaManagerUser();
  const isLearnerUser = () => state.user?.roleKey === 'student' || isAreaManagerUser();

  function configured() {
    return !!(window.LEARNING_CONFIG && /^https:\/\/script\.google\.com\/macros\/s\/.+\/exec(?:\?.*)?$/i.test(clean(window.LEARNING_CONFIG.API_URL)));
  }

  function recordApiTiming(action, clientMs, serverTiming = null) {
    const entry = { action, clientMs: Math.round(clientMs), at: Date.now() };
    if (serverTiming && typeof serverTiming === 'object') entry.server = serverTiming;
    try {
      const previous = JSON.parse(sessionStorage.getItem(API_TIMING_KEY) || '[]');
      const next = (Array.isArray(previous) ? previous : []).concat(entry).slice(-30);
      sessionStorage.setItem(API_TIMING_KEY, JSON.stringify(next));
    } catch {}
    try { console.info('[FAST_START_TIMING]', entry); } catch {}
  }

  function isTransientReadError(error) {
    return ['TIMEOUT','NETWORK_ERROR','NON_JSON_RESPONSE','HTTP_ERROR'].includes(error?.code || '');
  }

  function savedViewHint() {
    const saved = readViewState();
    if (saved?.view === 'student' || saved?.view === 'lesson' || saved?.areaManagerView === 'student') return 'student';
    return 'tracking';
  }

  const SAFE_RETRY_ACTIONS = new Set(['health','authWarm','loginStatus','bootstrap','studentPackages','studentHome','studentLesson','adminOverview','adminTracking','adminTrackingDetail','adminCatalog','getSubmission','adminSubmissions','getPdfContent','exportProgress']);

  function actionTimeout(action) {
    if (action === 'health') return 8000;
    if (action === 'authWarm') return 8000;
    if (action === 'loginStatus') return 5000;
    if (action === 'bootstrap') return 12000;
    if (action === 'login') return 12000;
    if (['studentPackages','studentHome','studentLesson','adminOverview','adminTracking','adminTrackingDetail','adminCatalog','getSubmission','adminSubmissions','exportProgress'].includes(action)) return 12000;
    return 20000;
  }

  function markConnectionSuccess(version = '') {
    state.apiConnected = true;
    state.connectionFailures = 0;
    state.lastApiSuccessAt = Date.now();
    setModeBadge('online', version ? `後端正常｜${version}` : '後端正常');
  }

  function isSessionExpiredError(error) {
    return /SESSION_EXPIRED|SESSION_REQUIRED/.test(error?.code || '') || /登入已逾時|請重新登入/.test(error?.message || '');
  }

  async function api(action, payload = {}, token = state.token, options = {}) {
    if (!configured()) throw new Error('尚未設定 Apps Script /exec 網址。');
    const startedAt = performance.now();
    const retryable = options.retry === true || (options.retry !== false && SAFE_RETRY_ACTIONS.has(action));
    const attempts = retryable ? 2 : 1;
    let lastError;
    for (let attempt = 0; attempt < attempts; attempt++) {
      const controller = new AbortController();
      const timeout = options.timeout || actionTimeout(action);
      const timer = setTimeout(() => controller.abort(), timeout);
      try {
        const response = await fetch(window.LEARNING_CONFIG.API_URL, {
          method: 'POST', headers: { 'Content-Type': 'text/plain;charset=UTF-8' },
          body: JSON.stringify({ action, payload: payload || {}, sessionToken: token || '' }),
          mode: 'cors', credentials: 'omit', cache: 'no-store', redirect: 'follow', referrerPolicy: 'no-referrer', signal: controller.signal
        });
        const text = await response.text();
        let result;
        try { result = JSON.parse(text); }
        catch {
          const err = new Error('後端暫時回應異常。');
          err.code = 'NON_JSON_RESPONSE'; err.retryable = true; throw err;
        }
        markConnectionSuccess(action === 'health' ? clean(result?.data?.version) : '');
        if (!response.ok) { const err = new Error(result?.error?.message || '後端連線失敗。'); err.code = result?.error?.code || 'HTTP_ERROR'; err.retryable = response.status >= 500; throw err; }
        if (!result || result.success !== true) { const err = new Error(result?.error?.message || '後端處理失敗。'); err.code = result?.error?.code || 'SERVER_ERROR'; err.retryable = false; throw err; }
        recordApiTiming(action, performance.now() - startedAt, result?.data?.timing || result?.data?.serverTiming || null);
        return result.data;
      } catch (error) {
        lastError = error;
        if (error?.name === 'AbortError') { const err = new Error('後端回應較慢，請稍候再試。'); err.code='TIMEOUT'; err.retryable=true; lastError=err; }
        else if (error instanceof TypeError && !error.code) { const err = new Error('目前網路連線不穩定，請稍候。'); err.code='NETWORK_ERROR'; err.retryable=true; lastError=err; }
        if (isSessionExpiredError(lastError) && token && token === state.token && state.user) logout('expired');
        if (!retryable || isSessionExpiredError(lastError) || lastError.retryable === false || attempt === attempts - 1) throw lastError;
        await new Promise(resolve => setTimeout(resolve, 500 + attempt * 500));
      } finally { clearTimeout(timer); }
    }
    throw lastError || new Error('連線失敗。');
  }

  function setModeBadge(mode, text) {
    const el = $('modeBadge');
    if (!el) return;
    el.className = `status-badge status-badge--${mode}`;
    el.textContent = text;
  }

  function showToast(message) {
    const el = $('toast');
    if (!el) return;
    el.textContent = message;
    el.hidden = false;
    clearTimeout(showToast.timer);
    showToast.timer = setTimeout(() => { el.hidden = true; }, 3000);
  }

  function setButtonBusy(button, busy, busyText = '處理中…') {
    if (!button) return;
    if (busy) {
      button.dataset.originalText = button.textContent;
      button.disabled = true;
      button.textContent = busyText;
    } else {
      button.disabled = false;
      if (button.dataset.originalText) button.textContent = button.dataset.originalText;
      delete button.dataset.originalText;
    }
  }

  function formatSeconds(seconds = 0) {
    const s = Math.max(0, Math.floor(n(seconds)));
    const h = Math.floor(s / 3600), m = Math.floor((s % 3600) / 60), sec = s % 60;
    if (h) return `${h}時${String(m).padStart(2, '0')}分`;
    if (m) return `${m}分${String(sec).padStart(2, '0')}秒`;
    return `${sec}秒`;
  }

  function formatDateTime(value) {
    const text = clean(value);
    if (!text) return '—';
    if (/^\d{4}\/\d{2}\/\d{2}/.test(text)) return text.slice(0, 16);
    const d = new Date(text);
    if (Number.isNaN(d.getTime())) return text;
    return new Intl.DateTimeFormat('zh-TW', {
      year: 'numeric', month: '2-digit', day: '2-digit', hour: '2-digit', minute: '2-digit', hour12: false
    }).format(d);
  }

  function packageDueText(pkg) {
    const raw = clean(pkg?.dueAt);
    if (!raw) return '';
    return raw.slice(0, 10).replace(/-/g, '/');
  }

  function packageIsOverdue(pkg) {
    if (!pkg || packageSummary(pkg).status === 'complete') return false;
    const raw = clean(pkg.dueAt);
    if (!raw) return false;
    const normalized = raw.slice(0, 10).replace(/\\/g, '-');
    if (!/^\d{4}-\d{2}-\d{2}$/.test(normalized)) return false;
    const end = new Date(normalized + 'T23:59:59');
    return !Number.isNaN(end.getTime()) && Date.now() > end.getTime();
  }

  function statusLabel(status) {
    return status === 'complete' ? '已完成' : status === 'in_progress' ? '進行中' : '未開始';
  }

  function statusTag(status) {
    const cls = status === 'complete' ? 'tag--success' : status === 'in_progress' ? 'tag--warning' : 'tag--muted';
    return `<span class="tag ${cls}">${statusLabel(status)}</span>`;
  }

  function packageSummary(pkg) {
    if (pkg?.forcedComplete) return { done: n(pkg.requiredDone), total: n(pkg.requiredTotal), percent: 100, status: 'complete', forced: true };
    if (Number.isFinite(Number(pkg.requiredTotal)) && Number.isFinite(Number(pkg.requiredDone))) {
      return { done: n(pkg.requiredDone), total: n(pkg.requiredTotal), percent: n(pkg.percent), status: pkg.status || 'not_started', forced: false };
    }
    const required = (pkg.lessons || []).filter(l => l.required !== false);
    const completed = required.filter(l => l.status === 'complete').length;
    const anyRule = pkg?.completionRule === '任一必修子課程完成';
    const done = anyRule ? (completed ? 1 : 0) : completed;
    const total = anyRule ? (required.length ? 1 : 0) : required.length;
    const percent = total ? Math.round(done * 100 / total) : 0;
    const status = total && done === total ? 'complete' : completed || required.some(l => l.status === 'in_progress') ? 'in_progress' : 'not_started';
    return { done, total, percent, status, forced: false };
  }

  function contentTypeLabel(type) {
    return ({ VIDEO: '影片', PDF: 'PDF', FILE: '下載檔', TEXT: '文字' })[clean(type).toUpperCase()] || clean(type) || '教材';
  }

  function contentTypes(lesson) {
    if (Array.isArray(lesson?.contentTypes)) {
      const types = [...new Set(lesson.contentTypes.map(contentTypeLabel).filter(Boolean))];
      return types.join('＋') || (n(lesson.contentCount) ? '教材' : '無教材');
    }
    const types = [...new Set((lesson?.contents || []).filter(c => c.enabled !== false).map(c => contentTypeLabel(c.type)))];
    return types.join('＋') || '教材';
  }

  function visibleLessonTitle(lesson) {
    return lesson?.title === '__PACKAGE_DIRECT__' ? '課程教材' : (lesson?.title || '子課程');
  }

  function youtubeId(url) {
    const raw = clean(url);
    if (!raw) return '';
    try {
      const u = new URL(raw);
      if (u.hostname.includes('youtu.be')) return u.pathname.split('/').filter(Boolean)[0] || '';
      if (u.searchParams.get('v')) return u.searchParams.get('v') || '';
      const parts = u.pathname.split('/').filter(Boolean);
      const idx = parts.findIndex(x => ['embed', 'shorts', 'live'].includes(x));
      return idx >= 0 ? parts[idx + 1] || '' : '';
    } catch { return ''; }
  }

  function isDriveUrl(url) {
    return /(?:drive|docs)\.google\.com/i.test(clean(url));
  }



  function googleFileId(url) {
    const raw = clean(url);
    let m = raw.match(/drive\.google\.com\/file\/d\/([^/?#]+)/i);
    if (!m) m = raw.match(/[?&]id=([^&#]+)/i);
    if (!m) m = raw.match(/docs\.google\.com\/(?:document|spreadsheets|presentation)\/d\/([^/?#]+)/i);
    return m ? m[1] : '';
  }

  function drivePreviewUrl(url) {
    const id = googleFileId(url);
    return id ? `https://drive.google.com/file/d/${encodeURIComponent(id)}/preview?embedded=true` : clean(url);
  }

  function directDownloadUrl(url) {
    const raw = clean(url);
    let m = raw.match(/docs\.google\.com\/document\/d\/([^/?#]+)/i);
    if (m) return `https://docs.google.com/document/d/${encodeURIComponent(m[1])}/export?format=docx`;
    m = raw.match(/docs\.google\.com\/spreadsheets\/d\/([^/?#]+)/i);
    if (m) return `https://docs.google.com/spreadsheets/d/${encodeURIComponent(m[1])}/export?format=xlsx`;
    m = raw.match(/docs\.google\.com\/presentation\/d\/([^/?#]+)/i);
    if (m) return `https://docs.google.com/presentation/d/${encodeURIComponent(m[1])}/export/pptx`;
    const id = googleFileId(raw);
    return id ? `https://drive.usercontent.google.com/download?id=${encodeURIComponent(id)}&export=download&confirm=t` : raw;
  }

  function saveViewState(overrides = {}) {
    if (!state.token || !state.user) return;
    const lessonVisible = $('lessonPage') && !$('lessonPage').hidden;
    const view = lessonVisible ? 'lesson' : (state.user.roleKey === 'admin' || (isAreaManagerUser() && state.areaManagerView === 'tracking')) ? 'admin' : 'student';
    const value = {
      view,
      areaManagerView: state.areaManagerView || 'tracking',
      activePackageId: state.activePackageId || '',
      activeLessonId: state.activeLessonId || '',
      adminTab: state.adminTab || 'people',
      studentTab: state.studentTab || 'courses',
      scrollY: Math.max(0, Math.round(window.scrollY || 0)),
      savedAt: Date.now(),
      ...overrides
    };
    try { sessionStorage.setItem(VIEW_KEY, JSON.stringify(value)); } catch {}
  }

  function readViewState() {
    try { return JSON.parse(sessionStorage.getItem(VIEW_KEY) || 'null'); } catch { return null; }
  }

  function clearViewState() {
    try { sessionStorage.removeItem(VIEW_KEY); } catch {}
  }

  function restoreScroll(value) {
    requestAnimationFrame(() => requestAnimationFrame(() => window.scrollTo({ top: Math.max(0, n(value)), behavior: 'auto' })));
  }

  function saveSession() {
    if (!state.token) return;
    const snapshot = {
      token: state.token,
      user: state.user ? {
        employeeId: state.user.employeeId || '',
        name: state.user.name || '',
        role: state.user.role || '',
        roleKey: state.user.roleKey || '',
        area: state.user.area || '',
        store: state.user.store || ''
      } : null,
      mode: state.mode || '',
      areaManagerView: state.areaManagerView || 'tracking',
      savedAt: Date.now()
    };
    sessionStorage.setItem(SESSION_KEY, JSON.stringify(snapshot));
    LEGACY_SESSION_KEYS.forEach(key => sessionStorage.removeItem(key));
  }

  function readSession() {
    const keys = [SESSION_KEY, ...LEGACY_SESSION_KEYS];
    for (const key of keys) {
      try {
        const value = JSON.parse(sessionStorage.getItem(key) || 'null');
        if (value?.token) return value;
      } catch {}
    }
    return null;
  }

  function clearSession() {
    [SESSION_KEY, ...LEGACY_SESSION_KEYS].forEach(key => sessionStorage.removeItem(key));
  }

  function readLastActivity() {
    try { return Number(sessionStorage.getItem(IDLE_ACTIVITY_KEY) || 0); } catch { return 0; }
  }

  function clearLastActivity() {
    try { sessionStorage.removeItem(IDLE_ACTIVITY_KEY); } catch {}
    state.lastActivityAt = 0;
    state.lastActivityStoredAt = 0;
    state.idleWarned = false;
  }

  function recordActivity(force = false) {
    if (!state.token || !state.user) return;
    const now = Date.now();
    if (!force && now - state.lastActivityAt < 1000) return;
    state.lastActivityAt = now;
    state.idleWarned = false;
    if (force || now - state.lastActivityStoredAt >= 15000) {
      try { sessionStorage.setItem(IDLE_ACTIVITY_KEY, String(now)); } catch {}
      state.lastActivityStoredAt = now;
    }
  }

  function checkIdleNow() {
    if (!state.token || !state.user) return false;
    if (state.tracker && (state.tracker.playingVideos.size || state.tracker.visiblePdfs.size)) recordActivity();
    const base = state.lastActivityAt || readLastActivity() || Date.now();
    const idleMs = Date.now() - base;
    if (idleMs >= IDLE_LOGOUT_MS) {
      logout('idle');
      return true;
    }
    if (idleMs >= IDLE_WARNING_MS && !state.idleWarned) {
      state.idleWarned = true;
      showToast('已閒置 14 分鐘，1 分鐘後將自動登出');
    }
    return false;
  }

  function startIdleMonitor(reset = false) {
    if (state.idleTimer) clearInterval(state.idleTimer);
    if (reset || !readLastActivity()) recordActivity(true);
    else {
      state.lastActivityAt = readLastActivity();
      state.lastActivityStoredAt = state.lastActivityAt;
    }
    state.idleTimer = setInterval(checkIdleNow, 10000);
  }

  function stopIdleMonitor() {
    if (state.idleTimer) clearInterval(state.idleTimer);
    state.idleTimer = null;
  }

  function scheduleHydrateDashboardData() {
    const token = state.token;
    Promise.resolve().then(() => {
      if (!token || state.token !== token || !state.user) return;
      hydrateDashboardData().catch(error => {
        if (!isTransientReadError(error)) showToast(error.message || '資料載入失敗');
      });
    });
  }

  function saveFoldState() {
    try {
      sessionStorage.setItem('reserve_learning_v11_folds', JSON.stringify({
        packages: [...state.manageOpenPackages], lessons: [...state.manageOpenLessons]
      }));
    } catch {}
  }

  function loadFoldState() {
    try {
      const data = JSON.parse(sessionStorage.getItem('reserve_learning_v11_folds') || '{}');
      state.manageOpenPackages = new Set(Array.isArray(data.packages) ? data.packages : []);
      state.manageOpenLessons = new Set(Array.isArray(data.lessons) ? data.lessons : []);
    } catch {}
  }

  async function checkHealth(options = {}) {
    if (!configured()) { setModeBadge('offline', '尚未設定'); return false; }
    if (navigator.onLine === false) { setModeBadge('offline', '裝置離線'); return false; }
    if (!state.apiConnected && !options.quiet) setModeBadge('checking', '正在連線…');
    try {
      const data = await api('health', {}, '', { retry: false, timeout: 4500 });
      const backendVersion = clean(data?.version);
      if (data?.features) state.features = { ...state.features, ...data.features };
      if (data?.ok) {
        if (clean(data?.build) && clean(data.build) !== EXPECTED_BACKEND_BUILD) {
          state.apiConnected = true;
          state.connectionFailures = 0;
          state.lastApiSuccessAt = Date.now();
          setModeBadge('checking', '後端版本待更新');
        } else markConnectionSuccess(backendVersion);
      } else setModeBadge('checking', '後端資料檢查中');
      return !!data?.ok;
    } catch (error) {
      state.connectionFailures += 1;
      const recentlyConnected = state.lastApiSuccessAt && Date.now() - state.lastApiSuccessAt < 60000;
      if (recentlyConnected) setModeBadge('online', '後端正常');
      else if (state.connectionFailures < 2) setModeBadge('checking', '連線較慢｜自動重試');
      else setModeBadge('offline', '連線異常');
      return false;
    }
  }

  function loginRetryDelay(account, attempt) {
    const value = clean(account).toUpperCase();
    let hash = 0;
    for (let i = 0; i < value.length; i++) hash = ((hash * 33) + value.charCodeAt(i)) >>> 0;
    return 250 + (hash % 400) + Math.max(0, attempt - 1) * 250;
  }

  function startLoginPreflight() {
    if (state.loginPreflightPromise) return state.loginPreflightPromise;
    if (state.loginPreflightDone || !configured() || navigator.onLine === false) return Promise.resolve(false);
    // Login Fast Path: preflight must never touch Sheets. The 5-minute server warm-up
    // owns data warming; the login page only checks whether the deployment responds.
    setModeBadge('checking', '檢查後端');
    const task = api('health', {}, '', { retry: false, timeout: 4500 })
      .then(data => {
        if (data?.features) state.features = { ...state.features, ...data.features };
        state.loginPreflightDone = true;
        if (clean(data?.build) && clean(data.build) !== EXPECTED_BACKEND_BUILD) setModeBadge('checking', '後端版本待更新');
        else setModeBadge('online', '後端正常');
        return !!data?.ok;
      })
      .catch(() => false)
      .finally(() => { state.loginPreflightPromise = null; });
    state.loginPreflightPromise = task;
    return task;
  }

  async function waitLoginPreflight() {
    // Fast Start V2: preflight warms the backend in parallel but never blocks login.
    if (!state.loginPreflightPromise) startLoginPreflight();
    return;
  }

  async function recoverLoginResult(payload, generation, maxWaitMs = 10000) {
    const end = Date.now() + maxWaitMs;
    let missingCount = 0;
    while (Date.now() < end) {
      if (generation !== state.authGeneration) return null;
      await new Promise(resolve => setTimeout(resolve, 600));
      try {
        const status = await api('loginStatus', { employeeId: payload.employeeId, requestId: payload.requestId }, '', { retry: false, timeout: 3000 });
        if (status?.status === 'done' && status.login?.sessionToken) return status.login;
        if (status?.status === 'missing') {
          missingCount += 1;
          if (missingCount >= 2) return null;
        } else missingCount = 0;
      } catch (error) {
        if (error?.code === 'UNKNOWN_ACTION') return null;
      }
    }
    return null;
  }

  function startConnectionMonitor() {
    if (state.healthCheckTimer) { clearInterval(state.healthCheckTimer); state.healthCheckTimer = null; }
    window.addEventListener('online', () => {
      setModeBadge('checking', state.token ? '網路已恢復' : '待登入');
      retryPendingProgress();
    });
    window.addEventListener('offline', () => setModeBadge('offline', '裝置離線'));
  }

  function captureBootstrap(data) {
    state.user = data.user || state.user || null;
    state.mode = data.mode || state.mode || '';
    state.features = { ...state.features, ...(data.features || {}) };
    state.uploadConfig = { ...state.uploadConfig, ...(data.uploadConfig || {}) };
    if (data.initialView === 'student' || data.initialView === 'tracking') state.areaManagerView = data.initialView;
    const hasOverview = Array.isArray(data.overview);
    const hasPackages = Array.isArray(data.packages);
    const hasCatalog = !!data.catalog;

    if (data.mode === 'admin') {
      state.adminOverview = hasOverview ? data.overview : [];
      state.overviewDirty = !hasOverview;
      state.adminCatalog = hasCatalog ? data.catalog : { packages: [], learners: [], assignments: [] };
      state.adminCatalogLoaded = hasCatalog;
      state.packages = [];
      state.studentPackagesLoaded = false;
    } else if (data.mode === 'area_manager') {
      state.adminOverview = hasOverview ? data.overview : [];
      state.overviewDirty = !hasOverview;
      state.packages = hasPackages ? data.packages : [];
      state.studentPackagesLoaded = hasPackages;
      state.adminCatalog = { packages: [], learners: [], assignments: [] };
      state.adminCatalogLoaded = false;
    } else {
      state.packages = hasPackages ? data.packages : [];
      state.studentPackagesLoaded = hasPackages;
      state.adminOverview = [];
      state.adminCatalog = { packages: [], learners: [], assignments: [] };
      state.overviewDirty = false;
      state.adminCatalogLoaded = false;
    }
    state.studentPackagesError = '';
    state.adminOverviewError = '';
  }

  async function ensureStudentPackages(force = false, options = {}) {
    if (!isLearnerUser()) return state.packages;
    if (!force && state.studentPackagesLoaded) return state.packages;
    if (state.studentPackagesLoading) return state.studentPackagesLoading;
    const action = state.features.splitReadV1 ? 'studentHome' : 'studentPackages';
    const background = !!options.background;
    state.studentPackagesError = '';
    if (!state.studentPackagesLoaded) renderStudent();
    const task = api(action, {}, state.token, { retry: false, timeout: background ? BACKGROUND_READ_TIMEOUT_MS : FIRST_SCREEN_TIMEOUT_MS })
      .then(data => {
        const packages = Array.isArray(data) ? data : (Array.isArray(data?.packages) ? data.packages : []);
        state.packages = packages;
        state.studentPackagesLoaded = true;
        state.studentPackagesError = '';
        if (state.studentHomeRetryTimer) { clearTimeout(state.studentHomeRetryTimer); state.studentHomeRetryTimer = null; }
        renderStudent();
        return packages;
      })
      .catch(error => {
        if (isTransientReadError(error) && state.token) {
          state.studentPackagesError = '課程資料載入較慢';
          renderStudent();
          if (!background && !state.studentHomeRetryTimer) {
            const token = state.token;
            state.studentHomeRetryTimer = setTimeout(() => {
              state.studentHomeRetryTimer = null;
              if (state.token !== token || state.studentPackagesLoaded) return;
              ensureStudentPackages(true, { background: true }).catch(() => {});
            }, 700);
          }
          return state.packages;
        }
        throw error;
      })
      .finally(() => { state.studentPackagesLoading = null; });
    state.studentPackagesLoading = task;
    return task;
  }

  async function ensureAdminCatalog(force = false) {
    if (state.user?.roleKey !== 'admin') return;
    if (!force && state.adminCatalogLoaded) return;
    if (state.adminCatalogLoading) return state.adminCatalogLoading;
    const task = api('adminCatalog', {}, state.token, { retry: true, timeout: 12000 })
      .then(data => {
        const catalog = data?.catalog || data;
        state.adminCatalog = catalog || { packages: [], learners: [], assignments: [] };
        state.adminCatalogLoaded = true;
        if (state.adminTab === 'manage') renderAdminManage();
        return state.adminCatalog;
      })
      .finally(() => { state.adminCatalogLoading = null; });
    state.adminCatalogLoading = task;
    return task;
  }

  function hydrateDashboardData() {
    if (!state.features.lazyDataV114 || !state.user) return Promise.resolve();
    if (state.user.roleKey === 'admin') {
      if (state.adminTab === 'manage') return ensureAdminCatalog();
      if (state.adminTab === 'submissions') return loadAdminSubmissions();
      return ensureAdminOverview();
    }
    if (isAreaManagerUser() && state.areaManagerView === 'tracking') return ensureAdminOverview();
    return ensureStudentPackages();
  }

  async function login(account, password) {
    const generation = ++state.authGeneration;
    const viewHint = savedViewHint();
    clearViewState();
    if (state.pendingLogoutTimer) { clearTimeout(state.pendingLogoutTimer); state.pendingLogoutTimer = null; }
    waitLoginPreflight();
    const requestId = `L${Date.now().toString(36)}${Math.random().toString(36).slice(2,10)}`;
    const payload = { employeeId: account, password, requestId, viewHint };
    const transientCodes = new Set(['TIMEOUT','NETWORK_ERROR','NON_JSON_RESPONSE','LOGIN_IN_PROGRESS']);
    let data = null;
    let firstError = null;

    try {
      data = await api('login', payload, '', { timeout: LOGIN_REQUEST_TIMEOUT_MS, retry: false });
    } catch (error) {
      firstError = error;
      if (!transientCodes.has(error?.code || '') || generation !== state.authGeneration) throw error;
      setModeBadge('checking', '正在確認登入結果');
      data = await recoverLoginResult(payload, generation, 7500);
    }

    if (!data && generation === state.authGeneration) {
      setModeBadge('checking', '後端連線較慢｜自動續接');
      await new Promise(resolve => setTimeout(resolve, loginRetryDelay(account, 1)));
      try {
        data = await api('login', payload, '', { timeout: LOGIN_REQUEST_TIMEOUT_MS, retry: false });
      } catch (error) {
        if (!transientCodes.has(error?.code || '')) throw error;
        data = await recoverLoginResult(payload, generation, 5000);
        if (!data) throw error;
      }
    }

    if (!data) throw firstError || new Error('登入未完成。');
    if (generation !== state.authGeneration) return false;
    state.token = data.sessionToken;
    state.loginPreflightDone = true;
    saveSession();
    const bootstrap = data.bootstrap || await api('bootstrap', { viewHint }, state.token, { retry: false, timeout: FIRST_SCREEN_TIMEOUT_MS });
    if (generation !== state.authGeneration) return false;
    captureBootstrap(bootstrap);
    saveSession();
    renderDashboard();
    recordActivity(true);
    startIdleMonitor(false);
    scheduleHydrateDashboardData();
    const oldToken = state.pendingLogoutToken;
    state.pendingLogoutToken = '';
    if (oldToken && oldToken !== state.token) setTimeout(() => api('logout', {}, oldToken, { timeout: 5000, retry: false }).catch(() => {}), 4000);
    return true;
  }
  async function restoreSession() {
    const saved = readSession();
    if (!saved?.token) return false;
    if (state.sessionRestoreInFlight) return state.sessionRestoreInFlight;
    const restoreToken = saved.token;
    const generation = state.authGeneration;
    state.token = restoreToken;
    const task = (async () => {
      try {
        const viewHint = savedViewHint();
        const data = await api('bootstrap', { viewHint }, restoreToken, { retry: false, timeout: FIRST_SCREEN_TIMEOUT_MS });
        if (generation !== state.authGeneration) return false;
        if (state.token !== restoreToken && state.user) return true;
        captureBootstrap(data);
        saveSession();
        renderDashboard();
        recordActivity(true);
        startIdleMonitor(false);
        await restoreSavedView();
        scheduleHydrateDashboardData();
        return true;
      } catch (error) {
        if (generation !== state.authGeneration) return false;
        if (isSessionExpiredError(error)) {
          if (state.token === restoreToken) state.token = '';
          state.user = null;
          state.mode = '';
          clearSession();
          clearViewState();
        } else if (state.token === restoreToken || !state.user) {
          state.token = restoreToken;
        }
        return false;
      } finally { state.sessionRestoreInFlight = null; }
    })();
    state.sessionRestoreInFlight = task;
    return task;
  }

  async function restoreSavedView() {
    const saved = readViewState();
    if (!saved || !state.user) return;
    if (state.user.roleKey === 'admin') {
      const tab = ['people','courses','manage','submissions'].includes(saved.adminTab) ? saved.adminTab : 'people';
      state.adminTab = tab;
      await setAdminTab(tab, false, false);
      restoreScroll(saved.scrollY);
      return;
    }
    if (isAreaManagerUser()) {
      state.areaManagerView = saved.areaManagerView === 'student' || saved.view === 'student' || saved.view === 'lesson' ? 'student' : 'tracking';
      if (state.areaManagerView === 'tracking') {
        const tab = ['people','courses'].includes(saved.adminTab) ? saved.adminTab : 'people';
        state.adminTab = tab;
        setAreaManagerView('tracking', false);
        await setAdminTab(tab, false, false);
        restoreScroll(saved.scrollY);
        return;
      }
      setAreaManagerView('student', false);
    }
    state.studentTab = ['records','report'].includes(saved.studentTab) ? saved.studentTab : 'courses';
    if (saved.view === 'lesson' && saved.activePackageId && saved.activeLessonId) {
      const found = findStudentLesson(saved.activePackageId, saved.activeLessonId);
      if (found.pkg && found.lesson) {
        state.activePackageId = saved.activePackageId;
        state.activeLessonId = saved.activeLessonId;
        state.previewMode = false;
        state.activeSubmission = null;
        startTracker();
        renderLessonPage();
        if (found.lesson.submissionMode && found.lesson.submissionMode !== '不需要' && state.features.submissions) loadStudentSubmission(found.lesson.id);
        restoreScroll(saved.scrollY);
        return;
      }
    }
    setStudentTab(state.studentTab, false);
    restoreScroll(saved.scrollY);
  }

  function configureTrackingRoleUi() {
    const admin = state.user?.roleKey === 'admin';
    const manager = isAreaManagerUser();
    const manageButton = document.querySelector('[data-admin-tab="manage"]');
    if (manageButton) manageButton.hidden = !admin;
    ensureSubmissionTab();
    const toggle = $('areaManagerViewToggle');
    if (toggle) toggle.hidden = !manager;
  }

  function setAreaManagerView(view, persist = true) {
    if (!isAreaManagerUser()) return;
    state.areaManagerView = view === 'student' ? 'student' : 'tracking';
    const tracking = state.areaManagerView === 'tracking';
    const toggle = $('areaManagerViewToggle');
    if (toggle) toggle.textContent = tracking ? '我的學習' : '轄區學習';
    $('lessonPage').hidden = true;
    $('studentDashboard').hidden = tracking;
    $('adminDashboard').hidden = !tracking;
    if (tracking) {
      if (!['people','courses'].includes(state.adminTab)) state.adminTab = 'people';
      renderAdmin();
      setAdminTab(state.adminTab, false, false);
      if (state.overviewDirty) ensureAdminOverview().catch(() => {});
    } else {
      renderStudent();
      setStudentTab(state.studentTab || 'courses', false);
      ensureStudentPackages().catch(error => showToast(error.message || '課程載入失敗'));
    }
    if (persist) saveViewState({ view: tracking ? 'admin' : 'student', areaManagerView: state.areaManagerView, scrollY: 0 });
    window.scrollTo({ top: 0, behavior: 'auto' });
  }

  function renderDashboard() {
    if ($('bootView')) $('bootView').hidden = true;
    $('loginView').hidden = true;
    $('dashboardView').hidden = false;
    $('lessonPage').hidden = true;
    $('userName').textContent = state.user?.name || '—';
    $('userRole').textContent = state.user?.role || '—';
    $('userMeta').textContent = `${state.user?.employeeId || '—'}｜${state.user?.area || '—'}｜${state.user?.store || '—'}`;
    configureTrackingRoleUi();
    if (state.user?.roleKey === 'admin') {
      $('studentDashboard').hidden = true;
      $('adminDashboard').hidden = false;
      renderAdmin();
      setAdminTab(state.adminTab || 'people', false);
    } else if (isAreaManagerUser()) {
      setAreaManagerView(state.areaManagerView || 'tracking', false);
    } else {
      $('studentDashboard').hidden = false;
      $('adminDashboard').hidden = true;
      renderStudent();
    }
  }

  function summarySkeleton(count) {
    return Array.from({ length: count }, () => '<article class="summary-card is-loading"><span class="skeleton-line skeleton-line--short"></span><strong class="skeleton-line skeleton-line--value"></strong></article>').join('');
  }

  function listSkeleton(count = 4) {
    return '<div class="fast-start-list">' + Array.from({ length: count }, () => '<article class="fast-start-card"><span class="skeleton-line skeleton-line--title"></span><span class="skeleton-line"></span><span class="skeleton-line skeleton-line--medium"></span></article>').join('') + '</div>';
  }

  function renderStudent() {
    if (!state.studentPackagesLoaded) {
      $('studentSummary').innerHTML = summarySkeleton(3);
      $('packageList').innerHTML = state.studentPackagesError
        ? `<div class="load-state"><strong>${escapeHtml(state.studentPackagesError)}</strong><button class="secondary-button primary-button--fit" type="button" data-retry-student-home>重新載入</button></div>`
        : listSkeleton(4);
      const retry = document.querySelector('[data-retry-student-home]');
      if (retry) retry.onclick = () => ensureStudentPackages(true).catch(error => showToast(error.message || '課程載入失敗'));
      return;
    }
    let total = 0, done = 0;
    state.packages.forEach(pkg => { const s = packageSummary(pkg); total += s.total; done += s.done; });
    const complete = state.packages.filter(pkg => packageSummary(pkg).status === 'complete').length;
    $('studentSummary').innerHTML = `
      <article class="summary-card"><span>課程</span><strong>${state.packages.length}</strong></article>
      <article class="summary-card"><span>必修完成</span><strong>${done}/${total}</strong></article>
      <article class="summary-card"><span>課程完成</span><strong>${complete}/${state.packages.length}</strong></article>`;
    $('packageList').innerHTML = state.packages.length ? state.packages.map(renderPackageCard).join('') : '<div class="empty-state"><h3>目前沒有指派課程</h3></div>';
    bindStudentPackageEvents();
    if (state.studentTab === 'records') renderStudentRecords();
  }

  function renderPackageCard(pkg) {
    const summary = packageSummary(pkg);
    const overdue = packageIsOverdue(pkg);
    const dueText = packageDueText(pkg);
    const lessons = pkg.lessons || [];
    const next = lessons.find(l => l.status !== 'complete') || lessons[0];
    const meta = [
      clean(pkg.description),
      pkg.completionRule === '任一必修子課程完成' ? '任一必修完成即可' : '',
      dueText ? `截止 ${dueText}` : '',
      overdue ? '已逾期' : ''
    ].filter(Boolean).join('｜');
    const rows = lessons.map((lesson, index) => `
      <div class="lesson-row ${lesson.status === 'complete' ? 'is-complete' : ''}">
        <div class="lesson-number">${lesson.status === 'complete' ? '✓' : index + 1}</div>
        <div class="lesson-info"><strong>${escapeHtml(visibleLessonTitle(lesson))}</strong><small>${escapeHtml(contentTypes(lesson))}${n(lesson.videoSeconds) + n(lesson.pdfSeconds) > 0 ? `｜累積 ${formatSeconds(n(lesson.videoSeconds) + n(lesson.pdfSeconds))}` : ''}${lesson.submissionMode && lesson.submissionMode !== '不需要' ? `｜作業：${escapeHtml(lesson.submissionMode)}` : ''}</small></div>
        <div class="lesson-status">${statusTag(lesson.status)}<button class="course-open-button" type="button" data-open-lesson="${escapeHtml(lesson.id)}" data-package-id="${escapeHtml(pkg.id)}">${lesson.status === 'not_started' ? '開始' : '查看'}</button></div>
      </div>`).join('');
    return `<article class="package-card">
      <div class="package-header"><div class="package-topline"><div><h3 class="package-title">${escapeHtml(pkg.title)}</h3>${meta ? `<p class="package-meta">${escapeHtml(meta)}</p>` : ''}</div><div class="package-status-stack">${overdue ? '<span class="tag tag--danger">已逾期</span>' : ''}${statusTag(summary.status)}</div></div>
      <div class="progress-line"><span style="width:${summary.percent}%"></span></div><div class="progress-meta"><span>${summary.done} / ${summary.total} 個必修項目完成</span><strong>${summary.percent}%</strong></div>
      <div class="package-actions"><button class="secondary-button" type="button" data-toggle-package="${escapeHtml(pkg.id)}">展開子項目</button>${next ? `<button class="primary-button" type="button" data-open-lesson="${escapeHtml(next.id)}" data-package-id="${escapeHtml(pkg.id)}">${summary.status === 'complete' ? '再次查看' : '繼續學習'}</button>` : ''}</div></div>
      <div class="lesson-list" data-package-lessons="${escapeHtml(pkg.id)}" hidden>${rows}</div></article>`;
  }

  function bindStudentPackageEvents() {
    document.querySelectorAll('[data-toggle-package]').forEach(button => {
      button.onclick = () => {
        const list = document.querySelector(`[data-package-lessons="${CSS.escape(button.dataset.togglePackage)}"]`);
        if (!list) return;
        list.hidden = !list.hidden;
        const card = button.closest('.package-card');
        if (card) card.classList.toggle('is-expanded', !list.hidden);
        button.textContent = list.hidden ? '展開子項目' : '收合子項目';
      };
    });
    document.querySelectorAll('[data-open-lesson]').forEach(button => {
      button.onclick = () => openLesson(button.dataset.packageId, button.dataset.openLesson);
    });
  }

  function renderStudentRecords() {
    const records = [];
    state.packages.forEach(pkg => (pkg.lessons || []).forEach(lesson => records.push({ pkg, lesson })));
    $('studentRecordsList').innerHTML = records.length ? records.map(({ pkg, lesson }) => `
      <article class="record-card"><div class="record-card__top"><div><strong>${escapeHtml(visibleLessonTitle(lesson))}</strong><p class="package-meta">${escapeHtml(pkg.title)}</p></div>${statusTag(lesson.status)}</div>
      <div class="record-grid"><div><span>影片觀看</span><strong>${n(lesson.videoSeconds) ? formatSeconds(lesson.videoSeconds) : '—'}</strong></div><div><span>PDF閱讀</span><strong>${n(lesson.pdfSeconds) ? formatSeconds(lesson.pdfSeconds) : '—'}</strong></div><div><span>課程狀態</span><strong>${statusLabel(lesson.status)}</strong></div><div><span>完成時間</span><strong>${formatDateTime(lesson.completedAt)}</strong></div></div></article>`).join('') : '<div class="empty-state"><h3>目前沒有學習紀錄</h3></div>';
  }

  function findStudentLesson(packageId, lessonId) {
    const pkg = state.packages.find(x => x.id === packageId);
    return { pkg, lesson: pkg?.lessons?.find(x => x.id === lessonId) || null };
  }

  async function ensureStudentLessonDetail(packageId, lessonId) {
    let found = findStudentLesson(packageId, lessonId);
    if (!state.features.splitReadV1 || found.lesson?.detailLoaded !== false) return found;
    const key = clean(packageId) + '|' + clean(lessonId);
    const inflight = state.studentLessonInflight.get(key);
    if (inflight) return inflight;
    const task = (async () => {
      const data = await api('studentLesson', { lessonId }, state.token, { retry: false, timeout: LESSON_DETAIL_TIMEOUT_MS });
      const detail = data?.lesson;
      if (!detail?.id) throw new Error('教材資料格式不完整');
      const pkg = state.packages.find(x => x.id === (data.packageId || packageId));
      if (!pkg) throw new Error('找不到課程');
      const position = (pkg.lessons || []).findIndex(x => x.id === detail.id);
      if (position < 0) throw new Error('找不到子課程');
      if (clean(data.pdfDisplayMode)) pkg.pdfDisplayMode = data.pdfDisplayMode;
      pkg.lessons[position] = { ...pkg.lessons[position], ...detail, detailLoaded: true };
      return { pkg, lesson: pkg.lessons[position] };
    })().finally(() => state.studentLessonInflight.delete(key));
    state.studentLessonInflight.set(key, task);
    return task;
  }

  async function openLesson(packageId, lessonId) {
    let { pkg, lesson } = findStudentLesson(packageId, lessonId);
    if (!pkg || !lesson) return;
    if (state.features.splitReadV1 && lesson.detailLoaded === false) {
      state.activePackageId = packageId;
      state.activeLessonId = lessonId;
      $('studentDashboard').hidden = true;
      $('adminDashboard').hidden = true;
      $('lessonPage').hidden = false;
      $('lessonPackageName').textContent = pkg.title;
      $('lessonTitle').textContent = visibleLessonTitle(lesson);
      $('lessonMeta').innerHTML = '';
      $('lessonContent').innerHTML = '<div class="empty-state"><h3>正在載入教材…</h3></div>';
      try { ({ pkg, lesson } = await ensureStudentLessonDetail(packageId, lessonId)); }
      catch (error) {
        $('lessonContent').innerHTML = `<div class="load-state lesson-load-error"><strong>${escapeHtml(error.message || '教材載入失敗')}</strong><button class="secondary-button primary-button--fit" type="button" data-retry-lesson>重新載入教材</button></div>`;
        const retry = document.querySelector('[data-retry-lesson]');
        if (retry) retry.onclick = () => openLesson(packageId, lessonId);
        return;
      }
    }
    state.activePackageId = packageId;
    state.activeLessonId = lessonId;
    state.previewMode = false;
    state.activeSubmission = null;
    state.selectedSubmissionFiles = [];

    if (lesson.status === 'not_started') {
      lesson.status = 'in_progress';
      api('saveProgress', { lessonId: lesson.id, contentProgress: lesson.contentProgress || {} }).then(packages => {
        if (Array.isArray(packages)) state.packages = packages;
      }).catch(error => showToast(error.message || '開始紀錄寫入失敗'));
    }
    startTracker();
    renderLessonPage();
    saveViewState({ view: 'lesson', activePackageId: packageId, activeLessonId: lessonId, scrollY: 0 });
    if (lesson.submissionMode && lesson.submissionMode !== '不需要' && state.features.submissions) {
      loadStudentSubmission(lesson.id);
    }
  }

  function openAdminPreview(pkg) {
    const lessons = (pkg?.lessons || []).filter(l => l.enabled !== false && (l.title !== '__PACKAGE_DIRECT__' || (l.contents || []).some(c => c.enabled !== false)));
    const lesson = lessons[0];
    if (!lesson) { showToast('此課程尚未建立可預覽的教材'); return; }
    state.previewMode = true;
    state.activePackageId = pkg.id;
    state.activeLessonId = lesson.id;
    state.activeSubmission = null;
    renderLessonPage(true);
  }

  function activeLesson() {
    if (state.previewMode) {
      const pkg = findCatalogPackage(state.activePackageId);
      const lesson = pkg?.lessons?.find(l => l.id === state.activeLessonId);
      return { pkg, lesson };
    }
    return findStudentLesson(state.activePackageId, state.activeLessonId);
  }

  function buildCriteria(lesson) {
    const required = lesson.videoPassPercent != null;
    const finishLabel = lesson?.title === '__PACKAGE_DIRECT__' ? '完成此課程' : '完成此子課程';
    if (!required) return `<div class="criteria-panel"><strong>完成條件</strong><div class="criteria-list"><span class="criteria-item is-pass">✓ 無額外閱讀門檻</span></div></div>`;
    const percent = n(lesson.criteria?.videoPercent);
    const passed = !!lesson.criteria?.videoPassed;
    return `<div class="criteria-panel"><strong>完成條件</strong><div class="criteria-list"><span class="criteria-item ${passed ? 'is-pass' : ''}" data-video-criteria><span data-video-criteria-state>${passed ? '✓' : '○'}</span> 影片內容已看 <strong data-video-criteria-percent>${Math.min(100, Math.round(percent))}%</strong> / 需 ${n(lesson.videoPassPercent)}%</span></div></div>`;
  }

  function renderPdfLibrary(items) {
    const searchable = items.length >= 6;
    const rows = items.map((item, index) => {
      const time = Math.max(0, n(trackerProgress(item).seconds));
      return `<button type="button" class="pdf-library__item" data-pdf-library-item="${escapeHtml(item.id)}" aria-pressed="false">
        <span class="pdf-library__number">${index + 1}.</span>
        <span class="pdf-library__name">${escapeHtml(item.title || 'PDF 教材')}</span>
        <small class="pdf-library__time" data-pdf-library-time="${escapeHtml(item.id)}">${time ? `已讀 ${formatSeconds(time)}` : '尚未閱讀'}</small>
      </button>`;
    }).join('');
    return `<section class="pdf-library" data-pdf-library aria-label="PDF 教材清單">
      <div class="pdf-library__collection">
        <div class="pdf-library__heading"><strong>PDF 教材</strong><span data-pdf-library-count>${items.length} 份</span></div>
        ${searchable ? '<input type="search" class="pdf-library__search" data-pdf-library-search aria-label="搜尋教材名稱或編號" placeholder="搜尋教材名稱或編號" autocomplete="off">' : ''}
        <div class="pdf-library__list" data-pdf-library-list aria-label="可選擇的 PDF 教材">${rows}</div>
        <div class="pdf-library__no-results" data-pdf-library-no-results hidden>找不到符合的教材</div>
      </div>
      <div class="pdf-library__reader" data-pdf-library-reader>
        <div class="pdf-library__empty" data-pdf-library-placeholder>從清單選一份 PDF，才會載入閱讀器。</div>
        <div data-pdf-library-active hidden>
          <div class="pdf-library__reader-head">
            <div class="pdf-library__reader-title"><small data-pdf-library-position></small><strong data-pdf-library-title></strong></div>
            <div class="pdf-library__reader-actions">
              <button type="button" class="mini-button" data-pdf-library-nav="-1">上一份</button>
              <button type="button" class="mini-button" data-pdf-library-nav="1">下一份</button>
              <button type="button" class="mini-button" data-pdf-library-close>收起</button>
            </div>
          </div>
          <div data-pdf-library-viewer></div>
        </div>
      </div>
    </section>`;
  }

  function disposePdfBlock(block) {
    if (!block) return;
    block._pdfDisposed = true;
    if (state.mediaObserver) {
      try { state.mediaObserver.unobserve(block); } catch {}
    }
    if (state.tracker) state.tracker.visiblePdfs.delete(block.dataset.contentId);
    if (block._pdfPageObserver) {
      try { block._pdfPageObserver.disconnect(); } catch {}
      state.pdfPageObservers.delete(block._pdfPageObserver);
      block._pdfPageObserver = null;
    }
    if (block._pdfDocument) {
      const pdf = block._pdfDocument;
      block._pdfDocument = null;
      try { Promise.resolve(pdf.destroy()).catch(() => {}); } catch {}
    }
  }

  function bindPdfLibrary() {
    const library = $('lessonContent').querySelector('[data-pdf-library]');
    if (!library) return;
    const { lesson } = activeLesson();
    const items = (lesson?.contents || []).filter(item => item.enabled !== false && clean(item.type).toUpperCase() === 'PDF');
    const byId = new Map(items.map(item => [clean(item.id), item]));
    const list = library.querySelector('[data-pdf-library-list]');
    const viewer = library.querySelector('[data-pdf-library-viewer]');
    const active = library.querySelector('[data-pdf-library-active]');
    const placeholder = library.querySelector('[data-pdf-library-placeholder]');
    const title = library.querySelector('[data-pdf-library-title]');
    const position = library.querySelector('[data-pdf-library-position]');
    const previous = library.querySelector('[data-pdf-library-nav="-1"]');
    const next = library.querySelector('[data-pdf-library-nav="1"]');
    const count = library.querySelector('[data-pdf-library-count]');
    let selected = '';
    const allRows = [...list.querySelectorAll('[data-pdf-library-item]')];
    const visibleRows = () => allRows.filter(row => !row.hidden);
    const syncNavigation = () => {
      const rows = visibleRows();
      const index = rows.findIndex(row => row.dataset.pdfLibraryItem === selected);
      previous.disabled = !rows.length || index <= 0;
      next.disabled = !rows.length || index >= rows.length - 1;
      if (index < 0) next.disabled = !rows.length;
    };
    const close = () => {
      const old = viewer.querySelector('[data-media-block]');
      if (old) disposePdfBlock(old);
      viewer.replaceChildren();
      selected = '';
      active.hidden = true;
      placeholder.hidden = false;
      allRows.forEach(row => {
        row.classList.remove('is-active');
        row.setAttribute('aria-pressed', 'false');
      });
      syncNavigation();
    };
    const open = (id, scrollOnMobile = true) => {
      const item = byId.get(clean(id));
      if (!item) return;
      if (selected === clean(id) && !active.hidden) return;
      const old = viewer.querySelector('[data-media-block]');
      if (old) disposePdfBlock(old);
      selected = clean(id);
      active.hidden = false;
      placeholder.hidden = true;
      title.textContent = item.title || 'PDF 教材';
      position.textContent = `${items.findIndex(entry => clean(entry.id) === selected) + 1} / ${items.length}`;
      allRows.forEach(row => {
        const current = row.dataset.pdfLibraryItem === selected;
        row.classList.toggle('is-active', current);
        row.setAttribute('aria-pressed', String(current));
      });
      viewer.innerHTML = renderContentBlock(item);
      const block = viewer.querySelector('[data-media-block]');
      if (block) {
        if (state.mediaObserver) state.mediaObserver.observe(block);
        mountPdf(block);
      }
      syncNavigation();
      if (scrollOnMobile && window.matchMedia('(max-width: 900px)').matches) {
        requestAnimationFrame(() => active.scrollIntoView({ block: 'start', behavior: 'smooth' }));
      }
    };
    list.addEventListener('click', event => {
      const row = event.target.closest('[data-pdf-library-item]');
      if (row && list.contains(row)) open(row.dataset.pdfLibraryItem);
    });
    const search = library.querySelector('[data-pdf-library-search]');
    if (search) search.addEventListener('input', () => {
      const query = clean(search.value).normalize('NFKC').toLocaleLowerCase();
      allRows.forEach(row => {
        const item = byId.get(row.dataset.pdfLibraryItem);
        row.hidden = !!query && !(item?.title || '').normalize('NFKC').toLocaleLowerCase().includes(query);
      });
      const shown = visibleRows().length;
      count.textContent = query ? `${shown} / ${items.length} 份` : `${items.length} 份`;
      library.querySelector('[data-pdf-library-no-results]').hidden = shown !== 0;
      syncNavigation();
    });
    library.querySelector('[data-pdf-library-close]').onclick = close;
    [previous, next].forEach(button => {
      button.onclick = () => {
        const rows = visibleRows();
        const index = rows.findIndex(row => row.dataset.pdfLibraryItem === selected);
        const step = Number(button.dataset.pdfLibraryNav);
        const target = rows[index < 0 ? 0 : index + step];
        if (target) open(target.dataset.pdfLibraryItem, false);
      };
    });
    syncNavigation();
  }

  function pdfModeForPackage(pkg) {
    // Compatibility for the newly imported FCC document library until GAS is deployed.
    // Every other legacy course remains in its original expanded-PDF mode.
    const mode = clean(pkg?.pdfDisplayMode);
    if (mode === '清單點選' || mode === '直接展開') return mode;
    return clean(pkg?.id) === 'PKG8C2B197C20' ? '清單點選' : '直接展開';
  }

  function renderLessonPage(preview = false) {
    const { pkg, lesson } = activeLesson();
    if (!pkg || !lesson) return;
    const previous = $('lessonContent').querySelector('[data-pdf-library-viewer] [data-media-block]');
    if (previous) disposePdfBlock(previous);
    $('studentDashboard').hidden = true;
    $('adminDashboard').hidden = true;
    $('lessonPage').hidden = false;
    $('lessonPackageName').textContent = pkg.title;
    $('lessonTitle').textContent = visibleLessonTitle(lesson);
    $('lessonMeta').innerHTML = (preview ? '<div class="preview-banner">學員視角預覽</div>' : '') + `<span class="tag">${escapeHtml(contentTypes(lesson))}</span><span class="tag ${lesson.required ? 'tag--warning' : 'tag--muted'}">${lesson.required ? '必修' : '選修'}</span>`;
    const contents = (lesson.contents || []).filter(c => c.enabled !== false);
    const pdfs = contents.filter(item => clean(item.type).toUpperCase() === 'PDF');
    let html = '';
    if (pdfs.length && pdfModeForPackage(pkg) === '清單點選') {
      let added = false;
      html = contents.map(item => {
        if (clean(item.type).toUpperCase() === 'PDF') {
          if (added) return '';
          added = true;
          return renderPdfLibrary(pdfs);
        }
        return renderContentBlock(item);
      }).join('');
    } else html = contents.map(renderContentBlock).join('');
    $('lessonContent').innerHTML = buildCriteria(lesson) + (html || '<div class="content-placeholder">尚未設定教材</div>');
    updateLessonFooter(lesson, preview);
    bindLessonMedia();
    bindPdfLibrary();
    bindDownloadButtons();
    if (!preview && lesson.submissionMode && lesson.submissionMode !== '不需要' && state.features.submissions) renderStudentSubmissionShell(lesson);
    window.scrollTo({ top: 0, behavior: 'auto' });
  }

  function trackerProgress(item) {
    const lesson = activeLesson().lesson;
    const progress = state.tracker?.contentProgress || lesson?.contentProgress || {};
    return progress[item.id] || {};
  }

  function renderContentBlock(item) {
    const type = clean(item.type).toUpperCase();
    const title = escapeHtml(item.title || '教材');
    const url = clean(item.url);
    const progress = trackerProgress(item);
    if (type === 'TEXT') return `<article class="content-block"><h3>${title}</h3><div class="text-material">${escapeHtml(item.text || '').replace(/\n/g, '<br>')}</div></article>`;
    if (type === 'FILE') return `<article class="content-block content-block--file" data-file-content-id="${escapeHtml(item.id)}"><h3>${title}</h3>${url ? `<div class="download-card"><button class="primary-button primary-button--fit" type="button" data-direct-download="${escapeHtml(url)}">下載教材</button></div>` : '<div class="content-placeholder">教材尚未設定</div>'}</article>`;
    if (type === 'VIDEO') {
      const id = youtubeId(url);
      if (!id) return `<article class="content-block"><h3>${title}</h3><div class="content-placeholder">影片連結格式不正確</div></article>`;
      const percent = n(progress.duration) > 0 ? Math.min(100, Math.floor(n(progress.seconds) * 100 / n(progress.duration))) : 0;
      const resume = n(progress.position);
      return `<article class="content-block video-content" data-media-block data-content-id="${escapeHtml(item.id)}" data-media-type="VIDEO" data-youtube-id="${escapeHtml(id)}"><h3>${title}</h3><div class="video-player"><div class="video-player__target" id="video_${escapeHtml(item.id)}"><div class="media-lazy-placeholder"><div><strong>載入影片…</strong></div></div></div></div><div class="pdf-status-line video-status-line"><span>已看：<strong data-video-time="${escapeHtml(item.id)}">${formatSeconds(progress.seconds || 0)}</strong></span><span>覆蓋：<strong data-video-percent="${escapeHtml(item.id)}">${percent}%</strong></span><span data-video-resume="${escapeHtml(item.id)}"${resume > 5 ? '' : ' hidden'}>上次位置：<strong>${formatSeconds(resume)}</strong></span></div></article>`;
    }
    if (type === 'PDF') {
      if (!url) return `<article class="content-block"><h3>${title}</h3><div class="content-placeholder">PDF 尚未設定</div></article>`;
      return `<article class="content-block pdf-content" data-media-block data-content-id="${escapeHtml(item.id)}" data-media-type="PDF" data-pdf-url="${escapeHtml(url)}"><h3>${title}</h3><div class="pdf-zoom-toolbar" data-pdf-toolbar><button type="button" class="mini-button" data-pdf-zoom-out disabled aria-label="縮小 PDF">－</button><strong data-pdf-zoom-value>載入中</strong><button type="button" class="mini-button" data-pdf-zoom-in disabled aria-label="放大 PDF">＋</button><button type="button" class="mini-button" data-pdf-zoom-fit disabled>符合頁寬</button><small>手機放大後可左右滑動</small></div><div class="pdf-embed-shell" data-pdf-host="${escapeHtml(item.id)}"><div class="pdf-loading">正在載入 PDF…</div></div><div class="pdf-status-line"><span>閱讀：<strong data-pdf-time="${escapeHtml(item.id)}">${formatSeconds(progress.seconds || 0)}</strong></span></div></article>`;
    }
    return '';
  }


  function nextLessonFor(pkg, lesson) {
    const lessons = (pkg?.lessons || []).filter(x => x.enabled !== false);
    const index = lessons.findIndex(x => x.id === lesson?.id);
    return index >= 0 ? (lessons[index + 1] || null) : null;
  }

  function updateLessonFooter(lesson, preview = false) {
    const back = $('lessonBackBottomButton'), complete = $('completeLessonButton'), next = $('nextLessonButton');
    if (back) { back.hidden = false; back.textContent = preview ? '← 返回課程管理' : '← 返回課程'; }
    if (!complete || !next) return;
    if (preview) { complete.hidden = true; next.hidden = true; return; }
    const { pkg } = activeLesson();
    const following = nextLessonFor(pkg, lesson);
    if (lesson.status === 'complete') {
      complete.hidden = true;
      next.hidden = !following;
      next.textContent = following ? `繼續下一個：${visibleLessonTitle(following)} →` : '已完成本課程最後一項';
    } else {
      complete.hidden = false;
      complete.disabled = false;
      complete.textContent = lesson?.title === '__PACKAGE_DIRECT__' ? '完成此課程' : '完成此子課程';
      next.hidden = true;
    }
  }

  async function goNextLesson() {
    if (state.previewMode) { closeLesson(false); return; }
    const { pkg, lesson } = activeLesson();
    const next = nextLessonFor(pkg, lesson);
    if (!next) { closeLesson(false); return; }
    if (state.tracker?.dirty) flushProgress(false).catch(() => {});
    stopTracker();
    await openLesson(pkg.id, next.id);
  }

  function bindDownloadButtons() {
    document.querySelectorAll('[data-direct-download]').forEach(button => {
      button.onclick = () => {
        const raw = clean(button.dataset.directDownload);
        if (!raw) return;
        const url = directDownloadUrl(raw);
        saveViewState();
        const link = document.createElement('a');
        link.href = url;
        link.rel = 'noopener';
        link.style.display = 'none';
        document.body.appendChild(link);
        link.click();
        setTimeout(() => link.remove(), 1000);
      };
    });
  }

  function loadPdfJs() {
    if (window.pdfjsLib?.getDocument) {
      window.pdfjsLib.GlobalWorkerOptions.workerSrc = PDFJS_WORKER;
      return Promise.resolve(window.pdfjsLib);
    }
    if (state.pdfJsPromise) return state.pdfJsPromise;
    state.pdfJsPromise = new Promise((resolve, reject) => {
      const script = document.createElement('script');
      script.src = PDFJS_URL;
      script.async = true;
      script.onload = () => {
        if (!window.pdfjsLib?.getDocument) { reject(new Error('PDF 閱讀器載入失敗')); return; }
        window.pdfjsLib.GlobalWorkerOptions.workerSrc = PDFJS_WORKER;
        resolve(window.pdfjsLib);
      };
      script.onerror = () => reject(new Error('PDF 閱讀器載入失敗'));
      document.head.appendChild(script);
    });
    return state.pdfJsPromise;
  }

  function base64Bytes(value) {
    const binary = atob(value || '');
    const bytes = new Uint8Array(binary.length);
    for (let i = 0; i < binary.length; i++) bytes[i] = binary.charCodeAt(i);
    return bytes;
  }

  async function mountPdf(block) {
    if (!block || block._pdfDisposed || block.dataset.loaded === '1') return;
    block.dataset.loaded = '1';
    const contentId = block.dataset.contentId;
    const host = block.querySelector('[data-pdf-host]');
    if (!host) return;
    host.oncontextmenu = event => event.preventDefault();
    const toolbar = block.querySelector('[data-pdf-toolbar]');
    const plus = toolbar?.querySelector('[data-pdf-zoom-in]');
    const minus = toolbar?.querySelector('[data-pdf-zoom-out]');
    const fit = toolbar?.querySelector('[data-pdf-zoom-fit]');
    const label = toolbar?.querySelector('[data-pdf-zoom-value]');
    const levels = [1,1.25,1.5,1.75,2,2.5,3];
    const mobile = window.innerWidth <= 760;
    let zoom = mobile ? 1.5 : 1;
    let generation = 1, stack = null, observer = null, baseWidth = 1, baseHeight = 1, fitScale = 1, available = 1;
    const rendered = new Set();
    const controls = () => {
      if (label) label.textContent = Math.round(zoom * 100) + '%';
      if (minus) minus.disabled = zoom <= 1;
      if (plus) plus.disabled = zoom >= 3;
      if (fit) fit.disabled = zoom === 1;
    };
    const placeholderCanvas = (w,h) => {
      const canvas = document.createElement('canvas');
      canvas.className = 'pdf-page-canvas';
      canvas.style.width = Math.ceil(w) + 'px';
      canvas.style.height = Math.ceil(h) + 'px';
      canvas.addEventListener('contextmenu', e => e.preventDefault());
      return canvas;
    };
    const clearPage = (wrap,w,h) => {
      if (wrap._task) { try { wrap._task.cancel(); } catch {} wrap._task = null; }
      const old = wrap.querySelector('canvas');
      const fresh = placeholderCanvas(w,h);
      if (old) { old.replaceWith(fresh); old.width=0; old.height=0; }
      else wrap.appendChild(fresh);
      wrap.dataset.rendered = '';
      wrap.dataset.rendering = '';
      wrap.style.minHeight = Math.ceil(h+30) + 'px';
    };
    const trimCanvasMemory = current => {
      const limit = mobile ? 5 : 9;
      if (rendered.size <= limit) return;
      const center = host.scrollTop + host.clientHeight/2;
      for (const wrap of [...rendered].filter(w => w!==current).sort((a,b)=>Math.abs(b.offsetTop-center)-Math.abs(a.offsetTop-center))) {
        if (rendered.size <= limit) break;
        if (Math.abs(wrap.offsetTop-center) < host.clientHeight*1.5 || wrap._task) continue;
        const old=wrap.querySelector('canvas');
        if (!old) continue;
        const fresh=placeholderCanvas(parseFloat(old.style.width)||baseWidth,parseFloat(old.style.height)||baseHeight);
        old.replaceWith(fresh);old.width=0;old.height=0;
        wrap.dataset.rendered='';rendered.delete(wrap);
      }
    };
    const renderPage = async wrap => {
      if (!wrap?.isConnected || block._pdfDisposed) return;
      const rev=generation;
      if (wrap.dataset.rendered===String(rev) || wrap.dataset.rendering===String(rev)) return;
      wrap.dataset.rendering=String(rev);
      let task=null;
      try {
        const page=await block._pdfDocument.getPage(Number(wrap.dataset.pageNo));
        if (block._pdfDisposed || rev!==generation || !wrap.isConnected) return;
        const viewport=page.getViewport({scale:fitScale*zoom});
        const budget=mobile?12000000:18000000;
        const ratio=Math.max(1,Math.min(window.devicePixelRatio||1,3,Math.sqrt(budget/Math.max(1,viewport.width*viewport.height))));
        const renderViewport=page.getViewport({scale:fitScale*zoom*ratio});
        const canvas=wrap.querySelector('canvas');
        if (!canvas || rev!==generation) return;
        canvas.width=Math.max(1,Math.floor(renderViewport.width));
        canvas.height=Math.max(1,Math.floor(renderViewport.height));
        canvas.style.width=Math.ceil(viewport.width)+'px';
        canvas.style.height=Math.ceil(viewport.height)+'px';
        task=page.render({canvasContext:canvas.getContext('2d',{alpha:false}),viewport:renderViewport});
        wrap._task=task;
        await task.promise;
        if (rev!==generation || block._pdfDisposed) return;
        wrap.dataset.rendered=String(rev);wrap.style.minHeight='';
        rendered.delete(wrap);rendered.add(wrap);trimCanvasMemory(wrap);
      } catch (error) {
        if (error?.name!=='RenderingCancelledException') console.warn('PDF rendering',error);
      } finally {
        if (wrap._task===task) wrap._task=null;
        if (wrap.dataset.rendering===String(rev)) wrap.dataset.rendering='';
      }
    };
    const renderNearby = () => {
      if (!stack) return;
      const hostRect=host.getBoundingClientRect();
      stack.querySelectorAll('.pdf-page-wrap').forEach(wrap=>{
        const rect=wrap.getBoundingClientRect();
        if (rect.bottom>hostRect.top-500 && rect.top<hostRect.bottom+500) renderPage(wrap).catch(()=>{});
      });
    };
    const setZoom = requested => {
      if (!stack || block._pdfDisposed) return;
      const next=levels.reduce((best,x)=>Math.abs(x-requested)<Math.abs(best-requested)?x:best,levels[0]);
      if (next===zoom) return;
      const centerY=(host.scrollTop+host.clientHeight/2)/Math.max(1,host.scrollHeight);
      const centerX=(host.scrollLeft+host.clientWidth/2)/Math.max(1,host.scrollWidth);
      zoom=next;generation++;rendered.clear();
      const w=Math.ceil(baseWidth*fitScale*zoom),h=Math.ceil(baseHeight*fitScale*zoom);
      stack.style.width=Math.max(available,w)+'px';
      stack.querySelectorAll('.pdf-page-wrap').forEach(wrap=>clearPage(wrap,w,h));
      controls();
      host.scrollLeft=Math.max(0,centerX*host.scrollWidth-host.clientWidth/2);
      host.scrollTop=Math.max(0,centerY*host.scrollHeight-host.clientHeight/2);
      renderNearby();
    };
    try {
      let data=state.pdfCache.get(contentId);
      if (data) {state.pdfCache.delete(contentId);state.pdfCache.set(contentId,data);}
      else {
        data=await api('getPdfContent',{contentId},state.token,{retry:false,timeout:30000});
        state.pdfCache.set(contentId,data);
        while(state.pdfCache.size>3)state.pdfCache.delete(state.pdfCache.keys().next().value);
      }
      if (block._pdfDisposed || !block.isConnected) return;
      const pdfjs=await loadPdfJs();
      if (block._pdfDisposed || !block.isConnected) return;
      const pdf=await pdfjs.getDocument({data:base64Bytes(data.base64)}).promise;
      if (block._pdfDisposed || !block.isConnected) {try{await pdf.destroy();}catch{}return;}
      block._pdfDocument=pdf;
      const firstPage=await pdf.getPage(1);
      if (block._pdfDisposed || !block.isConnected) return;
      const first=firstPage.getViewport({scale:1});
      baseWidth=first.width;baseHeight=first.height;
      available=Math.max(220,host.clientWidth-(mobile?12:28));
      fitScale=Math.min(2,available/baseWidth);
      host.innerHTML='<div class="pdf-canvas-stack"></div>';
      stack=host.firstElementChild;
      stack.style.width=Math.max(available,Math.ceil(baseWidth*fitScale*zoom))+'px';
      observer=new IntersectionObserver(entries=>entries.forEach(entry=>{
        if (entry.isIntersecting)renderPage(entry.target).catch(()=>{});
      }),{root:host,rootMargin:mobile?'500px 0px':'800px 0px',threshold:0.01});
      block._pdfPageObserver=observer;state.pdfPageObservers.add(observer);
      for(let pageNo=1;pageNo<=pdf.numPages;pageNo++){
        const wrap=document.createElement('div');wrap.className='pdf-page-wrap';wrap.dataset.pageNo=String(pageNo);
        const w=Math.ceil(baseWidth*fitScale*zoom),h=Math.ceil(baseHeight*fitScale*zoom);
        wrap.style.minHeight=Math.ceil(h+30)+'px';
        const pageLabel=document.createElement('div');pageLabel.className='pdf-page-label';pageLabel.textContent='第 '+pageNo+' / '+pdf.numPages+' 頁';
        wrap.append(pageLabel,placeholderCanvas(w,h));stack.appendChild(wrap);observer.observe(wrap);
      }
      if(plus)plus.onclick=()=>setZoom(levels[Math.min(levels.length-1,levels.indexOf(zoom)+1)]);
      if(minus)minus.onclick=()=>setZoom(levels[Math.max(0,levels.indexOf(zoom)-1)]);
      if(fit)fit.onclick=()=>setZoom(1);
      controls();
      let pinch=null;
      const distance=touches=>Math.hypot(touches[0].clientX-touches[1].clientX,touches[0].clientY-touches[1].clientY);
      host.addEventListener('touchstart',e=>{if(e.touches.length===2)pinch={initial:distance(e.touches),last:distance(e.touches),zoom};},{passive:true});
      host.addEventListener('touchmove',e=>{if(pinch&&e.touches.length===2){pinch.last=distance(e.touches);if(e.cancelable)e.preventDefault();}},{passive:false});
      host.addEventListener('touchend',e=>{if(pinch&&e.touches.length<2){setZoom(pinch.zoom*(pinch.initial?pinch.last/pinch.initial:1));pinch=null;}},{passive:true});
      host.addEventListener('touchcancel',()=>{pinch=null;},{passive:true});
      renderNearby();
    } catch(error) {
      if (block._pdfDisposed || !block.isConnected) return;
      block.dataset.loaded='0';
      host.innerHTML='<div class="content-placeholder pdf-error"><span>PDF 載入失敗：'+escapeHtml(error.message||'請確認檔案權限')+'</span><button type="button" class="mini-button" data-retry-pdf>重新載入</button></div>';
      const retry=host.querySelector('[data-retry-pdf]');if(retry)retry.onclick=()=>mountPdf(block);
    }
  }

  function startTracker() {
    stopTracker();
    if (state.previewMode) return;
    const { lesson } = activeLesson();
    if (!lesson) return;
    state.tracker = {
      contentProgress: JSON.parse(JSON.stringify(lesson.contentProgress || {})),
      playingVideos: new Set(), visibleVideos: new Set(), visiblePdfs: new Set(),
      videoRuntime: new Map(), dirty: false, lastSync: Date.now(), timer: null
    };
    state.tracker.timer = setInterval(tickTracker, 1000);
  }

  function stopTracker() {
    document.querySelectorAll('.pdf-content[data-media-block]').forEach(disposePdfBlock);
    if (state.tracker?.timer) clearInterval(state.tracker.timer);
    state.tracker = null;
    state.youtubePlayers.forEach(player => { try { player.destroy(); } catch {} });
    state.youtubePlayers.clear();
    if (state.mediaObserver) state.mediaObserver.disconnect();
    state.mediaObserver = null;
    state.pdfPageObservers.forEach(observer => { try { observer.disconnect(); } catch {} });
    state.pdfPageObservers.clear();
  }

  function normalizeVideoRanges(ranges, duration = 0) {
    if (!Array.isArray(ranges)) return [];
    const max = Math.max(0, n(duration));
    const cleaned = ranges.map(pair => {
      if (!Array.isArray(pair) || pair.length < 2) return null;
      let start = Math.max(0, n(pair[0])), end = Math.max(0, n(pair[1]));
      if (max > 0) { start = Math.min(start, max); end = Math.min(end, max); }
      if (end <= start) return null;
      return [Math.round(start * 10) / 10, Math.round(end * 10) / 10];
    }).filter(Boolean).sort((a, b) => a[0] - b[0]);
    const merged = [];
    cleaned.forEach(range => {
      const last = merged[merged.length - 1];
      if (last && range[0] <= last[1] + VIDEO_RANGE_MERGE_GAP_SECONDS) last[1] = Math.max(last[1], range[1]);
      else merged.push(range.slice());
    });
    return merged;
  }

  function watchedSecondsFromRanges(ranges) {
    return Math.round(normalizeVideoRanges(ranges).reduce((sum, range) => sum + Math.max(0, range[1] - range[0]), 0));
  }

  function ensureVideoCoverageProgress(progress) {
    if (!progress || typeof progress !== 'object') return progress || {};
    const duration = n(progress.duration);
    let ranges = normalizeVideoRanges(progress.watchedRanges, duration);
    if (!ranges.length && n(progress.seconds) > 0 && duration > 0 && n(progress.coverageVersion) < 2) {
      ranges = [[0, Math.min(duration, n(progress.seconds))]];
    }
    progress.watchedRanges = ranges;
    if (ranges.length) progress.seconds = Math.min(duration || Number.MAX_SAFE_INTEGER, watchedSecondsFromRanges(ranges));
    progress.position = Math.max(0, n(progress.position));
    progress.coverageVersion = 2;
    return progress;
  }

  function ensureContentProgress(id, type) {
    const tracker = state.tracker;
    if (!tracker) return {};
    tracker.contentProgress[id] = tracker.contentProgress[id] || { type, seconds: 0, duration: 0, confirmed: false };
    tracker.contentProgress[id].type = type;
    if (type === 'VIDEO') ensureVideoCoverageProgress(tracker.contentProgress[id]);
    return tracker.contentProgress[id];
  }

  function addWatchedVideoRange(progress, start, end) {
    if (!progress || end <= start) return false;
    const before = watchedSecondsFromRanges(progress.watchedRanges || []);
    progress.watchedRanges = normalizeVideoRanges([...(progress.watchedRanges || []), [start, end]], progress.duration);
    const after = watchedSecondsFromRanges(progress.watchedRanges);
    progress.seconds = Math.min(n(progress.duration) || Number.MAX_SAFE_INTEGER, after);
    progress.coverageVersion = 2;
    return after > before;
  }

  function updateVideoProgressUi(id, progress) {
    const seconds = n(progress?.seconds), duration = n(progress?.duration);
    const percent = duration > 0 ? Math.min(100, Math.floor(seconds * 100 / duration)) : 0;
    const timeEl = document.querySelector(`[data-video-time="${CSS.escape(id)}"]`);
    if (timeEl) timeEl.textContent = formatSeconds(seconds);
    const percentEl = document.querySelector(`[data-video-percent="${CSS.escape(id)}"]`);
    if (percentEl) percentEl.textContent = `${percent}%`;
    const resumeEl = document.querySelector(`[data-video-resume="${CSS.escape(id)}"]`);
    if (resumeEl) {
      resumeEl.hidden = n(progress?.position) <= 5;
      const strong = resumeEl.querySelector('strong');
      if (strong) strong.textContent = formatSeconds(progress?.position || 0);
    }
    updateLiveVideoCriteria();
  }

  function updateLiveVideoCriteria() {
    const { lesson } = activeLesson();
    const tracker = state.tracker;
    if (!lesson || !tracker || lesson.videoPassPercent == null) return;
    const videos = (lesson.contents || []).filter(item => clean(item.type).toUpperCase() === 'VIDEO' && item.enabled !== false);
    const percents = videos.map(item => {
      const p = ensureVideoCoverageProgress(tracker.contentProgress[item.id] || {});
      return n(p.duration) > 0 ? Math.min(100, Math.floor(n(p.seconds) * 100 / n(p.duration))) : 0;
    });
    const percent = percents.length ? Math.min(...percents) : 0;
    const passed = percents.length > 0 && percents.every(value => value >= n(lesson.videoPassPercent));
    lesson.criteria = { ...(lesson.criteria || {}), videoPercent: percent, videoPassed: passed, allPassed: passed };
    const item = document.querySelector('[data-video-criteria]');
    if (item) {
      item.classList.toggle('is-pass', passed);
      const stateEl = item.querySelector('[data-video-criteria-state]');
      const percentEl = item.querySelector('[data-video-criteria-percent]');
      if (stateEl) stateEl.textContent = passed ? '✓' : '○';
      if (percentEl) percentEl.textContent = `${percent}%`;
    }
  }

  function captureVideoProgress(id, player, options = {}) {
    const tracker = state.tracker;
    if (!tracker || !player) return;
    const progress = ensureContentProgress(id, 'VIDEO');
    const now = Date.now();
    const current = Math.max(0, n(player.getCurrentTime?.()));
    const duration = Math.max(n(progress.duration), n(player.getDuration?.()));
    if (duration > 0) progress.duration = duration;
    ensureVideoCoverageProgress(progress);
    const runtime = tracker.videoRuntime.get(id);
    const visible = document.visibilityState === 'visible' && tracker.visibleVideos.has(id);
    if (runtime?.playing && visible && options.credit !== false) {
      const wallDelta = Math.max(0.05, (now - runtime.at) / 1000);
      const mediaDelta = current - runtime.position;
      const rate = Math.max(0.25, n(player.getPlaybackRate?.()) || 1);
      const expected = wallDelta * rate;
      const tolerance = Math.max(1.25, expected * 0.55);
      if (mediaDelta > 0.05 && Math.abs(mediaDelta - expected) <= tolerance) {
        if (addWatchedVideoRange(progress, runtime.position, current)) tracker.dirty = true;
      }
    }
    progress.position = duration > 0 ? Math.min(current, duration) : current;
    progress.positionUpdatedAt = now;
    tracker.videoRuntime.set(id, { position: current, at: now, playing: options.playing ?? runtime?.playing ?? false });
    tracker.dirty = true;
    updateVideoProgressUi(id, progress);
  }

  function tickTracker() {
    const tracker = state.tracker;
    if (!tracker) return;
    if (tracker.playingVideos.size || tracker.visiblePdfs.size) recordActivity();
    tracker.playingVideos.forEach(id => {
      const player = state.youtubePlayers.get(id);
      if (player) captureVideoProgress(id, player, { playing: true });
    });
    tracker.visiblePdfs.forEach(id => {
      const progress = ensureContentProgress(id, 'PDF');
      progress.seconds = n(progress.seconds) + 1;
      tracker.dirty = true;
      const el = document.querySelector(`[data-pdf-time="${CSS.escape(id)}"]`);
      if (el) el.textContent = formatSeconds(progress.seconds);
      const listTime = document.querySelector(`[data-pdf-library-time="${CSS.escape(id)}"]`);
      if (listTime) listTime.textContent = '已讀 ' + formatSeconds(progress.seconds);
    });
    const now = Date.now();
    if (tracker.dirty && tracker.playingVideos.size && now - tracker.lastSync >= VIDEO_SYNC_INTERVAL_MS) flushProgress(false);
    else if (tracker.dirty && now - tracker.lastSync >= SYNC_INTERVAL_MS) flushProgress(false);
  }

  function snapshotContentProgress(contentProgress) {
    try { return JSON.parse(JSON.stringify(contentProgress || {})); }
    catch { return {}; }
  }

  function queueProgressSave(lessonId, contentProgress) {
    const id = clean(lessonId);
    if (!id) return;
    state.progressPending.set(id, { lessonId: id, contentProgress: snapshotContentProgress(contentProgress) });
  }

  async function drainProgressSave(lessonId, wait = false) {
    const id = clean(lessonId);
    if (!id || !state.token) return;
    const inflight = state.progressSaveInflight.get(id);
    if (inflight) {
      if (wait) {
        try { await inflight; } catch {}
        if (state.progressPending.has(id)) return drainProgressSave(id, true);
      }
      return inflight;
    }
    const payload = state.progressPending.get(id);
    if (!payload) return;
    state.progressPending.delete(id);
    const token = state.token;
    let failed = false;
    const task = api('saveProgress', payload, token, { retry: false, timeout: 9000 })
      .catch(error => {
        failed = true;
        if (token === state.token && !isSessionExpiredError(error) && !state.progressPending.has(id)) {
          state.progressPending.set(id, payload);
        }
        throw error;
      })
      .finally(() => {
        if (state.progressSaveInflight.get(id) === task) state.progressSaveInflight.delete(id);
        // Only immediately drain a newer snapshot that arrived while a successful write
        // was in flight. On network/backend failure keep it pending and wait for the next
        // sync/online/focus event instead of creating a retry storm.
        if (!failed && token === state.token && state.progressPending.has(id)) {
          setTimeout(() => drainProgressSave(id, false).catch(() => {}), 0);
        }
      });
    state.progressSaveInflight.set(id, task);
    if (wait) return task;
    task.catch(() => {});
    return task;
  }

  function retryPendingProgress() {
    if (!state.token || navigator.onLine === false) return;
    [...state.progressPending.keys()].forEach(lessonId => drainProgressSave(lessonId, false).catch(() => {}));
  }

  function captureAllVideoProgress() {
    const tracker = state.tracker;
    if (!tracker) return;
    state.youtubePlayers.forEach((player, id) => {
      try { captureVideoProgress(id, player, { playing: tracker.playingVideos.has(id) }); } catch {}
    });
  }

  function flushProgressKeepalive() {
    if (!configured() || !state.token || state.previewMode) return;
    captureAllVideoProgress();
    const tracker = state.tracker;
    const { lesson } = activeLesson();
    if (tracker && lesson && tracker.dirty) {
      queueProgressSave(lesson.id, tracker.contentProgress);
      tracker.dirty = false;
    }
    state.progressPending.forEach(payload => {
      try {
        fetch(window.LEARNING_CONFIG.API_URL, {
          method: 'POST',
          headers: { 'Content-Type': 'text/plain;charset=UTF-8' },
          body: JSON.stringify({ action: 'saveProgress', payload, sessionToken: state.token }),
          mode: 'cors',
          credentials: 'omit',
          cache: 'no-store',
          redirect: 'follow',
          referrerPolicy: 'no-referrer',
          keepalive: true
        }).catch(() => {});
      } catch {}
    });
  }

  async function flushProgress(wait = false) {
    const tracker = state.tracker;
    const { lesson } = activeLesson();
    if (!tracker || !lesson || state.previewMode) return;
    if (tracker.dirty) {
      queueProgressSave(lesson.id, tracker.contentProgress);
      tracker.dirty = false;
      tracker.lastSync = Date.now();
    }
    if (!state.progressPending.has(lesson.id) && !state.progressSaveInflight.has(lesson.id)) return;
    try {
      await drainProgressSave(lesson.id, wait);
    } catch (error) {
      if (state.tracker === tracker) tracker.dirty = true;
      if (wait) throw error;
    }
  }

  function loadYoutubeApi() {
    if (window.YT?.Player) return Promise.resolve(window.YT);
    if (state.youtubeApiPromise) return state.youtubeApiPromise;
    state.youtubeApiPromise = new Promise((resolve, reject) => {
      const previous = window.onYouTubeIframeAPIReady;
      window.onYouTubeIframeAPIReady = () => { previous?.(); resolve(window.YT); };
      const script = document.createElement('script');
      script.src = 'https://www.youtube.com/iframe_api';
      script.onerror = reject;
      document.head.appendChild(script);
    });
    return state.youtubeApiPromise;
  }

  async function mountYoutube(block) {
    if (block.dataset.loaded === '1') return;
    block.dataset.loaded = '1';
    const id = block.dataset.contentId;
    const videoId = block.dataset.youtubeId;
    const host = block.querySelector('.video-player__target');
    try {
      await loadYoutubeApi();
      const player = new YT.Player(host, {
        width: '100%',
        height: '100%',
        videoId,
        playerVars: { rel: 0, modestbranding: 1, playsinline: 1 },
        events: {
          onReady: event => {
            const p = ensureContentProgress(id, 'VIDEO');
            p.duration = Math.max(n(p.duration), n(event.target.getDuration()));
            ensureVideoCoverageProgress(p);
            if (n(p.position) > 5 && n(p.position) < n(p.duration) - 3) {
              try { event.target.seekTo(n(p.position), true); } catch {}
            }
            if (state.tracker) {
              state.tracker.videoRuntime.set(id, { position: n(p.position), at: Date.now(), playing: false });
              state.tracker.dirty = true;
            }
            updateVideoProgressUi(id, p);
          },
          onStateChange: event => {
            const tracker = state.tracker;
            if (!tracker) return;
            if (event.data === YT.PlayerState.PLAYING) {
              state.youtubePlayers.forEach((other, otherId) => {
                if (otherId !== id) { try { if (other.getPlayerState?.() === YT.PlayerState.PLAYING) other.pauseVideo(); } catch {} }
              });
              tracker.playingVideos.add(id);
              tracker.videoRuntime.set(id, { position: Math.max(0, n(event.target.getCurrentTime?.())), at: Date.now(), playing: true });
              recordActivity();
            } else {
              captureVideoProgress(id, event.target, { playing: false });
              tracker.playingVideos.delete(id);
              if (event.data === YT.PlayerState.PAUSED || event.data === YT.PlayerState.ENDED) flushProgress(false).catch(() => {});
            }
          }
        }
      });
      state.youtubePlayers.set(id, player);
    } catch {
      host.innerHTML = '<div class="content-placeholder">YouTube 播放器載入失敗，請重新整理後再試。</div>';
    }
  }

  function bindLessonMedia() {
    if (state.mediaObserver) state.mediaObserver.disconnect();
    state.mediaObserver = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        const block = entry.target;
        const id = block.dataset.contentId;
        const type = block.dataset.mediaType;
        if (type === 'VIDEO' && entry.isIntersecting) mountYoutube(block);
        if (type === 'VIDEO' && state.tracker) {
          if (entry.isIntersecting && entry.intersectionRatio >= 0.25) state.tracker.visibleVideos.add(id);
          else state.tracker.visibleVideos.delete(id);
        }
        if (type === 'PDF' && entry.isIntersecting) mountPdf(block);
        if (type === 'PDF' && state.tracker) {
          if (entry.isIntersecting && entry.intersectionRatio >= 0.25) state.tracker.visiblePdfs.add(id);
          else state.tracker.visiblePdfs.delete(id);
        }
      });
    }, { rootMargin: '500px 0px', threshold: [0, 0.25, 0.6] });
    document.querySelectorAll('[data-media-block]').forEach(block => state.mediaObserver.observe(block));
  }

  async function completeActiveLesson() {
    if (state.previewMode) return;
    const { lesson } = activeLesson();
    if (!lesson) return;
    const lessonId = lesson.id;
    const button = $('completeLessonButton');
    setButtonBusy(button, true, '完成中…');
    try {
      // Never auto-retry this mutation. If the response is lost after the backend wrote,
      // reconcile from studentHome instead of asking the learner to submit the write twice.
      const result = await api('completeLesson', { lessonId, contentProgress: state.tracker?.contentProgress || lesson.contentProgress || {} }, state.token, { retry: false, timeout: MUTATION_TIMEOUT_MS });
      if (Array.isArray(result)) state.packages = result;
      else if (Array.isArray(result?.packages)) state.packages = result.packages;
      else {
        const found = findStudentLesson(state.activePackageId, lessonId);
        if (found.lesson) {
          found.lesson.status = 'complete';
          found.lesson.completedAt = result?.completedAt || found.lesson.completedAt || new Date().toISOString();
        }
      }
      stopTracker();
      showToast(lesson.title === '__PACKAGE_DIRECT__' ? '課程已完成' : '子課程已完成');
      renderLessonPage(false);
      renderStudent();
      saveViewState({ view: 'lesson', scrollY: window.scrollY || 0 });
      ensureStudentPackages(true, { background: true }).catch(() => {});
    } catch (error) {
      if (isTransientReadError(error)) {
        showToast('正在確認完成結果…');
        try {
          await ensureStudentPackages(true, { background: true });
          const refreshed = state.packages.flatMap(pkg => pkg.lessons || []).find(item => clean(item.id) === clean(lessonId));
          if (refreshed?.status === 'complete') {
            stopTracker();
            renderStudent();
            showToast(lesson.title === '__PACKAGE_DIRECT__' ? '課程已完成' : '子課程已完成');
            return;
          }
        } catch {}
      }
      showToast(error.message || '尚未符合完成條件');
    } finally {
      setButtonBusy(button, false);
    }
  }

  async function closeLesson(save = true) {
    if (save && !state.previewMode) captureAllVideoProgress();
    if (save && !state.previewMode && state.tracker?.dirty) {
      // 返回課程不等待網路；進度在背景補寫，操作畫面立即切回。
      flushProgress(true).catch(error => showToast(error.message || '進度稍後再同步'));
    }
    const wasPreview = state.previewMode;
    stopTracker();
    state.activePackageId = '';
    state.activeLessonId = '';
    state.previewMode = false;
    state.activeSubmission = null;
    $('lessonPage').hidden = true;
    if (wasPreview) {
      $('adminDashboard').hidden = false;
      setAdminTab('manage', false);
      renderAdminManage();
    } else {
      $('studentDashboard').hidden = false;
      renderStudent();
      setStudentTab(state.studentTab || 'courses', false);
    }
    saveViewState({ view: wasPreview ? 'admin' : 'student', activePackageId: '', activeLessonId: '', scrollY: 0 });
  }

  function catalogPackages() { return state.adminCatalog?.packages || []; }
  function catalogLearners() { return state.adminCatalog?.learners || []; }
  function catalogAssignments() { return state.adminCatalog?.assignments || []; }
  function findCatalogPackage(id) { return catalogPackages().find(p => p.id === id); }
  function findCatalogLesson(id) { for (const pkg of catalogPackages()) { const lesson = (pkg.lessons || []).find(l => l.id === id); if (lesson) return lesson; } return null; }
  function findCatalogContent(id) { for (const pkg of catalogPackages()) for (const lesson of pkg.lessons || []) { const content = (lesson.contents || []).find(c => c.id === id); if (content) return content; } return null; }
  function directLesson(pkg) { return (pkg?.lessons || []).find(l => l.title === '__PACKAGE_DIRECT__') || null; }
  function normalLessons(pkg) { return (pkg?.lessons || []).filter(l => l.title !== '__PACKAGE_DIRECT__'); }

  function renderAdmin() {
    if (state.overviewDirty && !(state.adminOverview || []).length && ['people','courses'].includes(state.adminTab)) {
      $('adminSummary').innerHTML = summarySkeleton(4);
      const panel = state.adminTab === 'courses' ? $('adminCoursesPanel') : $('adminPeoplePanel');
      if (panel) panel.innerHTML = state.adminOverviewError
        ? `<div class="load-state"><strong>${escapeHtml(state.adminOverviewError)}</strong><button class="secondary-button primary-button--fit" type="button" data-retry-admin-overview>重新載入</button></div>`
        : listSkeleton(6);
      const retry = document.querySelector('[data-retry-admin-overview]');
      if (retry) retry.onclick = () => ensureAdminOverview(false).catch(error => showToast(error.message || '無法更新學習紀錄'));
      return;
    }
    const people = state.adminOverview || [];
    const assigned = people.reduce((sum, person) => sum + (person.packages || []).length, 0);
    const done = people.reduce((sum, person) => sum + (person.packages || []).filter(pkg => packageSummary(pkg).status === 'complete').length, 0);
    const incomplete = Math.max(0, assigned - done);
    const peopleLabel = isAreaManagerUser() ? '轄區人員' : '帳號';
    $('adminSummary').innerHTML = `
      <article class="summary-card"><span>${peopleLabel}</span><strong>${people.length}</strong></article>
      <article class="summary-card"><span>課程指派</span><strong>${assigned}</strong></article>
      <article class="summary-card"><span>未完成</span><strong>${incomplete}</strong></article>
      <article class="summary-card"><span>已完成</span><strong>${done}</strong></article>`;
    if (state.adminTab === 'courses') renderAdminCourses();
    else if (state.adminTab === 'manage') {
      if (state.adminCatalogLoaded) renderAdminManage();
    } else if (state.adminTab === 'people') renderAdminPeople();
  }

  async function ensureAdminOverview(background = false) {
    if (!state.overviewDirty) return state.adminOverview;
    if (state.adminOverviewLoading) return state.adminOverviewLoading;
    state.adminOverviewError = '';
    renderAdmin();
    const task = (async () => {
      try {
        const action = state.features.splitReadV1 ? 'adminTracking' : 'adminOverview';
        const data = await api(action, {}, state.token, { retry: false, timeout: background ? BACKGROUND_READ_TIMEOUT_MS : FIRST_SCREEN_TIMEOUT_MS });
        state.adminOverview = Array.isArray(data.overview) ? data.overview : [];
        state.overviewDirty = false;
        state.adminOverviewError = '';
        if (state.adminOverviewRetryTimer) { clearTimeout(state.adminOverviewRetryTimer); state.adminOverviewRetryTimer = null; }
        renderAdmin();
        return state.adminOverview;
      } catch (error) {
        if (isTransientReadError(error) && state.token) {
          state.adminOverviewError = '學習狀況載入較慢';
          renderAdmin();
          if (!background && !state.adminOverviewRetryTimer) {
            const token = state.token;
            state.adminOverviewRetryTimer = setTimeout(() => {
              state.adminOverviewRetryTimer = null;
              if (state.token !== token || !state.overviewDirty) return;
              ensureAdminOverview(true).catch(() => {});
            }, 700);
          }
          return state.adminOverview;
        }
        throw error;
      } finally {
        state.adminOverviewLoading = null;
      }
    })();
    state.adminOverviewLoading = task;
    return task;
  }

  function scheduleAdminPeopleRender() {
    if (state.adminPeopleRenderFrame) cancelAnimationFrame(state.adminPeopleRenderFrame);
    state.adminPeopleRenderFrame = requestAnimationFrame(() => {
      state.adminPeopleRenderFrame = 0;
      if (state.adminTab === 'people') renderAdminPeople();
    });
  }

  function scheduleAdminCourseRender() {
    if (state.adminCourseRenderFrame) cancelAnimationFrame(state.adminCourseRenderFrame);
    state.adminCourseRenderFrame = requestAnimationFrame(() => {
      state.adminCourseRenderFrame = 0;
      if (state.adminTab === 'courses') renderAdminCourseResultList();
    });
  }

  function matchesAdminSearch(value) {
    const q = normalize($('adminSearch')?.value);
    return !q || normalize(value).includes(q);
  }

  function adminPersonPackagesForFilter(person) {
    let packages = person?.packages || [];
    if (state.adminPeopleCourseId) packages = packages.filter(pkg => clean(pkg.id) === clean(state.adminPeopleCourseId));
    if (state.adminPeopleStatus === 'incomplete') packages = packages.filter(pkg => packageSummary(pkg).status !== 'complete');
    else if (state.adminPeopleStatus) packages = packages.filter(pkg => packageSummary(pkg).status === state.adminPeopleStatus);
    return packages;
  }

  function adminPersonMatchesStatus(person) {
    if (!state.adminPeopleCourseId && !state.adminPeopleStatus) return true;
    return adminPersonPackagesForFilter(person).length > 0;
  }

  function renderAdminPeople() {
    const allPeople = state.adminOverview || [];
    const areas = [...new Set(allPeople.map(person => clean(person.area)).filter(Boolean))].sort((a,b) => a.localeCompare(b, 'zh-Hant'));
    if (state.adminPeopleArea && !areas.includes(state.adminPeopleArea)) state.adminPeopleArea = '';
    const courses = uniquePackagesForAdmin().sort((a,b) => clean(a.title).localeCompare(clean(b.title), 'zh-Hant'));
    if (state.adminPeopleCourseId && !courses.some(course => clean(course.id) === clean(state.adminPeopleCourseId))) state.adminPeopleCourseId = '';

    const scopePeople = allPeople.filter(person => !state.adminPeopleArea || clean(person.area) === state.adminPeopleArea);
    const scopePackagesFor = person => {
      const packages = person?.packages || [];
      return state.adminPeopleCourseId ? packages.filter(pkg => clean(pkg.id) === clean(state.adminPeopleCourseId)) : packages;
    };
    const scopeAssigned = scopePeople.reduce((sum, person) => sum + scopePackagesFor(person).length, 0);
    const scopeComplete = scopePeople.reduce((sum, person) => sum + scopePackagesFor(person).filter(pkg => packageSummary(pkg).status === 'complete').length, 0);
    const scopeIncomplete = Math.max(0, scopeAssigned - scopeComplete);
    const scopeRate = scopeAssigned ? Math.round(scopeComplete * 100 / scopeAssigned) : 0;

    const people = allPeople.filter(person => {
      if (state.adminPeopleArea && clean(person.area) !== state.adminPeopleArea) return false;
      if (!adminPersonMatchesStatus(person)) return false;
      const visiblePackages = adminPersonPackagesForFilter(person);
      return matchesAdminSearch(`${person.employeeId} ${person.name} ${person.area} ${person.store} ${visiblePackages.map(x => x.title).join(' ')}`);
    });
    const incompletePeople = people.filter(person => adminPersonPackagesForFilter(person).some(pkg => packageSummary(pkg).status !== 'complete')).length;

    const areaOptions = areas.map(area => `<option value="${escapeHtml(area)}" ${area === state.adminPeopleArea ? 'selected' : ''}>${escapeHtml(area)}</option>`).join('');
    const courseOptions = courses.map(course => `<option value="${escapeHtml(course.id)}" ${course.id === state.adminPeopleCourseId ? 'selected' : ''}>${escapeHtml(course.title)}</option>`).join('');
    const filters = `
      <section class="admin-course-filter-card">
        <div class="admin-people-filter-grid">
          <label class="field-group"><span>轄區</span><select id="adminPeopleArea"><option value="">全部轄區</option>${areaOptions}</select></label>
          <label class="field-group"><span>課程</span><select id="adminPeopleCourse"><option value="">全部課程</option>${courseOptions}</select></label>
          <label class="field-group"><span>課程狀況</span><select id="adminPeopleStatus">
            <option value="" ${!state.adminPeopleStatus ? 'selected' : ''}>全部狀況</option>
            <option value="incomplete" ${state.adminPeopleStatus === 'incomplete' ? 'selected' : ''}>未完成（未開始＋進行中）</option>
            <option value="not_started" ${state.adminPeopleStatus === 'not_started' ? 'selected' : ''}>未開始</option>
            <option value="in_progress" ${state.adminPeopleStatus === 'in_progress' ? 'selected' : ''}>進行中</option>
            <option value="complete" ${state.adminPeopleStatus === 'complete' ? 'selected' : ''}>已完成</option>
          </select></label>
        </div>
        <div class="admin-course-summary-row admin-people-summary-row">
          <button type="button" class="admin-course-stat" tabindex="-1"><span>範圍人數</span><strong>${scopePeople.length}</strong></button>
          <button type="button" class="admin-course-stat" tabindex="-1"><span>課程指派</span><strong>${scopeAssigned}</strong></button>
          <button type="button" class="admin-course-stat" tabindex="-1"><span>未完成</span><strong>${scopeIncomplete}</strong></button>
          <button type="button" class="admin-course-stat" tabindex="-1"><span>完成率</span><strong>${scopeRate}%</strong></button>
        </div>
        <p class="package-meta">目前顯示 ${people.length} 人｜其中 ${incompletePeople} 人仍有未完成課程</p>
      </section>`;

    const rows = people.length ? people.map(person => `
      <article class="accordion-card" data-admin-person-card="${escapeHtml(person.employeeId)}">
        <button class="accordion-toggle" type="button" data-admin-person-toggle="${escapeHtml(person.employeeId)}">
          <span class="accordion-title"><strong>${escapeHtml(person.name)}｜${escapeHtml(person.employeeId)}</strong><span>${escapeHtml(person.area)}｜${escapeHtml(person.store)}</span></span>
          <span class="accordion-arrow">›</span>
        </button>
        <div class="accordion-content" data-admin-person-content="${escapeHtml(person.employeeId)}" data-loaded="0" hidden></div>
      </article>`).join('') : '<div class="empty-state"><h3>查無資料</h3><p>請調整轄區、課程、狀況或搜尋條件。</p></div>';

    $('adminPeoplePanel').innerHTML = filters + rows;
    if ($('adminPeopleArea')) $('adminPeopleArea').onchange = () => { state.adminPeopleArea = $('adminPeopleArea').value; renderAdminPeople(); };
    if ($('adminPeopleCourse')) $('adminPeopleCourse').onchange = () => { state.adminPeopleCourseId = $('adminPeopleCourse').value; renderAdminPeople(); };
    if ($('adminPeopleStatus')) $('adminPeopleStatus').onchange = () => { state.adminPeopleStatus = $('adminPeopleStatus').value; renderAdminPeople(); };
    bindAdminPeopleRows($('adminPeoplePanel'));
  }

  function bindAdminPersonContent(content) {
    content?.querySelectorAll('[data-force-complete]').forEach(button => button.onclick = () => forceCompletePackage(button));
    content?.querySelectorAll('[data-clear-force-complete]').forEach(button => button.onclick = () => clearForceCompletePackage(button));
    content?.querySelectorAll('[data-admin-tracking-detail]').forEach(button => button.onclick = () => toggleAdminTrackingDetail(button));
  }

  function bindAdminPeopleRows(root) {
    root?.querySelectorAll('[data-admin-person-toggle]').forEach(button => {
      button.onclick = () => {
        const employeeId = clean(button.dataset.adminPersonToggle);
        const card = button.closest('[data-admin-person-card]');
        const content = card?.querySelector(':scope > [data-admin-person-content]');
        if (!content) return;
        const opening = content.hidden;
        if (opening && content.dataset.loaded !== '1') {
          const person = (state.adminOverview || []).find(x => clean(x.employeeId) === employeeId);
          const visiblePackages = person ? adminPersonPackagesForFilter(person) : [];
          content.innerHTML = person
            ? (visiblePackages.map(pkg => renderAdminPersonPackage(person, pkg)).join('') || '<div class="manage-empty">目前沒有符合條件的課程</div>')
            : '<div class="manage-empty">找不到人員資料</div>';
          content.dataset.loaded = '1';
          bindAdminPersonContent(content);
        }
        content.hidden = !content.hidden;
        if (card) card.classList.toggle('is-expanded', !content.hidden);
        button.classList.toggle('is-open', !content.hidden);
      };
    });
  }

  async function ensureAdminTrackingDetail(employeeId, packageId) {
    const person = (state.adminOverview || []).find(x => clean(x.employeeId) === clean(employeeId));
    let pkg = (person?.packages || []).find(x => clean(x.id) === clean(packageId));
    if (!state.features.splitReadV1 || (!state.features.materialTrackingV2 && Array.isArray(pkg?.lessons))) return { person, pkg };
    const key = clean(employeeId) + '|' + clean(packageId);
    const inflight = state.adminTrackingDetailInflight.get(key);
    if (inflight) return inflight;
    const task = (async () => {
      const data = await api('adminTrackingDetail', { employeeId, packageId }, state.token, { retry: false, timeout: 9000 });
      if (!data?.package) throw new Error('找不到課程細項');
      if (person) {
        const position = (person.packages || []).findIndex(x => clean(x.id) === clean(packageId));
        if (position >= 0) person.packages[position] = { ...person.packages[position], ...data.package };
        pkg = person.packages[position];
      } else pkg = data.package;
      return { person, pkg };
    })().finally(() => state.adminTrackingDetailInflight.delete(key));
    state.adminTrackingDetailInflight.set(key, task);
    return task;
  }

  function trackingSubmissionSummaryText(pkg) {
    const summary = pkg?.submissionSummary;
    if (!summary || !n(summary.total)) return '';
    const parts = [];
    if (n(summary.materialTotal)) {
      parts.push(`已上傳 ${n(summary.uploaded)}/${n(summary.total)}`, `已送審 ${n(summary.submitted)}/${n(summary.total)}`, `已通過 ${n(summary.passed)}/${n(summary.total)}`);
      if (n(summary.pending)) parts.push(`待審核 ${n(summary.pending)}`);
      if (n(summary.rejected)) parts.push(`退件 ${n(summary.rejected)}`);
      if (n(summary.draft)) parts.push(`未送審 ${n(summary.draft)}`);
      return '作業 ' + parts.join('｜');
    }
    if (n(summary.rejected)) parts.push(`退件 ${n(summary.rejected)}`);
    if (n(summary.pending)) parts.push(`待審核 ${n(summary.pending)}`);
    if (n(summary.draft)) parts.push(`未送審 ${n(summary.draft)}`);
    if (n(summary.missing)) parts.push(`未上傳 ${n(summary.missing)}`);
    if (!parts.length && n(summary.passed)) parts.push(`已通過 ${n(summary.passed)}/${n(summary.total)}`);
    return parts.length ? `作業 ${parts.join('｜')}` : '';
  }

  function trackingSubmissionBadgeHtml(pkg) {
    const summary = pkg?.submissionSummary;
    if (!summary || !n(summary.total)) return '';
    let label = '', cls = 'tag--muted';
    if (n(summary.materialTotal)) {
      const total=n(summary.total),passed=n(summary.passed);
      cls = n(summary.rejected) ? 'tag--danger' : passed === total ? 'tag--success' : n(summary.pending) || n(summary.draft) ? 'tag--warning' : 'tag--muted';
      return `<span class="tag ${cls} tracking-submission-badge">作業通過 ${passed}/${total}</span>`;
    }
    if (n(summary.rejected)) { label = `作業退件 ${n(summary.rejected)}`; cls = 'tag--danger'; }
    else if (n(summary.pending)) { label = `待審核 ${n(summary.pending)}`; cls = 'tag--warning'; }
    else if (n(summary.draft)) { label = `未送審 ${n(summary.draft)}`; cls = 'tag--warning'; }
    else if (n(summary.missing)) { label = `未上傳 ${n(summary.missing)}`; cls = 'tag--muted'; }
    else if (n(summary.passed)) { label = `作業已通過`; cls = 'tag--success'; }
    return label ? `<span class="tag ${cls} tracking-submission-badge">${escapeHtml(label)}</span>` : '';
  }

  function lessonSubmissionBadgeHtml(lesson) {
    const mode = clean(lesson?.submissionMode) || '不需要';
    if (mode === '不需要') return '';
    const status = clean(lesson?.submissionStatus) || '未上傳';
    const optional = mode === '選填';
    const cls = submissionStatusClass(status);
    if (lesson.materialSummary) return `<span class="tag ${cls}">${optional ? '選填作業' : '作業'}：已通過 ${n(lesson.materialSummary.passed)}/${n(lesson.materialSummary.total)}</span>`;
    return `<span class="tag ${cls}">${optional ? '選填作業' : '作業'}：${escapeHtml(status)}</span>`;
  }

  function trackingMaterialCountHtml(summary) {
    if (!summary) return '';
    const total=n(summary.total);
    return '<div class="tracking-material-counts">' +
      [['已上傳',summary.uploaded],['已送審',summary.submitted],['已通過',summary.passed]].map(([label,value])=>'<span>'+label+' <strong>'+n(value)+' / '+total+'</strong></span>').join('') +
      '</div><div class="tracking-material-breakdown">未上傳 '+n(summary.missing)+'｜未送審 '+n(summary.draft)+'｜待審核 '+n(summary.pending)+'｜退件 '+n(summary.rejected)+'</div>';
  }
  function trackingAttachmentLinksHtml(files) {
    if (state.user?.roleKey !== 'admin' || !Array.isArray(files) || !files.length) return '';
    return '<div class="tracking-material-files">' + files.filter(file => /^https:\/\/drive\.google\.com\/file\/d\//.test(clean(file.url))).map(file=>
      '<a class="v1-file-link" href="'+escapeHtml(file.url)+'" target="_blank" rel="noopener noreferrer">'+escapeHtml(file.name)+' <small>'+formatBytes(file.size)+'</small></a>').join('') + '</div>';
  }
  function trackingLessonSubmissionDetailHtml(lesson) {
    const items=lesson.materialSubmissions;
    if(Array.isArray(items)){
      return '<section class="tracking-material-panel">' + trackingMaterialCountHtml(lesson.materialSummary) +
        items.map(item=>'<div class="tracking-material-row"><div class="tracking-material-title"><strong>'+escapeHtml(item.title)+'</strong><span class="tag '+submissionStatusClass(item.status)+'">'+escapeHtml(item.status)+'</span></div>'+
          '<div class="tracking-material-meta">'+n(item.fileCount)+' 個附件'+(item.submittedAt?'｜送出 '+escapeHtml(item.submittedAt):'')+(item.historyCount?'｜另有 '+n(item.historyCount)+' 筆歷史紀錄':'')+'</div>'+
          (item.rejectReason?'<p class="v1-reject-note">退件原因：'+escapeHtml(item.rejectReason)+'</p>':'')+trackingAttachmentLinksHtml(item.files)+'</div>').join('')+'</section>';
    }
    const detail=lesson.submissionDetail;
    return detail?'<section class="tracking-material-panel"><div class="tracking-material-meta">整課作業｜'+n(detail.fileCount)+' 個附件'+(detail.submittedAt?'｜送出 '+escapeHtml(detail.submittedAt):'')+'</div>'+trackingAttachmentLinksHtml(detail.files)+'</section>':'';
  }
  function adminPackageDetailHtml(pkg) {
    if (!pkg) return '<div class="manage-empty">找不到課程細項</div>';
    const summary = packageSummary(pkg);
    const forcedMeta = pkg.forcedComplete ? `<div class="force-complete-note">教育中心人工通過${pkg.forcedAt ? `｜${escapeHtml(pkg.forcedAt)}` : ''}${pkg.forcedBy ? `｜${escapeHtml(pkg.forcedBy)}` : ''}${pkg.forcedNote ? `<br>${escapeHtml(pkg.forcedNote)}` : ''}</div>` : '';
    const ruleMeta = pkg.completionRule === '任一必修子課程完成'
      ? '<div class="tracking-rule-note">完成規則：任一適用必修子課程完成即可</div>'
      : '';
    const lessons = (pkg.lessons || []).map(lesson => {
      const meta = [];
      if (n(lesson.videoSeconds)) meta.push(`影片 ${formatSeconds(lesson.videoSeconds)}`);
      if (n(lesson.pdfSeconds)) meta.push(`PDF ${formatSeconds(lesson.pdfSeconds)}`);
      if (lesson.completedAt) meta.push(`完成 ${formatDateTime(lesson.completedAt)}`);
      return `<div class="admin-lesson-row">
        <div class="admin-lesson-row__main">
          <strong>${escapeHtml(visibleLessonTitle(lesson))}</strong>
          <div class="tracking-tag-row">
            <span class="tag ${lesson.required ? 'tag--warning' : 'tag--muted'}">${lesson.required ? '必修' : '選修'}</span>
            ${statusTag(lesson.status)}
            ${lessonSubmissionBadgeHtml(lesson)}
          </div>
        </div>
        <span class="admin-lesson-meta">${meta.length ? escapeHtml(meta.join('｜')) : '尚無學習紀錄'}</span>
      </div>${trackingLessonSubmissionDetailHtml(lesson)}`;
    }).join('');
    return forcedMeta + ruleMeta + (lessons || `<div class="manage-empty">${summary.status === 'complete' ? '此課程已完成' : '此課程沒有子課程明細'}</div>`);
  }

  async function toggleAdminTrackingDetail(button) {
    const row = button.closest('.person-package');
    const body = row?.querySelector(':scope > .person-package__body');
    if (!body) return;
    if (!body.hidden) { body.hidden = true; button.classList.remove('is-open'); return; }
    if (body.dataset.loaded !== '1' || state.features.materialTrackingV2) {
      body.innerHTML = '<div class="manage-empty">正在載入細項…</div>';
      body.hidden = false;
      try {
        const { pkg } = await ensureAdminTrackingDetail(button.dataset.employeeId, button.dataset.packageId);
        body.innerHTML = adminPackageDetailHtml(pkg);
        body.dataset.loaded = '1';
      } catch (error) {
        body.innerHTML = `<div class="load-state tracking-detail-error"><strong>${escapeHtml(error.message || '細項載入失敗')}</strong><button class="secondary-button primary-button--fit" type="button" data-retry-tracking-detail>重新載入細項</button></div>`;
        const retry = body.querySelector('[data-retry-tracking-detail]');
        if (retry) retry.onclick = () => {
          body.dataset.loaded = '';
          body.hidden = true;
          button.classList.remove('is-open');
          toggleAdminTrackingDetail(button);
        };
      }
    } else body.hidden = false;
    button.classList.add('is-open');
  }

  function renderAdminPersonPackage(person, pkg) {
    const summary = packageSummary(pkg);
    const submissionText = trackingSubmissionSummaryText(pkg);
    const canManage = state.user?.roleKey === 'admin';
    const force = canManage && state.features.forceComplete && !pkg.forcedComplete && summary.status !== 'complete' ? `<button class="mini-button v1-force-button" type="button" data-force-complete data-employee-id="${escapeHtml(person.employeeId)}" data-package-id="${escapeHtml(pkg.id)}">強制通過</button>` : '';
    const clearForce = canManage && state.features.forceComplete && pkg.forcedComplete ? `<button class="mini-button" type="button" data-clear-force-complete data-employee-id="${escapeHtml(person.employeeId)}" data-package-id="${escapeHtml(pkg.id)}">取消強制通過</button>` : '';
    const alreadyDetailed = Array.isArray(pkg.lessons);
    const progressText = pkg.forcedComplete ? `人工通過｜原實際進度 ${summary.done}/${summary.total}` : `${summary.done}/${summary.total} 完成`;
    return `<div class="person-package"><div class="person-package__head"><button class="person-package__toggle" type="button" data-admin-tracking-detail data-employee-id="${escapeHtml(person.employeeId)}" data-package-id="${escapeHtml(pkg.id)}"><span><strong>${escapeHtml(pkg.title)}</strong><small>${escapeHtml(progressText)}${submissionText ? `｜${escapeHtml(submissionText)}` : ''}</small></span><span class="tracking-status-stack">${statusTag(summary.status)}${trackingSubmissionBadgeHtml(pkg)}</span></button><div class="person-package__quick-actions">${force}${clearForce}</div></div><div class="person-package__body" ${alreadyDetailed ? 'data-loaded="1"' : ''} hidden>${alreadyDetailed ? adminPackageDetailHtml(pkg) : ''}</div></div>`;
  }

  function uniquePackagesForAdmin() {
    const map = new Map();
    state.adminOverview.forEach(person => (person.packages || []).forEach(pkg => { if (!map.has(pkg.id)) map.set(pkg.id, { id: pkg.id, title: pkg.title }); }));
    return [...map.values()];
  }

  function adminCourseRows(packageId) {
    return (state.adminOverview || []).map(person => {
      const pkg = (person.packages || []).find(x => x.id === packageId);
      if (!pkg) return null;
      return { person, pkg, summary: packageSummary(pkg) };
    }).filter(Boolean);
  }

  function adminCourseStatusRank(status) {
    return status === 'not_started' ? 0 : status === 'in_progress' ? 1 : status === 'complete' ? 2 : 9;
  }

  async function renderAdminCoursePersonDetails(button) {
    const employeeId = clean(button.dataset.coursePerson);
    const packageId = clean(button.dataset.coursePackage);
    const row = button.closest('.person-package');
    const body = row?.querySelector(':scope > .person-package__body');
    if (!body) return;
    if (!body.hidden) {
      body.hidden = true;
      row?.classList.remove('is-expanded');
      button.classList.remove('is-open');
      return;
    }
    if (body.dataset.loaded !== '1' || state.features.materialTrackingV2) {
      body.innerHTML = '<div class="manage-empty">正在載入細項…</div>';
      body.hidden = false;
      try {
        const { pkg } = await ensureAdminTrackingDetail(employeeId, packageId);
        body.innerHTML = adminPackageDetailHtml(pkg);
        body.dataset.loaded = '1';
      } catch (error) {
        body.innerHTML = `<div class="load-state tracking-detail-error"><strong>${escapeHtml(error.message || '細項載入失敗')}</strong><button class="secondary-button primary-button--fit" type="button" data-retry-course-detail>重新載入細項</button></div>`;
        const retry = body.querySelector('[data-retry-course-detail]');
        if (retry) retry.onclick = () => {
          body.dataset.loaded = '';
          body.hidden = true;
          row?.classList.remove('is-expanded');
          button.classList.remove('is-open');
          renderAdminCoursePersonDetails(button);
        };
      }
    } else body.hidden = false;
    row?.classList.add('is-expanded');
    button.classList.add('is-open');
  }

  function bindAdminCourseViewEvents() {
    const course = $('adminCourseSelect'), area = $('adminCourseArea'), status = $('adminCourseStatus'), store = $('adminCourseStore'), search = $('adminCourseSearch'), sort = $('adminCourseSort');
    if (course) course.onchange = () => { state.adminCourseId = course.value; state.adminCourseArea = ''; state.adminCourseStatus = ''; state.adminCourseStore = ''; state.adminCourseSearch = ''; renderAdminCourses(); };
    if (area) area.onchange = () => { state.adminCourseArea = area.value; state.adminCourseStore = ''; renderAdminCourses(); };
    if (status) status.onchange = () => { state.adminCourseStatus = status.value; renderAdminCourses(); };
    if (store) store.onchange = () => { state.adminCourseStore = store.value; renderAdminCourses(); };
    if (search) search.oninput = () => { state.adminCourseSearch = search.value; scheduleAdminCourseRender(); };
    if (sort) sort.onchange = () => { state.adminCourseSort = sort.value; renderAdminCourseResultList(); };
    document.querySelectorAll('[data-admin-course-status]').forEach(button => button.onclick = () => { state.adminCourseStatus = button.dataset.adminCourseStatus || ''; renderAdminCourses(); });
  }

  function filteredAdminCourseRows() {
    if (!state.adminCourseId) return [];
    const q = normalize(state.adminCourseSearch);
    let rows = adminCourseRows(state.adminCourseId).filter(({ person, summary }) => {
      if (state.adminCourseArea && clean(person.area) !== state.adminCourseArea) return false;
      if (state.adminCourseStatus === 'incomplete' && summary.status === 'complete') return false;
      if (state.adminCourseStatus && state.adminCourseStatus !== 'incomplete' && summary.status !== state.adminCourseStatus) return false;
      if (state.adminCourseStore && clean(person.store) !== state.adminCourseStore) return false;
      return !q || normalize(`${person.employeeId} ${person.name} ${person.store} ${person.area}`).includes(q);
    });
    const collator = new Intl.Collator('zh-Hant', { numeric: true, sensitivity: 'base' });
    rows.sort((a,b) => {
      if (state.adminCourseSort === 'store') return collator.compare(clean(a.person.store), clean(b.person.store)) || collator.compare(clean(a.person.name), clean(b.person.name));
      if (state.adminCourseSort === 'name') return collator.compare(clean(a.person.name), clean(b.person.name));
      if (state.adminCourseSort === 'employee') return collator.compare(clean(a.person.employeeId), clean(b.person.employeeId));
      return adminCourseStatusRank(a.summary.status) - adminCourseStatusRank(b.summary.status) || collator.compare(clean(a.person.store), clean(b.person.store)) || collator.compare(clean(a.person.name), clean(b.person.name));
    });
    return rows;
  }

  function renderAdminCourseResultList() {
    const host = $('adminCourseResultList');
    const count = $('adminCourseResultCount');
    if (!host) return;
    const rows = filteredAdminCourseRows();
    if (count) count.textContent = `顯示 ${rows.length} 人`;
    host.innerHTML = rows.length ? rows.map(({ person, pkg, summary }) => {
      const submissionText = trackingSubmissionSummaryText(pkg);
      return `<div class="person-package admin-course-person"><button class="person-package__toggle" type="button" data-course-person="${escapeHtml(person.employeeId)}" data-course-package="${escapeHtml(pkg.id)}"><span><strong>${escapeHtml(person.name)}｜${escapeHtml(person.employeeId)}</strong><small>${escapeHtml(person.store || '未設定店別')}｜${summary.done}/${summary.total} 完成${submissionText ? `｜${submissionText}` : ''}</small></span><span class="tracking-status-stack">${statusTag(summary.status)}${trackingSubmissionBadgeHtml(pkg)}</span></button><div class="person-package__body" hidden></div></div>`;
    }).join('') : '<div class="empty-state"><h3>查無符合資料</h3></div>';
    host.querySelectorAll('[data-course-person]').forEach(button => button.onclick = () => renderAdminCoursePersonDetails(button));
  }

  function renderAdminCourses() {
    const host = $('adminCoursesPanel');
    if (!host) return;
    const packages = uniquePackagesForAdmin().sort((a,b) => clean(a.title).localeCompare(clean(b.title), 'zh-Hant'));
    if (state.adminCourseId && !packages.some(x => x.id === state.adminCourseId)) state.adminCourseId = '';
    const selectedRows = state.adminCourseId ? adminCourseRows(state.adminCourseId) : [];
    const areas = [...new Set(selectedRows.map(x => clean(x.person.area)).filter(Boolean))].sort((a,b) => a.localeCompare(b, 'zh-Hant'));
    if (state.adminCourseArea && !areas.includes(state.adminCourseArea)) state.adminCourseArea = '';
    const areaRows = state.adminCourseArea ? selectedRows.filter(x => clean(x.person.area) === state.adminCourseArea) : selectedRows;
    const stores = [...new Set(areaRows.map(x => clean(x.person.store)).filter(Boolean))].sort((a,b) => a.localeCompare(b, 'zh-Hant'));
    if (state.adminCourseStore && !stores.includes(state.adminCourseStore)) state.adminCourseStore = '';
    const scopedRows = state.adminCourseStore ? areaRows.filter(x => clean(x.person.store) === state.adminCourseStore) : areaRows;
    const counts = { all: scopedRows.length, incomplete: 0, not_started: 0, in_progress: 0, complete: 0 };
    scopedRows.forEach(x => {
      if (x.summary.status !== 'complete') counts.incomplete++;
      if (Object.prototype.hasOwnProperty.call(counts, x.summary.status)) counts[x.summary.status]++;
    });
    const options = packages.map(pkg => `<option value="${escapeHtml(pkg.id)}" ${pkg.id === state.adminCourseId ? 'selected' : ''}>${escapeHtml(pkg.title)}</option>`).join('');
    const areaOptions = areas.map(area => `<option value="${escapeHtml(area)}" ${area === state.adminCourseArea ? 'selected' : ''}>${escapeHtml(area)}</option>`).join('');
    host.innerHTML = `<section class="admin-course-filter-card"><div class="admin-course-filter-grid"><label class="field-group"><span>課程</span><select id="adminCourseSelect"><option value="">請先選擇課程</option>${options}</select></label><label class="field-group"><span>轄區</span><select id="adminCourseArea" ${state.adminCourseId ? '' : 'disabled'}><option value="">全部轄區</option>${areaOptions}</select></label><label class="field-group"><span>狀態</span><select id="adminCourseStatus" ${state.adminCourseId ? '' : 'disabled'}><option value="" ${!state.adminCourseStatus ? 'selected' : ''}>全部狀態</option><option value="incomplete" ${state.adminCourseStatus === 'incomplete' ? 'selected' : ''}>未完成</option><option value="not_started" ${state.adminCourseStatus === 'not_started' ? 'selected' : ''}>未開始</option><option value="in_progress" ${state.adminCourseStatus === 'in_progress' ? 'selected' : ''}>進行中</option><option value="complete" ${state.adminCourseStatus === 'complete' ? 'selected' : ''}>已完成</option></select></label><label class="field-group"><span>店別</span><select id="adminCourseStore" ${state.adminCourseId ? '' : 'disabled'}><option value="">全部店別</option>${stores.map(store => `<option value="${escapeHtml(store)}" ${store === state.adminCourseStore ? 'selected' : ''}>${escapeHtml(store)}</option>`).join('')}</select></label><label class="field-group"><span>排序</span><select id="adminCourseSort" ${state.adminCourseId ? '' : 'disabled'}><option value="attention" ${state.adminCourseSort === 'attention' ? 'selected' : ''}>需追蹤優先</option><option value="store" ${state.adminCourseSort === 'store' ? 'selected' : ''}>店別</option><option value="name" ${state.adminCourseSort === 'name' ? 'selected' : ''}>姓名</option><option value="employee" ${state.adminCourseSort === 'employee' ? 'selected' : ''}>帳號</option></select></label></div>${state.adminCourseId ? `<div class="admin-course-summary-row"><button type="button" class="admin-course-stat ${!state.adminCourseStatus ? 'is-active' : ''}" data-admin-course-status=""><span>指派</span><strong>${counts.all}</strong></button><button type="button" class="admin-course-stat ${state.adminCourseStatus === 'incomplete' ? 'is-active' : ''}" data-admin-course-status="incomplete"><span>未完成</span><strong>${counts.incomplete}</strong></button><button type="button" class="admin-course-stat ${state.adminCourseStatus === 'not_started' ? 'is-active' : ''}" data-admin-course-status="not_started"><span>未開始</span><strong>${counts.not_started}</strong></button><button type="button" class="admin-course-stat ${state.adminCourseStatus === 'in_progress' ? 'is-active' : ''}" data-admin-course-status="in_progress"><span>進行中</span><strong>${counts.in_progress}</strong></button><button type="button" class="admin-course-stat ${state.adminCourseStatus === 'complete' ? 'is-active' : ''}" data-admin-course-status="complete"><span>已完成</span><strong>${counts.complete}</strong></button></div><div class="admin-course-search-row"><input id="adminCourseSearch" type="search" value="${escapeHtml(state.adminCourseSearch)}" placeholder="搜尋帳號、姓名、店別或轄區"><span id="adminCourseResultCount" class="package-meta"></span></div><div id="adminCourseResultList" class="admin-course-result-list"></div>` : '<div class="empty-state admin-course-empty"><h3>請先選擇課程</h3></div>'}</section>`;
    bindAdminCourseViewEvents();
    if (state.adminCourseId) renderAdminCourseResultList();
  }

  function bindAdminAccordions(root) {
    root?.querySelectorAll(':scope > .accordion-card > .accordion-toggle').forEach(button => {
      button.onclick = () => {
        const content = button.nextElementSibling;
        if (!content) return;
        content.hidden = !content.hidden;
        button.classList.toggle('is-open', !content.hidden);
      };
    });
    root?.querySelectorAll('.person-package__toggle:not([data-admin-tracking-detail]):not([data-course-person])').forEach(button => {
      button.onclick = () => {
        const body = button.closest('.person-package')?.querySelector(':scope > .person-package__body');
        if (body) body.hidden = !body.hidden;
      };
    });
  }

  function publishBadge(pkg) {
    const stateText = pkg.publishState || '草稿';
    const cls = stateText === '已發布' ? 'tag--success' : stateText === '封存' ? 'tag--muted' : 'tag--warning';
    return `<span class="tag ${cls}">${escapeHtml(stateText)}</span>`;
  }

  function adminEnabledText(enabled) { return enabled === false ? '停用' : '啟用'; }
  function ruleText(lesson) { return lesson.videoPassPercent != null ? `影片達 ${n(lesson.videoPassPercent)}%` : '完成確認'; }
  function applicabilityInfo(lesson) {
    const ids = Array.isArray(lesson?.applicableIds) ? [...new Set(lesson.applicableIds.map(clean).filter(Boolean))] : [];
    const learners = new Map(catalogLearners().map(x => [clean(x.employeeId), x]));
    return {
      valid: ids.map(id => learners.get(id)).filter(Boolean),
      invalid: ids.filter(id => !learners.has(id))
    };
  }

  function applicabilityLabel(lesson) {
    const mode = lesson?.applicabilityMode || '全部適用';
    if (mode === '指定帳號') {
      const info = applicabilityInfo(lesson);
      return info.invalid.length ? `指定 ${info.valid.length} 人｜⚠ ${info.invalid.length} 筆失效` : `指定 ${info.valid.length} 人`;
    }
    if (mode === '其餘未指定') return '其餘未指定帳號';
    return '全部適用';
  }

  function directLessonMeta(lesson) {
    const mode = lesson?.submissionMode || '不需要';
    return mode !== '不需要' ? `直接放在課程內｜作業：${mode}` : '直接放在課程內';
  }

  function validateCatalogPackage(pkg) {
    const errors = [];
    const direct = directLesson(pkg);
    const directContents = (direct?.contents || []).filter(c => c.enabled !== false);
    const directSubmission = !!(direct && direct.submissionMode && direct.submissionMode !== '不需要');
    const lessons = normalLessons(pkg).filter(l => l.enabled !== false);
    if (!directContents.length && !directSubmission && !lessons.length) errors.push('至少建立課程教材、課程回傳或一個子課程');
    const fallback = lessons.filter(l => (l.applicabilityMode || '全部適用') === '其餘未指定');
    if (fallback.length > 1) errors.push('分流設定：只能有一個「其餘未指定」子課程');
    const owner = new Map();
    lessons.filter(l => l.applicabilityMode === '指定帳號').forEach(lesson => {
      const ids = Array.isArray(lesson.applicableIds) ? lesson.applicableIds : [];
      if (!ids.length) errors.push(`${lesson.title}：尚未選擇指定帳號`);
      ids.forEach(id => { if (owner.has(id) && owner.get(id) !== lesson.id) errors.push(`分流設定：${id} 重複出現在不同子課程`); else owner.set(id, lesson.id); });
    });
    lessons.forEach(lesson => {
      const contents = (lesson.contents || []).filter(c => c.enabled !== false);
      if (!contents.length) errors.push(`${lesson.title}：尚未建立教材`);
      if (lesson.videoPassPercent != null && !contents.some(c => clean(c.type).toUpperCase() === 'VIDEO' && youtubeId(c.url))) errors.push(`${lesson.title}：有影片門檻但沒有有效 YouTube`);
    });
    return errors;
  }

  function renderAdminManage() {
    const packages = catalogPackages();
    const assignments = catalogAssignments().filter(a => a.enabled !== false);
    const normalLessonCount = packages.reduce((sum, pkg) => sum + normalLessons(pkg).length, 0);
    $('adminCatalogSummary').innerHTML = `
      <article class="summary-card"><span>課程</span><strong>${packages.length}</strong></article>
      <article class="summary-card"><span>子課程</span><strong>${normalLessonCount}</strong></article>
      <article class="summary-card"><span>有效指派</span><strong>${assignments.length}</strong></article>`;
    $('adminCatalogList').innerHTML = packages.length ? packages.map(pkg => renderManagePackage(pkg, assignments)).join('') : '<div class="empty-state"><h3>尚未建立課程</h3></div>';
    bindAdminManageEvents();
  }

  function renderManagePackage(pkg, assignments) {
    const errors = validateCatalogPackage(pkg);
    const activeAssign = assignments.filter(a => a.packageId === pkg.id).length;
    const open = state.manageOpenPackages.has(pkg.id);
    const direct = directLesson(pkg);
    const directRow = direct && ((direct.contents || []).length || (direct.submissionMode && direct.submissionMode !== '不需要')) ? renderManageLesson(direct, true) : '';
    const normal = normalLessons(pkg).sort((a,b) => n(a.sort) - n(b.sort));
    const lessonRows = normal.map((lesson,index) => renderManageLesson(lesson, false, { first:index===0, last:index===normal.length-1 })).join('');
    const manageMeta = [clean(pkg.description), adminEnabledText(pkg.enabled), pdfModeForPackage(pkg) === '清單點選' ? 'PDF：清單點選' : '', `已指派 ${activeAssign} 人`].filter(Boolean).join('｜');
    return `<article class="manage-card"><div class="manage-card__head"><div class="manage-card__title"><strong>${escapeHtml(pkg.title)}</strong><small>${escapeHtml(manageMeta)}</small><div style="margin-top:7px">${publishBadge(pkg)}</div>${errors.length ? `<div class="manage-warning">${escapeHtml(errors.slice(0,3).join('；'))}${errors.length > 3 ? '…' : ''}</div>` : ''}</div>
      <div class="manage-card__actions"><button class="mini-button" type="button" data-toggle-manage="${escapeHtml(pkg.id)}">${open ? '收合' : '展開'}</button><button class="mini-button" type="button" data-preview-package="${escapeHtml(pkg.id)}">預覽</button><button class="mini-button" type="button" data-edit-package="${escapeHtml(pkg.id)}">編輯</button>${state.features.courseReuseV1 ? `<button class="mini-button" type="button" data-copy-package="${escapeHtml(pkg.id)}">複製課程</button>` : ''}<button class="mini-button" type="button" data-add-package-content="${escapeHtml(pkg.id)}">＋教材</button>${state.features.courseReuseV1 ? `<button class="mini-button" type="button" data-library-package="${escapeHtml(pkg.id)}">從既有教材選用</button>` : ''}${state.features.packageDirectSubmissionV116 ? `<button class="mini-button" type="button" data-direct-submission="${escapeHtml(pkg.id)}">回傳設定</button>` : ''}<button class="mini-button" type="button" data-add-lesson="${escapeHtml(pkg.id)}">＋子課程</button><button class="mini-button" type="button" data-assign-package="${escapeHtml(pkg.id)}">批次指派</button>${pkg.publishState === '已發布' ? `<button class="mini-button" type="button" data-draft-package="${escapeHtml(pkg.id)}">轉草稿</button>` : `<button class="mini-button" type="button" data-publish-package="${escapeHtml(pkg.id)}">發布</button>`}<button class="mini-button mini-button--danger" type="button" data-delete-package="${escapeHtml(pkg.id)}">刪除／封存</button></div></div>
      <div class="manage-card__body" data-manage-body="${escapeHtml(pkg.id)}" ${open ? '' : 'hidden'}>${directRow}${lessonRows || '<div class="manage-empty">尚未建立子課程</div>'}</div></article>`;
  }

  function renderManageLesson(lesson, direct, position = {}) {
    const contents = (lesson.contents || []).sort((a,b) => n(a.sort) - n(b.sort));
    const open = state.manageOpenLessons.has(lesson.id);
    const canMoveDirect = direct && state.features.contentMoveV1;
    const contentRows = contents.map((content, index) => `<div class="manage-content">${canMoveDirect ? `<label class="v1-content-move-check" title="勾選後可批次移動"><input type="checkbox" aria-label="勾選教材 ${escapeHtml(content.title)}" data-content-move-check data-source-lesson="${escapeHtml(lesson.id)}" value="${escapeHtml(content.id)}"></label>` : ''}<span><strong>${escapeHtml(content.title)}</strong><small>${escapeHtml(contentTypeLabel(content.type))}｜${adminEnabledText(content.enabled)}</small></span><div class="v1-content-actions"><button class="mini-button" type="button" data-edit-content="${escapeHtml(content.id)}">編輯</button>${canMoveDirect ? `<button class="mini-button" type="button" data-move-content-to-lesson="${escapeHtml(content.id)}" data-source-lesson="${escapeHtml(lesson.id)}">移至子課程</button>` : ''}<button class="mini-button" type="button" data-move-content="${escapeHtml(content.id)}" data-direction="-1" ${index === 0 ? 'disabled' : ''}>↑</button><button class="mini-button" type="button" data-move-content="${escapeHtml(content.id)}" data-direction="1" ${index === contents.length - 1 ? 'disabled' : ''}>↓</button><button class="mini-button mini-button--danger" type="button" data-delete-content="${escapeHtml(content.id)}">刪除</button></div></div>`).join('');
    const batchToolbar = canMoveDirect && contents.length ? `<div class="v1-content-move-toolbar"><button class="mini-button" type="button" data-select-all-move="${escapeHtml(lesson.id)}">全選教材</button><button class="mini-button" type="button" data-clear-all-move="${escapeHtml(lesson.id)}">取消勾選</button><button class="secondary-button primary-button--fit" type="button" data-batch-move-source="${escapeHtml(lesson.id)}">批次移至子課程</button><small>只搬教材與該教材的觀看／閱讀進度；作業附件與審核狀態維持原課程。</small></div>` : '';
    const normal = !direct;
    return `<div class="manage-row ${open ? 'is-v1-lesson-open' : ''}"><div class="manage-row__top"><div><strong>${direct ? '課程教材' : escapeHtml(lesson.title)}</strong><div class="manage-row__meta">${direct ? escapeHtml(directLessonMeta(lesson)) : `${lesson.required ? '必修' : '選修'}｜${escapeHtml(ruleText(lesson))}｜${adminEnabledText(lesson.enabled)}｜適用：${escapeHtml(applicabilityLabel(lesson))}${lesson.submissionMode && lesson.submissionMode !== '不需要' ? `｜作業：${escapeHtml(lesson.submissionMode)}` : ''}`}</div></div><div class="manage-row__actions">${contents.length ? `<button class="mini-button" type="button" data-toggle-lesson-content="${escapeHtml(lesson.id)}">${open ? `收合教材 (${contents.length})` : `展開教材 (${contents.length})`}</button>` : ''}${normal ? `<button class="mini-button" type="button" data-edit-lesson="${escapeHtml(lesson.id)}">編輯</button>${state.features.courseReuseV1 ? `<button class="mini-button" type="button" data-copy-lesson="${escapeHtml(lesson.id)}">複製</button>` : ''}` : `<button class="mini-button" type="button" data-convert-direct="${escapeHtml(lesson.id)}">轉為子課程</button>`}<button class="mini-button" type="button" data-add-content="${escapeHtml(lesson.id)}">＋教材</button>${state.features.courseReuseV1 ? `<button class="mini-button" type="button" data-library-lesson="${escapeHtml(lesson.id)}">從既有教材選用</button>` : ''}${normal ? `<button class="mini-button" type="button" data-move-lesson="${escapeHtml(lesson.id)}" data-direction="-1" ${position.first ? 'disabled' : ''}>↑</button><button class="mini-button" type="button" data-move-lesson="${escapeHtml(lesson.id)}" data-direction="1" ${position.last ? 'disabled' : ''}>↓</button><button class="mini-button mini-button--danger" type="button" data-delete-lesson="${escapeHtml(lesson.id)}">刪除</button>` : ''}</div></div><div class="manage-content-list" data-lesson-content-list="${escapeHtml(lesson.id)}" ${open ? '' : 'hidden'}>${batchToolbar}${contentRows || '<div class="manage-empty">尚未建立教材</div>'}</div></div>`;
  }

  function bindAdminManageEvents() {
    document.querySelectorAll('[data-toggle-manage]').forEach(button => button.onclick = () => {
      const id = button.dataset.toggleManage;
      if (state.manageOpenPackages.has(id)) state.manageOpenPackages.delete(id); else state.manageOpenPackages.add(id);
      saveFoldState(); renderAdminManage();
    });
    document.querySelectorAll('[data-toggle-lesson-content]').forEach(button => button.onclick = () => {
      const id = button.dataset.toggleLessonContent;
      if (state.manageOpenLessons.has(id)) state.manageOpenLessons.delete(id); else state.manageOpenLessons.add(id);
      saveFoldState(); renderAdminManage();
    });
    document.querySelectorAll('[data-preview-package]').forEach(b => b.onclick = () => openAdminPreview(findCatalogPackage(b.dataset.previewPackage)));
    document.querySelectorAll('[data-edit-package]').forEach(b => b.onclick = () => openPackageEditor(findCatalogPackage(b.dataset.editPackage)));
    document.querySelectorAll('[data-copy-package]').forEach(b => b.onclick = () => openCopyPackageEditor(findCatalogPackage(b.dataset.copyPackage)));
    document.querySelectorAll('[data-add-package-content]').forEach(b => b.onclick = () => openDirectContentEditor(findCatalogPackage(b.dataset.addPackageContent)));
    document.querySelectorAll('[data-library-package]').forEach(b => b.onclick = () => openMaterialLibrary('', b.dataset.libraryPackage));
    document.querySelectorAll('[data-direct-submission]').forEach(b => b.onclick = () => openDirectSubmissionEditor(findCatalogPackage(b.dataset.directSubmission)));
    document.querySelectorAll('[data-add-lesson]').forEach(b => b.onclick = () => openLessonEditor(null, b.dataset.addLesson));
    document.querySelectorAll('[data-edit-lesson]').forEach(b => b.onclick = () => openLessonEditor(findCatalogLesson(b.dataset.editLesson)));
    document.querySelectorAll('[data-copy-lesson]').forEach(b => b.onclick = () => openCopyLessonEditor(findCatalogLesson(b.dataset.copyLesson)));
    document.querySelectorAll('[data-convert-direct]').forEach(b => b.onclick = () => openConvertDirectLessonEditor(findCatalogLesson(b.dataset.convertDirect)));
    document.querySelectorAll('[data-library-lesson]').forEach(b => b.onclick = () => openMaterialLibrary(b.dataset.libraryLesson, ''));
    document.querySelectorAll('[data-move-content-to-lesson]').forEach(b => b.onclick = () => openMoveContentsEditor(b.dataset.sourceLesson, [b.dataset.moveContentToLesson]));
    document.querySelectorAll('[data-select-all-move]').forEach(b => b.onclick = () => document.querySelectorAll(`input[data-content-move-check][data-source-lesson="${CSS.escape(b.dataset.selectAllMove)}"]`).forEach(input => { input.checked = true; }));
    document.querySelectorAll('[data-clear-all-move]').forEach(b => b.onclick = () => document.querySelectorAll(`input[data-content-move-check][data-source-lesson="${CSS.escape(b.dataset.clearAllMove)}"]`).forEach(input => { input.checked = false; }));
    document.querySelectorAll('[data-batch-move-source]').forEach(b => b.onclick = () => {
      const sourceLessonId = b.dataset.batchMoveSource;
      const ids = [...document.querySelectorAll(`input[data-content-move-check][data-source-lesson="${CSS.escape(sourceLessonId)}"]:checked`)].map(input => input.value);
      if (!ids.length) { showToast('請先勾選要移動的教材'); return; }
      openMoveContentsEditor(sourceLessonId, ids);
    });
    document.querySelectorAll('[data-add-content]').forEach(b => b.onclick = () => openContentEditor(null, b.dataset.addContent));
    document.querySelectorAll('[data-edit-content]').forEach(b => b.onclick = () => openContentEditor(findCatalogContent(b.dataset.editContent)));
    document.querySelectorAll('[data-assign-package]').forEach(b => b.onclick = () => openAssignmentEditor(findCatalogPackage(b.dataset.assignPackage)));
    document.querySelectorAll('[data-publish-package]').forEach(b => b.onclick = () => changePublishState(b.dataset.publishPackage, '已發布', b));
    document.querySelectorAll('[data-draft-package]').forEach(b => b.onclick = () => changePublishState(b.dataset.draftPackage, '草稿', b));
    document.querySelectorAll('[data-delete-package]').forEach(b => b.onclick = () => safeDeletePackage(b.dataset.deletePackage, b));
    document.querySelectorAll('[data-delete-lesson]').forEach(b => b.onclick = () => safeDeleteLesson(b.dataset.deleteLesson, b));
    document.querySelectorAll('[data-delete-content]').forEach(b => b.onclick = () => safeDeleteContent(b.dataset.deleteContent, b));
    document.querySelectorAll('[data-move-lesson]').forEach(b => b.onclick = () => moveItem('moveLesson', b.dataset.moveLesson, n(b.dataset.direction), b));
    document.querySelectorAll('[data-move-content]').forEach(b => b.onclick = () => moveItem('moveContent', b.dataset.moveContent, n(b.dataset.direction), b));
  }

  function showAdminEditor(title, html) {
    $('adminEditorTitle').textContent = title;
    $('adminEditorBody').innerHTML = html;
    $('adminEditorOverlay').hidden = false;
    document.body.classList.add('is-locked');
  }

  function closeAdminEditor() {
    $('adminEditorOverlay').hidden = true;
    $('adminEditorBody').innerHTML = '';
    state.selectedAdminContentFile = null;
    document.body.classList.remove('is-locked');
  }

  function yesNoSelect(value) {
    return `<option value="true" ${value !== false ? 'selected' : ''}>是</option><option value="false" ${value === false ? 'selected' : ''}>否</option>`;
  }

  function field(label, id, value = '', type = 'text', extra = '') {
    return `<label class="field-group"><span>${label}</span><input id="${id}" type="${type}" value="${escapeHtml(value ?? '')}" ${extra}></label>`;
  }

  function bindEditorForm() {
    document.querySelectorAll('[data-cancel-editor]').forEach(button => button.onclick = closeAdminEditor);
    const form = $('adminEditForm');
    if (form) form.onsubmit = submitAdminEditor;
  }

  function openPackageEditor(pkg) {
    pkg = pkg || { title: '', description: '', enabled: true, sort: catalogPackages().length + 1, publishState: '草稿', completionRule: '所有必修子課程完成' };
    const pdfMode = pdfModeForPackage(pkg);
    const modeReady = state.features.pdfDisplayModeV1 === true;
    showAdminEditor(pkg.id ? '編輯課程' : '新增課程', `<form id="adminEditForm" class="admin-form" data-admin-form="package"><input type="hidden" id="editId" value="${escapeHtml(pkg.id || '')}"><input type="hidden" id="editPublishState" value="${escapeHtml(pkg.publishState || '草稿')}"><div class="form-grid">${field('課程名稱', 'editTitle', pkg.title, 'text', 'required')}${field('排序', 'editSort', pkg.sort || 1, 'number', 'min="1" required')}<label class="field-group field-group--wide"><span>簡短說明</span><textarea id="editDescription">${escapeHtml(pkg.description || '')}</textarea></label><label class="field-group"><span>課程完成規則</span><select id="editCompletionRule"><option value="所有必修子課程完成" ${pkg.completionRule !== '任一必修子課程完成' ? 'selected' : ''}>所有必修子課程完成</option><option value="任一必修子課程完成" ${pkg.completionRule === '任一必修子課程完成' ? 'selected' : ''}>任一必修子課程完成</option></select></label><label class="field-group"><span>啟用</span><select id="editEnabled">${yesNoSelect(pkg.enabled)}</select></label><label class="field-group"><span>PDF 顯示方式</span><select id="editPdfDisplayMode" ${modeReady ? '' : 'disabled'}><option value="直接展開" ${pdfMode === '直接展開' ? 'selected' : ''}>直接展開（原本方式）</option><option value="清單點選" ${pdfMode === '清單點選' ? 'selected' : ''}>清單點選（搜尋後開啟）</option></select></label></div><p class="form-hint">「任一必修完成」適合分流課程；PDF 顯示方式只影響閱讀介面，不影響學習紀錄。${modeReady ? '' : '｜請先部署新版 GAS 才能更改 PDF 顯示方式。'}</p><div class="form-actions"><button class="secondary-button" type="button" data-cancel-editor>取消</button><button class="primary-button" type="submit">儲存</button></div></form>`);
    bindEditorForm();
  }

  function openLessonEditor(lesson, packageId) {
    lesson = lesson || { packageId, title: '', required: true, enabled: true, sort: normalLessons(findCatalogPackage(packageId)).length + 1, videoPassPercent: null, submissionMode: '不需要', submissionNote: '', applicabilityMode: '全部適用', applicableIds: [] };
    const selected = new Set(Array.isArray(lesson.applicableIds) ? lesson.applicableIds.map(clean).filter(Boolean) : []);
    const learners = catalogLearners();
    const learnerIds = new Set(learners.map(l => clean(l.employeeId)));
    const invalidSelected = [...selected].filter(id => !learnerIds.has(id));
     const unit = lesson.submissionUnit === '逐教材回傳' ? '逐教材回傳' : '整課回傳';
     const unitEditor = state.features.perMaterialSubmissionV1 ? '<label class="field-group"><span>回傳單位</span><select id="editSubmissionUnit"><option value="整課回傳" '+(unit==='整課回傳'?'selected':'')+'>整課回傳一次（原本方式）</option><option value="逐教材回傳" '+(unit==='逐教材回傳'?'selected':'')+'>每份教材獨立回傳及審核</option></select></label>' : '';
    const learnerRows = learners.map(l => `<label class="learner-check applicability-learner"><input type="checkbox" name="applicableLearner" value="${escapeHtml(l.employeeId)}" ${selected.has(clean(l.employeeId)) ? 'checked' : ''}><span><strong>${escapeHtml(l.name)}｜${escapeHtml(l.employeeId)}</strong><small>${escapeHtml(l.store || '')}｜${escapeHtml(l.role || '')}</small></span></label>`).join('');
    showAdminEditor(lesson.id ? '編輯子課程' : '新增子課程', `<form id="adminEditForm" class="admin-form" data-admin-form="lesson"><input type="hidden" id="editId" value="${escapeHtml(lesson.id || '')}"><input type="hidden" id="editPackageId" value="${escapeHtml(lesson.packageId || packageId || '')}"><div class="form-grid">${field('子課程名稱', 'editTitle', lesson.title, 'text', 'required')}${field('排序', 'editSort', lesson.sort || 1, 'number', 'min="1" required')}<label class="field-group"><span>必修</span><select id="editRequired">${yesNoSelect(lesson.required)}</select></label><label class="field-group"><span>啟用</span><select id="editEnabled">${yesNoSelect(lesson.enabled)}</select></label>${field('影片最低完成率 %', 'editVideo', lesson.videoPassPercent ?? '', 'number', 'min="1" max="100"')}<label class="field-group"><span>作業回傳</span><select id="editSubmissionMode"><option value="不需要" ${lesson.submissionMode === '不需要' ? 'selected' : ''}>不需要</option><option value="選填" ${lesson.submissionMode === '選填' ? 'selected' : ''}>選填</option><option value="必繳審核" ${lesson.submissionMode === '必繳審核' ? 'selected' : ''}>必繳並審核</option></select></label>${unitEditor}<label class="field-group field-group--wide"><span>適用對象</span><select id="editApplicabilityMode"><option value="全部適用" ${lesson.applicabilityMode !== '指定帳號' && lesson.applicabilityMode !== '其餘未指定' ? 'selected' : ''}>全部適用（一般課程使用）</option><option value="指定帳號" ${lesson.applicabilityMode === '指定帳號' ? 'selected' : ''}>指定門市／帳號</option><option value="其餘未指定" ${lesson.applicabilityMode === '其餘未指定' ? 'selected' : ''}>其餘未指定門市／帳號</option></select></label><div id="applicabilityPicker" class="field-group field-group--wide applicability-picker"><span>指定門市／帳號</span><div id="applicabilitySelectionSummary" class="form-hint"></div>${invalidSelected.length ? `<div class="v1-reject-note"><strong>資料異常：</strong>${escapeHtml(invalidSelected.join('、'))} 無法對應員工主檔，重新儲存前請確認選取人員。</div>` : ''}<input id="applicabilitySearch" type="search" placeholder="搜尋帳號、姓名或店別"><div id="applicabilitySearchResult" class="v1-search-result"></div><div class="learner-checklist applicability-list">${learnerRows || '<div class="manage-empty">目前沒有可選帳號</div>'}</div></div><label class="field-group field-group--wide"><span>作業說明</span><textarea id="editSubmissionNote" placeholder="例如：請下載檢核表填寫後回傳。">${escapeHtml(lesson.submissionNote || '')}</textarea></label></div><p class="form-hint">分流課程可分別設定指定對象與其餘對象。</p><div class="form-actions"><button class="secondary-button" type="button" data-cancel-editor>取消</button><button class="primary-button" type="submit">儲存</button></div></form>`);
    bindEditorForm();
    const mode = $('editApplicabilityMode'), picker = $('applicabilityPicker'), search = $('applicabilitySearch'), selectionSummary = $('applicabilitySelectionSummary');
    const refreshSelectionSummary = () => {
      if (!selectionSummary) return;
      const checked = [...document.querySelectorAll('input[name="applicableLearner"]:checked')].map(input => {
        const learner = learners.find(x => clean(x.employeeId) === clean(input.value));
        return learner ? `${learner.name || learner.store || '未命名'}｜${learner.employeeId}` : clean(input.value);
      });
      selectionSummary.textContent = checked.length ? `已選 ${checked.length} 人：${checked.join('、')}` : '目前未選任何帳號';
    };
    const refreshPicker = () => { if (picker) picker.hidden = mode?.value !== '指定帳號'; refreshSelectionSummary(); };
    if (mode) mode.onchange = refreshPicker;
    document.querySelectorAll('input[name="applicableLearner"]').forEach(input => input.addEventListener('change', refreshSelectionSummary));
    if (search) {
      const filter = () => { const q = normalize(search.value); let shown = 0; document.querySelectorAll('.applicability-learner').forEach(row => { const hit = !q || normalize(row.textContent).includes(q); row.hidden = !hit; if (hit) shown++; }); if ($('applicabilitySearchResult')) $('applicabilitySearchResult').textContent = q ? `找到 ${shown} 筆` : `共 ${learners.length} 筆可選帳號`; };
      search.oninput = filter; filter(); refreshSelectionSummary();
    }
    refreshPicker();
  }

  function openConvertDirectLessonEditor(lesson) {
    if (!lesson || lesson.title !== '__PACKAGE_DIRECT__') return;
    const pkg = findCatalogPackage(lesson.packageId);
    const suggested = clean(pkg?.title) ? `${pkg.title} OJT` : 'OJT';
    showAdminEditor('轉為子課程', `<form id="adminEditForm" class="admin-form" data-admin-form="convertDirect"><input type="hidden" id="editId" value="${escapeHtml(lesson.id)}"><input type="hidden" id="editPackageId" value="${escapeHtml(lesson.packageId)}"><div class="form-grid">${field('子課程名稱', 'editTitle', suggested, 'text', 'required')}${field('排序', 'editSort', normalLessons(pkg).length + 1, 'number', 'min="1" required')}<label class="field-group"><span>必修</span><select id="editRequired">${yesNoSelect(lesson.required)}</select></label><label class="field-group"><span>啟用</span><select id="editEnabled">${yesNoSelect(lesson.enabled)}</select></label></div><div class="manage-warning">這不是複製。系統會保留原本子課程 ID，只把「課程教材」轉成一般子課程，因此原本教材、作業、進度與審核紀錄都會保留。</div><div class="form-actions"><button class="secondary-button" type="button" data-cancel-editor>取消</button><button class="primary-button" type="submit">確認轉為子課程</button></div></form>`);
    bindEditorForm();
  }

  function materialLibraryEntries() {
    const map = new Map();
    catalogPackages().forEach(pkg => (pkg.lessons || []).forEach(lesson => (lesson.contents || []).forEach(content => {
      if (content.enabled === false) return;
      const type = clean(content.type).toUpperCase();
      const url = clean(content.url);
      const text = clean(content.text);
      const key = url ? `${type}|URL|${normalize(url)}` : `${type}|TEXT|${normalize(content.title)}|${text}`;
      if (!key || key.endsWith('|TEXT||')) return;
      const sourceLabel = `${pkg.title}｜${visibleLessonTitle(lesson)}`;
      if (!map.has(key)) map.set(key, { key, id: content.id, title: content.title, type, url, text, sources: [sourceLabel] });
      else {
        const item = map.get(key);
        if (!item.sources.includes(sourceLabel)) item.sources.push(sourceLabel);
      }
    })));
    return [...map.values()].sort((a,b) => normalize(a.title).localeCompare(normalize(b.title), 'zh-Hant'));
  }

  function openMaterialLibrary(targetLessonId = '', targetPackageId = '') {
    if (!state.features.courseReuseV1) { showToast('後端尚未啟用快速建課功能'); return; }
    const targetLesson = targetLessonId ? findCatalogLesson(targetLessonId) : null;
    const targetPackage = targetPackageId ? findCatalogPackage(targetPackageId) : (targetLesson ? findCatalogPackage(targetLesson.packageId) : null);
    if (!targetPackage) { showToast('找不到要加入教材的課程'); return; }
    const entries = materialLibraryEntries();
    if (!entries.length) { showToast('目前還沒有可重複使用的既有教材'); return; }
    const rows = entries.map(item => `<label class="learner-check quick-material-row"><input type="checkbox" name="reuseContent" value="${escapeHtml(item.id)}"><span><strong>${escapeHtml(item.title)}</strong><small>${escapeHtml(contentTypeLabel(item.type))}｜使用於 ${item.sources.length} 個課程位置<br>${escapeHtml(item.sources.slice(0,2).join('、'))}${item.sources.length > 2 ? '…' : ''}</small></span></label>`).join('');
    const targetName = targetLesson ? `${targetPackage.title}｜${visibleLessonTitle(targetLesson)}` : `${targetPackage.title}｜課程教材`;
    showAdminEditor(`從既有教材選用｜${targetName}`, `<form id="adminEditForm" class="admin-form" data-admin-form="reuseContents"><input type="hidden" id="editReuseTargetLessonId" value="${escapeHtml(targetLessonId)}"><input type="hidden" id="editReuseTargetPackageId" value="${escapeHtml(targetLesson ? '' : targetPackage.id)}"><div class="v1-assignment-tools"><strong>既有教材</strong><div class="v1-assignment-buttons"><button class="mini-button" type="button" data-reuse-pick="visible">全選目前顯示</button><button class="mini-button" type="button" data-reuse-pick="clear">清除勾選</button></div></div><label class="field-group"><span>搜尋教材</span><input id="reuseContentSearch" type="search" placeholder="輸入教材名稱、類型或原課程"></label><div id="reuseContentSearchResult" class="v1-search-result"></div><div class="learner-checklist quick-material-list">${rows}</div><p class="form-hint">沿用教材來源，學習進度各自獨立。</p><div class="form-actions"><button class="secondary-button" type="button" data-cancel-editor>取消</button><button class="primary-button" type="submit">加入選取教材</button></div></form>`);
    bindEditorForm();
    const search = $('reuseContentSearch');
    const filter = () => {
      const q = normalize(search?.value || ''); let shown = 0;
      document.querySelectorAll('.quick-material-row').forEach(row => { const hit = !q || normalize(row.textContent).includes(q); row.hidden = !hit; if (hit) shown++; });
      if ($('reuseContentSearchResult')) $('reuseContentSearchResult').textContent = q ? `找到 ${shown} 筆` : `共 ${entries.length} 筆可重複使用教材`;
    };
    if (search) search.oninput = filter; filter();
    document.querySelectorAll('[data-reuse-pick]').forEach(button => button.onclick = () => {
      const mode = button.dataset.reusePick;
      document.querySelectorAll('.quick-material-row input[name="reuseContent"]').forEach(input => { input.checked = mode === 'clear' ? false : !input.closest('.quick-material-row')?.hidden; });
    });
  }

  function openCopyLessonEditor(lesson) {
    if (!state.features.courseReuseV1 || !lesson || lesson.title === '__PACKAGE_DIRECT__') return;
    const targets = catalogPackages().filter(pkg => pkg.enabled !== false);
    const sourcePackage = findCatalogPackage(lesson.packageId);
    showAdminEditor(`複製子課程｜${lesson.title}`, `<form id="adminEditForm" class="admin-form" data-admin-form="copyLesson"><input type="hidden" id="editCopyLessonId" value="${escapeHtml(lesson.id)}"><div class="form-grid">${field('新子課程名稱', 'editCopyLessonTitle', `${lesson.title} 複本`, 'text', 'required')}<label class="field-group"><span>複製到母課程</span><select id="editCopyLessonPackage">${targets.map(pkg => `<option value="${escapeHtml(pkg.id)}" ${pkg.id === lesson.packageId ? 'selected' : ''}>${escapeHtml(pkg.title)}</option>`).join('')}</select></label></div><p class="form-hint">複製設定與教材，不複製學習紀錄或作業。</p><div class="form-actions"><button class="secondary-button" type="button" data-cancel-editor>取消</button><button class="primary-button" type="submit">建立複本</button></div></form>`);
    bindEditorForm();
  }

  function openCopyPackageEditor(pkg) {
    if (!state.features.courseReuseV1 || !pkg) return;
    showAdminEditor(`複製整門課程｜${pkg.title}`, `<form id="adminEditForm" class="admin-form" data-admin-form="copyPackage"><input type="hidden" id="editCopyPackageId" value="${escapeHtml(pkg.id)}"><div class="form-grid">${field('新課程名稱', 'editCopyPackageTitle', `${pkg.title} 複本`, 'text', 'required')}<label class="field-group field-group--wide"><span>簡短說明</span><textarea id="editCopyPackageDescription">${escapeHtml(pkg.description || '')}</textarea></label></div><p class="form-hint">建立草稿複本，不複製指派、學習紀錄或作業。</p><div class="form-actions"><button class="secondary-button" type="button" data-cancel-editor>取消</button><button class="primary-button" type="submit">建立課程複本</button></div></form>`);
    bindEditorForm();
  }

  function openMoveContentsEditor(sourceLessonId, contentIds) {
    if (!state.features.contentMoveV1) { showToast('後端尚未啟用教材移動功能'); return; }
    const source = findCatalogLesson(sourceLessonId);
    const pkg = source ? findCatalogPackage(source.packageId) : null;
    const ids = [...new Set((contentIds || []).map(clean).filter(Boolean))];
    if (!source || source.title !== '__PACKAGE_DIRECT__' || !pkg || !ids.length) { showToast('找不到要移動的母課程教材'); return; }
    const targets = normalLessons(pkg).filter(lesson => lesson.enabled !== false);
    if (!targets.length) { showToast('請先建立至少一個啟用中的子課程'); return; }
    const selectedNames = ids.map(id => findCatalogContent(id)?.title || id);
    showAdminEditor(ids.length > 1 ? `批次移至子課程｜${ids.length} 筆` : '移至子課程', `<form id="adminEditForm" class="admin-form" data-admin-form="moveContents"><input type="hidden" id="editMoveSourceLessonId" value="${escapeHtml(sourceLessonId)}"><input type="hidden" id="editMoveContentIds" value="${escapeHtml(ids.join(','))}"><label class="field-group field-group--wide"><span>目標子課程</span><select id="editMoveTargetLessonId">${targets.sort((a,b) => n(a.sort)-n(b.sort)).map(lesson => `<option value="${escapeHtml(lesson.id)}">${escapeHtml(lesson.title)}</option>`).join('')}</select></label><div class="manage-warning">將移動：${selectedNames.map(escapeHtml).join('、')}<br>系統會保留教材 ID、檔案與網址，並把這些教材既有的觀看／閱讀進度同步搬到目標子課程。原課程的作業附件、待審核／已通過狀態不會跟著單一教材移動。</div><div class="form-actions"><button class="secondary-button" type="button" data-cancel-editor>取消</button><button class="primary-button" type="submit">確認移動</button></div></form>`);
    bindEditorForm();
  }

  function openDirectSubmissionEditor(pkg) {
    if (!pkg) return;
    if (!state.features.packageDirectSubmissionV116) { showToast('後端尚未啟用母課程直接回傳'); return; }
    const direct = directLesson(pkg);
    const mode = direct?.submissionMode || '不需要';
    showAdminEditor(`課程回傳設定｜${pkg.title}`, `<form id="adminEditForm" class="admin-form" data-admin-form="directSubmission"><input type="hidden" id="editPackageId" value="${escapeHtml(pkg.id)}"><div class="form-grid"><label class="field-group"><span>課程回傳</span><select id="editDirectSubmissionMode"><option value="不需要" ${mode === '不需要' ? 'selected' : ''}>不需要</option><option value="選填" ${mode === '選填' ? 'selected' : ''}>選填，不影響完成</option><option value="必繳審核" ${mode === '必繳審核' ? 'selected' : ''}>必繳，由教育中心審核</option></select></label><label class="field-group field-group--wide"><span>回傳說明</span><textarea id="editDirectSubmissionNote" placeholder="例如：請下載 OJT 表單，完成後上傳並送出教育中心確認。">${escapeHtml(direct?.submissionNote || '')}</textarea></label></div><p class="form-hint">適合 OJT 或表單回傳，可直接在課程頁送審。</p><div class="form-actions"><button class="secondary-button" type="button" data-cancel-editor>取消</button><button class="primary-button" type="submit">儲存</button></div></form>`);
    bindEditorForm();
  }

  function openDirectContentEditor(pkg) {
    const direct = directLesson(pkg);
    openContentEditor(null, direct?.id || '', pkg.id);
  }

  function contentUploadEditorHtml() {
    if (!state.features.contentFileUploadV116) return '<div class="manage-warning">直接上傳教材需部署 V1.0 後端；目前仍可貼 Google Drive / 網址。</div>';
    const maxMb = n(state.uploadConfig.maxMb || 20);
    return `<label id="editContentFileGroup" class="field-group field-group--wide"><span>或直接上傳檔案</span><input id="editContentFile" type="file"><small>PDF 或下載檔可直接選檔；單檔最多 ${maxMb} MB。母課程與子課程使用同一套流程。</small></label>`;
  }

  function openContentEditor(content, lessonId = '', directPackageId = '') {
    state.selectedAdminContentFile = null;
    content = content || { lessonId, type: 'VIDEO', title: '', url: '', text: '', sort: (findCatalogLesson(lessonId)?.contents || []).length + 1, enabled: true };
    showAdminEditor(content.id ? '編輯教材' : '新增教材', `<form id="adminEditForm" class="admin-form" data-admin-form="content"><input type="hidden" id="editId" value="${escapeHtml(content.id || '')}"><input type="hidden" id="editLessonId" value="${escapeHtml(content.lessonId || lessonId || '')}"><input type="hidden" id="editDirectPackageId" value="${escapeHtml(directPackageId || '')}"><div class="form-grid"><label class="field-group"><span>教材類型</span><select id="editType"><option value="VIDEO" ${content.type === 'VIDEO' ? 'selected' : ''}>YouTube影片</option><option value="PDF" ${content.type === 'PDF' ? 'selected' : ''}>PDF（網站內閱讀）</option><option value="FILE" ${content.type === 'FILE' ? 'selected' : ''}>電子範本／下載檔</option><option value="TEXT" ${content.type === 'TEXT' ? 'selected' : ''}>文字</option></select></label>${field('排序', 'editSort', content.sort || 1, 'number', 'min="1" required')}${field('教材標題', 'editTitle', content.title, 'text', 'required')}<label class="field-group"><span>啟用</span><select id="editEnabled">${yesNoSelect(content.enabled)}</select></label><label class="field-group field-group--wide"><span>影片／PDF／下載檔網址</span><input id="editUrl" type="url" value="${escapeHtml(content.url || '')}" placeholder="https://..."></label><label class="field-group field-group--wide"><span>文字教材內容</span><textarea id="editText">${escapeHtml(content.text || '')}</textarea></label>${contentUploadEditorHtml()}</div><p class="form-hint">PDF／檔案可貼網址或直接上傳。</p><div class="form-actions"><button id="testContentLinkButton" class="secondary-button" type="button">測試連結</button><button class="secondary-button" type="button" data-cancel-editor>取消</button><button class="primary-button" type="submit">儲存</button></div></form>`);
    bindEditorForm();
    const fileInput = $('editContentFile'), fileGroup = $('editContentFileGroup'), typeInput = $('editType');
    const refreshFileInput = () => { if (fileGroup) fileGroup.hidden = !['PDF','FILE'].includes(typeInput?.value || ''); };
    if (typeInput) { typeInput.addEventListener('change', refreshFileInput); refreshFileInput(); }
    if (fileInput) fileInput.onchange = () => {
      const file = fileInput.files?.[0] || null; state.selectedAdminContentFile = file;
      if (!file) return;
      const maxBytes = n(state.uploadConfig.maxMb || 20) * 1024 * 1024;
      if (file.size > maxBytes) { state.selectedAdminContentFile = null; fileInput.value=''; showToast(`檔案不可超過 ${state.uploadConfig.maxMb || 20} MB`); return; }
      if (typeInput?.value === 'PDF' && !/\.pdf$/i.test(file.name)) { state.selectedAdminContentFile = null; fileInput.value=''; showToast('PDF 教材請選擇 .pdf 檔案'); }
    };
    $('testContentLinkButton').onclick = () => {
      const type = $('editType').value, url = clean($('editUrl').value);
      if (type === 'TEXT') { showToast('文字教材不需要連結'); return; }
      if (!/^https?:\/\//i.test(url)) { showToast('請先輸入有效網址'); return; }
      if (type === 'VIDEO' && !youtubeId(url)) { showToast('YouTube 網址格式不正確'); return; }
      if (type === 'PDF') { showToast('請儲存後預覽 PDF。'); return; }
      if (type === 'FILE') {
        const a = document.createElement('a');
        a.href = directDownloadUrl(url);
        a.download = '';
        a.rel = 'noopener';
        a.style.display = 'none';
        document.body.appendChild(a);
        a.click();
        a.remove();
        return;
      }
      window.open(url, '_blank', 'noopener');
    };
  }

  function openAssignmentEditor(pkg) {
    if (!pkg) return;
    const active = catalogAssignments().filter(a => a.packageId === pkg.id && a.enabled !== false);
    const activeIds = new Set(active.map(a => a.employeeId));
    const learnerMap = new Map(catalogLearners().map(l => [l.employeeId, l]));
    const assignedRows = active.map(a => {
      const learner = learnerMap.get(a.employeeId) || { name: a.employeeId, store: '' };
      return `<div class="assignment-row"><span><strong>${escapeHtml(learner.name)}｜${escapeHtml(a.employeeId)}</strong><small>${escapeHtml(learner.store || '')}${a.dueAt ? `｜截止 ${escapeHtml(a.dueAt)}` : ''}</small></span><button class="mini-button mini-button--danger" type="button" data-disable-assignment="${escapeHtml(a.id)}" data-employee-id="${escapeHtml(a.employeeId)}">取消指派</button></div>`;
    }).join('');
    showAdminEditor(`批次指派｜${pkg.title}`, `<form id="adminEditForm" class="admin-form" data-admin-form="assignment"><input type="hidden" id="editPackageId" value="${escapeHtml(pkg.id)}"><div class="v1-assignment-tools"><strong>快速勾選</strong><div class="v1-assignment-buttons"><button type="button" class="mini-button" data-pick="all">全部</button><button type="button" class="mini-button" data-pick="門市">全部門市</button><button type="button" class="mini-button" data-pick="儲備幹部">全部儲備幹部</button><button type="button" class="mini-button" data-pick="clear">清除勾選</button></div></div><label class="field-group"><span>搜尋指派對象</span><input id="assignmentSearch" type="search" placeholder="輸入帳號、姓名或店別"></label><div id="assignmentSearchResult" class="v1-search-result"></div><label class="field-group"><span>選擇要新增／重新啟用的帳號</span><div class="learner-checklist">${catalogLearners().map(l => `<label class="learner-check"><input type="checkbox" name="assignLearner" value="${escapeHtml(l.employeeId)}" ${activeIds.has(l.employeeId) ? 'checked' : ''}><span><strong>${escapeHtml(l.name)}｜${escapeHtml(l.employeeId)}</strong><small>${escapeHtml(l.store)}｜${escapeHtml(l.role)}</small></span></label>`).join('')}</div></label>${field('截止日期', 'editDue', '', 'date')}<button class="primary-button" type="submit">儲存批次指派</button></form><div class="assignment-list">${assignedRows || '<div class="manage-empty">目前沒有指派帳號</div>'}</div>`);
    bindEditorForm();
    const search = $('assignmentSearch');
    const filter = () => {
      const q = normalize(search.value); let shown = 0;
      document.querySelectorAll('.learner-check').forEach(row => { const hit = !q || normalize(row.textContent).includes(q); row.hidden = !hit; if (hit) shown++; });
      $('assignmentSearchResult').textContent = q ? `找到 ${shown} 筆` : `共 ${catalogLearners().length} 筆可指派帳號`;
    };
    search.oninput = filter; filter();
    document.querySelectorAll('[data-pick]').forEach(button => button.onclick = () => {
      const mode = button.dataset.pick;
      document.querySelectorAll('input[name="assignLearner"]').forEach(input => {
        const learner = learnerMap.get(input.value);
        input.checked = mode === 'all' ? true : mode === 'clear' ? false : learner?.role === mode;
      });
    });
    document.querySelectorAll('[data-disable-assignment]').forEach(button => button.onclick = async () => {
      setButtonBusy(button, true);
      try {
        await saveAdminAction('saveAssignment', { id: button.dataset.disableAssignment, employeeId: button.dataset.employeeId, packageId: pkg.id, enabled: false });
        closeAdminEditor(); openAssignmentEditor(findCatalogPackage(pkg.id)); showToast('已取消指派');
      } catch (error) { setButtonBusy(button, false); showToast(error.message || '操作失敗'); }
    });
  }

  function boolValue(id) { return $(id)?.value === 'true'; }
  function optionalNumber(id) { const value = clean($(id)?.value); return value === '' ? null : Number(value); }

  function applyAdminFastWrite(data) {
    if (!data?.fastWrite || !state.adminCatalog) return false;
    const catalog = state.adminCatalog;
    catalog.packages = Array.isArray(catalog.packages) ? catalog.packages : [];
    catalog.assignments = Array.isArray(catalog.assignments) ? catalog.assignments : [];
    catalog.learners = Array.isArray(catalog.learners) ? catalog.learners : [];

    if (data.removedPackageId) {
      const id = clean(data.removedPackageId);
      catalog.packages = catalog.packages.filter(pkg => clean(pkg.id) !== id);
      catalog.assignments = catalog.assignments.filter(row => clean(row.packageId) !== id);
      state.manageOpenPackages.delete(id);
    }

    if (data.package?.id) {
      const incoming = data.package;
      const index = catalog.packages.findIndex(pkg => clean(pkg.id) === clean(incoming.id));
      if (index >= 0) catalog.packages[index] = incoming;
      else catalog.packages.push(incoming);
      catalog.packages.sort((a,b) => n(a.sort) - n(b.sort));
    }

    if (Array.isArray(data.assignmentsForPackage)) {
      const packageId = clean(data.packageId);
      catalog.assignments = catalog.assignments
        .filter(row => clean(row.packageId) !== packageId)
        .concat(data.assignmentsForPackage);
    }

    state.adminCatalog = catalog;
    state.adminCatalogLoaded = data.refreshCatalog ? false : true;
    if (data.refreshCatalog) state.adminCatalogLoading = null;
    return true;
  }

  async function saveAdminAction(action, payload) {
    const timeout = action === 'saveContent' && payload?.fileBase64 ? 90000 : ['moveContentsToLesson','reuseContents','copyLesson','copyPackage'].includes(action) ? 120000 : 15000;
    const data = await api(action, payload, state.token, { timeout });
    if (data?.catalog) {
      state.adminCatalog = data.catalog;
      state.adminCatalogLoaded = true;
    } else {
      applyAdminFastWrite(data);
    }
    if (Array.isArray(data?.overview)) { state.adminOverview = data.overview; state.overviewDirty = false; }
    else state.overviewDirty = true;
    if (data?.user) state.user = data.user;
    renderAdminManage();
    return data;
  }

  async function submitAdminEditor(event) {
    event.preventDefault();
    const form = event.currentTarget;
    const kind = form.dataset.adminForm;
    const button = form.querySelector('button[type="submit"]');
    setButtonBusy(button, true, '儲存中…');
    try {
      let action, payload;
      if (kind === 'package') {
        action = 'savePackage';
        payload = { id: $('editId').value, title: $('editTitle').value, description: $('editDescription').value, sort: Number($('editSort').value), enabled: boolValue('editEnabled'), publishState: $('editPublishState').value, completionRule: $('editCompletionRule')?.value || '所有必修子課程完成', pdfDisplayMode: $('editPdfDisplayMode')?.value || '直接展開' };
      } else if (kind === 'reuseContents') {
        action = 'reuseContents';
        const contentIds = [...document.querySelectorAll('input[name="reuseContent"]:checked')].map(x => x.value);
        const targetLessonId = $('editReuseTargetLessonId').value;
        const targetPackageId = $('editReuseTargetPackageId').value;
        if (!contentIds.length) throw new Error('請至少勾選一筆教材');
        payload = { contentIds, targetLessonId, targetPackageId };
        if (targetLessonId) {
          const lesson = findCatalogLesson(targetLessonId);
          if (lesson) { state.manageOpenPackages.add(lesson.packageId); state.manageOpenLessons.add(targetLessonId); }
        } else if (targetPackageId) state.manageOpenPackages.add(targetPackageId);
      } else if (kind === 'copyLesson') {
        action = 'copyLesson';
        payload = { sourceLessonId: $('editCopyLessonId').value, targetPackageId: $('editCopyLessonPackage').value, title: $('editCopyLessonTitle').value };
        state.manageOpenPackages.add(payload.targetPackageId);
      } else if (kind === 'copyPackage') {
        action = 'copyPackage';
        payload = { sourcePackageId: $('editCopyPackageId').value, title: $('editCopyPackageTitle').value, description: $('editCopyPackageDescription').value };
      } else if (kind === 'moveContents') {
        action = 'moveContentsToLesson';
        const sourceLessonId = $('editMoveSourceLessonId').value;
        const contentIds = clean($('editMoveContentIds').value).split(',').map(clean).filter(Boolean);
        const targetLessonId = $('editMoveTargetLessonId').value;
        if (!contentIds.length || !targetLessonId) throw new Error('請選擇教材與目標子課程');
        payload = { sourceLessonId, contentIds, targetLessonId };
        state.manageOpenPackages.add(findCatalogLesson(sourceLessonId)?.packageId || '');
        state.manageOpenLessons.add(targetLessonId);
      } else if (kind === 'convertDirect') {
        action = 'saveLesson';
        const packageId = $('editPackageId').value;
        const pkg = findCatalogPackage(packageId);
        const direct = directLesson(pkg);
        const title = clean($('editTitle').value);
        if (!direct || direct.id !== $('editId').value) throw new Error('找不到要轉換的課程教材');
        if (!title || title === '__PACKAGE_DIRECT__') throw new Error('請輸入有效的子課程名稱');
        if (normalLessons(pkg).some(x => normalize(x.title) === normalize(title))) throw new Error('已有同名子課程，請使用不同名稱');
        payload = { id: direct.id, packageId, title, sort: Number($('editSort').value), required: boolValue('editRequired'), enabled: boolValue('editEnabled'), videoPassPercent: direct.videoPassPercent ?? null, submissionMode: direct.submissionMode || '不需要', submissionNote: direct.submissionNote || '', applicabilityMode: direct.applicabilityMode || '全部適用', applicableIds: Array.isArray(direct.applicableIds) ? direct.applicableIds : [] };
        state.manageOpenPackages.add(packageId);
        state.manageOpenLessons.add(direct.id);
      } else if (kind === 'directSubmission') {
        action = 'saveLesson';
        const packageId = $('editPackageId').value;
        const pkg = findCatalogPackage(packageId);
        const direct = directLesson(pkg);
        payload = { id: direct?.id || '', packageId, title: '__PACKAGE_DIRECT__', sort: direct?.sort || 1, required: true, enabled: true, videoPassPercent: direct?.videoPassPercent ?? null, submissionMode: $('editDirectSubmissionMode').value, submissionNote: $('editDirectSubmissionNote').value, applicabilityMode: '全部適用', applicableIds: [] };
        state.manageOpenPackages.add(packageId);
      } else if (kind === 'lesson') {
        action = 'saveLesson';
        payload = { id: $('editId').value, packageId: $('editPackageId').value, title: $('editTitle').value, sort: Number($('editSort').value), required: boolValue('editRequired'), enabled: boolValue('editEnabled'), videoPassPercent: optionalNumber('editVideo'), submissionMode: $('editSubmissionMode').value, submissionNote: $('editSubmissionNote').value, submissionUnit: $('editSubmissionUnit')?.value || '整課回傳', applicabilityMode: $('editApplicabilityMode')?.value || '全部適用', applicableIds: [...document.querySelectorAll('input[name="applicableLearner"]:checked')].map(x => x.value) };
        state.manageOpenPackages.add(payload.packageId);
      } else if (kind === 'content') {
        action = 'saveContent';
        payload = { id: $('editId').value, lessonId: $('editLessonId').value, packageId: $('editDirectPackageId').value, type: $('editType').value, title: $('editTitle').value, url: $('editUrl').value, text: $('editText').value, sort: Number($('editSort').value), enabled: boolValue('editEnabled') };
        const adminFile = state.selectedAdminContentFile;
        if (adminFile) {
          if (!state.features.contentFileUploadV116) throw new Error('後端尚未啟用教材直接上傳');
          button.textContent = '上傳並儲存中…';
          payload.fileName = adminFile.name; payload.mimeType = adminFile.type || 'application/octet-stream'; payload.fileBase64 = await fileBase64(adminFile);
        }
        const lesson = findCatalogLesson(payload.lessonId);
        if (lesson) { state.manageOpenPackages.add(lesson.packageId); state.manageOpenLessons.add(lesson.id); }
        if (payload.packageId) state.manageOpenPackages.add(payload.packageId);
      } else if (kind === 'assignment') {
        action = 'saveAssignmentsBatch';
        payload = { employeeIds: [...document.querySelectorAll('input[name="assignLearner"]:checked')].map(x => x.value), packageId: $('editPackageId').value, dueAt: $('editDue').value };
      } else return;
      saveFoldState();
      const data = await saveAdminAction(action, payload);
      if (kind === 'content' && payload.packageId) {
        const direct = directLesson(findCatalogPackage(payload.packageId));
        if (direct) state.manageOpenLessons.add(direct.id);
        renderAdminManage();
      }
      closeAdminEditor();
      saveFoldState();
      if (kind === 'copyLesson' && data?.createdLessonId) {
        const copiedLesson = findCatalogLesson(data.createdLessonId);
        if (copiedLesson) { state.manageOpenPackages.add(copiedLesson.packageId); state.manageOpenLessons.add(copiedLesson.id); saveFoldState(); renderAdminManage(); openLessonEditor(copiedLesson); }
        showToast(data?.message || '子課程已複製');
        return;
      }
      if (kind === 'copyPackage' && data?.createdPackageId) {
        const copiedPackage = findCatalogPackage(data.createdPackageId);
        if (copiedPackage) { state.manageOpenPackages.add(copiedPackage.id); saveFoldState(); renderAdminManage(); openPackageEditor(copiedPackage); }
        showToast(data?.message || '課程已複製');
        return;
      }
      showToast(data?.message || '已儲存');
    } catch (error) {
      setButtonBusy(button, false);
      showToast(error.message || '儲存失敗');
    }
  }

  async function changePublishState(id, publishState, button) {
    const pkg = findCatalogPackage(id);
    if (!pkg) return;
    if (publishState === '已發布') {
      const errors = validateCatalogPackage(pkg);
      if (errors.length) { showToast(errors[0]); return; }
    }
    setButtonBusy(button, true);
    try { const data = await saveAdminAction('setPackageState', { id, publishState }); showToast(data.message || '已更新'); }
    catch (error) { setButtonBusy(button, false); showToast(error.message || '操作失敗'); }
  }

  async function safeDeletePackage(id, button) {
    const pkg = findCatalogPackage(id);
    if (!pkg || !confirm(`確定處理「${pkg.title}」？\n有學習或指派紀錄時會安全封存，不會破壞歷史資料。`)) return;
    setButtonBusy(button, true);
    try { const data = await saveAdminAction('deletePackage', { id }); showToast(data.message || '已處理'); }
    catch (error) { setButtonBusy(button, false); showToast(error.message || '操作失敗'); }
  }

  async function safeDeleteLesson(id, button) {
    const lesson = findCatalogLesson(id);
    if (!lesson || !confirm(`確定刪除子課程「${lesson.title}」？\n已有學習紀錄時會改為停用。`)) return;
    setButtonBusy(button, true);
    try { const data = await saveAdminAction('deleteLesson', { id }); showToast(data.message || '已處理'); }
    catch (error) { setButtonBusy(button, false); showToast(error.message || '操作失敗'); }
  }

  async function safeDeleteContent(id, button) {
    const content = findCatalogContent(id);
    if (!content || !confirm(`確定刪除教材「${content.title}」？\n已有觀看／閱讀紀錄時會改為停用。`)) return;
    setButtonBusy(button, true);
    try { const data = await saveAdminAction('deleteContent', { id }); showToast(data.message || '已處理'); }
    catch (error) { setButtonBusy(button, false); showToast(error.message || '操作失敗'); }
  }

  async function moveItem(action, id, direction, button) {
    setButtonBusy(button, true);
    try { const data = await saveAdminAction(action, { id, direction }); showToast(data.message || '排序已更新'); }
    catch (error) { setButtonBusy(button, false); showToast(error.message || '排序失敗'); }
  }

  async function forceCompletePackage(button) {
    const employeeId = button.dataset.employeeId;
    const packageId = button.dataset.packageId;
    if (!confirm('確定強制將此帳號的整門課程記錄為完成？\n\n系統不會偽造影片觀看秒數或作業附件。')) return;
    const reason = prompt('完成備註', '教育中心人工確認');
    if (reason === null) return;
    setButtonBusy(button, true);
    try {
      const data = await api('forceCompletePackage', { employeeId, packageId, reason });
      if (Array.isArray(data.overview)) state.adminOverview = data.overview;
      else if (Array.isArray(data.packages)) {
        const person = state.adminOverview.find(p => p.employeeId === data.employeeId);
        if (person) person.packages = data.packages;
      }
      state.overviewDirty = false;
      renderAdmin();
      showToast(data.message || '已強制通過');
    } catch (error) { setButtonBusy(button, false); showToast(error.message || '操作失敗'); }
  }

  function loadXlsx() {
    if (window.XLSX?.utils) return Promise.resolve(window.XLSX);
    if (state.xlsxPromise) return state.xlsxPromise;
    state.xlsxPromise = new Promise((resolve, reject) => {
      const script = document.createElement('script'); script.src = XLSX_URL; script.async = true;
      script.onload = () => window.XLSX?.utils ? resolve(window.XLSX) : reject(new Error('Excel 匯出元件載入失敗'));
      script.onerror = () => reject(new Error('Excel 匯出元件載入失敗'));
      document.head.appendChild(script);
    });
    return state.xlsxPromise;
  }

  async function exportProgress() {
    try {
      const rows = await api('exportProgress');
      if (!Array.isArray(rows) || !rows.length) { showToast('目前沒有可匯出的紀錄'); return; }
      const headers = ['姓名', '人員工號', '課程名稱', '課程報名日期', '課程狀態', '課程完成日期'];
      const XLSX = await loadXlsx();
      const matrix = [headers, ...rows.map(row => headers.map(header => row?.[header] ?? ''))];
      const sheet = XLSX.utils.aoa_to_sheet(matrix);
      sheet['!cols'] = [{wch:14},{wch:16},{wch:30},{wch:18},{wch:14},{wch:20}];
      const book = XLSX.utils.book_new();
      XLSX.utils.book_append_sheet(book, sheet, '訓練紀錄');
      XLSX.writeFile(book, `training_records_${new Date().toISOString().slice(0,10)}.xlsx`);
    } catch (error) { showToast(error.message || 'Excel 匯出失敗'); }
  }

  function ensureSubmissionTab() {
    const nav = $('adminDashboard')?.querySelector(':scope > .tab-bar');
    if (!nav) return;
    let button = nav.querySelector('[data-admin-tab="submissions"]');
    if (state.user?.roleKey !== 'admin' || !state.features.submissions) { button?.remove(); $('adminSubmissionPanel')?.remove(); return; }
    if (!button) {
      button = document.createElement('button');
      button.className = 'tab-button'; button.type = 'button'; button.dataset.adminTab = 'submissions'; button.textContent = '作業回傳';
      const manage = nav.querySelector('[data-admin-tab="manage"]');
      nav.insertBefore(button, manage || null);
      button.onclick = () => setAdminTab('submissions');
    }
    if (!$('adminSubmissionPanel')) {
      const panel = document.createElement('section'); panel.id = 'adminSubmissionPanel'; panel.className = 'tab-panel'; panel.hidden = true;
      panel.innerHTML = '<div class="panel-heading"><div><h2>作業回傳</h2></div></div><div id="submissionAdminBody"></div>';
      $('adminDashboard').appendChild(panel);
    }
  }

  async function loadAdminSubmissions(force = false) {
    const body = $('submissionAdminBody');
    if (!force && state.adminSubmissionsLoadedAt && Date.now() - state.adminSubmissionsLoadedAt < 30000) {
      renderAdminSubmissions();
      return;
    }
    if (body) body.innerHTML = '<div class="empty-state"><h3>載入作業資料中…</h3></div>';
    try {
      const data = await api('adminSubmissions');
       if (state.features.perMaterialSubmissionV1) {
         const material = await api('adminMaterialSubmissions');
         data.items = [...(data.items || []), ...(material.items || []).map(x => ({...x,materialSubmission:true}))];
       }
      state.adminSubmissions = data;
      state.adminSubmissionsLoadedAt = Date.now();
      state.uploadConfig = { ...state.uploadConfig, ...(data.config || {}) };
      renderAdminSubmissions();
    } catch (error) { if (body) body.innerHTML = `<div class="empty-state"><h3>${escapeHtml(error.message || '無法載入')}</h3></div>`; }
  }

  function renderAdminSubmissions() {
    const body = $('submissionAdminBody'); if (!body) return;
    const items = state.adminSubmissions.items || [];
    const currentItems = items.filter(x => !x.materialSubmission || x.isCurrent !== false);
    const counts = { pending: currentItems.filter(x => x.status === '待審核').length, rejected: currentItems.filter(x => x.status === '已退件').length, approved: currentItems.filter(x => x.status === '已通過').length };
    const areas = [...new Set(items.map(x => clean(x.area)).filter(Boolean))].sort((a,b) => a.localeCompare(b, 'zh-Hant', { numeric: true }));
    if (state.adminSubmissionArea && !areas.includes(state.adminSubmissionArea)) state.adminSubmissionArea = '';
    const areaOptions = areas.map(area => `<option value="${escapeHtml(area)}" ${area === state.adminSubmissionArea ? 'selected' : ''}>${escapeHtml(area)}</option>`).join('');
    body.innerHTML = `<div class="summary-grid"><article class="summary-card"><span>待審核</span><strong>${counts.pending}</strong></article><article class="summary-card"><span>已退件</span><strong>${counts.rejected}</strong></article><article class="summary-card"><span>已通過</span><strong>${counts.approved}</strong></article></div><div class="v1-sub-toolbar"><input id="submissionSearch" type="search" value="${escapeHtml(state.adminSubmissionSearch)}" placeholder="搜尋帳號、姓名、區域、店別、課程或子課程"><select id="submissionAreaFilter"><option value="">全部區域</option>${areaOptions}</select><select id="submissionFilter"><option value="" ${!state.adminSubmissionStatus ? 'selected' : ''}>全部狀態</option><option value="待審核" ${state.adminSubmissionStatus === '待審核' ? 'selected' : ''}>待審核</option><option value="已退件" ${state.adminSubmissionStatus === '已退件' ? 'selected' : ''}>已退件</option><option value="已通過" ${state.adminSubmissionStatus === '已通過' ? 'selected' : ''}>已通過</option><option value="未送審" ${state.adminSubmissionStatus === '未送審' ? 'selected' : ''}>未送審</option></select>${state.adminSubmissions.rootFolderUrl ? `<a class="secondary-button primary-button--fit" href="${escapeHtml(state.adminSubmissions.rootFolderUrl)}" target="_blank" rel="noopener">開啟回傳資料夾</a>` : ''}</div><div id="submissionAdminList" class="v1-sub-list"></div>`;
    $('submissionSearch').oninput = event => { state.adminSubmissionSearch = event.currentTarget.value; renderAdminSubmissionList(); };
    $('submissionAreaFilter').onchange = event => { state.adminSubmissionArea = event.currentTarget.value; renderAdminSubmissionList(); };
    $('submissionFilter').onchange = event => { state.adminSubmissionStatus = event.currentTarget.value; renderAdminSubmissionList(); };
    renderAdminSubmissionList();
  }

  function submissionStatusClass(status) {
    return status === '已通過' ? 'tag--success' : status === '待審核' ? 'tag--warning' : status === '已退件' ? 'tag--danger' : 'tag--muted';
  }

  function formatBytes(bytes) {
    const size = n(bytes);
    if (size < 1024) return `${size} B`;
    if (size < 1048576) return `${(size / 1024).toFixed(1)} KB`;
    return `${(size / 1048576).toFixed(1)} MB`;
  }

  function renderAdminSubmissionList() {
    const host = $('submissionAdminList'); if (!host) return;
    const q = normalize(state.adminSubmissionSearch), filter = state.adminSubmissionStatus || '', area = state.adminSubmissionArea || '';
    const items = (state.adminSubmissions.items || []).filter(x => (!filter || x.status === filter) && (!area || clean(x.area) === area) && (!q || normalize(`${x.employeeId} ${x.name} ${x.area} ${x.store} ${x.courseTitle} ${x.lessonTitle} ${x.contentTitle||''}`).includes(q)));
    const renderItem = x => {
      const location = [clean(x.area), clean(x.store)].filter(Boolean).join('｜');
      const reviewActions = x.isCurrent === false ? '' : x.status === '待審核'
        ? `<div class="v1-review-actions"><button class="primary-button primary-button--fit" type="button" data-review-approve="${escapeHtml(x.id)}" data-review-from="待審核">通過</button><button class="secondary-button primary-button--fit" type="button" data-review-reject="${escapeHtml(x.id)}" data-review-from="待審核">退件</button></div>`
        : x.status === '已通過'
          ? `<div class="v1-review-actions"><button class="secondary-button primary-button--fit" type="button" data-review-reject="${escapeHtml(x.id)}" data-review-from="已通過">更正為退件</button></div>`
          : '';
      return `<article class="card v1-sub-admin-card"><div class="v1-sub-card-head"><div><strong>${escapeHtml(x.name || x.employeeId)}｜${escapeHtml(x.employeeId)}</strong><p class="package-meta">${escapeHtml(location || '未設定區域／店別')}｜${escapeHtml(x.courseTitle)} → ${escapeHtml(x.lessonTitle === '__PACKAGE_DIRECT__' ? '課程回傳' : x.lessonTitle)}${x.contentTitle ? ` → ${escapeHtml(x.contentTitle)}` : ''}}</p></div><span class="tag ${submissionStatusClass(x.status)}">${escapeHtml(x.status)}</span></div><div class="v1-sub-meta"><span>V${String(Math.max(1,n(x.version))).padStart(2,'0')}</span><span>送出：${escapeHtml(x.submittedAt || '—')}</span><span>審核：${escapeHtml(x.reviewedAt || '—')}</span></div>${x.rejectReason ? `<div class="v1-reject-note"><strong>退件原因：</strong>${escapeHtml(x.rejectReason)}</div>` : ''}<div class="v1-file-grid">${(x.files || []).map(file => `<a class="v1-file-link" href="${escapeHtml(file.url)}" target="_blank" rel="noopener">${escapeHtml(file.name)} <small>${formatBytes(file.size)}</small></a>`).join('') || '<span class="package-meta">尚無附件</span>'}</div>${reviewActions}</article>`;
    };
    const groups = new Map();
    items.forEach(item=>{
      const key=item.materialSubmission?JSON.stringify([item.employeeId,item.lessonId]):'legacy-'+item.id;
      if(!groups.has(key))groups.set(key,[]);
      groups.get(key).push(item);
    });
    host.innerHTML=groups.size?[...groups.values()].map(group=>{
      const first=group[0];
      if(!first.materialSubmission)return renderItem(first);
      const current=group.filter(x=>x.isCurrent!==false),history=group.filter(x=>x.isCurrent===false);
      return '<section class="tracking-material-group"><div class="tracking-material-group-heading"><strong>'+escapeHtml(first.name||first.employeeId)+'｜'+escapeHtml(first.employeeId)+'｜'+escapeHtml(first.lessonTitle)+'</strong>'+trackingMaterialCountHtml(first.materialSummary)+'</div>'+
        current.map(renderItem).join('')+
        (history.length?'<details class="tracking-material-history"><summary>查看歷史版本（'+history.length+' 筆，不列入目前繳交份數）</summary>'+history.map(renderItem).join('')+'</details>':'')+'</section>';
    }).join(''):'<div class="empty-state"><h3>查無作業回傳</h3><p>目前搜尋、區域與狀態條件沒有符合資料。</p></div>';
    host.querySelectorAll('[data-review-approve]').forEach(button => button.onclick = () => reviewSubmission(button.dataset.reviewApprove, 'approve', button, button.dataset.reviewFrom));
    host.querySelectorAll('[data-review-reject]').forEach(button => button.onclick = () => reviewSubmission(button.dataset.reviewReject, 'reject', button, button.dataset.reviewFrom));
  }

  async function reviewSubmission(id, decision, button, fromStatus = '') {
    const current = clean(fromStatus) || clean((state.adminSubmissions.items || []).find(x => x.id === id)?.status);
    let reason = '';
    if (decision === 'reject') {
      reason = prompt(current === '已通過' ? '請輸入更正為退件的原因（必填）' : '請輸入退件原因（必填）', '') ?? '';
      if (!reason.trim()) return;
      if (current === '已通過' && !confirm('確定撤銷這份作業的「已通過」狀態並改為「已退件」？\n\n若這次通過曾讓子課程完成，後端會重新判定該學習狀態。')) return;
    } else if (!confirm('確定將這份作業設為「已通過」？')) return;
    setButtonBusy(button, true);
    try {
      const isMaterial = !!(state.adminSubmissions.items||[]).find(x=>x.id===id)?.materialSubmission;
       const data = await api(isMaterial?'reviewMaterialSubmission':'reviewSubmission', { id, decision, reason, previousStatus: current }, state.token, { retry: false, timeout: MUTATION_TIMEOUT_MS });
      if (data?.updated?.id) {
        const items = Array.isArray(state.adminSubmissions.items) ? state.adminSubmissions.items : [];
        const index = items.findIndex(item => clean(item.id) === clean(data.updated.id));
        if (index >= 0) items[index] = { ...items[index], ...data.updated };
        else items.unshift({...data.updated,materialSubmission:isMaterial});
        state.adminSubmissions.items = items;
      } else if (Array.isArray(data?.items)) {
        state.adminSubmissions = data;
      }
      state.adminSubmissionsLoadedAt = Date.now();
      state.overviewDirty = true;
      state.adminTrackingDetailInflight.clear();
      if (isMaterial && state.features.materialTrackingV2) await loadAdminSubmissions(true);
      else renderAdminSubmissions();
      showToast(data?.message || '審核完成');
      ensureAdminOverview(true).catch(() => {});
    } catch (error) {
      if (isTransientReadError(error)) {
        showToast('審核結果確認中…');
        loadAdminSubmissions(true).catch(() => {});
      } else showToast(error.message || '審核失敗');
    } finally { setButtonBusy(button, false); }
  }


  // Each OJT assignment is a compact toolbar within its existing document card.
  function renderPerMaterialStudentSubmission(lesson) {
    const card = document.querySelector('[data-student-submission]');
    const host = $('lessonContent');
    const data = state.activeSubmission;
    if (!card || !host || !data) return;
    const items = data.items || [], config = data.config || {};
    const expanded = new Set([...host.querySelectorAll('[data-material-detail]:not([hidden])')]
      .map(el => el.closest('[data-material-row]')?.dataset.materialRow).filter(Boolean));
    host.querySelectorAll('[data-material-row]').forEach(row => row.remove());
    card.classList.add('v1-student-submission--compact');
    card.innerHTML = '<div class="v1-material-progress-note">作業審核進度：<strong>' +
      Number(data.approvedCount || 0) + ' / ' + Number(data.total || items.length) + '</strong> 份通過</div>' +
      items.map(item => {
        const id = escapeHtml(item.contentId);
        const status = item.latest?.status || '未上傳';
        const files = item.latest?.files || [];
        const rejected = status === '已退件';
        const unlocked = status !== '待審核' && status !== '已通過';
        const detailAvailable = !!(files.length || item.latest?.rejectReason);
        const fileCount = files.length ? files.length + ' 個附件' : '尚無附件';
        const actionName = status === '未送審' ? '加傳附件' : rejected ? '重新上傳' : '上傳作業';
        const pick = unlocked ?
          '<button type="button" class="mini-button v1-material-primary-action" data-material-pick="' + id + '">' + actionName + '</button>' +
          '<input type="file" data-material-file="' + id + '" accept="' + escapeHtml((config.allowedExtensions || []).map(x => '.' + x).join(',')) + '" hidden>' : '';
        const send = status === '未送審' && files.length ?
          '<button type="button" class="mini-button v1-material-send" data-material-send="' + id + '">送出審核</button>' : '';
        const inspect = detailAvailable ?
          '<button type="button" class="mini-button v1-material-inspect" data-material-toggle="' + id +
          '" aria-expanded="' + (expanded.has(item.contentId) ? 'true' : 'false') + '">' +
          (rejected ? '查看退件原因' : '查看附件 ' + files.length) + '</button>' : '';
        const details = detailAvailable ?
          '<div class="v1-material-detail" data-material-detail ' + (expanded.has(item.contentId) ? '' : 'hidden') + '>' +
          (item.latest?.rejectReason ? '<p class="v1-reject-note"><strong>退件原因：</strong>' + escapeHtml(item.latest.rejectReason) + '</p>' : '') +
          files.map(file => '<div class="v1-material-file"><span>' + escapeHtml(file.name) + ' <small>' + formatBytes(file.size) + '</small></span>' +
            (status === '未送審' ? '<button type="button" class="mini-button mini-button--danger" data-material-remove="' +
              id + '" data-file-id="' + escapeHtml(file.id) + '">刪除</button>' : '') + '</div>').join('') + '</div>' : '';
        return '<div class="v1-material-submission" data-material-row="' + id + '">' +
          '<strong class="v1-material-fallback-title" data-material-fallback-name hidden>' + escapeHtml(item.title) + '</strong>' +
          '<div class="v1-material-bar"><span class="tag ' + submissionStatusClass(status) + '">' + escapeHtml(status) + '</span>' +
          '<small class="v1-material-file-count">' + escapeHtml(fileCount) + '</small>' +
          '<div class="v1-material-actions">' + inspect + pick + send + '</div></div>' + details + '</div>';
      }).join('');
    if (data.mode === '必繳審核' && lesson.status !== 'complete') {
      const complete = $('completeLessonButton');
      if (complete) {
        const passed = items.length > 0 && items.every(item => item.latest?.status === '已通過');
        complete.disabled = !passed;
        complete.textContent = passed ? '完成此子課程' : '尚有教材作業未審核通過';
      }
    }
    card.querySelectorAll('[data-material-row]').forEach(row => {
      const id = CSS.escape(row.dataset.materialRow);
      const target = host.querySelector('[data-file-content-id="' + id + '"], [data-media-block][data-content-id="' + id + '"]');
      if (target) { row.classList.add('v1-material-submission--inline'); target.appendChild(row); }
      else { const fallback = row.querySelector('[data-material-fallback-name]'); if (fallback) fallback.hidden = false; }
    });
    host.querySelectorAll('[data-material-toggle]').forEach(button => button.onclick = () => {
      const detail = button.closest('[data-material-row]')?.querySelector('[data-material-detail]');
      if (!detail) return;
      detail.hidden = !detail.hidden;
      button.setAttribute('aria-expanded', String(!detail.hidden));
    });
    host.querySelectorAll('[data-material-pick]').forEach(button => {
      const row = button.closest('[data-material-row]');
      const input = row?.querySelector('[data-material-file]');
      if (!input) return;
      button.onclick = () => input.click();
      input.onchange = async () => {
        const file = input.files?.[0];
        if (!file) return;
        const extension = (file.name.split('.').pop() || '').toLowerCase();
        const allowed = (config.allowedExtensions || []).map(x => String(x).toLowerCase());
        if (!file.size || file.size > Number(config.maxMb || 20) * 1048576 ||
            (allowed.length && !allowed.includes(extension))) {
          showToast('檔案格式不支援或超過 ' + Number(config.maxMb || 20) + ' MB 限制');
          input.value = ''; return;
        }
        setButtonBusy(button, true, '上傳中…');
        try {
          const result = await api('uploadMaterialSubmission', {
            lessonId: lesson.id, contentId: row.dataset.materialRow, fileName: file.name,
            mimeType: file.type || 'application/octet-stream', fileBase64: await fileBase64(file)
          }, state.token, { retry: false, timeout: 120000 });
          state.activeSubmission = cacheStudentSubmission(lesson.id, result);
          renderStudentSubmission();
          showToast('附件已上傳，請再按「送出審核」');
        } catch (error) {
          showToast(error.message || '上傳失敗');
          if (button.isConnected) setButtonBusy(button, false);
          input.value = '';
        }
      };
    });
    host.querySelectorAll('[data-material-send]').forEach(button => button.onclick = async () => {
      if (!confirm('確定只送出這份教材作業供教育中心審核？')) return;
      setButtonBusy(button, true, '送審中…');
      try {
        const result = await api('submitMaterialSubmission', {
          lessonId: lesson.id, contentId: button.dataset.materialSend
        }, state.token, { retry: false, timeout: 30000 });
        state.activeSubmission = cacheStudentSubmission(lesson.id, result);
        renderStudentSubmission();
        showToast('這份教材已送出審核');
      } catch (error) { showToast(error.message || '送審失敗'); if (button.isConnected) setButtonBusy(button, false); }
    });
    host.querySelectorAll('[data-material-remove]').forEach(button => button.onclick = async () => {
      if (!confirm('確定刪除這份尚未送審的附件？')) return;
      setButtonBusy(button, true, '刪除中…');
      try {
        const result = await api('removeMaterialSubmissionFile', {
          lessonId: lesson.id, contentId: button.dataset.materialRemove, fileId: button.dataset.fileId
        }, state.token, { retry: false, timeout: MUTATION_TIMEOUT_MS });
        state.activeSubmission = cacheStudentSubmission(lesson.id, result);
        renderStudentSubmission();
        showToast('附件已刪除');
      } catch (error) { showToast(error.message || '刪除失敗'); if (button.isConnected) setButtonBusy(button, false); }
    });
  }

  function renderStudentSubmissionShell(lesson) {
    const host = $('lessonContent'); if (!host) return;
    let card = host.querySelector('[data-student-submission]');
    if (!card) { card = document.createElement('article'); card.className = 'content-block v1-student-submission'; card.dataset.studentSubmission = '1'; host.appendChild(card); }
    card.innerHTML = '<h3>作業／附件回傳</h3><div class="loading-list">載入作業狀態…</div>';
  }


  async function clearForceCompletePackage(button) {
    const employeeId = button.dataset.employeeId, packageId = button.dataset.packageId;
    if (!confirm('確定取消教育中心強制通過？取消後會恢復依實際子課程進度判定。')) return;
    setButtonBusy(button, true, '處理中…');
    try {
      const data = await api('clearForceCompletePackage', { employeeId, packageId });
      if (Array.isArray(data.overview)) state.adminOverview = data.overview;
      else if (Array.isArray(data.packages)) {
        const person = state.adminOverview.find(p => clean(p.employeeId) === clean(data.employeeId || employeeId));
        if (person) person.packages = data.packages;
      }
      state.overviewDirty = false;
      showToast(data.message || '已取消強制通過');
      renderAdmin();
    } catch (error) { showToast(error.message || '操作失敗'); setButtonBusy(button, false); }
  }

  function cacheStudentSubmission(lessonId, data) {
    if (!lessonId || !data) return data;
    state.submissionCache.set(lessonId, { data, savedAt: Date.now() });
    return data;
  }

  function cachedStudentSubmission(lessonId) {
    const entry = state.submissionCache.get(lessonId);
    if (!entry) return null;
    if (Date.now() - entry.savedAt > SUBMISSION_CACHE_MS) { state.submissionCache.delete(lessonId); return null; }
    const current = activeLesson().lesson;
    const expectedMaterial = current?.id === lessonId && current.submissionUnit === '逐教材回傳' && state.features.perMaterialSubmissionV1;
    if (expectedMaterial !== (entry.data?.unit === '逐教材回傳')) { state.submissionCache.delete(lessonId); return null; }
    return entry.data;
  }

  function requestStudentSubmission(lessonId, force = false) {
    if (!force) {
      const cached = cachedStudentSubmission(lessonId);
      if (cached) return Promise.resolve(cached);
      const inflight = state.submissionInflight.get(lessonId);
      if (inflight) return inflight;
    }
    const current = activeLesson().lesson;
    const perMaterial = current?.id === lessonId && current.submissionUnit === '逐教材回傳' && state.features.perMaterialSubmissionV1;
    const task = api(perMaterial ? 'getMaterialSubmissions' : 'getSubmission', { lessonId })
      .then(data => cacheStudentSubmission(lessonId, data))
      .finally(() => state.submissionInflight.delete(lessonId));
    state.submissionInflight.set(lessonId, task);
    return task;
  }

  async function loadStudentSubmission(lessonId, force = false) {
    try {
      const cached = !force ? cachedStudentSubmission(lessonId) : null;
      if (cached && state.activeLessonId === lessonId) {
        state.activeSubmission = cached;
        state.uploadConfig = { ...state.uploadConfig, ...(cached.config || {}) };
        renderStudentSubmission();
        return;
      }
      const data = await requestStudentSubmission(lessonId, force);
      if (state.activeLessonId !== lessonId) return;
      state.activeSubmission = data;
      state.uploadConfig = { ...state.uploadConfig, ...(data.config || {}) };
      renderStudentSubmission();
      if (data?.latest?.status === '已通過') ensureStudentPackages(true).catch(() => {});
    } catch (error) { showToast(error.message || '無法載入作業狀態'); }
  }

  function renderStudentSubmission() {
    const { lesson } = activeLesson();
    if (lesson?.submissionUnit === '逐教材回傳' && state.features.perMaterialSubmissionV1) {
      renderPerMaterialStudentSubmission(lesson);
      return;
    }
    const card = document.querySelector('[data-student-submission]');
    if (!lesson || !card || !state.activeSubmission) return;
    const data = state.activeSubmission;
    const sub = data.latest;
    const status = sub?.status || '尚未上傳';
    const files = sub?.files || [];
    const locked = status === '待審核' || status === '已通過';
    const required = (data.mode || lesson.submissionMode) === '必繳審核';
    card.innerHTML = `<div class="v1-sub-title"><div><h3>作業／附件回傳</h3><p class="package-meta">${required ? '必須送出並由教育中心審核通過' : '選填，不影響課程完成'}</p></div><span class="tag ${submissionStatusClass(status)}">${escapeHtml(status)}</span></div>${data.note ? `<div class="v1-assignment-note">${escapeHtml(data.note)}</div>` : ''}${sub ? `<div class="v1-sub-meta"><span>V${String(Math.max(1,n(sub.version))).padStart(2,'0')}</span><span>${sub.submittedAt ? `送出：${escapeHtml(sub.submittedAt)}` : '尚未送審'}</span></div>` : ''}${status === '已退件' && sub?.rejectReason ? `<div class="v1-reject-note"><strong>退件原因：</strong>${escapeHtml(sub.rejectReason)}</div>` : ''}<div class="v1-uploaded-list">${files.map(file => `<div class="v1-uploaded-file"><span><strong>${escapeHtml(file.name)}</strong><small>${formatBytes(file.size)}${file.uploadedAt ? `｜${escapeHtml(file.uploadedAt)}` : ''}</small></span>${status === '未送審' ? `<button class="mini-button mini-button--danger" type="button" data-remove-upload="${escapeHtml(file.id)}">刪除</button>` : ''}</div>`).join('') || '<div class="manage-empty">目前沒有附件</div>'}</div>${!locked ? `<div class="v1-upload-box"><input id="submissionFiles" type="file" multiple accept="${(data.config?.allowedExtensions || state.uploadConfig.allowedExtensions || []).map(x => '.' + x).join(',')}"><small>一次最多 ${data.config?.maxFilesPerBatch || 5} 個；單檔最多 ${data.config?.maxMb || 20} MB；每一版最多 ${data.config?.maxFilesPerSubmission || 20} 個。</small><div id="selectedSubmissionFiles" class="v1-selected-files"></div><button id="uploadSubmissionFilesButton" class="secondary-button primary-button--fit" type="button" disabled>選擇檔案後上傳</button></div>` : ''}${status === '未送審' && files.length ? '<button class="primary-button" type="button" data-submit-review>送出教育中心審核</button>' : ''}${status === '待審核' ? '<div class="v1-lock-note">已送出審核，附件目前已鎖定；若退件後可建立新版重新上傳。</div>' : ''}${status === '已通過' ? '<div class="v1-pass-note">教育中心已審核通過。</div>' : ''}`;
    const complete = $('completeLessonButton');
    if (required && lesson.status !== 'complete') {
      const approved = status === '已通過';
      complete.disabled = !approved;
      complete.textContent = approved ? (lesson.title === '__PACKAGE_DIRECT__' ? '完成此課程' : '完成此子課程') : '需先完成作業審核';
    }
    bindStudentSubmissionEvents(lesson, data.config || state.uploadConfig);
  }

  function bindStudentSubmissionEvents(lesson, config) {
    const input = $('submissionFiles'), upload = $('uploadSubmissionFilesButton'), selected = $('selectedSubmissionFiles');
    if (input) input.onchange = () => {
      const files = [...(input.files || [])];
      if (files.length > n(config.maxFilesPerBatch || 5)) { showToast(`一次最多選擇 ${config.maxFilesPerBatch || 5} 個檔案`); input.value = ''; return; }
      const allowed = (config.allowedExtensions || []).map(x => clean(x).toLowerCase());
      const maxBytes = n(config.maxMb || 20) * 1024 * 1024;
      const invalid = files.find(file => file.size > maxBytes || (allowed.length && !allowed.includes((file.name.split('.').pop() || '').toLowerCase())));
      if (invalid) { showToast(`${invalid.name} 的格式不支援或超過 ${config.maxMb || 20} MB`); input.value = ''; return; }
      state.selectedSubmissionFiles = files;
      selected.innerHTML = files.map(file => `<span>${escapeHtml(file.name)} <small>${formatBytes(file.size)}</small></span>`).join('');
      upload.disabled = !files.length;
      upload.textContent = files.length ? `上傳 ${files.length} 個檔案` : '選擇檔案後上傳';
    };
    if (upload) upload.onclick = () => uploadSubmissionFiles(lesson, upload);
    document.querySelectorAll('[data-remove-upload]').forEach(button => button.onclick = () => removeSubmissionFile(lesson, button.dataset.removeUpload, button));
    document.querySelector('[data-submit-review]')?.addEventListener('click', () => submitSubmission(lesson));
  }

  function fileBase64(file) {
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onload = () => { const value = String(reader.result || ''); resolve(value.slice(value.indexOf(',') + 1)); };
      reader.onerror = () => reject(new Error(`無法讀取檔案：${file.name}`));
      reader.readAsDataURL(file);
    });
  }

  async function uploadSubmissionFiles(lesson, button) {
    const files = [...state.selectedSubmissionFiles];
    if (!files.length) return;
    button.disabled = true;
    try {
      const totalBytes = files.reduce((sum, file) => sum + n(file.size), 0);
      const canBatch = !!state.features.batchUploadV114 && files.length > 1 && totalBytes <= 6 * 1024 * 1024;
      if (canBatch) {
        button.textContent = `整理 ${files.length} 個檔案…`;
        const encoded = await Promise.all(files.map(async file => ({
          fileName: file.name,
          mimeType: file.type || 'application/octet-stream',
          fileBase64: await fileBase64(file)
        })));
        button.textContent = `一次上傳 ${files.length} 個檔案…`;
        state.activeSubmission = cacheStudentSubmission(lesson.id, await api('uploadSubmissionFilesBatch', { lessonId: lesson.id, files: encoded }, state.token, { timeout: 120000 }));
      } else {
        for (let i = 0; i < files.length; i++) {
          const file = files[i];
          button.textContent = `上傳中 ${i + 1}/${files.length}…`;
          const fileBase64Value = await fileBase64(file);
          state.activeSubmission = cacheStudentSubmission(lesson.id, await api('uploadSubmissionFile', { lessonId: lesson.id, fileName: file.name, mimeType: file.type || 'application/octet-stream', fileBase64: fileBase64Value }, state.token, { timeout: 60000 }));
        }
      }
      state.selectedSubmissionFiles = [];
      renderStudentSubmission();
      showToast('檔案已上傳');
    } catch (error) { button.disabled = false; button.textContent = '重新上傳'; showToast(error.message || '上傳失敗'); }
  }

  function removeSubmissionFile(lesson, fileId) {
    const current=state.activeSubmission, files=current?.latest?.files||[];
    if(!current?.latest || !files.some(f=>f.id===fileId)) return;
    state.activeSubmission=cacheStudentSubmission(lesson.id,{...current,latest:{...current.latest,files:files.filter(f=>f.id!==fileId)}});
    renderStudentSubmission();
    const previous=state.submissionDeleteChains.get(lesson.id)||Promise.resolve();
    const task=previous.catch(()=>{}).then(()=>api('removeSubmissionFile',{lessonId:lesson.id,fileId},state.token,{timeout:15000}));
    state.submissionDeleteChains.set(lesson.id,task);
    task.catch(error=>showToast(error.message||'刪除失敗，正在重新同步')).finally(()=>{
      if(state.submissionDeleteChains.get(lesson.id)!==task)return;
      state.submissionDeleteChains.delete(lesson.id);
      requestStudentSubmission(lesson.id,true).then(data=>{if(state.activeLessonId===lesson.id){state.activeSubmission=data;renderStudentSubmission();}}).catch(()=>{});
    });
  }

  async function submitSubmission(lesson) {
    if (!confirm('送出後附件會鎖定，教育中心審核前不能再修改。\n\n確定送出審核？')) return;
    try { state.activeSubmission = cacheStudentSubmission(lesson.id, await api('submitSubmission', { lessonId: lesson.id })); renderStudentSubmission(); showToast('已送出教育中心審核'); }
    catch (error) { showToast(error.message || '送出失敗'); }
  }

  async function setAdminTab(tab, refresh = true, persist = true) {
    if (isAreaManagerUser() && !['people','courses'].includes(tab)) tab = 'people';
    state.adminTab = tab;
    document.querySelectorAll('[data-admin-tab]').forEach(button => button.classList.toggle('is-active', button.dataset.adminTab === tab));
    $('adminTrackingPanel').hidden = !['people', 'courses'].includes(tab);
    $('adminManagePanel').hidden = tab !== 'manage';
    $('adminPeoplePanel').hidden = tab !== 'people';
    $('adminCoursesPanel').hidden = tab !== 'courses';
    if ($('adminSearchForm')) $('adminSearchForm').hidden = tab !== 'people';
    if ($('adminSubmissionPanel')) $('adminSubmissionPanel').hidden = tab !== 'submissions';
    if (tab === 'manage') {
      if (state.features.lazyDataV114 && !state.adminCatalogLoaded) {
        if ($('adminCatalogList')) $('adminCatalogList').innerHTML = '<div class="empty-state"><h3>正在載入課程管理資料…</h3></div>';
        ensureAdminCatalog().catch(error => showToast(error.message || '課程管理資料載入失敗'));
      } else renderAdminManage();
    }
    if (tab === 'submissions') loadAdminSubmissions(!!state.features.materialTrackingV2);
    if (['people', 'courses'].includes(tab)) {
      if (!state.overviewDirty) {
        if (tab === 'courses') renderAdminCourses();
        else renderAdminPeople();
      }
      if (refresh) { if (state.features.materialTrackingV2) state.overviewDirty = true; ensureAdminOverview(); }
    }
    if (persist) saveViewState({ view: 'admin', adminTab: tab, scrollY: 0 });
  }

  function setStudentTab(tab, persist = true) {
    document.querySelectorAll('[data-student-tab]').forEach(button => button.classList.toggle('is-active', button.dataset.studentTab === tab));
    $('studentCoursesPanel').hidden = tab !== 'courses';
    $('studentRecordsPanel').hidden = tab !== 'records';
    if ($('studentReportPanel')) $('studentReportPanel').hidden = tab !== 'report';
    if (tab === 'report') {
      const frame = $('recordReportFrame');
      if (frame && !frame.dataset.loaded) { frame.src = frame.dataset.src || frame.src; frame.dataset.loaded = '1'; }
    }
    state.studentTab = tab;
    if (tab === 'records') renderStudentRecords();
    if (tab === 'courses' && state.features.lazyDataV114 && !state.studentPackagesLoaded) {
      ensureStudentPackages().catch(error => showToast(error.message || '課程載入失敗'));
    }
    if (persist) saveViewState({ view: 'student', studentTab: tab, scrollY: 0 });
  }

  function logout(reason = 'manual') {
    // V1.0 Stability Core: local idle logout stops all background/API activity after 15 minutes.
    state.authGeneration += 1;
    const token = state.token;
    if (state.activeLessonId && !state.previewMode && state.tracker?.dirty) flushProgress(false).catch(() => {});
    stopTracker();
    stopIdleMonitor();
    state.token = ''; state.user = null; state.areaManagerView = 'tracking'; state.packages = []; state.studentPackagesError = ''; state.adminOverviewError = ''; state.adminOverview = []; state.adminCatalog = { packages: [], learners: [], assignments: [] }; state.submissionCache.clear(); state.submissionInflight.clear(); state.submissionDeleteChains.clear(); state.selectedAdminContentFile = null; state.apiConnected = false; state.adminSubmissionsLoadedAt = 0; state.studentPackagesLoaded = false; state.adminCatalogLoaded = false; state.studentPackagesLoading = null; state.adminCatalogLoading = null; state.adminOverviewLoading = null; state.studentLessonInflight.clear(); state.adminTrackingDetailInflight.clear(); state.progressPending.clear(); state.progressSaveInflight.clear(); state.adminPeopleArea = ''; state.adminPeopleCourseId = ''; state.adminPeopleStatus = ''; state.adminCourseId = ''; state.adminCourseArea = ''; state.adminCourseStatus = ''; state.adminCourseStore = ''; state.adminCourseSearch = ''; state.activePackageId = ''; state.activeLessonId = ''; state.previewMode = false; state.activeSubmission = null;
    clearSession();
    clearViewState();
    clearLastActivity();
    $('dashboardView').hidden = true; $('studentDashboard').hidden = true; $('adminDashboard').hidden = true; $('lessonPage').hidden = true; $('loginView').hidden = false; $('password').value = '';
    const message = $('loginMessage');
    if (message) {
      if (reason === 'idle') { message.textContent = '已閒置 15 分鐘，為降低系統負擔已自動登出，請重新登入。'; message.hidden = false; }
      else if (reason === 'expired') { message.textContent = '登入已逾時，請重新登入。'; message.hidden = false; }
      else message.hidden = true;
    }
    setModeBadge(navigator.onLine === false ? 'offline' : 'checking', navigator.onLine === false ? '裝置離線' : '待登入');
    window.scrollTo({ top: 0, behavior: 'auto' });
    // Client-immediate logout: do not block the UI on GAS. Revoke the old token later,
    // or after the next login succeeds, so immediate account switching cannot race the logout request.
    if (reason === 'manual' && token) {
      state.pendingLogoutToken = token;
      if (state.pendingLogoutTimer) clearTimeout(state.pendingLogoutTimer);
      state.pendingLogoutTimer = setTimeout(() => {
        const pending = state.pendingLogoutToken;
        state.pendingLogoutToken = '';
        state.pendingLogoutTimer = null;
        if (pending) api('logout', {}, pending, { timeout: 5000, retry: false }).catch(() => {});
      }, 30000);
    }
    state.loginPreflightDone = false;
    state.loginPreflightPromise = null;
    startLoginPreflight();
  }

  function bindStaticEvents() {
    $('loginForm').addEventListener('submit', async event => {
      event.preventDefault();
      $('loginMessage').hidden = true;
      const button = $('loginButton'); setButtonBusy(button, true, '登入中…');
      try { await login(clean($('employeeId').value), clean($('password').value)); }
      catch (error) {
        state.token = '';
        if (isSessionExpiredError(error)) clearSession();
        const transient = ['TIMEOUT','NETWORK_ERROR','NON_JSON_RESPONSE','LOGIN_IN_PROGRESS'].includes(error?.code || '');
        $('loginMessage').textContent = transient ? '登入連線逾時，請再試一次。' : (error.message || '登入失敗');
        $('loginMessage').hidden = false;
        if (transient) { state.loginPreflightDone = false; checkConnection(true).catch(() => {}); }
      }
      finally { setButtonBusy(button, false); }
    });
    $('togglePassword').onclick = () => { const input = $('password'); input.type = input.type === 'password' ? 'text' : 'password'; $('togglePassword').textContent = input.type === 'password' ? '顯示' : '隱藏'; };
    $('logoutButton').onclick = () => logout('manual');
    $('backLessonButton').onclick = () => closeLesson();
    $('lessonBackBottomButton').onclick = () => closeLesson();
    $('completeLessonButton').onclick = completeActiveLesson;
    $('nextLessonButton').onclick = goNextLesson;
    $('newPackageButton').onclick = () => openPackageEditor(null);
    $('exportProgressButton').onclick = exportProgress;
    $('closeAdminEditorButton').onclick = closeAdminEditor;
    $('adminEditorOverlay').onclick = event => { if (event.target === $('adminEditorOverlay')) closeAdminEditor(); };
    document.querySelectorAll('[data-student-tab]').forEach(button => button.onclick = () => setStudentTab(button.dataset.studentTab));
    document.querySelectorAll('[data-admin-tab]').forEach(button => button.onclick = () => setAdminTab(button.dataset.adminTab));
    $('adminSearch').oninput = scheduleAdminPeopleRender;
    if ($('areaManagerViewToggle')) $('areaManagerViewToggle').onclick = () => setAreaManagerView(state.areaManagerView === 'tracking' ? 'student' : 'tracking');
    if ($('resetRecordReportButton')) $('resetRecordReportButton').onclick = () => {
      const frame = $('recordReportFrame');
      const wrap = $('recordReportFrameWrap');
      if (!frame) return;
      if (wrap) wrap.classList.remove('is-loaded');
      frame.dataset.loaded = '';
      frame.src = 'about:blank';
      setTimeout(() => {
        frame.src = frame.dataset.src || 'about:blank';
        frame.dataset.loaded = '1';
      }, 40);
    };
    if ($('recordReportFrame')) $('recordReportFrame').onload = () => {
      const frame = $('recordReportFrame');
      const wrap = $('recordReportFrameWrap');
      if (frame?.src && frame.src !== 'about:blank' && wrap) wrap.classList.add('is-loaded');
    };
    ['pointerdown','keydown','touchstart'].forEach(name => document.addEventListener(name, () => recordActivity(), { passive: true }));
    window.addEventListener('focus', () => {
      if (!checkIdleNow()) recordActivity();
      retryPendingProgress();
    });
    window.addEventListener('pageshow', () => {
      if (!checkIdleNow()) recordActivity();
      retryPendingProgress();
    });
    window.addEventListener('beforeunload', () => saveViewState());
    window.addEventListener('pagehide', () => { saveViewState(); flushProgressKeepalive(); });
    document.addEventListener('visibilitychange', () => {
      if (document.hidden) {
        saveViewState();
        if (state.tracker) {
          state.tracker.playingVideos.forEach(id => {
            const player = state.youtubePlayers.get(id);
            if (player) {
              captureVideoProgress(id, player, { playing: false });
              try { player.pauseVideo(); } catch {}
            }
          });
          state.tracker.playingVideos.clear();
        }
        if (state.tracker?.dirty) flushProgress(false);
      } else {
        if (!checkIdleNow()) recordActivity();
        retryPendingProgress();
      }
    });
    let viewSaveTimer = 0;
    window.addEventListener('scroll', () => { recordActivity(); clearTimeout(viewSaveTimer); viewSaveTimer = setTimeout(() => saveViewState(), 180); }, { passive: true });
  }

  async function init() {
    loadFoldState();
    bindStaticEvents();
    startConnectionMonitor();
    setModeBadge(navigator.onLine === false ? 'offline' : 'checking', navigator.onLine === false ? '裝置離線' : '待登入');
    const saved = readSession();
    const lastActivity = readLastActivity();
    if (saved?.token && lastActivity && Date.now() - lastActivity >= IDLE_LOGOUT_MS) {
      clearSession();
      clearViewState();
      clearLastActivity();
    }
    const current = readSession();
    if (!current?.token) {
      if ($('bootView')) $('bootView').hidden = true;
      $('loginView').hidden = false;
      $('dashboardView').hidden = true;
      startLoginPreflight();
      return;
    }

    if (current.user && current.user.employeeId) {
      state.token = current.token;
      state.user = current.user;
      state.mode = current.mode || (current.user.roleKey === 'admin' ? 'admin' : current.user.roleKey === 'area_manager' ? 'area_manager' : 'student');
      state.areaManagerView = current.areaManagerView === 'student' ? 'student' : 'tracking';
      state.studentPackagesLoaded = false;
      state.overviewDirty = true;
      if ($('bootView')) $('bootView').hidden = true;
      $('loginView').hidden = true;
      $('dashboardView').hidden = false;
      $('userName').textContent = state.user.name || '—';
      $('userRole').textContent = state.user.role || '—';
      $('userMeta').textContent = `${state.user.employeeId || '—'}｜${state.user.area || '—'}｜${state.user.store || '—'}`;
      if (state.user.roleKey === 'admin' || (isAreaManagerUser() && state.areaManagerView === 'tracking')) {
        $('studentDashboard').hidden = true;
        $('adminDashboard').hidden = false;
        renderAdmin();
      } else {
        $('studentDashboard').hidden = false;
        $('adminDashboard').hidden = true;
        renderStudent();
      }
    }

    const restoreTask = restoreSession();
    const fastResult = await Promise.race([
      restoreTask,
      new Promise(resolve => setTimeout(() => resolve(null), 2500))
    ]);
    if (fastResult !== true && !state.user) {
      if ($('bootView')) $('bootView').hidden = true;
      $('loginView').hidden = false;
      $('dashboardView').hidden = true;
    }
    if (fastResult === null) {
      restoreTask.then(ok => {
        if (!ok && !state.token) {
          $('loginView').hidden = false;
          $('dashboardView').hidden = true;
        } else if (!ok && state.token && state.user) {
          const token = state.token;
          setTimeout(() => {
            if (state.token !== token || !state.user) return;
            restoreSession().then(recovered => {
              if (!recovered && state.token === token && state.user) scheduleHydrateDashboardData();
            }).catch(() => scheduleHydrateDashboardData());
          }, 1200);
        }
      }).catch(() => {});
    } else if (fastResult === false && state.token && state.user) {
      const token = state.token;
      setTimeout(() => {
        if (state.token !== token || !state.user) return;
        restoreSession().then(recovered => {
          if (!recovered && state.token === token && state.user) scheduleHydrateDashboardData();
        }).catch(() => scheduleHydrateDashboardData());
      }, 1200);
    }
  }

  init();
})();
