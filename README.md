<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>نظام إدارة الرصيد</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
<!-- ملفات إضافة التطبيق للشاشة الرئيسية -->
<link rel="manifest" href="manifest.json">
<link rel="apple-touch-icon" href="icon-192.png">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<style>
    body {
        font-family: "Cairo", sans-serif;
        background: linear-gradient(to bottom right, #e0f7fa, #f1f8e9);
        color: #333;
        text-align: center;
        margin: 0;
        padding: 15px;
    }
    .container {
        background: #ffffffcc;
        border-radius: 15px;
        padding: 20px;
        max-width: 500px;
        margin: auto;
        box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    }
    input, button, select {
        padding: 10px;
        margin: 8px 0;
        border-radius: 8px;
        border: 1px solid #ccc;
        font-size: 16px;
        width: 100%;
        box-sizing: border-box;
    }
    button {
        cursor: pointer;
        transition: 0.3s;
    }
    .pay { background-color: #ff7043; color: white; width: 48%; }
    .invoice { background-color: #66bb6a; color: white; width: 48%; }
    .delete { background-color: #e53935; color: white; width: 100%; margin-top: 10px; }
    .print { background-color: #2196f3; color: white; width: 100%; margin-top: 10px; }
    .logout { background-color: #ff9800; color: white; width: 100%; margin-top: 10px; }
    button:hover { opacity: 0.85; }
    h2 { color: #00796b; margin-bottom: 5px; }
    .signature {
        color: #555;
        font-size: 14px;
        margin-bottom: 15px;
        font-weight: bold;
    }
    .signature span {
        color: #00796b;
    }
    .total {
        background: #e3f2fd;
        padding: 10px;
        border-radius: 8px;
        font-weight: bold;
        color: #1565c0;
        margin: 10px 0;
    }
    .log-container {
        margin-top: 15px;
        text-align: right;
        background: #fafafa;
        border-radius: 10px;
        padding: 10px;
        max-height: 250px;
        overflow-y: auto;
        box-shadow: inset 0 0 5px rgba(0,0,0,0.1);
        display: none;
    }
    .log-item {
        border-bottom: 1px solid #ddd;
        padding: 5px 0;
    }
    .log-item:last-child { border-bottom: none; }
    .pay-entry { color: #e53935; }
    .invoice-entry { color: #43a047; }
    .show-log {
        background-color: #8e24aa;
        color: white;
        width: 100%;
    }
</style>
</head>
<body>
<div id="login" class="container">
    <h2>دخول إلى النظام</h2>
    <input type="password" id="password" placeholder="أدخل كلمة المرور">
    <button onclick="login()">دخول</button>
</div>

<div id="main" style="display: none;">
<div class="container">
    <h2>نظام إدارة الرصيد</h2>
    <div class="signature">صُنع خصوصي لـ <span>مهند الساعاتي</span> ⌚</div>

    <div style="display: flex; gap: 10px; align-items: center;">
        <span style="font-size:20px;">👤</span>
        <input type="text" id="nameInput" placeholder="أدخل اسم جديد" style="flex: 1;">
        <span style="font-size:20px;">💰</span>
        <input type="number" id="algoAmountInput" placeholder="المبلغ (دينار)" style="width: 120px;">
    </div>
    <button onclick="addName()">➕ إضافة الاسم مع المبلغ</button>

    <select id="namesList" style="margin-top:10px;">
        <option value="">اختر اسمًا</option>
    </select>

    <input type="number" id="amount" placeholder="أدخل المبلغ">
    <p>الرصيد السابق: <span id="previousBalance">0</span> د.أ</p>

    <div style="display: flex; justify-content: space-between;">
        <button class="pay" onclick="pay()">💸 دفع له</button>
        <button class="invoice" onclick="invoice()">📄 فاتورة له</button>
    </div>

    <p class="total">المجموع الحالي: <span id="total">0</span> د.أ</p>

    <button class="delete" onclick="deletePerson()">🗑️ حذف الشخص</button>
    <button class="print" onclick="printLog()">🖨️ طباعة السجل</button>
    <button class="logout" onclick="logout()">🚪 خروج</button>
    <button class="show-log" onclick="toggleLog()">📜 عرض / إخفاء السجل</button>

    <div class="log-container" id="logContainer">
        <h3>سجل الحركات</h3>
        <div id="logList">لا يوجد سجل بعد</div>
    </div>
</div>
</div>

<script>
// تسجيل الـ Service Worker لجعل التطبيق يعمل كـ PWA
if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('/service-worker.js')
      .then(reg => console.log('Service worker registered.', reg))
      .catch(err => console.error('Service worker registration failed:', err));
  });
}

let data = {};
let autoUpdateInterval;

try {
    data = JSON.parse(localStorage.getItem('data')) || {};
} catch (e) {
    console.error("خطأ في تحميل البيانات:", e);
    alert("حدث خطأ في تحميل البيانات.");
}

function saveData() {
    try {
        localStorage.setItem('data', JSON.stringify(data));
    } catch (e) {
        console.error("خطأ في حفظ البيانات:", e);
        alert("حدث خطأ في حفظ البيانات.");
    }
}

function updateDropdown() {
    const list = document.getElementById('namesList');
    list.innerHTML = '<option value="">اختر اسمًا</option>';
    Object.keys(data).forEach(name => {
        const opt = document.createElement('option');
        const algo = data[name].algorithmAmount ? ` — ${data[name].algorithmAmount} د.أ/شهر` : '';
        opt.value = name;
        opt.textContent = name + algo;
        list.appendChild(opt);
    });
}

function addName() {
    const name = document.getElementById('nameInput').value.trim();
    const algoAmount = parseFloat(document.getElementById('algoAmountInput').value);

    if (!name || /^\d+$/.test(name)) {
        alert("يرجى إدخال اسم صحيح يحتوي على حروف.");
        return;
    }
    if (isNaN(algoAmount) || algoAmount < 0) {
        alert("يرجى إدخال مبلغ صحيح (رقم غير سالب).");
        return;
    }
    if (data[name]) {
        alert("الاسم موجود بالفعل.");
        return;
    }

    data[name] = {
        balance: 0,
        log: [],
        isAlgorithmTarget: algoAmount > 0,
        algorithmAmount: algoAmount,
        lastUpdate: Date.now()
    };

    saveData();
    updateDropdown();
    document.getElementById('nameInput').value = "";
    document.getElementById('algoAmountInput').value = "";
    alert(`تمت إضافة ${name} بمبلغ برنامج ${algoAmount} دينار.`);
}

function applyAccumulatedInvoices(name) {
    const user = data[name];
    if (!user || !user.isAlgorithmTarget) return;
    const now = Date.now();
    const monthsPassed = Math.floor((now - user.lastUpdate) / (30 * 24 * 60 * 60 * 1000));
    if (monthsPassed > 0) {
        const amountPerMonth = user.algorithmAmount;
        const totalAmount = monthsPassed * amountPerMonth;
        user.balance += totalAmount;
        user.log.push({ 
            type: 'invoice', 
            action: `فاتورة متراكمة (${monthsPassed} شهر)`, 
            amount: totalAmount, 
            time: new Date().toLocaleString('ar-EG') 
        });
        user.lastUpdate = now;
        saveData();
    }
}

function updateDisplay() {
    const name = document.getElementById('namesList').value;
    if (!name) return;
    applyAccumulatedInvoices(name);
    const user = data[name];
    document.getElementById('previousBalance').textContent = user.balance.toFixed(2);
    document.getElementById('total').textContent = user.balance.toFixed(2);
    showLog(name);
}

function showLog(name) {
    const logList = document.getElementById('logList');
    const user = data[name];
    if (!user || user.log.length === 0) {
        logList.innerHTML = "لا يوجد سجل بعد";
        return;
    }
    logList.innerHTML = "";
    user.log.slice().reverse().forEach(entry => {
        const div = document.createElement('div');
        div.classList.add('log-item', entry.type === 'pay' ? 'pay-entry' : 'invoice-entry');
        div.textContent = `${entry.action} ${entry.amount} د.أ - ${entry.time}`;
        logList.appendChild(div);
    });
}

function pay() {
    const name = document.getElementById('namesList').value;
    const amount = parseFloat(document.getElementById('amount').value);
    if (!name || !amount || amount <= 0) {
        alert("اختر اسمًا وأدخل مبلغاً صحيحاً.");
        return;
    }
    data[name].balance -= amount;
    data[name].log.push({ type: 'pay', action: 'دفع له', amount, time: new Date().toLocaleString('ar-EG') });
    data[name].lastUpdate = Date.now();
    saveData();
    updateDisplay();
    document.getElementById('amount').value = "";
}

function invoice() {
    const name = document.getElementById('namesList').value;
    const amount = parseFloat(document.getElementById('amount').value);
    if (!name || !amount || amount <= 0) {
        alert("اختر اسمًا وأدخل مبلغاً صحيحاً.");
        return;
    }
    data[name].balance += amount;
    data[name].log.push({ type: 'invoice', action: 'فاتورة له', amount, time: new Date().toLocaleString('ar-EG') });
    data[name].lastUpdate = Date.now();
    saveData();
    updateDisplay();
    document.getElementById('amount').value = "";
}

function deletePerson() {
    const name = document.getElementById('namesList').value;
    if (!name) {
        alert("اختر اسمًا أولاً.");
        return;
    }
    const password = prompt("أدخل كلمة المرور للحذف:");
    if (password !== '07887') {
        alert("كلمة مرور خاطئة.");
        return;
    }
    if (confirm(`هل أنت متأكد من حذف ${name} وجميع سجلاته؟`)) {
        delete data[name];
        saveData();
        updateDropdown();
        document.getElementById('previousBalance').textContent = 0;
        document.getElementById('total').textContent = 0;
        document.getElementById('logList').textContent = "لا يوجد سجل بعد";
    }
}

function toggleLog() {
    const logContainer = document.getElementById('logContainer');
    logContainer.style.display = (logContainer.style.display === 'none' || logContainer.style.display === '') ? 'block' : 'none';
}

function login() {
    const pass = document.getElementById('password').value;
    if (pass === '07887') {
        document.getElementById('login').style.display = 'none';
        document.getElementById('main').style.display = 'block';
        updateDropdown();
    } else {
        alert('كلمة مرور خاطئة');
    }
}

function logout() {
    saveData();
    clearInterval(autoUpdateInterval);
    document.getElementById('main').style.display = 'none';
    document.getElementById('login').style.display = 'block';
    document.getElementById('password').value = "";
}

function printLog() {
    const name = document.getElementById('namesList').value;
    if (!name) { alert("اختر شخصاً لطباعة سجله أولاً."); return; }
    const user = data[name];
    let printContent = `<h1>سجل الحركات لـ ${name}</h1>`;
    printContent += `<h2>الرصيد الحالي: ${user.balance.toFixed(2)} د.أ</h2>`;
    printContent += `<hr>`;
    if(user.log.length === 0) {
        printContent += `<p>لا يوجد حركات مسجلة.</p>`;
    } else {
        user.log.slice().reverse().forEach(entry => {
            printContent += `<p style="color: ${entry.type === 'pay' ? 'red' : 'green'};">${entry.action}: ${entry.amount} د.أ - ${entry.time}</p>`;
        });
    }
    const printWindow = window.open('', '_blank');
    printWindow.document.write(`<html dir="rtl"><head><title>سجل ${name}</title><style>body{font-family:Cairo,sans-serif;}</style></head><body>${printContent}</body></html>`);
    printWindow.document.close();
    printWindow.print();
}

document.getElementById('namesList').addEventListener('change', updateDisplay);
updateDropdown();
</script>
</body>
</html>
