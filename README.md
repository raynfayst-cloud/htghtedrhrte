<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Аналитик продаж | Онлайн-дашборд</title>
    <!-- Google Charts (для красивых графиков) -->
    <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
    <!-- Chart.js как резерв и для дополнительного графика, но в основном используем Google Charts -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <!-- Дополнительные стили и иконки (Font Awesome) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
        }

        body {
            background: #f0f2f5;
            margin: 0;
            padding: 20px;
            color: #1e293b;
        }

        .dashboard-container {
            max-width: 1400px;
            margin: 0 auto;
        }

        /* карточки */
        .card {
            background: white;
            border-radius: 24px;
            box-shadow: 0 8px 20px rgba(0,0,0,0.03), 0 2px 6px rgba(0,0,0,0.05);
            padding: 1.25rem 1.5rem;
            margin-bottom: 1.8rem;
            transition: all 0.2s;
        }

        .card-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #e9eef3;
            padding-bottom: 0.75rem;
            margin-bottom: 1.25rem;
            flex-wrap: wrap;
        }

        .card-header h2 {
            font-size: 1.5rem;
            font-weight: 600;
            margin: 0;
            color: #0f172a;
        }

        .badge-online {
            background: #10b981;
            color: white;
            font-size: 0.75rem;
            padding: 0.25rem 0.75rem;
            border-radius: 40px;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            font-weight: 500;
        }

        .badge-online i {
            font-size: 0.7rem;
        }

        /* сетка для быстрых метрик */
        .kpi-row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 1.2rem;
            margin-bottom: 1.8rem;
        }

        .kpi-card {
            background: white;
            border-radius: 28px;
            padding: 1rem 1.3rem;
            box-shadow: 0 4px 12px rgba(0,0,0,0.03);
            border: 1px solid #eef2f8;
            transition: transform 0.1s ease;
        }

        .kpi-title {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 600;
            color: #5b6e8c;
            margin-bottom: 0.5rem;
        }

        .kpi-value {
            font-size: 2.2rem;
            font-weight: 800;
            color: #1e293b;
            line-height: 1.2;
        }

        .kpi-sub {
            font-size: 0.8rem;
            color: #5b6e8c;
            margin-top: 0.4rem;
        }

        .trend-up { color: #10b981; }
        .trend-down { color: #ef4444; }

        /* форма добавления */
        .form-row {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            align-items: flex-end;
            margin-top: 8px;
        }

        .form-group {
            flex: 1;
            min-width: 140px;
        }

        label {
            font-size: 0.75rem;
            font-weight: 600;
            display: block;
            margin-bottom: 4px;
            color: #475569;
        }

        input, select {
            width: 100%;
            padding: 10px 12px;
            border-radius: 16px;
            border: 1px solid #cfdfed;
            background: #ffffff;
            font-size: 0.9rem;
            transition: 0.2s;
        }

        input:focus, select:focus {
            outline: none;
            border-color: #3b82f6;
            box-shadow: 0 0 0 3px rgba(59,130,246,0.2);
        }

        button {
            background: #3b82f6;
            border: none;
            color: white;
            font-weight: 600;
            padding: 10px 20px;
            border-radius: 40px;
            cursor: pointer;
            transition: 0.2s;
            font-size: 0.9rem;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }

        button:hover {
            background: #2563eb;
            transform: translateY(-1px);
        }

        .btn-danger {
            background: #ef4444;
        }
        .btn-danger:hover {
            background: #dc2626;
        }
        .btn-outline {
            background: transparent;
            border: 1px solid #cbd5e1;
            color: #1e293b;
        }
        .btn-outline:hover {
            background: #f8fafc;
        }

        /* таблица */
        .table-wrapper {
            overflow-x: auto;
            border-radius: 20px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.85rem;
        }

        th {
            text-align: left;
            padding: 12px 10px;
            background: #f8fafc;
            font-weight: 600;
            color: #334155;
        }

        td {
            padding: 10px;
            border-bottom: 1px solid #ecf3f9;
        }

        .delete-btn {
            background: none;
            border: none;
            color: #94a3b8;
            cursor: pointer;
            font-size: 1.1rem;
            padding: 4px 8px;
        }
        .delete-btn:hover {
            color: #ef4444;
            transform: scale(1.05);
        }

        .chart-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 1.5rem;
        }

        .chart-box {
            background: white;
            border-radius: 20px;
            padding: 0.8rem;
            box-shadow: 0 1px 2px rgba(0,0,0,0.05);
        }

        .footer-actions {
            display: flex;
            justify-content: flex-end;
            gap: 12px;
            margin-top: 0.5rem;
        }

        @media (max-width: 680px) {
            body { padding: 12px; }
            .kpi-value { font-size: 1.6rem; }
            .chart-grid { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
<div class="dashboard-container">
    <!-- Онлайн статус и заголовок -->
    <div class="card" style="background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%); color: white; border: none;">
        <div style="display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap;">
            <div>
                <h1 style="margin: 0 0 6px 0; font-weight: 700;"><i class="fas fa-chart-line"></i> Аналитика продаж</h1>
                <p style="margin: 0; opacity: 0.8;">Режим реального времени · Интерактивный дашборд</p>
            </div>
            <div class="badge-online" style="background: rgba(255,255,255,0.2); backdrop-filter: blur(4px);">
                <i class="fas fa-circle" style="font-size: 10px; color: #2ecc71;"></i> LIVE · онлайн
            </div>
        </div>
    </div>

    <!-- Ключевые метрики (KPI) -->
    <div class="kpi-row" id="kpiContainer">
        <div class="kpi-card"><div class="kpi-title"><i class="fas fa-dollar-sign"></i> Общая выручка</div><div class="kpi-value" id="totalRevenue">0 ₽</div><div class="kpi-sub">за все время</div></div>
        <div class="kpi-card"><div class="kpi-title"><i class="fas fa-chart-simple"></i> Средний чек</div><div class="kpi-value" id="avgOrderValue">0 ₽</div><div class="kpi-sub">на одну продажу</div></div>
        <div class="kpi-card"><div class="kpi-title"><i class="fas fa-box"></i> Кол-во продаж</div><div class="kpi-value" id="totalSales">0</div><div class="kpi-sub">всего транзакций</div></div>
        <div class="kpi-card"><div class="kpi-title"><i class="fas fa-calendar-week"></i> Топ продукт</div><div class="kpi-value" id="topProduct" style="font-size: 1.3rem;">—</div><div class="kpi-sub">по выручке</div></div>
    </div>

    <!-- Панель добавления / управления -->
    <div class="card">
        <div class="card-header">
            <h2><i class="fas fa-plus-circle"></i> Добавить продажу</h2>
            <div><i class="fas fa-database"></i> Данные в реальном времени</div>
        </div>
        <div class="form-row">
            <div class="form-group">
                <label><i class="fas fa-tag"></i> Продукт</label>
                <input type="text" id="productName" placeholder="Например: Ноутбук, Кофе, Услуга" value="Смартфон">
            </div>
            <div class="form-group">
                <label><i class="fas fa-rupee-sign"></i> Сумма (₽)</label>
                <input type="number" id="saleAmount" placeholder="Сумма" value="15990" step="1">
            </div>
            <div class="form-group">
                <label><i class="fas fa-calendar"></i> Дата</label>
                <input type="date" id="saleDate" value="">
            </div>
            <div class="form-group">
                <label><i class="fas fa-users"></i> Менеджер (опц.)</label>
                <input type="text" id="managerName" placeholder="Имя менеджера" value="Анна">
            </div>
            <div style="display: flex; gap: 6px;">
                <button id="addSaleBtn"><i class="fas fa-save"></i> Добавить</button>
                <button id="demoDataBtn" class="btn-outline" style="background:#f1f5f9;"><i class="fas fa-chart-simple"></i> Демо-данные</button>
            </div>
        </div>
    </div>

    <!-- Две основные визуализации + таблица -->
    <div class="chart-grid">
        <div class="chart-box">
            <div style="font-weight: 600; margin-bottom: 12px;"><i class="fas fa-chart-bar"></i> Динамика продаж по дням</div>
            <div id="timeline_chart_div" style="height: 300px; width: 100%;"></div>
        </div>
        <div class="chart-box">
            <div style="font-weight: 600; margin-bottom: 12px;"><i class="fas fa-chart-pie"></i> Выручка по продуктам</div>
            <div id="products_chart_div" style="height: 300px; width: 100%;"></div>
        </div>
    </div>

    <!-- Дополнительный график по менеджерам (если данные есть) -->
    <div class="card">
        <div class="card-header">
            <h2><i class="fas fa-user-tie"></i> Эффективность менеджеров</h2>
            <small><i class="fas fa-chart-line"></i> сумма продаж</small>
        </div>
        <div id="manager_chart_div" style="height: 280px; width: 100%;"></div>
    </div>

    <!-- Таблица всех продаж -->
    <div class="card">
        <div class="card-header">
            <h2><i class="fas fa-list-ul"></i> Журнал продаж</h2>
            <div class="footer-actions">
                <button id="clearAllBtn" class="btn-danger" style="padding: 6px 14px;"><i class="fas fa-trash-alt"></i> Очистить всё</button>
            </div>
        </div>
        <div class="table-wrapper">
            <table id="salesTable">
                <thead>
                    <tr><th>Продукт</th><th>Сумма (₽)</th><th>Дата</th><th>Менеджер</th><th style="width:40px"></th></tr>
                </thead>
                <tbody id="salesTableBody">
                    <tr><td colspan="5" style="text-align:center;">Нет данных. Добавьте продажу или загрузите демо-данные</td></tr>
                </tbody>
            </table>
        </div>
        <div style="font-size: 12px; color:#6c86a3; margin-top: 12px; text-align: right;">
            <i class="fas fa-sync-alt"></i> Обновление графиков — мгновенно
        </div>
    </div>
</div>

<script>
    // ---------- Глобальное хранилище данных ----------
    let salesData = [];     // каждый объект: { id, product, amount, date, manager }

    // ID для уникальности
    let nextId = 1;

    // Google Charts загрузчик
    google.charts.load('current', { packages: ['corechart', 'line', 'bar'] });
    let googleLoaded = false;
    google.charts.setOnLoadCallback(() => {
        googleLoaded = true;
        renderAllCharts();   // первая отрисовка когда данные загрузятся
    });

    // Вспомогательные функции
    function formatDateForInput(dateObj) {
        let d = new Date(dateObj);
        let month = '' + (d.getMonth() + 1);
        let day = '' + d.getDate();
        let year = d.getFullYear();
        if (month.length < 2) month = '0' + month;
        if (day.length < 2) day = '0' + day;
        return [year, month, day].join('-');
    }

    // Инициализация даты: сегодняшняя по умолчанию
    function setDefaultDate() {
        const today = new Date();
        const yyyy = today.getFullYear();
        const mm = String(today.getMonth() + 1).padStart(2, '0');
        const dd = String(today.getDate()).padStart(2, '0');
        document.getElementById('saleDate').value = `${yyyy}-${mm}-${dd}`;
    }

    // Сохранение в localStorage для персистентности (онлайн режим с сохранением)
    function saveToLocalStorage() {
        localStorage.setItem('sales_analytics_data', JSON.stringify(salesData));
        localStorage.setItem('sales_next_id', nextId);
    }

    function loadFromLocalStorage() {
        const stored = localStorage.getItem('sales_analytics_data');
        if (stored) {
            salesData = JSON.parse(stored);
            // преобразуем старые данные (если нет id)
            salesData = salesData.map((item, idx) => {
                if (!item.id) item.id = idx + 1;
                return item;
            });
            if(salesData.length > 0) {
                const maxId = Math.max(...salesData.map(s => s.id), 0);
                nextId = maxId + 1;
            } else {
                nextId = 1;
            }
        } else {
            // Небольшие демо-данные для первого запуска (пару продаж для примера)
            salesData = [
                { id: nextId++, product: "Ноутбук", amount: 55000, date: "2025-04-01", manager: "Анна" },
                { id: nextId++, product: "Смартфон", amount: 32990, date: "2025-04-02", manager: "Игорь" },
                { id: nextId++, product: "Наушники", amount: 4990, date: "2025-04-03", manager: "Анна" },
                { id: nextId++, product: "Планшет", amount: 21900, date: "2025-04-04", manager: "Ольга" },
                { id: nextId++, product: "Смартфон", amount: 28990, date: "2025-04-05", manager: "Игорь" }
            ];
            saveToLocalStorage();
        }
        // обновим счетчик nextId на всякий
        const storedId = localStorage.getItem('sales_next_id');
        if(storedId) nextId = parseInt(storedId);
        else if(salesData.length) nextId = Math.max(...salesData.map(s=>s.id),0)+1;
    }

    // Обновление UI: таблица, KPI, графики
    function refreshAll() {
        updateKPIs();
        renderTable();
        if(googleLoaded) {
            renderAllCharts();
        } else {
            // если гугл еще не загрузился, подождем, но обычно успевает
            setTimeout(() => { if(googleLoaded) renderAllCharts(); }, 200);
        }
        saveToLocalStorage();
    }

    // Расчет KPI
    function updateKPIs() {
        const total = salesData.reduce((sum, s) => sum + s.amount, 0);
        const count = salesData.length;
        const avg = count === 0 ? 0 : total / count;

        // топ продукт по выручке
        const productRevenue = new Map();
        salesData.forEach(sale => {
            const prod = sale.product;
            productRevenue.set(prod, (productRevenue.get(prod) || 0) + sale.amount);
        });
        let topProductName = "—";
        let maxRev = 0;
        for (let [prod, rev] of productRevenue.entries()) {
            if (rev > maxRev) {
                maxRev = rev;
                topProductName = prod;
            }
        }
        if (count === 0) topProductName = "—";

        document.getElementById('totalRevenue').innerHTML = total.toLocaleString('ru-RU') + ' ₽';
        document.getElementById('avgOrderValue').innerHTML = Math.round(avg).toLocaleString('ru-RU') + ' ₽';
        document.getElementById('totalSales').innerHTML = count;
        document.getElementById('topProduct').innerHTML = topProductName !== "—" ? topProductName : "—";
    }

    // Отрисовка таблицы
    function renderTable() {
        const tbody = document.getElementById('salesTableBody');
        if (!salesData.length) {
            tbody.innerHTML = '<tr><td colspan="5" style="text-align:center;">Нет данных. Добавьте продажу или загрузите демо-данные</td></tr>';
            return;
        }
        // сортируем по дате (новые сверху)
        const sorted = [...salesData].sort((a,b) => new Date(b.date) - new Date(a.date));
        tbody.innerHTML = '';
        sorted.forEach(sale => {
            const row = tbody.insertRow();
            row.insertCell(0).innerText = sale.product;
            row.insertCell(1).innerText = sale.amount.toLocaleString('ru-RU') + ' ₽';
            row.insertCell(2).innerText = sale.date;
            row.insertCell(3).innerText = sale.manager || '—';
            const delCell = row.insertCell(4);
            const delBtn = document.createElement('button');
            delBtn.innerHTML = '<i class="fas fa-trash-alt"></i>';
            delBtn.className = 'delete-btn';
            delBtn.onclick = () => deleteSaleById(sale.id);
            delCell.appendChild(delBtn);
        });
    }

    function deleteSaleById(id) {
        salesData = salesData.filter(s => s.id !== id);
        refreshAll();
    }

    function clearAllSales() {
        if(confirm('Удалить все записи о продажах?')) {
            salesData = [];
            nextId = 1;
            refreshAll();
        }
    }

    function addSale() {
        const product = document.getElementById('productName').value.trim();
        let amount = parseFloat(document.getElementById('saleAmount').value);
        const date = document.getElementById('saleDate').value;
        let manager = document.getElementById('managerName').value.trim();

        if(!product) {
            alert("Введите название продукта");
            return;
        }
        if(isNaN(amount) || amount <= 0) {
            alert("Введите корректную положительную сумму");
            return;
        }
        if(!date) {
            alert("Выберите дату");
            return;
        }
        if(manager === "") manager = "Не указан";

        const newSale = {
            id: nextId++,
            product: product,
            amount: amount,
            date: date,
            manager: manager
        };
        salesData.push(newSale);
        refreshAll();
        // легкий сброс полей (опционально, но оставим для удобства)
        document.getElementById('saleAmount').value = '';
        document.getElementById('productName').value = '';
        document.getElementById('managerName').value = '';
        setDefaultDate(); // восстанавливаем сегодняшнюю дату
        document.getElementById('productName').value = "Товар"; // маленький плейсхолдер
        document.getElementById('saleAmount').value = "5000";
        document.getElementById('managerName').value = "Менеджер";
    }

    // Демо-данные (расширенные)
    function loadDemoData() {
        if(confirm("Загрузить демонстрационные данные? Текущие продажи будут заменены.")) {
            const demo = [
                { id: nextId++, product: "Игровая мышь", amount: 3450, date: "2025-04-01", manager: "Анна" },
                { id: nextId++, product: "Клавиатура", amount: 5890, date: "2025-04-01", manager: "Игорь" },
                { id: nextId++, product: "Монитор", amount: 18990, date: "2025-04-02", manager: "Ольга" },
                { id: nextId++, product: "Смартфон", amount: 45990, date: "2025-04-03", manager: "Анна" },
                { id: nextId++, product: "Наушники", amount: 7500, date: "2025-04-04", manager: "Игорь" },
                { id: nextId++, product: "Ноутбук", amount: 74900, date: "2025-04-05", manager: "Ольга" },
                { id: nextId++, product: "Чехол", amount: 1200, date: "2025-04-06", manager: "Анна" },
                { id: nextId++, product: "Зарядное устройство", amount: 2150, date: "2025-04-07", manager: "Игорь" },
                { id: nextId++, product: "Смартфон", amount: 31990, date: "2025-04-08", manager: "Петр" },
                { id: nextId++, product: "Планшет", amount: 27400, date: "2025-04-09", manager: "Анна" },
                { id: nextId++, product: "Фитнес-браслет", amount: 4990, date: "2025-04-10", manager: "Ольга" }
            ];
            salesData = demo;
            refreshAll();
        }
    }

    // -------------- GOOGLE CHARTS визуализации ----------
    function renderAllCharts() {
        if(!googleLoaded) return;
        renderTimelineChart();
        renderProductChart();
        renderManagerChart();
    }

    // 1. Динамика продаж по дням (line/bar - выручка)
    function renderTimelineChart() {
        if(salesData.length === 0) {
            const dataTable = new google.visualization.DataTable();
            dataTable.addColumn('string', 'Дата');
            dataTable.addColumn('number', 'Выручка');
            dataTable.addRows([['Нет данных', 0]]);
            const options = { title: 'Нет продаж', legend: { position: 'none' }, backgroundColor: '#f9fafb' };
            const chart = new google.visualization.ColumnChart(document.getElementById('timeline_chart_div'));
            chart.draw(dataTable, options);
            return;
        }
        // группировка по дате (сумма)
        const dailyMap = new Map();
        salesData.forEach(s => {
            const dateStr = s.date;
            dailyMap.set(dateStr, (dailyMap.get(dateStr) || 0) + s.amount);
        });
        const sortedDates = Array.from(dailyMap.keys()).sort((a,b) => new Date(a) - new Date(b));
        const rows = sortedDates.map(date => [date, dailyMap.get(date)]);
        const dataTable = new google.visualization.DataTable();
        dataTable.addColumn('string', 'Дата');
        dataTable.addColumn('number', 'Выручка (₽)');
        dataTable.addRows(rows);
        const options = {
            title: 'Выручка по дням',
            curveType: 'function',
            legend: { position: 'top' },
            colors: ['#3b82f6'],
            vAxis: { title: 'Сумма (₽)', format: 'short' },
            hAxis: { title: 'Дата', slantedText: true, slantedTextAngle: 30 },
            backgroundColor: 'transparent'
        };
        const chart = new google.visualization.ColumnChart(document.getElementById('timeline_chart_div'));
        chart.draw(dataTable, options);
    }

    // 2. Выручка по продуктам (Pie)
    function renderProductChart() {
        if(salesData.length === 0) {
            const data = google.visualization.arrayToDataTable([['Продукт', 'Выручка'], ['Нет данных', 1]]);
            const chart = new google.visualization.PieChart(document.getElementById('products_chart_div'));
            chart.draw(data, { title: 'Нет продаж', backgroundColor: '#f9fafb' });
            return;
        }
        const prodMap = new Map();
        salesData.forEach(s => {
            prodMap.set(s.product, (prodMap.get(s.product) || 0) + s.amount);
        });
        let chartData = [['Продукт', 'Выручка (₽)']];
        for(let [prod, amount] of prodMap.entries()) {
            chartData.push([prod, amount]);
        }
        const dataTable = google.visualization.arrayToDataTable(chartData);
        const options = {
            title: 'Распределение выручки',
            pieHole: 0.4,
            sliceVisibilityThreshold: 0.01,
            colors: ['#10b981', '#3b82f6', '#f59e0b', '#ef4444', '#8b5cf6', '#ec489a']
        };
        const chart = new google.visualization.PieChart(document.getElementById('products_chart_div'));
        chart.draw(dataTable, options);
    }

    // 3. График по менеджерам (столбцы)
    function renderManagerChart() {
        const managerMap = new Map();
        salesData.forEach(s => {
            const mgr = s.manager || "Не указан";
            managerMap.set(mgr, (managerMap.get(mgr) || 0) + s.amount);
        });
        if(managerMap.size === 0) {
            const data = google.visualization.arrayToDataTable([['Менеджер', 'Выручка'], ['Нет', 0]]);
            const chart = new google.visualization.BarChart(document.getElementById('manager_chart_div'));
            chart.draw(data, { title: 'Нет данных' });
            return;
        }
        let chartArray = [['Менеджер', 'Выручка (₽)']];
        for(let [mgr, revenue] of managerMap.entries()) {
            chartArray.push([mgr, revenue]);
        }
        const dataTable = google.visualization.arrayToDataTable(chartArray);
        const options = {
            title: 'Продажи по менеджерам',
            legend: { position: 'none' },
            colors: ['#8b5cf6'],
            vAxis: { title: 'Менеджер' },
            hAxis: { title: 'Выручка (₽)', format: 'short' },
            backgroundColor: 'transparent'
        };
        const chart = new google.visualization.BarChart(document.getElementById('manager_chart_div'));
        chart.draw(dataTable, options);
    }

    // Обработчики событий
    window.onload = () => {
        loadFromLocalStorage();
        setDefaultDate();
        refreshAll();
        // кнопки
        document.getElementById('addSaleBtn').addEventListener('click', addSale);
        document.getElementById('clearAllBtn').addEventListener('click', clearAllSales);
        document.getElementById('demoDataBtn').addEventListener('click', loadDemoData);
        // При изменении данных вручную, перерисовываем всё
    };
</script>
</body>
</html>
