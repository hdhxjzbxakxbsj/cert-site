<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>التحقق من الشهادة | APEX Training</title>
  <style>
    :root {
      --navy: #0e2240;
      --green: #0a7a3e;
      --teal: #0b9b8a;
      --bg: #f4f6f9;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #64748b;
      --border: #e2e8f0;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif; }
    body { background: var(--bg); color: var(--text); line-height: 1.6; }

    .topbar {
      background: #fff;
      padding: 14px 20px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid var(--border);
    }
    .lang-btn {
      border: 1.5px solid var(--navy);
      background: #fff;
      color: var(--navy);
      padding: 6px 16px;
      border-radius: 6px;
      font-weight: 700;
      font-size: 14px;
      cursor: pointer;
    }
    .logo {
      font-size: 26px;
      font-weight: 900;
      letter-spacing: 1px;
      color: var(--navy);
      line-height: 1;
      text-align: left;
    }
    .logo span { color: var(--teal); }
    .logo small {
      display: block;
      font-size: 9px;
      letter-spacing: 2.5px;
      color: var(--muted);
      font-weight: 600;
      margin-top: 2px;
      text-align: center;
    }

    .container { max-width: 480px; margin: 0 auto; padding: 18px 16px 32px; }

    .status-card {
      background: var(--card);
      border-radius: 14px;
      overflow: hidden;
      box-shadow: 0 4px 16px rgba(14, 34, 64, 0.08);
      margin-bottom: 22px;
    }
    .status-header {
      background: var(--green);
      color: #fff;
      padding: 20px 22px 18px;
      text-align: center;
    }
    .status-badge {
      width: 34px;
      height: 34px;
      border-radius: 50%;
      background: #d1d5db;
      border: 7px solid var(--navy);
      margin: 0 auto 12px;
    }
    .status-title {
      font-size: 26px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: flex-start;
      gap: 8px;
    }

    .status-body { padding: 20px 22px 24px; }
    .cert-label { font-size: 14px; color: var(--muted); }
    .cert-id { font-size: 22px; font-weight: 800; color: var(--navy); margin-bottom: 18px; direction: ltr; text-align: right; }

    .date-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
      font-size: 15px;
    }
    .date-row .lbl { color: var(--muted); }
    .date-row .val { font-weight: 800; color: var(--navy); }

    .progress-wrap { margin-top: 18px; }
    .ticks {
      display: flex;
      justify-content: space-between;
      height: 8px;
      margin-bottom: 4px;
      padding: 0 2px;
    }
    .ticks span { width: 2px; height: 100%; background: var(--navy); opacity: 0.7; }
    .bar-bg {
      height: 6px;
      background: #d1fae5;
      border-radius: 4px;
      position: relative;
    }
    .bar-fill {
      height: 100%;
      width: 60%;
      background: var(--green);
      border-radius: 4px;
      position: relative;
    }
    .bar-marker {
      position: absolute;
      left: 60%;
      top: -12px;
      width: 3px;
      height: 28px;
      background: var(--navy);
      border-radius: 2px;
    }
    .days-left {
      margin-top: 14px;
      font-size: 15px;
      font-weight: 700;
      color: var(--navy);
      text-align: right;
    }

    .course-title {
      font-size: 24px;
      font-weight: 900;
      color: var(--navy);
      direction: ltr;
      text-align: left;
      margin-bottom: 4px;
    }
    .course-sub { color: var(--muted); font-size: 15px; margin-bottom: 18px; }

    .details { background: #fff; border-radius: 12px; padding: 6px 18px; margin-bottom: 20px; border: 1px solid var(--border); }
    .detail-item { padding: 14px 0; border-bottom: 1px solid var(--border); }
    .detail-item:last-child { border-bottom: none; }
    .detail-lbl { font-size: 13px; color: var(--muted); margin-bottom: 4px; }
    .detail-val { font-size: 17px; font-weight: 800; color: var(--navy); direction: ltr; text-align: left; }

    .verify-box {
      background: #edf2f7;
      border-radius: 14px;
      padding: 20px;
      margin-bottom: 18px;
    }
    .verify-box h3 { font-size: 18px; color: var(--navy); margin-bottom: 8px; }
    .verify-box p { font-size: 14px; color: #334155; margin-bottom: 14px; }
    .report-btn {
      background: var(--navy);
      color: #fff;
      border: none;
      padding: 10px 22px;
      border-radius: 8px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }

    .search-label { font-size: 14px; color: var(--navy); font-weight: 700; margin-bottom: 8px; }
    .search-box {
      display: flex;
      background: #fff;
      border: 2px solid var(--navy);
      border-radius: 10px;
      overflow: hidden;
      padding: 4px;
    }
    .search-box input {
      flex: 1;
      border: none;
      outline: none;
      padding: 8px 12px;
      font-size: 14px;
      direction: ltr;
    }
    .search-box button {
      background: var(--teal);
      color: #fff;
      border: none;
      padding: 8px 20px;
      border-radius: 7px;
      font-weight: 700;
      cursor: pointer;
    }

    footer {
      background: var(--navy);
      color: #fff;
      padding: 32px 22px 24px;
      text-align: right;
    }
    .footer-logo { font-size: 30px; font-weight: 900; text-align: center; margin-bottom: 14px; letter-spacing: 2px; }
    .footer-logo span { color: var(--teal); }
    footer p { font-size: 14px; color: #cbd5e1; margin-bottom: 18px; }
    footer h4 { font-size: 17px; margin-bottom: 4px; }
    .contact-link {
      display: block;
      color: #fff;
      font-weight: 700;
      text-decoration: none;
      margin: 10px 0;
      direction: ltr;
      text-align: right;
    }
    .social-links {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin: 20px 0;
      font-size: 14px;
    }
    .social-links a { color: #e2e8f0; text-decoration: underline; }
    .copyright {
      border-top: 1px solid rgba(255,255,255,0.12);
      padding-top: 16px;
      font-size: 12px;
      color: #94a3b8;
      text-align: left;
      direction: ltr;
    }
  </style>
</head>
<body>

  <header class="topbar">
    <div class="logo">AP<span>E</span>X<small>TRAINING</small></div>
    <button class="lang-btn" onclick="alert('Demo Template: Arabic / English')">English</button>
  </header>

  <main class="container">
    <section class="status-card">
      <div class="status-header">
        <div class="status-badge"></div>
        <div class="status-title">✓ سارية</div>
      </div>
      <div class="status-body">
        <div class="cert-label">شهادة تدريب</div>
        <div class="cert-id" id="certIdDisplay">APEX-11301</div>

        <div class="date-row">
          <span class="lbl">تاريخ الإصدار</span>
          <span class="val" id="issueDate"></span>
        </div>
        <div class="date-row">
          <span class="lbl">صالحة لغاية</span>
          <span class="val" id="expiryDate"></span>
        </div>

        <div class="progress-wrap">
          <div class="ticks">
            <span></span><span></span><span></span><span></span><span></span>
            <span></span><span></span><span></span><span></span><span></span>
            <span></span><span></span><span></span><span></span><span></span>
          </div>
          <div class="bar-bg">
            <div class="bar-fill"></div>
            <div class="bar-marker"></div>
          </div>
          <div class="days-left">باقي <span id="daysLeft">129</span> يوماً</div>
        </div>
      </div>
    </section>

    <h1 class="course-title">Banksman Slinger Training</h1>
    <p class="course-sub">أصدرت الشركة هذه الشهادة وهي ضمن مدة صلاحيتها.</p>

    <section class="details">
      <div class="detail-item">
        <div class="detail-lbl">المتدرب</div>
        <div class="detail-val">ALI AZIZ ABDULJALEEL</div>
      </div>
      <div class="detail-item">
        <div class="detail-lbl"> عدد الساعات </div>
        <div class="detail-val">12</div>
      </div>
      <div class="detail-item">
        <div class="detail-lbl">الجهة المانحة</div>
        <div class="detail-val">NAYA &amp; Training</div>
      </div>
    </section>

    <section class="verify-box">
      <h3>هل ورقتك مطابقة لهذه الصفحة؟</h3>
      <p>قد تحمل الورقة المزوّرة رقماً حقيقياً أو رمز QR منسوخاً. إذا اختلف أي شيء عن هذه الصفحة فأرسلها لنا.</p>
      <button class="report-btn" onclick="alert('تم استلام طلب الإبلاغ (نسخة تجريبية)')">الإبلاغ عن اختلاف</button>
    </section>

    <section>
      <div class="search-label">رقم الشهادة</div>
      <div class="search-box">
        <input type="text" id="searchInput" placeholder="CAL-PG-260101-1234" />
        <button onclick="checkCert()">تحقّق</button>
      </div>
    </section>
  </main>

  <footer>
    <div class="footer-logo">AP<span>E</span>X</div>
    <p>شركة أبيكس للخدمات الهندسية والتدريب: فحص المعدات واختبارها ومعايرتها، وتدريب العاملين عليها.</p>
    <h4>هل تشك في مستند؟</h4>
    <p>أرسله لنا وسندققه.</p>
    <a class="contact-link" href="mailto:info@example.com">info@example.com</a>
    <a class="contact-link" href="tel:+201000000000">+964 780 452 4738</a>
    <div class="social-links">
      <a href="#">موقع الشركة</a>
      <a href="#">Facebook</a>
      <a href="#">Instagram</a>
      <a href="#">YouTube</a>
    </div>
    <div class="copyright">
      © 2026 APEX for Engineering Services &amp; Training.
    </div>
  </footer>

  <script>
    const today = new Date();
    const issue = new Date(today);
    const expiry = new Date(today);
    expiry.setDate(expiry.getDate() + 290);

    const options = { day: 'numeric', month: 'long', year: 'numeric' };
    document.getElementById('issueDate').textContent = issue.toLocaleDateString('ar-EG', options);
    document.getElementById('expiryDate').textContent = expiry.toLocaleDateString('ar-EG', options);

    function checkCert() {
      const val = document.getElementById('searchInput').value.trim();
      if (!val) return alert('الرجاء إدخال رقم الشهادة');
      alert('جارٍ التحقق من الرقم: ' + val);
    }
  </script>

</body>
</html>
