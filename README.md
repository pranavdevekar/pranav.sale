<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f6f3ed">
  <meta name="description" content="Discover the end-of-season edit: thoughtful pieces, now up to 50% off.">
  <title>The Sale Edit — Studio &amp; Co.</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #20211f;
      --muted: #74756f;
      --paper: #f6f3ed;
      --white: #fffefa;
      --accent: #bd4d35;
      --line: #dedbd3;
      --serif: Georgia, "Times New Roman", serif;
      --sans: "Helvetica Neue", Helvetica, Arial, sans-serif;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body { margin: 0; color: var(--ink); background: var(--paper); font-family: var(--sans); }
    a { color: inherit; text-decoration: none; }
    button { font: inherit; }
    .announcement { padding: 10px 20px; color: white; background: var(--ink); text-align: center; font-size: 11px; letter-spacing: .14em; text-transform: uppercase; }
    .header { height: 76px; padding: 0 6vw; display: flex; align-items: center; justify-content: space-between; border-bottom: 1px solid var(--line); background: var(--paper); }
    .brand { font-family: var(--serif); font-size: 24px; letter-spacing: -.05em; }
    .nav { display: flex; gap: 30px; font-size: 12px; letter-spacing: .08em; text-transform: uppercase; }
    .header-actions { display: flex; align-items: center; gap: 18px; font-size: 12px; }
    .cart-count { display: inline-grid; place-items: center; width: 21px; height: 21px; margin-left: 4px; border: 1px solid var(--ink); border-radius: 50%; font-size: 10px; }
    .hero { min-height: 490px; padding: 78px 8vw; display: grid; grid-template-columns: 1.05fr .95fr; align-items: center; gap: 5vw; overflow: hidden; background: #e8dfd3; }
    .eyebrow { margin: 0 0 20px; color: var(--accent); font-size: 11px; letter-spacing: .2em; text-transform: uppercase; }
    h1 { max-width: 620px; margin: 0; font-family: var(--serif); font-size: clamp(54px, 8vw, 104px); font-weight: 400; line-height: .92; letter-spacing: -.065em; }
    .hero-copy { max-width: 390px; margin: 24px 0 30px; color: #575750; font-size: 14px; line-height: 1.8; }
    .button { display: inline-flex; min-height: 48px; align-items: center; justify-content: center; padding: 0 24px; border: 1px solid var(--ink); background: var(--ink); color: white; font-size: 11px; letter-spacing: .12em; text-transform: uppercase; transition: background .2s, color .2s; cursor: pointer; }
    .button:hover { background: transparent; color: var(--ink); }
    .hero-art { position: relative; min-height: 330px; display: grid; place-items: center; }
    .sun { position: absolute; width: min(32vw, 320px); aspect-ratio: 1; border-radius: 50%; background: #c97b5e; }
    .hero-art img { position: relative; z-index: 1; width: 100%; max-width: 380px; height: 390px; object-fit: cover; mix-blend-mode: multiply; }
    .sale-stamp { position: absolute; z-index: 2; right: 2%; bottom: 8%; width: 100px; height: 100px; display: grid; place-items: center; border: 1px solid var(--ink); border-radius: 50%; background: var(--paper); font-family: var(--serif); font-size: 22px; line-height: 1; text-align: center; transform: rotate(12deg); }
    .ticker { padding: 17px 10px; border-bottom: 1px solid var(--line); overflow: hidden; white-space: nowrap; text-align: center; font-size: 10px; letter-spacing: .2em; text-transform: uppercase; }
    .ticker span { padding: 0 22px; }
    .section { padding: 76px 6vw; }
    .section-heading { display: flex; align-items: end; justify-content: space-between; gap: 20px; margin-bottom: 28px; }
    .section-heading h2 { margin: 0; font-family: var(--serif); font-size: clamp(36px, 5vw, 58px); font-weight: 400; letter-spacing: -.05em; }
    .section-heading p { max-width: 280px; margin: 0; color: var(--muted); font-size: 12px; line-height: 1.6; }
    .filters { display: flex; gap: 8px; margin: 0 0 22px; flex-wrap: wrap; }
    .filter { padding: 9px 14px; border: 1px solid var(--line); background: transparent; color: var(--ink); font-size: 10px; letter-spacing: .1em; text-transform: uppercase; cursor: pointer; }
    .filter.active, .filter:hover { border-color: var(--ink); background: var(--ink); color: white; }
    .products { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 18px; }
    .product { min-width: 0; }
    .product-image { position: relative; aspect-ratio: 4 / 5; overflow: hidden; background: #e8e4dc; }
    .product-image img { width: 100%; height: 100%; object-fit: cover; transition: transform .45s; }
    .product:hover .product-image img { transform: scale(1.04); }
    .badge { position: absolute; top: 12px; left: 12px; padding: 7px 9px; background: var(--white); font-size: 9px; letter-spacing: .1em; text-transform: uppercase; }
    .product-details { padding: 14px 0 0; }
    .product-title { margin: 0 0 7px; font-family: var(--serif); font-size: 17px; font-weight: 400; }
    .product-meta { display: flex; align-items: center; justify-content: space-between; gap: 8px; color: var(--muted); font-size: 11px; }
    .price { color: var(--ink); }
    .price del { margin-right: 5px; color: #99968e; }
    .add-button { width: 100%; margin-top: 12px; padding: 10px; border: 1px solid var(--line); background: transparent; color: var(--ink); font-size: 10px; letter-spacing: .1em; text-transform: uppercase; cursor: pointer; }
    .add-button:hover { border-color: var(--ink); background: var(--ink); color: white; }
    .editorial { margin: 0 6vw 76px; padding: 54px 7vw; display: flex; align-items: center; justify-content: space-between; gap: 30px; background: #d7ded4; }
    .editorial h2 { max-width: 550px; margin: 0; font-family: var(--serif); font-size: clamp(34px, 5vw, 58px); font-weight: 400; letter-spacing: -.05em; }
    .editorial p { max-width: 340px; color: #535b52; font-size: 13px; line-height: 1.8; }
    footer { padding: 34px 6vw; display: flex; justify-content: space-between; gap: 20px; border-top: 1px solid var(--line); color: var(--muted); font-size: 11px; }
    @media (max-width: 850px) {
      .hero { padding: 60px 7vw; grid-template-columns: 1fr 1fr; }
      .hero-art img { height: 320px; }
      .products { grid-template-columns: repeat(2, minmax(0, 1fr)); row-gap: 28px; }
      .nav { gap: 14px; }
      .editorial { align-items: flex-start; flex-direction: column; }
    }
    @media (max-width: 580px) {
      .announcement { font-size: 9px; }
      .header { height: 64px; padding: 0 5vw; }
      .brand { font-size: 21px; }
      .nav { display: none; }
      .hero { padding: 52px 7vw 34px; grid-template-columns: 1fr; gap: 14px; }
      .hero-art { min-height: 275px; }
      .hero-art img { height: 290px; }
      .sun { width: 240px; }
      .sale-stamp { right: 7%; bottom: 4%; width: 78px; height: 78px; font-size: 18px; }
      .section { padding: 54px 5vw; }
      .section-heading { align-items: flex-start; flex-direction: column; }
      .products { gap: 23px 12px; }
      .product-title { font-size: 15px; }
      .product-meta { align-items: flex-start; flex-direction: column; gap: 5px; }
      .editorial { margin: 0 5vw 54px; padding: 36px 7vw; }
      footer { flex-direction: column; }
    }
  </style>
</head>
<body>
  <div class="announcement">End-of-season sale · Up to 50% off · Complimentary shipping over $100</div>
  <header class="header">
    <a class="brand" href="#top" aria-label="Studio and Co. home">studio &amp; co.</a>
    <nav class="nav" aria-label="Main navigation">
      <a href="#new">New in</a><a href="#sale">Shop sale</a><a href="#story">Our story</a>
    </nav>
    <div class="header-actions"><a href="#sale">Search</a><a href="#sale">Bag <span class="cart-count" id="cart-count">0</span></a></div>
  </header>

  <main id="top">
    <section class="hero" aria-labelledby="hero-title">
      <div>
        <p class="eyebrow">A little something, for less</p>
        <h1 id="hero-title">The Sale<br> Edit<span style="color:var(--accent)">.</span></h1>
        <p class="hero-copy">Good things, considered prices. Meet the pieces we love, now up to 50% off for a limited time.</p>
        <a class="button" href="#sale">Shop the sale <span aria-hidden="true">&nbsp;↗</span></a>
      </div>
      <div class="hero-art" aria-label="Featured seasonal style">
        <div class="sun"></div>
        <img src="https://images.unsplash.com/photo-153910定?auto=format&amp;fit=crop&amp;w=800&amp;q=85" alt="Model wearing a relaxed seasonal outfit" onerror="this.src='https://images.unsplash.com/photo-1539109136881-3be0616acf4b?auto=format&fit=crop&w=800&q=85'">
        <div class="sale-stamp">up to<br>50% off</div>
      </div>
    </section>

    <div class="ticker" aria-label="Sale highlights"><span>Limited time only</span> ✳ <span>Thoughtful finds</span> ✳ <span>Up to 50% off</span> ✳ <span>Limited time only</span></div>

    <section class="section" id="sale" aria-labelledby="sale-title">
      <div class="section-heading">
        <div><p class="eyebrow">The good stuff</p><h2 id="sale-title">Sale favourites</h2></div>
        <p>Last chance to find your new favourite. A few lovely things, at even lovelier prices.</p>
      </div>
      <div class="filters" role="group" aria-label="Filter products">
        <button class="filter active" data-filter="all">All pieces</button>
        <button class="filter" data-filter="clothing">Clothing</button>
        <button class="filter" data-filter="accessories">Accessories</button>
        <button class="filter" data-filter="home">Home</button>
      </div>
      <div class="products" id="product-grid">
        <article class="product" data-category="clothing">
          <div class="product-image"><img src="https://images.unsplash.com/photo-1548126032-079a0fb0099d?auto=format&amp;fit=crop&amp;w=700&amp;q=85" alt="Soft neutral linen shirt" loading="lazy"><span class="badge">-30%</span></div>
          <div class="product-details"><h3 class="product-title">The Everyday Linen Shirt</h3><div class="product-meta"><span>Natural / S–XL</span><span class="price"><del>$98</del> $68</span></div><button class="add-button">Add to bag</button></div>
        </article>
        <article class="product" data-category="accessories">
          <div class="product-image"><img src="https://images.unsplash.com/photo-1584917865442-de89df76afd3?auto=format&amp;fit=crop&amp;w=700&amp;q=85" alt="Minimal leather shoulder bag" loading="lazy"><span class="badge">-25%</span></div>
          <div class="product-details"><h3 class="product-title">The Sunday Shoulder Bag</h3><div class="product-meta"><span>Chestnut / One size</span><span class="price"><del>$160</del> $120</span></div><button class="add-button">Add to bag</button></div>
        </article>
        <article class="product" data-category="clothing">
          <div class="product-image"><img src="https://images.unsplash.com/photo-1539109136881-3be0616acf4b?auto=format&amp;fit=crop&amp;w=700&amp;q=85" alt="Flowing summer dress" loading="lazy"><span class="badge">-40%</span></div>
          <div class="product-details"><h3 class="product-title">The Weekend Midi Dress</h3><div class="product-meta"><span>Terracotta / XS–L</span><span class="price"><del>$145</del> $87</span></div><button class="add-button">Add to bag</button></div>
        </article>
        <article class="product" data-category="home">
          <div class="product-image"><img src="https://images.unsplash.com/photo-1600210492486-724fe5c67fb0?auto=format&amp;fit=crop&amp;w=700&amp;q=85" alt="Warm, naturally styled living room" loading="lazy"><span class="badge">-20%</span></div>
          <div class="product-details"><h3 class="product-title">The Sunday Throw</h3><div class="product-meta"><span>Oatmeal / 130 × 180 cm</span><span class="price"><del>$110</del> $88</span></div><button class="add-button">Add to bag</button></div>
        </article>
      </div>
    </section>

    <section class="editorial" id="story">
      <div><p class="eyebrow">Made to be kept</p><h2>Fewer things.<br>Better things.</h2></div>
      <div><p>We believe the best finds are the ones you reach for again and again. Explore thoughtful, everyday pieces made for living in.</p><a class="button" href="#sale">Find your favourite</a></div>
    </section>
  </main>

  <footer id="new"><span>© 2026 Studio &amp; Co. — A demo storefront template.</span><span>Shipping &nbsp;·&nbsp; Returns &nbsp;·&nbsp; Contact</span></footer>
  <script>
    const filterButtons = document.querySelectorAll('.filter');
    const products = document.querySelectorAll('.product');
    filterButtons.forEach((button) => {
      button.addEventListener('click', () => {
        filterButtons.forEach((item) => item.classList.remove('active'));
        button.classList.add('active');
        const filter = button.dataset.filter;
        products.forEach((product) => {
          product.hidden = filter !== 'all' && product.dataset.category !== filter;
        });
      });
    });

    let cartCount = 0;
    document.querySelectorAll('.add-button').forEach((button) => {
      button.addEventListener('click', () => {
        cartCount += 1;
        document.getElementById('cart-count').textContent = cartCount;
        button.textContent = 'Added ✓';
        window.setTimeout(() => { button.textContent = 'Add to bag'; }, 1200);
      });
    });
  </script>
</body>
</html>
