<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Zakwan's Pro Companion</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary: #00f2ff; /* Neon Cyan */
            --secondary: #7000ff; /* Neon Purple */
            --bg-dark: #050b14; /* Super Dark Blue */
            --card-bg: #0f1c2e;
            --text-light: #e2e8f0;
        }

        body {
            margin: 0;
            padding: 0;
            font-family: 'Segoe UI', sans-serif;
            background-color: var(--bg-dark);
            color: var(--text-light);
            height: 100vh;
            display: flex;
            flex-direction: column;
            overflow: hidden;
        }

        /* --- HEADER --- */
        header {
            padding: 20px;
            background: linear-gradient(180deg, rgba(15,28,46,0.9) 0%, rgba(5,11,20,0) 100%);
            text-align: center;
        }

        .main-clock {
            font-family: 'Orbitron', sans-serif;
            font-size: 3rem;
            color: var(--primary);
            text-shadow: 0 0 15px rgba(0, 242, 255, 0.4);
            letter-spacing: 2px;
        }

        .greeting {
            font-size: 1rem;
            color: #94a3b8;
            margin-top: 5px;
        }

        /* --- MAIN CONTENT --- */
        main {
            flex: 1;
            overflow-y: auto;
            padding: 20px;
            padding-bottom: 90px; /* Space for Navbar */
        }

        .tab-content { display: none; animation: slideUp 0.3s ease; }
        .tab-content.active { display: block; }

        @keyframes slideUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* --- CARDS DESIGN --- */
        .card {
            background: var(--card-bg);
            border: 1px solid #1e293b;
            border-radius: 20px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            position: relative;
            overflow: hidden;
        }
        
        .card::before {
            content: '';
            position: absolute;
            top: 0; left: 0; width: 4px; height: 100%;
            background: var(--primary);
        }

        h2 { margin: 0 0 15px 0; font-size: 1.2rem; color: var(--primary); display: flex; align-items: center; gap: 10px; }

        /* --- INPUTS & BUTTONS --- */
        input {
            background: #1e293b;
            border: 1px solid #334155;
            color: white;
            padding: 12px;
            border-radius: 10px;
            width: 100%;
            box-sizing: border-box;
            outline: none;
            font-size: 1rem;
        }

        input:focus { border-color: var(--primary); }

        button {
            background: linear-gradient(90deg, var(--secondary), var(--primary));
            border: none;
            color: white;
            padding: 12px;
            border-radius: 50px;
            width: 100%;
            font-weight: bold;
            margin-top: 10px;
            cursor: pointer;
            box-shadow: 0 4px 10px rgba(112, 0, 255, 0.3);
            transition: transform 0.1s;
        }

        button:active { transform: scale(0.96); }
        button.red-btn { background: linear-gradient(90deg, #ff416c, #ff4b2b); }

        /* --- FOCUS MODE (CUSTOM) --- */
        .focus-display {
            font-family: 'Orbitron', sans-serif;
            font-size: 4rem;
            text-align: center;
            color: #fff;
            margin: 20px 0;
            text-shadow: 0 0 20px var(--secondary);
        }

        .focus-controls {
            display: flex;
            gap: 10px;
        }

        /* --- SHORTCUTS GRID --- */
        .shortcuts-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 15px;
        }

        .shortcut-btn {
            background: #1e293b;
            padding: 15px;
            border-radius: 15px;
            text-align: center;
            text-decoration: none;
            color: white;
            transition: 0.3s;
            border: 1px solid transparent;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 8px;
        }

        .shortcut-btn:hover {
            border-color: var(--primary);
            background: #253347;
        }

        .shortcut-btn i { font-size: 1.5rem; color: var(--primary); }

        /* --- EXPENSE TRACKER --- */
        .expense-row {
            display: flex;
            justify-content: space-between;
            padding: 10px 0;
            border-bottom: 1px solid #334155;
        }
        .total-box {
            text-align: center;
            font-size: 1.5rem;
            margin: 15px 0;
            color: #4ade80; /* Green */
        }

        /* --- NAVBAR --- */
        .navbar {
            position: fixed;
            bottom: 0;
            width: 100%;
            background: #0f172a;
            display: flex;
            justify-content: space-around;
            padding: 15px 0;
            border-top: 1px solid #334155;
            z-index: 100;
        }

        .nav-item {
            color: #64748b;
            text-align: center;
            font-size: 0.75rem;
            cursor: pointer;
            width: 25%;
        }

        .nav-item i {
            display: block;
            font-size: 1.4rem;
            margin-bottom: 4px;
            transition: 0.3s;
        }

        .nav-item.active { color: var(--primary); }
        .nav-item.active i { transform: translateY(-3px); text-shadow: 0 0 10px var(--primary); }

    </style>
</head>
<body>

    <header>
        <div class="main-clock" id="clock">00:00</div>
        <div class="greeting" id="greeting">Welcome Back, Zakwan</div>
    </header>

    <main>
        <div id="home" class="tab-content active">
            <div class="card">
                <h2>🚀 Quick Links</h2>
                <div class="shortcuts-grid">
                    <a href="https://studio.youtube.com" target="_blank" class="shortcut-btn">
                        <i class="fab fa-youtube"></i>
                        <span>YT Studio</span>
                    </a>
                    <a href="https://chatgpt.com" target="_blank" class="shortcut-btn">
                        <i class="fas fa-robot"></i>
                        <span>ChatGPT</span>
                    </a>
                    <a href="https://www.canva.com" target="_blank" class="shortcut-btn">
                        <i class="fas fa-paint-brush"></i>
                        <span>Canva</span>
                    </a>
                    <a href="https://instagram.com" target="_blank" class="shortcut-btn">
                        <i class="fab fa-instagram"></i>
                        <span>Instagram</span>
                    </a>
                </div>
            </div>

            <div class="card">
                <h2>💡 Daily Motivation</h2>
                <p id="quote" style="font-style: italic; color: #cbd5e1;">"Loading..."</p>
            </div>
        </div>

        <div id="focus" class="tab-content">
            <div class="card" style="text-align: center;">
                <h2>🎯 Custom Focus Timer</h2>
                <p style="color:#94a3b8; font-size:0.9rem;">Set your minutes & get to work!</p>
                
                <div class="focus-display" id="timer-display">25:00</div>
                
                <input type="number" id="custom-min" placeholder="Enter Minutes (e.g. 45)" style="text-align:center; margin-bottom:10px;">
                
                <div class="focus-controls">
                    <button onclick="startTimer()">START</button>
                    <button onclick="resetTimer()" class="red-btn">RESET</button>
                </div>
            </div>
        </div>

        <div id="money" class="tab-content">
            <div class="card">
                <h2>💰 Daily Expenses</h2>
                <div class="total-box">Total: ₹<span id="total-expense">0</span></div>
                
                <div style="display:flex; gap:5px;">
                    <input type="text" id="expense-desc" placeholder="Item (e.g. Burger)">
                    <input type="number" id="expense-amount" placeholder="₹" style="width: 80px;">
                </div>
                <button onclick="addExpense()">Add Expense</button>

                <div id="expense-list" style="margin-top: 15px;">
                    </div>
            </div>
        </div>

        <div id="tasks" class="tab-content">
            <div class="card">
                <h2>📝 To-Do List</h2>
                <div style="display:flex; gap:5px;">
                    <input type="text" id="task-input" placeholder="New Task...">
                    <button style="width:auto;" onclick="addTask()">Add</button>
                </div>
                <div id="task-list" style="margin-top: 15px;"></div>
            </div>
        </div>
    </main>

    <nav class="navbar">
        <div class="nav-item active" onclick="switchTab('home', this)">
            <i class="fas fa-home"></i> Home
        </div>
        <div class="nav-item" onclick="switchTab('focus', this)">
            <i class="fas fa-hourglass-half"></i> Focus
        </div>
        <div class="nav-item" onclick="switchTab('money', this)">
            <i class="fas fa-wallet"></i> Money
        </div>
        <div class="nav-item" onclick="switchTab('tasks', this)">
            <i class="fas fa-list-check"></i> Tasks
        </div>
    </nav>

    <script>
        // --- 1. CLOCK ---
        function updateClock() {
            const now = new Date();
            document.getElementById('clock').innerText = now.toLocaleTimeString([], {hour: '2-digit', minute:'2-digit'});
        }
        setInterval(updateClock, 1000);
        updateClock();

        // --- 2. TABS SWITCHING ---
        function switchTab(tabId, navEl) {
            document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
            document.querySelectorAll('.nav-item').forEach(el => el.classList.remove('active'));
            document.getElementById(tabId).classList.add('active');
            navEl.classList.add('active');
        }

        // --- 3. FOCUS TIMER (CUSTOM) ---
        let timerInterval;
        let timeLeft;
        let isRunning = false;

        function updateTimerDisplay() {
            const m = Math.floor(timeLeft / 60);
            const s = timeLeft % 60;
            document.getElementById('timer-display').innerText = 
                `${m.toString().padStart(2, '0')}:${s.toString().padStart(2, '0')}`;
        }

        function startTimer() {
            if (isRunning) return;
            
            // Get custom time or default to 25
            const customInput = document.getElementById('custom-min').value;
            if (!timeLeft) {
                timeLeft = (customInput ? parseInt(customInput) : 25) * 60;
            }

            isRunning = true;
            updateTimerDisplay(); // Update immediately
            
            timerInterval = setInterval(() => {
                if (timeLeft > 0) {
                    timeLeft--;
                    updateTimerDisplay();
                } else {
                    clearInterval(timerInterval);
                    isRunning = false;
                    alert("⏰ Time is Up, Zakwan!");
                    document.getElementById('timer-display').style.color = "#ff416c";
                }
            }, 1000);
        }

        function resetTimer() {
            clearInterval(timerInterval);
            isRunning = false;
            timeLeft = null;
            document.getElementById('timer-display').innerText = "00:00";
            document.getElementById('timer-display').style.color = "#fff";
            document.getElementById('custom-min').value = "";
        }

        // --- 4. EXPENSE TRACKER ---
        function loadExpenses() {
            const expenses = JSON.parse(localStorage.getItem('expenses') || '[]');
            const list = document.getElementById('expense-list');
            list.innerHTML = '';
            let total = 0;

            expenses.forEach((ex, i) => {
                total += ex.amount;
                list.innerHTML += `
                    <div class="expense-row">
                        <span>${ex.desc}</span>
                        <span>₹${ex.amount} <i class="fas fa-trash" style="color:red; margin-left:10px; cursor:pointer;" onclick="delExpense(${i})"></i></span>
                    </div>
                `;
            });
            document.getElementById('total-expense').innerText = total;
        }

        function addExpense() {
            const desc = document.getElementById('expense-desc').value;
            const amount = parseFloat(document.getElementById('expense-amount').value);
            if (!desc || !amount) return;

            const expenses = JSON.parse(localStorage.getItem('expenses') || '[]');
            expenses.push({ desc, amount });
            localStorage.setItem('expenses', JSON.stringify(expenses));
            
            document.getElementById('expense-desc').value = '';
            document.getElementById('expense-amount').value = '';
            loadExpenses();
        }

        function delExpense(index) {
            const expenses = JSON.parse(localStorage.getItem('expenses') || '[]');
            expenses.splice(index, 1);
            localStorage.setItem('expenses', JSON.stringify(expenses));
            loadExpenses();
        }

        // --- 5. TASKS ---
        function loadTasks() {
            const tasks = JSON.parse(localStorage.getItem('tasks') || '[]');
            const list = document.getElementById('task-list');
            list.innerHTML = '';
            tasks.forEach((t, i) => {
                list.innerHTML += `
                    <div style="display:flex; justify-content:space-between; padding:10px; border-bottom:1px solid #334155;">
                        <span>${t}</span>
                        <button style="width:auto; background:red; padding:5px 10px; margin:0;" onclick="delTask(${i})">X</button>
                    </div>`;
            });
        }

        function addTask() {
            const val = document.getElementById('task-input').value;
            if (!val) return;
            const tasks = JSON.parse(localStorage.getItem('tasks') || '[]');
            tasks.push(val);
            localStorage.setItem('tasks', JSON.stringify(tasks));
            document.getElementById('task-input').value = '';
            loadTasks();
        }

        function delTask(i) {
            const tasks = JSON.parse(localStorage.getItem('tasks') || '[]');
            tasks.splice(i, 1);
            localStorage.setItem('tasks', JSON.stringify(tasks));
            loadTasks();
        }

        // --- 6. QUOTE ---
        const quotes = [
            "Business is not about money, it's about freedom.",
            "Focus on being productive instead of busy.",
            "Zakwan, aaj ka din tera hai!",
            "Do it now. Sometimes 'later' becomes 'never'."
        ];
        document.getElementById('quote').innerText = quotes[Math.floor(Math.random() * quotes.length)];

        // Initialize
        loadExpenses();
        loadTasks();
    </script>
</body>
</html>
