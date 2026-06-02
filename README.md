<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ПроВент Астана — Кондиционеры в Астане</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@400;700;900&family=Manrope:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --blue: #0a2540;
    --blue-mid: #1a4a8a;
    --accent: #00c3ff;
    --accent2: #0af0b0;
    --light: #f4f8ff;
    --card-bg: #ffffff;
    --text: #0a2540;
    --text-muted: #5a6a80;
    --border: rgba(10,37,64,0.1);
    --radius: 16px;
    --radius-sm: 10px;
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; }
  body { font-family: 'Manrope', sans-serif; background: var(--light); color: var(--text); overflow-x: hidden; }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 6vw; height: 64px;
    background: rgba(255,255,255,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
    transition: box-shadow .3s;
  }
  nav.scrolled { box-shadow: 0 4px 32px rgba(10,37,64,.1); }
  .nav-logo { font-family: 'Unbounded', sans-serif; font-size: 18px; font-weight: 900; color: var(--blue); letter-spacing: -0.5px; }
  .nav-logo span { color: var(--accent); }
  .nav-links { display: flex; gap: 32px; list-style: none; }
  .nav-links a { font-size: 14px; font-weight: 500; color: var(--text-muted); text-decoration: none; transition: color .2s; }
  .nav-links a:hover { color: var(--blue); }
  .nav-cta {
    padding: 10px 22px; border-radius: 100px; font-size: 14px; font-weight: 600;
    background: var(--blue); color: #fff; border: none; cursor: pointer;
    transition: background .2s, transform .15s;
  }
  .nav-cta:hover { background: var(--blue-mid); transform: translateY(-1px); }
  .burger { display: none; flex-direction: column; gap: 5px; background: none; border: none; cursor: pointer; padding: 4px; }
  .burger span { display: block; width: 24px; height: 2px; background: var(--blue); border-radius: 2px; transition: .3s; }

  /* ── HERO ── */
  .hero {
    min-height: 100vh;
    background: linear-gradient(135deg, #0a2540 0%, #1a4a8a 60%, #0a2540 100%);
    display: flex; align-items: center; padding: 100px 6vw 60px;
    position: relative; overflow: hidden;
  }
  .hero::before {
    content: ''; position: absolute; inset: 0;
    background: radial-gradient(ellipse 60% 60% at 70% 50%, rgba(0,195,255,.18) 0%, transparent 70%);
    pointer-events: none;
  }
  .hero-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: center; max-width: 1200px; margin: auto; width: 100%; position: relative; z-index: 1; }
  .hero-badge {
    display: inline-flex; align-items: center; gap: 8px;
    background: rgba(0,195,255,.15); border: 1px solid rgba(0,195,255,.4);
    border-radius: 100px; padding: 6px 16px; font-size: 13px; color: var(--accent); font-weight: 500; margin-bottom: 28px;
  }
  .hero-badge::before { content: '●'; font-size: 8px; animation: pulse 2s infinite; }
  @keyframes pulse { 0%,100%{ opacity:1 } 50%{ opacity:.3 } }
  .hero h1 {
    font-family: 'Unbounded', sans-serif; font-size: clamp(32px, 4.5vw, 58px);
    font-weight: 900; color: #fff; line-height: 1.1; letter-spacing: -1px; margin-bottom: 24px;
  }
  .hero h1 span { color: var(--accent); }
  .hero-sub { font-size: 17px; color: rgba(255,255,255,.7); line-height: 1.65; margin-bottom: 40px; max-width: 480px; }
  .hero-btns { display: flex; gap: 16px; flex-wrap: wrap; }
  .btn-primary {
    padding: 16px 36px; border-radius: 100px; font-size: 16px; font-weight: 600;
    background: var(--accent); color: var(--blue); border: none; cursor: pointer;
    transition: transform .15s, box-shadow .2s; text-decoration: none; display: inline-block;
  }
  .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 12px 40px rgba(0,195,255,.4); }
  .btn-outline {
    padding: 16px 36px; border-radius: 100px; font-size: 16px; font-weight: 600;
    background: transparent; color: #fff; border: 1.5px solid rgba(255,255,255,.4);
    cursor: pointer; transition: border-color .2s, background .2s; text-decoration: none; display: inline-block;
  }
  .btn-outline:hover { border-color: #fff; background: rgba(255,255,255,.08); }
  .hero-visual {
    display: flex; justify-content: center; align-items: center;
    position: relative;
  }
  .hero-ac-card {
    background: rgba(255,255,255,.08); border: 1px solid rgba(255,255,255,.18);
    border-radius: 28px; padding: 40px; backdrop-filter: blur(10px);
    display: flex; flex-direction: column; align-items: center; gap: 20px;
    animation: float 5s ease-in-out infinite;
  }
  @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-16px)} }
  .ac-icon { width: 160px; height: 90px; background: rgba(0,195,255,.12); border-radius: 16px; border: 1.5px solid rgba(0,195,255,.4); position: relative; overflow: hidden; }
  .ac-icon::after { content: '❄'; position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%); font-size: 40px; opacity: .6; }
  .hero-stats { display: flex; gap: 32px; }
  .hero-stat { text-align: center; }
  .hero-stat-num { font-family: 'Unbounded', sans-serif; font-size: 28px; font-weight: 900; color: var(--accent); }
  .hero-stat-label { font-size: 12px; color: rgba(255,255,255,.55); margin-top: 4px; }

  /* ── ADVANTAGES ── */
  .section { padding: 90px 6vw; }
  .section-tag { font-size: 13px; font-weight: 600; color: var(--accent); text-transform: uppercase; letter-spacing: 2px; margin-bottom: 12px; }
  .section-title { font-family: 'Unbounded', sans-serif; font-size: clamp(26px, 3vw, 42px); font-weight: 800; color: var(--blue); line-height: 1.2; margin-bottom: 48px; }
  .advantages-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 24px; }
  .adv-card {
    background: var(--card-bg); border-radius: var(--radius); padding: 32px 28px;
    border: 1px solid var(--border); transition: box-shadow .2s, transform .2s;
    cursor: default;
  }
  .adv-card:hover { box-shadow: 0 12px 48px rgba(10,37,64,.1); transform: translateY(-4px); }
  .adv-icon {
    width: 52px; height: 52px; border-radius: 14px;
    background: linear-gradient(135deg, rgba(0,195,255,.15), rgba(10,240,176,.15));
    display: flex; align-items: center; justify-content: center; font-size: 24px; margin-bottom: 20px;
  }
  .adv-title { font-family: 'Unbounded', sans-serif; font-size: 15px; font-weight: 700; color: var(--blue); margin-bottom: 10px; }
  .adv-text { font-size: 14px; color: var(--text-muted); line-height: 1.6; }

  /* ── CATALOG ── */
  .catalog-section { background: #fff; }
  .catalog-filters { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 36px; }
  .filter-btn {
    padding: 9px 20px; border-radius: 100px; font-size: 14px; font-weight: 500;
    border: 1.5px solid var(--border); background: transparent; cursor: pointer;
    color: var(--text-muted); transition: all .2s;
  }
  .filter-btn.active, .filter-btn:hover { background: var(--blue); color: #fff; border-color: var(--blue); }
  .catalog-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(300px, 1fr)); gap: 28px; }
  .product-card {
    background: var(--light); border-radius: var(--radius); overflow: hidden;
    border: 1px solid var(--border); transition: box-shadow .25s, transform .25s;
    display: flex; flex-direction: column;
  }
  .product-card:hover { box-shadow: 0 16px 56px rgba(10,37,64,.13); transform: translateY(-5px); }
  .product-img {
    height: 200px; display: flex; align-items: center; justify-content: center;
    background: linear-gradient(135deg, #e8f4ff, #d0ecff); font-size: 72px; position: relative;
  }
  .product-badge {
    position: absolute; top: 14px; left: 14px;
    background: var(--accent); color: var(--blue); font-size: 11px; font-weight: 700;
    padding: 4px 12px; border-radius: 100px; text-transform: uppercase; letter-spacing: .5px;
  }
  .product-info { padding: 24px; flex: 1; display: flex; flex-direction: column; }
  .product-name { font-family: 'Unbounded', sans-serif; font-size: 15px; font-weight: 700; color: var(--blue); margin-bottom: 8px; }
  .product-specs { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 16px; }
  .spec-tag {
    font-size: 12px; font-weight: 500; color: var(--blue-mid);
    background: rgba(10,37,64,.07); border-radius: 6px; padding: 4px 10px;
  }
  .product-desc { font-size: 13px; color: var(--text-muted); line-height: 1.6; margin-bottom: 20px; flex: 1; }
  .product-footer { display: flex; align-items: center; justify-content: space-between; margin-top: auto; }
  .product-price { font-family: 'Unbounded', sans-serif; font-size: 20px; font-weight: 900; color: var(--blue); }
  .product-price span { font-size: 13px; font-weight: 400; color: var(--text-muted); }
  .btn-buy {
    padding: 11px 22px; border-radius: 100px; font-size: 14px; font-weight: 600;
    background: var(--blue); color: #fff; border: none; cursor: pointer;
    transition: background .2s, transform .15s;
  }
  .btn-buy:hover { background: var(--blue-mid); transform: scale(1.03); }

  /* ── CALCULATOR ── */
  .calc-section { background: linear-gradient(135deg, #0a2540 0%, #1a4a8a 100%); }
  .calc-section .section-title { color: #fff; }
  .calc-wrap { display: grid; grid-template-columns: 1fr 1fr; gap: 60px; align-items: start; }
  .calc-form { display: flex; flex-direction: column; gap: 28px; }
  .calc-field label { display: block; font-size: 13px; font-weight: 600; color: rgba(255,255,255,.6); margin-bottom: 10px; text-transform: uppercase; letter-spacing: 1px; }
  .calc-field input[type=range] { width: 100%; accent-color: var(--accent); }
  .range-val { font-family: 'Unbounded', sans-serif; font-size: 32px; font-weight: 900; color: var(--accent); margin-bottom: 4px; }
  .range-label { font-size: 13px; color: rgba(255,255,255,.5); }
  .calc-select {
    width: 100%; padding: 14px 16px; border-radius: var(--radius-sm); font-size: 15px;
    border: 1.5px solid rgba(255,255,255,.2); background: rgba(255,255,255,.08);
    color: #fff; font-family: 'Manrope', sans-serif; cursor: pointer; appearance: none;
  }
  .calc-select option { background: #1a4a8a; color: #fff; }
  .calc-checkboxes { display: flex; flex-direction: column; gap: 12px; }
  .calc-check { display: flex; align-items: center; gap: 12px; cursor: pointer; }
  .calc-check input { width: 18px; height: 18px; accent-color: var(--accent); cursor: pointer; }
  .calc-check span { font-size: 14px; color: rgba(255,255,255,.8); }
  .calc-result {
    background: rgba(255,255,255,.08); border: 1px solid rgba(255,255,255,.2);
    border-radius: 24px; padding: 40px; backdrop-filter: blur(8px);
    display: flex; flex-direction: column; gap: 28px;
  }
  .result-title { font-family: 'Unbounded', sans-serif; font-size: 13px; font-weight: 700; color: rgba(255,255,255,.5); text-transform: uppercase; letter-spacing: 2px; }
  .result-power { font-family: 'Unbounded', sans-serif; font-size: 48px; font-weight: 900; color: var(--accent); line-height: 1; }
  .result-power sub { font-size: 18px; color: rgba(255,255,255,.5); }
  .result-divider { border: none; border-top: 1px solid rgba(255,255,255,.15); }
  .result-model { font-size: 14px; color: rgba(255,255,255,.7); line-height: 1.6; }
  .result-price { font-family: 'Unbounded', sans-serif; font-size: 32px; font-weight: 900; color: #fff; }
  .result-install { font-size: 13px; color: rgba(255,255,255,.5); margin-top: 4px; }
  .btn-order {
    width: 100%; padding: 18px; border-radius: 100px; font-size: 16px; font-weight: 700;
    background: var(--accent); color: var(--blue); border: none; cursor: pointer;
    transition: transform .15s, box-shadow .2s; font-family: 'Manrope', sans-serif;
  }
  .btn-order:hover { transform: translateY(-2px); box-shadow: 0 12px 40px rgba(0,195,255,.5); }

  /* ── CONTACT ── */
  .contact-section { background: var(--light); }
  .contact-wrap { display: grid; grid-template-columns: 1fr 1fr; gap: 80px; align-items: center; }
  .contact-info { display: flex; flex-direction: column; gap: 32px; }
  .contact-item { display: flex; gap: 16px; align-items: flex-start; }
  .contact-ico {
    width: 44px; height: 44px; border-radius: 12px; background: rgba(10,37,64,.07);
    display: flex; align-items: center; justify-content: center; font-size: 20px; flex-shrink: 0;
  }
  .contact-item-title { font-weight: 600; font-size: 15px; color: var(--blue); margin-bottom: 4px; }
  .contact-item-val { font-size: 14px; color: var(--text-muted); }
  .contact-form { background: #fff; border-radius: 24px; padding: 40px; border: 1px solid var(--border); }
  .form-group { margin-bottom: 20px; }
  .form-group label { display: block; font-size: 13px; font-weight: 600; color: var(--text-muted); margin-bottom: 8px; text-transform: uppercase; letter-spacing: .8px; }
  .form-group input, .form-group textarea, .form-group select {
    width: 100%; padding: 14px 16px; border-radius: var(--radius-sm); font-size: 15px;
    border: 1.5px solid var(--border); background: var(--light);
    font-family: 'Manrope', sans-serif; color: var(--text); transition: border-color .2s;
  }
  .form-group input:focus, .form-group textarea:focus, .form-group select:focus {
    outline: none; border-color: var(--accent);
  }
  .form-group textarea { resize: vertical; min-height: 100px; }
  .form-submit {
    width: 100%; padding: 16px; border-radius: 100px; font-size: 16px; font-weight: 700;
    background: var(--blue); color: #fff; border: none; cursor: pointer;
    transition: background .2s, transform .15s; font-family: 'Manrope', sans-serif;
  }
  .form-submit:hover { background: var(--blue-mid); transform: translateY(-2px); }
  .form-success { display: none; text-align: center; padding: 20px; }
  .form-success .check { font-size: 48px; }
  .form-success p { font-size: 16px; color: var(--blue); margin-top: 12px; font-weight: 600; }

  /* ── FOOTER ── */
  footer {
    background: var(--blue); color: rgba(255,255,255,.6); padding: 40px 6vw;
    display: flex; align-items: center; justify-content: space-between; flex-wrap: gap;
  }
  .footer-logo { font-family: 'Unbounded', sans-serif; font-size: 18px; font-weight: 900; color: #fff; }
  .footer-logo span { color: var(--accent); }
  .footer-copy { font-size: 13px; }

  /* ── ANIMATIONS ── */
  .reveal { opacity: 0; transform: translateY(28px); transition: opacity .6s, transform .6s; }
  .reveal.visible { opacity: 1; transform: none; }

  /* ── MOBILE ── */
  @media (max-width: 768px) {
    .nav-links, .nav-cta { display: none; }
    .burger { display: flex; }
    nav.open .nav-links {
      display: flex; flex-direction: column; gap: 0;
      position: absolute; top: 64px; left: 0; right: 0;
      background: #fff; border-bottom: 1px solid var(--border); padding: 12px 0;
    }
    nav.open .nav-links a { padding: 14px 6vw; display: block; }
    .hero-grid { grid-template-columns: 1fr; }
    .hero-visual { display: none; }
    .calc-wrap { grid-template-columns: 1fr; }
    .contact-wrap { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav id="navbar">
  <div class="nav-logo">ПроВент<span> Астана</span></div>
  <ul class="nav-links">
    <li><a href="#advantages">Преимущества</a></li>
    <li><a href="#catalog">Каталог</a></li>
    <li><a href="#calculator">Калькулятор</a></li>
    <li><a href="#contact">Контакты</a></li>
  </ul>
  <button class="nav-cta" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Заявка</button>
  <button class="burger" id="burger" aria-label="Меню">
    <span></span><span></span><span></span>
  </button>
</nav>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-grid">
    <div>
      <div class="hero-badge">Официальный дистрибьютор в Астане</div>
      <h1>Идеальный климат<br>в вашем <span>доме</span></h1>
      <p class="hero-sub">Продажа, монтаж и обслуживание кондиционеров. Подберём модель под вашу площадь и бюджет — бесплатно.</p>
      <div class="hero-btns">
        <a href="#catalog" class="btn-primary">Выбрать модель</a>
        <a href="#calculator" class="btn-outline">Рассчитать стоимость</a>
      </div>
    </div>
    <div class="hero-visual">
      <div class="hero-ac-card">
        <div class="ac-icon"></div>
        <div class="hero-stats">
          <div class="hero-stat">
            <div class="hero-stat-num">500+</div>
            <div class="hero-stat-label">Установок</div>
          </div>
          <div class="hero-stat">
            <div class="hero-stat-num">5 лет</div>
            <div class="hero-stat-label">Гарантия</div>
          </div>
          <div class="hero-stat">
            <div class="hero-stat-num">24/7</div>
            <div class="hero-stat-label">Поддержка</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ADVANTAGES -->
<section class="section" id="advantages">
  <div style="max-width:1200px; margin:auto;">
    <div class="section-tag reveal">Почему мы</div>
    <h2 class="section-title reveal">Работаем честно<br>и профессионально</h2>
    <div class="advantages-grid">
      <div class="adv-card reveal">
        <div class="adv-icon">🏆</div>
        <div class="adv-title">Официальная гарантия</div>
        <div class="adv-text">До 5 лет гарантии на оборудование и 2 года на монтажные работы. Сервисный центр в Астане.</div>
      </div>
      <div class="adv-card reveal">
        <div class="adv-icon">⚡</div>
        <div class="adv-title">Монтаж за 1 день</div>
        <div class="adv-text">Выезд мастера в день обращения. Монтаж выполняем быстро, аккуратно, без мусора и лишнего шума.</div>
      </div>
      <div class="adv-card reveal">
        <div class="adv-icon">💰</div>
        <div class="adv-title">Честная цена</div>
        <div class="adv-text">Прозрачные цены без скрытых доплат. Бесплатный выезд замерщика и расчёт стоимости под ключ.</div>
      </div>
      <div class="adv-card reveal">
        <div class="adv-icon">🔧</div>
        <div class="adv-title">Сервис и обслуживание</div>
        <div class="adv-text">Чистка, заправка фреоном, ремонт любой сложности. Договор на техническое обслуживание.</div>
      </div>
    </div>
  </div>
</section>

<!-- CATALOG -->
<section class="section catalog-section" id="catalog">
  <div style="max-width:1200px; margin:auto;">
    <div class="section-tag reveal">Наши товары</div>
    <h2 class="section-title reveal">Каталог кондиционеров</h2>
    <div class="catalog-filters reveal">
      <button class="filter-btn active" data-filter="all">Все</button>
      <button class="filter-btn" data-filter="home">Для дома</button>
      <button class="filter-btn" data-filter="office">Для офиса</button>
      <button class="filter-btn" data-filter="premium">Премиум</button>
    </div>
    <div class="catalog-grid" id="catalog-grid">
      <!-- Карточки генерируются JS -->
    </div>
  </div>
</section>

<!-- CALCULATOR -->
<section class="section calc-section" id="calculator">
  <div style="max-width:1200px; margin:auto;">
    <div class="section-tag reveal" style="color:var(--accent2);">Калькулятор</div>
    <h2 class="section-title reveal">Рассчитайте<br>мощность и цену</h2>
    <div class="calc-wrap">
      <div class="calc-form reveal">
        <div class="calc-field">
          <label>Площадь помещения</label>
          <div class="range-val" id="area-val">30 м²</div>
          <input type="range" id="area-range" min="10" max="150" value="30" step="5">
        </div>
        <div class="calc-field">
          <label>Тип помещения</label>
          <select class="calc-select" id="room-type">
            <option value="1.0">Квартира / жилая комната</option>
            <option value="1.2">Офис с компьютерами</option>
            <option value="1.3">Магазин / торговый зал</option>
            <option value="1.1">Кухня</option>
          </select>
        </div>
        <div class="calc-field">
          <label>Дополнительные факторы</label>
          <div class="calc-checkboxes">
            <label class="calc-check">
              <input type="checkbox" id="sunny" value="0.15">
              <span>Солнечная сторона (южная / западная)</span>
            </label>
            <label class="calc-check">
              <input type="checkbox" id="highroof" value="0.1">
              <span>Высокие потолки (выше 2.7 м)</span>
            </label>
            <label class="calc-check">
              <input type="checkbox" id="install" checked>
              <span>Включить монтаж в расчёт</span>
            </label>
          </div>
        </div>
      </div>
      <div class="calc-result reveal">
        <div>
          <div class="result-title">Рекомендуемая мощность</div>
          <div class="result-power" id="result-power">3.5 <sub>кВт</sub></div>
        </div>
        <hr class="result-divider">
        <div>
          <div class="result-title">Подходящая модель</div>
          <div class="result-model" id="result-model">Samsung WindFree Elite 12 — тихий, энергосберегающий, с Wi-Fi управлением</div>
        </div>
        <hr class="result-divider">
        <div>
          <div class="result-title">Стоимость</div>
          <div class="result-price" id="result-price">285 000 ₸</div>
          <div class="result-install" id="result-install">Включая монтаж под ключ</div>
        </div>
        <button class="btn-order" onclick="document.getElementById('contact').scrollIntoView({behavior:'smooth'})">Оставить заявку →</button>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section class="section contact-section" id="contact">
  <div style="max-width:1200px; margin:auto;">
    <div class="section-tag reveal">Контакты</div>
    <h2 class="section-title reveal">Оставьте заявку</h2>
    <div class="contact-wrap">
      <div class="contact-info reveal">
        <div class="contact-item">
          <div class="contact-ico">📍</div>
          <div>
            <div class="contact-item-title">Адрес</div>
            <div class="contact-item-val">г. Астана, ул. Жетыген, 27А</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-ico">📞</div>
          <div>
            <div class="contact-item-title">Телефон</div>
            <div class="contact-item-val">+7 (747) 476-07-61 (Нуржан)</div>
          </div>
        </div>
        <div class="contact-item">
          <div class="contact-ico">⏰</div>
          <div>
            <div class="contact-item-title">Режим работы</div>
            <div class="contact-item-val">Пн – Пт: 09:00 – 19:00<br>Сб: 10:00 – 17:00</div>
          </div>
        </div>
        <div class="contact-item">
        </div>
      </div>
      <div class="contact-form reveal">
        <div id="contact-form-inner">
          <div class="form-group">
            <label>Ваше имя</label>
            <input type="text" id="fname" placeholder="Введите имя">
          </div>
          <div class="form-group">
            <label>Телефон</label>
            <input type="tel" id="fphone" placeholder="+7 (___) ___-__-__">
          </div>
          <div class="form-group">
            <label>Что интересует</label>
            <select id="fservice">
              <option>Покупка и монтаж кондиционера</option>
              <option>Обслуживание и ремонт</option>
              <option>Корпоративный заказ</option>
            </select>
          </div>
          <div class="form-group">
            <label>Комментарий</label>
            <textarea id="fcomment" placeholder="Площадь помещения, пожелания..."></textarea>
          </div>
          <button class="form-submit" id="submit-btn">Отправить заявку</button>
        </div>
        <div class="form-success" id="form-success">
          <div class="check">✅</div>
          <p>Заявка принята!<br>Свяжемся с вами в скором времени!</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">ПроВент<span> Астана</span></div>
  <div class="footer-copy">© 2026 ПроВент Астана. Все права защищены.</div>
</footer>

<script>
// ── CATALOG DATA ──
const products = [
  { name:'Samsung WindFree 9', category:'home', badge:'Хит', emoji:'❄️', specs:['9 000 BTU','25 м²','A++'], desc:'Тихий режим 19 дБ. Охлаждение без прямого потока воздуха. Wi-Fi управление через приложение.', price:'235 000', priceNum:235000 },
  { name:'LG Dual Inverter 12', category:'home', badge:'', emoji:'🌬️', specs:['12 000 BTU','35 м²','A+'], desc:'Инверторный компрессор с энергоэффективностью до 70%. Быстрый выход на режим за 2 мин.', price:'310 000', priceNum:310000 },
  { name:'Daikin FTXB 18', category:'office', badge:'Популярный', emoji:'💼', specs:['18 000 BTU','52 м²','A'], desc:'Надёжный японский кондиционер для офисов. Фильтр Flash Streamer нейтрализует вирусы.', price:'420 000', priceNum:420000 },
  { name:'Mitsubishi MSZ-EF 24', category:'premium', badge:'Премиум', emoji:'⭐', specs:['24 000 BTU','70 м²','A+++'], desc:'Топовая модель с 3D i-See сенсором. Автоматически направляет поток в обход людей.', price:'680 000', priceNum:680000 },
  { name:'Haier HSU-12 Titan', category:'home', badge:'', emoji:'🏠', specs:['12 000 BTU','35 м²','A'], desc:'Доступная модель с хорошим качеством охлаждения. Антибактериальный фильтр. Тихий режим.', price:'185 000', priceNum:185000 },
  { name:'Gree Fairy 9', category:'office', badge:'', emoji:'🏢', specs:['9 000 BTU','25 м²','A+'], desc:'Оптимальный выбор для небольших офисов. Авторестарт после отключения электричества.', price:'215 000', priceNum:215000 },
];

function renderCatalog(filter) {
  const grid = document.getElementById('catalog-grid');
  const items = filter === 'all' ? products : products.filter(p => p.category === filter);
  grid.innerHTML = items.map(p => `
    <div class="product-card reveal">
      <div class="product-img">
        ${p.badge ? `<div class="product-badge">${p.badge}</div>` : ''}
        <span style="font-size:80px">${p.emoji}</span>
      </div>
      <div class="product-info">
        <div class="product-name">${p.name}</div>
        <div class="product-specs">${p.specs.map(s=>`<span class="spec-tag">${s}</span>`).join('')}</div>
        <div class="product-desc">${p.desc}</div>
        <div class="product-footer">
          <div class="product-price">${p.price} ₸ <span>/ под ключ</span></div>
          <button class="btn-buy" onclick="orderProduct('${p.name}')">Купить</button>
        </div>
      </div>
    </div>
  `).join('');
  observeReveal();
}

function orderProduct(name) {
  document.getElementById('fservice').value = 'Покупка и монтаж кондиционера';
  document.getElementById('fcomment').value = `Интересует: ${name}`;
  document.getElementById('contact').scrollIntoView({behavior:'smooth'});
}

document.querySelectorAll('.filter-btn').forEach(btn => {
  btn.addEventListener('click', function() {
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
    this.classList.add('active');
    renderCatalog(this.dataset.filter);
  });
});

renderCatalog('all');

// ── CALCULATOR ──
const models = [
  { max:2.5, name:'Samsung WindFree 9 (9 000 BTU)', base:235000 },
  { max:3.8, name:'LG Dual Inverter 12 (12 000 BTU)', base:310000 },
  { max:5.5, name:'Daikin FTXB 18 (18 000 BTU)', base:420000 },
  { max:8,   name:'Mitsubishi MSZ-EF 24 (24 000 BTU)', base:680000 },
  { max:999, name:'Mitsubishi MSZ-EF 36 (36 000 BTU)', base:920000 },
];

function calcPower() {
  const area = +document.getElementById('area-range').value;
  const roomK = +document.getElementById('room-type').value;
  let power = (area * 100 * roomK) / 1000;
  if (document.getElementById('sunny').checked) power *= 1.15;
  if (document.getElementById('highroof').checked) power *= 1.1;
  const withInstall = document.getElementById('install').checked;
  document.getElementById('area-val').textContent = area + ' м²';
  document.getElementById('result-power').innerHTML = power.toFixed(1) + ' <sub>кВт</sub>';
  const model = models.find(m => power <= m.max) || models[models.length-1];
  document.getElementById('result-model').textContent = model.name;
  const installCost = withInstall ? 45000 : 0;
  const total = model.base + installCost;
  document.getElementById('result-price').textContent = total.toLocaleString('ru-RU') + ' ₸';
  document.getElementById('result-install').textContent = withInstall ? 'Включая монтаж под ключ' : 'Без монтажа';
}

document.getElementById('area-range').addEventListener('input', calcPower);
document.getElementById('room-type').addEventListener('change', calcPower);
document.getElementById('sunny').addEventListener('change', calcPower);
document.getElementById('highroof').addEventListener('change', calcPower);
document.getElementById('install').addEventListener('change', calcPower);
calcPower();

// ── FORM ──
document.getElementById('submit-btn').addEventListener('click', function() {
  const name = document.getElementById('fname').value.trim();
  const phone = document.getElementById('fphone').value.trim();
  if (!name || !phone) { alert('Заполните имя и телефон'); return; }
  document.getElementById('contact-form-inner').style.display = 'none';
  document.getElementById('form-success').style.display = 'block';
});

// ── NAVBAR SCROLL ──
window.addEventListener('scroll', () => {
  document.getElementById('navbar').classList.toggle('scrolled', window.scrollY > 30);
});

// ── BURGER ──
document.getElementById('burger').addEventListener('click', () => {
  document.getElementById('navbar').classList.toggle('open');
});

// ── REVEAL ON SCROLL ──
function observeReveal() {
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); } });
  }, { threshold: 0.12 });
  document.querySelectorAll('.reveal:not(.visible)').forEach(el => io.observe(el));
}
observeReveal();
</script>
</body>
</html>
