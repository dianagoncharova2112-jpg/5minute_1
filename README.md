# 5minute_1
Раціональні вирази
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Домашнє завдання — Раціональні вирази</title>
<link href="https://fonts.googleapis.com/css2?family=Unbounded:wght@400;600;800&family=Geologica:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0d1117;
    --surface: #161b22;
    --card: #1c2333;
    --border: #30363d;
    --accent: #58a6ff;
    --accent2: #3fb950;
    --accent3: #f78166;
    --gold: #e3b341;
    --text: #e6edf3;
    --muted: #8b949e;
    --correct: #1a4731;
    --correct-border: #3fb950;
    --wrong: #4b1113;
    --wrong-border: #f78166;
    --radius: 14px;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Geologica', sans-serif;
    font-weight: 300;
    min-height: 100vh;
    overflow-x: hidden;
  }

  /* Background grid */
  body::before {
    content: '';
    position: fixed;
    inset: 0;
    background-image:
      linear-gradient(rgba(88,166,255,0.04) 1px, transparent 1px),
      linear-gradient(90deg, rgba(88,166,255,0.04) 1px, transparent 1px);
    background-size: 40px 40px;
    pointer-events: none;
    z-index: 0;
  }

  .glow-orb {
    position: fixed;
    border-radius: 50%;
    filter: blur(100px);
    opacity: 0.15;
    pointer-events: none;
    z-index: 0;
  }
  .glow-orb-1 { width: 500px; height: 500px; background: var(--accent); top: -100px; right: -100px; }
  .glow-orb-2 { width: 400px; height: 400px; background: var(--accent2); bottom: 200px; left: -100px; }

  .container {
    position: relative;
    z-index: 1;
    max-width: 820px;
    margin: 0 auto;
    padding: 40px 20px 80px;
  }

  /* Header */
  header {
    text-align: center;
    margin-bottom: 56px;
    animation: fadeDown 0.7s ease both;
  }

  .badge {
    display: inline-block;
    background: rgba(88,166,255,0.12);
    border: 1px solid rgba(88,166,255,0.3);
    color: var(--accent);
    font-family: 'Unbounded', sans-serif;
    font-size: 10px;
    font-weight: 600;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    padding: 6px 16px;
    border-radius: 100px;
    margin-bottom: 20px;
  }

  h1 {
    font-family: 'Unbounded', sans-serif;
    font-size: clamp(26px, 5vw, 42px);
    font-weight: 800;
    line-height: 1.15;
    background: linear-gradient(135deg, #e6edf3 0%, var(--accent) 60%, #a5d6ff 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    margin-bottom: 12px;
  }

  .subtitle {
    color: var(--muted);
    font-size: 15px;
    font-weight: 400;
    letter-spacing: 0.01em;
  }

  .meta-row {
    display: flex;
    justify-content: center;
    gap: 24px;
    margin-top: 20px;
    flex-wrap: wrap;
  }

  .meta-pill {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 100px;
    padding: 6px 16px;
    font-size: 13px;
    color: var(--muted);
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .meta-pill span { color: var(--gold); font-weight: 500; }

  /* Cards */
  .task-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 32px;
    margin-bottom: 24px;
    position: relative;
    overflow: hidden;
    transition: border-color 0.3s, box-shadow 0.3s;
    animation: fadeUp 0.6s ease both;
  }

  .task-card:nth-child(1) { animation-delay: 0.1s; }
  .task-card:nth-child(2) { animation-delay: 0.2s; }
  .task-card:nth-child(3) { animation-delay: 0.3s; }
  .task-card:nth-child(4) { animation-delay: 0.4s; }
  .task-card:nth-child(5) { animation-delay: 0.5s; }

  .task-card:hover {
    border-color: rgba(88,166,255,0.3);
    box-shadow: 0 0 30px rgba(88,166,255,0.05);
  }

  .task-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 2px;
    background: linear-gradient(90deg, var(--accent), var(--accent2));
    opacity: 0;
    transition: opacity 0.3s;
  }
  .task-card:hover::before { opacity: 1; }

  .task-number {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 16px;
  }

  .num-badge {
    width: 36px; height: 36px;
    background: linear-gradient(135deg, var(--accent), #1f6feb);
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Unbounded', sans-serif;
    font-weight: 800;
    font-size: 14px;
    color: #fff;
    flex-shrink: 0;
  }

  .task-topic {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.15em;
    color: var(--muted);
    font-weight: 500;
  }

  .task-question {
    font-size: 17px;
    font-weight: 400;
    line-height: 1.6;
    color: var(--text);
    margin-bottom: 24px;
    padding: 16px 20px;
    background: rgba(255,255,255,0.03);
    border: 1px solid var(--border);
    border-radius: 10px;
  }

  .task-question .math {
    display: inline-block;
    font-family: 'Georgia', serif;
    font-size: 1.05em;
    color: var(--gold);
  }

  .fraction {
    display: inline-flex;
    flex-direction: column;
    align-items: center;
    vertical-align: middle;
    margin: 0 4px;
    font-family: 'Georgia', serif;
  }
  .fraction-num, .fraction-den { display: block; text-align: center; padding: 0 3px; }
  .fraction-line { display: block; width: 100%; border-top: 1.5px solid currentColor; margin: 1px 0; }

  /* Options */
  .options-grid {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 20px;
  }

  .option-label {
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 12px 16px;
    background: var(--surface);
    border: 1.5px solid var(--border);
    border-radius: 10px;
    cursor: pointer;
    transition: all 0.2s;
    user-select: none;
  }

  .option-label:hover {
    border-color: rgba(88,166,255,0.4);
    background: rgba(88,166,255,0.05);
  }

  .option-label input[type="radio"] { display: none; }

  .option-letter {
    width: 28px; height: 28px;
    border-radius: 8px;
    background: var(--card);
    border: 1.5px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Unbounded', sans-serif;
    font-size: 11px;
    font-weight: 600;
    color: var(--muted);
    flex-shrink: 0;
    transition: all 0.2s;
  }

  .option-label.selected {
    border-color: var(--accent);
    background: rgba(88,166,255,0.08);
  }
  .option-label.selected .option-letter {
    background: var(--accent);
    border-color: var(--accent);
    color: #fff;
  }

  .option-text {
    font-size: 15px;
    color: var(--text);
  }

  /* States after checking */
  .option-label.correct {
    background: var(--correct) !important;
    border-color: var(--correct-border) !important;
  }
  .option-label.correct .option-letter {
    background: var(--correct-border) !important;
    border-color: var(--correct-border) !important;
    color: #fff !important;
  }
  .option-label.wrong {
    background: var(--wrong) !important;
    border-color: var(--wrong-border) !important;
  }
  .option-label.wrong .option-letter {
    background: var(--wrong-border) !important;
    border-color: var(--wrong-border) !important;
    color: #fff !important;
  }

  /* Check button */
  .btn-check {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 12px 24px;
    background: transparent;
    border: 1.5px solid rgba(88,166,255,0.5);
    border-radius: 10px;
    color: var(--accent);
    font-family: 'Geologica', sans-serif;
    font-size: 14px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.2s;
  }
  .btn-check:hover {
    background: rgba(88,166,255,0.1);
    border-color: var(--accent);
    transform: translateY(-1px);
    box-shadow: 0 4px 16px rgba(88,166,255,0.15);
  }
  .btn-check:active { transform: translateY(0); }
  .btn-check svg { transition: transform 0.3s; }
  .btn-check:hover svg { transform: rotate(20deg); }

  /* Feedback */
  .feedback {
    margin-top: 14px;
    padding: 12px 16px;
    border-radius: 10px;
    font-size: 14px;
    font-weight: 400;
    display: none;
    align-items: center;
    gap: 10px;
    line-height: 1.5;
  }
  .feedback.show { display: flex; animation: fadeIn 0.3s ease; }
  .feedback.success {
    background: rgba(63,185,80,0.1);
    border: 1px solid rgba(63,185,80,0.3);
    color: #3fb950;
  }
  .feedback.error {
    background: rgba(247,129,102,0.1);
    border: 1px solid rgba(247,129,102,0.3);
    color: #f78166;
  }
  .feedback-icon { font-size: 18px; flex-shrink: 0; }
  .correct-answer { color: var(--text); }
  .correct-answer strong { color: var(--gold); }

  /* Summary */
  .summary-card {
    background: linear-gradient(135deg, rgba(88,166,255,0.08), rgba(63,185,80,0.08));
    border: 1px solid rgba(88,166,255,0.2);
    border-radius: var(--radius);
    padding: 32px;
    text-align: center;
    margin-top: 12px;
    display: none;
    animation: fadeUp 0.5s ease;
  }
  .summary-card.show { display: block; }
  .summary-score {
    font-family: 'Unbounded', sans-serif;
    font-size: 56px;
    font-weight: 800;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    line-height: 1;
    margin-bottom: 8px;
  }
  .summary-label { color: var(--muted); font-size: 15px; margin-bottom: 16px; }
  .summary-msg { font-size: 17px; color: var(--text); }

  /* Check all button */
  .btn-check-all {
    display: block;
    width: 100%;
    padding: 16px;
    background: linear-gradient(135deg, var(--accent), #1f6feb);
    border: none;
    border-radius: var(--radius);
    color: #fff;
    font-family: 'Unbounded', sans-serif;
    font-size: 14px;
    font-weight: 600;
    letter-spacing: 0.05em;
    cursor: pointer;
    margin-top: 8px;
    transition: all 0.3s;
    position: relative;
    overflow: hidden;
  }
  .btn-check-all::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(135deg, rgba(255,255,255,0.1), transparent);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .btn-check-all:hover { transform: translateY(-2px); box-shadow: 0 8px 24px rgba(88,166,255,0.3); }
  .btn-check-all:hover::before { opacity: 1; }

  /* Footer */
  footer {
    text-align: center;
    margin-top: 60px;
    color: var(--muted);
    font-size: 13px;
    opacity: 0.6;
  }

  @keyframes fadeDown { from { opacity:0; transform:translateY(-20px); } to { opacity:1; transform:none; } }
  @keyframes fadeUp   { from { opacity:0; transform:translateY(20px);  } to { opacity:1; transform:none; } }
  @keyframes fadeIn   { from { opacity:0; } to { opacity:1; } }

  /* Scrollbar */
  ::-webkit-scrollbar { width: 6px; }
  ::-webkit-scrollbar-track { background: var(--bg); }
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }
</style>
</head>
<body>

<div class="glow-orb glow-orb-1"></div>
<div class="glow-orb glow-orb-2"></div>

<div class="container">

  <header>
    <div class="badge">НМТ-2025 · Алгебра</div>
    <h1>Раціональні вирази</h1>
    <p class="subtitle">Цілі та дробові вирази </p>
    <div class="meta-row">
      <div class="meta-pill">📋 <span>5 завдань</span></div>
      <div class="meta-pill">⏱ <span>5 хв</span></div>
      <div class="meta-pill">🎯 <span>5 варіантів</span></div>
    </div>
  </header>

  <!-- ======= TASK 1 ======= -->
  <div class="task-card" id="task1">
    <div class="task-number">
      <div class="num-badge">1</div>
    </div>
    <div class="task-question">
      Спростіть вираз: <span class="math">3a² − 5ab + 2b² + 4ab − a² − b²</span>
    </div>
    <div class="options-grid">
      <label class="option-label"><input type="radio" name="q1" value="A"><div class="option-letter">А</div><div class="option-text">2a² − ab + b²</div></label>
      <label class="option-label"><input type="radio" name="q1" value="B"><div class="option-letter">Б</div><div class="option-text">2a² + ab + b²</div></label>
      <label class="option-label"><input type="radio" name="q1" value="C"><div class="option-letter">В</div><div class="option-text">2a² − ab − b²</div></label>
      <label class="option-label"><input type="radio" name="q1" value="D"><div class="option-letter">Г</div><div class="option-text">4a² − ab + b²</div></label>
      <label class="option-label"><input type="radio" name="q1" value="E"><div class="option-letter">Д</div><div class="option-text">2a² + 9ab + b²</div></label>
    </div>
    <button type="button" class="btn-check" onclick="check(1)">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
      Перевірити відповідь
    </button>
    <div class="feedback" id="fb1"></div>
  </div>

  <!-- ======= TASK 2 ======= -->
  <div class="task-card" id="task2">
    <div class="task-number">
      <div class="num-badge">2</div>
    </div>
    <div class="task-question">
      Спростіть вираз: <span class="math">(x + 4)(x − 4) − x(x − 3)</span>
    </div>
    <div class="options-grid">
      <label class="option-label"><input type="radio" name="q2" value="A"><div class="option-letter">А</div><div class="option-text">3x − 16</div></label>
      <label class="option-label"><input type="radio" name="q2" value="B"><div class="option-letter">Б</div><div class="option-text">3x + 16</div></label>
      <label class="option-label"><input type="radio" name="q2" value="C"><div class="option-letter">В</div><div class="option-text">−3x − 16</div></label>
      <label class="option-label"><input type="radio" name="q2" value="D"><div class="option-letter">Г</div><div class="option-text">3x − 8</div></label>
      <label class="option-label"><input type="radio" name="q2" value="E"><div class="option-letter">Д</div><div class="option-text">−x − 16</div></label>
    </div>
    <button type="button" class="btn-check" onclick="check(2)">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
      Перевірити відповідь
    </button>
    <div class="feedback" id="fb2"></div>
  </div>

  <!-- ======= TASK 3 ======= -->
  <div class="task-card" id="task3">
    <div class="task-number">
      <div class="num-badge">3</div>
    </div>
    <div class="task-question">
      Розкрийте дужки та спростіть: <span class="math">(2a + 3b)² − 4a(a + 3b)</span>
    </div>
    <div class="options-grid">
      <label class="option-label"><input type="radio" name="q3" value="A"><div class="option-letter">А</div><div class="option-text">9b²</div></label>
      <label class="option-label"><input type="radio" name="q3" value="B"><div class="option-letter">Б</div><div class="option-text">4a² + 9b²</div></label>
      <label class="option-label"><input type="radio" name="q3" value="C"><div class="option-letter">В</div><div class="option-text">12ab + 9b²</div></label>
      <label class="option-label"><input type="radio" name="q3" value="D"><div class="option-letter">Г</div><div class="option-text">9b² − 4a²</div></label>
      <label class="option-label"><input type="radio" name="q3" value="E"><div class="option-letter">Д</div><div class="option-text">4a² + 12ab</div></label>
    </div>
    <button type="button" class="btn-check" onclick="check(3)">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
      Перевірити відповідь
    </button>
    <div class="feedback" id="fb3"></div>
  </div>

  <!-- ======= TASK 4 ======= -->
  <div class="task-card" id="task4">
    <div class="task-number">
      <div class="num-badge">4</div>
    </div>
    <div class="task-question">
      Скоротіть дріб:
      <span class="math">
        <span class="fraction">
          <span class="fraction-num">x² − 9</span>
          <span class="fraction-line"></span>
          <span class="fraction-den">x² − 6x + 9</span>
        </span>
      </span>
    </div>
    <div class="options-grid">
      <label class="option-label"><input type="radio" name="q4" value="A"><div class="option-letter">А</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">x + 3</span><span class="fraction-line"></span><span class="fraction-den">x − 3</span></span></span></div></label>
      <label class="option-label"><input type="radio" name="q4" value="B"><div class="option-letter">Б</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">x − 3</span><span class="fraction-line"></span><span class="fraction-den">x + 3</span></span></span></div></label>
      <label class="option-label"><input type="radio" name="q4" value="C"><div class="option-letter">В</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">x + 3</span><span class="fraction-line"></span><span class="fraction-den">(x − 3)²</span></span></span></div></label>
      <label class="option-label"><input type="radio" name="q4" value="D"><div class="option-letter">Г</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">(x + 3)²</span><span class="fraction-line"></span><span class="fraction-den">x − 3</span></span></span></div></label>
      <label class="option-label"><input type="radio" name="q4" value="E"><div class="option-letter">Д</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">1</span><span class="fraction-line"></span><span class="fraction-den">x − 3</span></span></span></div></label>
    </div>
    <button type="button" class="btn-check" onclick="check(4)">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
      Перевірити відповідь
    </button>
    <div class="feedback" id="fb4"></div>
  </div>

  <!-- ======= TASK 5 ======= -->
  <div class="task-card" id="task5">
    <div class="task-number">
      <div class="num-badge">5</div>
    </div>
    <div class="task-question">
      Виконайте дію та спростіть:
      <span class="math">
        <span class="fraction">
          <span class="fraction-num">2x</span>
          <span class="fraction-line"></span>
          <span class="fraction-den">x − 1</span>
        </span>
        −
        <span class="fraction">
          <span class="fraction-num">x + 1</span>
          <span class="fraction-line"></span>
          <span class="fraction-den">x − 1</span>
        </span>
      </span>
    </div>
    <div class="options-grid">
      <label class="option-label"><input type="radio" name="q5" value="A"><div class="option-letter">А</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">x − 1</span><span class="fraction-line"></span><span class="fraction-den">x − 1</span></span> = 1</span></div></label>
      <label class="option-label"><input type="radio" name="q5" value="B"><div class="option-letter">Б</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">x + 1</span><span class="fraction-line"></span><span class="fraction-den">x − 1</span></span></span></div></label>
      <label class="option-label"><input type="radio" name="q5" value="C"><div class="option-letter">В</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">3x + 1</span><span class="fraction-line"></span><span class="fraction-den">x − 1</span></span></span></div></label>
      <label class="option-label"><input type="radio" name="q5" value="D"><div class="option-letter">Г</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">x − 1</span><span class="fraction-line"></span><span class="fraction-den">x + 1</span></span></span></div></label>
      <label class="option-label"><input type="radio" name="q5" value="E"><div class="option-letter">Д</div><div class="option-text"><span class="math"><span class="fraction"><span class="fraction-num">x</span><span class="fraction-line"></span><span class="fraction-den">x − 1</span></span></span></div></label>
    </div>
    <button type="button" class="btn-check" onclick="check(5)">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
      Перевірити відповідь
    </button>
    <div class="feedback" id="fb5"></div>
  </div>

  <!-- Check All -->
  <button type="button" class="btn-check-all" onclick="checkAll()">⚡ Перевірити всі відповіді</button>

  <!-- Summary -->
  <div class="summary-card" id="summary">
    <div class="summary-score" id="score-display">—</div>
    <div class="summary-label">правильних відповідей з 5</div>
    <div class="summary-msg" id="score-msg"></div>
  </div>

  <footer></footer>
</div>

<script>
const answers = {
  1: { key: 'A', text: 'А) 2a² − ab + b²', explain: 'Зводимо подібні: (3a²−a²) + (−5ab+4ab) + (2b²−b²) = 2a² − ab + b²' },
  2: { key: 'A', text: 'А) 3x − 16', explain: 'x²−16 − x²+3x = 3x − 16' },
  3: { key: 'A', text: 'А) 9b²', explain: '4a²+12ab+9b² − 4a²−12ab = 9b²' },
  4: { key: 'A', text: 'А) (x+3)/(x−3)', explain: '(x−3)(x+3) / (x−3)² = (x+3)/(x−3)' },
  5: { key: 'A', text: 'А) 1', explain: '(2x − x − 1)/(x−1) = (x−1)/(x−1) = 1' },
};

const checked = {};

// Add click handlers to all option labels for .selected highlight
document.querySelectorAll('.option-label').forEach(function(label) {
  label.addEventListener('click', function() {
    var input = this.querySelector('input');
    if (!input || input.disabled) return;
    var name = input.name;
    // Remove selected from siblings
    document.querySelectorAll('input[name="' + name + '"]').forEach(function(inp) {
      inp.closest('.option-label').classList.remove('selected');
    });
    this.classList.add('selected');
  });
});

function check(num) {
  var selected = document.querySelector('input[name="q' + num + '"]:checked');
  var fb = document.getElementById('fb' + num);
  var ans = answers[num];
  var labels = document.querySelectorAll('#task' + num + ' .option-label');

  if (!selected) {
    fb.className = 'feedback show error';
    fb.innerHTML = '<span class="feedback-icon">⚠️</span><span>Оберіть один із варіантів відповіді.</span>';
    return;
  }

  checked[num] = (selected.value === ans.key);

  labels.forEach(function(label) {
    label.classList.remove('correct', 'wrong', 'selected');
    var input = label.querySelector('input');
    if (input.value === ans.key) {
      label.classList.add('correct');
    } else if (input.value === selected.value && selected.value !== ans.key) {
      label.classList.add('wrong');
    }
  });

  if (selected.value === ans.key) {
    fb.className = 'feedback show success';
    fb.innerHTML = '<span class="feedback-icon">✅</span><span>Правильно! <em>' + ans.explain + '</em></span>';
  } else {
    fb.className = 'feedback show error';
    fb.innerHTML = '<span class="feedback-icon">❌</span><span>Неправильно. <span class="correct-answer">Правильна відповідь: <strong>' + ans.text + '</strong>.</span> <em>' + ans.explain + '</em></span>';
  }

  document.querySelectorAll('input[name="q' + num + '"]').forEach(function(i) { i.disabled = true; });
}

function checkAll() {
  for (var i = 1; i <= 5; i++) {
    if (!checked.hasOwnProperty(i)) {
      check(i);
    }
  }
  var total = Object.values(checked).filter(Boolean).length;
  var summary = document.getElementById('summary');
  document.getElementById('score-display').textContent = total + '/5';
  var msgs = [
    'Не здавайся, повтори теорію та спробуй ще раз! 💪',
    'Є над чим попрацювати — ти на правильному шляху! 📚',
    'Непогано! Ще трохи практики — і буде відмінно! 🎯',
    'Добре! Майже все правильно, продовжуй у тому ж дусі! 🌟',
    'Чудовий результат! Ти чудово розумієш тему! 🔥',
    'Ідеально! Всі відповіді правильні — так тримати! 🏆'
  ];
  document.getElementById('score-msg').textContent = msgs[total];
  summary.classList.add('show');
  summary.scrollIntoView({ behavior: 'smooth', block: 'center' });
}
</script>
</body>
</html>
