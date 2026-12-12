<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>بيئة بايثون + تثبيت المكتبات + المساعد التوجيهي</title>
    <script src="https://cdn.jsdelivr.net/pyodide/v0.26.4/full/pyodide.js"></script>
    <style>
        :root {
            --bg-main: #0f172a;
            --bg-panel: #1e293b;
            --bg-editor: #0b1120;
            --border: #334155;
            --text-main: #f8fafc;
            --text-muted: #94a3b8;
            --accent: #38bdf8;
            --ghost: rgba(148, 163, 184, 0.36);
            --success: #22c55e;
            --warning: #f59e0b;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
            background-color: var(--bg-main);
            color: var(--text-main);
            height: 100vh;
            display: flex;
            flex-direction: column;
        }
        header {
            background-color: var(--bg-panel);
            padding: 10px 18px;
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            gap: 10px;
        }
        .brand {
            font-size: 1.08rem;
            font-weight: bold;
            color: var(--accent);
        }
        .controls {
            display: flex;
            gap: 8px;
            flex-wrap: wrap;
            align-items: center;
        }
        input.pkg-input {
            padding: 7px 11px;
            border-radius: 6px;
            border: 1px solid var(--border);
            background-color: var(--bg-editor);
            color: var(--text-main);
            font-size: 0.88rem;
            width: 170px;
            direction: ltr;
            text-align: left;
        }
        input.pkg-input:focus { outline: none; border-color: var(--accent); }
        button, select {
            padding: 7px 12px;
            border-radius: 6px;
            border: 1px solid var(--border);
            background-color: var(--bg-main);
            color: var(--text-main);
            font-size: 0.88rem;
            cursor: pointer;
            transition: 0.2s;
        }
        button:hover, select:hover { border-color: var(--accent); }
        .btn-install {
            background-color: var(--accent);
            color: #082f49;
            font-weight: bold;
            border: none;
        }
        .btn-install:hover { background-color: #0ea5e9; }
        .btn-run {
            background-color: var(--success);
            color: #052e16;
            font-weight: bold;
            border: none;
        }
        .btn-run:hover { background-color: #16a34a; }
        .btn-clear { color: #fca5a5; }

        .pkg-bar {
            background-color: #162032;
            padding: 6px 18px;
            border-bottom: 1px solid var(--border);
            font-size: 0.82rem;
            color: var(--text-muted);
            display: flex;
            align-items: center;
            gap: 8px;
            flex-wrap: wrap;
        }
        .pkg-tag {
            background-color: rgba(56, 189, 248, 0.14);
            color: #7dd3fc;
            border: 1px solid rgba(56, 189, 248, 0.3);
            padding: 2px 8px;
            border-radius: 999px;
            font-family: monospace;
            font-size: 0.78rem;
        }

        .workspace {
            display: grid;
            grid-template-columns: 1fr 1fr;
            flex: 1;
            overflow: hidden;
        }
        @media (max-width: 768px) {
            .workspace { grid-template-columns: 1fr; grid-template-rows: 1fr 1fr; }
        }
        .pane {
            display: flex;
            flex-direction: column;
            border-left: 1px solid var(--border);
            height: 100%;
            overflow: hidden;
        }
        .pane-header {
            background-color: var(--bg-panel);
            padding: 8px 15px;
            font-size: 0.84rem;
            color: var(--text-muted);
            border-bottom: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
        }

        .editor-wrapper {
            position: relative;
            flex: 1;
            background-color: var(--bg-editor);
            overflow: hidden;
            direction: ltr;
            text-align: left;
        }
        .ghost-layer, textarea#code {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            padding: 15px;
            font-family: "Consolas", "Courier New", monospace;
            font-size: 15px;
            line-height: 1.6;
            tab-size: 4;
            white-space: pre-wrap;
            word-wrap: break-word;
            overflow-y: auto;
            direction: ltr;
            text-align: left;
        }
        .ghost-layer {
            color: transparent;
            pointer-events: none;
            z-index: 1;
        }
        .ghost-hint {
            color: var(--ghost);
            background-color: rgba(56, 189, 248, 0.06);
            border-radius: 3px;
        }
        textarea#code {
            background: transparent;
            color: #e2e8f0;
            border: none;
            resize: none;
            outline: none;
            z-index: 2;
            caret-color: var(--accent);
        }

        pre#output {
            flex: 1;
            background-color: #020617;
            color: #a7f3d0;
            padding: 15px;
            font-family: "Consolas", "Courier New", monospace;
            font-size: 15px;
            line-height: 1.6;
            overflow-y: auto;
            white-space: pre-wrap;
            direction: ltr;
            text-align: left;
        }
        .error-text { color: #f87171; }
        .status-bar {
            background-color: var(--bg-panel);
            padding: 6px 15px;
            font-size: 0.82rem;
            color: var(--text-muted);
            border-top: 1px solid var(--border);
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 8px;
        }
        .guide-badge { color: var(--accent); font-weight: 500; }
    </style>
</head>
<body>

<header>
    <div class="brand">🐍 بايثون + مدير المكتبات + المساعد التوجيهي</div>
    <div class="controls">
        <input id="pkgName" class="pkg-input" type="text" placeholder="اسم المكتبة (مثلاً numpy)" onkeydown="if(event.key==='Enter') installPackage()" />
        <button class="btn-install" onclick="installPackage()">📦 تثبيت مكتبة</button>
        <select id="examples" onchange="loadExample()">
            <option value="">-- أمثلة جاهزة --</option>
            <option value="numpy">مكتبة numpy</option>
            <option value="func">تعريف دالة</option>
            <option value="input">إدخال المستخدم</option>
        </select>
        <button onclick="downloadCode()">💾 حفظ .py</button>
        <button class="btn-clear" onclick="clearOutput()">🗑️ مسح</button>
        <button class="btn-run" onclick="runPython()">▶ تشغيل (Ctrl+Enter)</button>
    </div>
</header>

<div class="pkg-bar">
    <span>المكتبات المثبّتة في الجلسة:</span>
    <div id="installedList" style="display:flex; gap:6px; flex-wrap:wrap;">
        <span style="color:#64748b;">لا توجد مكتبات إضافية مثبّتة بعد</span>
    </div>
</div>

<div class="workspace">
    <div class="pane">
        <div class="pane-header">
            <span>محرر الأكواد (main.py)</span>
            <span id="guide-note" class="guide-badge">المساعد التوجيهي نشط</span>
        </div>
        <div class="editor-wrapper">
            <div id="ghostLayer" class="ghost-layer" aria-hidden="true"></div>
            <textarea id="code" spellcheck="false" placeholder="اكتب كود بايثون هنا..."></textarea>
        </div>
    </div>
    <div class="pane">
        <div class="pane-header">
            <span>المخرجات والنتيجة (Console)</span>
            <span id="exec-time"></span>
        </div>
        <pre id="output">جاري تجهيز محرك Pyodide...</pre>
    </div>
</div>

<div class="status-bar">
    <span id="engine-status">⏳ جاري تحميل محرك بايثون (Pyodide)...</span>
    <span>قبول النص الشفاف: <strong>Tab</strong> أو <strong>→</strong> | تشغيل: <strong>Ctrl + Enter</strong></span>
</div>

<script>
    const codeArea = document.getElementById("code");
    const ghostLayer = document.getElementById("ghostLayer");
    const guideNote = document.getElementById("guide-note");
    const outputArea = document.getElementById("output");
    const statusText = document.getElementById("engine-status");
    const execTime = document.getElementById("exec-time");
    const installedList = document.getElementById("installedList");

    let pyodide = null;
    let pyodideReady = false;
    let currentGhostText = "";
    const installedPackages = new Set();

    const defaultCode = `# بعد تثبيت مكتبة مثل numpy من الأعلى، يمكنك استيرادها واستخدامها هنا
# جرّب كتابة print أو def أو import ولاحظ المساعد الشفاف

x = 10
print("قيمة x هي:", x)
`;

    function getGhostSuggestion(lineBeforeCursor) {
        const trimmedStart = lineBeforeCursor.replace(/^\s+/, "");

        if (/print$/.test(lineBeforeCursor)) {
            guideNote.textContent = "بعد print نحتاج قوسين () لوضع ما نريد طباعته";
            return `("نص أو متغير")`;
        }
        if (/input$/.test(lineBeforeCursor)) {
            guideNote.textContent = "أضف قوسين () ورسالة توضيحية للمستخدم";
            return `("أدخل قيمة: ")`;
        }
        if (/def$/.test(trimmedStart)) {
            guideNote.textContent = "بعد def نضع اسم الدالة ثم قوسين ونقطتين رأسيتين :";
            return ` اسم_الدالة(المدخلات):`;
        }
        if (/def\s+[a-zA-Z_]\w*$/.test(trimmedStart)) {
            guideNote.textContent = "أضف قوسي المعاملات () ثم نقطتين :";
            return `():`;
        }
        if (/def\s+[a-zA-Z_]\w*\([^)]*\)$/.test(trimmedStart)) {
            guideNote.textContent = "أنهِ رأس الدالة بنقطتين رأسيتين :";
            return `:`;
        }
        if (/for$/.test(trimmedStart)) {
            guideNote.textContent = "صيغة for الأساسية: متغير in نطاق/قائمة :";
            return ` i in range(5):`;
        }
        if (/if$/.test(trimmedStart)) {
            guideNote.textContent = "بعد if نكتب الشرط ثم نقطتين رأسيتين :";
            return ` الشرط:`;
        }
        if (/import\s+[a-zA-Z_]\w*$/.test(trimmedStart)) {
            guideNote.textContent = "يمكنك إعطاء المكتبة اسماً مختصراً عبر as";
            return ` as اسم_مختصر`;
        }
        if (/^[a-zA-Z_]\w*\s+$/.test(trimmedStart) && !/^(print|input|def|for|if|elif|else|return|while|import|from)$/.test(trimmedStart.trim())) {
            guideNote.textContent = "لإعطاء المتغير قيمة نستخدم علامة =";
            return `= قيمة`;
        }

        guideNote.textContent = "المساعد التوجيهي نشط";
        return "";
    }

    function escapeHtml(str) {
        return str.replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;");
    }

    function renderGhost() {
        const pos = codeArea.selectionStart;
        const text = codeArea.value;
        const beforeCursor = text.slice(0, pos);
        const afterCursor = text.slice(pos);
        const currentLineBefore = beforeCursor.split("\n").pop();

        currentGhostText = getGhostSuggestion(currentLineBefore);
        const ghostHtml = currentGhostText ? `<span class="ghost-hint">${escapeHtml(currentGhostText)}</span>` : "";
        ghostLayer.innerHTML = escapeHtml(beforeCursor) + ghostHtml + escapeHtml(afterCursor);
        ghostLayer.scrollTop = codeArea.scrollTop;
        ghostLayer.scrollLeft = codeArea.scrollLeft;
    }

    function updatePackageBadges() {
        if (installedPackages.size === 0) {
            installedList.innerHTML = `<span style="color:#64748b;">لا توجد مكتبات إضافية مثبّتة بعد</span>`;
            return;
        }
        installedList.innerHTML = "";
        installedPackages.forEach(pkg => {
            const span = document.createElement("span");
            span.className = "pkg-tag";
            span.textContent = pkg;
            installedList.appendChild(span);
        });
    }

    async function initPyodide() {
        try {
            pyodide = await loadPyodide({
                stdout: (msg) => { outputArea.textContent += msg + "\n"; },
                stderr: (msg) => {
                    outputArea.classList.add("error-text");
                    outputArea.textContent += msg + "\n";
                }
            });
            pyodideReady = true;
            statusText.textContent = "✅ محرك Pyodide جاهز (يدعم تثبيت المكتبات)";
            statusText.style.color = "#4ade80";
            outputArea.textContent = "جاهز للتشغيل وتثبيت المكتبات...";
        } catch (err) {
            statusText.textContent = "⚠️ فشل تحميل محرك Pyodide";
            statusText.style.color = "#f87171";
            outputArea.classList.add("error-text");
            outputArea.textContent = "تعذر تحميل Pyodide: " + err;
        }
    }

    async function installPackage() {
        const input = document.getElementById("pkgName");
        const pkg = input.value.trim();
        if (!pkg) return;

        if (!pyodideReady) {
            outputArea.classList.add("error-text");
            outputArea.textContent = "انتظر حتى يكتمل تحميل محرك بايثون أولاً.";
            return;
        }

        outputArea.classList.remove("error-text");
        outputArea.textContent = `📦 جاري تثبيت المكتبة: ${pkg} ...\n`;

        try {
            await pyodide.loadPackage("micropip");
            const micropip = pyodide.pyimport("micropip");
            await micropip.install(pkg);
            installedPackages.add(pkg);
            updatePackageBadges();
            outputArea.textContent += `✅ تم تثبيت "${pkg}" بنجاح! يمكنك الآن كتابة import ${pkg.split("[")[0]} وتشغيل الكود.\n`;
            input.value = "";
        } catch (err) {
            outputArea.classList.add("error-text");
            outputArea.textContent += `❌ تعذر تثبيت "${pkg}":\n${err}\n`;
        }
    }

    window.onload = function() {
        const saved = localStorage.getItem("my_python_pyodide_code");
        codeArea.value = saved ? saved : defaultCode;
        renderGhost();
        initPyodide();
    };

    codeArea.addEventListener("input", () => {
        localStorage.setItem("my_python_pyodide_code", codeArea.value);
        renderGhost();
    });

    codeArea.addEventListener("click", renderGhost);
    codeArea.addEventListener("keyup", (e) => {
        if (["ArrowUp", "ArrowDown", "ArrowLeft", "Home", "End"].includes(e.key)) {
            renderGhost();
        }
    });
    codeArea.addEventListener("scroll", () => {
        ghostLayer.scrollTop = codeArea.scrollTop;
        ghostLayer.scrollLeft = codeArea.scrollLeft;
    });

    codeArea.addEventListener("keydown", function(e) {
        const atEndOfLine = this.selectionStart === this.value.length || this.value[this.selectionStart] === "\n";
        if (currentGhostText && ((e.key === "Tab") || (e.key === "ArrowRight" && atEndOfLine))) {
            e.preventDefault();
            const pos = this.selectionStart;
            this.value = this.value.slice(0, pos) + currentGhostText + this.value.slice(pos);
            this.selectionStart = this.selectionEnd = pos + currentGhostText.length;
            localStorage.setItem("my_python_pyodide_code", this.value);
            renderGhost();
            return;
        }

        if (e.key === "Tab") {
            e.preventDefault();
            const start = this.selectionStart;
            const end = this.selectionEnd;
            this.value = this.value.substring(0, start) + "    " + this.value.substring(end);
            this.selectionStart = this.selectionEnd = start + 4;
            renderGhost();
        }

        if ((e.ctrlKey || e.metaKey) && e.key === "Enter") {
            e.preventDefault();
            runPython();
        }
    });

    async function runPython() {
        if (!pyodideReady) {
            outputArea.classList.add("error-text");
            outputArea.textContent = "محرك بايثون لم يكتمل تحميله بعد.";
            return;
        }

        outputArea.textContent = "";
        outputArea.classList.remove("error-text");
        const startTime = performance.now();

        try {
            // ربط input في بايثون بنافذة إدخال بسيطة
            pyodide.globals.set("js_prompt", (msg) => window.prompt(msg || "أدخل القيمة:"));
            await pyodide.runPythonAsync(`
import builtins
from js import js_prompt
def input(prompt=""):
    val = js_prompt(str(prompt))
    print(f"{prompt}{val if val is not None else ''}")
    return "" if val is None else str(val)
builtins.input = input
`);
            await pyodide.runPythonAsync(codeArea.value);
            const endTime = performance.now();
            execTime.textContent = `تم التنفيذ في ${((endTime - startTime) / 1000).toFixed(3)} ثانية`;
        } catch (err) {
            outputArea.classList.add("error-text");
            outputArea.textContent += "\n❌ خطأ برمجي:\n" + err.toString();
        }
    }

    function clearOutput() {
        outputArea.textContent = "";
        execTime.textContent = "";
    }

    function downloadCode() {
        const blob = new Blob([codeArea.value], { type: "text/x-python;charset=utf-8" });
        const link = document.createElement("a");
        link.href = URL.createObjectURL(blob);
        link.download = "my_script.py";
        link.click();
    }

    function loadExample() {
        const val = document.getElementById("examples").value;
        const samples = {
            numpy: `# ثبّت numpy أولاً من زر "تثبيت مكتبة" بالأعلى\nimport numpy as np\narr = np.array([10, 20, 30, 40])\nprint("المتوسط الحسابي:", np.mean(arr))`,
            func: `def add_nums(a, b):\n    return a + b\n\nprint("النتيجة:", add_nums(7, 5))`,
            input: `name = input("اكتب اسمك: ")\nprint("أهلاً", name)`
        };
        if (samples[val]) {
            codeArea.value = samples[val];
            localStorage.setItem("my_python_pyodide_code", codeArea.value);
            renderGhost();
        }
    }
</script>

</body>
</html>
# Python
Python interactive interface
