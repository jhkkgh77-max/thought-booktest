[index.html](https://github.com/user-attachments/files/35930951/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>생각을 대신해주는 책 - 테스트 버전 (블로그 위젯용)</title>
<style>
  :root {
    --bg-gradient: linear-gradient(135deg, #fdfbfb 0%, #ebedee 100%);
    --text-color: #2c2825;
    --sub-text: #6e655f;
    --accent-color: #8c6239;
    --accent-light: rgba(140, 98, 57, 0.12);
    --card-bg: rgba(255, 255, 255, 0.9);
    --book-cover: #4a3525;
    --book-spine: #332216;
    --page-bg: #fcf9f2;
    --page-border: #e5dccb;
    --shadow-color: rgba(44, 40, 37, 0.16);
  }

  /* 오전 테마 (06:00 ~ 11:59) */
  body.theme-morning {
    --bg-gradient: linear-gradient(135deg, #fff1eb 0%, #ace0f9 100%);
    --text-color: #2a363b;
    --sub-text: #596e79;
    --accent-color: #d97724;
    --accent-light: rgba(217, 119, 36, 0.14);
    --card-bg: rgba(255, 255, 255, 0.9);
    --book-cover: #8c5332;
    --book-spine: #63371e;
    --page-bg: #fffdf9;
    --page-border: #f0e4d4;
    --shadow-color: rgba(89, 110, 121, 0.2);
  }

  /* 오후 테마 (12:00 ~ 17:59) */
  body.theme-afternoon {
    --bg-gradient: linear-gradient(135deg, #f6d365 0%, #fda085 100%);
    --text-color: #3b2a1e;
    --sub-text: #6b5240;
    --accent-color: #c84b31;
    --accent-light: rgba(200, 75, 49, 0.14);
    --card-bg: rgba(255, 252, 247, 0.92);
    --book-cover: #6e352c;
    --book-spine: #4a211b;
    --page-bg: #fffcf5;
    --page-border: #eddcc4;
    --shadow-color: rgba(107, 82, 64, 0.22);
  }

  /* 저녁/밤 테마 (18:00 ~ 05:59) */
  body.theme-evening {
    --bg-gradient: linear-gradient(135deg, #0f2027 0%, #203a43 50%, #2c5364 100%);
    --text-color: #f4f1ea;
    --sub-text: #b8c4cc;
    --accent-color: #f0c987;
    --accent-light: rgba(240, 201, 135, 0.16);
    --card-bg: rgba(25, 39, 48, 0.9);
    --book-cover: #232946;
    --book-spine: #121629;
    --page-bg: #2a2d3d;
    --page-border: #3f445c;
    --shadow-color: rgba(0, 0, 0, 0.42);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }
  html, body {
    width: 100%;
    overflow-x: hidden;
  }
  body {
    font-family: 'Apple SD Gothic Neo', 'Malgun Gothic', '맑은 고딕', -apple-system, BlinkMacSystemFont, sans-serif;
    background: var(--bg-gradient);
    color: var(--text-color);
    min-height: 100vh;
    transition: background 0.8s ease, color 0.5s ease;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 12px 10px;
  }

  /* 블로그 위젯 래퍼 (본문 폭 500px 최적화) */
  .widget-shell {
    width: 100%;
    max-width: 500px;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  /* 상단 헤더 및 상태바 */
  .top-bar {
    width: 100%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 6px;
    margin-bottom: 8px;
  }

  .title-area {
    display: flex;
    align-items: center;
    gap: 6px;
  }

  .app-title {
    font-family: 'Batang', '바탕', 'Noto Serif KR', Georgia, serif;
    font-size: 1.12rem;
    font-weight: 700;
  }

  .version-badge {
    font-size: 0.68rem;
    padding: 2px 7px;
    border-radius: 10px;
    font-weight: 700;
    background: var(--accent-color);
    color: #fff;
  }
  body.theme-evening .version-badge { color: #1a1f2c; }
  .version-badge.test-badge {
    background: #e74c3c;
    color: #fff !important;
  }

  .status-pills {
    display: flex;
    gap: 5px;
    align-items: center;
  }

  .pill {
    background: var(--card-bg);
    border: 1px solid var(--page-border);
    padding: 5px 10px;
    border-radius: 18px;
    font-size: 0.78rem;
    font-weight: 600;
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 4px;
    box-shadow: 0 2px 6px var(--shadow-color);
    transition: transform 0.15s ease;
    color: var(--text-color);
  }
  .pill:hover { transform: translateY(-1px); }

  /* 테스트 전용 컨트롤 패널 */
  .test-panel {
    width: 100%;
    background: rgba(20, 20, 25, 0.9);
    color: #fff;
    border: 1px dashed #f0c987;
    border-radius: 12px;
    padding: 9px 10px;
    margin-bottom: 8px;
    font-size: 0.75rem;
  }
  .test-panel-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 6px;
    color: #f0c987;
    font-weight: 700;
  }
  .test-btn-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
  }
  .test-btn {
    background: #2f3542;
    color: #fff;
    border: 1px solid #57606f;
    padding: 4px 8px;
    border-radius: 7px;
    font-size: 0.72rem;
    cursor: pointer;
  }
  .test-btn:hover { background: #f0c987; color: #1e272e; font-weight: 700; }

  /* 시간대 및 챕터 선택 바 */
  .sub-header {
    width: 100%;
    background: var(--card-bg);
    border-radius: 14px;
    padding: 9px 12px;
    margin-bottom: 10px;
    box-shadow: 0 3px 12px var(--shadow-color);
    display: flex;
    flex-direction: column;
    gap: 7px;
  }

  .time-info-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 0.8rem;
  }

  .time-badge {
    font-weight: 700;
    color: var(--accent-color);
  }

  .chapter-selector {
    display: flex;
    gap: 5px;
    overflow-x: auto;
    padding-bottom: 3px;
  }
  .chapter-selector::-webkit-scrollbar { height: 3px; }
  .chapter-selector::-webkit-scrollbar-thumb { background: var(--accent-color); border-radius: 4px; }

  .chap-btn {
    flex: 0 0 auto;
    padding: 5px 9px;
    border-radius: 9px;
    border: 1px solid var(--page-border);
    background: transparent;
    color: var(--text-color);
    font-size: 0.74rem;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
  }
  .chap-btn.active {
    background: var(--accent-color);
    color: #fff;
    border-color: var(--accent-color);
  }
  body.theme-evening .chap-btn.active { color: #1a1f2c; }
  .chap-btn.locked {
    opacity: 0.48;
    cursor: not-allowed;
  }

  /* 3D 책 컨테이너 (위젯 컴팩트 비율) */
  .book-stage {
    width: 100%;
    max-width: 440px;
    height: 295px;
    perspective: 1400px;
    margin: 2px 0 10px 0;
    position: relative;
  }

  .book-3d {
    width: 100%;
    height: 100%;
    position: relative;
    transform-style: preserve-3d;
    border-radius: 10px 16px 16px 10px;
    box-shadow: -6px 10px 22px var(--shadow-color), inset 10px 0 14px rgba(0,0,0,0.12);
    background: var(--page-bg);
    border: 2px solid var(--book-cover);
    border-left: 14px solid var(--book-spine);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 16px 18px;
    transition: transform 0.6s cubic-bezier(0.25, 0.8, 0.25, 1), background 0.5s ease;
  }

  .book-3d.flipping {
    animation: pageFlip3D 0.65s ease-in-out;
  }

  @keyframes pageFlip3D {
    0% { transform: rotateY(0deg) scale(1); }
    45% { transform: rotateY(-24deg) scale(0.97); box-shadow: -18px 16px 30px var(--shadow-color); }
    100% { transform: rotateY(0deg) scale(1); }
  }

  .page-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-bottom: 1px dashed var(--page-border);
    padding-bottom: 7px;
    font-size: 0.76rem;
    color: var(--sub-text);
  }

  .rarity-tag {
    padding: 2px 8px;
    border-radius: 7px;
    font-weight: 700;
    font-size: 0.7rem;
  }
  .rarity-common { background: #e0e0e0; color: #424242; }
  .rarity-rare { background: #bbdefb; color: #0d47a1; }
  .rarity-legend { background: #ffe082; color: #e65100; }
  .rarity-myth { background: #e1bee7; color: #4a148c; }
  .rarity-counsel { background: #ffccbc; color: #bf360c; }

  .page-content {
    flex: 1;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 8px 4px;
    overflow-y: auto;
  }

  .quote-intro {
    font-size: 0.8rem;
    color: var(--sub-text);
    margin-bottom: 8px;
    word-break: keep-all;
  }

  .quote-main {
    font-family: 'Batang', '바탕', 'Noto Serif KR', Georgia, serif;
    font-size: 1.08rem;
    line-height: 1.58;
    font-weight: 700;
    word-break: keep-all;
    margin-bottom: 10px;
  }

  .quote-sub {
    font-size: 0.78rem;
    color: var(--accent-color);
    background: var(--accent-light);
    padding: 5px 10px;
    border-radius: 9px;
    word-break: keep-all;
  }

  .page-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-top: 1px dashed var(--page-border);
    padding-top: 7px;
    font-size: 0.74rem;
    color: var(--sub-text);
  }

  /* 액션 버튼 영역 */
  .action-area {
    width: 100%;
    max-width: 440px;
    display: flex;
    flex-direction: column;
    gap: 7px;
    margin-bottom: 10px;
  }

  .history-nav-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 6px;
  }

  .nav-page-btn {
    flex: 1;
    padding: 7px 10px;
    border-radius: 10px;
    border: 1px solid var(--page-border);
    background: var(--card-bg);
    color: var(--text-color);
    font-size: 0.8rem;
    font-weight: 600;
    cursor: pointer;
    box-shadow: 0 2px 6px var(--shadow-color);
    transition: transform 0.15s ease, opacity 0.2s;
  }
  .nav-page-btn:hover:not(:disabled) { transform: translateY(-1px); }
  .nav-page-btn:disabled { opacity: 0.42; cursor: not-allowed; }

  .history-indicator {
    font-size: 0.76rem;
    font-weight: 600;
    color: var(--sub-text);
    padding: 0 4px;
    white-space: nowrap;
  }

  .primary-btn {
    width: 100%;
    padding: 12px;
    border-radius: 12px;
    border: none;
    background: var(--accent-color);
    color: #fff;
    font-size: 0.95rem;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 3px 10px var(--shadow-color);
    transition: transform 0.15s ease, opacity 0.2s;
  }
  body.theme-evening .primary-btn { color: #1a1f2c; }
  .primary-btn:hover { transform: translateY(-1px); }
  .primary-btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }

  .reset-banner {
    background: var(--card-bg);
    border: 1.5px solid var(--accent-color);
    border-radius: 12px;
    padding: 9px 12px;
    display: none;
    justify-content: space-between;
    align-items: center;
    gap: 8px;
  }
  .reset-banner.show { display: flex; }

  .reset-btn {
    background: var(--accent-color);
    color: #fff;
    border: none;
    padding: 7px 11px;
    border-radius: 9px;
    font-weight: 700;
    font-size: 0.78rem;
    cursor: pointer;
    white-space: nowrap;
  }
  body.theme-evening .reset-btn { color: #1a1f2c; }

  /* 하단 펫 & 네비게이션 카드 */
  .bottom-dock {
    width: 100%;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 8px;
  }

  .dock-card {
    background: var(--card-bg);
    border-radius: 12px;
    padding: 9px 11px;
    box-shadow: 0 3px 10px var(--shadow-color);
    cursor: pointer;
    display: flex;
    align-items: center;
    gap: 8px;
    transition: transform 0.15s;
  }
  .dock-card:hover { transform: translateY(-1px); }

  .pet-avatar {
    font-size: 1.7rem;
    background: var(--accent-light);
    width: 40px;
    height: 40px;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
    flex-shrink: 0;
  }
  .pet-acc {
    position: absolute;
    top: -5px;
    right: -4px;
    font-size: 0.95rem;
  }

  /* 모달 공통 */
  .modal-overlay {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,0.55);
    display: none;
    justify-content: center;
    align-items: center;
    padding: 12px;
    z-index: 100;
  }
  .modal-overlay.open { display: flex; }

  .modal-box {
    background: var(--page-bg);
    color: var(--text-color);
    width: 100%;
    max-width: 440px;
    max-height: 86vh;
    border-radius: 16px;
    padding: 16px;
    overflow-y: auto;
    box-shadow: 0 10px 28px rgba(0,0,0,0.35);
  }

  .modal-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
    border-bottom: 1px solid var(--page-border);
    padding-bottom: 8px;
  }
  .close-btn {
    background: none;
    border: none;
    font-size: 1.2rem;
    cursor: pointer;
    color: var(--text-color);
  }

  .tab-row {
    display: flex;
    gap: 6px;
    margin-bottom: 10px;
  }
  .tab-btn {
    flex: 1;
    padding: 7px;
    border-radius: 9px;
    border: 1px solid var(--page-border);
    background: transparent;
    color: var(--text-color);
    font-weight: 600;
    font-size: 0.78rem;
    cursor: pointer;
  }
  .tab-btn.active {
    background: var(--accent-color);
    color: #fff;
  }
  body.theme-evening .tab-btn.active { color: #1a1f2c; }

  .list-item {
    border: 1px solid var(--page-border);
    border-radius: 10px;
    padding: 9px 11px;
    margin-bottom: 7px;
    font-size: 0.82rem;
  }

  .progress-bar-bg {
    width: 100%;
    height: 7px;
    background: var(--page-border);
    border-radius: 5px;
    overflow: hidden;
    margin-top: 5px;
  }
  .progress-bar-fill {
    height: 100%;
    background: var(--accent-color);
    transition: width 0.3s ease;
  }

  .counsel-input {
    width: 100%;
    padding: 10px;
    border-radius: 10px;
    border: 1px solid var(--page-border);
    background: var(--card-bg);
    color: var(--text-color);
    font-size: 0.86rem;
    margin-bottom: 9px;
  }

  .acc-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 7px;
    margin-top: 8px;
  }
  .acc-item {
    border: 1px solid var(--page-border);
    border-radius: 10px;
    padding: 8px;
    text-align: center;
    cursor: pointer;
    font-size: 0.76rem;
  }
  .acc-item.selected {
    border: 2px solid var(--accent-color);
    background: var(--accent-light);
    font-weight: 700;
  }

  .toast {
    position: fixed;
    bottom: 18px;
    left: 50%;
    transform: translateX(-50%);
    background: rgba(25, 25, 30, 0.92);
    color: #fff;
    padding: 8px 15px;
    border-radius: 20px;
    font-size: 0.8rem;
    font-weight: 600;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s;
    z-index: 200;
    white-space: nowrap;
  }
  .toast.show { opacity: 1; }
</style>
</head>
<body class="theme-morning">
<div class="widget-shell">

  <!-- 상단 타이틀 & 상태바 -->
  <div class="top-bar">
    <div class="title-area">
      <span class="app-title">📖 생각을 대신해주는 책</span>
      <span class="version-badge test-badge">TEST</span>
    </div>
    <div class="status-pills">
      <button class="pill" onclick="openModal('inkModal')">💧 잉크 <span id="inkCount">3</span></button>
      <button class="pill" onclick="openModal('dexModal')">📚 도감 (<span id="dexCount">0</span>)</button>
    </div>
  </div>

  <!-- 테스트 버전 전용 시뮬레이션 패널 -->
  <div class="test-panel">
    <div class="test-panel-header">
      <span>🧪 테스트 전용 시뮬레이션 컨트롤</span>
      <span style="font-size:0.7rem; color:#ccc;">전체 기능 즉시 테스트</span>
    </div>
    <div class="test-btn-grid">
      <button class="test-btn" onclick="testSetTime('morning')">🌅 오전 테마</button>
      <button class="test-btn" onclick="testSetTime('afternoon')">☀️ 오후 테마</button>
      <button class="test-btn" onclick="testSetTime('evening')">🌙 저녁 테마</button>
      <button class="test-btn" onclick="testSetTime(null)">⏱️ 자동 시간</button>
      <button class="test-btn" onclick="testUnlockAll()">🔓 10장·상담소 해금</button>
      <button class="test-btn" onclick="testAddInk()">💧 잉크 +5</button>
      <button class="test-btn" onclick="testResetAllData()">🗑️ 데이터 초기화</button>
    </div>
  </div>

  <!-- 시간대 및 챕터 선택 -->
  <div class="sub-header">
    <div class="time-info-row">
      <span class="time-badge" id="timeSlotLabel">🌅 오전의 책장 (06:00~11:59)</span>
      <span id="dayProgressLabel">해금: 1일차 / 10일</span>
    </div>
    <div class="chapter-selector" id="chapterList"></div>
  </div>

  <!-- 3D 책 영역 -->
  <div class="book-stage">
    <div class="book-3d" id="book3d">
      <div class="page-top">
        <span id="pageChapterLabel">제1장 · 시작의 틈</span>
        <span class="rarity-tag rarity-common" id="pageRarity">일반 · #0000</span>
      </div>
      <div class="page-content">
        <div class="quote-intro" id="quoteIntro">오늘의 페이지를 펼쳐보세요</div>
        <div class="quote-main" id="quoteMain">머릿속이 복잡할 땐 책장을 한 장 넘겨보세요. 책이 대신 답을 골라드립니다.</div>
        <div class="quote-sub" id="quoteSub">💡 오전·오후·저녁마다 책의 분위기와 조언이 바뀝니다.</div>
      </div>
      <div class="page-bottom">
        <span id="remainingFlipsLabel">남은 책장 넘기기: 3 / 3회</span>
        <span id="slotBonusStatus">출석 보너스 대기중</span>
      </div>
    </div>
  </div>

  <!-- 책 넘기기 & 이전/다음 글 보기 & 잉크 리셋 배너 -->
  <div class="action-area">
    <div class="history-nav-row">
      <button class="nav-page-btn" id="prevPageBtn" onclick="viewPrevPage()" disabled>◀ 이전 글</button>
      <span class="history-indicator" id="historyIndicator">표지 (0 / 0)</span>
      <button class="nav-page-btn" id="nextPageBtn" onclick="viewNextPage()" disabled>다음 글 ▶</button>
    </div>

    <button class="primary-btn" id="flipBtn" onclick="flipPage()">📖 책장 넘기기 (남은 횟수 3회)</button>
    <div class="reset-banner" id="resetBanner">
      <div style="font-size: 0.78rem;">
        <strong>이 시간대 횟수를 모두 썼어요!</strong><br>
        <span style="color: var(--sub-text);">잉크 1개로 3회 추가 리셋할 수 있습니다.</span>
      </div>
      <button class="reset-btn" onclick="useInkToReset()">💧 1개 소모 → 3회 리셋</button>
    </div>
  </div>

  <!-- 하단 펫 & 아무말 대잔치 상담소 -->
  <div class="bottom-dock">
    <div class="dock-card" onclick="openModal('petModal')">
      <div class="pet-avatar">
        <span id="petBaseIcon">🦉</span>
        <span class="pet-acc" id="petAccIcon"></span>
      </div>
      <div>
        <div style="font-weight:700; font-size:0.84rem;">책방 지기 펫</div>
        <div style="font-size:0.72rem; color:var(--sub-text);" id="petStatusText">터치해서 꾸미기</div>
      </div>
    </div>

    <div class="dock-card" onclick="openCounseling()">
      <div class="pet-avatar">🤪</div>
      <div>
        <div style="font-weight:700; font-size:0.84rem;">아무말 상담소</div>
        <div style="font-size:0.72rem; color:var(--sub-text);" id="counselStatusText">6장 해금 시 오픈</div>
      </div>
    </div>
  </div>

</div>

  <!-- 모달 1: 잉크 충전 (출석 체크만 유지) -->
  <div class="modal-overlay" id="inkModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>💧 마법의 잉크병</h3>
        <button class="close-btn" onclick="closeModal('inkModal')">✕</button>
      </div>
      <p style="font-size:0.84rem; margin-bottom:10px;">
        현재 보유 잉크: <strong id="modalInkCount" style="color:var(--accent-color);">3</strong>개
      </p>
      <div class="list-item">
        <strong>오늘의 잉크병 닦기 (일일 무료 출석 체크)</strong>
        <p style="font-size:0.76rem; color:var(--sub-text); margin:4px 0 8px;">하루 한 번 출석 체크로 잉크병을 닦아 잉크 1개를 얻습니다.</p>
        <button class="reset-btn" id="dailyInkBtn" style="width:100%;" onclick="claimDailyInk()">✨ 출석 체크하고 +1💧 받기</button>
      </div>
      <div class="list-item" style="font-size:0.76rem; color:var(--sub-text);">
        💡 <strong>추가 획득 팁:</strong> 오전·오후·저녁 첫 책장 넘기기(+1💧), 문장 10개 수집마다 보너스(+2💧)가 자동 지급됩니다!
      </div>
    </div>
  </div>

  <!-- 모달 2: 문장 도감 & 챕터별 1,200개 수집률 -->
  <div class="modal-overlay" id="dexModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>📚 수집한 문장 도감</h3>
        <button class="close-btn" onclick="closeModal('dexModal')">✕</button>
      </div>
      <div class="tab-row">
        <button class="tab-btn active" id="tabRecent" onclick="switchDexTab('recent')">최근 수집 문장</button>
        <button class="tab-btn" id="tabStats" onclick="switchDexTab('stats')">챕터별 수집률 (각 1,200개)</button>
      </div>
      <div id="dexContent"></div>
    </div>
  </div>

  <!-- 모달 3: 펫 꾸미기 -->
  <div class="modal-overlay" id="petModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🦉 책방 지기 펫 꾸미기</h3>
        <button class="close-btn" onclick="closeModal('petModal')">✕</button>
      </div>
      <div style="text-align:center; padding:12px; background:var(--accent-light); border-radius:12px; margin-bottom:10px;">
        <div style="font-size:2.6rem; position:relative; display:inline-block;">
          <span id="modalPetBase">🦉</span>
          <span id="modalPetAcc" style="position:absolute; top:-7px; right:-9px; font-size:1.3rem;"></span>
        </div>
        <div style="font-weight:700; font-size:0.86rem; margin-top:4px;" id="petMoodLine">"오늘도 좋은 문장을 찾아볼까요?"</div>
      </div>
      <div style="font-size:0.8rem; font-weight:700;">펫 친구 선택</div>
      <div class="acc-grid" id="petTypeGrid"></div>
      <div style="font-size:0.8rem; font-weight:700; margin-top:10px;">액세서리 장착</div>
      <div class="acc-grid" id="petAccGrid"></div>
    </div>
  </div>

  <!-- 모달 4: 아무말 대잔치 상담소 (6장 해금) -->
  <div class="modal-overlay" id="counselModal">
    <div class="modal-box">
      <div class="modal-header">
        <h3>🤪 아무말 대잔치 상담소</h3>
        <button class="close-btn" onclick="closeModal('counselModal')">✕</button>
      </div>
      <p style="font-size:0.8rem; color:var(--sub-text); margin-bottom:9px;">
        제6장 해금 기념 비밀 코너! 고민을 적으면 <strong>책장 안 페이지</strong>에 엉뚱하지만 속 시원한 해답이 펼쳐집니다.
      </p>
      <input type="text" class="counsel-input" id="counselQuestion" placeholder="예: 오늘 야식 치킨 먹을까 말까? / 퇴사할까?" />
      <button class="primary-btn" onclick="askCounselor()">🎲 아무말 처방받기</button>
    </div>
  </div>

  <div class="toast" id="toast"></div>

<script>
  const IS_TEST_MODE = true;
  const STORAGE_KEY = IS_TEST_MODE ? 'thought_book_widget_test_v1' : 'thought_book_widget_prod_v1';

  // 10개 챕터 메타데이터 (각 챕터별 10 도입부 x 12 핵심문장 x 10 처방 = 1,200개 고유 문장)
  const CHAPTERS = [
    {
      id: 1, title: "시작의 틈", day: 1,
      intros: ["아침 햇살이 스며드는 첫 장에서", "망설임이 멈추는 자리에서", "작은 숨을 고른 직후에", "아무것도 정해지지 않은 백지 위에서", "첫 발자국을 떼기 직전에", "조용한 책상 모서리에서", "새로운 하루의 문턱에서", "가벼운 호기심이 일렁일 때", "생각의 실타래가 풀리는 순간", "오늘의 첫 페이지를 열자마자"],
      cores: [
        "완벽한 타이밍은 오지 않습니다. 지금 시작하는 편이 가장 빠릅니다.",
        "거창한 계획 대신 딱 5분만 움직여 보세요. 관성이 나머지를 해결합니다.",
        "망설이는 시간조차 이미 당신의 이야기가 시작되었다는 증거입니다.",
        "작게 시작한 일이 결국 가장 단단한 뿌리를 내립니다.",
        "오늘 내린 가벼운 결정 하나가 내일의 큰 방향을 바꿉니다.",
        "준비가 덜 되었다고 느껴질 때가 바로 출발하기 가장 좋은 때입니다.",
        "첫 단추는 조금 삐뚤어져도 괜찮습니다. 끝까지 잠그는 것이 중요합니다.",
        "생각을 줄이고 손을 먼저 움직이면 걱정은 자연스레 뒤처집니다.",
        "지금 눈앞에 보이는 가장 작은 일 하나만 먼저 끝내보세요.",
        "시작의 두려움은 막상 문을 열고 들어서면 절반으로 줄어듭니다.",
        "오늘의 작은 시도는 실패해도 경험이 되고, 성공하면 길이 됩니다.",
        "누군가의 허락을 기다리지 마세요. 당신의 페이지입니다."
      ],
      subs: ["처방: 지금 당장 1분 안에 할 수 있는 일 1개 실행하기", "처방: 고민 메모장을 덮고 물 한 잔 마시기", "처방: 오늘 할 일 목록에서 가장 쉬운 것부터 지우기", "처방: 결과보다 '일단 해봄'에 점수 100점 주기", "처방: 기지개를 크게 켜고 첫 줄 적어보기", "처방: 3초 세고 바로 행동으로 옮기기", "처방: 어제의 미련은 어제 페이지에 두고 오기", "처방: 작은 성공 하나를 스스로 칭찬해 주기", "처방: 스마트폰을 10분만 내려놓고 집중하기", "처방: 가벼운 마음으로 첫 클릭 누르기"]
    },
    {
      id: 2, title: "우연의 나침반", day: 2,
      intros: ["바람의 방향이 바뀌는 길목에서", "예상치 못한 갈림길 앞에서", "우연이 필연처럼 다가오는 순간", "발길이 닿는 곳을 따라가다 보면", "익숙한 길을 살짝 벗어났을 때", "동전 던지기의 결과를 기다리며", "스쳐 지나가는 풍경 속에서", "마음이 살짝 기우는 쪽을 향해", "계획표 밖의 여백에서", "오늘 마주친 작은 신호 속에서"],
      cores: [
        "어느 쪽을 골라도 결국 당신만의 재미있는 에피소드가 됩니다.",
        "정답을 찾으려 애쓰지 마세요. 선택한 길을 정답으로 만들면 됩니다.",
        "가끔은 평소와 다른 골목으로 걸어갈 때 뜻밖의 행운을 만납니다.",
        "마음이 1%라도 더 끌리는 쪽이 지금 당신에게 필요한 방향입니다.",
        "우연한 마주침 속에 오랫동안 찾던 힌트가 숨어 있습니다.",
        "계획대로 되지 않는 날이야말로 진짜 모험이 시작되는 날입니다.",
        "고민이 길어질 땐 가장 먼저 떠올랐던 직감을 믿어보세요.",
        "지도가 없는 길에서도 당신의 감각은 늘 북쪽을 가리키고 있습니다.",
        "사소한 호기심을 따라가다 보면 생각지도 못한 선물을 받게 됩니다.",
        "선택하지 않은 길에 대한 미련은 다음 여행을 위해 남겨두세요.",
        "오늘의 우연은 미래의 당신이 보낸 작은 힌트일지도 모릅니다.",
        "복잡한 계산기를 끄고 마음이 시키는 쪽으로 한 걸음 내디뎌 보세요."
      ],
      subs: ["처방: 평소와 다른 메뉴나 길 선택해 보기", "처방: 첫 느낌 그대로 5초 안에 결정하기", "처방: 오늘 마주친 기분 좋은 우연 하나 기억하기", "처방: 두 가지 선택지 중 더 설레는 쪽 고르기", "처방: 가벼운 산책으로 머릿속 환기하기", "처방: 오랜만에 연락하고 싶던 사람에게 안부 묻기", "처방: 오늘 하루만큼은 계획표 없이 흘러가 보기", "처방: 눈앞에 보이는 숫자나 단어에서 힌트 얻기", "처방: 직감을 믿고 밀고 나가기", "처방: 선택 후에는 뒤돌아보지 않기"]
    },
    {
      id: 3, title: "느림의 미학", day: 3,
      intros: ["서두르는 발걸음을 잠시 멈추고", "구름이 흘러가는 속도에 맞춰", "깊은 호흡이 가슴을 채울 때", "바쁜 시계바늘을 잠시 잊은 채", "창밖의 햇살이 길게 늘어질 즈음", "마음의 속도를 한 칸 늦추면", "고요한 찻잔의 온기를 느끼며", "조급함이 썰물처럼 빠져나간 자리에", "잠시 멈춤 버튼을 누른 순간", "여백이 주는 편안함 속에서"],
      cores: [
        "남들보다 조금 늦어도 괜찮습니다. 당신만의 계절이 따로 있습니다.",
        "빨리 가는 것보다 지치지 않고 오래 즐기는 것이 훨씬 값집니다.",
        "잠시 멈춰 서서 숨을 고르는 시간은 후퇴가 아니라 도약의 준비입니다.",
        "조급함은 시야를 좁히지만, 여유는 보이지 않던 길을 열어줍니다.",
        "오늘 다 끝내지 못한 일은 내일의 당신에게 믿고 맡겨두세요.",
        "꽃마다 피어나는 시기가 다르듯, 당신의 속도도 충분히 아름답습니다.",
        "바쁘게 달리는 것만큼 잘 쉬어주는 것도 중요한 실력입니다.",
        "잠깐의 멍때리기가 복잡한 머릿속을 가장 깨끗하게 정리해 줍니다.",
        "완벽하게 해내려 애쓰기보다 오늘 하루 무사히 보낸 나를 다독여 주세요.",
        "천천히 걸어야만 비로소 눈에 들어오는 풍경들이 있습니다.",
        "숨 가쁘게 달려온 당신에게 오늘은 쉼표 하나를 선물해도 좋습니다.",
        "속도를 줄이면 마음의 소리가 훨씬 또렷하게 들리기 시작합니다."
      ],
      subs: ["처방: 따뜻한 차나 음료 한 잔 천천히 마시기", "처방: 5분 동안 아무것도 하지 않고 창밖 바라보기", "처방: 오늘 할 일 중 하나를 과감히 내일로 미루기", "처방: 어깨의 힘을 빼고 심호흡 세 번 하기", "처방: 좋아하는 음악 한 곡 끝까지 감상하기", "처방: 나 자신에게 '수고했어'라고 말해주기", "처방: 식사 시간을 평소보다 10분 여유롭게 갖기", "처방: 알람 끄고 온전한 휴식 취하기", "처방: 급하지 않은 연락은 나중에 답장하기", "처방: 오늘 하루만큼은 나에게 관대해지기"]
    },
    {
      id: 4, title: "감정의 연금술", day: 4,
      intros: ["마음속 파도가 잔잔해질 무렵", "무거운 감정을 종이 위에 내려놓으면", "흐린 하늘 뒤편의 빛을 떠올리며", "스스로를 다독이는 따뜻한 밤에", "복잡한 기분이 가라앉는 순간", "솔직한 마음을 마주한 자리에서", "작은 서운함이 녹아내릴 때", "마음의 온도를 1도 높이는 시간", "지나간 감정에 작별을 고하며", "내 안의 단단한 중심을 찾아서"],
      cores: [
        "불안하다는 건 그만큼 당신이 이 일을 진심으로 대하고 있다는 뜻입니다.",
        "모든 사람에게 좋은 사람이 되려 하지 마세요. 당신의 마음이 먼저입니다.",
        "오늘 느낀 아쉬움은 내일 더 단단해지기 위한 밑거름이 됩니다.",
        "감정은 날씨와 같아서, 비가 내린 뒤에는 반드시 맑은 하늘이 찾아옵니다.",
        "스스로를 너무 엄격하게 채점하지 마세요. 당신은 이미 충분히 잘하고 있습니다.",
        "타인의 시선이라는 무거운 외투를 벗으면 훨씬 가볍게 걸을 수 있습니다.",
        "마음이 지칠 땐 억지로 긍정하려 하기보다 그저 '지금 좀 힘들구나' 인정해 주세요.",
        "당신을 웃게 만드는 사소한 것들을 곁에 더 많이 두세요.",
        "상처받지 않으려 문을 닫기보다, 스스로를 지킬 줄 아는 단단함을 기르세요.",
        "오늘의 기분이 당신 인생 전체의 성적표는 아닙니다.",
        "고마운 일 세 가지만 떠올려도 마음의 무게가 한결 가벼워집니다.",
        "당신은 누군가의 기준에 맞추기 위해 태어난 존재가 아닙니다."
      ],
      subs: ["처방: 지금 기분을 딱 한 단어로 적어보기", "처방: 오늘 고마웠던 작은 일 1가지 떠올리기", "처방: 나를 기분 좋게 만드는 간식이나 소품 챙기기", "처방: 불편한 생각은 휴지통에 버리는 상상하기", "처방: 거울을 보고 가볍게 미소 지어보기", "처방: 좋아하는 영상이나 짤 보며 크게 웃기", "처방: 내 편이 되어주는 따뜻한 문장 하나 저장하기", "처방: 스마트폰 방해금지 모드 켜고 나만의 시간 갖기", "처방: 오늘 잘 버텨낸 나에게 작은 보상 주기", "처방: 마음속 걱정을 소리 내어 털어놓기"]
    },
    {
      id: 5, title: "관계의 온도", day: 5,
      intros: ["사람과 사람 사이의 적당한 거리에서", "진심이 담긴 짧은 한마디 속에서", "함께 웃던 기억을 떠올리는 순간", "말하지 않아도 전해지는 온기 속에서", "서로의 다름을 이해하는 자리에서", "따뜻한 안부 인사가 오가는 길목에", "혼자만의 시간과 함께하는 시간 사이", "마음의 문을 살짝 열어둘 때", "고마움을 표현하기 좋은 오늘", "인연의 실타래가 반짝이는 순간"],
      cores: [
        "진심은 화려한 말솜씨보다 짧은 안부 한 줄에서 더 크게 느껴집니다.",
        "모든 인연을 억지로 붙잡지 않아도 남을 사람은 결국 곁에 남습니다.",
        "적당한 거리를 유지할 때 관계는 가장 오래, 건강하게 숨을 쉽니다.",
        "오늘 건넨 따뜻한 칭찬 한마디가 누군가의 하루를 구원할 수도 있습니다.",
        "서운함은 쌓아두기보다 부드러운 말로 제때 꺼낼 때 오해가 사라집니다.",
        "나와 다른 생각을 가진 사람 덕분에 내 세상의 넓이가 한 뼘 더 커집니다.",
        "혼자 있는 시간이 편안한 사람만이 누군가와 함께할 때도 행복할 수 있습니다.",
        "고맙다는 말과 미안하다는 말은 아끼지 않을수록 관계가 단단해집니다.",
        "당신을 있는 그대로 존중해 주는 사람들에게 에너지를 쓰세요.",
        "오랜 침묵 끝의 가벼운 연락도 생각보다 훨씬 반갑게 환영받습니다.",
        "타인의 기대에 부응하느라 정작 내 마음을 소외시키지 마세요.",
        "좋은 인연은 억지로 찾기보다 내가 좋은 사람이 될 때 자연스레 찾아옵니다."
      ],
      subs: ["처방: 고마운 사람에게 짧은 메시지 하나 보내기", "처방: 오늘 만나는 사람에게 먼저 밝게 인사하기", "처방: 불필요한 감정 소모를 유발하는 관계에서 한 발 물러서기", "처방: 가족이나 친구의 좋은 점 한 가지 떠올리기", "처방: 대화할 때 상대방의 말 끝까지 들어주기", "처방: 거절이 필요할 땐 정중하지만 분명하게 말하기", "처방: 나 자신과 가장 다정한 대화 나누기", "처방: 함께 있으면 편안한 사람과 약속 잡기", "처방: 오해가 생겼다면 한 템포 쉬고 다시 생각하기", "처방: 오늘 하루 '고마워'라는 말 세 번 사용하기"]
    },
    {
      id: 6, title: "아무말의 지혜 (상담소 해금!)", day: 6,
      intros: ["진지함의 껍질을 벗어던진 자리에서", "엉뚱한 상상이 현실을 비틀 때", "피식 웃음이 터져 나오는 순간", "논리의 울타리를 훌쩍 뛰어넘어", "배꼽 빠지는 통찰이 찾아오는 틈에", "심각한 표정을 풀고 바라본 세상에서", "기발한 헛소리가 명답으로 변할 때", "머리를 비우자마자 떠오른 아이디어로", "유쾌한 반전이 기다리는 페이지에서", "세상에서 가장 가벼운 철학 속에서"],
      cores: [
        "고민이 안 풀릴 땐 일단 맛있는 걸 먹으세요. 배고픈 철학자는 우울할 뿐입니다.",
        "치킨을 먹을까 말까 고민된다면 이미 답은 정해져 있습니다. 후라이드냐 양념이냐만 고르세요.",
        "내일의 내가 알아서 잘할 테니, 오늘의 나는 일단 눕는 것이 이득입니다.",
        "인생은 가까이서 보면 비극이지만 멀리서 보면 시트콤입니다. 팝콘을 준비하세요.",
        "지구가 둥근 이유는 우리가 앞만 보고 달리다 결국 집으로 돌아오게 하려는 배려입니다.",
        "텅장은 잠시 스쳐 지나가는 바람일 뿐, 월급날은 반드시 다시 옵니다.",
        "아무것도 안 하고 싶다면 이미 격렬하게 아무것도 안 하고 있는 중이니 자랑스러워하세요.",
        "다이어트는 원래 내일부터 시작해야 제맛입니다. 오늘은 예행연습일 뿐입니다.",
        "고민의 90%는 쓸데없는 걱정이고, 나머지 10%는 자고 일어나면 해결됩니다.",
        "지금 당장 부자가 되는 법은 없지만, 지금 당장 기분 좋아지는 간식은 근처에 있습니다.",
        "완벽한 사람은 없습니다. 그래서 연필 뒤에도 지우개가 달려 있는 겁니다.",
        "하단의 [아무말 상담소]가 열렸습니다! 지금 바로 엉뚱한 고민을 털어놓아 보세요."
      ],
      subs: ["처방: 하단 '아무말 상담소' 클릭해서 고민 질문하기!", "처방: 진지한 표정 풀고 크게 한 번 웃어보기", "처방: 오늘 야식이나 간식 메뉴 당당하게 결정하기", "처방: 쓸데없는 걱정은 우주로 날려 보내기", "처방: 이불 속에서 5분간 뒹굴거리기", "처방: 친구에게 웃긴 짤 하나 공유하기", "처방: '어떻게든 되겠지!' 외치고 기지개 켜기", "처방: 오늘만큼은 논리 대신 유머를 선택하기", "처방: 가장 엉뚱한 상상 10초 동안 해보기", "처방: 상담소에서 받은 처방대로 오늘 하루 즐기기"]
    },
    {
      id: 7, title: "집중의 불꽃", day: 7,
      intros: ["잡음이 사라진 고요한 몰입 속에서", "눈앞의 목표가 선명해지는 순간", "작은 불씨가 큰 열정으로 번질 때", "손끝에 에너지가 모이는 자리에서", "방해물을 모두 치운 책상 위에서", "시간의 흐름마저 잊어버린 틈에", "단단한 의지가 빛을 발하는 시간", "머릿속 안개가 걷히는 순간", "핵심만을 남기고 덜어낸 자리에", "오늘의 승부수를 던지는 페이지에서"],
      cores: [
        "여러 개를 동시에 하려 하면 지치지만, 딱 하나에만 집중하면 기적이 일어납니다.",
        "지금 이 순간에 쏟아부은 1시간은 흩어진 5시간보다 강력합니다.",
        "방해 요소를 치우는 것만으로도 일의 절반은 이미 끝난 셈입니다.",
        "작은 디테일 하나가 평범한 결과물을 특별한 작품으로 바꿉니다.",
        "열정은 기다린다고 오지 않고, 몰입하기 시작할 때 뒤따라옵니다.",
        "오늘 흘린 땀방울은 절대 배신하지 않고 당신의 실력이 됩니다.",
        "복잡할수록 본질만 남기세요. 지금 가장 중요한 단 하나는 무엇인가요?",
        "끝까지 해내는 힘은 재능이 아니라 포기하지 않는 태도에서 나옵니다.",
        "잠깐의 고비만 넘기면 그다음부터는 놀라울 만큼 수월해집니다.",
        "당신의 집중력은 생각보다 훨씬 날카롭고 강력한 무기입니다.",
        "남과 비교할 시간에 어제의 내 기록을 1%만 넘어서 보세요.",
        "오늘의 몰입이 내일의 자유를 만들어 줍니다."
      ],
      subs: ["처방: 25분 집중 + 5분 휴식 타이머 맞춰보기", "처방: 책상 위 불필요한 물건 3개 치우기", "처방: 가장 중요한 핵심 과제 1순위 먼저 끝내기", "처방: 메신저 알림 30분간 꺼두기", "처방: 목표 달성 후 나에게 줄 보상 미리 정하기", "처방: 할 일의 순서를 1, 2, 3번으로 단순화하기", "처방: 지금 당장 시작해서 10분만 몰입하기", "처방: 완료한 일에 시원하게 체크 표시하기", "처방: 물 한 잔 마시고 자세 바르게 고쳐 앉기", "처방: 오늘 이룬 작은 성취 기록해 두기"]
    },
    {
      id: 8, title: "지혜의 거울", day: 8,
      intros: ["한 걸음 물러서서 바라본 풍경에서", "과거의 경험이 빛을 비추는 자리에", "질문을 바꾸자 답이 보이기 시작할 때", "거울 속 나를 마주 보는 고요한 밤", "실수조차 배움으로 바뀌는 순간", "깊은 사유가 맑은 통찰이 될 때", "다르게 생각하기를 시도한 틈에서", "지혜로운 시선이 머무는 곳에", "오래된 고민의 매듭이 풀리는 순간", "내면의 목소리에 귀 기울일 때"],
      cores: [
        "답이 보이지 않을 땐 질문을 바꿔보세요. '왜 안 될까?' 대신 '어떻게 하면 될까?'로.",
        "실패는 끝이 아니라, 더 나은 방법을 하나 배웠다는 소중한 데이터입니다.",
        "밖에서 찾던 해답의 열쇠는 사실 처음부터 당신의 주머니 속에 있었습니다.",
        "1년 뒤에 돌아봤을 때 지금의 고민이 얼마나 작아 보일지 상상해 보세요.",
        "가진 것에 감사할 줄 아는 사람은 언제 어디서든 풍요롭습니다.",
        "진짜 지혜는 많은 것을 아는 것이 아니라, 무엇을 버려야 할지 아는 것입니다.",
        "불편한 상황은 당신이 한 단계 더 성장할 때가 되었다는 신호입니다.",
        "남의 기준에 맞춘 성공보다 내 마음이 편안한 선택이 진짜 지혜입니다.",
        "말을 줄이고 관찰을 늘리면 보이지 않던 사람들의 진심이 보입니다.",
        "오늘 겪은 시행착오가 훗날 누군가를 돕는 멋진 경험담이 됩니다.",
        "변화를 두려워하지 마세요. 흐르는 물만이 썩지 않고 맑게 빛납니다.",
        "당신은 이미 수많은 고비를 넘겨온 저력 있는 사람입니다."
      ],
      subs: ["처방: 고민의 질문을 긍정형으로 바꿔 적어보기", "처방: 최근 배운 점이나 깨달음 한 줄 메모하기", "처방: 1년 후의 나에게 짧은 응원 편지 쓰기", "처방: 불필요한 물건이나 생각 하나 비워내기", "처방: 평소와 정반대 관점에서 문제 바라보기", "처방: 책이나 좋은 글귀 한 페이지 읽어보기", "처방: 오늘 겪은 실수에서 힌트 하나 찾아내기", "처방: 조용한 시간 속에서 내 마음 상태 점검하기", "처방: 나만의 인생 원칙 한 문장 만들어보기", "처방: 지금 가진 것 중 감사한 3가지 꼽아보기"]
    },
    {
      id: 9, title: "행운의 주파수", day: 9,
      intros: ["기분 좋은 예감이 스치는 아침에", "행운의 신호가 반짝이는 길목에서", "긍정의 파동이 번져가는 순간", "뜻밖의 선물이 도착하기 직전", "웃음소리가 행운을 불러오는 자리에", "맑게 갠 하늘 아래 발걸음을 옮기며", "작은 설렘이 현실이 되는 틈에서", "좋은 기운이 가득 모이는 페이지에", "행운의 네잎클로버를 발견한 듯", "빛나는 하루의 중심에서"],
      cores: [
        "행운은 준비된 사람과 기분 좋게 웃는 사람을 가장 먼저 찾아갑니다.",
        "오늘 당신에게 아주 기분 좋은 뜻밖의 소식이 찾아올 예감이 듭니다.",
        "작은 친절을 베풀면 예상치 못한 곳에서 두 배의 행운으로 돌아옵니다.",
        "'나는 운이 좋은 사람이야'라고 믿는 순간 세상이 당신 편으로 움직입니다.",
        "스쳐 지나가는 작은 기쁨들을 알아보는 눈이 더 큰 행운을 끌어당깁니다.",
        "오늘 마주치는 사소한 우연들이 모두 당신을 돕기 위해 정렬하고 있습니다.",
        "밝은 에너지를 가진 당신 곁에는 늘 좋은 사람과 좋은 기회가 머뭅니다.",
        "망설이던 일이 있다면 오늘 추진해 보세요. 바람이 당신 등 뒤에서 불어줍니다.",
        "작은 감사가 쌓여 거대한 행운의 자석이 됩니다.",
        "오늘 당신이 내딛는 걸음마다 반짝이는 행운의 흔적이 남을 것입니다.",
        "기대하지 않았던 순간에 찾아오는 작은 선물이 오늘 하루를 빛내줍니다.",
        "당신은 충분히 사랑받고 행운을 누릴 자격이 있는 사람입니다."
      ],
      subs: ["처방: 오늘 나에게 일어날 좋은 일 1가지 기대하기", "처방: 주변 사람에게 작은 친절이나 칭찬 건네기", "처방: '나는 운이 좋다!' 속으로 세 번 외치기", "처방: 기분 좋아지는 밝은 색상의 소품 챙기기", "처방: 평소 망설이던 일에 가볍게 도전해 보기", "처방: 오늘 발견한 소소한 행운 도감에 저장하기", "처방: 웃는 얼굴로 거울 속 나에게 인사하기", "처방: 좋아하는 노래를 흥얼거리며 걸어보기", "처방: 감사한 마음을 담아 맛있는 식사 즐기기", "처방: 좋은 예감을 믿고 설레는 하루 보내기"]
    },
    {
      id: 10, title: "생각의 끝과 시작", day: 10,
      intros: ["열 번째 책장을 넘기는 마지막 순간", "긴 여정의 끝에서 새로운 문을 열며", "모든 생각을 내려놓은 고요한 자리", "당신만의 이야기가 완성되는 페이지", "별빛이 쏟아지는 밤의 끝자락에서", "다시 첫 장으로 돌아갈 힘을 얻으며", "온전한 나 자신과 마주한 순간", "책장을 덮어도 이어지는 당신의 길 위에서", "가장 빛나는 오늘을 기념하며", "새로운 내일을 맞이하는 마지막 장에서"],
      cores: [
        "책이 대신해 준 생각들은 결국 당신 안에 이미 있던 빛을 비춰준 것뿐입니다.",
        "열 개의 챕터를 모두 열어낸 당신, 이제 어떤 고민이 와도 스스로 답을 찾을 수 있습니다.",
        "완벽하지 않아도 괜찮습니다. 당신의 삶은 그 자체로 이미 멋진 한 권의 책입니다.",
        "오늘 책장을 덮더라도 당신의 아름다운 이야기는 매일 새롭게 쓰여집니다.",
        "지칠 땐 언제든 다시 이 책을 펼쳐보세요. 이 책방은 늘 당신 편입니다.",
        "당신이 내린 모든 선택이 모여 지금의 빛나는 당신을 만들었습니다.",
        "이제 머릿속 복잡한 생각은 내려놓고, 가슴 뛰는 현실을 마음껏 즐기세요.",
        "끝은 또 다른 시작의 다른 이름입니다. 내일의 첫 페이지를 설렘으로 열어보세요.",
        "세상에서 가장 믿음직한 조언자는 바로 당신 자신의 직감과 용기입니다.",
        "함께해 준 10일간의 시간처럼, 당신의 모든 날들이 따뜻하고 유쾌하길 바랍니다.",
        "이제 책의 도움을 넘어 당신만의 멋진 문장을 세상에 남겨보세요.",
        "오늘도 당신의 모든 순간을 진심으로 응원합니다. 훌륭하게 해내셨습니다!"
      ],
      subs: ["처방: 지금까지 모은 문장 도감 천천히 둘러보기", "처방: 10일 완주한 나 자신에게 큰 박수 보내기", "처방: 가장 마음에 들었던 문장 하나 캡처해 두기", "처방: 이제 가벼운 마음으로 오늘의 일상 즐기기", "처방: 펫과 함께 마지막 페이지 기념하기", "처방: 내일의 새로운 목표 한 줄 적어보기", "처방: 주변 친구에게도 이 책방 링크 추천하기", "처방: 깊고 편안한 호흡으로 하루 마무리하기", "처방: 내 직감을 믿고 당당하게 한 걸음 내딛기", "처방: 언제든 생각이 복잡할 때 다시 찾아오기"]
    }
  ];

  const PET_TYPES = [
    { id: 'owl', icon: '🦉', name: '지혜 부엉이' },
    { id: 'cat', icon: '🐈‍⬛', name: '책방 까만냥' },
    { id: 'fox', icon: '🦊', name: '영감 여우' }
  ];

  const PET_ACCS = [
    { id: 'none', icon: '', name: '기본' },
    { id: 'crown', icon: '👑', name: '황금 왕관' },
    { id: 'ribbon', icon: '🎀', name: '붉은 리본' },
    { id: 'glasses', icon: '👓', name: '학자 안경' },
    { id: 'star', icon: '✨', name: '별빛 오라' },
    { id: 'leaf', icon: '🍀', name: '행운 클로버' }
  ];

  const COUNSEL_ANSWERS = [
    "우주 기운을 스캔한 결과: '일단 하고 후회하기'가 '안 하고 후회하기'보다 칼로리 소모가 높아서 이득입니다! 고고!",
    "책방 부엉이가 고개를 끄덕였습니다. 단, 지갑 잔고와 먼저 합의 본 뒤에 실행하라는 조건부 승인입니다.",
    "지금 고민하시는 그 일, 3년 뒤에 이불 킥할 확률 12%, 배꼽 잡고 웃을 확률 88%입니다. 가볍게 질러보세요!",
    "답은 이미 정해져 있습니다. 오늘 맛있는 걸 먼저 드시고, 배부른 상태에서 다시 3초만 고민해 보세요.",
    "신호등이 초록불로 바뀌었습니다! 직진하세요. 단, 내일의 나에게 업무를 너무 많이 떠넘기진 마시고요!",
    "동전을 던졌더니 옆으로 섰습니다. 그만큼 둘 다 매력적인 선택지니 먼저 손에 잡히는 쪽으로 가시죠!",
    "아무말 상담소 공식 처방: '오늘은 눕는 게 이기는 날'입니다. 심각한 결정은 내일 아침 햇살에게 맡기세요."
  ];

  // 상태 초기화
  let state = {
    startDate: new Date().toDateString(),
    unlockedDay: IS_TEST_MODE ? 10 : 1,
    selectedChapter: 1,
    forcedTimeSlot: null, // 'morning' | 'afternoon' | 'evening' | null(자동)
    ink: 3,
    lastDailyInkDate: '',
    slotFlips: {
      date: new Date().toDateString(),
      morning: { used: 0, limit: 3, bonusClaimed: false },
      afternoon: { used: 0, limit: 3, bonusClaimed: false },
      evening: { used: 0, limit: 3, bonusClaimed: false }
    },
    collected: [],
    petType: 'owl',
    petAcc: 'none'
  };

  // 현재 세션에서 넘긴 글 히스토리 (이전 글 / 다음 글 탐색용)
  let pageHistory = [];
  let historyIndex = -1;

  function loadState() {
    try {
      const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));
      if (saved) state = { ...state, ...saved };
    } catch (e) {}

    const todayStr = new Date().toDateString();
    if (!IS_TEST_MODE) {
      const start = new Date(state.startDate);
      const now = new Date(todayStr);
      const diffDays = Math.floor((now - start) / (1000 * 60 * 60 * 24)) + 1;
      state.unlockedDay = Math.min(10, Math.max(1, diffDays));
    } else {
      state.unlockedDay = 10;
    }

    if (state.slotFlips.date !== todayStr) {
      state.slotFlips = {
        date: todayStr,
        morning: { used: 0, limit: 3, bonusClaimed: false },
        afternoon: { used: 0, limit: 3, bonusClaimed: false },
        evening: { used: 0, limit: 3, bonusClaimed: false }
      };
    }
    saveState();
  }

  function saveState() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch (e) {}
  }

  function getCurrentTimeSlot() {
    if (state.forcedTimeSlot) return state.forcedTimeSlot;
    const h = new Date().getHours();
    if (h >= 6 && h < 12) return 'morning';
    if (h >= 12 && h < 18) return 'afternoon';
    return 'evening';
  }

  function applyTimeTheme() {
    const slot = getCurrentTimeSlot();
    document.body.className = 'theme-' + slot;
    const labels = {
      morning: '🌅 오전의 책장 (06:00~11:59)',
      afternoon: '☀️ 오후의 책장 (12:00~17:59)',
      evening: '🌙 저녁의 책장 (18:00~05:59)'
    };
    document.getElementById('timeSlotLabel').textContent = labels[slot] + (state.forcedTimeSlot ? ' [수동]' : '');
  }

  function renderChapters() {
    const container = document.getElementById('chapterList');
    container.innerHTML = '';
    CHAPTERS.forEach(ch => {
      const unlocked = ch.day <= state.unlockedDay;
      const btn = document.createElement('button');
      btn.className = 'chap-btn' + (state.selectedChapter === ch.id ? ' active' : '') + (!unlocked ? ' locked' : '');
      btn.textContent = unlocked ? `${ch.id}장` : `🔒 ${ch.id}장 (${ch.day}일차)`;
      btn.onclick = () => {
        if (!unlocked) {
          showToast(`${ch.day}일차에 해금되는 챕터입니다!`);
          return;
        }
        state.selectedChapter = ch.id;
        saveState();
        updateUI();
      };
      container.appendChild(btn);
    });
  }

  // 챕터별 1,200개(10 x 12 x 10) 고유 문장 생성기
  function generateChapterSentence(chapId) {
    const ch = CHAPTERS.find(c => c.id === chapId);
    const iIdx = Math.floor(Math.random() * ch.intros.length); // 0..9
    const cIdx = Math.floor(Math.random() * ch.cores.length);  // 0..11
    const sIdx = Math.floor(Math.random() * ch.subs.length);   // 0..9
    const seqNum = iIdx * 120 + cIdx * 10 + sIdx + 1; // 1 ~ 1200

    const r = Math.random();
    let rarity = { code: 'common', name: '일반' };
    if (r > 0.96) rarity = { code: 'myth', name: '신화' };
    else if (r > 0.85) rarity = { code: 'legend', name: '전설' };
    else if (r > 0.60) rarity = { code: 'rare', name: '희귀' };

    return {
      uid: `C${chapId}-${String(seqNum).padStart(4, '0')}`,
      chapId,
      chapTitle: ch.title,
      num: seqNum,
      rarity,
      intro: ch.intros[iIdx],
      core: ch.cores[cIdx],
      sub: ch.subs[sIdx],
      isCounsel: false
    };
  }

  // 책장 안에 페이지 데이터 렌더링 (애니메이션 포함)
  function displayBookItem(item) {
    const bookEl = document.getElementById('book3d');
    bookEl.classList.remove('flipping');
    void bookEl.offsetWidth;
    bookEl.classList.add('flipping');

    setTimeout(() => {
      const rEl = document.getElementById('pageRarity');
      if (item.isCounsel) {
        document.getElementById('pageChapterLabel').textContent = '🤪 비밀 코너 · 아무말 상담소';
        rEl.className = 'rarity-tag rarity-counsel';
        rEl.textContent = '특급 처방전';
        document.getElementById('quoteIntro').textContent = `Q. "${item.question}"`;
        document.getElementById('quoteMain').textContent = item.answer;
        document.getElementById('quoteSub').textContent = '💡 아무말 상담소 공식 처방이 책장에 기록되었습니다.';
      } else {
        document.getElementById('pageChapterLabel').textContent = `제${item.chapId}장 · ${item.chapTitle}`;
        rEl.className = `rarity-tag rarity-${item.rarity.code}`;
        rEl.textContent = `${item.rarity.name} · #${String(item.num).padStart(4, '0')}`;
        document.getElementById('quoteIntro').textContent = item.intro;
        document.getElementById('quoteMain').textContent = `"${item.core}"`;
        document.getElementById('quoteSub').textContent = item.sub;
      }
      updateUI();
    }, 220);
  }

  function flipPage() {
    const slot = getCurrentTimeSlot();
    const slotData = state.slotFlips[slot];
    const remaining = slotData.limit - slotData.used;

    if (remaining <= 0) {
      showToast('이 시간대 횟수를 모두 썼어요! 잉크 1개로 3회 리셋해 보세요.');
      updateUI();
      return;
    }

    slotData.used += 1;

    // 시간대 첫 출석 보너스 잉크 +1
    if (!slotData.bonusClaimed) {
      slotData.bonusClaimed = true;
      state.ink += 1;
      showToast('✨ 시간대 첫 독서 보너스! 잉크 +1💧 획득');
    }

    const item = generateChapterSentence(state.selectedChapter);

    // 도감 저장 (중복 UID 제외)
    if (!state.collected.some(x => x.uid === item.uid)) {
      state.collected.unshift(item);
      if (state.collected.length % 10 === 0) {
        state.ink += 2;
        showToast(`🎉 문장 ${state.collected.length}개 달성! 보너스 잉크 +2💧`);
      }
    }

    // 히스토리 추가 및 최신 페이지로 이동
    pageHistory.push(item);
    historyIndex = pageHistory.length - 1;

    saveState();
    displayBookItem(item);
  }

  // 이전 글 / 다음 글 탐색 기능
  function viewPrevPage() {
    if (historyIndex <= 0) return;
    historyIndex -= 1;
    displayBookItem(pageHistory[historyIndex]);
  }

  function viewNextPage() {
    if (historyIndex >= pageHistory.length - 1) return;
    historyIndex += 1;
    displayBookItem(pageHistory[historyIndex]);
  }

  // 잉크 1개 소모 → 현재 시간대 3회 리셋
  function useInkToReset() {
    if (state.ink < 1) {
      showToast('잉크가 부족합니다! 출석 체크나 다음 시간대 독서로 잉크를 모아보세요.');
      return;
    }
    const slot = getCurrentTimeSlot();
    state.ink -= 1;
    state.slotFlips[slot].used = 0;
    state.slotFlips[slot].limit = 3;
    saveState();
    closeModal('inkModal');
    updateUI();
    showToast('💧 잉크 1개를 사용하여 책장 넘기기 3회가 리셋되었습니다!');
  }

  function claimDailyInk() {
    const todayStr = new Date().toDateString();
    if (state.lastDailyInkDate === todayStr) {
      showToast('오늘은 이미 출석 체크를 완료했습니다. 내일 다시 시도해 주세요!');
      return;
    }
    state.lastDailyInkDate = todayStr;
    state.ink += 1;
    saveState();
    updateUI();
    showToast('✨ 출석 완료! 잉크 +1💧을 획득했습니다.');
  }

  function updateUI() {
    applyTimeTheme();
    renderChapters();

    const slot = getCurrentTimeSlot();
    const slotData = state.slotFlips[slot];
    const remaining = Math.max(0, slotData.limit - slotData.used);

    document.getElementById('inkCount').textContent = state.ink;
    document.getElementById('modalInkCount').textContent = state.ink;
    document.getElementById('dexCount').textContent = state.collected.length;
    document.getElementById('dayProgressLabel').textContent = `해금: ${state.unlockedDay}일차 / 10일`;

    document.getElementById('remainingFlipsLabel').textContent = `남은 책장 넘기기: ${remaining} / ${slotData.limit}회`;
    document.getElementById('slotBonusStatus').textContent = slotData.bonusClaimed ? '출석 잉크 수령 완료' : '첫 넘김 시 +1💧';

    // 이전 글 / 다음 글 버튼 상태 업데이트
    const prevBtn = document.getElementById('prevPageBtn');
    const nextBtn = document.getElementById('nextPageBtn');
    const indicator = document.getElementById('historyIndicator');

    if (pageHistory.length === 0) {
      prevBtn.disabled = true;
      nextBtn.disabled = true;
      indicator.textContent = '표지 (0 / 0)';
    } else {
      prevBtn.disabled = historyIndex <= 0;
      nextBtn.disabled = historyIndex >= pageHistory.length - 1;
      indicator.textContent = `${historyIndex + 1} / ${pageHistory.length} 페이지`;
    }

    const flipBtn = document.getElementById('flipBtn');
    const resetBanner = document.getElementById('resetBanner');

    if (remaining > 0) {
      flipBtn.disabled = false;
      flipBtn.textContent = `📖 책장 넘기기 (남은 횟수 ${remaining}회)`;
      resetBanner.classList.remove('show');
    } else {
      flipBtn.disabled = true;
      flipBtn.textContent = '🔒 현재 시간대 횟수 소진 완료';
      resetBanner.classList.add('show');
    }

    // 상담소 상태 (6장 해금 여부)
    const counselUnlocked = state.unlockedDay >= 6;
    document.getElementById('counselStatusText').textContent = counselUnlocked ? '오픈 완료! 터치해서 입장' : '6장 해금 시 오픈';

    // 펫 아이콘 업데이트
    const petObj = PET_TYPES.find(p => p.id === state.petType) || PET_TYPES[0];
    const accObj = PET_ACCS.find(a => a.id === state.petAcc) || PET_ACCS[0];
    document.getElementById('petBaseIcon').textContent = petObj.icon;
    document.getElementById('petAccIcon').textContent = accObj.icon;
    document.getElementById('modalPetBase').textContent = petObj.icon;
    document.getElementById('modalPetAcc').textContent = accObj.icon;

    const dailyBtn = document.getElementById('dailyInkBtn');
    if (dailyBtn) {
      const claimed = state.lastDailyInkDate === new Date().toDateString();
      dailyBtn.textContent = claimed ? '✅ 오늘의 출석 체크 완료' : '✨ 출석 체크하고 +1💧 받기';
      dailyBtn.disabled = claimed;
    }
  }

  // 도감 렌더링
  function switchDexTab(tab) {
    document.getElementById('tabRecent').classList.toggle('active', tab === 'recent');
    document.getElementById('tabStats').classList.toggle('active', tab === 'stats');
    const box = document.getElementById('dexContent');

    if (tab === 'recent') {
      if (state.collected.length === 0) {
        box.innerHTML = '<p style="text-align:center; padding:20px; color:var(--sub-text);">아직 수집한 문장이 없습니다. 책장을 넘겨보세요!</p>';
        return;
      }
      box.innerHTML = state.collected.slice(0, 40).map(item => `
        <div class="list-item">
          <div style="display:flex; justify-content:space-between; margin-bottom:4px; font-size:0.74rem; color:var(--sub-text);">
            <span>제${item.chapId}장 · ${item.chapTitle}</span>
            <span class="rarity-tag rarity-${item.rarity.code}">${item.rarity.name} #${String(item.num).padStart(4, '0')}</span>
          </div>
          <div style="font-weight:700; margin-bottom:4px;">"${item.core}"</div>
          <div style="font-size:0.74rem; color:var(--accent-color);">${item.sub}</div>
        </div>
      `).join('');
    } else {
      box.innerHTML = CHAPTERS.map(ch => {
        const count = state.collected.filter(x => x.chapId === ch.id).length;
        const pct = ((count / 1200) * 100).toFixed(2);
        return `
          <div class="list-item">
            <div style="display:flex; justify-content:space-between; font-weight:700;">
              <span>제${ch.id}장 · ${ch.title}</span>
              <span>${count} / 1,200 (${pct}%)</span>
            </div>
            <div class="progress-bar-bg">
              <div class="progress-bar-fill" style="width:${Math.min(100, (count / 1200) * 100)}%"></div>
            </div>
          </div>
        `;
      }).join('');
    }
  }

  // 펫 그리드 렌더링
  function renderPetModal() {
    document.getElementById('petTypeGrid').innerHTML = PET_TYPES.map(p => `
      <div class="acc-item ${state.petType === p.id ? 'selected' : ''}" onclick="selectPetType('${p.id}')">
        <div style="font-size:1.4rem;">${p.icon}</div>
        <div>${p.name}</div>
      </div>
    `).join('');

    document.getElementById('petAccGrid').innerHTML = PET_ACCS.map(a => `
      <div class="acc-item ${state.petAcc === a.id ? 'selected' : ''}" onclick="selectPetAcc('${a.id}')">
        <div style="font-size:1.4rem;">${a.icon || '🚫'}</div>
        <div>${a.name}</div>
      </div>
    `).join('');
  }

  function selectPetType(id) {
    state.petType = id;
    saveState();
    renderPetModal();
    updateUI();
  }

  function selectPetAcc(id) {
    state.petAcc = id;
    saveState();
    renderPetModal();
    updateUI();
  }

  // 아무말 상담소 (결과를 3D 책장 안에 표시)
  function openCounseling() {
    if (state.unlockedDay < 6) {
      showToast('🔒 제6장이 해금되면 아무말 대잔치 상담소가 열립니다!');
      return;
    }
    openModal('counselModal');
  }

  function askCounselor() {
    const inputEl = document.getElementById('counselQuestion');
    const q = inputEl.value.trim();
    if (!q) {
      showToast('고민이나 질문을 먼저 입력해 주세요!');
      return;
    }
    const ans = COUNSEL_ANSWERS[Math.floor(Math.random() * COUNSEL_ANSWERS.length)];
    const counselItem = {
      isCounsel: true,
      question: q,
      answer: ans
    };

    // 히스토리에 추가하여 이전 글 / 다음 글로도 다시 볼 수 있게 저장
    pageHistory.push(counselItem);
    historyIndex = pageHistory.length - 1;

    inputEl.value = '';
    closeModal('counselModal');
    displayBookItem(counselItem);
    showToast('🤪 아무말 상담소 처방전이 책장에 펼쳐졌습니다!');
  }

  function openModal(id) {
    if (id === 'dexModal') switchDexTab('recent');
    if (id === 'petModal') renderPetModal();
    document.getElementById(id).classList.add('open');
  }

  function closeModal(id) {
    document.getElementById(id).classList.remove('open');
  }

  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    clearTimeout(window._toastTimer);
    window._toastTimer = setTimeout(() => t.classList.remove('show'), 2600);
  }

  // 테스트 전용 함수들
  function testSetTime(slot) {
    state.forcedTimeSlot = slot;
    saveState();
    updateUI();
    showToast(slot ? `배경 테마 강제 전환: ${slot}` : '실제 현재 시간 자동 감지 모드');
  }
  function testUnlockAll() {
    state.unlockedDay = 10;
    saveState();
    updateUI();
    showToast('전체 10장 & 상담소 즉시 해금 완료!');
  }
  function testAddInk() {
    state.ink += 5;
    saveState();
    updateUI();
    showToast('테스트용 잉크 +5💧 충전 완료!');
  }
  function testResetAllData() {
    try { localStorage.removeItem(STORAGE_KEY); } catch (e) {}
    location.reload();
  }

  loadState();
  updateUI();
</script>
</body>
</html>
