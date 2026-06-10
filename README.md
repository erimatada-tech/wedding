<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>結婚式準備マネージャー Cloud</title>
    <style>
        body { font-family: 'Helvetica Neue', Arial, sans-serif; background-color: #f7f9fa; color: #333; margin: 0; padding: 20px; }
        .container { max-width: 900px; margin: 0 auto; background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); }
        h1 { text-align: center; color: #d4a373; margin-bottom: 30px; }
        
        /* タブ */
        .tabs { display: flex; justify-content: center; margin-bottom: 25px; border-bottom: 2px solid #e0e0e0; }
        .tab-btn { background: none; border: none; padding: 10px 20px; font-size: 16px; cursor: pointer; color: #888; transition: 0.3s; }
        .tab-btn.active { color: #d4a373; border-bottom: 3px solid #d4a373; font-weight: bold; }
        .content-section { display: none; }
        .content-section.active { display: block; }
        
        /* 入力フォーム共通 */
        .form-container { background: #fafafa; padding: 20px; border-radius: 8px; border: 1px solid #eee; margin-bottom: 25px; }
        .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; margin-bottom: 15px; }
        .form-grid.edit-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px; margin-bottom: 10px; }
        .form-group { display: flex; flex-direction: column; }
        .form-group label { font-size: 12px; font-weight: bold; color: #666; margin-bottom: 5px; }
        .form-group.full-width { grid-column: span 2; }
        @media (max-width: 600px) { .form-group.full-width { grid-column: span 1; } }
        
        input, select, textarea { padding: 10px; border: 1px solid #ccc; border-radius: 6px; font-size: 14px; box-sizing: border-box; width: 100%; }
        textarea { resize: vertical; height: 60px; }
        
        button { background-color: #d4a373; color: white; border: none; padding: 10px 20px; border-radius: 6px; cursor: pointer; font-size: 14px; font-weight: bold; }
        button:hover { background-color: #c39262; }
        .submit-btn-wrapper { text-align: right; }
        
        /* カウンターボード */
        .counter-board { display: flex; gap: 15px; margin-bottom: 25px; justify-content: space-between; flex-wrap: wrap; }
        .counter-card { flex: 1; min-width: 140px; background: #fafafa; padding: 15px; border-radius: 8px; text-align: center; border: 1px solid #eee; }
        .counter-card .num { font-size: 24px; font-weight: bold; margin-top: 5px; color: #444; }
        .counter-card.total { border-left: 5px solid #d4a373; }
        .counter-card.未着手, .counter-card.未確定 { border-left: 5px solid #fa5252; }
        .counter-card.進行中, .counter-card.連絡済 { border-left: 5px solid #228be6; }
        .counter-card.完了, .counter-card.確定 { border-left: 5px solid #40c057; }

        /* タスクカードスタイル */
        .task-card { background: white; border: 1px solid #e0e0e0; border-radius: 8px; padding: 20px; margin-bottom: 15px; box-shadow: 0 2px 5px rgba(0,0,0,0.02); }
        .task-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 10px; border-bottom: 1px dashed #eee; padding-bottom: 10px; flex-wrap: wrap; gap: 10px; }
        .task-title { font-size: 18px; font-weight: bold; color: #333; }
        .task-body { font-size: 14px; color: #555; line-height: 1.6; }
        .task-meta { margin-top: 10px; font-size: 12px; color: #888; display: flex; gap: 15px; flex-wrap: wrap; }
        .next-action-box { background: #fff9db; border-left: 4px solid #fab005; padding: 8px 12px; border-radius: 0 4px 4px 0; margin: 10px 0; font-size: 13px; }
        
        /* バッジ */
        .badge { padding: 4px 10px; border-radius: 20px; font-size: 12px; font-weight: bold; color: white; display: inline-block; }
        .status-未着手, .status-未確定 { background-color: #ffe3e3; color: #e03131; }
        .status-進行中, .status-連絡済 { background-color: #e7f5ff; color: #1c7ed6; }
        .status-完了, .status-確定 { background-color: #ebfbee; color: #099268; }
        .group-badge { background-color: #748ffc; border-radius: 4px; }
        
        /* ゲスト招待リストのスタイル */
        .guest-list-item { display: flex; justify-content: space-between; align-items: center; padding: 12px; border-bottom: 1px solid #eee; gap: 10px; flex-wrap: wrap; }
        .guest-info { display: flex; align-items: center; gap: 10px; }
        .guest-actions { display: flex; align-items: center; gap: 10px; }
        
        .edit-btn { background-color: #4dabf7; font-size: 12px; padding: 5px 10px; }
        .edit-btn:hover { background-color: #228be6; }
        .save-btn { background-color: #40c057; font-size: 12px; padding: 5px 10px; }
        .save-btn:hover { background-color: #2b8a3e; }
        .cancel-btn { background-color: #adb5bd; font-size: 12px; padding: 5px 10px; }
        .cancel-btn:hover { background-color: #868e96; }
        .delete-btn { background-color: #fa5252; font-size: 12px; padding: 5px 10px; }
        .delete-btn:hover { background-color: #e03131; }
        .task-actions { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
        .task-actions select { padding: 5px; font-size: 12px; width: auto; }
        
        /* 編集フォーム用調整 */
        .edit-form-grid { display: flex; flex-direction: column; gap: 10px; width: 100%; }
    </style>
</head>
<body>

<div class="container">
    <h1>Wedding Preparation</h1>
    
    <div class="tabs">
        <button class="tab-btn active" onclick="switchTab('tasks')">タスク管理</button>
        <button class="tab-btn" onclick="switchTab('guests')">ゲスト招待管理</button>
    </div>

    <div id="tasks-section" class="content-section active">
        <div class="counter-board">
            <div class="counter-card total"><div>総タスク数</div><div class="num" id="task-total">0件</div></div>
            <div class="counter-card 未着手"><div>未着手</div><div class="num" id="task-未着手">0件</div></div>
            <div class="counter-card 進行中"><div>進行中</div><div class="num" id="task-進行中">0件</div></div>
            <div class="counter-card 完了"><div>完了</div><div class="num" id="task-完了">0件</div></div>
        </div>

        <div class="form-container">
            <div class="form-grid">
                <div class="form-group">
                    <label for="task-title-input">タイトル * (必須)</label>
                    <input type="text" id="task-title-input" placeholder="例：ドレスの試着予約">
                </div>
                <div class="form-group">
                    <label for="task-deadline-input">期限</label>
                    <input type="date" id="task-deadline-input">
                </div>
                <div class="form-group">
                    <label for="task-status-input">進捗</label>
                    <select id="task-status-input">
                        <option value="未着手">未着手</option>
                        <option value="進行中">進行中</option>
                        <option value="完了">完了</option>
                    </select>
                </div>
                <div class="form-group full-width">
                    <label for="task-desc-input">詳細</label>
                    <textarea id="task-desc-input" placeholder="例：Aショップ、14時予約。"></textarea>
                </div>
                <div class="form-group full-width">
                    <label for="task-next-input">ネクストアクション（次にすぐやること）</label>
                    <input type="text" id="task-next-input" placeholder="例：店舗に確認の電話を入れる">
                </div>
            </div>
            <div class="submit-btn-wrapper">
                <button onclick="addTask()">タスクを追加</button>
            </div>
        </div>
        
        <div id="task-list-container"></div>
    </div>

    <div id="guests-section" class="content-section">
        <div class="counter-board">
            <div class="counter-card total"><div>総招待候補</div><div class="num" id="count-total">0人</div></div>
            <div class="counter-card 未確定"><div>未確定</div><div class="num" id="count-未確定">0人</div></div>
            <div class="counter-card 連絡済"><div>連絡済</div><div class="num" id="count-連絡済">0人</div></div>
            <div class="counter-card 確定"><div>確定（出席）</div><div class="num" id="count-確定">0人</div></div>
        </div>

        <div class="form-container">
            <div class="form-grid">
                <div class="form-group">
                    <label>ゲストのお名前</label>
                    <input type="text" id="guest-input" placeholder="ゲストのお名前">
                </div>
                <div class="form-group">
                    <label>グループ</label>
                    <select id="guest-group-input">
                        <option value="新郎親族">新郎親族</option>
                        <option value="新郎友人">新郎友人</option>
                        <option value="新郎仕事">新郎仕事</option>
                        <option value="新婦親族">新婦親族</option>
                        <option value="新婦友人">新婦友人</option>
                        <option value="新婦仕事">新婦仕事</option>
                        <option value="その他">その他</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>ステータス</label>
                    <select id="guest-status-input">
                        <option value="未確定">未確定</option>
                        <option value="連絡済">連絡済</option>
                        <option value="確定">確定</option>
                    </select>
                </div>
            </div>
            <div class="submit-btn-wrapper">
                <button onclick="addGuest()">ゲストを追加</button>
            </div>
        </div>
        
        <div id="guest-list-container" style="background: white; border-radius: 8px;"></div>
    </div>
</div>

<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-app.js";
    import { getFirestore, collection, addDoc, updateDoc, deleteDoc, doc, onSnapshot, query, orderBy } from "https://www.gstatic.com/firebasejs/10.8.0/firebase-firestore.js";

    // ⚠️【最重要】ここをご自身のFirebaseコンソール画面のキーにすべて書き換えてください！
    const firebaseConfig = {
        apiKey: "YOUR_API_KEY",
        authDomain: "YOUR_AUTH_DOMAIN",
        projectId: "YOUR_PROJECT_ID",
        storageBucket: "YOUR_STORAGE_BUCKET",
        messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
        appId: "YOUR_APP_ID"
    };

    // Firebase初期化
    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);

    // データ管理用の配列
    let tasks = [];
    let guests = [];
    let editingTaskId = null; 
    let editingGuestId = null;

    // タブ切り替え（グローバルに公開）
    window.switchTab = function(tabName) {
        document.querySelectorAll('.tab-btn').forEach(btn => btn.classList.remove('active'));
        document.querySelectorAll('.content-section').forEach(sec => sec.classList.remove('active'));
        
        if(event && event.currentTarget) {
            event.currentTarget.classList.add('active');
        }
        document.getElementById(`${tabName}-section`).classList.add('active');
    }

    // --- 1. タスク管理機能（クラウド同期版） ---
    const qTasks = query(collection(db, "tasks"), orderBy("createdAt", "desc"));
    onSnapshot(qTasks, (snapshot) => {
        tasks = [];
        snapshot.forEach((doc) => {
            tasks.push({ id: doc.id, ...doc.data() });
        });
        renderTasks();
    });

    function updateTaskCounters() {
        const total = tasks.length;
        const michakushu = tasks.filter(t => t.status === '未着手').length;
        const shinkouchu = tasks.filter(t => t.status === '進行中').length;
        const kanryo = tasks.filter(t => t.status === '完了').length;

        document.getElementById('task-total').innerText = `${total}件`;
        document.getElementById('task-未着手').innerText = `${michakushu}件`;
        document.getElementById('task-進行中').innerText = `${shinkouchu}件`;
        document.getElementById('task-完了').innerText = `${kanryo}件`;
    }

    function renderTasks() {
        const container = document.getElementById('task-list-container');
        container.innerHTML = '';
        
        if (tasks.length === 0) {
            container.innerHTML = '<p style="text-align:center; color:#999; margin-top:20px;">登録されたタスクはありません。</p>';
        }

        tasks.forEach((task) => {
            const card = document.createElement('div');
            card.className = 'task-card';
            
            if (editingTaskId === task.id) {
                card.innerHTML = `
                    <div class="edit-form-grid">
                        <div class="form-group"><label>タイトル</label><input type="text" id="edit-title-${task.id}" value="${task.title}"></div>
                        <div class="form-group"><label>期限</label><input type="date" id="edit-deadline-${task.id}" value="${task.deadline || ''}"></div>
                        <div class="form-group"><label>詳細</label><textarea id="edit-desc-${task.id}">${task.desc || ''}</textarea></div>
                        <div class="form-group"><label>ネクストアクション</label><input type="text" id="edit-next-${task.id}" value="${task.next || ''}"></div>
                        <div style="text-align: right; margin-top: 10px;">
                            <button class="save-btn" onclick="saveTask('${task.id}')">保存</button>
                            <button class="cancel-btn" onclick="cancelEditTask()">キャンセル</button>
                        </div>
                    </div>
                `;
            } else {
                const deadlineText = task.deadline ? task.deadline : '未設定';
                const descText = task.desc ? task.desc.replace(/\n/g, '<br>') : '<span style="color:#ccc;">なし</span>';
                const nextActionHtml = task.next ? `<div class="next-action-box"><strong>ネクストアクション:</strong> ${task.next}</div>` : '';

                card.innerHTML = `
                    <div class="task-header">
                        <div class="task-title">${task.title}</div>
                        <div class="task-actions">
                            <select onchange="updateTaskStatus('${task.id}', this.value)">
                                <option value="未着手" ${task.status === '未着手' ? 'selected' : ''}>未着手</option>
                                <option value="進行中" ${task.status === '進行中' ? 'selected' : ''}>進行中</option>
                                <option value="完了" ${task.status === '完了' ? 'selected' : ''}>完了</option>
                            </select>
                            <span class="badge status-${task.status}">${task.status}</span>
                            <button class="edit-btn" onclick="enterEditModeTask('${task.id}')">編集</button>
                            <button class="delete-btn" onclick="deleteTask('${task.id}')">削除</button>
                        </div>
                    </div>
                    <div class="task-body">
                        <div><strong>詳細:</strong><br>${descText}</div>
                        ${nextActionHtml}
                    </div>
                    <div class="task-meta">
                        <div>📅 <strong>期限:</strong> ${deadlineText}</div>
                    </div>
                `;
            }
            container.appendChild(card);
        });
        updateTaskCounters();
    }

    window.addTask = async function() {
        const titleInput = document.getElementById('task-title-input');
        const deadlineInput = document.getElementById('task-deadline-input');
        const statusInput = document.getElementById('task-status-input');
        const descInput = document.getElementById('task-desc-input');
        const nextInput = document.getElementById('task-next-input');
        
        if (!titleInput.value.trim()) {
            alert('タイトルを入力してください。');
            return;
        }
        
        await addDoc(collection(db, "tasks"), {
            title: titleInput.value,
            deadline: deadlineInput.value || '',
            status: statusInput.value,
            desc: descInput.value || '',
            next: nextInput.value || '',
            createdAt: new Date()
        });
        
        titleInput.value = '';
        deadlineInput.value = '';
        statusInput.value = '未着手';
        descInput.value = '';
        nextInput.value = '';
    }

    window.enterEditModeTask = function(id) {
        editingTaskId = id;
        renderTasks();
    }

    window.cancelEditTask = function() {
        editingTaskId = null;
        renderTasks();
    }

    window.saveTask = async function(id) {
        const newTitle = document.getElementById(`edit-title-${id}`).value;
        if (!newTitle.trim()) {
            alert('タイトルは空欄にできません。');
            return;
        }
        
        const taskRef = doc(db, "tasks", id);
        await updateDoc(taskRef, {
            title: newTitle,
            deadline: document.getElementById(`edit-deadline-${id}`).value,
            desc: document.getElementById(`edit-desc-${id}`).value,
            next: document.getElementById(`edit-next-${id}`).value
        });
        
        editingTaskId = null;
    }

    window.updateTaskStatus = async function(id, newStatus) {
        const taskRef = doc(db, "tasks", id);
        await updateDoc(taskRef, { status: newStatus });
    }

    window.deleteTask = async function(id) {
        const target = tasks.find(t => t.id === id);
        if(confirm(`「${target.title}」を削除しますか？`)) {
            await deleteDoc(doc(db, "tasks", id));
        }
    }

    // --- 2. ゲスト管理機能（クラウド同期・編集機能付き強化版） ---
    const qGuests = query(collection(db, "guests"), orderBy("createdAt", "asc"));
    onSnapshot(qGuests, (snapshot) => {
        guests = [];
        snapshot.forEach((doc) => {
            guests.push({ id: doc.id, ...doc.data() });
        });
        renderGuests();
    });

    function updateGuestCounters() {
        const total = guests.length;
        const mikatei = guests.filter(g => g.status === '未確定').length;
        const renraku = guests.filter(g => g.status === '連絡済').length;
        const kakutei = guests.filter(g => g.status === '確定').length;

        document.getElementById('count-total').innerText = `${total}人`;
        document.getElementById('count-未確定').innerText = `${mikatei}人`;
        document.getElementById('count-連絡済').innerText = `${renraku}人`;
        document.getElementById('count-確定').innerText = `${kakutei}人`;
    }

    function renderGuests() {
        const container = document.getElementById('guest-list-container');
        container.innerHTML = '';
        
        if (guests.length === 0) {
            container.innerHTML = '<p style="text-align:center; color:#999; padding:20px 0;">登録されたゲストはいません。</p>';
        }

        guests.forEach((guest) => {
            const div = document.createElement('div');
            div.className = 'guest-list-item';
            
            if (editingGuestId === guest.id) {
                // ゲストのインライン編集モード
                div.innerHTML = `
                    <div class="form-grid edit-grid" style="width: 100%;">
                        <div class="form-group"><input type="text" id="edit-guest-name-${guest.id}" value="${guest.name}"></div>
                        <div class="form-group">
                            <select id="edit-guest-group-${guest.id}">
                                <option value="新郎親族" ${guest.group === '新郎親族' ? 'selected' : ''}>新郎親族</option>
                                <option value="新郎友人" ${guest.group === '新郎友人' ? 'selected' : ''}>新郎友人</option>
                                <option value="新郎仕事" ${guest.group === '新郎仕事' ? 'selected' : ''}>新郎仕事</option>
                                <option value="新婦親族" ${guest.group === '新婦親族' ? 'selected' : ''}>新婦親族</option>
                                <option value="新婦友人" ${guest.group === '新婦友人' ? 'selected' : ''}>新婦友人</option>
                                <option value="新婦仕事" ${guest.group === '新婦仕事' ? 'selected' : ''}>新婦仕事</option>
                                <option value="その他" ${guest.group === 'その他' ? 'selected' : ''}>その他</option>
                            </select>
                        </div>
                        <div style="text-align: right; display: flex; gap: 5px; align-items: center; justify-content: flex-end;">
                            <button class="save-btn" onclick="saveGuest('${guest.id}')">保存</button>
                            <button class="cancel-btn" onclick="cancelEditGuest()">✕</button>
                        </div>
                    </div>
                `;
            } else {
                // 通常表示
                div.innerHTML = `
                    <div class="guest-info">
                        <span class="badge group-badge">${guest.group}</span>
                        <strong>${guest.name}</strong> 様
                    </div>
                    <div class="guest-actions">
                        <select onchange="updateGuestStatus('${guest.id}', this.value)">
                            <option value="未確定" ${guest.status === '未確定' ? 'selected' : ''}>未確定</option>
                            <option value="連絡済" ${guest.status === '連絡済' ? 'selected' : ''}>連絡済</option>
                            <option value="確定" ${guest.status === '確定' ? 'selected' : ''}>確定</option>
                        </select>
                        <span class="badge status-badge status-${guest.status}">${guest.status}</span>
                        <button class="edit-btn" onclick="enterEditModeGuest('${guest.id}')">編集</button>
                        <button class="delete-btn" onclick="deleteGuest('${guest.id}')">削除</button>
                    </div>
                `;
            }
            container.appendChild(div);
        });
        updateGuestCounters();
    }

    window.addGuest = async function() {
        const nameInput = document.getElementById('guest-input');
        const groupInput = document.getElementById('guest-group-input');
        const statusInput = document.getElementById('guest-status-input');
        
        if (!nameInput.value.trim()) {
            alert('ゲストのお名前を入力してください。');
            return;
        }
        
        await addDoc(collection(db, "guests"), {
            name: nameInput.value,
            group: groupInput.value,
            status: statusInput.value,
            createdAt: new Date()
        });
        
        nameInput.value = '';
    }

    window.enterEditModeGuest = function(id) {
        editingGuestId = id;
        renderGuests();
    }

    window.cancelEditGuest = function() {
        editingGuestId = null;
        renderGuests();
    }

    window.saveGuest = async function(id) {
        const newName = document.getElementById(`edit-guest-name-${id}`).value;
        const newGroup = document.getElementById(`edit-guest-group-${id}`).value;
        
        if (!newName.trim()) {
            alert('お名前は空欄にできません。');
            return;
        }
        
        const guestRef = doc(db, "guests", id);
        await updateDoc(guestRef, {
            name: newName,
            group: newGroup
        });
        
        editingGuestId = null;
    }

    window.updateGuestStatus = async function(id, newStatus) {
        const guestRef = doc(db, "guests", id);
        await updateDoc(guestRef, { status: newStatus });
    }

    window.deleteGuest = async function(id) {
        const target = guests.find(g => g.id === id);
        if(confirm(`${target.name}様をリストから削除しますか？`)) {
            await deleteDoc(doc(db, "guests", id));
        }
    }
</script>
</body>
</html>
