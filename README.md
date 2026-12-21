<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>صفصف — رفع فيديو إلى تيليغرام</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: #090b0f;
      color: #f3f4f6;
      font-family: system-ui, -apple-system, sans-serif;
    }
    .card {
      width: min(92vw, 420px);
      background: #12161f;
      border: 1px solid #262e3d;
      border-radius: 16px;
      padding: 24px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, .5);
    }
    h1 { margin: 0 0 6px; font-size: 1.2rem; }
    .sub { margin: 0 0 16px; font-size: .85rem; color: #94a3b8; }
    label { display: block; margin: 12px 0 6px; font-size: .9rem; color: #cbd5e1; }
    input, button {
      width: 100%;
      border-radius: 10px;
      padding: 12px;
      font-size: .95rem;
    }
    input {
      background: #0b0e14;
      color: #fff;
      border: 1px solid #2c3648;
    }
    button {
      margin-top: 16px;
      background: #2563eb;
      color: #fff;
      border: 0;
      font-weight: 700;
      cursor: pointer;
    }
    button:disabled { opacity: .6; cursor: not-allowed; }
    .status {
      margin-top: 14px;
      font-size: .9rem;
      line-height: 1.5;
      word-break: break-word;
      color: #e2e8f0;
    }
  </style>
</head>
<body>
  <div class="card">
    <h1>رفع فيديو إلى تيليغرام</h1>
    <p class="sub">إدارة: صفصف (@r_3_4)</p>

    <form id="uploadForm">
      <label for="chatId">Chat ID</label>
      <input id="chatId" name="chat_id" type="text" placeholder="مثال: 123456789" required />

      <label for="video">ملف الفيديو</label>
      <input id="video" name="video" type="file" accept="video/*" required />

      <button id="submitBtn" type="submit">إرسال الفيديو</button>
    </form>

    <div id="status" class="status"></div>
  </div>

  <script>
    const WORKER_URL = "https://mute-block-4cfc.sfsf78832.workers.dev";
    const form = document.getElementById("uploadForm");
    const statusEl = document.getElementById("status");
    const btn = document.getElementById("submitBtn");

    form.addEventListener("submit", async (e) => {
      e.preventDefault();
      const fd = new FormData(form);
      btn.disabled = true;
      statusEl.textContent = "جاري الرفع...";

      try {
        const res = await fetch(WORKER_URL, { method: "POST", body: fd });
        const text = await res.text();
        statusEl.textContent = res.ok
          ? `تم الإرسال: ${text}`
          : `خطأ (${res.status}): ${text}`;
      } catch (err) {
        statusEl.textContent = `تعذر الاتصال: ${err.message}`;
      } finally {
        btn.disabled = false;
      }
    });
  </script>
</body>
</html>
