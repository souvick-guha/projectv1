<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>UrbanCart | Modern Shopping Layout</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=DM+Sans:opsz,wght@9..40,300;9..40,400;9..40,500;9..40,600&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">

  <style>
    /* ============================================================
       DESIGN TOKENS
    ============================================================ */
    :root {
      --charcoal-950: #0e0f11;
      --charcoal-900: #161820;
      --charcoal-800: #1e2028;
      --charcoal-700: #2a2d38;
      --charcoal-600: #3b3f50;
      --charcoal-400: #6b7194;
      --charcoal-200: #b8bcd0;
      --charcoal-100: #dde0ed;
      --charcoal-50:  #ede8e0;

      --gold-600: #b8922a;
      --gold-500: #d4a93c;
      --gold-400: #e8c068;
      --gold-100: #faf3e0;
      --gold-50:  #fefcf5;

      --cream-bg:  #f2ece3;
      --surface:   #faf6ef;
      --surface-2: #ede8df;

      --danger:    #c0392b;
      --danger-bg: #fdecea;
      --success:   #1e7a4a;
      --success-bg:#e6f4ed;

      --font-display: 'Playfair Display', Georgia, serif;
      --font-body:    'DM Sans', system-ui, sans-serif;

      --radius-sm:   6px;
      --radius-md:   12px;
      --radius-lg:   20px;
      --radius-xl:   28px;
      --radius-full: 999px;

      --shadow-xs: 0 1px 2px rgba(14,15,17,.04);
      --shadow-sm: 0 2px 8px rgba(14,15,17,.06), 0 1px 2px rgba(14,15,17,.04);
      --shadow-md: 0 8px 24px rgba(14,15,17,.08), 0 2px 6px rgba(14,15,17,.04);
      --shadow-lg: 0 20px 48px rgba(14,15,17,.12), 0 4px 12px rgba(14,15,17,.06);

      --transition: 200ms cubic-bezier(.4,0,.2,1);
    }

    /* ============================================================
       RESET & BASE
    ============================================================ */
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      font-family: var(--font-body);
      background: var(--cream-bg);
      color: var(--charcoal-800);
      line-height: 1.55;
      -webkit-font-smoothing: antialiased;
    }

    .container {
      max-width: 1312px;
      margin: 0 auto;
      padding: 0 32px;
    }

    /* ============================================================
       HEADER / NAVIGATION
    ============================================================ */
    .site-header {
      background: var(--charcoal-900);
      position: sticky;
      top: 0;
      z-index: 100;
      border-bottom: 1px solid var(--charcoal-700);
    }

    .header-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 16px;
      padding: 18px 0;
    }

    .logo-area { display: flex; align-items: center; gap: 10px; }

    .logo-icon { font-size: 22px; color: var(--gold-400); }

    .logo-text {
      font-family: var(--font-display);
      font-weight: 700;
      font-size: 1.6rem;
      letter-spacing: -0.01em;
      background: linear-gradient(135deg, var(--gold-400) 0%, var(--gold-500) 100%);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .logo-badge {
      font-size: 0.65rem;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      background: rgba(212,169,60,.15);
      color: var(--gold-400);
      padding: 3px 10px;
      border-radius: var(--radius-full);
      border: 1px solid rgba(212,169,60,.25);
    }

    .search-wrapper { flex: 1; max-width: 440px; min-width: 200px; }

    .search-box {
      display: flex;
      align-items: center;
      background: rgba(255,255,255,.06);
      border: 1px solid rgba(255,255,255,.1);
      border-radius: var(--radius-full);
      padding: 6px 6px 6px 18px;
      gap: 8px;
      transition: var(--transition);
    }

    .search-box:focus-within {
      background: rgba(255,255,255,.1);
      border-color: var(--gold-500);
      box-shadow: 0 0 0 3px rgba(212,169,60,.15);
    }

    .search-box i { color: var(--charcoal-400); font-size: 0.9rem; flex-shrink: 0; }

    .search-box input {
      flex: 1; border: none; background: transparent;
      padding: 8px 4px; font-size: 0.9rem;
      font-family: var(--font-body); font-weight: 400;
      outline: none; color: #fff;
    }

    .search-box input::placeholder { color: var(--charcoal-400); }

    .search-box button {
      background: var(--gold-500); border: none;
      color: var(--charcoal-900); padding: 9px 22px;
      border-radius: var(--radius-full);
      font-family: var(--font-body); font-weight: 600;
      font-size: 0.82rem; letter-spacing: 0.02em;
      cursor: pointer; transition: var(--transition); flex-shrink: 0;
    }

    .search-box button:hover { background: var(--gold-400); }

    .nav-icons { display: flex; gap: 24px; align-items: center; }

    .icon-link {
      display: flex; flex-direction: column; align-items: center;
      gap: 3px; font-size: 0.68rem; font-weight: 500;
      letter-spacing: 0.04em; text-transform: uppercase;
      color: var(--charcoal-200); cursor: pointer;
      text-decoration: none; transition: color var(--transition);
    }

    .icon-link i { font-size: 1.2rem; }
    .icon-link:hover { color: var(--gold-400); }
    .cart-badge { position: relative; }

    .cart-count {
      position: absolute; top: -9px; right: -13px;
      background: var(--danger); color: #fff;
      font-size: 0.6rem; font-weight: 700;
      border-radius: var(--radius-full);
      padding: 2px 6px; min-width: 18px; text-align: center;
      border: 2px solid var(--charcoal-900);
    }

    .category-bar {
      background: var(--charcoal-800);
      border-bottom: 1px solid var(--charcoal-700);
      padding: 0; overflow-x: auto;
      white-space: nowrap; scrollbar-width: none;
    }

    .category-bar::-webkit-scrollbar { display: none; }

    .category-list { display: flex; gap: 0; align-items: center; }

    .category-item {
      display: inline-flex; align-items: center; gap: 7px;
      font-family: var(--font-body); font-weight: 500;
      font-size: 0.82rem; letter-spacing: 0.04em;
      text-transform: uppercase; color: var(--charcoal-200);
      cursor: pointer; padding: 14px 22px;
      border-bottom: 2px solid transparent;
      transition: color var(--transition), border-color var(--transition);
    }

    .category-item i { font-size: 0.95rem; }
    .category-item:hover { color: var(--gold-400); }
    .category-item.active { color: var(--gold-400); border-bottom-color: var(--gold-500); }

    /* ============================================================
       HERO
    ============================================================ */
    .hero { margin: 40px 0 48px; }

    .hero-card {
      background: var(--charcoal-900);
      border-radius: var(--radius-xl);
      padding: 56px 60px;
      display: flex; flex-wrap: wrap;
      align-items: center; justify-content: space-between;
      gap: 32px; position: relative; overflow: hidden;
      border: 1px solid var(--charcoal-700);
    }

    .hero-card::before {
      content: ''; position: absolute; inset: 0;
      background: repeating-linear-gradient(-45deg, transparent, transparent 40px, rgba(255,255,255,.012) 40px, rgba(255,255,255,.012) 41px);
      pointer-events: none;
    }

    .hero-card::after {
      content: ''; position: absolute;
      top: -80px; right: -80px;
      width: 320px; height: 320px;
      background: radial-gradient(circle, rgba(212,169,60,.14) 0%, transparent 70%);
      pointer-events: none;
    }

    .hero-text { position: relative; z-index: 1; }

    .hero-badge {
      display: inline-flex; align-items: center; gap: 7px;
      background: rgba(212,169,60,.12); color: var(--gold-400);
      border: 1px solid rgba(212,169,60,.3);
      padding: 5px 16px; border-radius: var(--radius-full);
      font-size: 0.73rem; font-weight: 600;
      letter-spacing: 0.08em; text-transform: uppercase; margin-bottom: 18px;
    }

    .hero-text h1 {
      font-family: var(--font-display); font-size: 3rem;
      font-weight: 700; letter-spacing: -0.02em;
      line-height: 1.15; color: #fff;
    }

    .hero-text h1 span {
      background: linear-gradient(135deg, var(--gold-400), var(--gold-500));
      -webkit-background-clip: text; background-clip: text; color: transparent;
    }

    .hero-text p {
      margin-top: 18px; color: var(--charcoal-200);
      max-width: 400px; font-size: 0.95rem; line-height: 1.65;
    }

    .hero-btn {
      margin-top: 28px; background: var(--gold-500); border: none;
      padding: 14px 36px; border-radius: var(--radius-full);
      color: var(--charcoal-900); font-family: var(--font-body);
      font-weight: 700; font-size: 0.88rem; letter-spacing: 0.04em;
      cursor: pointer; transition: var(--transition);
      display: inline-flex; align-items: center; gap: 8px;
    }

    .hero-btn:hover {
      background: var(--gold-400);
      transform: translateY(-1px);
      box-shadow: var(--shadow-md);
    }

    .hero-icon-area { font-size: 5rem; opacity: 0.55; position: relative; z-index: 1; }

    /* ============================================================
       SECTION HEADER
    ============================================================ */
    .section-title {
      display: flex; justify-content: space-between;
      align-items: baseline; flex-wrap: wrap;
      gap: 12px; margin: 0 0 28px;
    }

    .section-title h2 {
      font-family: var(--font-display); font-size: 1.9rem;
      font-weight: 700; letter-spacing: -0.02em; color: var(--charcoal-900);
    }

    .view-all {
      color: var(--gold-600); font-weight: 600; font-size: 0.85rem;
      letter-spacing: 0.03em; cursor: pointer;
      padding: 6px 14px; border-radius: var(--radius-full);
      border: 1.5px solid var(--gold-600); transition: var(--transition);
    }

    .view-all:hover { background: var(--gold-600); color: #fff; }

    /* ============================================================
       PRODUCT GRID
    ============================================================ */
    .products-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(272px, 1fr));
      gap: 24px; margin-bottom: 72px;
    }

    .product-card {
      background: var(--surface); border-radius: var(--radius-lg);
      overflow: hidden; border: 1px solid var(--charcoal-100);
      box-shadow: var(--shadow-xs);
      transition: transform var(--transition), box-shadow var(--transition), border-color var(--transition);
      display: flex; flex-direction: column;
    }

    .product-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-lg);
      border-color: var(--charcoal-200);
    }

    .product-img {
      background: var(--charcoal-50); height: 224px;
      display: flex; align-items: center; justify-content: center;
      font-size: 3.4rem; color: var(--charcoal-400);
      border-bottom: 1px solid var(--charcoal-100);
      position: relative; overflow: hidden; transition: background var(--transition);
    }

    .product-card:hover .product-img { background: #e8e0d4; }

    .product-info {
      padding: 20px 20px 24px;
      display: flex; flex-direction: column; flex: 1;
    }

    .product-title {
      font-family: var(--font-display); font-weight: 600;
      font-size: 1.05rem; line-height: 1.35;
      color: var(--charcoal-900); margin-bottom: 4px;
    }

    .product-category {
      font-size: 0.7rem; font-weight: 600;
      letter-spacing: 0.08em; text-transform: uppercase;
      color: var(--charcoal-400); margin-bottom: 14px;
    }

    .price-row {
      display: flex; align-items: center; gap: 10px; margin: auto 0 16px;
    }

    .current-price {
      font-family: var(--font-display); font-weight: 700;
      font-size: 1.45rem; color: var(--charcoal-900); letter-spacing: -0.02em;
    }

    .old-price {
      text-decoration: line-through; font-size: 0.88rem;
      color: var(--charcoal-200); font-weight: 400;
    }

    .add-to-cart {
      width: 100%; background: var(--charcoal-50);
      border: 1.5px solid var(--charcoal-100); padding: 12px 0;
      border-radius: var(--radius-md); font-family: var(--font-body);
      font-weight: 600; font-size: 0.85rem; letter-spacing: 0.03em;
      display: flex; align-items: center; justify-content: center;
      gap: 9px; color: var(--charcoal-700); cursor: pointer;
      transition: all var(--transition);
    }

    .add-to-cart:hover {
      background: var(--charcoal-900);
      border-color: var(--charcoal-900); color: #fff;
    }

    /* ============================================================
       FOOTER
    ============================================================ */
    .site-footer {
      background: var(--charcoal-900);
      border-top: 1px solid var(--charcoal-700);
      margin-top: 40px; padding: 56px 0 36px;
    }

    .footer-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 40px; margin-bottom: 40px;
    }

    .footer-col h4 {
      font-family: var(--font-display); font-size: 1rem;
      font-weight: 700; color: #fff; margin-bottom: 18px;
    }

    .footer-col p, .footer-col a {
      color: var(--charcoal-400); font-size: 0.87rem;
      text-decoration: none; display: block;
      margin-bottom: 12px; line-height: 1.6;
      transition: color var(--transition);
    }

    .footer-col a:hover { color: var(--gold-400); }

    .copyright {
      text-align: center; padding-top: 28px;
      border-top: 1px solid var(--charcoal-700);
      font-size: 0.78rem; color: var(--charcoal-600); letter-spacing: 0.03em;
    }

    /* ============================================================
       TOAST
    ============================================================ */
    .toast-msg {
      position: fixed; bottom: 28px; right: 28px;
      background: var(--charcoal-900); color: #fff;
      padding: 13px 26px; border-radius: var(--radius-full);
      font-family: var(--font-body); font-size: 0.88rem; font-weight: 500;
      z-index: 200; box-shadow: var(--shadow-lg);
      transition: opacity 0.2s, transform 0.2s;
      pointer-events: none; border: 1px solid var(--charcoal-700);
    }

    /* ============================================================
       CART SIDEBAR
    ============================================================ */
    .cart-overlay {
      position: fixed; inset: 0;
      background: rgba(14,15,17,.6);
      backdrop-filter: blur(4px); z-index: 1000;
      visibility: hidden; opacity: 0;
      transition: visibility 0.3s, opacity 0.3s;
    }

    .cart-overlay.open { visibility: visible; opacity: 1; }

    .cart-sidebar {
      position: fixed; top: 0; right: 0;
      width: 100%; max-width: 480px; height: 100%;
      background: var(--surface); box-shadow: var(--shadow-lg);
      z-index: 1001; transform: translateX(100%);
      transition: transform 0.3s cubic-bezier(.4,0,.2,1);
      display: flex; flex-direction: column;
      font-family: var(--font-body);
    }

    .cart-overlay.open .cart-sidebar { transform: translateX(0); }

    .cart-header {
      padding: 24px 28px;
      border-bottom: 1px solid var(--charcoal-100);
      display: flex; justify-content: space-between;
      align-items: center; background: var(--charcoal-900);
    }

    .cart-header h3 {
      font-family: var(--font-display); font-size: 1.3rem;
      font-weight: 700; color: #fff;
      display: flex; align-items: center; gap: 10px;
    }

    .cart-header h3 i { color: var(--gold-400); }

    .close-cart {
      background: rgba(255,255,255,.08);
      border: 1px solid rgba(255,255,255,.12);
      width: 36px; height: 36px; border-radius: var(--radius-full);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.3rem; cursor: pointer; color: var(--charcoal-200);
      transition: var(--transition); line-height: 1;
    }

    .close-cart:hover {
      background: rgba(192,57,43,.2);
      border-color: rgba(192,57,43,.3); color: #e87070;
    }

    .cart-items-container { flex: 1; overflow-y: auto; padding: 8px 20px; }

    .cart-item {
      display: flex; gap: 16px; padding: 18px 8px;
      border-bottom: 1px solid var(--charcoal-50); align-items: center;
    }

    .cart-item-icon {
      width: 58px; height: 58px; background: var(--charcoal-50);
      border-radius: var(--radius-md); border: 1px solid var(--charcoal-100);
      display: flex; align-items: center; justify-content: center;
      font-size: 1.6rem; color: var(--charcoal-600); flex-shrink: 0;
    }

    .cart-item-details { flex: 1; }

    .cart-item-name {
      font-family: var(--font-display); font-weight: 600;
      font-size: 0.95rem; color: var(--charcoal-900); margin-bottom: 4px;
    }

    .cart-item-price { font-size: 0.85rem; color: var(--gold-600); font-weight: 600; }

    .cart-item-actions {
      display: flex; align-items: center; gap: 10px; margin-top: 10px;
    }

    .qty-btn {
      background: var(--charcoal-50); border: 1px solid var(--charcoal-100);
      width: 28px; height: 28px; border-radius: var(--radius-full);
      cursor: pointer; font-weight: 700; font-size: 1rem; line-height: 1;
      display: flex; align-items: center; justify-content: center;
      transition: var(--transition); color: var(--charcoal-700);
    }

    .qty-btn:hover {
      background: var(--charcoal-900);
      border-color: var(--charcoal-900); color: #fff;
    }

    .item-quantity {
      font-weight: 700; font-size: 0.9rem;
      min-width: 24px; text-align: center; color: var(--charcoal-900);
    }

    .remove-item {
      background: none; border: none; color: var(--charcoal-400);
      cursor: pointer; font-size: 0.75rem; font-family: var(--font-body);
      font-weight: 500; margin-left: 4px; padding: 4px 10px;
      border-radius: var(--radius-full); border: 1px solid transparent;
      transition: var(--transition);
    }

    .remove-item:hover {
      color: var(--danger); border-color: rgba(192,57,43,.2);
      background: var(--danger-bg);
    }

    .cart-footer {
      padding: 24px 28px 32px;
      border-top: 1px solid var(--charcoal-100);
      background: var(--surface-2);
    }

    .cart-total {
      display: flex; justify-content: space-between;
      align-items: center; margin-bottom: 18px;
    }

    .cart-total span:first-child {
      font-size: 0.85rem; font-weight: 500;
      letter-spacing: 0.04em; text-transform: uppercase; color: var(--charcoal-400);
    }

    .cart-total span:last-child {
      font-family: var(--font-display);
      font-size: 1.5rem; font-weight: 700; color: var(--charcoal-900);
    }

    .checkout-btn {
      width: 100%; background: var(--charcoal-900); color: #fff;
      border: none; padding: 15px; border-radius: var(--radius-full);
      font-family: var(--font-body); font-weight: 700; font-size: 0.92rem;
      letter-spacing: 0.04em; cursor: pointer; transition: var(--transition);
      display: flex; align-items: center; justify-content: center; gap: 8px;
    }

    .checkout-btn:hover { background: var(--gold-500); color: var(--charcoal-900); }

    .empty-cart-msg {
      text-align: center; padding: 56px 20px;
      color: var(--charcoal-400); font-size: 0.9rem;
    }


    /* ============================================================
       ██████╗  █████╗ ██╗   ██╗    ███╗   ██╗ ██████╗ ██╗    ██╗
       ██╔══██╗██╔══██╗╚██╗ ██╔╝    ████╗  ██║██╔═══██╗██║    ██║
       ██████╔╝███████║ ╚████╔╝     ██╔██╗ ██║██║   ██║██║ █╗ ██║
       ██╔═══╝ ██╔══██║  ╚██╔╝      ██║╚██╗██║██║   ██║██║███╗██║
       ██║     ██║  ██║   ██║       ██║ ╚████║╚██████╔╝╚███╔███╔╝
                  — BUY NOW / PAYMENT SECTION —
    ============================================================ */

    /* Overlay backdrop */
    .modal-overlay {
      position: fixed; inset: 0;
      background: rgba(10,11,14,.75);
      backdrop-filter: blur(6px);
      z-index: 2000;
      visibility: hidden; opacity: 0;
      transition: visibility 0.3s, opacity 0.3s;
      display: flex; align-items: center; justify-content: center;
      padding: 24px;
    }

    .modal-overlay.open { visibility: visible; opacity: 1; }

    /* ── Payment Modal ── */
    .payment-modal {
      background: var(--surface);
      border-radius: var(--radius-xl);
      width: 100%; max-width: 560px;
      max-height: 90vh; overflow-y: auto;
      box-shadow: 0 32px 80px rgba(0,0,0,.28), 0 8px 24px rgba(0,0,0,.14);
      border: 1px solid rgba(255,255,255,.06);
      transform: translateY(20px) scale(.98);
      transition: transform 0.35s cubic-bezier(.34,1.56,.64,1), opacity 0.25s;
      opacity: 0;
      scrollbar-width: thin;
      scrollbar-color: var(--charcoal-100) transparent;
    }

    .modal-overlay.open .payment-modal,
    .modal-overlay.open .auth-modal {
      transform: translateY(0) scale(1); opacity: 1;
    }

    .pm-header {
      background: var(--charcoal-900);
      padding: 28px 32px 24px;
      border-radius: var(--radius-xl) var(--radius-xl) 0 0;
      display: flex; justify-content: space-between; align-items: flex-start;
      border-bottom: 1px solid var(--charcoal-700);
    }

    .pm-header-left h2 {
      font-family: var(--font-display);
      font-size: 1.45rem; font-weight: 700; color: #fff;
      letter-spacing: -0.01em; margin-bottom: 4px;
    }

    .pm-header-left p {
      font-size: 0.82rem; color: var(--charcoal-400); font-weight: 400;
    }

    .pm-secure-badge {
      display: flex; align-items: center; gap: 6px;
      background: rgba(30,122,74,.18); color: #4eca85;
      border: 1px solid rgba(30,122,74,.35);
      padding: 5px 12px; border-radius: var(--radius-full);
      font-size: 0.72rem; font-weight: 600; letter-spacing: 0.05em;
      text-transform: uppercase; white-space: nowrap;
    }

    .pm-secure-badge i { font-size: 0.78rem; }

    .modal-close {
      background: rgba(255,255,255,.07);
      border: 1px solid rgba(255,255,255,.1);
      color: var(--charcoal-200); width: 34px; height: 34px;
      border-radius: var(--radius-full); display: flex;
      align-items: center; justify-content: center;
      font-size: 1.1rem; cursor: pointer;
      transition: var(--transition); flex-shrink: 0;
    }

    .modal-close:hover {
      background: rgba(192,57,43,.2); color: #e87070;
      border-color: rgba(192,57,43,.3);
    }

    /* Order summary strip */
    .pm-summary {
      background: var(--charcoal-800);
      padding: 16px 32px;
      display: flex; align-items: center; justify-content: space-between;
      gap: 12px; flex-wrap: wrap;
      border-bottom: 1px solid var(--charcoal-700);
    }

    .pm-summary-items {
      display: flex; align-items: center; gap: 8px;
      font-size: 0.83rem; color: var(--charcoal-200);
    }

    .pm-summary-items i { color: var(--gold-400); }

    .pm-summary-total {
      font-family: var(--font-display);
      font-size: 1.3rem; font-weight: 700; color: var(--gold-400);
    }

    /* Body */
    .pm-body { padding: 28px 32px 32px; }

    /* Section label */
    .pm-section-label {
      font-size: 0.7rem; font-weight: 700;
      letter-spacing: 0.1em; text-transform: uppercase;
      color: var(--charcoal-400); margin-bottom: 14px;
      display: flex; align-items: center; gap: 8px;
    }

    .pm-section-label::after {
      content: ''; flex: 1; height: 1px; background: var(--charcoal-100);
    }

    /* Method toggles */
    .pm-methods {
      display: flex; gap: 10px; margin-bottom: 24px;
    }

    .pm-method-btn {
      flex: 1; padding: 11px 8px;
      border-radius: var(--radius-md);
      border: 1.5px solid var(--charcoal-100);
      background: var(--surface); cursor: pointer;
      font-family: var(--font-body); font-size: 0.8rem; font-weight: 600;
      color: var(--charcoal-600); transition: var(--transition);
      display: flex; align-items: center; justify-content: center; gap: 7px;
    }

    .pm-method-btn i { font-size: 1rem; }

    .pm-method-btn:hover {
      border-color: var(--gold-500); color: var(--charcoal-900);
    }

    .pm-method-btn.active {
      border-color: var(--gold-500);
      background: var(--gold-100); color: var(--charcoal-900);
      box-shadow: 0 0 0 3px rgba(212,169,60,.12);
    }

    /* Form fields */
    .pm-field { margin-bottom: 18px; }

    .pm-field label {
      display: block; font-size: 0.78rem; font-weight: 600;
      letter-spacing: 0.03em; color: var(--charcoal-600); margin-bottom: 7px;
    }

    .pm-field input,
    .pm-field select {
      width: 100%; padding: 13px 16px;
      border: 1.5px solid var(--charcoal-100);
      border-radius: var(--radius-md);
      background: #fff; color: var(--charcoal-900);
      font-family: var(--font-body); font-size: 0.92rem; font-weight: 400;
      outline: none; transition: var(--transition);
      -webkit-appearance: none; appearance: none;
    }

    .pm-field input::placeholder { color: var(--charcoal-200); }

    .pm-field input:focus,
    .pm-field select:focus {
      border-color: var(--gold-500);
      box-shadow: 0 0 0 3px rgba(212,169,60,.12);
      background: #fffdf5;
    }

    .pm-field input:focus:valid:not(:placeholder-shown) {
      border-color: var(--success);
      box-shadow: 0 0 0 3px rgba(30,122,74,.1);
    }

    /* Card number field with icon */
    .pm-card-wrap { position: relative; }

    .pm-card-wrap input { padding-right: 96px; }

    .pm-card-icons {
      position: absolute; right: 14px;
      top: 50%; transform: translateY(-50%);
      display: flex; gap: 5px; align-items: center; pointer-events: none;
    }

    .pm-card-icons span {
      background: var(--charcoal-100); border-radius: 4px;
      padding: 3px 7px; font-size: 0.65rem; font-weight: 700;
      letter-spacing: 0.04em; color: var(--charcoal-600);
    }

    /* Grid pair */
    .pm-row { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }

    /* Divider */
    .pm-divider {
      display: flex; align-items: center; gap: 12px;
      margin: 20px 0; color: var(--charcoal-200); font-size: 0.78rem;
    }

    .pm-divider::before, .pm-divider::after {
      content: ''; flex: 1; height: 1px; background: var(--charcoal-100);
    }

    /* Express pay buttons */
    .pm-express { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 4px; }

    .pm-express-btn {
      padding: 12px; border-radius: var(--radius-md);
      border: 1.5px solid var(--charcoal-100);
      background: var(--surface); cursor: pointer;
      font-family: var(--font-body); font-size: 0.88rem; font-weight: 700;
      color: var(--charcoal-800); transition: var(--transition);
      display: flex; align-items: center; justify-content: center; gap: 8px;
    }

    .pm-express-btn:hover {
      border-color: var(--charcoal-400);
      box-shadow: var(--shadow-sm);
    }

    .pm-express-btn.gpay { background: #000; color: #fff; border-color: #000; }
    .pm-express-btn.gpay:hover { background: #1a1a1a; }
    .pm-express-btn.applepay { background: #000; color: #fff; border-color: #000; }
    .pm-express-btn.applepay:hover { background: #1a1a1a; }

    /* Trust row */
    .pm-trust {
      display: flex; align-items: center; justify-content: center;
      gap: 20px; margin-top: 20px; flex-wrap: wrap;
    }

    .pm-trust-item {
      display: flex; align-items: center; gap: 5px;
      font-size: 0.72rem; color: var(--charcoal-400); font-weight: 500;
    }

    .pm-trust-item i { color: var(--success); font-size: 0.78rem; }

    /* CTA */
    .pm-cta {
      width: 100%; margin-top: 24px;
      background: var(--charcoal-900); color: #fff; border: none;
      padding: 17px; border-radius: var(--radius-full);
      font-family: var(--font-body); font-weight: 700; font-size: 0.95rem;
      letter-spacing: 0.04em; cursor: pointer; transition: var(--transition);
      display: flex; align-items: center; justify-content: center; gap: 10px;
      position: relative; overflow: hidden;
    }

    .pm-cta::before {
      content: ''; position: absolute; inset: 0;
      background: linear-gradient(90deg, transparent 0%, rgba(255,255,255,.06) 50%, transparent 100%);
      transform: translateX(-100%); transition: transform 0.5s;
    }

    .pm-cta:hover { background: var(--gold-500); color: var(--charcoal-900); }
    .pm-cta:hover::before { transform: translateX(100%); }

    .pm-cta i { font-size: 0.95rem; }

    /* "Buy Now" trigger buttons on product cards */
    .buy-now-btn {
      width: 100%; margin-top: 8px;
      background: var(--gold-500); color: var(--charcoal-900); border: none;
      padding: 12px 0; border-radius: var(--radius-md);
      font-family: var(--font-body); font-weight: 700; font-size: 0.85rem;
      letter-spacing: 0.03em; display: flex; align-items: center;
      justify-content: center; gap: 9px; cursor: pointer;
      transition: all var(--transition);
    }

    .buy-now-btn:hover { background: var(--gold-400); transform: translateY(-1px); box-shadow: var(--shadow-sm); }


    /* ============================================================
       AUTH MODAL
    ============================================================ */
    .auth-modal {
      background: var(--surface);
      border-radius: var(--radius-xl);
      width: 100%; max-width: 480px;
      box-shadow: 0 32px 80px rgba(0,0,0,.28), 0 8px 24px rgba(0,0,0,.14);
      border: 1px solid rgba(255,255,255,.06);
      transform: translateY(20px) scale(.98);
      transition: transform 0.35s cubic-bezier(.34,1.56,.64,1), opacity 0.25s;
      opacity: 0; overflow: hidden;
    }

    .auth-header {
      background: var(--charcoal-900);
      padding: 28px 32px 0;
      border-radius: var(--radius-xl) var(--radius-xl) 0 0;
    }

    .auth-header-top {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 24px;
    }

    .auth-header-top h2 {
      font-family: var(--font-display); font-size: 1.4rem;
      font-weight: 700; color: #fff; letter-spacing: -0.01em;
    }

    /* Tab toggle */
    .auth-tabs {
      display: flex; border-bottom: 1px solid var(--charcoal-700);
    }

    .auth-tab {
      flex: 1; padding: 12px 16px;
      font-family: var(--font-body); font-size: 0.83rem; font-weight: 600;
      letter-spacing: 0.04em; text-transform: uppercase;
      color: var(--charcoal-400); cursor: pointer; background: none; border: none;
      border-bottom: 2px solid transparent; margin-bottom: -1px;
      transition: var(--transition);
    }

    .auth-tab:hover { color: var(--charcoal-200); }

    .auth-tab.active {
      color: var(--gold-400); border-bottom-color: var(--gold-500);
    }

    /* Auth body */
    .auth-body { padding: 28px 32px 32px; }

    .auth-panel { display: none; }
    .auth-panel.active { display: block; }

    /* Social buttons */
    .auth-socials { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 20px; }

    .auth-social-btn {
      padding: 11px 12px;
      border: 1.5px solid var(--charcoal-100);
      border-radius: var(--radius-md); background: var(--surface);
      font-family: var(--font-body); font-size: 0.83rem; font-weight: 600;
      color: var(--charcoal-700); cursor: pointer; transition: var(--transition);
      display: flex; align-items: center; justify-content: center; gap: 8px;
    }

    .auth-social-btn:hover { border-color: var(--charcoal-400); box-shadow: var(--shadow-xs); }

    .auth-social-btn i { font-size: 1rem; }
    .auth-social-btn .fa-google { color: #ea4335; }
    .auth-social-btn .fa-apple { color: #1a1a1a; }

    /* Auth divider */
    .auth-divider {
      display: flex; align-items: center; gap: 12px;
      margin: 18px 0; color: var(--charcoal-200); font-size: 0.76rem;
    }

    .auth-divider::before, .auth-divider::after {
      content: ''; flex: 1; height: 1px; background: var(--charcoal-100);
    }

    /* Auth fields */
    .auth-field { margin-bottom: 16px; }

    .auth-field label {
      display: block; font-size: 0.78rem; font-weight: 600;
      letter-spacing: 0.03em; color: var(--charcoal-600); margin-bottom: 7px;
    }

    .auth-field-wrap { position: relative; }

    .auth-field input {
      width: 100%; padding: 13px 44px 13px 16px;
      border: 1.5px solid var(--charcoal-100);
      border-radius: var(--radius-md);
      background: #fff; color: var(--charcoal-900);
      font-family: var(--font-body); font-size: 0.92rem; font-weight: 400;
      outline: none; transition: var(--transition);
    }

    .auth-field input::placeholder { color: var(--charcoal-200); }

    .auth-field input:focus {
      border-color: var(--gold-500);
      box-shadow: 0 0 0 3px rgba(212,169,60,.12);
      background: #fffdf5;
    }

    .auth-field-icon {
      position: absolute; right: 14px; top: 50%;
      transform: translateY(-50%); color: var(--charcoal-200); font-size: 0.95rem;
      pointer-events: none;
    }

    /* Password strength bar */
    .pw-strength { margin-top: 8px; display: flex; gap: 4px; }

    .pw-bar {
      flex: 1; height: 3px; border-radius: 2px;
      background: var(--charcoal-100); transition: background 0.3s;
    }

    .pw-bar.weak   { background: var(--danger); }
    .pw-bar.medium { background: var(--gold-500); }
    .pw-bar.strong { background: var(--success); }

    .pw-label {
      font-size: 0.71rem; color: var(--charcoal-400);
      margin-top: 5px; font-weight: 500;
    }

    /* Forgot link */
    .auth-forgot {
      text-align: right; margin-top: -8px; margin-bottom: 16px;
    }

    .auth-forgot a {
      font-size: 0.78rem; color: var(--gold-600);
      text-decoration: none; font-weight: 500;
      transition: color var(--transition);
    }

    .auth-forgot a:hover { color: var(--gold-400); }

    /* Remember me */
    .auth-remember {
      display: flex; align-items: center; gap: 10px;
      margin-bottom: 20px; cursor: pointer;
    }

    .auth-remember input[type="checkbox"] {
      width: 17px; height: 17px; accent-color: var(--gold-500);
      cursor: pointer; flex-shrink: 0;
    }

    .auth-remember span {
      font-size: 0.82rem; color: var(--charcoal-600); font-weight: 400;
    }

    /* Terms */
    .auth-terms {
      font-size: 0.75rem; color: var(--charcoal-400);
      line-height: 1.55; margin-bottom: 18px;
    }

    .auth-terms a { color: var(--gold-600); text-decoration: none; }
    .auth-terms a:hover { color: var(--gold-400); }

    /* Submit */
    .auth-submit {
      width: 100%; background: var(--charcoal-900); color: #fff; border: none;
      padding: 15px; border-radius: var(--radius-full);
      font-family: var(--font-body); font-weight: 700; font-size: 0.92rem;
      letter-spacing: 0.04em; cursor: pointer; transition: var(--transition);
      display: flex; align-items: center; justify-content: center; gap: 8px;
    }

    .auth-submit:hover { background: var(--gold-500); color: var(--charcoal-900); }

    /* Auth footer switch */
    .auth-switch {
      text-align: center; margin-top: 18px;
      font-size: 0.82rem; color: var(--charcoal-400);
    }

    .auth-switch button {
      background: none; border: none; color: var(--gold-600);
      font-family: var(--font-body); font-weight: 600; font-size: 0.82rem;
      cursor: pointer; transition: color var(--transition); padding: 0;
    }

    .auth-switch button:hover { color: var(--gold-400); }

    /* Header auth trigger */
    .icon-link.auth-trigger { cursor: pointer; }

    @media (max-width: 560px) {
      .cart-sidebar { max-width: 100%; }
      .hero-card { padding: 36px 28px; }
      .hero-text h1 { font-size: 2.2rem; }
      .container { padding: 0 18px; }
      .pm-row { grid-template-columns: 1fr; }
      .pm-express { grid-template-columns: 1fr 1fr; }
      .pm-body, .pm-header { padding-left: 20px; padding-right: 20px; }
      .auth-body, .auth-header { padding-left: 20px; padding-right: 20px; }
      .pm-methods { flex-wrap: wrap; }
    }

  </style>
</head>

<body>

<header class="site-header">
  <div class="container">
    <div class="header-inner">
      <div class="logo-area">
        <i class="fas fa-store logo-icon"></i>
        <span class="logo-text">UrbanCart</span>
        <span class="logo-badge">fresh</span>
      </div>
      <div class="search-wrapper">
        <div class="search-box">
          <i class="fas fa-search"></i>
          <input type="text" placeholder="Search for sneakers, jackets, electronics..." id="searchInput">
          <button id="searchBtn"><i class="fas fa-arrow-right"></i> Find</button>
        </div>
      </div>
      <div class="nav-icons">
        <!-- Account icon now triggers auth modal -->
        <div class="icon-link auth-trigger" id="authTrigger">
          <i class="far fa-user"></i>
          <span>Account</span>
        </div>
        <div class="icon-link cart-badge" id="cartIcon">
          <i class="fas fa-shopping-bag"></i>
          <span class="cart-count" id="cartCount">0</span>
          <span>Cart</span>
        </div>
      </div>
    </div>
  </div>
  <div class="category-bar">
    <div class="container">
      <div class="category-list">
        <div class="category-item active" data-cat="all"><i class="fas fa-fire"></i> All</div>
        <div class="category-item" data-cat="mens"><i class="fas fa-tshirt"></i> Men's</div>
        <div class="category-item" data-cat="womens"><i class="fas fa-female"></i> Women's</div>
        <div class="category-item" data-cat="electronics"><i class="fas fa-laptop-code"></i> Electronics</div>
        <div class="category-item" data-cat="accessories"><i class="fas fa-gem"></i> Accessories</div>
      </div>
    </div>
  </div>
</header>


<main class="container">
  <div class="hero">
    <div class="hero-card">
      <div class="hero-text">
        <div class="hero-badge"><i class="fas fa-gift"></i> summer sale</div>
        <h1>Up to <span>40% off</span><br>streetwear essentials</h1>
        <p>Fresh styles, free shipping & easy returns. Shop the new collection.</p>
        <button class="hero-btn">Shop Now <i class="fas fa-arrow-right"></i></button>
      </div>
      <div class="hero-icon-area"><i class="fas fa-shopping-bag"></i> 🛍️</div>
    </div>
  </div>

  <div class="section-title">
    <h2>🔥 Featured for you</h2>
    <div class="view-all">View all →</div>
  </div>

  <div class="products-grid" id="productsGrid">
    <!-- products injected by JS -->
  </div>
</main>


<footer class="site-footer">
  <div class="container">
    <div class="footer-grid">
      <div class="footer-col">
        <h4>UrbanCart</h4>
        <p>Sustainable fashion & tech<br>Delivering joy worldwide.</p>
      </div>
      <div class="footer-col">
        <h4>Shop</h4>
        <a href="#">Men</a><a href="#">Women</a>
        <a href="#">Electronics</a><a href="#">Accessories</a>
      </div>
      <div class="footer-col">
        <h4>Support</h4>
        <a href="#">Help Center</a><a href="#">Returns</a><a href="#">Track Order</a>
      </div>
      <div class="footer-col">
        <h4>Follow</h4>
        <a href="#"><i class="fab fa-instagram"></i> Instagram</a>
        <a href="#"><i class="fab fa-twitter"></i> Twitter</a>
      </div>
    </div>
    <div class="copyright">© 2026 UrbanCart — clean layout for modern shopping</div>
  </div>
</footer>


<div id="toast" class="toast-msg" style="opacity:0; visibility:hidden;">Added to cart</div>


<!-- ═══════════════════════════════════════════════
     CART SIDEBAR
═══════════════════════════════════════════════ -->
<div id="cartOverlay" class="cart-overlay">
  <div class="cart-sidebar">
    <div class="cart-header">
      <h3><i class="fas fa-shopping-bag"></i> Your Cart</h3>
      <button class="close-cart" id="closeCartBtn">&times;</button>
    </div>
    <div class="cart-items-container" id="cartItemsContainer">
      <div class="empty-cart-msg">Your cart is empty. Start shopping!</div>
    </div>
    <div class="cart-footer" id="cartFooter" style="display:none;">
      <div class="cart-total">
        <span>Total</span>
        <span id="cartTotalPrice">$0.00</span>
      </div>
      <button class="checkout-btn" id="checkoutBtn">Proceed to Checkout →</button>
    </div>
  </div>
</div>


<!-- ═══════════════════════════════════════════════
     PAYMENT MODAL
═══════════════════════════════════════════════ -->
<div class="modal-overlay" id="paymentOverlay">
  <div class="payment-modal" role="dialog" aria-modal="true" aria-label="Secure Checkout">

    <div class="pm-header">
      <div class="pm-header-left">
        <h2>Secure Checkout</h2>
        <p>Complete your order below</p>
      </div>
      <div style="display:flex;align-items:center;gap:10px;flex-shrink:0;">
        <div class="pm-secure-badge"><i class="fas fa-lock"></i> SSL Secured</div>
        <button class="modal-close" id="closePaymentBtn" aria-label="Close">&times;</button>
      </div>
    </div>

    <!-- Order summary -->
    <div class="pm-summary">
      <div class="pm-summary-items">
        <i class="fas fa-shopping-bag"></i>
        <span id="pmItemCount">0 items in your order</span>
      </div>
      <div class="pm-summary-total" id="pmTotal">$0.00</div>
    </div>

    <div class="pm-body">

      <!-- Express pay -->
      <div class="pm-section-label">Express Checkout</div>
      <div class="pm-express">
        <button class="pm-express-btn gpay" onclick="handleExpressPay('Google Pay')">
          <i class="fab fa-google"></i> Pay
        </button>
        <button class="pm-express-btn applepay" onclick="handleExpressPay('Apple Pay')">
          <i class="fab fa-apple"></i> Pay
        </button>
      </div>

      <div class="pm-divider">or pay with card</div>

      <!-- Payment method tabs -->
      <div class="pm-section-label">Payment Method</div>
      <div class="pm-methods">
        <button class="pm-method-btn active" data-method="card" onclick="setPayMethod(this,'card')">
          <i class="fas fa-credit-card"></i> Card
        </button>
        <button class="pm-method-btn" data-method="upi" onclick="setPayMethod(this,'upi')">
          <i class="fas fa-mobile-alt"></i> UPI
        </button>
        <button class="pm-method-btn" data-method="netbanking" onclick="setPayMethod(this,'netbanking')">
          <i class="fas fa-university"></i> Net Banking
        </button>
        <button class="pm-method-btn" data-method="cod" onclick="setPayMethod(this,'cod')">
          <i class="fas fa-money-bill-wave"></i> COD
        </button>
      </div>

      <!-- Card panel -->
      <div id="panel-card">
        <div class="pm-section-label">Card Details</div>

        <div class="pm-field">
          <label>Cardholder Name</label>
          <input type="text" placeholder="As printed on card" autocomplete="cc-name">
        </div>

        <div class="pm-field">
          <label>Card Number</label>
          <div class="pm-card-wrap">
            <input type="text" placeholder="0000  0000  0000  0000"
              maxlength="19" autocomplete="cc-number" id="cardNumberInput">
            <div class="pm-card-icons">
              <span>VISA</span><span>MC</span>
            </div>
          </div>
        </div>

        <div class="pm-row">
          <div class="pm-field">
            <label>Expiry Date</label>
            <input type="text" placeholder="MM / YY" maxlength="7" autocomplete="cc-exp">
          </div>
          <div class="pm-field">
            <label>CVV / CVC</label>
            <input type="password" placeholder="•••" maxlength="4" autocomplete="cc-csc">
          </div>
        </div>

        <div class="pm-section-label" style="margin-top:8px;">Billing Address</div>

        <div class="pm-field">
          <label>Full Name</label>
          <input type="text" placeholder="Your full name" autocomplete="name">
        </div>

        <div class="pm-row">
          <div class="pm-field">
            <label>City</label>
            <input type="text" placeholder="Mumbai" autocomplete="address-level2">
          </div>
          <div class="pm-field">
            <label>PIN Code</label>
            <input type="text" placeholder="400001" maxlength="6">
          </div>
        </div>
      </div>

      <!-- UPI panel -->
      <div id="panel-upi" style="display:none;">
        <div class="pm-section-label">UPI Details</div>
        <div class="pm-field">
          <label>UPI ID</label>
          <input type="text" placeholder="yourname@upi">
        </div>
        <p style="font-size:.8rem;color:var(--charcoal-400);margin-top:-8px;">
          Enter your registered UPI ID (e.g. name@paytm, name@ybl)
        </p>
      </div>

      <!-- Net banking panel -->
      <div id="panel-netbanking" style="display:none;">
        <div class="pm-section-label">Select Your Bank</div>
        <div class="pm-field">
          <label>Bank</label>
          <select>
            <option value="">— Choose your bank —</option>
            <option>State Bank of India</option>
            <option>HDFC Bank</option>
            <option>ICICI Bank</option>
            <option>Axis Bank</option>
            <option>Kotak Mahindra Bank</option>
            <option>Yes Bank</option>
            <option>Other</option>
          </select>
        </div>
      </div>

      <!-- COD panel -->
      <div id="panel-cod" style="display:none;">
        <div style="background:var(--gold-100);border:1px solid var(--gold-400);border-radius:var(--radius-md);padding:16px 18px;margin-bottom:4px;">
          <p style="font-size:.88rem;color:var(--charcoal-700);font-weight:500;display:flex;align-items:flex-start;gap:10px;">
            <i class="fas fa-info-circle" style="color:var(--gold-600);margin-top:2px;flex-shrink:0;"></i>
            Cash on Delivery is available. An additional fee of ₹49 may apply. Please keep exact change ready at delivery.
          </p>
        </div>
        <div class="pm-field" style="margin-top:16px;">
          <label>Delivery Address</label>
          <input type="text" placeholder="House no., Street, Area">
        </div>
        <div class="pm-row">
          <div class="pm-field">
            <label>City</label>
            <input type="text" placeholder="Mumbai">
          </div>
          <div class="pm-field">
            <label>PIN Code</label>
            <input type="text" placeholder="400001" maxlength="6">
          </div>
        </div>
      </div>

      <!-- CTA -->
      <button class="pm-cta" id="payNowBtn">
        <i class="fas fa-lock"></i>
        <span id="payNowLabel">Pay Securely</span>
        <i class="fas fa-arrow-right"></i>
      </button>

      <!-- Trust signals -->
      <div class="pm-trust">
        <div class="pm-trust-item"><i class="fas fa-shield-alt"></i> 256-bit SSL</div>
        <div class="pm-trust-item"><i class="fas fa-undo"></i> Easy Returns</div>
        <div class="pm-trust-item"><i class="fas fa-check-circle"></i> Verified Seller</div>
        <div class="pm-trust-item"><i class="fas fa-headset"></i> 24/7 Support</div>
      </div>

    </div>
  </div>
</div>


<!-- ═══════════════════════════════════════════════
     AUTH MODAL (Login / Sign-Up)
═══════════════════════════════════════════════ -->
<div class="modal-overlay" id="authOverlay">
  <div class="auth-modal" role="dialog" aria-modal="true" aria-label="Account">

    <div class="auth-header">
      <div class="auth-header-top">
        <h2>Your Account</h2>
        <button class="modal-close" id="closeAuthBtn" aria-label="Close">&times;</button>
      </div>
      <div class="auth-tabs">
        <button class="auth-tab active" id="tabLogin" onclick="switchAuthTab('login')">Log In</button>
        <button class="auth-tab" id="tabSignup" onclick="switchAuthTab('signup')">Create Account</button>
      </div>
    </div>

    <div class="auth-body">

      <!-- Social login (shared) -->
      <div class="auth-socials">
        <button class="auth-social-btn" onclick="handleSocialAuth('Google')">
          <i class="fab fa-google"></i> Google
        </button>
        <button class="auth-social-btn" onclick="handleSocialAuth('Apple')">
          <i class="fab fa-apple"></i> Apple
        </button>
      </div>
      <div class="auth-divider">or continue with email</div>

      <!-- LOGIN PANEL -->
      <div class="auth-panel active" id="panelLogin">
        <div class="auth-field">
          <label>Email Address</label>
          <div class="auth-field-wrap">
            <input type="email" placeholder="you@example.com" autocomplete="email">
            <span class="auth-field-icon"><i class="far fa-envelope"></i></span>
          </div>
        </div>
        <div class="auth-field">
          <label>Password</label>
          <div class="auth-field-wrap">
            <input type="password" placeholder="Your password" autocomplete="current-password" id="loginPw">
            <span class="auth-field-icon" style="cursor:pointer;" onclick="togglePw('loginPw',this)">
              <i class="far fa-eye"></i>
            </span>
          </div>
        </div>
        <div class="auth-forgot"><a href="#">Forgot password?</a></div>
        <label class="auth-remember">
          <input type="checkbox"> <span>Keep me signed in</span>
        </label>
        <button class="auth-submit" onclick="handleAuthSubmit('login')">
          <i class="fas fa-sign-in-alt"></i> Log In
        </button>
        <div class="auth-switch">
          Don't have an account?
          <button onclick="switchAuthTab('signup')">Create one →</button>
        </div>
      </div>

      <!-- SIGN-UP PANEL -->
      <div class="auth-panel" id="panelSignup">
        <div class="pm-row" style="margin-bottom:0;">
          <div class="auth-field">
            <label>First Name</label>
            <div class="auth-field-wrap">
              <input type="text" placeholder="First" autocomplete="given-name">
              <span class="auth-field-icon"><i class="far fa-user"></i></span>
            </div>
          </div>
          <div class="auth-field">
            <label>Last Name</label>
            <div class="auth-field-wrap">
              <input type="text" placeholder="Last" autocomplete="family-name">
              <span class="auth-field-icon"><i class="far fa-user"></i></span>
            </div>
          </div>
        </div>
        <div class="auth-field">
          <label>Email Address</label>
          <div class="auth-field-wrap">
            <input type="email" placeholder="you@example.com" autocomplete="email">
            <span class="auth-field-icon"><i class="far fa-envelope"></i></span>
          </div>
        </div>
        <div class="auth-field">
          <label>Password</label>
          <div class="auth-field-wrap">
            <input type="password" placeholder="Create a strong password"
              autocomplete="new-password" id="signupPw" oninput="checkPwStrength(this.value)">
            <span class="auth-field-icon" style="cursor:pointer;" onclick="togglePw('signupPw',this)">
              <i class="far fa-eye"></i>
            </span>
          </div>
          <div class="pw-strength">
            <div class="pw-bar" id="pwBar1"></div>
            <div class="pw-bar" id="pwBar2"></div>
            <div class="pw-bar" id="pwBar3"></div>
            <div class="pw-bar" id="pwBar4"></div>
          </div>
          <div class="pw-label" id="pwLabel">Enter a password</div>
        </div>
        <p class="auth-terms">
          By creating an account you agree to our
          <a href="#">Terms of Service</a> and <a href="#">Privacy Policy</a>.
          We'll send occasional updates — unsubscribe anytime.
        </p>
        <button class="auth-submit" onclick="handleAuthSubmit('signup')">
          <i class="fas fa-user-plus"></i> Create Account
        </button>
        <div class="auth-switch">
          Already have an account?
          <button onclick="switchAuthTab('login')">Log in →</button>
        </div>
      </div>

    </div>
  </div>
</div>


<!-- ═══════════════════════════════════════════════
     ORIGINAL JAVASCRIPT (UNMODIFIED) + NEW MODULAR JS
═══════════════════════════════════════════════ -->
<script>
  /* ─── PRODUCT DATA (original) ─── */
  const products = [
    { id: 1, name: "Quilted Bomber Jacket",    category: "mens",        price: 89.99,  oldPrice: 129.99, icon: "fa-vest" },
    { id: 2, name: "Slim Fit Chino Pants",     category: "mens",        price: 59.99,  oldPrice: 79.99,  icon: "fa-tshirt" },
    { id: 3, name: "Oversized Knit Sweater",   category: "womens",      price: 69.99,  oldPrice: 99.99,  icon: "fa-tshirt" },
    { id: 4, name: "High-Waist Trousers",      category: "womens",      price: 74.99,  oldPrice: 99.99,  icon: "fa-female" },
    { id: 5, name: "Wireless Noise Cancelling",category: "electronics", price: 199.99, oldPrice: 279.99, icon: "fa-headphones" },
    { id: 6, name: "Smartwatch Ultra",         category: "electronics", price: 149.99, oldPrice: 229.99, icon: "fa-clock" },
    { id: 7, name: "Minimalist Backpack",      category: "accessories", price: 49.99,  oldPrice: 69.99,  icon: "fa-bag-shopping" },
    { id: 8, name: "Retro Sunglasses",         category: "accessories", price: 29.99,  oldPrice: 59.99,  icon: "fa-glasses" },
    { id: 9, name: "Leather Sneakers",         category: "mens",        price: 109.99, oldPrice: 159.99, icon: "fa-shoe-prints" },
    { id: 10, name: "Silk Midi Dress",         category: "womens",      price: 84.99,  oldPrice: 119.99, icon: "fa-dress" }
  ];

  /* ─── CART STATE (original) ─── */
  let cart = [];

  function findCartItem(productId) { return cart.find(item => item.id === productId); }

  function saveCartToLocal() { localStorage.setItem('urbanCart', JSON.stringify(cart)); }

  function loadCartFromLocal() {
    const saved = localStorage.getItem('urbanCart');
    if (saved) { try { cart = JSON.parse(saved); } catch(e) { cart = []; } }
    else { cart = []; }
    updateAllCartUI();
  }

  function addToCart(productId) {
    const product = products.find(p => p.id === productId);
    if (!product) return;
    const existing = findCartItem(productId);
    if (existing) {
      existing.quantity += 1;
      showToast(`🛒 ${product.name} quantity: ${existing.quantity}`);
    } else {
      cart.push({ id: product.id, name: product.name, price: product.price, quantity: 1, icon: product.icon });
      showToast(`✨ ${product.name} added to cart`);
    }
    saveCartToLocal();
    updateAllCartUI();
  }

  function updateQuantity(productId, delta) {
    const item = findCartItem(productId);
    if (!item) return;
    const newQty = item.quantity + delta;
    if (newQty <= 0) { removeItemCompletely(productId); }
    else { item.quantity = newQty; saveCartToLocal(); updateAllCartUI(); showToast(`🛍️ ${item.name} quantity: ${item.quantity}`); }
  }

  function removeItemCompletely(productId) {
    const item = findCartItem(productId);
    if (item) { cart = cart.filter(i => i.id !== productId); saveCartToLocal(); updateAllCartUI(); showToast(`🗑️ ${item.name} removed from cart`); }
  }

  function getCartTotal() { return cart.reduce((sum, item) => sum + (item.price * item.quantity), 0); }
  function getTotalItems() { return cart.reduce((sum, item) => sum + item.quantity, 0); }

  function updateAllCartUI() {
    const cartCountSpan = document.getElementById('cartCount');
    if (cartCountSpan) cartCountSpan.textContent = getTotalItems();
    const container = document.getElementById('cartItemsContainer');
    const footer = document.getElementById('cartFooter');
    if (!container) return;
    if (cart.length === 0) {
      container.innerHTML = `<div class="empty-cart-msg"><i class="fas fa-bag-shopping" style="font-size:3rem;opacity:0.3;margin-bottom:16px;display:block;"></i>Your cart is empty.<br>Add some cool items!</div>`;
      if (footer) footer.style.display = 'none';
      return;
    }
    if (footer) footer.style.display = 'block';
    container.innerHTML = cart.map(item => {
      const iconClass = item.icon || 'fa-bag-shopping';
      return `<div class="cart-item" data-id="${item.id}">
        <div class="cart-item-icon"><i class="fas ${iconClass}"></i></div>
        <div class="cart-item-details">
          <div class="cart-item-name">${escapeHtml(item.name)}</div>
          <div class="cart-item-price">$${item.price.toFixed(2)}</div>
          <div class="cart-item-actions">
            <button class="qty-btn" data-action="decr" data-id="${item.id}">−</button>
            <span class="item-quantity">${item.quantity}</span>
            <button class="qty-btn" data-action="incr" data-id="${item.id}">+</button>
            <button class="remove-item" data-action="remove" data-id="${item.id}">Remove</button>
          </div>
        </div>
      </div>`;
    }).join('');
    const totalSpan = document.getElementById('cartTotalPrice');
    if (totalSpan) totalSpan.textContent = `$${getCartTotal().toFixed(2)}`;
    document.querySelectorAll('.qty-btn').forEach(btn => {
      btn.addEventListener('click', (e) => {
        e.stopPropagation();
        const productId = parseInt(btn.getAttribute('data-id'));
        const action = btn.getAttribute('data-action');
        if (action === 'incr') updateQuantity(productId, 1);
        if (action === 'decr') updateQuantity(productId, -1);
      });
    });
    document.querySelectorAll('.remove-item').forEach(btn => {
      btn.addEventListener('click', (e) => {
        e.stopPropagation();
        removeItemCompletely(parseInt(btn.getAttribute('data-id')));
      });
    });
  }

  function openCart() { document.getElementById('cartOverlay')?.classList.add('open'); updateAllCartUI(); }
  function closeCart() { document.getElementById('cartOverlay')?.classList.remove('open'); }

  let toastTimeout;
  function showToast(message) {
    const toastEl = document.getElementById('toast');
    if (!toastEl) return;
    toastEl.textContent = message;
    toastEl.style.visibility = 'visible'; toastEl.style.opacity = '1';
    if (toastTimeout) clearTimeout(toastTimeout);
    toastTimeout = setTimeout(() => {
      toastEl.style.opacity = '0';
      setTimeout(() => { if(toastEl) toastEl.style.visibility = 'hidden'; }, 300);
    }, 2000);
  }

  function escapeHtml(str) {
    return str.replace(/[&<>]/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;' }[m]));
  }

  let activeCategory = 'all', searchQuery = '';

  function getFilteredProducts() {
    let filtered = [...products];
    if (activeCategory !== 'all') filtered = filtered.filter(p => p.category === activeCategory);
    if (searchQuery.trim()) { const q = searchQuery.trim().toLowerCase(); filtered = filtered.filter(p => p.name.toLowerCase().includes(q)); }
    return filtered;
  }

  function renderProducts() {
    const grid = document.getElementById('productsGrid');
    if (!grid) return;
    const filtered = getFilteredProducts();
    if (filtered.length === 0) {
      grid.innerHTML = `<div style="grid-column:1/-1;text-align:center;padding:80px;color:var(--charcoal-400);">🕶️ No products match.</div>`;
      return;
    }
    grid.innerHTML = filtered.map(p => {
      const iconClass = p.icon || 'fa-bag-shopping';
      return `<div class="product-card">
        <div class="product-img"><i class="fas ${iconClass}" style="font-size:3rem;"></i></div>
        <div class="product-info">
          <div class="product-title">${escapeHtml(p.name)}</div>
          <div class="product-category">${p.category}</div>
          <div class="price-row">
            <span class="current-price">$${p.price.toFixed(2)}</span>
            ${p.oldPrice ? `<span class="old-price">$${p.oldPrice.toFixed(2)}</span>` : ''}
          </div>
          <button class="add-to-cart" data-id="${p.id}"><i class="fas fa-shopping-cart"></i> Add to Cart</button>
          <button class="buy-now-btn" data-id="${p.id}"><i class="fas fa-bolt"></i> Buy Now</button>
        </div>
      </div>`;
    }).join('');
    document.querySelectorAll('.add-to-cart').forEach(btn => {
      btn.addEventListener('click', () => addToCart(parseInt(btn.getAttribute('data-id'))));
    });
    document.querySelectorAll('.buy-now-btn').forEach(btn => {
      btn.addEventListener('click', () => openPaymentModal(parseInt(btn.getAttribute('data-id'))));
    });
  }

  function setActiveCategory(cat) {
    activeCategory = cat;
    document.querySelectorAll('.category-item').forEach(el => {
      el.classList.toggle('active', el.getAttribute('data-cat') === cat);
    });
    renderProducts();
  }

  /* ─── ORIGINAL EVENT BINDING (original) ─── */
  document.addEventListener('DOMContentLoaded', () => {
    loadCartFromLocal();
    renderProducts();
    document.querySelectorAll('.category-item').forEach(el => {
      el.addEventListener('click', () => setActiveCategory(el.getAttribute('data-cat')));
    });
    document.getElementById('searchBtn')?.addEventListener('click', () => {
      searchQuery = document.getElementById('searchInput')?.value || '';
      renderProducts();
    });
    document.getElementById('searchInput')?.addEventListener('keyup', (e) => {
      if (e.key === 'Enter') { searchQuery = e.target.value; renderProducts(); }
    });
    document.querySelector('.hero-btn')?.addEventListener('click', () => showToast('✨ Summer collection unlocked! Use code: FRESH10'));
    document.querySelector('.view-all')?.addEventListener('click', () => {
      setActiveCategory('all');
      if(document.getElementById('searchInput')) document.getElementById('searchInput').value = '';
      searchQuery = ''; renderProducts();
    });
    document.getElementById('cartIcon')?.addEventListener('click', openCart);
    document.getElementById('closeCartBtn')?.addEventListener('click', closeCart);
    document.getElementById('cartOverlay')?.addEventListener('click', (e) => {
      if(e.target === document.getElementById('cartOverlay')) closeCart();
    });
    document.getElementById('checkoutBtn')?.addEventListener('click', () => {
      closeCart();
      openPaymentModal(null); // open with current cart
    });
    updateAllCartUI();

    /* ─── NEW: auth trigger ─── */
    document.getElementById('authTrigger')?.addEventListener('click', openAuthModal);
    document.getElementById('closeAuthBtn')?.addEventListener('click', closeAuthModal);
    document.getElementById('authOverlay')?.addEventListener('click', (e) => {
      if (e.target === document.getElementById('authOverlay')) closeAuthModal();
    });

    /* ─── NEW: payment modal close ─── */
    document.getElementById('closePaymentBtn')?.addEventListener('click', closePaymentModal);
    document.getElementById('paymentOverlay')?.addEventListener('click', (e) => {
      if (e.target === document.getElementById('paymentOverlay')) closePaymentModal();
    });
    document.getElementById('payNowBtn')?.addEventListener('click', handlePayNow);

    /* Card number formatter */
    document.getElementById('cardNumberInput')?.addEventListener('input', (e) => {
      let v = e.target.value.replace(/\D/g,'').substring(0,16);
      e.target.value = v.replace(/(.{4})/g,'$1  ').trim();
    });
  });


  /* ════════════════════════════════════════════
     PAYMENT MODAL MODULE
  ════════════════════════════════════════════ */
  let buyNowProduct = null;

  function openPaymentModal(productId) {
    buyNowProduct = productId ? products.find(p => p.id === productId) : null;
    const overlay = document.getElementById('paymentOverlay');
    const pmItems = document.getElementById('pmItemCount');
    const pmTotal = document.getElementById('pmTotal');
    const payLabel = document.getElementById('payNowLabel');

    if (buyNowProduct) {
      pmItems.textContent = `1 item — ${buyNowProduct.name}`;
      pmTotal.textContent = `$${buyNowProduct.price.toFixed(2)}`;
      payLabel.textContent = `Pay $${buyNowProduct.price.toFixed(2)}`;
    } else {
      const total = getCartTotal();
      const count = getTotalItems();
      pmItems.textContent = `${count} item${count !== 1 ? 's' : ''} in your order`;
      pmTotal.textContent = `$${total.toFixed(2)}`;
      payLabel.textContent = `Pay $${total.toFixed(2)}`;
    }
    overlay?.classList.add('open');
    document.body.style.overflow = 'hidden';
  }

  function closePaymentModal() {
    document.getElementById('paymentOverlay')?.classList.remove('open');
    document.body.style.overflow = '';
  }

  function setPayMethod(btn, method) {
    document.querySelectorAll('.pm-method-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    ['card','upi','netbanking','cod'].forEach(m => {
      const panel = document.getElementById(`panel-${m}`);
      if (panel) panel.style.display = m === method ? 'block' : 'none';
    });
  }

  function handleExpressPay(provider) {
    closePaymentModal();
    showToast(`✅ Redirecting to ${provider}… (demo)`);
  }

  function handlePayNow() {
    const total = buyNowProduct
      ? `$${buyNowProduct.price.toFixed(2)}`
      : `$${getCartTotal().toFixed(2)}`;
    closePaymentModal();
    showToast(`✅ Order placed! ${total} — Thank you (demo)`);
    if (!buyNowProduct) { cart = []; saveCartToLocal(); updateAllCartUI(); }
  }


  /* ════════════════════════════════════════════
     AUTH MODAL MODULE
  ════════════════════════════════════════════ */
  function openAuthModal() {
    document.getElementById('authOverlay')?.classList.add('open');
    document.body.style.overflow = 'hidden';
  }

  function closeAuthModal() {
    document.getElementById('authOverlay')?.classList.remove('open');
    document.body.style.overflow = '';
  }

  function switchAuthTab(tab) {
    document.getElementById('tabLogin').classList.toggle('active', tab === 'login');
    document.getElementById('tabSignup').classList.toggle('active', tab === 'signup');
    document.getElementById('panelLogin').classList.toggle('active', tab === 'login');
    document.getElementById('panelSignup').classList.toggle('active', tab === 'signup');
  }

  function handleAuthSubmit(type) {
    closeAuthModal();
    showToast(type === 'login' ? '👋 Welcome back! Logged in (demo)' : '🎉 Account created! Welcome (demo)');
  }

  function handleSocialAuth(provider) {
    closeAuthModal();
    showToast(`🔗 Signing in with ${provider}… (demo)`);
  }

  function togglePw(inputId, iconWrap) {
    const input = document.getElementById(inputId);
    const icon = iconWrap.querySelector('i');
    if (input.type === 'password') {
      input.type = 'text';
      icon.className = 'far fa-eye-slash';
    } else {
      input.type = 'password';
      icon.className = 'far fa-eye';
    }
  }

  function checkPwStrength(val) {
    const bars = [document.getElementById('pwBar1'), document.getElementById('pwBar2'),
                  document.getElementById('pwBar3'), document.getElementById('pwBar4')];
    const label = document.getElementById('pwLabel');
    bars.forEach(b => { b.className = 'pw-bar'; });
    if (!val) { label.textContent = 'Enter a password'; label.style.color = 'var(--charcoal-400)'; return; }
    let score = 0;
    if (val.length >= 8) score++;
    if (/[A-Z]/.test(val)) score++;
    if (/[0-9]/.test(val)) score++;
    if (/[^A-Za-z0-9]/.test(val)) score++;
    const cls = score <= 1 ? 'weak' : score === 2 ? 'medium' : score === 3 ? 'medium' : 'strong';
    const labels = { weak: 'Weak', medium: 'Fair', strong: 'Strong' };
    const colors = { weak: 'var(--danger)', medium: 'var(--gold-500)', strong: 'var(--success)' };
    for (let i = 0; i < score; i++) bars[i].classList.add(cls);
    label.textContent = labels[cls];
    label.style.color = colors[cls];
  }
</script>

</body>
</html>
