<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>お寿司を探せ</title>
  <style>
    /* 温かみのあるクリーム＆サンド基調のカラー変数 */
    :root {
      --bg: #f6f1e7;
      --surface: #ffffff;
      --ink: #382f28;
      --muted: #6e5f53;
      --border: rgba(56, 47, 40, 0.1);
      --accent: #1b8a7a;
    }

    /* スマホでの長押し選択・コールアウト・タップハイライトを抑止 */
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
      -webkit-user-select: none;
      -webkit-touch-callout: none;
    }

    /* 横スクロール防止とダブルタップ拡大防止 */
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      min-height: 100dvh;
      overflow-x: hidden;
      background: var(--bg);
      color: var(--ink);
      font-family: "Hiragino Maru Gothic ProN", "Yu Gothic", "Meiryo", system-ui, -apple-system, sans-serif;
      touch-action: manipulation;
    }

    body {
      padding: 12px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: flex-start;
    }

    .app {
      width: 100%;
      max-width: 430px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      touch-action: manipulation;
    }

    /* ヘッダー（タイトルと右上の難易度変更ボタン・歯車ボタン） */
    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 2px 2px;
      min-height: 40px;
    }

    .title-wrap {
      display: flex;
      align-items: center;
      justify-content: flex-start;
      gap: 6px;
      min-width: 0;
    }

    h1 {
      margin: 0;
      font-size: 19px;
      font-weight: 900;
      letter-spacing: 0.03em;
      white-space: nowrap;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }

    .diff-btn {
      height: 36px;
      border: none;
      border-radius: 999px;
      background: var(--surface);
      color: var(--ink);
      padding: 0 11px;
      font-family: inherit;
      font-size: 12px;
      font-weight: 900;
      display: inline-flex;
      align-items: center;
      gap: 5px;
      box-shadow: 0 2px 8px rgba(56, 47, 40, 0.08), inset 0 0 0 1px var(--border);
      cursor: pointer;
      white-space: nowrap;
      touch-action: manipulation;
    }

    .diff-btn:active {
      transform: scale(0.96);
    }

    .diff-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #1b8a7a;
      flex-shrink: 0;
    }

    .diff-dot.normal {
      background: #d97706;
    }

    .diff-dot.hard {
      background: #dc2626;
    }

    .icon-btn {
      width: 36px;
      height: 36px;
      border: none;
      border-radius: 50%;
      background: var(--surface);
      color: var(--ink);
      font-weight: 800;
      font-size: 17px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 8px rgba(56, 47, 40, 0.08), inset 0 0 0 1px var(--border);
      cursor: pointer;
      flex-shrink: 0;
      touch-action: manipulation;
    }

    .icon-btn:active {
      transform: scale(0.94);
    }

    /* 残り皿数とヒントボタン */
    .status-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .pill {
      background: var(--surface);
      border-radius: 999px;
      padding: 8px 14px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      box-shadow: 0 3px 10px rgba(56, 47, 40, 0.06), inset 0 0 0 1px var(--border);
      font-weight: 800;
      font-size: 14px;
      touch-action: manipulation;
    }

    .hint-btn {
      border: none;
      cursor: pointer;
      background: linear-gradient(135deg, #fffbeb 0%, #fef3c7 100%);
      color: #78350f;
      box-shadow: 0 3px 10px rgba(217, 119, 6, 0.14), inset 0 0 0 1.5px rgba(245, 158, 11, 0.5);
    }

    .hint-btn:active {
      transform: scale(0.96);
    }

    .card {
      background: var(--surface);
      border-radius: 16px;
      box-shadow: 0 3px 10px rgba(56, 47, 40, 0.06), inset 0 0 0 1px var(--border);
      touch-action: manipulation;
    }

    /* 3つの基本ルール */
    .rules {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      padding: 8px 6px;
      text-align: center;
      font-size: 11px;
      font-weight: 700;
    }

    .rules > div {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 5px;
      padding: 0 4px;
      white-space: nowrap;
    }

    .rules > div + div {
      border-left: 1px solid #ebe4d8;
    }

    /* パズル盤面コンテナ（正方形アスペクト比を維持） */
    .board-frame {
      position: relative;
      background: var(--surface);
      border-radius: 22px;
      padding: 10px;
      box-shadow: 0 8px 22px rgba(56, 47, 40, 0.08), inset 0 0 0 1px var(--border);
      touch-action: none;
    }

    .canvas-stage {
      position: relative;
      width: 100%;
      aspect-ratio: 1 / 1;
      border-radius: 14px;
      overflow: hidden;
      background: #eee7db;
      touch-action: none;
    }

    canvas#puzzle-canvas {
      display: block;
      width: 100%;
      height: 100%;
      cursor: pointer;
      touch-action: none;
    }

    .toast {
      position: absolute;
      top: 14px;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(56, 47, 40, 0.92);
      color: #ffffff;
      font-size: 12px;
      font-weight: 700;
      padding: 7px 14px;
      border-radius: 999px;
      white-space: nowrap;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.2s;
      z-index: 25;
    }

    .toast.show {
      opacity: 1;
    }

    /* ヒント表示バナー */
    .hint-box {
      padding: 11px 12px;
      border-left: 4px solid #f59e0b;
      background: #fffbeb;
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 8px;
    }

    .hint-box.warn {
      border-left-color: #ef4444;
      background: #fef2f2;
    }

    .hint-legend {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-top: 6px;
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
    }

    /* クリア祝福バナー */
    .clear-box {
      padding: 12px;
      background: linear-gradient(135deg, #ecfdf5 0%, #fffbeb 100%);
      border: 2px solid #34d399;
    }

    .clear-actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-top: 10px;
    }

    /* 操作ガイドと確定時自動✕トグル */
    .guide-bar {
      padding: 9px 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
    }

    .toggle-pill {
      display: flex;
      align-items: center;
      gap: 5px;
      background: var(--bg);
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid #e4ddd0;
      cursor: pointer;
      white-space: nowrap;
      color: var(--ink);
      touch-action: manipulation;
    }

    /* 下部操作ボタン（1手戻す・全消去） */
    .controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .btn {
      border: none;
      border-radius: 14px;
      background: var(--surface);
      color: var(--ink);
      padding: 10px 8px;
      font-family: inherit;
      font-size: 12px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      box-shadow: 0 3px 8px rgba(56, 47, 40, 0.07), inset 0 0 0 1px var(--border);
      cursor: pointer;
      touch-action: manipulation;
    }

    .btn:active:not(:disabled) {
      transform: translateY(1px);
    }

    .btn:disabled {
      opacity: 0.45;
      cursor: not-allowed;
    }

    .btn-primary {
      background: var(--accent);
      color: #ffffff;
    }

    .timer {
      text-align: center;
      font-size: 12px;
      font-weight: 700;
      color: #8c7c6e;
      padding-bottom: 4px;
    }

    .hidden {
      display: none !important;
    }

    /* モーダル（難易度選択・盤面メニュー・遊び方） */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(24, 20, 17, 0.48);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 18px;
      z-index: 60;
      touch-action: manipulation;
    }

    .modal-card {
      background: #ffffff;
      border-radius: 22px;
      width: 100%;
      max-width: 360px;
      max-height: 88dvh;
      overflow-y: auto;
      padding: 20px;
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.22);
      -webkit-overflow-scrolling: touch;
    }

    .menu-title {
      text-align: center;
      font-weight: 900;
      font-size: 16px;
      color: var(--ink);
      margin-bottom: 14px;
    }

    .menu-list {
      display: flex;
      flex-direction: column;
      gap: 9px;
    }

    .menu-btn {
      width: 100%;
      padding: 12px 14px;
      border-radius: 13px;
      border: 1px solid #e6dfd2;
      background: #faf7f2;
      color: var(--ink);
      font-family: inherit;
      font-size: 14px;
      font-weight: 800;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      cursor: pointer;
      touch-action: manipulation;
    }

    .menu-btn:active {
      transform: scale(0.98);
    }

    .menu-btn-dark {
      background: #382f28;
      color: #ffffff;
      border-color: #382f28;
    }

    .diff-option {
      width: 100%;
      padding: 12px 14px;
      border-radius: 14px;
      border: 1.5px solid #e6dfd2;
      background: #faf7f2;
      color: var(--ink);
      font-family: inherit;
      text-align: left;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      cursor: pointer;
      touch-action: manipulation;
    }

    .diff-option:active {
      transform: scale(0.98);
    }

    .diff-option.active {
      background: #f0fdf9;
      border-color: var(--accent);
      box-shadow: 0 3px 10px rgba(27, 138, 122, 0.12);
    }

    .diff-option-title {
      font-size: 14px;
      font-weight: 900;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .diff-option-desc {
      font-size: 11px;
      font-weight: 700;
      color: var(--muted);
      margin-top: 2px;
      line-height: 1.4;
    }

    .diff-check {
      font-size: 13px;
      font-weight: 900;
      color: var(--accent);
      flex-shrink: 0;
    }

    .legend-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      background: var(--bg);
      padding: 10px;
      border-radius: 14px;
      margin: 12px 0;
    }

    .legend-item {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #ffffff;
      padding: 5px 8px;
      border-radius: 10px;
      border: 1px solid #eae3d7;
    }
  </style>
</head>
<body>
  <div class="app">
    <!-- ヘッダー -->
    <header>
      <div class="title-wrap">
        <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 36 36" width="24" height="24" aria-hidden="true">
          <circle cx="18" cy="18" r="16.5" fill="#ffffff" stroke="#e2e8f0" stroke-width="1.2"/>
          <ellipse cx="18" cy="24.5" rx="11.5" ry="4" fill="#f1f5f9" stroke="#94a3b8" stroke-width="1.2"/>
          <rect x="10" y="19" width="16" height="5.5" rx="2.7" fill="#fffdf9" stroke="#94a3b8" stroke-width="1"/>
          <path d="M9 19C9 13.5 27 13.5 27 19C27 21 9 21 9 19Z" fill="#ef4444" stroke="#991b1b" stroke-width="1"/>
        </svg>
        <h1>お寿司を探せ</h1>
      </div>
      <div class="header-actions">
        <button id="btn-diff" class="diff-btn" type="button" title="難易度を変更" aria-label="難易度を変更">
          <span id="diff-dot" class="diff-dot"></span>
          <span id="diff-label">かんたん</span>
          <span style="font-size:10px;opacity:0.7">▾</span>
        </button>
        <button id="btn-menu" class="icon-btn" type="button" title="盤面メニュー" aria-label="盤面メニュー">⚙️</button>
      </div>
    </header>

    <!-- 残り皿数とヒントボタン -->
    <div class="status-row">
      <div class="pill">
        <span style="color:var(--muted)">残り</span>
        <span id="remaining-count" style="font-size:17px;font-weight:900">8皿</span>
      </div>
      <button id="btn-hint" class="pill hint-btn" type="button">
        <span>💡 ヒント</span>
      </button>
    </div>

    <!-- 3つの基本ルール -->
    <div class="card rules">
      <div><span style="width:13px;height:13px;border-radius:3px;background:#fdd835;border:1px solid #eab308;display:inline-block"></span>1色に1つ</div>
      <div><span style="color:#8c7c6e;font-weight:900">行列</span>行・列に1つずつ</div>
      <div><span style="color:#ef4444;font-weight:900">✕</span>斜めも隣接不可</div>
    </div>

    <!-- パズル盤面 -->
    <div class="board-frame" id="board-frame">
      <div class="canvas-stage" id="canvas-stage">
        <canvas id="puzzle-canvas"></canvas>
      </div>
      <div id="toast" class="toast"></div>
    </div>

    <!-- クリア祝福バナー -->
    <div id="clear-banner" class="card clear-box hidden">
      <div id="clear-title" style="font-weight:900;font-size:15px;color:#065f46">へいお待ち！全8品そろいました！</div>
      <div id="clear-time" style="font-size:12px;font-weight:700;color:#047857;margin-top:2px">クリアタイム: 00:00</div>
      <div class="clear-actions">
        <button id="btn-retry" class="btn" type="button" style="padding:8px">現在の盤面をやり直す</button>
        <button id="btn-next" class="btn btn-primary" type="button" style="padding:8px">新しい盤面を生成</button>
      </div>
    </div>

    <!-- ヒント表示バナー -->
    <div id="hint-banner" class="card hint-box hidden">
      <div style="flex:1">
        <div id="hint-text" style="font-size:13px;font-weight:700;line-height:1.5"></div>
        <div class="hint-legend">
          <span>🟨 注目マス・エリア・列行</span>
          <span id="hint-elim-legend">🟥 除外できるマス（✕）</span>
        </div>
      </div>
      <button id="btn-close-hint" type="button" style="border:none;background:none;font-weight:900;color:#8c7c6e;cursor:pointer;padding:2px 4px;touch-action:manipulation">✕</button>
    </div>

    <!-- 操作説明と確定時自動✕トグル -->
    <div class="card guide-bar">
      <span>お寿司がいるマスを<b style="color:var(--accent)">ダブルタップ</b>、それ以外はタップかなぞって除外</span>
      <label class="toggle-pill">
        <input id="auto-x" type="checkbox" style="accent-color:var(--accent);margin:0" />
        <span>確定時自動✕</span>
      </label>
    </div>

    <!-- 1手戻す・全消去 -->
    <div class="controls">
      <button id="btn-undo" class="btn" type="button"><span>↩</span><span>1手戻す</span></button>
      <button id="btn-clear" class="btn" type="button"><span>🗑</span><span>全消去</span></button>
    </div>

    <!-- 経過時間 -->
    <div class="timer">経過時間: <span id="timer-display">00:00</span></div>
  </div>

  <!-- 難易度選択モーダル -->
  <div id="diff-modal" class="modal-backdrop hidden">
    <div class="modal-card">
      <div class="menu-title">難易度を選択</div>
      <div class="menu-list">
        <button id="diff-opt-easy" class="diff-option active" type="button" data-diff="easy">
          <div>
            <div class="diff-option-title"><span class="diff-dot"></span>かんたん（8×8）</div>
            <div class="diff-option-desc">8色・全64マス。1マスの色が1つあり、はじめてでも解きやすい盤面です。</div>
          </div>
          <span class="diff-check" id="diff-check-easy">選択中</span>
        </button>
        <button id="diff-opt-normal" class="diff-option" type="button" data-diff="normal">
          <div>
            <div class="diff-option-title"><span class="diff-dot normal"></span>ふつう（9×9）</div>
            <div class="diff-option-desc">9色（お茶追加）・全81マス。1マスの色1つ＋2〜3マスの色1〜2つの構成です。</div>
          </div>
          <span class="diff-check hidden" id="diff-check-normal">選択中</span>
        </button>
        <button id="diff-opt-hard" class="diff-option" type="button" data-diff="hard">
          <div>
            <div class="diff-option-title"><span class="diff-dot hard"></span>むずかしい（9×9）</div>
            <div class="diff-option-desc">9色・全81マス。1マスの色を生成せず、2〜3マスの色から絞り込む上級盤面です。</div>
          </div>
          <span class="diff-check hidden" id="diff-check-hard">選択中</span>
        </button>
        <button id="diff-close" class="menu-btn" type="button" style="margin-top:4px">閉じる</button>
      </div>
    </div>
  </div>

  <!-- 盤面メニューモーダル -->
  <div id="menu-modal" class="modal-backdrop hidden">
    <div class="modal-card">
      <div class="menu-title" id="menu-modal-title">盤面メニュー（かんたん 8×8）</div>
      <div class="menu-list">
        <button id="menu-new" class="menu-btn menu-btn-dark" type="button">🎲 新しい盤面を生成</button>
        <button id="menu-reset" class="menu-btn" type="button">↺ 現在の盤面をやり直す</button>
        <button id="menu-help" class="menu-btn" type="button">📖 遊び方を見る</button>
        <button id="menu-close" class="menu-btn" type="button">閉じる</button>
      </div>
    </div>
  </div>

  <!-- 遊び方＆ネタ一覧モーダル -->
  <div id="help-modal" class="modal-backdrop hidden">
    <div class="modal-card">
      <div id="help-modal-title" style="text-align:center;font-weight:900;font-size:17px">遊び方と8つのネタ・アイテム</div>
      <div id="legend-grid" class="legend-grid"></div>
      <div style="font-size:12px;font-weight:700;color:#5c4f44;line-height:1.6;display:flex;flex-direction:column;gap:6px">
        <div id="help-rule-1">① <b>各行（横）・各列（縦）・8つの色エリア</b>に1つずつ入ります。</div>
        <div>② お寿司同士は<b>上下左右・斜め1マス</b>に隣接しません（矛盾は赤枠で表示）。</div>
        <div>③ お寿司は<b>ダブルタップ</b>で配置／解除、除外は<b>タップかなぞって「✕」</b>を付けられます。</div>
      </div>
      <button id="close-help" class="btn" type="button" style="width:100%;margin-top:14px;background:#382f28;color:#fff;padding:10px">閉じる</button>
    </div>
  </div>

  <script>
    // 難易度プリセット定義（かんたん: 8x8 / ふつう: 9x9 / むずかしい: 9x9・1マス色なし）
    const DIFFICULTIES = {
      easy: {
        key: 'easy',
        label: 'かんたん',
        size: 8,
        allowSingleCell: true,
        maxLargeRegionSize: 14,
        maxSolverSteps: 80,
        refineIters: 24,
        searchAttempts: 90,
        timeBudgetMs: 140
      },
      normal: {
        key: 'normal',
        label: 'ふつう',
        size: 9,
        allowSingleCell: true,
        maxLargeRegionSize: 16,
        maxSolverSteps: 95,
        refineIters: 26,
        searchAttempts: 100,
        timeBudgetMs: 160
      },
      hard: {
        key: 'hard',
        label: 'むずかしい',
        size: 9,
        allowSingleCell: false,
        maxLargeRegionSize: 16,
        maxSolverSteps: 110,
        refineIters: 28,
        searchAttempts: 120,
        timeBudgetMs: 180
      }
    };

    // 9色のネタ・アイテム定義
    const REGIONS = [
      { color: '赤',   name: 'マグロ',         bg: '#ef5350' },
      { color: '桃',   name: 'ガリ',           bg: '#f472b6' },
      { color: '黄',   name: '玉子',           bg: '#fdd835' },
      { color: '橙',   name: 'サーモン',       bg: '#ffa726' },
      { color: '水色', name: 'イカ',           bg: '#29b6f6' },
      { color: '青',   name: 'お冷',           bg: '#3b82f6' },
      { color: '緑',   name: 'キュウリ巻き',   bg: '#22c55e' },
      { color: '紫',   name: '醤油の入った皿', bg: '#a855f7' },
      { color: '茶',   name: 'お茶（湯呑み）', bg: '#a16207' }
    ];

    // 9種類のSVGアイコン（すべて xmlns="http://www.w3.org/2000/svg" 付与）
    const ITEM_SVGS = [
      // 0: 赤 / マグロ
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="92%" height="92%">
        <circle cx="24" cy="24" r="21" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.3"/>
        <ellipse cx="24" cy="32.5" rx="14.5" ry="4.8" fill="#f1f5f9" stroke="#64748b" stroke-width="1.35"/>
        <rect x="13" y="25.8" width="22" height="7.4" rx="3.7" fill="#fffdf9" stroke="#64748b" stroke-width="1.2"/>
        <path d="M11.5 25.8C11.5 17.2 36.5 17.2 36.5 25.8C36.5 28.2 11.5 28.2 11.5 25.8Z" fill="#b91c1c" stroke="#7f1d1d" stroke-width="1.2"/>
        <path d="M13 24C16.5 19.2 31.5 19.2 35 24C31.5 25.8 16.5 25.8 13 24Z" fill="#ef4444"/>
        <path d="M16.5 20.6Q24 19 31.5 20.6" stroke="#fecaca" stroke-width="1.3" fill="none" stroke-linecap="round"/>
      </svg>`,
      // 1: 桃 / ガリ
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="92%" height="92%">
        <circle cx="24" cy="24" r="21" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.3"/>
        <ellipse cx="24" cy="32.5" rx="14.5" ry="4.8" fill="#fdf2f8" stroke="#db2777" stroke-width="1.35"/>
        <path d="M13.5 29.8C12.8 24.6 17.5 19 23 19.5C26 19.8 27 22.4 25.8 25C28.8 22.6 34.2 23.8 33.8 28C33.4 31.5 27.5 32.8 21 32.2C16.5 31.8 14.6 31 13.5 29.8Z" fill="#fbcfe8" stroke="#be185d" stroke-width="1.35" stroke-linejoin="round"/>
        <path d="M16.8 26.2C19.2 23.6 22.2 23.6 23.8 25.4" stroke="#db2777" stroke-width="1.2" fill="none" stroke-linecap="round"/>
      </svg>`,
      // 2: 黄 / 玉子
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="92%" height="92%">
        <circle cx="24" cy="24" r="21" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.3"/>
        <ellipse cx="24" cy="32.5" rx="14.5" ry="4.8" fill="#f1f5f9" stroke="#64748b" stroke-width="1.35"/>
        <rect x="13.5" y="26.2" width="21" height="7.2" rx="3.6" fill="#fffdf9" stroke="#64748b" stroke-width="1.2"/>
        <rect x="11.5" y="17.8" width="25" height="8.8" rx="3.2" fill="#facc15" stroke="#a16207" stroke-width="1.25"/>
        <path d="M13.5 20.8H34.5M13.5 23.8H34.5" stroke="#fef08a" stroke-width="1.1" stroke-linecap="round"/>
        <rect x="21.4" y="17.4" width="5.2" height="16.2" rx="1.2" fill="#1e293b"/>
      </svg>`,
      // 3: 橙 / サーモン
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="92%" height="92%">
        <circle cx="24" cy="24" r="21" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.3"/>
        <ellipse cx="24" cy="32.5" rx="14.5" ry="4.8" fill="#f1f5f9" stroke="#64748b" stroke-width="1.35"/>
        <rect x="13" y="25.8" width="22" height="7.4" rx="3.7" fill="#fffdf9" stroke="#64748b" stroke-width="1.2"/>
        <path d="M11.5 25.8C11.5 17.2 36.5 17.2 36.5 25.8C36.5 28.2 11.5 28.2 11.5 25.8Z" fill="#ea580c" stroke="#9a3412" stroke-width="1.2"/>
        <path d="M13 24C16.5 19.2 31.5 19.2 35 24C31.5 25.8 16.5 25.8 13 24Z" fill="#fb923c"/>
        <path d="M16.5 20.2L18.8 25.6M21.8 19.6L23.8 26M26.8 19.6L28.8 25.6M31.6 20.4L33.4 24.8" stroke="#fff7ed" stroke-width="1.3" stroke-linecap="round"/>
      </svg>`,
      // 4: 水色 / イカ
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="92%" height="92%">
        <circle cx="24" cy="24" r="21" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.3"/>
        <ellipse cx="24" cy="32.5" rx="14.5" ry="4.8" fill="#f1f5f9" stroke="#64748b" stroke-width="1.35"/>
        <rect x="13" y="25.8" width="22" height="7.4" rx="3.7" fill="#fffdf9" stroke="#64748b" stroke-width="1.2"/>
        <path d="M11.5 25.4C11.5 17.8 36.5 17.8 36.5 25.4C36.5 27.8 11.5 27.8 11.5 25.4Z" fill="#ffffff" stroke="#0284c7" stroke-width="1.3"/>
        <path d="M15 21.6C19.2 19.8 28.8 19.8 33 21.6" stroke="#0284c7" stroke-width="1.3" fill="none" stroke-linecap="round"/>
        <path d="M16.5 24C20.2 22.5 27.8 22.5 31.5 24" stroke="#7dd3fc" stroke-width="1.2" fill="none" stroke-linecap="round"/>
      </svg>`,
      // 5: 青 / お冷
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="92%" height="92%">
        <circle cx="24" cy="24" r="21" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.3"/>
        <circle cx="24" cy="24" r="16.5" fill="#f8fafc" stroke="#0284c7" stroke-width="1.35"/>
        <path d="M17.2 14.5H30.8L29.1 32.5C28.9 33.6 28.1 34.4 26.9 34.4H21.1C19.9 34.4 19.1 33.6 18.9 32.5L17.2 14.5Z" fill="#ffffff" stroke="#0284c7" stroke-width="1.3" stroke-linejoin="round"/>
        <path d="M18 21.2H30L28.8 32.2C28.6 33 27.9 33.6 27 33.6H21C20.1 33.6 19.4 33 19.2 32.2L18 21.2Z" fill="#38bdf8" fill-opacity="0.4"/>
        <rect x="19.5" y="19.5" width="5.4" height="5.4" rx="1.2" transform="rotate(-10 19.5 19.5)" fill="#ffffff" stroke="#0284c7" stroke-width="1.1"/>
        <rect x="23.6" y="21.6" width="5.2" height="5.2" rx="1.2" transform="rotate(12 23.6 21.6)" fill="#ffffff" stroke="#0284c7" stroke-width="1.1"/>
      </svg>`,
      // 6: 緑 / キュウリ巻き
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="92%" height="92%">
        <circle cx="24" cy="24" r="21" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.3"/>
        <ellipse cx="24" cy="32.5" rx="14.5" ry="4.8" fill="#f1f5f9" stroke="#64748b" stroke-width="1.35"/>
        <ellipse cx="24" cy="24" rx="9.8" ry="8" fill="#1e293b" stroke="#0f172a" stroke-width="1.2"/>
        <ellipse cx="24" cy="24" rx="7.6" ry="6.1" fill="#fffdf9"/>
        <ellipse cx="24" cy="24" rx="4.3" ry="3.4" fill="#16a34a" stroke="#15803d" stroke-width="1.1"/>
        <ellipse cx="24" cy="24" rx="2" ry="1.6" fill="#bbf7d0"/>
      </svg>`,
      // 7: 紫 / 醤油の入った皿
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="92%" height="92%">
        <circle cx="24" cy="24" r="21" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.3"/>
        <circle cx="24" cy="24" r="16.5" fill="#f8fafc" stroke="#78350f" stroke-width="1.35"/>
        <ellipse cx="24" cy="26.2" rx="13.2" ry="6.4" fill="#e2e8f0" stroke="#64748b" stroke-width="1.25"/>
        <ellipse cx="24" cy="24.6" rx="13.2" ry="6.4" fill="#ffffff" stroke="#64748b" stroke-width="1.3"/>
        <ellipse cx="24" cy="24.8" rx="8.8" ry="3.8" fill="#451a03" stroke="#78350f" stroke-width="1.1"/>
        <ellipse cx="21.6" cy="23.7" rx="3.4" ry="1.1" fill="#b45309" opacity="0.72"/>
      </svg>`,
      // 8: 茶 / お茶（湯呑み）
      `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 48 48" width="92%" height="92%">
        <circle cx="24" cy="24" r="21" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.3"/>
        <circle cx="24" cy="24" r="16.5" fill="#fefce8" stroke="#854d0e" stroke-width="1.35"/>
        <path d="M19.5 14.2C18.8 12.6 20.6 11.4 20 9.8" stroke="#94a3b8" stroke-width="1.2" fill="none" stroke-linecap="round"/>
        <path d="M24 13.8C23.3 12.2 25.1 11 24.5 9.4" stroke="#94a3b8" stroke-width="1.2" fill="none" stroke-linecap="round"/>
        <path d="M28.5 14.2C27.8 12.6 29.6 11.4 29 9.8" stroke="#94a3b8" stroke-width="1.2" fill="none" stroke-linecap="round"/>
        <path d="M16 17.8H32L30.8 31.6C30.6 33.4 29.1 34.8 27.2 34.8H20.8C18.9 34.8 17.4 33.4 17.2 31.6L16 17.8Z" fill="#fafaf9" stroke="#78350f" stroke-width="1.35" stroke-linejoin="round"/>
        <ellipse cx="24" cy="17.8" rx="8" ry="2.2" fill="#4d7c0f" stroke="#78350f" stroke-width="1.15"/>
        <path d="M16.5 23.4H31.5M16.8 27.6H31.2" stroke="#92400e" stroke-width="1.25" stroke-linecap="round"/>
      </svg>`
    ];

    // DOM要素参照（安全に取得）
    const stageEl = document.getElementById('canvas-stage');
    const canvas = document.getElementById('puzzle-canvas');
    const ctx = canvas ? canvas.getContext('2d') : null;
    const remEl = document.getElementById('remaining-count');
    const timerEl = document.getElementById('timer-display');
    const toastEl = document.getElementById('toast');
    const autoXEl = document.getElementById('auto-x');
    const hintBannerEl = document.getElementById('hint-banner');
    const hintTextEl = document.getElementById('hint-text');
    const hintElimLegendEl = document.getElementById('hint-elim-legend');
    const clearBannerEl = document.getElementById('clear-banner');
    const clearTitleEl = document.getElementById('clear-title');
    const clearTimeEl = document.getElementById('clear-time');
    const diffModalEl = document.getElementById('diff-modal');
    const menuModalEl = document.getElementById('menu-modal');
    const helpModalEl = document.getElementById('help-modal');
    const diffLabelEl = document.getElementById('diff-label');
    const diffDotEl = document.getElementById('diff-dot');

    // オフスクリーンCanvasキャッシュとImageオブジェクト生成
    const offscreenCache = new Array(ITEM_SVGS.length).fill(null);
    const itemImages = ITEM_SVGS.map((svg, idx) => {
      const img = new Image();
      img.onload = () => {
        bakeOffscreenIcon(idx, img);
        safeDrawBoard();
      };
      try {
        img.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg);
      } catch (_) {}
      return img;
    });

    function bakeOffscreenIcon(idx, img) {
      try {
        if (!img || !img.complete || img.naturalWidth <= 0) return;
        const off = document.createElement('canvas');
        off.width = 144;
        off.height = 144;
        const octx = off.getContext('2d');
        if (!octx) return;
        octx.clearRect(0, 0, 144, 144);
        const pad = 6;
        octx.drawImage(img, pad, pad, 144 - pad * 2, 144 - pad * 2);
        offscreenCache[idx] = off;
      } catch (_) {}
    }

    // 現在の難易度と盤面状態
    let currentDiffKey = 'easy';
    let SIZE = DIFFICULTIES.easy.size;

    const puzzleCache = {
      easy: [],
      normal: [],
      hard: []
    };
    let prefetchTimer = null;

    let regionGrid = [];
    let cellState = []; // 0: 空, 1: 除外(✕), 2: お寿司
    let history = [];
    let isCleared = false;
    let seconds = 0;
    let timerId = null;

    let hintFocusSet = new Set();
    let hintElimSet = new Set();
    let conflictSet = new Set();

    // タッチ／ポインター操作状態
    let dragging = false;
    let dragMode = null;
    let dragChanged = false;
    let lastTap = { r: -1, c: -1, t: 0 };
    let lastGlobalTouchEnd = 0;

    let currentCssSize = 360;
    let currentDpr = 1;

    // --- ズーム抑止とタッチ反応維持 ---
    document.addEventListener('touchstart', (e) => {
      if (e.touches && e.touches.length > 1) {
        e.preventDefault();
      }
    }, { passive: false });

    document.addEventListener('gesturestart', (e) => e.preventDefault(), { passive: false });
    document.addEventListener('gesturechange', (e) => e.preventDefault(), { passive: false });

    document.addEventListener('dblclick', (e) => {
      e.preventDefault();
    }, { passive: false });

    if (canvas) {
      canvas.addEventListener('dblclick', (e) => {
        e.preventDefault();
      }, { passive: false });
    }

    document.addEventListener('touchend', (e) => {
      const now = Date.now();
      if (e.touches && e.touches.length === 0 && (now - lastGlobalTouchEnd < 400)) {
        if (e.target === canvas || !e.target.closest('button, label, input')) {
          e.preventDefault();
        }
      }
      lastGlobalTouchEnd = now;
    }, { passive: false });

    // --- 論理演繹・解探索エンジン ---
    function cloneState(st) {
      return st.map(row => new Uint8Array(row));
    }

    function analyzeStateConflict(grid, st, rawState, boardSize = SIZE) {
      const reasons = [];
      const focus = [];
      const placed = [];

      for (let r = 0; r < boardSize; r++) {
        for (let c = 0; c < boardSize; c++) {
          if (st[r][c] === 2) placed.push({ r, c, col: grid[r][c] });
        }
      }

      for (let i = 0; i < placed.length; i++) {
        for (let j = i + 1; j < placed.length; j++) {
          const a = placed[i], b = placed[j];
          if (
            a.r === b.r ||
            a.c === b.c ||
            a.col === b.col ||
            (Math.abs(a.r - b.r) <= 1 && Math.abs(a.c - b.c) <= 1)
          ) {
            reasons.push(`${a.r + 1}行目・${a.c + 1}列目と${b.r + 1}行目・${b.c + 1}列目がルール違反になる`);
            focus.push([a.r, a.c], [b.r, b.c]);
          }
        }
      }

      for (let r = 0; r < boardSize; r++) {
        let count2 = 0, count0 = 0;
        for (let c = 0; c < boardSize; c++) {
          if (st[r][c] === 2) count2++;
          else if (st[r][c] === 0) count0++;
        }
        if (count2 === 0 && count0 === 0) {
          reasons.push(`${r + 1}行目`);
          if (rawState) {
            for (let c = 0; c < boardSize; c++) {
              if (rawState[r][c] === 0) focus.push([r, c]);
            }
          }
        }
      }

      for (let c = 0; c < boardSize; c++) {
        let count2 = 0, count0 = 0;
        for (let r = 0; r < boardSize; r++) {
          if (st[r][c] === 2) count2++;
          else if (st[r][c] === 0) count0++;
        }
        if (count2 === 0 && count0 === 0) {
          reasons.push(`${c + 1}列目`);
          if (rawState) {
            for (let r = 0; r < boardSize; r++) {
              if (rawState[r][c] === 0) focus.push([r, c]);
            }
          }
        }
      }

      for (let id = 0; id < boardSize; id++) {
        let count2 = 0, count0 = 0;
        for (let r = 0; r < boardSize; r++) {
          for (let c = 0; c < boardSize; c++) {
            if (grid[r][c] === id) {
              if (st[r][c] === 2) count2++;
              else if (st[r][c] === 0) count0++;
            }
          }
        }
        if (count2 === 0 && count0 === 0) {
          reasons.push(`${REGIONS[id].color}（${REGIONS[id].name}）`);
          if (rawState) {
            for (let r = 0; r < boardSize; r++) {
              for (let c = 0; c < boardSize; c++) {
                if (grid[r][c] === id && rawState[r][c] === 0) {
                  focus.push([r, c]);
                }
              }
            }
          }
        }
      }

      return {
        hasConflict: reasons.length > 0,
        reasons: [...new Set(reasons)],
        focus
      };
    }

    function hasImmediateConflict(grid, st, boardSize = SIZE) {
      return analyzeStateConflict(grid, st, null, boardSize).hasConflict;
    }

    function placeSushiInState(grid, st, r, c, boardSize = SIZE) {
      if (st[r][c] !== 0) return false;
      st[r][c] = 2;
      const cid = grid[r][c];
      for (let rr = 0; rr < boardSize; rr++) {
        for (let cc = 0; cc < boardSize; cc++) {
          if (rr === r && cc === c) continue;
          const sameRow = rr === r;
          const sameCol = cc === c;
          const sameColor = grid[rr][cc] === cid;
          const adjacent = Math.abs(rr - r) <= 1 && Math.abs(cc - c) <= 1;
          if (sameRow || sameCol || sameColor || adjacent) {
            if (st[rr][cc] === 2) return false;
            st[rr][cc] = 1;
          }
        }
      }
      return true;
    }

    function findLogicalStep(grid, rawState) {
      const boardSize = SIZE;
      const st = cloneState(rawState);

      for (let r = 0; r < boardSize; r++) {
        for (let c = 0; c < boardSize; c++) {
          if (st[r][c] === 2) {
            const cid = grid[r][c];
            const elim = [];
            for (let rr = 0; rr < boardSize; rr++) {
              for (let cc = 0; cc < boardSize; cc++) {
                if (st[rr][cc] === 0 && (
                  rr === r ||
                  cc === c ||
                  grid[rr][cc] === cid ||
                  (Math.abs(rr - r) <= 1 && Math.abs(cc - c) <= 1)
                )) {
                  elim.push([rr, cc]);
                }
              }
            }
            if (elim.length > 0) {
              return { type: 'elim_around', r, c, cid, focus: [[r, c]], elim };
            }
          }
        }
      }

      for (let id = 0; id < boardSize; id++) {
        let hasSushi = false;
        const cand = [];
        for (let r = 0; r < boardSize; r++) {
          for (let c = 0; c < boardSize; c++) {
            if (grid[r][c] === id) {
              if (st[r][c] === 2) hasSushi = true;
              else if (st[r][c] === 0) cand.push([r, c]);
            }
          }
        }
        if (!hasSushi && cand.length === 1) {
          return { type: 'single_color', cid: id, target: cand[0], focus: cand, elim: [] };
        }
      }

      for (let r = 0; r < boardSize; r++) {
        let hasSushi = false;
        const cand = [];
        for (let c = 0; c < boardSize; c++) {
          if (st[r][c] === 2) hasSushi = true;
          else if (st[r][c] === 0) cand.push([r, c]);
        }
        if (!hasSushi && cand.length === 1) {
          return { type: 'single_row', r, target: cand[0], focus: cand, elim: [] };
        }
      }

      for (let c = 0; c < boardSize; c++) {
        let hasSushi = false;
        const cand = [];
        for (let r = 0; r < boardSize; r++) {
          if (st[r][c] === 2) hasSushi = true;
          else if (st[r][c] === 0) cand.push([r, c]);
        }
        if (!hasSushi && cand.length === 1) {
          return { type: 'single_col', c, target: cand[0], focus: cand, elim: [] };
        }
      }

      for (let id = 0; id < boardSize; id++) {
        let hasSushi = false;
        const cand = [];
        for (let r = 0; r < boardSize; r++) {
          for (let c = 0; c < boardSize; c++) {
            if (grid[r][c] === id) {
              if (st[r][c] === 2) hasSushi = true;
              else if (st[r][c] === 0) cand.push([r, c]);
            }
          }
        }
        if (hasSushi || cand.length === 0) continue;

        const rowSet = new Set(cand.map(([r]) => r));
        if (rowSet.size === 1) {
          const tr = [...rowSet][0];
          const elim = [];
          const otherColors = [];
          for (let c = 0; c < boardSize; c++) {
            if (grid[tr][c] !== id && st[tr][c] === 0) {
              elim.push([tr, c]);
              otherColors.push(grid[tr][c]);
            }
          }
          if (elim.length > 0) {
            return { type: 'pointing_row', cid: id, row: tr, otherColors, focus: cand, elim };
          }
        }

        const colSet = new Set(cand.map(([, c]) => c));
        if (colSet.size === 1) {
          const tc = [...colSet][0];
          const elim = [];
          const otherColors = [];
          for (let r = 0; r < boardSize; r++) {
            if (grid[r][tc] !== id && st[r][tc] === 0) {
              elim.push([r, tc]);
              otherColors.push(grid[r][tc]);
            }
          }
          if (elim.length > 0) {
            return { type: 'pointing_col', cid: id, col: tc, otherColors, focus: cand, elim };
          }
        }
      }

      for (let r = 0; r < boardSize; r++) {
        for (let c = 0; c < boardSize; c++) {
          if (st[r][c] !== 0) continue;
          const test = cloneState(st);
          const placedOk = placeSushiInState(grid, test, r, c, boardSize);
          const conflictInfo = analyzeStateConflict(grid, test, st, boardSize);
          if (!placedOk || conflictInfo.hasConflict) {
            const focusCoords = conflictInfo.focus.filter(([fr, fc]) => !(fr === r && fc === c));
            return {
              type: 'forced_elim',
              r,
              c,
              reasons: conflictInfo.reasons,
              focus: focusCoords,
              elim: [[r, c]]
            };
          }
        }
      }

      return null;
    }

    function canSolveByLogic(grid, boardSize, maxSteps = 100) {
      const st = Array.from({ length: boardSize }, () => new Uint8Array(boardSize));
      let placedCount = 0;
      let steps = 0;

      while (placedCount < boardSize && steps < maxSteps) {
        steps++;
        let progressed = false;

        for (let r = 0; r < boardSize; r++) {
          for (let c = 0; c < boardSize; c++) {
            if (st[r][c] === 2) {
              const cid = grid[r][c];
              for (let rr = 0; rr < boardSize; rr++) {
                for (let cc = 0; cc < boardSize; cc++) {
                  if (rr === r && cc === c) continue;
                  if (
                    st[rr][cc] === 0 &&
                    (rr === r || cc === c || grid[rr][cc] === cid || (Math.abs(rr - r) <= 1 && Math.abs(cc - c) <= 1))
                  ) {
                    st[rr][cc] = 1;
                    progressed = true;
                  }
                }
              }
            }
          }
        }

        for (let id = 0; id < boardSize; id++) {
          let has = false;
          const cand = [];
          for (let r = 0; r < boardSize; r++) {
            for (let c = 0; c < boardSize; c++) {
              if (grid[r][c] === id) {
                if (st[r][c] === 2) has = true;
                else if (st[r][c] === 0) cand.push([r, c]);
              }
            }
          }
          if (!has) {
            if (cand.length === 0) return false;
            if (cand.length === 1) {
              if (!placeSushiInState(grid, st, cand[0][0], cand[0][1], boardSize)) return false;
              placedCount++;
              progressed = true;
            }
          }
        }

        for (let r = 0; r < boardSize; r++) {
          let has = false;
          const cand = [];
          for (let c = 0; c < boardSize; c++) {
            if (st[r][c] === 2) has = true;
            else if (st[r][c] === 0) cand.push([r, c]);
          }
          if (!has) {
            if (cand.length === 0) return false;
            if (cand.length === 1) {
              if (!placeSushiInState(grid, st, cand[0][0], cand[0][1], boardSize)) return false;
              placedCount++;
              progressed = true;
            }
          }
        }

        for (let c = 0; c < boardSize; c++) {
          let has = false;
          const cand = [];
          for (let r = 0; r < boardSize; r++) {
            if (st[r][c] === 2) has = true;
            else if (st[r][c] === 0) cand.push([r, c]);
          }
          if (!has) {
            if (cand.length === 0) return false;
            if (cand.length === 1) {
              if (!placeSushiInState(grid, st, cand[0][0], cand[0][1], boardSize)) return false;
              placedCount++;
              progressed = true;
            }
          }
        }

        if (!progressed) {
          for (let id = 0; id < boardSize; id++) {
            let has = false;
            const cand = [];
            for (let r = 0; r < boardSize; r++) {
              for (let c = 0; c < boardSize; c++) {
                if (grid[r][c] === id) {
                  if (st[r][c] === 2) has = true;
                  else if (st[r][c] === 0) cand.push([r, c]);
                }
              }
            }
            if (has || cand.length === 0) continue;

            const rowSet = new Set(cand.map(([r]) => r));
            if (rowSet.size === 1) {
              const tr = [...rowSet][0];
              for (let c = 0; c < boardSize; c++) {
                if (grid[tr][c] !== id && st[tr][c] === 0) {
                  st[tr][c] = 1;
                  progressed = true;
                }
              }
            }

            const colSet = new Set(cand.map(([, c]) => c));
            if (colSet.size === 1) {
              const tc = [...colSet][0];
              for (let r = 0; r < boardSize; r++) {
                if (grid[r][tc] !== id && st[r][tc] === 0) {
                  st[r][tc] = 1;
                  progressed = true;
                }
              }
            }
          }
        }

        if (!progressed) {
          outer: for (let r = 0; r < boardSize; r++) {
            for (let c = 0; c < boardSize; c++) {
              if (st[r][c] !== 0) continue;
              const test = cloneState(st);
              if (!placeSushiInState(grid, test, r, c, boardSize) || hasImmediateConflict(grid, test, boardSize)) {
                st[r][c] = 1;
                progressed = true;
                break outer;
              }
            }
          }
        }

        if (!progressed) break;
      }

      return placedCount === boardSize;
    }

    function countSolutions(grid, boardSize, limit = 2, maxNodes = 6000) {
      let count = 0;
      let nodes = 0;
      let capped = false;
      function dfs(r, colMask, colorMask, prevCol) {
        if (count >= limit || capped) return;
        nodes++;
        if (nodes > maxNodes) {
          capped = true;
          return;
        }
        if (r === boardSize) {
          count++;
          return;
        }
        for (let c = 0; c < boardSize; c++) {
          if (count >= limit || capped) return;
          if ((colMask & (1 << c)) || (prevCol !== -1 && Math.abs(c - prevCol) <= 1)) continue;
          const color = grid[r][c];
          if (colorMask & (1 << color)) continue;
          dfs(r + 1, colMask | (1 << c), colorMask | (1 << color), c);
        }
      }
      dfs(0, 0, 0, -1);
      return capped ? -1 : count;
    }

    function findAnySolution(grid, boardSize = SIZE) {
      const cols = new Array(boardSize).fill(-1);
      let found = false;
      function dfs(r, colMask, colorMask, prevCol) {
        if (found) return;
        if (r === boardSize) {
          found = true;
          return;
        }
        for (let c = 0; c < boardSize; c++) {
          if (found) return;
          if ((colMask & (1 << c)) || (prevCol !== -1 && Math.abs(c - prevCol) <= 1)) continue;
          const color = grid[r][c];
          if (colorMask & (1 << color)) continue;
          cols[r] = c;
          dfs(r + 1, colMask | (1 << c), colorMask | (1 << color), c);
        }
      }
      dfs(0, 0, 0, -1);
      return found ? cols : null;
    }

    function findCompatibleSolution(grid, rawState, boardSize = SIZE) {
      const placedByRow = new Array(boardSize).fill(-1);
      for (let r = 0; r < boardSize; r++) {
        for (let c = 0; c < boardSize; c++) {
          if (rawState[r][c] === 2) {
            if (placedByRow[r] !== -1) return null;
            placedByRow[r] = c;
          }
        }
      }

      const cols = new Array(boardSize).fill(-1);
      let found = false;

      function dfs(r, colMask, colorMask, prevCol) {
        if (found) return;
        if (r === boardSize) {
          found = true;
          return;
        }
        const fixedCol = placedByRow[r];
        if (fixedCol !== -1) {
          if ((colMask & (1 << fixedCol)) || (prevCol !== -1 && Math.abs(fixedCol - prevCol) <= 1)) return;
          const color = grid[r][fixedCol];
          if (colorMask & (1 << color)) return;
          cols[r] = fixedCol;
          dfs(r + 1, colMask | (1 << fixedCol), colorMask | (1 << color), fixedCol);
          return;
        }
        for (let c = 0; c < boardSize; c++) {
          if (found) return;
          if ((colMask & (1 << c)) || (prevCol !== -1 && Math.abs(c - prevCol) <= 1)) continue;
          const color = grid[r][c];
          if (colorMask & (1 << color)) continue;
          cols[r] = c;
          dfs(r + 1, colMask | (1 << c), colorMask | (1 << color), c);
        }
      }

      dfs(0, 0, 0, -1);
      return found ? cols : null;
    }

    function findWrongPlacedSushi(grid, rawState) {
      const boardSize = SIZE;
      const placed = [];
      for (let r = 0; r < boardSize; r++) {
        for (let c = 0; c < boardSize; c++) {
          if (rawState[r][c] === 2) {
            placed.push({ r, c, cid: grid[r][c] });
          }
        }
      }
      if (placed.length === 0) return [];

      const canonicalSol = findAnySolution(grid, boardSize);
      if (canonicalSol) {
        const mismatches = placed.filter(item => canonicalSol[item.r] !== item.c);
        if (mismatches.length > 0) {
          return mismatches;
        }
      }

      if (findCompatibleSolution(grid, rawState, boardSize)) {
        return [];
      }

      let bestKeepCount = -1;
      let bestKeepSet = new Set();

      function searchMaxCompatible(idx, currentState, keptIndices) {
        if (idx === placed.length) {
          if (keptIndices.length > bestKeepCount && findCompatibleSolution(grid, currentState, boardSize)) {
            bestKeepCount = keptIndices.length;
            bestKeepSet = new Set(keptIndices);
          }
          return;
        }
        const p = placed[idx];
        const nextSt = cloneState(currentState);
        if (placeSushiInState(grid, nextSt, p.r, p.c, boardSize) && !hasImmediateConflict(grid, nextSt, boardSize)) {
          keptIndices.push(idx);
          searchMaxCompatible(idx + 1, nextSt, keptIndices);
          keptIndices.pop();
        }
        searchMaxCompatible(idx + 1, currentState, keptIndices);
      }

      const emptyBase = Array.from({ length: boardSize }, () => new Uint8Array(boardSize));
      searchMaxCompatible(0, emptyBase, []);

      const wrong = placed.filter((_, i) => !bestKeepSet.has(i));
      return wrong.length > 0 ? wrong : placed;
    }

    function findAlternateSolution(grid, solutionCols, boardSize, maxNodes = 5000) {
      const altCols = new Array(boardSize).fill(-1);
      let found = false;
      let nodes = 0;
      function dfs(r, colMask, colorMask, prevCol, differs) {
        if (found || nodes > maxNodes) return;
        nodes++;
        if (r === boardSize) {
          if (differs) found = true;
          return;
        }
        for (let c = 0; c < boardSize; c++) {
          if (found || nodes > maxNodes) return;
          if ((colMask & (1 << c)) || (prevCol !== -1 && Math.abs(c - prevCol) <= 1)) continue;
          const color = grid[r][c];
          if (colorMask & (1 << color)) continue;
          altCols[r] = c;
          dfs(r + 1, colMask | (1 << c), colorMask | (1 << color), c, differs || c !== solutionCols[r]);
        }
      }
      dfs(0, 0, 0, -1, false);
      return found ? altCols : null;
    }

    function isColorConnected(grid, targetCid, boardSize) {
      let startR = -1, startC = -1, total = 0;
      for (let r = 0; r < boardSize; r++) {
        for (let c = 0; c < boardSize; c++) {
          if (grid[r][c] === targetCid) {
            total++;
            if (startR === -1) {
              startR = r;
              startC = c;
            }
          }
        }
      }
      if (total === 0) return false;
      const visited = Array.from({ length: boardSize }, () => new Uint8Array(boardSize));
      const queue = [[startR, startC]];
      visited[startR][startC] = 1;
      let reached = 0;
      const dirs = [[-1, 0], [1, 0], [0, -1], [0, 1]];
      while (queue.length > 0) {
        const [r, c] = queue.shift();
        reached++;
        for (const [dr, dc] of dirs) {
          const nr = r + dr, nc = c + dc;
          if (nr >= 0 && nr < boardSize && nc >= 0 && nc < boardSize && !visited[nr][nc] && grid[nr][nc] === targetCid) {
            visited[nr][nc] = 1;
            queue.push([nr, nc]);
          }
        }
      }
      return reached === total;
    }

    function generateValidPlacement(boardSize) {
      const cols = new Array(boardSize).fill(-1);
      function solve(r, mask, prev) {
        if (r === boardSize) return true;
        const cand = [];
        for (let c = 0; c < boardSize; c++) {
          if (!(mask & (1 << c)) && (prev === -1 || Math.abs(c - prev) > 1)) cand.push(c);
        }
        for (let i = cand.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [cand[i], cand[j]] = [cand[j], cand[i]];
        }
        for (const c of cand) {
          cols[r] = c;
          if (solve(r + 1, mask | (1 << c), c)) return true;
        }
        return false;
      }
      solve(0, 0, -1);
      return cols;
    }

    function growRegionsForConfig(cols, config) {
      const boardSize = config.size;
      const grid = Array.from({ length: boardSize }, () => new Int8Array(boardSize).fill(-1));
      const sizes = new Int8Array(boardSize);
      const front = Array.from({ length: boardSize }, () => []);
      const order = Array.from({ length: boardSize }, (_, i) => i).sort(() => Math.random() - 0.5);
      const dirs = [[-1, 0], [1, 0], [0, -1], [0, 1]];

      for (let r = 0; r < boardSize; r++) {
        const cid = order[r];
        grid[r][cols[r]] = cid;
        sizes[cid] = 1;
        front[cid].push([r, cols[r]]);
      }

      const smallColorIds = new Set();
      const targetSmallSizes = {};
      let orderIdx = 0;

      if (config.allowSingleCell) {
        const singleCellColorId = order[orderIdx++];
        smallColorIds.add(singleCellColorId);
        targetSmallSizes[singleCellColorId] = 1;
      }

      const mediumColorCount = Math.random() < 0.5 ? 1 : 2;
      for (let i = 0; i < mediumColorCount; i++) {
        const cid = order[orderIdx++];
        smallColorIds.add(cid);
        targetSmallSizes[cid] = Math.random() < 0.5 ? 2 : 3;
      }

      for (const scid of smallColorIds) {
        const target = targetSmallSizes[scid];
        while (sizes[scid] < target) {
          const adj = [];
          for (const [sr, sc] of front[scid]) {
            for (const [dr, dc] of dirs) {
              const nr = sr + dr;
              const nc = sc + dc;
              if (nr >= 0 && nr < boardSize && nc >= 0 && nc < boardSize && grid[nr][nc] === -1) {
                adj.push([nr, nc]);
              }
            }
          }
          if (!adj.length) break;
          const [nr, nc] = adj[Math.floor(Math.random() * adj.length)];
          grid[nr][nc] = scid;
          sizes[scid]++;
          front[scid].push([nr, nc]);
        }
      }

      const maxLargeRegionSize = config.maxLargeRegionSize;
      let remaining = 0;
      for (let r = 0; r < boardSize; r++) {
        for (let c = 0; c < boardSize; c++) {
          if (grid[r][c] === -1) remaining++;
        }
      }

      while (remaining > 0) {
        const candidates = [];
        for (let cid = 0; cid < boardSize; cid++) {
          if (smallColorIds.has(cid)) continue;
          if (!front[cid].length) continue;
          const underMinBoost = sizes[cid] < 4 ? 4.8 : 1.0;
          const capPenalty = sizes[cid] >= maxLargeRegionSize ? 0.12 : 1.0;
          const weight = ((boardSize + 5) / (sizes[cid] + 2)) * underMinBoost * capPenalty;
          candidates.push({ cid, weight });
        }
        if (!candidates.length) break;

        const totalWeight = candidates.reduce((acc, x) => acc + x.weight, 0);
        let pick = Math.random() * totalWeight;
        let chosenCid = candidates[candidates.length - 1].cid;
        for (const item of candidates) {
          pick -= item.weight;
          if (pick <= 0) {
            chosenCid = item.cid;
            break;
          }
        }

        const f = front[chosenCid];
        const idx = Math.floor(Math.random() * f.length);
        const [r, c] = f[idx];

        const neighbors = [];
        for (const [dr, dc] of dirs) {
          const nr = r + dr;
          const nc = c + dc;
          if (nr >= 0 && nr < boardSize && nc >= 0 && nc < boardSize && grid[nr][nc] === -1) {
            let sameAdj = 0;
            for (const [ndr, ndc] of dirs) {
              const ar = nr + ndr;
              const ac = nc + ndc;
              if (ar >= 0 && ar < boardSize && ac >= 0 && ac < boardSize && grid[ar][ac] === chosenCid) {
                sameAdj++;
              }
            }
            neighbors.push({ nr, nc, sameAdj });
          }
        }

        if (!neighbors.length) {
          f.splice(idx, 1);
          continue;
        }

        neighbors.sort((a, b) => b.sameAdj - a.sameAdj || (Math.random() - 0.5));
        const topPick = neighbors[Math.floor(Math.random() * Math.min(2, neighbors.length))];
        grid[topPick.nr][topPick.nc] = chosenCid;
        sizes[chosenCid]++;
        f.push([topPick.nr, topPick.nc]);
        remaining--;
      }

      let filledExtra = true;
      while (filledExtra) {
        filledExtra = false;
        for (let r = 0; r < boardSize; r++) {
          for (let c = 0; c < boardSize; c++) {
            if (grid[r][c] === -1) {
              for (const [dr, dc] of dirs) {
                const nr = r + dr;
                const nc = c + dc;
                if (
                  nr >= 0 && nr < boardSize && nc >= 0 && nc < boardSize &&
                  grid[nr][nc] !== -1 && !smallColorIds.has(grid[nr][nc])
                ) {
                  grid[r][c] = grid[nr][nc];
                  sizes[grid[r][c]]++;
                  filledExtra = true;
                  break;
                }
              }
            }
          }
        }
      }

      return grid;
    }

    function hasValidRegionDistributionForConfig(grid, config) {
      const boardSize = config.size;
      const counts = new Int8Array(boardSize);
      for (let r = 0; r < boardSize; r++) {
        for (let c = 0; c < boardSize; c++) {
          const cid = grid[r][c];
          if (cid < 0 || cid >= boardSize) return false;
          counts[cid]++;
        }
      }
      let oneCellCount = 0;
      let twoThreeCellCount = 0;
      let fourPlusCellCount = 0;
      for (let id = 0; id < boardSize; id++) {
        if (counts[id] === 1) {
          oneCellCount++;
        } else if (counts[id] === 2 || counts[id] === 3) {
          twoThreeCellCount++;
        } else if (counts[id] >= 4) {
          fourPlusCellCount++;
        } else {
          return false;
        }
        if (!isColorConnected(grid, id, boardSize)) return false;
      }

      const expectedOneCell = config.allowSingleCell ? 1 : 0;
      return (
        oneCellCount === expectedOneCell &&
        (twoThreeCellCount === 1 || twoThreeCellCount === 2) &&
        oneCellCount + twoThreeCellCount + fourPlusCellCount === boardSize
      );
    }

    function refineGridToUniqueSolution(baseGrid, solutionCols, config) {
      const boardSize = config.size;
      const grid = baseGrid.map(row => new Int8Array(row));
      const dirs = [[-1, 0], [1, 0], [0, -1], [0, 1]];

      const protectedCells = new Set();
      for (let r = 0; r < boardSize; r++) {
        protectedCells.add(`${r},${solutionCols[r]}`);
      }

      for (let iter = 0; iter < config.refineIters; iter++) {
        const altCols = findAlternateSolution(grid, solutionCols, boardSize, 4000);
        if (!altCols) {
          return hasValidRegionDistributionForConfig(grid, config) && countSolutions(grid, boardSize, 2, 4000) === 1
            ? grid
            : null;
        }

        const candidates = [];
        for (let r = 0; r < boardSize; r++) {
          const ac = altCols[r];
          if (protectedCells.has(`${r},${ac}`)) continue;
          const oldCid = grid[r][ac];
          const adjColors = new Set();
          for (const [dr, dc] of dirs) {
            const nr = r + dr, nc = ac + dc;
            if (nr >= 0 && nr < boardSize && nc >= 0 && nc < boardSize && grid[nr][nc] !== oldCid) {
              adjColors.add(grid[nr][nc]);
            }
          }
          for (const newCid of adjColors) {
            candidates.push({ r, c: ac, oldCid, newCid });
          }
        }

        if (!candidates.length) break;

        for (let i = candidates.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [candidates[i], candidates[j]] = [candidates[j], candidates[i]];
        }

        let changed = false;
        for (const cand of candidates) {
          grid[cand.r][cand.c] = cand.newCid;
          if (hasValidRegionDistributionForConfig(grid, config)) {
            changed = true;
            break;
          }
          grid[cand.r][cand.c] = cand.oldCid;
        }

        if (!changed) break;
      }

      return hasValidRegionDistributionForConfig(grid, config) && countSolutions(grid, boardSize, 2, 4000) === 1
        ? grid
        : null;
    }

    // 確実に描画へ戻すための安全フォールバック盤面（ストライプ／斜めオフセット配置）
    function createFallbackPuzzle(config) {
      const boardSize = config.size;
      const grid = Array.from({ length: boardSize }, (_, r) => {
        const row = new Int8Array(boardSize);
        for (let c = 0; c < boardSize; c++) {
          row[c] = (r + c * 2) % boardSize;
        }
        return row;
      });
      return grid;
    }

    // タイムバジェット＋探索上限付きパズル生成（画面フリーズ防止）
    function createPuzzleForConfig(config) {
      const boardSize = config.size;
      const startTime = Date.now();
      let bestCandidate = null;

      try {
        for (let attempt = 0; attempt < config.searchAttempts; attempt++) {
          if (attempt > 0 && Date.now() - startTime > config.timeBudgetMs) {
            break;
          }
          const cols = generateValidPlacement(boardSize);
          const rawGrid = growRegionsForConfig(cols, config);
          if (!hasValidRegionDistributionForConfig(rawGrid, config)) continue;

          if (!bestCandidate) bestCandidate = rawGrid;

          const solCheck = countSolutions(rawGrid, boardSize, 2, 4000);
          const uniqueGrid = solCheck === 1
            ? rawGrid
            : refineGridToUniqueSolution(rawGrid, cols, config);

          if (uniqueGrid && countSolutions(uniqueGrid, boardSize, 2, 4000) === 1) {
            if (!bestCandidate || bestCandidate === rawGrid) bestCandidate = uniqueGrid;
            if (canSolveByLogic(uniqueGrid, boardSize, config.maxSolverSteps)) {
              return uniqueGrid;
            }
          }
        }
      } catch (_) {}

      return bestCandidate || createFallbackPuzzle(config);
    }

    function obtainPuzzle(diffKey) {
      const cfg = DIFFICULTIES[diffKey] || DIFFICULTIES.easy;
      const pool = puzzleCache[cfg.key] || [];
      const grid = pool.length > 0 ? pool.shift() : createPuzzleForConfig(cfg);
      schedulePrefetch();
      return grid;
    }

    function schedulePrefetch() {
      if (prefetchTimer) clearTimeout(prefetchTimer);
      prefetchTimer = setTimeout(() => {
        prefetchTimer = null;
        try {
          const keys = [currentDiffKey, 'easy', 'normal', 'hard'];
          for (const k of keys) {
            if (puzzleCache[k].length < 1) {
              puzzleCache[k].push(createPuzzleForConfig(DIFFICULTIES[k]));
              if (keys.some(other => puzzleCache[other].length < 1)) {
                schedulePrefetch();
              }
              break;
            }
          }
        } catch (_) {}
      }, 140);
    }

    // --- Canvas 描画 ---
    function syncCanvasSize() {
      if (!stageEl || !canvas) return;
      const rect = stageEl.getBoundingClientRect();
      const parentRect = stageEl.parentElement ? stageEl.parentElement.getBoundingClientRect() : { width: 360 };
      const rawWidth = rect.width || rect.height || (parentRect.width ? parentRect.width - 20 : 360);
      const measured = Math.round(rawWidth);
      currentCssSize = Math.max(220, measured);
      currentDpr = Math.min(window.devicePixelRatio || 1, 3);

      const pixelW = Math.round(currentCssSize * currentDpr);
      const pixelH = Math.round(currentCssSize * currentDpr);
      if (canvas.width !== pixelW || canvas.height !== pixelH) {
        canvas.width = pixelW;
        canvas.height = pixelH;
      }
    }

    function roundRectPath(x, y, w, h, r) {
      if (!ctx) return;
      const radius = Math.max(2, Math.min(r, w / 2, h / 2));
      ctx.beginPath();
      ctx.moveTo(x + radius, y);
      ctx.arcTo(x + w, y, x + w, y + h, radius);
      ctx.arcTo(x + w, y + h, x, y + h, radius);
      ctx.arcTo(x, y + h, x, y, radius);
      ctx.arcTo(x, y, x + w, y, radius);
      ctx.closePath();
    }

    function drawBoard() {
      if (!ctx) return;
      syncCanvasSize();
      if (!regionGrid.length || !cellState.length) return;

      ctx.save();
      ctx.setTransform(currentDpr, 0, 0, currentDpr, 0, 0);
      ctx.clearRect(0, 0, currentCssSize, currentCssSize);

      const boardSize = currentCssSize;
      const gap = SIZE >= 9
        ? Math.max(2, Math.round(boardSize * 0.0065))
        : Math.max(2.5, Math.round(boardSize * 0.008));
      const cellSize = (boardSize - gap * (SIZE - 1)) / SIZE;
      const cellRadius = Math.max(4, cellSize * 0.16);

      for (let r = 0; r < SIZE; r++) {
        for (let c = 0; c < SIZE; c++) {
          const cid = regionGrid[r][c];
          const st = cellState[r][c];
          const x = c * (cellSize + gap);
          const y = r * (cellSize + gap);
          const key = `${r},${c}`;
          const regionInfo = REGIONS[cid] || REGIONS[0];

          roundRectPath(x, y, cellSize, cellSize, cellRadius);
          ctx.fillStyle = regionInfo.bg;
          ctx.fill();

          // 領域境界の立体ハイライト＆シャドウ
          ctx.save();
          ctx.lineWidth = 1.4;
          if (r === 0 || regionGrid[r - 1][c] !== cid) {
            ctx.strokeStyle = 'rgba(255,255,255,0.55)';
            ctx.beginPath();
            ctx.moveTo(x + 2, y + 1);
            ctx.lineTo(x + cellSize - 2, y + 1);
            ctx.stroke();
          }
          if (c === 0 || regionGrid[r][c - 1] !== cid) {
            ctx.strokeStyle = 'rgba(255,255,255,0.55)';
            ctx.beginPath();
            ctx.moveTo(x + 1, y + 2);
            ctx.lineTo(x + 1, y + cellSize - 2);
            ctx.stroke();
          }
          if (r === SIZE - 1 || regionGrid[r + 1][c] !== cid) {
            ctx.strokeStyle = 'rgba(0,0,0,0.18)';
            ctx.beginPath();
            ctx.moveTo(x + 2, y + cellSize - 1);
            ctx.lineTo(x + cellSize - 2, y + cellSize - 1);
            ctx.stroke();
          }
          if (c === SIZE - 1 || regionGrid[r][c + 1] !== cid) {
            ctx.strokeStyle = 'rgba(0,0,0,0.18)';
            ctx.beginPath();
            ctx.moveTo(x + cellSize - 1, y + 2);
            ctx.lineTo(x + cellSize - 1, y + cellSize - 2);
            ctx.stroke();
          }
          ctx.restore();

          // ヒント注目マス（金枠）
          if (hintFocusSet.has(key)) {
            roundRectPath(x + 1.5, y + 1.5, cellSize - 3, cellSize - 3, Math.max(4, cellRadius - 1));
            ctx.lineWidth = 3;
            ctx.strokeStyle = '#ffffff';
            ctx.stroke();
            roundRectPath(x + 3.5, y + 3.5, cellSize - 7, cellSize - 7, Math.max(3, cellRadius - 2));
            ctx.lineWidth = 2;
            ctx.strokeStyle = '#f59e0b';
            ctx.stroke();
          }

          // 除外（✕）または確定アイコンの描画
          if (st === 1) {
            const pad = cellSize * 0.28;
            ctx.save();
            ctx.strokeStyle = '#ffffff';
            ctx.lineWidth = Math.max(2.6, cellSize * 0.095);
            ctx.lineCap = 'round';
            ctx.beginPath();
            ctx.moveTo(x + pad, y + pad);
            ctx.lineTo(x + cellSize - pad, y + cellSize - pad);
            ctx.moveTo(x + cellSize - pad, y + pad);
            ctx.lineTo(x + pad, y + cellSize - pad);
            ctx.stroke();
            ctx.restore();
          } else if (st === 2) {
            const cx = x + cellSize / 2;
            const cy = y + cellSize / 2;
            const iconSize = cellSize * 0.92;
            ctx.save();
            const img = itemImages[cid];
            if (img && img.complete && img.naturalWidth > 0 && !offscreenCache[cid]) {
              bakeOffscreenIcon(cid, img);
            }
            const cached = offscreenCache[cid];
            if (cached) {
              ctx.drawImage(cached, cx - iconSize / 2, cy - iconSize / 2, iconSize, iconSize);
            } else if (img && img.complete && img.naturalWidth > 0) {
              ctx.drawImage(img, cx - iconSize * 0.46, cy - iconSize * 0.46, iconSize * 0.92, iconSize * 0.92);
            } else {
              ctx.beginPath();
              ctx.arc(cx, cy, cellSize * 0.42, 0, Math.PI * 2);
              ctx.fillStyle = 'rgba(255,255,255,0.96)';
              ctx.fill();
            }
            ctx.restore();
          }

          // ヒント除外候補（赤破線）
          if (hintElimSet.has(key)) {
            const inset = Math.max(3, cellSize * 0.09);
            ctx.save();
            roundRectPath(x + inset, y + inset, cellSize - inset * 2, cellSize - inset * 2, Math.max(4, cellRadius - 1));
            ctx.fillStyle = 'rgba(225, 29, 72, 0.28)';
            ctx.fill();
            ctx.setLineDash([4, 3]);
            ctx.lineWidth = 2.4;
            ctx.strokeStyle = '#ffffff';
            ctx.stroke();
            ctx.setLineDash([]);
            ctx.lineWidth = 1.4;
            ctx.strokeStyle = '#e11d48';
            ctx.stroke();
            ctx.restore();
          }

          // ルール違反の赤枠強調
          if (conflictSet.has(key)) {
            roundRectPath(x + 1.5, y + 1.5, cellSize - 3, cellSize - 3, Math.max(4, cellRadius - 1));
            ctx.lineWidth = 3;
            ctx.strokeStyle = '#ef4444';
            ctx.stroke();
          }
        }
      }

      ctx.restore();
    }

    function safeDrawBoard() {
      try {
        drawBoard();
      } catch (_) {}
    }

    function getCellAtClientPos(clientX, clientY) {
      if (!canvas) return null;
      const rect = canvas.getBoundingClientRect();
      if (!rect.width || !rect.height) return null;
      const x = clientX - rect.left;
      const y = clientY - rect.top;
      if (x < 0 || y < 0 || x >= rect.width || y >= rect.height) return null;
      const c = Math.min(SIZE - 1, Math.max(0, Math.floor((x / rect.width) * SIZE)));
      const r = Math.min(SIZE - 1, Math.max(0, Math.floor((y / rect.height) * SIZE)));
      return { r, c };
    }

    // --- ゲーム進行・難易度切り替え・UI ---
    function applyDifficultyUI() {
      const cfg = DIFFICULTIES[currentDiffKey] || DIFFICULTIES.easy;
      currentDiffKey = cfg.key;
      SIZE = cfg.size;

      if (diffLabelEl) diffLabelEl.textContent = cfg.label;
      if (diffDotEl) {
        diffDotEl.className = 'diff-dot' + (currentDiffKey === 'easy' ? '' : ` ${currentDiffKey}`);
      }

      ['easy', 'normal', 'hard'].forEach((k) => {
        const optEl = document.getElementById(`diff-opt-${k}`);
        const chkEl = document.getElementById(`diff-check-${k}`);
        const active = k === currentDiffKey;
        if (optEl) optEl.classList.toggle('active', active);
        if (chkEl) chkEl.classList.toggle('hidden', !active);
      });

      const menuTitle = document.getElementById('menu-modal-title');
      const helpTitle = document.getElementById('help-modal-title');
      const helpRule1 = document.getElementById('help-rule-1');
      if (menuTitle) menuTitle.textContent = `盤面メニュー（${cfg.label} ${SIZE}×${SIZE}）`;
      if (helpTitle) helpTitle.textContent = `遊び方と${SIZE}つのネタ・アイテム`;
      if (helpRule1) helpRule1.innerHTML = `① <b>各行（横）・各列（縦）・${SIZE}つの色エリア</b>に1つずつ入ります。`;
      if (clearTitleEl) clearTitleEl.textContent = `へいお待ち！全${SIZE}品そろいました！`;

      buildLegend();
    }

    function initNewGame() {
      applyDifficultyUI();
      regionGrid = obtainPuzzle(currentDiffKey);
      resetBoard();
      startTimer();
    }

    function switchDifficulty(newDiffKey) {
      if (!DIFFICULTIES[newDiffKey]) return;
      currentDiffKey = newDiffKey;
      closeDiffModal();
      initNewGame();
      const cfg = DIFFICULTIES[currentDiffKey];
      showToast(`難易度「${cfg.label}（${cfg.size}×${cfg.size}）」に切り替えました`);
    }

    function resetBoard() {
      cellState = Array.from({ length: SIZE }, () => new Uint8Array(SIZE));
      history = [];
      isCleared = false;
      hideHint();
      if (clearBannerEl) clearBannerEl.classList.add('hidden');
      updateUI();
      safeDrawBoard();
    }

    function startTimer() {
      clearInterval(timerId);
      seconds = 0;
      if (timerEl) timerEl.textContent = '00:00';
      timerId = setInterval(() => {
        if (!isCleared) {
          seconds++;
          if (timerEl) {
            timerEl.textContent = `${String(Math.floor(seconds / 60)).padStart(2, '0')}:${String(seconds % 60).padStart(2, '0')}`;
          }
        }
      }, 1000);
    }

    function showToast(msg) {
      if (!toastEl) return;
      toastEl.textContent = msg;
      toastEl.classList.add('show');
      clearTimeout(toastEl._t);
      toastEl._t = setTimeout(() => toastEl.classList.remove('show'), 1500);
    }

    function clearHighlights() {
      hintFocusSet.clear();
      hintElimSet.clear();
    }

    function hideHint() {
      if (hintBannerEl) hintBannerEl.classList.add('hidden');
      clearHighlights();
      safeDrawBoard();
    }

    function pushHistory() {
      history.push(cellState.map(r => new Uint8Array(r)));
      if (history.length > 60) history.shift();
    }

    function undo() {
      if (!history.length || isCleared) return;
      cellState = history.pop();
      clearHighlights();
      updateUI();
      safeDrawBoard();
    }

    function getConflicts() {
      const placed = [];
      for (let r = 0; r < SIZE; r++) {
        for (let c = 0; c < SIZE; c++) {
          if (cellState[r][c] === 2) {
            placed.push({ r, c, col: regionGrid[r][c] });
          }
        }
      }

      const set = new Set();
      for (let i = 0; i < placed.length; i++) {
        for (let j = i + 1; j < placed.length; j++) {
          const a = placed[i], b = placed[j];
          if (a.r === b.r || a.c === b.c || a.col === b.col || (Math.abs(a.r - b.r) <= 1 && Math.abs(a.c - b.c) <= 1)) {
            set.add(`${a.r},${a.c}`);
            set.add(`${b.r},${b.c}`);
          }
        }
      }
      return { placed, set };
    }

    function updateUI() {
      const { placed, set } = getConflicts();
      conflictSet = set;
      if (remEl) remEl.textContent = `${Math.max(0, SIZE - placed.length)}皿`;
      const undoBtn = document.getElementById('btn-undo');
      if (undoBtn) undoBtn.disabled = !history.length || isCleared;

      if (placed.length === SIZE && set.size === 0 && !isCleared) {
        isCleared = true;
        hideHint();
        if (clearTimeEl && timerEl) clearTimeEl.textContent = `クリアタイム: ${timerEl.textContent}`;
        if (clearBannerEl) clearBannerEl.classList.remove('hidden');
        if (undoBtn) undoBtn.disabled = true;
      }
    }

    // --- タッチ／ポインター操作 ---
    function toggleSushi(r, c) {
      if (isCleared) return;
      pushHistory();
      if (cellState[r][c] === 2) {
        cellState[r][c] = 0;
      } else {
        cellState[r][c] = 2;
        if (autoXEl && autoXEl.checked) {
          const cid = regionGrid[r][c];
          for (let rr = 0; rr < SIZE; rr++) {
            for (let cc = 0; cc < SIZE; cc++) {
              if (cellState[rr][cc] === 0 && (rr === r || cc === c || regionGrid[rr][cc] === cid || (Math.abs(rr - r) <= 1 && Math.abs(cc - c) <= 1))) {
                cellState[rr][cc] = 1;
              }
            }
          }
        }
      }
      clearHighlights();
      updateUI();
      safeDrawBoard();
    }

    if (canvas) {
      canvas.addEventListener('pointerdown', (e) => {
        if (isCleared) return;
        e.preventDefault();
        const pos = getCellAtClientPos(e.clientX, e.clientY);
        if (!pos) return;
        const { r, c } = pos;

        if (e.button === 2) {
          toggleSushi(r, c);
          return;
        }

        const now = Date.now();
        if (lastTap.r === r && lastTap.c === c && now - lastTap.t < 350) {
          lastTap = { r: -1, c: -1, t: 0 };
          if (cellState[r][c] === 1 && history.length) {
            cellState = history.pop();
          }
          toggleSushi(r, c);
          return;
        }
        lastTap = { r, c, t: now };

        if (cellState[r][c] === 2) return;

        dragging = true;
        dragChanged = false;
        pushHistory();
        if (cellState[r][c] === 0) {
          dragMode = 'add';
          cellState[r][c] = 1;
          dragChanged = true;
        } else if (cellState[r][c] === 1) {
          dragMode = 'rem';
          cellState[r][c] = 0;
          dragChanged = true;
        }
        updateUI();
        safeDrawBoard();
      });

      canvas.addEventListener('pointermove', (e) => {
        if (!dragging || isCleared) return;
        e.preventDefault();
        const pos = getCellAtClientPos(e.clientX, e.clientY);
        if (!pos) return;
        const { r, c } = pos;
        if (cellState[r][c] === 2) return;

        if (dragMode === 'add' && cellState[r][c] === 0) {
          cellState[r][c] = 1;
          dragChanged = true;
          safeDrawBoard();
        } else if (dragMode === 'rem' && cellState[r][c] === 1) {
          cellState[r][c] = 0;
          dragChanged = true;
          safeDrawBoard();
        }
      });

      canvas.addEventListener('contextmenu', e => e.preventDefault());
    }

    window.addEventListener('pointerup', () => {
      if (dragging) {
        dragging = false;
        if (!dragChanged && history.length) {
          history.pop();
        }
        updateUI();
        safeDrawBoard();
      }
    });

    // --- 論理ヒント生成 ---
    function showHint(text, { warn = false, focus = [], elim = [] } = {}) {
      if (!hintBannerEl || !hintTextEl) return;
      hintBannerEl.classList.remove('hidden');
      hintBannerEl.classList.toggle('warn', warn);
      hintTextEl.textContent = text;
      if (hintElimLegendEl) hintElimLegendEl.style.display = elim.length ? 'inline' : 'none';

      clearHighlights();
      for (const [r, c] of focus) hintFocusSet.add(`${r},${c}`);
      for (const [r, c] of elim) hintElimSet.add(`${r},${c}`);
      safeDrawBoard();
    }

    const labelOf = id => {
      const info = REGIONS[id] || REGIONS[0];
      return `${info.color}（${info.name}）`;
    };
    const listOf = ids => [...new Set(ids)].map(labelOf).join('・');

    function requestHint() {
      if (isCleared) return;

      const { set } = getConflicts();
      if (set.size > 0) {
        const coords = [...set].map(k => {
          const [rr, cc] = k.split(',').map(Number);
          return [rr, cc];
        });
        showHint(
          '赤枠のお寿司同士が同じ行・列・色、または隣接（斜め含む）しています。ダブルタップでお寿司を外して調整しましょう。',
          { warn: true, focus: coords }
        );
        return;
      }

      const wrongPlaced = findWrongPlacedSushi(regionGrid, cellState);
      if (wrongPlaced.length > 0) {
        const coords = wrongPlaced.map(item => [item.r, item.c]);
        const descriptions = wrongPlaced.map(
          item => `${item.r + 1}行目・${item.c + 1}列目の「${labelOf(item.cid)}」`
        );
        showHint(
          `${descriptions.join('・')}に入れているお寿司は正解の位置ではないため、ダブルタップで外しましょう。`,
          { warn: true, focus: coords }
        );
        return;
      }

      const step = findLogicalStep(regionGrid, cellState);
      if (step) {
        if (step.type === 'elim_around') {
          showHint(
            `${step.r + 1}行目・${step.c + 1}列目の「${labelOf(step.cid)}」があるため、同じ行・列・色および周囲8マスの空きマス（赤破線）は「✕」にできます。`,
            { focus: step.focus, elim: step.elim }
          );
          return;
        }
        if (step.type === 'single_color') {
          const [tr, tc] = step.target;
          showHint(
            `「${labelOf(step.cid)}」を置ける空きマスは${tr + 1}行目・${tc + 1}列目（金枠）だけです。ダブルタップで確定できます。`,
            { focus: step.focus }
          );
          return;
        }
        if (step.type === 'single_row') {
          const [tr, tc] = step.target;
          showHint(
            `${step.r + 1}行目に置ける空きマスは${tr + 1}行目・${tc + 1}列目（金枠）だけです。ダブルタップで確定できます。`,
            { focus: step.focus }
          );
          return;
        }
        if (step.type === 'single_col') {
          const [tr, tc] = step.target;
          showHint(
            `${step.c + 1}列目に置ける空きマスは${tr + 1}行目・${tc + 1}列目（金枠）だけです。ダブルタップで確定できます。`,
            { focus: step.focus }
          );
          return;
        }
        if (step.type === 'pointing_row') {
          showHint(
            `「${labelOf(step.cid)}」の候補は${step.row + 1}行目（金枠）にしかありません。${step.row + 1}行目には1つしか置けないので、同じ行の${listOf(step.otherColors)}の空きマス（赤破線）は「✕」にできます。`,
            { focus: step.focus, elim: step.elim }
          );
          return;
        }
        if (step.type === 'pointing_col') {
          showHint(
            `「${labelOf(step.cid)}」の候補は${step.col + 1}列目（金枠）にしかありません。${step.col + 1}列目には1つしか置けないので、同じ列の${listOf(step.otherColors)}の空きマス（赤破線）は「✕」にできます。`,
            { focus: step.focus, elim: step.elim }
          );
          return;
        }
        if (step.type === 'forced_elim') {
          const detailText = step.reasons && step.reasons.length > 0
            ? `${step.reasons.join('・')}の置き場がなくなるため`
            : '他の行・列・色の置き場がなくなるため';
          showHint(
            `${step.r + 1}行目・${step.c + 1}列目（赤破線）に置くと、${detailText}、このマスは「✕」になります。`,
            { focus: step.focus, elim: step.elim }
          );
          return;
        }
      }

      let bestColor = null;
      for (let id = 0; id < SIZE; id++) {
        let has = false;
        const cand = [];
        for (let r = 0; r < SIZE; r++) {
          for (let c = 0; c < SIZE; c++) {
            if (gridOrNull(r, c) === id) {
              if (cellState[r][c] === 2) has = true;
              else if (cellState[r][c] === 0) cand.push([r, c]);
            }
          }
        }
        if (!has && cand.length > 0 && (!bestColor || cand.length < bestColor.cand.length)) {
          bestColor = { id, cand };
        }
      }

      if (bestColor) {
        showHint(
          `まだ決まっていない色の中で、「${labelOf(bestColor.id)}」の空きマス（金枠・${bestColor.cand.length}マス）が最も少なくなっています。行・列や隣接条件と照らし合わせてみましょう。`,
          { focus: bestColor.cand }
        );
        return;
      }

      showHint('盤面を確認して、各行・各列・各色に1つずつ収まっているか見直してみましょう。', {});
    }

    function gridOrNull(r, c) {
      return (regionGrid[r] && typeof regionGrid[r][c] === 'number') ? regionGrid[r][c] : -1;
    }

    // --- モーダル制御と初期化 ---
    function openDiffModal() {
      if (diffModalEl) diffModalEl.classList.remove('hidden');
    }

    function closeDiffModal() {
      if (diffModalEl) diffModalEl.classList.add('hidden');
    }

    function openMenu() {
      if (menuModalEl) menuModalEl.classList.remove('hidden');
    }

    function closeMenu() {
      if (menuModalEl) menuModalEl.classList.add('hidden');
    }

    function openHelp() {
      if (menuModalEl) menuModalEl.classList.add('hidden');
      if (helpModalEl) helpModalEl.classList.remove('hidden');
    }

    function closeHelp() {
      if (helpModalEl) helpModalEl.classList.add('hidden');
    }

    function buildLegend() {
      const el = document.getElementById('legend-grid');
      if (!el) return;
      const activeRegions = REGIONS.slice(0, SIZE);
      el.innerHTML = activeRegions.map((item, i) => `
        <div class="legend-item">
          <div style="width:30px;height:30px;border-radius:8px;background:${item.bg};display:flex;align-items:center;justify-content:center;flex-shrink:0">
            <div style="width:28px;height:28px;display:flex;align-items:center;justify-content:center">${ITEM_SVGS[i]}</div>
          </div>
          <div style="line-height:1.2">
            <div style="font-size:10px;font-weight:700;color:#8c7c6e">${item.color}</div>
            <div style="font-size:12px;font-weight:900">${item.name}</div>
          </div>
        </div>
      `).join('');
    }

    const bindClick = (id, fn) => {
      const el = document.getElementById(id);
      if (el) el.onclick = fn;
    };

    bindClick('btn-diff', openDiffModal);
    bindClick('diff-close', closeDiffModal);
    document.querySelectorAll('.diff-option').forEach((btn) => {
      btn.onclick = () => switchDifficulty(btn.dataset.diff);
    });

    bindClick('btn-menu', openMenu);
    bindClick('menu-close', closeMenu);
    bindClick('menu-new', () => {
      closeMenu();
      initNewGame();
      const cfg = DIFFICULTIES[currentDiffKey];
      showToast(`新しい${cfg.label}盤面を生成しました`);
    });
    bindClick('menu-reset', () => {
      closeMenu();
      resetBoard();
      startTimer();
      showToast('現在の盤面をやり直します');
    });
    bindClick('menu-help', openHelp);
    bindClick('close-help', closeHelp);

    if (diffModalEl) {
      diffModalEl.addEventListener('click', (e) => {
        if (e.target === diffModalEl) closeDiffModal();
      });
    }
    if (menuModalEl) {
      menuModalEl.addEventListener('click', (e) => {
        if (e.target === menuModalEl) closeMenu();
      });
    }
    if (helpModalEl) {
      helpModalEl.addEventListener('click', (e) => {
        if (e.target === helpModalEl) closeHelp();
      });
    }

    bindClick('btn-hint', requestHint);
    bindClick('btn-close-hint', hideHint);
    bindClick('btn-undo', undo);
    bindClick('btn-clear', () => {
      resetBoard();
      showToast('盤面をリセットしました');
    });
    bindClick('btn-retry', () => {
      resetBoard();
      startTimer();
    });
    bindClick('btn-next', () => {
      initNewGame();
      const cfg = DIFFICULTIES[currentDiffKey];
      showToast(`新しい${cfg.label}盤面を生成しました`);
    });

    if (typeof ResizeObserver === 'function' && stageEl) {
      try {
        const ro = new ResizeObserver(() => {
          safeDrawBoard();
        });
        ro.observe(stageEl);
      } catch (_) {}
    }

    window.addEventListener('resize', safeDrawBoard);
    window.addEventListener('orientationchange', () => setTimeout(safeDrawBoard, 120));
    window.addEventListener('load', () => {
      safeDrawBoard();
      requestAnimationFrame(safeDrawBoard);
    });

    function bootstrapApp() {
      try {
        initNewGame();
      } catch (_) {
        currentDiffKey = 'easy';
        SIZE = 8;
        applyDifficultyUI();
        regionGrid = createFallbackPuzzle(DIFFICULTIES.easy);
        resetBoard();
        startTimer();
      }
      requestAnimationFrame(() => {
        safeDrawBoard();
        setTimeout(safeDrawBoard, 60);
      });
    }

    bootstrapApp();
  </script>
</body>
</html>
