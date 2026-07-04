<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#060d1b">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="mobile-web-app-capable" content="yes">
    <title>Finanzas Personales</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg: #060d1b; --bg2: #0b1527; --card: #0f1d35; --card-hover: #142544;
            --accent: #10b981; --accent2: #34d399; --income: #10b981; --expense: #ef4444;
            --transfer: #3b82f6; --text: #e2e8f0; --muted: #64748b; --border: #1a2d4d;
            --nav-height: 70px;
        }
        * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        body { 
            font-family: 'DM Sans', sans-serif; background: var(--bg); color: var(--text); 
            margin: 0; padding: 0; padding-bottom: calc(var(--nav-height) + 20px);
            overscroll-behavior: none;
        }
        h1,h2,h3,h4 { font-family: 'Space Grotesk', sans-serif; }

        .bg-mesh {
            background:
                radial-gradient(ellipse at 20% 0%, rgba(16,185,129,0.07) 0%, transparent 50%),
                radial-gradient(ellipse at 80% 100%, rgba(59,130,246,0.05) 0%, transparent 50%),
                var(--bg);
        }

        .card { background: var(--card); border: 1px solid var(--border); border-radius: 16px; transition: all 0.2s ease; }
        .card:active { background: var(--card-hover); }

        .btn-primary {
            background: linear-gradient(135deg, #10b981, #059669); color: #fff; border: none;
            border-radius: 12px; padding: 14px 24px; font-weight: 600; cursor: pointer;
            transition: all 0.2s; font-size: 15px; width: 100%;
        }
        .btn-primary:active { transform: scale(0.98); opacity: 0.9; }

        .btn-secondary {
            background: var(--card); color: var(--text); border: 1px solid var(--border);
            border-radius: 12px; padding: 12px 20px; font-weight: 600; cursor: pointer;
            transition: all 0.2s; font-size: 14px; flex: 1; text-align: center;
        }
        .btn-secondary:active { background: var(--card-hover); }

        .btn-danger {
            background: rgba(239,68,68,0.15); color: #ef4444; border: 1px solid rgba(239,68,68,0.3);
            border-radius: 12px; padding: 12px 20px; font-weight: 600; cursor: pointer;
            transition: all 0.2s; font-size: 14px; flex: 1; text-align: center;
        }
        .btn-danger:active { background: rgba(239,68,68,0.25); }

        .btn-icon {
            width: 40px; height: 40px; border-radius: 10px; display: inline-flex; align-items: center;
            justify-content: center; background: transparent; border: 1px solid var(--border);
            color: var(--muted); cursor: pointer; transition: all 0.2s; font-size: 14px;
        }
        .btn-icon:active { border-color: var(--accent); color: var(--accent); background: rgba(16,185,129,0.08); }

        .input-field {
            width: 100%; padding: 14px 16px; border-radius: 12px; background: var(--bg2);
            border: 1px solid var(--border); color: var(--text); font-size: 16px; /* Previene zoom iOS */
            font-family: 'DM Sans', sans-serif; transition: border-color 0.2s; outline: none; -webkit-appearance: none;
        }
        .input-field:focus { border-color: var(--accent); }

        select.input-field { appearance: none; cursor: pointer; padding-right: 40px;
            background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%2364748b' d='M6 8L1 3h10z'/%3E%3C/svg%3E");
            background-repeat: no-repeat; background-position: right 14px center;
        }

        .progress-bar { height: 10px; border-radius: 5px; background: rgba(255,255,255,0.06); overflow: hidden; }
        .progress-fill { height: 100%; border-radius: 5px; transition: width 0.6s ease; }

        .badge { display: inline-flex; align-items: center; gap: 5px; padding: 4px 10px; border-radius: 20px; font-size: 12px; font-weight: 600; }
        .badge-income { background: rgba(16,185,129,0.15); color: #34d399; }
        .badge-expense { background: rgba(239,68,68,0.15); color: #f87171; }
        .badge-transfer { background: rgba(59,130,246,0.15); color: #60a5fa; }

        .balance-glow { background: linear-gradient(135deg, #10b981, #34d399, #6ee7b7); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }

        @keyframes fadeInUp { from { opacity:0; transform:translateY(20px); } to { opacity:1; transform:translateY(0); } }
        @keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
        @keyframes fadeIn { from { opacity:0; } to { opacity:1; } }
        @keyframes pulse-glow { 0%,100%{ box-shadow:0 0 20px rgba(16,185,129,0.1); } 50%{ box-shadow:0 0 30px rgba(16,185,129,0.2); } }
        @keyframes gradientMove { 0%{background-position:0% 50%;} 50%{background-position:100% 50%;} 100%{background-position:0% 50%;} }

        .animate-fade-in-up { animation: fadeInUp 0.3s ease forwards; }
        .top-line { height: 3px; background: linear-gradient(90deg, #10b981, #06b6d4, #3b82f6, #8b5cf6, #10b981); background-size: 200% 100%; animation: gradientMove 4s ease infinite; }

        /* Modal tipo Bottom Sheet */
        .modal-overlay { position: fixed; inset: 0; z-index: 100; background: rgba(0,0,0,0.6); backdrop-filter: blur(4px); display: flex; align-items: flex-end; justify-content: center; animation: fadeIn 0.2s ease; }
        .modal-box {
            background: var(--bg2); border: 1px solid var(--border); border-bottom: none;
            border-radius: 24px 24px 0 0; padding: 24px; width: 100%; max-width: 500px;
            max-height: 85vh; overflow-y: auto; animation: slideUp 0.3s cubic-bezier(0.16, 1, 0.3, 1);
            margin-bottom: var(--nav-height); /* Siempre por encima de la barra inferior */
        }
        .modal-handle { width: 40px; height: 4px; background: var(--border); border-radius: 2px; margin: 0 auto 20px auto; }

        /* Navegación Inferior */
        .bottom-nav {
            position: fixed; bottom: 0; left: 0; right: 0; height: var(--nav-height);
            background: rgba(11, 21, 39, 0.95); backdrop-filter: blur(20px); -webkit-backdrop-filter: blur(20px);
            border-top: 1px solid var(--border); display: flex; justify-content: space-around; align-items: center;
            padding-bottom: env(safe-area-inset-bottom); z-index: 50;
        }
        .nav-item {
            display: flex; flex-direction: column; align-items: center; justify-content: center;
            gap: 4px; color: var(--muted); font-size: 11px; font-weight: 500; cursor: pointer;
            padding: 8px 12px; border-radius: 12px; transition: all 0.2s; width: 20%; border: none; background: none;
            -webkit-tap-highlight-color: transparent;
        }
        .nav-item i { font-size: 20px; transition: transform 0.2s; }
        .nav-item.active { color: var(--accent); }
        .nav-item.active i { transform: scale(1.1); }

        .tx-actions { opacity: 1 !important; }

        @media (min-width: 768px) {
            body { padding-bottom: 0; }
            .bottom-nav { display: none; }
            .desktop-header { display: flex !important; }
            .modal-overlay { align-items: center; }
            .modal-box { border-bottom: 1px solid var(--border); border-radius: 24px; margin-bottom: 0; animation: fadeInUp 0.3s ease; }
            .modal-handle { display: none; }
            .btn-primary { width: auto; }
            .tx-actions { opacity: 0; }
            .tx-row-hover:hover .tx-actions { opacity: 1; }
        }

        .toast { padding: 14px 20px; border-radius: 14px; font-size: 14px; font-weight: 500; display: flex; align-items: center; gap: 10px; animation: fadeInUp 0.3s ease; border: 1px solid; }
        .toast-success { background: rgba(16,185,129,0.15); border-color: rgba(16,185,129,0.3); color: #34d399; }
        .toast-error { background: rgba(239,68,68,0.15); border-color: rgba(239,68,68,0.3); color: #f87171; }
        .toast-info { background: rgba(59,130,246,0.15); border-color: rgba(59,130,246,0.3); color: #60a5fa; }

        .color-option { width: 36px; height: 36px; border-radius: 10px; cursor: pointer; border: 3px solid transparent; transition: all 0.15s; }
        .color-option.selected { border-color: #fff; transform: scale(1.1); }
        .icon-option { width: 44px; height: 44px; border-radius: 10px; cursor: pointer; display: flex; align-items: center; justify-content: center; background: var(--bg); border: 2px solid transparent; transition: all 0.15s; color: var(--muted); font-size: 16px; }
        .icon-option.selected { border-color: var(--accent); color: var(--accent); }

        ::-webkit-scrollbar { width: 4px; } ::-webkit-scrollbar-track { background: transparent; } ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }
    </style>
</head>
<body class="bg-mesh">
    <div class="top-line"></div>

    <header class="desktop-header hidden border-b border-[var(--border)] px-8 py-4 items-center justify-between">
        <div class="flex items-center gap-3">
            <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-emerald-500 to-teal-600 flex items-center justify-center"><i class="fa-solid fa-chart-pie text-white text-sm"></i></div>
            <h1 class="text-xl font-bold tracking-tight">FinanzasPersonales</h1>
        </div>
        <div class="flex items-center gap-2">
            <button onclick="showInitialBalanceModal()" class="btn-ghost"><i class="fa-solid fa-wallet"></i><span class="ml-2">Saldo inicial</span></button>
            <button onclick="exportData()" class="btn-ghost"><i class="fa-solid fa-download"></i><span class="ml-2">Guardar</span></button>
            <label class="btn-ghost cursor-pointer"><i class="fa-solid fa-upload"></i><span class="ml-2">Cargar</span><input type="file" accept=".json" onchange="importData(event)" class="hidden"></label>
        </div>
    </header>

    <main id="main-content" class="p-4 md:p-8 max-w-7xl mx-auto"></main>

    <nav class="bottom-nav">
        <button type="button" class="nav-item active" data-tab="dashboard" onclick="switchTab('dashboard')"><i class="fa-solid fa-gauge-high"></i><span>Panel</span></button>
        <button type="button" class="nav-item" data-tab="categories" onclick="switchTab('categories')"><i class="fa-solid fa-layer-group"></i><span>Partidas</span></button>
        <button type="button" class="nav-item" data-tab="transactions" onclick="switchTab('transactions')"><i class="fa-solid fa-receipt"></i><span>Movimientos</span></button>
        <button type="button" class="nav-item" data-tab="analytics" onclick="switchTab('analytics')"><i class="fa-solid fa-chart-line"></i><span>Análisis</span></button>
        <button type="button" class="nav-item" onclick="showMobileMenu()"><i class="fa-solid fa-ellipsis"></i><span>Más</span></button>
    </nav>

    <div id="modal-overlay" class="hidden" onclick="if(event.target===this)hideModal()">
        <div class="modal-box" id="modal-box"></div>
    </div>

    <div id="toast-container" class="fixed top-4 left-4 right-4 md:left-auto md:right-6 md:top-6 md:max-w-sm z-[200] flex flex-col gap-2"></div>

<script>
const STORAGE_KEY = 'finanzas_personales_data_v2';
const PRESET_COLORS = ['#ef4444','#f97316','#f59e0b','#84cc16','#10b981','#06b6d4','#3b82f6','#6366f1','#8b5cf6','#d946ef','#ec4899','#14b8a6','#a3e635','#fbbf24','#fb923c','#f87171'];
const PRESET_ICONS = ['fa-utensils','fa-house','fa-car','fa-gamepad','fa-piggy-bank','fa-heart-pulse','fa-graduation-cap','fa-shirt','fa-gift','fa-plane','fa-dumbbell','fa-book','fa-music','fa-baby','fa-paw','fa-wine-glass','fa-cart-shopping','fa-bolt','fa-briefcase','fa-laptop','fa-phone','fa-camera'];

let appData = { initialBalance: 0, categories: [], transactions: [] };
let activeTab = 'dashboard';
let chartInstances = {};
let idCounter = Date.now();

function genId() { return 'id_' + (idCounter++) + '_' + Math.random().toString(36).substr(2,6); }
function saveData() { try { localStorage.setItem(STORAGE_KEY, JSON.stringify(appData)); } catch(e) {} }
function loadData() {
    try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) { appData = { ...appData, ...JSON.parse(raw) }; }
        if (!appData.categories.find(c => c.id === '__unassigned__')) {
            appData.categories.unshift({ id: '__unassigned__', name: 'Sin asignar', color: '#64748b', icon: 'fa-wallet', isSystem: true });
        }
    } catch(e) { appData.categories = [{ id: '__unassigned__', name: 'Sin asignar', color: '#64748b', icon: 'fa-wallet', isSystem: true }]; }
}

function getCatById(id) { return appData.categories.find(c => c.id === id); }
function getCatBalance(catId) {
    let balance = catId === '__unassigned__' ? appData.initialBalance : 0;
    for (const tx of appData.transactions) {
        if (tx.type === 'income' && tx.categoryId === catId) balance += tx.amount;
        else if (tx.type === 'expense' && tx.categoryId === catId) balance -= tx.amount;
        else if (tx.type === 'transfer') { if (tx.fromCategoryId === catId) balance -= tx.amount; if (tx.toCategoryId === catId) balance += tx.amount; }
    } return balance;
}
function getTotalBalance() { return appData.initialBalance + appData.transactions.reduce((s, tx) => { if (tx.type==='income') return s+tx.amount; if (tx.type==='expense') return s-tx.amount; return s; }, 0); }
function getTotalIncome(p) { return filterByPeriod(appData.transactions.filter(t=>t.type==='income'), p).reduce((s,t)=>s+t.amount,0); }
function getTotalExpenses(p) { return filterByPeriod(appData.transactions.filter(t=>t.type==='expense'), p).reduce((s,t)=>s+t.amount,0); }
function filterByPeriod(txs, period) {
    if (!period || period === 'all') return txs; const now = new Date();
    return txs.filter(t => { const d = new Date(t.date+'T00:00:00');
        if (period==='month') return d.getMonth()===now.getMonth() && d.getFullYear()===now.getFullYear();
        if (period==='week') { const w=new Date(now); w.setDate(w.getDate()-7); return d>=w; }
        if (period==='year') return d.getFullYear()===now.getFullYear(); return true;
    });
}
function getCatSpent(catId, p) { return filterByPeriod(appData.transactions.filter(t=>t.type==='expense'&&t.categoryId===catId), p).reduce((s,t)=>s+t.amount,0); }
function getCatIncome(catId, p) { return filterByPeriod(appData.transactions.filter(t=>t.type==='income'&&t.categoryId===catId), p).reduce((s,t)=>s+t.amount,0); }
function fmtMoney(n) { return new Intl.NumberFormat('es-ES', { style:'currency', currency:'EUR' }).format(n); }
function fmtDate(d) { if(!d) return '-'; const p=d.split('-'); return `${p[2]}/${p[1]}/${p[0]}`; }
function todayStr() { const d=new Date(); return d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0'); }

function switchTab(tab) {
    activeTab = tab;
    document.querySelectorAll('.nav-item').forEach(b => b.classList.toggle('active', b.dataset.tab === tab));
    render();
}

function render() {
    Object.values(chartInstances).forEach(c => { try { c.destroy(); } catch(e){} }); chartInstances = {};
    const main = document.getElementById('main-content');
    switch(activeTab) {
        case 'dashboard': main.innerHTML = renderDashboard(); setupDashboardCharts(); break;
        case 'categories': main.innerHTML = renderCategories(); break;
        case 'transactions': main.innerHTML = renderTransactions(); break;
        case 'analytics': main.innerHTML = renderAnalytics(); setupAnalyticsCharts(); break;
    }
}

function renderDashboard() {
    const total = getTotalBalance(); const monthIncome = getTotalIncome('month'); const monthExpenses = getTotalExpenses('month');
    const recentTx = [...appData.transactions].sort((a,b) => b.date.localeCompare(a.date) || b.id.localeCompare(a.id)).slice(0,5);
    return `<div class="animate-fade-in-up">
        <div class="flex items-center justify-between mb-6">
            <h1 class="text-2xl font-bold">Mis Finanzas</h1>
            <button onclick="exportData()" class="btn-primary" style="width:auto; padding: 10px 16px; font-size: 14px; border-radius: 10px; background: var(--card); border: 1px solid var(--border); color: var(--accent); background-image: none;"><i class="fa-solid fa-floppy-disk mr-2"></i>Guardar</button>
        </div>
        <div class="card p-5 mb-4" style="animation:pulse-glow 3s ease infinite">
            <div class="text-sm text-[var(--muted)] mb-1">Saldo total</div>
            <div class="text-4xl font-bold balance-glow">${fmtMoney(total)}</div>
            <div class="flex gap-4 mt-3 text-sm">
                <span class="text-emerald-400"><i class="fa-solid fa-arrow-up mr-1"></i>${fmtMoney(monthIncome)}</span>
                <span class="text-red-400"><i class="fa-solid fa-arrow-down mr-1"></i>${fmtMoney(monthExpenses)}</span>
            </div>
        </div>
        <div class="grid grid-cols-2 gap-3 mb-6">
            <button onclick="showAddIncomeModal()" class="btn-primary flex items-center justify-center gap-2" style="padding:16px"><i class="fa-solid fa-plus"></i>Ingreso</button>
            <button onclick="showAddExpenseModal()" class="btn-secondary flex items-center justify-center gap-2 !text-red-400 !border-red-400/30" style="padding:16px"><i class="fa-solid fa-minus"></i>Gasto</button>
        </div>
        <button onclick="showTransferModal()" class="btn-secondary w-full flex items-center justify-center gap-2 mb-8 !text-blue-400 !border-blue-400/30"><i class="fa-solid fa-right-left"></i>Transferir entre partidas</button>
        ${appData.categories.filter(c=>!c.isSystem).length > 0 ? `
        <h3 class="font-semibold text-lg mb-3">Partidas</h3>
        <div class="space-y-3 mb-8">
            ${appData.categories.filter(c=>!c.isSystem).map(cat => {
                const bal = getCatBalance(cat.id); const spent = getCatSpent(cat.id, 'month');
                const totalIn = getCatIncome(cat.id, 'all'); const pct = totalIn > 0 ? Math.min(100, (spent / totalIn) * 100) : 0;
                return `<div class="card p-4 cursor-pointer" onclick="switchTab('categories')">
                    <div class="flex items-center gap-3 mb-2">
                        <div class="w-10 h-10 rounded-xl flex items-center justify-center flex-shrink-0" style="background:${cat.color}22;color:${cat.color}"><i class="fa-solid ${cat.icon||'fa-folder'}"></i></div>
                        <div class="flex-1 min-w-0"><div class="font-semibold truncate">${cat.name}</div><div class="text-xs text-[var(--muted)]">Disponible: ${fmtMoney(bal)}</div></div>
                    </div>
                    <div class="progress-bar"><div class="progress-fill" style="width:${pct}%;background:${pct>90?'#ef4444':cat.color}"></div></div>
                </div>`;
            }).join('')}
        </div>` : ''}
        <h3 class="font-semibold text-lg mb-3">Últimos movimientos</h3>
        ${recentTx.length > 0 ? `<div class="space-y-2">${recentTx.map(tx => renderTxRow(tx, false)).join('')}</div>` : `<div class="text-center text-[var(--muted)] py-8"><i class="fa-solid fa-receipt text-3xl mb-2 block opacity-30"></i>Aún no hay movimientos</div>`}
    </div>`;
}

function renderTxRow(tx, showActions = true) {
    const cat = getCatById(tx.categoryId || tx.fromCategoryId); const toCat = tx.toCategoryId ? getCatById(tx.toCategoryId) : null;
    const typeClass = tx.type==='income'?'badge-income':tx.type==='expense'?'badge-expense':'badge-transfer';
    const typeIcon = tx.type==='income'?'fa-arrow-up':tx.type==='expense'?'fa-arrow-down':'fa-right-left';
    const amountColor = tx.type==='income'?'text-emerald-400':tx.type==='expense'?'text-red-400':'text-blue-400';
    const sign = tx.type==='income'?'+':tx.type==='expense'?'-':'';
    let desc = tx.description || (tx.type==='income'?'Ingreso':tx.type==='expense'?'Gasto':'Transferencia');
    let catName = tx.type==='transfer'?`${getCatById(tx.fromCategoryId)?.name||'?'} → ${toCat?.name||'?'}`: (cat ? cat.name : 'Sin categoría');

    return `<div class="flex items-center gap-3 p-3 rounded-xl bg-[var(--card)] border border-[var(--border)] tx-row-hover">
        <div class="badge ${typeClass} text-xs"><i class="fa-solid ${typeIcon}"></i></div>
        <div class="flex-1 min-w-0">
            <div class="font-medium text-sm truncate">${desc}</div>
            <div class="text-xs text-[var(--muted)] truncate">${catName} · ${fmtDate(tx.date)}</div>
        </div>
        <div class="text-right flex items-center gap-2">
            <span class="font-bold text-sm ${amountColor}">${sign}${fmtMoney(tx.amount)}</span>
            ${showActions ? `<div class="tx-actions flex gap-1">
                <button class="btn-icon" style="width:34px;height:34px" onclick="event.stopPropagation();showEditTransactionModal('${tx.id}')"><i class="fa-solid fa-pen text-xs"></i></button>
                <button class="btn-icon" style="width:34px;height:34px;color:#ef4444;border-color:rgba(239,68,68,0.3)" onclick="event.stopPropagation();confirmDeleteTransaction('${tx.id}')"><i class="fa-solid fa-trash text-xs"></i></button>
            </div>` : ''}
        </div>
    </div>`;
}

function renderCategories() {
    const userCats = appData.categories.filter(c => !c.isSystem); const unBal = getCatBalance('__unassigned__');
    return `<div class="animate-fade-in-up">
        <div class="flex items-center justify-between mb-6">
            <h2 class="text-2xl font-bold">Partidas</h2>
            <button onclick="showAddCategoryModal()" class="btn-icon" style="color:var(--accent);border-color:var(--accent)"><i class="fa-solid fa-plus"></i></button>
        </div>
        <div class="card p-4 mb-6 border-l-4" style="border-left-color:#64748b">
            <div class="flex items-center gap-3 mb-3">
                <div class="w-10 h-10 rounded-xl flex items-center justify-center flex-shrink-0" style="background:#64748b22;color:#64748b"><i class="fa-solid fa-wallet"></i></div>
                <div class="flex-1"><div class="font-semibold">Sin asignar</div><div class="text-xs text-[var(--muted)]">Saldo inicial: ${fmtMoney(appData.initialBalance)}</div></div>
                <div class="text-xl font-bold">${fmtMoney(unBal)}</div>
            </div>
            <div class="flex gap-2 flex-wrap">
                <button onclick="showAddIncomeModal('__unassigned__')" class="btn-secondary text-xs py-2">Ingreso</button>
                <button onclick="showAddExpenseModal('__unassigned__')" class="btn-secondary text-xs py-2">Gasto</button>
                <button onclick="showTransferModal('__unassigned__')" class="btn-secondary text-xs py-2">Asignar</button>
                <button onclick="showInitialBalanceModal()" class="btn-secondary text-xs py-2">Ajustar</button>
            </div>
        </div>
        ${userCats.length > 0 ? `<div class="space-y-4">
            ${userCats.map(cat => {
                const bal = getCatBalance(cat.id); const spent = getCatSpent(cat.id, 'month');
                const totalIn = getCatIncome(cat.id, 'all'); const pct = totalIn > 0 ? Math.min(100, (spent / totalIn) * 100) : 0;
                return `<div class="card p-4 border-l-4" style="border-left-color:${cat.color}">
                    <div class="flex items-start justify-between gap-2 mb-3">
                        <div class="flex items-center gap-3">
                            <div class="w-10 h-10 rounded-xl flex items-center justify-center flex-shrink-0" style="background:${cat.color}22;color:${cat.color}"><i class="fa-solid ${cat.icon||'fa-folder'}"></i></div>
                            <div><div class="font-semibold">${cat.name}</div><div class="text-xs text-[var(--muted)]">Disponible: <strong style="color:${bal>=0?'var(--text)':'#f87171'}">${fmtMoney(bal)}</strong></div></div>
                        </div>
                        <div class="flex gap-1">
                            <button class="btn-icon" style="width:34px;height:34px" onclick="showEditCategoryModal('${cat.id}')"><i class="fa-solid fa-pen text-xs"></i></button>
                            <button class="btn-icon" style="width:34px;height:34px;color:#ef4444;border-color:rgba(239,68,68,0.3)" onclick="confirmDeleteCategory('${cat.id}')"><i class="fa-solid fa-trash text-xs"></i></button>
                        </div>
                    </div>
                    <div class="progress-bar mb-2"><div class="progress-fill" style="width:${pct}%;background:${pct>90?'#ef4444':cat.color}"></div></div>
                    <div class="text-xs text-[var(--muted)] mb-3">Gastado mes: ${fmtMoney(spent)} (${pct.toFixed(0)}%)</div>
                    <div class="flex gap-2 flex-wrap">
                        <button onclick="showAddIncomeModal('${cat.id}')" class="btn-secondary text-xs py-2">Ingreso</button>
                        <button onclick="showAddExpenseModal('${cat.id}')" class="btn-secondary text-xs py-2" ${bal<=0?'disabled style="opacity:0.4"':''}>Gasto</button>
                        <button onclick="showTransferModal('${cat.id}')" class="btn-secondary text-xs py-2">Transferir</button>
                    </div>
                </div>`;
            }).join('')}
        </div>` : `<div class="text-center text-[var(--muted)] py-12"><i class="fa-solid fa-layer-group text-4xl mb-3 block opacity-30"></i><p class="font-semibold mb-1">Sin partidas</p><p class="text-sm mb-4">Crea partidas para separar tu dinero</p><button onclick="showAddCategoryModal()" class="btn-primary" style="width:auto">Crear partida</button></div>`}
    </div>`;
}

function renderTransactions() {
    const sorted = [...appData.transactions].sort((a,b) => b.date.localeCompare(a.date) || b.id.localeCompare(a.id));
    return `<div class="animate-fade-in-up">
        <div class="flex items-center justify-between mb-4"><h2 class="text-2xl font-bold">Movimientos</h2></div>
        <div class="flex gap-2 mb-4 overflow-x-auto pb-2">
            <button onclick="showAddIncomeModal()" class="btn-secondary text-xs whitespace-nowrap py-2 px-3"><i class="fa-solid fa-plus mr-1 text-emerald-400"></i>Ingreso</button>
            <button onclick="showAddExpenseModal()" class="btn-secondary text-xs whitespace-nowrap py-2 px-3"><i class="fa-solid fa-minus mr-1 text-red-400"></i>Gasto</button>
            <button onclick="showTransferModal()" class="btn-secondary text-xs whitespace-nowrap py-2 px-3"><i class="fa-solid fa-right-left mr-1 text-blue-400"></i>Transferir</button>
        </div>
        <div class="card p-3 mb-4">
            <div class="grid grid-cols-2 gap-3">
                <div><input type="text" id="tx-search" class="input-field text-sm" placeholder="Buscar..." oninput="filterTransactions()"></div>
                <div><select id="tx-type-filter" class="input-field text-sm" onchange="filterTransactions()"><option value="all">Todos</option><option value="income">Ingresos</option><option value="expense">Gastos</option><option value="transfer">Transfer.</option></select></div>
            </div>
        </div>
        <div id="tx-list">${sorted.length > 0 ? `<div class="space-y-2">${sorted.map(tx => renderTxRow(tx, true)).join('')}</div>` : `<div class="text-center text-[var(--muted)] py-12"><i class="fa-solid fa-receipt text-4xl mb-3 block opacity-30"></i><p>Sin movimientos</p></div>`}</div>
    </div>`;
}

function filterTransactions() {
    const search = (document.getElementById('tx-search')?.value || '').toLowerCase();
    const typeF = document.getElementById('tx-type-filter')?.value || 'all';
    let filtered = [...appData.transactions];
    if (search) filtered = filtered.filter(t => (t.description||'').toLowerCase().includes(search));
    if (typeF !== 'all') filtered = filtered.filter(t => t.type === typeF);
    filtered.sort((a,b) => b.date.localeCompare(a.date) || b.id.localeCompare(a.id));
    const container = document.getElementById('tx-list');
    container.innerHTML = filtered.length > 0 ? `<div class="space-y-2">${filtered.map(tx => renderTxRow(tx, true)).join('')}</div><div class="text-sm text-[var(--muted)] mt-3 text-center">${filtered.length} encontrado${filtered.length!==1?'s':''}</div>` : `<div class="text-center text-[var(--muted)] py-8">Sin resultados</div>`;
}

function renderAnalytics() {
    const mi = getTotalIncome('month'); const me = getTotalExpenses('month'); const rate = mi > 0 ? ((mi - me) / mi * 100) : 0;
    return `<div class="animate-fade-in-up">
        <h2 class="text-2xl font-bold mb-6">Análisis</h2>
        <div class="grid grid-cols-2 gap-3 mb-6">
            <div class="card p-4 text-center"><div class="text-xs text-[var(--muted)] mb-1">Ahorro (mes)</div><div class="text-xl font-bold" style="color:${rate>=0?'#10b981':'#ef4444'}">${rate.toFixed(1)}%</div></div>
            <div class="card p-4 text-center"><div class="text-xs text-[var(--muted)] mb-1">Gasto medio/mes</div><div class="text-xl font-bold text-red-400">${fmtMoney(getAvgMonthlyExpense())}</div></div>
        </div>
        <div class="card p-4 mb-6"><h3 class="font-semibold mb-3 text-sm">Evolución del saldo</h3><canvas id="chart-balance-line"></canvas></div>
        <div class="card p-4 mb-6"><h3 class="font-semibold mb-3 text-sm">Ingresos vs Gastos</h3><canvas id="chart-income-expense-bar"></canvas></div>
        <div class="card p-4"><h3 class="font-semibold mb-3 text-sm">Gastos por partida (mes)</h3><canvas id="chart-expense-donut"></canvas></div>
    </div>`;
}

function getAvgMonthlyExpense() { if(appData.transactions.filter(t=>t.type==='expense').length===0) return 0; const ms=new Set(appData.transactions.filter(t=>t.type==='expense').map(t=>t.date.substring(0,7))); const t=appData.transactions.filter(t=>t.type==='expense').reduce((s,t)=>s+t.amount,0); return ms.size>0?t/ms.size:0; }

function setupDashboardCharts() {}
function setupAnalyticsCharts() {
    const lineCanvas = document.getElementById('chart-balance-line');
    if(lineCanvas) { const d=getBalanceEvolution(); if(d.labels.length>0) chartInstances.balanceLine=new Chart(lineCanvas,{type:'line',data:{labels:d.labels,datasets:[{label:'Saldo',data:d.values,borderColor:'#10b981',backgroundColor:'rgba(16,185,129,0.1)',fill:true,tension:0.3,pointRadius:2}]},options:{responsive:true,plugins:{legend:{display:false}},scales:{x:{grid:{color:'rgba(255,255,255,0.04)'},ticks:{color:'#64748b',font:{size:10},maxTicksLimit:6}},y:{grid:{color:'rgba(255,255,255,0.04)'},ticks:{color:'#64748b',callback:v=>fmtMoney(v)}}}}}); }
    const barCanvas = document.getElementById('chart-income-expense-bar');
    if(barCanvas) { const d=getMonthlyIncomeExpense(); if(d.labels.length>0) chartInstances.incomeExpenseBar=new Chart(barCanvas,{type:'bar',data:{labels:d.labels,datasets:[{label:'Ingresos',data:d.income,backgroundColor:'#10b981',borderRadius:4},{label:'Gastos',data:d.expenses,backgroundColor:'#ef4444',borderRadius:4}]},options:{responsive:true,plugins:{legend:{labels:{color:'#94a3b8',usePointStyle:true,font:{size:11}}}},scales:{x:{grid:{display:false},ticks:{color:'#64748b',font:{size:10}}},y:{grid:{color:'rgba(255,255,255,0.04)'},ticks:{color:'#64748b',callback:v=>fmtMoney(v)}}}}}); }
    const donutCanvas = document.getElementById('chart-expense-donut');
    if(donutCanvas) { const cats=appData.categories.filter(c=>getCatSpent(c.id,'month')>0); if(cats.length>0) chartInstances.expenseDonut=new Chart(donutCanvas,{type:'doughnut',data:{labels:cats.map(c=>c.name),datasets:[{data:cats.map(c=>getCatSpent(c.id,'month')),backgroundColor:cats.map(c=>c.color),borderWidth:0}]},options:{responsive:true,cutout:'60%',plugins:{legend:{position:'bottom',labels:{color:'#94a3b8',usePointStyle:true,font:{size:11}}}}}}); }
}
function getBalanceEvolution() { const s=[...appData.transactions].sort((a,b)=>a.date.localeCompare(b.date)); if(s.length===0) return {labels:[],values:[]}; let b=appData.initialBalance; const p=[{label:fmtDate(s[0].date),value:b}]; for(const t of s){if(t.type==='income')b+=t.amount;else if(t.type==='expense')b-=t.amount;p.push({label:fmtDate(t.date),value:b});} return {labels:p.map(x=>x.label),values:p.map(x=>x.value)}; }
function getMonthlyIncomeExpense() { const m={}; for(const t of appData.transactions){const k=t.date.substring(0,7);if(!m[k])m[k]={income:0,expenses:0};if(t.type==='income')m[k].income+=t.amount;else if(t.type==='expense')m[k].expenses+=t.amount;} const s=Object.keys(m).sort(); return {labels:s.map(k=>{const[y,mo]=k.split('-');return new Date(y,mo-1).toLocaleDateString('es-ES',{month:'short',year:'2-digit'})}),income:s.map(k=>m[k].income),expenses:s.map(k=>m[k].expenses)}; }

function addTransaction(data) { appData.transactions.push({id:genId(),...data}); saveData(); render(); showToast(data.type==='income'?'Ingreso registrado':data.type==='expense'?'Gasto registrado':'Transferencia realizada','success'); }
function updateTransaction(id, u) { const i=appData.transactions.findIndex(t=>t.id===id); if(i>=0){Object.assign(appData.transactions[i],u);saveData();render();showToast('Movimiento actualizado','success');} }
function deleteTransaction(id) { appData.transactions=appData.transactions.filter(t=>t.id!==id); saveData(); render(); showToast('Movimiento eliminado','info'); }
function addCategory(data) { appData.categories.push({id:genId(),...data}); saveData(); render(); showToast('Partida creada','success'); }
function updateCategory(id, u) { const i=appData.categories.findIndex(c=>c.id===id); if(i>=0){Object.assign(appData.categories[i],u);saveData();render();showToast('Partida actualizada','success');} }
function deleteCategory(id) { appData.transactions.forEach(tx=>{if(tx.categoryId===id)tx.categoryId='__unassigned__';if(tx.fromCategoryId===id)tx.fromCategoryId='__unassigned__';if(tx.toCategoryId===id)tx.toCategoryId='__unassigned__';}); appData.categories=appData.categories.filter(c=>c.id!==id); saveData(); render(); showToast('Partida eliminada','info'); }

function showModal(html) { document.getElementById('modal-box').innerHTML = `<div class="modal-handle"></div>${html}`; document.getElementById('modal-overlay').classList.remove('hidden'); }
function hideModal() { document.getElementById('modal-overlay').classList.add('hidden'); }
function catOptions(sel, inc=true) { return appData.categories.filter(c=>inc||!c.isSystem).map(c=>`<option value="${c.id}" ${c.id===sel?'selected':''}>${c.name}</option>`).join(''); }

let selectedColor='#10b981', selectedIcon='fa-folder';
function colorPickerHTML(s) { return `<div class="flex flex-wrap gap-2">${PRESET_COLORS.map(c=>`<div class="color-option ${c===s?'selected':''}" style="background:${c}" onclick="selectColor(this,'${c}')"></div>`).join('')}</div>`; }
function iconPickerHTML(s) { return `<div class="flex flex-wrap gap-2">${PRESET_ICONS.map(i=>`<div class="icon-option ${i===s?'selected':''}" onclick="selectIcon(this,'${i}')"><i class="fa-solid ${i}"></i></div>`).join('')}</div>`; }
function selectColor(e,c) { selectedColor=c; e.parentElement.querySelectorAll('.color-option').forEach(x=>x.classList.remove('selected')); e.classList.add('selected'); }
function selectIcon(e,i) { selectedIcon=i; e.parentElement.querySelectorAll('.icon-option').forEach(x=>x.classList.remove('selected')); e.classList.add('selected'); }

function showMobileMenu() { showModal(`<h3 class="text-lg font-bold mb-4">Opciones</h3><div class="space-y-3"><button onclick="hideModal();showInitialBalanceModal()" class="btn-secondary w-full py-4"><i class="fa-solid fa-wallet mr-2"></i>Ajustar Saldo Inicial</button><button onclick="hideModal();exportData()" class="btn-primary w-full py-4"><i class="fa-solid fa-floppy-disk mr-2"></i>Guardar Respaldo</button><label class="btn-secondary w-full py-4 cursor-pointer block text-center"><i class="fa-solid fa-upload mr-2"></i>Cargar Respaldo<input type="file" accept=".json" onchange="importData(event)" class="hidden"></label></div>`); }

function showInitialBalanceModal() { showModal(`<h3 class="text-lg font-bold mb-4">Saldo inicial</h3><p class="text-sm text-[var(--muted)] mb-4">Añade dinero a la partida "Sin asignar".</p><div class="mb-4"><label class="text-sm text-[var(--muted)] mb-1 block">Cantidad</label><input type="number" id="m-initial" class="input-field" value="${appData.initialBalance}" step="0.01" min="0" inputmode="decimal"></div><div class="flex gap-3"><button onclick="hideModal()" class="btn-secondary">Cancelar</button><button onclick="appData.initialBalance=parseFloat(document.getElementById('m-initial').value)||0;saveData();hideModal();render();showToast('Saldo actualizado','success')" class="btn-primary">Guardar</button></div>`); }

function showAddIncomeModal(catId) { showModal(`<h3 class="text-lg font-bold mb-4 text-emerald-400"><i class="fa-solid fa-arrow-up mr-2"></i>Nuevo ingreso</h3><div class="space-y-4"><div><label class="text-sm text-[var(--muted)] mb-1 block">Cantidad</label><input type="number" id="m-income-amount" class="input-field" step="0.01" min="0.01" placeholder="0.00" inputmode="decimal"></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Descripción</label><input type="text" id="m-income-desc" class="input-field" placeholder="Ej: Salario"></div><div><label class="text-sm text-[var(--muted)] mb-1 block">A partida</label><select id="m-income-cat" class="input-field">${catOptions(catId||'__unassigned__')}</select></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Fecha</label><input type="date" id="m-income-date" class="input-field" value="${todayStr()}"></div></div><div class="flex gap-3 mt-6"><button onclick="hideModal()" class="btn-secondary">Cancelar</button><button onclick="submitIncome()" class="btn-primary">Añadir</button></div>`); }
function submitIncome() { const a=parseFloat(document.getElementById('m-income-amount').value); if(!a||a<=0){showToast('Cantidad inválida','error');return;} addTransaction({type:'income',amount:a,description:document.getElementById('m-income-desc').value.trim()||'Ingreso',categoryId:document.getElementById('m-income-cat').value,date:document.getElementById('m-income-date').value||todayStr()}); hideModal(); }

function showAddExpenseModal(catId) { showModal(`<h3 class="text-lg font-bold mb-4 text-red-400"><i class="fa-solid fa-arrow-down mr-2"></i>Nuevo gasto</h3><div class="space-y-4"><div><label class="text-sm text-[var(--muted)] mb-1 block">Cantidad</label><input type="number" id="m-expense-amount" class="input-field" step="0.01" min="0.01" placeholder="0.00" inputmode="decimal"></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Descripción</label><input type="text" id="m-expense-desc" class="input-field" placeholder="Ej: Supermercado"></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Desde partida</label><select id="m-expense-cat" class="input-field" onchange="updateExpBal()">${catOptions(catId||'__unassigned__')}</select></div><div id="m-expense-bal" class="text-sm text-[var(--muted)]"></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Fecha</label><input type="date" id="m-expense-date" class="input-field" value="${todayStr()}"></div></div><div class="flex gap-3 mt-6"><button onclick="hideModal()" class="btn-secondary">Cancelar</button><button onclick="submitExpense()" class="btn-primary">Registrar</button></div>`); updateExpBal(); }
function updateExpBal() { const c=document.getElementById('m-expense-cat')?.value; const e=document.getElementById('m-expense-bal'); if(e&&c){const b=getCatBalance(c);e.innerHTML=`Disponible: <strong style="color:${b>=0?'#10b981':'#ef4444'}">${fmtMoney(b)}</strong>`;} }
function submitExpense() { const a=parseFloat(document.getElementById('m-expense-amount').value); const c=document.getElementById('m-expense-cat').value; if(!a||a<=0){showToast('Cantidad inválida','error');return;} if(a>getCatBalance(c)){showToast('Saldo insuficiente en esta partida','error');return;} addTransaction({type:'expense',amount:a,description:document.getElementById('m-expense-desc').value.trim()||'Gasto',categoryId:c,date:document.getElementById('m-expense-date').value||todayStr()}); hideModal(); }

function showTransferModal(fromCatId) { showModal(`<h3 class="text-lg font-bold mb-4 text-blue-400"><i class="fa-solid fa-right-left mr-2"></i>Transferir</h3><p class="text-sm text-[var(--muted)] mb-4">Mueve dinero entre partidas.</p><div class="space-y-4"><div><label class="text-sm text-[var(--muted)] mb-1 block">Desde</label><select id="m-transfer-from" class="input-field" onchange="updateTrBal()">${catOptions(fromCatId||'__unassigned__')}</select></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Hacia</label><select id="m-transfer-to" class="input-field">${catOptions('',true)}</select></div><div id="m-transfer-bal" class="text-sm text-[var(--muted)]"></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Cantidad</label><input type="number" id="m-transfer-amount" class="input-field" step="0.01" min="0.01" placeholder="0.00" inputmode="decimal"></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Descripción</label><input type="text" id="m-transfer-desc" class="input-field" placeholder="Opcional"></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Fecha</label><input type="date" id="m-transfer-date" class="input-field" value="${todayStr()}"></div></div><div class="flex gap-3 mt-6"><button onclick="hideModal()" class="btn-secondary">Cancelar</button><button onclick="submitTransfer()" class="btn-primary">Transferir</button></div>`); updateTrBal(); }
function updateTrBal() { const f=document.getElementById('m-transfer-from')?.value; const e=document.getElementById('m-transfer-bal'); if(e&&f){const b=getCatBalance(f);e.innerHTML=`Disponible: <strong style="color:${b>=0?'#10b981':'#ef4444'}">${fmtMoney(b)}</strong>`;} }
function submitTransfer() { const f=document.getElementById('m-transfer-from').value; const t=document.getElementById('m-transfer-to').value; const a=parseFloat(document.getElementById('m-transfer-amount').value); if(f===t){showToast('Selecciona partidas diferentes','error');return;} if(!a||a<=0){showToast('Cantidad inválida','error');return;} if(a>getCatBalance(f)){showToast('Saldo insuficiente','error');return;} addTransaction({type:'transfer',amount:a,description:document.getElementById('m-transfer-desc').value.trim()||'Transferencia',fromCategoryId:f,toCategoryId:t,categoryId:f,date:document.getElementById('m-transfer-date').value||todayStr()}); hideModal(); }

function showEditTransactionModal(id) { const tx=appData.transactions.find(t=>t.id===id); if(!tx) return; const isT=tx.type==='transfer'; showModal(`<h3 class="text-lg font-bold mb-4">Editar movimiento</h3><div class="space-y-4"><div><label class="text-sm text-[var(--muted)] mb-1 block">Tipo</label><select id="m-edit-type" class="input-field" onchange="toggleEditCat()"><option value="income" ${tx.type==='income'?'selected':''}>Ingreso</option><option value="expense" ${tx.type==='expense'?'selected':''}>Gasto</option><option value="transfer" ${tx.type==='transfer'?'selected':''}>Transferencia</option></select></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Cantidad</label><input type="number" id="m-edit-amount" class="input-field" value="${tx.amount}" step="0.01" inputmode="decimal"></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Descripción</label><input type="text" id="m-edit-desc" class="input-field" value="${tx.description||''}"></div><div id="m-edit-cat-field">${isT?`<div class="grid grid-cols-2 gap-3"><div><label class="text-sm text-[var(--muted)] mb-1 block">Desde</label><select id="m-edit-fromcat" class="input-field">${catOptions(tx.fromCategoryId)}</select></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Hacia</label><select id="m-edit-tocat" class="input-field">${catOptions(tx.toCategoryId)}</select></div></div>`:`<div><label class="text-sm text-[var(--muted)] mb-1 block">Partida</label><select id="m-edit-cat" class="input-field">${catOptions(tx.categoryId)}</select></div>`}</div><div><label class="text-sm text-[var(--muted)] mb-1 block">Fecha</label><input type="date" id="m-edit-date" class="input-field" value="${tx.date}"></div></div><div class="flex gap-3 mt-6"><button onclick="hideModal()" class="btn-secondary">Cancelar</button><button onclick="submitEditTx('${id}')" class="btn-primary">Guardar</button></div>`); }
function toggleEditCat() { const t=document.getElementById('m-edit-type').value; const f=document.getElementById('m-edit-cat-field'); f.innerHTML=t==='transfer'?`<div class="grid grid-cols-2 gap-3"><div><label class="text-sm text-[var(--muted)] mb-1 block">Desde</label><select id="m-edit-fromcat" class="input-field">${catOptions('__unassigned__')}</select></div><div><label class="text-sm text-[var(--muted)] mb-1 block">Hacia</label><select id="m-edit-tocat" class="input-field">${catOptions('',true)}</select></div></div>`:`<div><label class="text-sm text-[var(--muted)] mb-1 block">Partida</label><select id="m-edit-cat" class="input-field">${catOptions('__unassigned__')}</select></div>`; }
function submitEditTx(id) { const a=parseFloat(document.getElementById('m-edit-amount').value); if(!a||a<=0){showToast('Cantidad inválida','error');return;} const t=document.getElementById('m-edit-type').value; const u={type:t,amount:a,description:document.getElementById('m-edit-desc').value.trim()||(t==='income'?'Ingreso':t==='expense'?'Gasto':'Transferencia'),date:document.getElementById('m-edit-date').value||todayStr()}; if(t==='transfer'){u.fromCategoryId=document.getElementById('m-edit-fromcat').value;u.toCategoryId=document.getElementById('m-edit-tocat').value;u.categoryId=u.fromCategoryId;} else {u.categoryId=document.getElementById('m-edit-cat').value;delete u.fromCategoryId;delete u.toCategoryId;} updateTransaction(id,u); hideModal(); }

function confirmDeleteTransaction(id) { const tx=appData.transactions.find(t=>t.id===id); if(!tx) return; showModal(`<h3 class="text-lg font-bold mb-3 text-red-400">Eliminar</h3><p class="text-[var(--muted)] mb-2">Vas a eliminar:</p><div class="card p-3 mb-4"><div class="font-medium">${tx.description||'Movimiento'}</div><div class="text-sm text-[var(--muted)]">${fmtDate(tx.date)} · ${fmtMoney(tx.amount)}</div></div><div class="flex gap-3"><button onclick="hideModal()" class="btn-secondary">Cancelar</button><button onclick="deleteTransaction('${id}');hideModal()" class="btn-danger">Eliminar</button></div>`); }

function showAddCategoryModal() { selectedColor='#10b981'; selectedIcon='fa-folder'; showModal(`<h3 class="text-lg font-bold mb-4">Nueva partida</h3><div class="space-y-4"><div><label class="text-sm text-[var(--muted)] mb-1 block">Nombre</label><input type="text" id="m-cat-name" class="input-field" placeholder="Ej: Comida, Ocio..."></div><div><label class="text-sm text-[var(--muted)] mb-2 block">Color</label>${colorPickerHTML(selectedColor)}</div><div><label class="text-sm text-[var(--muted)] mb-2 block">Icono</label>${iconPickerHTML(selectedIcon)}</div></div><div class="flex gap-3 mt-6"><button onclick="hideModal()" class="btn-secondary">Cancelar</button><button onclick="submitCat()" class="btn-primary">Crear</button></div>`); }
function submitCat() { const n=document.getElementById('m-cat-name').value.trim(); if(!n){showToast('Pon un nombre','error');return;} addCategory({name:n,color:selectedColor,icon:selectedIcon}); hideModal(); }

function showEditCategoryModal(id) { const c=getCatById(id); if(!c) return; selectedColor=c.color; selectedIcon=c.icon||'fa-folder'; showModal(`<h3 class="text-lg font-bold mb-4">Editar partida</h3><div class="space-y-4"><div><label class="text-sm text-[var(--muted)] mb-1 block">Nombre</label><input type="text" id="m-ecat-name" class="input-field" value="${c.name}"></div><div><label class="text-sm text-[var(--muted)] mb-2 block">Color</label>${colorPickerHTML(c.color)}</div><div><label class="text-sm text-[var(--muted)] mb-2 block">Icono</label>${iconPickerHTML(c.icon||'fa-folder')}</div></div><div class="flex gap-3 mt-6"><button onclick="hideModal()" class="btn-secondary">Cancelar</button><button onclick="submitEditCat('${id}')" class="btn-primary">Guardar</button></div>`); }
function submitEditCat(id) { const n=document.getElementById('m-ecat-name').value.trim(); if(!n){showToast('Pon un nombre','error');return;} updateCategory(id,{name:n,color:selectedColor,icon:selectedIcon}); hideModal(); }

function confirmDeleteCategory(id) { const c=getCatById(id); if(!c) return; showModal(`<h3 class="text-lg font-bold mb-3 text-red-400">Eliminar partida</h3><p class="text-[var(--muted)] mb-4">¿Eliminar <strong>"${c.name}"</strong>? Sus movimientos irán a "Sin asignar".</p><div class="flex gap-3"><button onclick="hideModal()" class="btn-secondary">Cancelar</button><button onclick="deleteCategory('${id}');hideModal()" class="btn-danger">Eliminar</button></div>`); }

function showToast(msg, type='success') { const c=document.getElementById('toast-container'); const t=document.createElement('div'); t.className=`toast toast-${type}`; const i=type==='success'?'fa-check-circle':type==='error'?'fa-times-circle':'fa-info-circle'; t.innerHTML=`<i class="fa-solid ${i}"></i><span>${msg}</span>`; c.appendChild(t); setTimeout(()=>{t.style.transition='opacity 0.3s';t.style.opacity='0';setTimeout(()=>t.remove(),300);},3000); }

function exportData() { 
    const b=new Blob([JSON.stringify(appData,null,2)],{type:'application/json'}); 
    const u=URL.createObjectURL(b); const a=document.createElement('a'); 
    a.href=u; a.download=`finanzas_${todayStr()}.json`; a.click(); 
    URL.revokeObjectURL(u); 
    showToast('Archivo guardado. Guárdalo en tu app de Archivos.','success'); 
}

function importData(event) { 
    const f=event.target.files[0]; if(!f) return; 
    const r=new FileReader(); 
    r.onload=function(e){
        try{
            const d=JSON.parse(e.target.result);
            if(d.categories){
                appData={...appData,...d};
                if(!appData.categories.find(c=>c.id==='__unassigned__'))appData.categories.unshift({id:'__unassigned__',name:'Sin asignar',color:'#64748b',icon:'fa-wallet',isSystem:true});
                saveData(); render(); showToast('Datos cargados correctamente','success');
            } else showToast('Archivo no válido','error');
        }catch(err){showToast('Error al leer el archivo','error');}
    }; r.readAsText(f); event.target.value=''; 
}

document.addEventListener('keydown', e => { if (e.key === 'Escape') hideModal(); });

loadData(); render();
</script>
</body>
</html>
