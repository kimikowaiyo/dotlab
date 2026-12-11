

<!DOCTYPE html>

<html lang="ja">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<meta name="theme-color" content="#080d18">

<title>DOTLAB - Games & Tools</title>

<style>

:root {

  --bg: #080d18;

  --panel: #111a2b;

  --panel2: #172238;

  --line: #263650;

  --text: #f4f7ff;

  --muted: #9aa9c0;

  --blue: #62a5ff;

  --cyan: #59e0dc;

}

* { box-sizing: border-box; }

body {

  margin: 0;

  background: var(--bg);

  color: var(--text);

  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI",

    "Noto Sans JP", sans-serif;

}

a { color: inherit; text-decoration: none; }

header {

  height: 72px;

  display: flex;

  align-items: center;

  justify-content: space-between;

  padding: 0 7%;

  border-bottom: 1px solid var(--line);

  background: rgba(8,13,24,.94);

}

.logo {

  font-size: 25px;

  font-weight: 900;

  letter-spacing: 2px;

}

.logo span { color: var(--blue); }

.header-label {

  color: var(--muted);

  font-size: 13px;

}

main {

  width: min(1100px, 88%);

  margin: auto;

}

.hero {

  padding: 95px 0 75px;

}

.eyebrow {

  color: var(--cyan);

  font-size: 12px;

  font-weight: 800;

  letter-spacing: 3px;

}

.hero h1 {

  font-size: clamp(42px, 8vw, 76px);

  line-height: 1.08;

  margin: 18px 0;

  letter-spacing: -2px;

}

.hero h1 span {

  color: var(--blue);

}

.hero p {

  color: var(--muted);

  line-height: 1.9;

  font-size: 15px;

}

.hero-button {

  display: inline-block;

  margin-top: 22px;

  padding: 14px 24px;

  background: var(--blue);

  color: #07101e;

  border-radius: 10px;

  font-weight: 800;

}

.section-heading {

  display: flex;

  justify-content: space-between;

  align-items: center;

  margin-bottom: 22px;

}

.section-heading h2 {

  font-size: 25px;

  margin: 0;

}

.section-heading p {

  color: var(--muted);

  font-size: 13px;

}

.search {

  width: 100%;

  padding: 15px 17px;

  background: var(--panel);

  border: 1px solid var(--line);

  border-radius: 11px;

  color: white;

  font-size: 15px;

  outline: none;

  margin-bottom: 22px;

}

.search:focus { border-color: var(--blue); }

.games {

  display: grid;

  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));

  gap: 20px;

}

.game-card {

  background: var(--panel);

  border: 1px solid var(--line);

  border-radius: 17px;

  overflow: hidden;

  transition: .2s;

}

.game-card:hover {

  transform: translateY(-4px);

  border-color: var(--blue);

}

.game-art {

  height: 165px;

  background:

    radial-gradient(circle at 50% 50%, #244e80 0%, transparent 48%),

    linear-gradient(135deg, #101d35, #0b1220);

  display: flex;

  justify-content: center;

  align-items: center;

  position: relative;

  overflow: hidden;

}

.game-art::before,

.game-art::after {

  content: "";

  position: absolute;

  width: 130px;

  height: 130px;

  border: 1px solid rgba(100,170,255,.2);

  transform: rotate(45deg);

}

.game-art::after {

  width: 85px;

  height: 85px;

}

.game-symbol {

  z-index: 1;

  font-size: 55px;

  font-weight: 900;

  color: #8cc5ff;

  text-shadow: 0 0 30px #398cff;

}

.game-info { padding: 20px; }

.game-tag {

  display: inline-block;

  color: var(--cyan);

  background: rgba(89,224,220,.1);

  padding: 5px 9px;

  border-radius: 6px;

  font-size: 11px;

  font-weight: 800;

}

.game-info h3 {

  margin: 13px 0 8px;

  font-size: 20px;

}

.game-info p {

  color: var(--muted);

  font-size: 13px;

  line-height: 1.7;

  min-height: 44px;

}

.play-button {

  display: block;

  text-align: center;

  background: var(--panel2);

  border: 1px solid var(--line);

  padding: 12px;

  border-radius: 9px;

  margin-top: 17px;

  font-size: 13px;

  font-weight: 800;

}

.game-card:hover .play-button {

  background: var(--blue);

  color: #07101e;

}

.empty {

  display: none;

  color: var(--muted);

  text-align: center;

  padding: 40px;

}

.notice {

  margin: 55px 0 75px;

  padding: 25px;

  background: var(--panel);

  border: 1px solid var(--line);

  border-radius: 14px;

}

.notice h3 { margin-top: 0; }

.notice p {

  color: var(--muted);

  line-height: 1.8;

  font-size: 13px;

}

footer {

  border-top: 1px solid var(--line);

  padding: 28px 6%;

  text-align: center;

  color: var(--muted);

  font-size: 12px;

}

@media(max-width:600px) {

  header { padding: 0 6%; height: 64px; }

  .logo { font-size: 22px; }

  main { width: 88%; }

  .hero { padding: 70px 0 55px; }

  .hero h1 { font-size: 47px; }

  .section-heading h2 { font-size: 22px; }

}

</style>

</head>

<body>

<header>

  <a class="logo" href="./">DOT<span>LAB</span></a>

  <div class="header-label">GAMES & TOOLS</div>

</header>

<main>

  <section class="hero">

    <div class="eyebrow">WELCOME TO DOTLAB</div>

    <h1>PLAY.<br><span>CREATE.</span><br>EXPLORE.</h1>

    <p>

      さまざまなゲームやツールを楽しめる場所。<br>

      ここから、新しい遊びを見つけよう。

    </p>

    <a class="hero-button" href="#games">ゲームを探す ↓</a>

  </section>

  <section id="games">

    <div class="section-heading">

      <h2>ゲーム一覧</h2>

      <p>GAMES</p>

    </div>

    <input

      id="search"

      class="search"

      type="search"

      placeholder="ゲーム名を検索..."

      aria-label="ゲーム名を検索"

    >

    <div class="games" id="gameList">

      <article class="game-card" data-name="reflex four 反射神経">

        <a href="https://kimikowaiyo.github.io/index/reflex-four.html">

          <div class="game-art">

            <div class="game-symbol">R4</div>

          </div>

        </a>

        <div class="game-info">

          <span class="game-tag">ACTION</span>

          <h3>REFLEX FOUR</h3>

          <p>

            4つのレーンを移動して障害物を回避。

            あなたの反射神経に挑戦しよう。

          </p>

          <a class="play-button"

             href="https://kimikowaiyo.github.io/index/reflex-four.html">

            PLAY GAME →

          </a>

        </div>

      </article>

    </div>

    <div class="empty" id="empty">

      該当するゲームが見つかりませんでした。

    </div>

  </section>

  <section class="notice">

    <h3>MORE GAMES COMING SOON</h3>

    <p>

      DOTLABでは、これからさまざまなゲームを追加していきます。

      新しいゲームをお楽しみに！

    </p>

  </section>

</main>

<footer>

  © 2026 DOTLAB. All rights reserved.

</footer>

<script>

const search = document.getElementById("search");

const cards = [...document.querySelectorAll(".game-card")];

const empty = document.getElementById("empty");

search.addEventListener("input", () => {

  const word = search.value.trim().toLowerCase();

  let visible = 0;

  cards.forEach(card => {

    const name = card.dataset.name.toLowerCase();

    const show = name.includes(word);

    card.style.display = show ? "" : "none";

    if (show) visible++;

  });

  empty.style.display = visible === 0 ? "block" : "none";

});

</script>

</body>

</html>
