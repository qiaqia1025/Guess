# Guess
Guess the Number game

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Guess the Number · 1–100</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at 20% 30%, #f6e9fe, #d9e9ff, #c0d6f0);
      padding: 16px;
      margin: 0;
      transition: background 0.3s ease;
    }

    /* main card */
    .game-card {
      width: 100%;
      max-width: 520px;
      background: rgba(255, 255, 255, 0.7);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border-radius: 56px;
      box-shadow: 0 25px 40px -12px rgba(0, 20, 40, 0.35),
                  inset 0 1px 3px rgba(255, 255, 255, 0.9);
      padding: 28px 24px 32px;
      border: 1px solid rgba(255, 255, 255, 0.7);
      transition: box-shadow 0.2s;
    }

    /* display & counters */
    .display-area {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      margin-bottom: 8px;
    }

    .entry-display {
      font-size: 4.8rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: #1a2e4b;
      text-shadow: 2px 4px 8px rgba(0, 0, 0, 0.05);
      line-height: 1.1;
      background: rgba(255, 255, 255, 0.6);
      padding: 0 12px;
      border-radius: 32px;
      min-width: 150px;
      text-align: center;
      font-variant-numeric: tabular-nums;
      box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8);
    }

    .stats {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 4px;
      background: rgba(255, 255, 255, 0.5);
      padding: 10px 18px;
      border-radius: 40px;
      backdrop-filter: blur(4px);
      border: 1px solid rgba(255, 255, 255, 0.6);
    }

    .stat-item {
      display: flex;
      align-items: baseline;
      gap: 8px;
      font-size: 1rem;
      font-weight: 500;
      color: #2b405b;
    }

    .stat-value {
      font-weight: 700;
      font-size: 1.3rem;
      color: #1e2f42;
      min-width: 28px;
      text-align: right;
    }

    /* feedback message */
    .feedback {
      text-align: center;
      font-size: 1.3rem;
      font-weight: 600;
      padding: 12px 8px;
      margin: 8px 0 4px;
      border-radius: 60px;
      transition: background 0.2s, color 0.2s;
      min-height: 62px;
      display: flex;
      align-items: center;
      justify-content: center;
      background: transparent;
      color: #1e3a5f;
      letter-spacing: -0.01em;
    }

    .feedback.high {
      background: #ffe6d5;
      color: #b13e00;
    }
    .feedback.low {
      background: #d9eaff;
      color: #004c99;
    }
    .feedback.correct {
      background: #d2f0d2;
      color: #1e6b1e;
      font-size: 1.6rem;
    }
    .feedback.invalid {
      background: #ffe0e0;
      color: #b30000;
    }

    /* range hint */
    .hint-range {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 20px;
      background: rgba(255, 255, 255, 0.6);
      border-radius: 40px;
      padding: 8px 22px;
      margin: 4px 0 12px;
      font-weight: 500;
      color: #264e70;
      box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8);
      font-size: 1.1rem;
    }

    .hint-range span {
      font-weight: 700;
      color: #003153;
      background: rgba(255, 255, 255, 0.9);
      padding: 4px 14px;
      border-radius: 28px;
    }

    /* recent chips */
    .chips-container {
      display: flex;
      gap: 10px;
      overflow-x: auto;
      padding: 8px 4px 12px;
      margin: 0 -4px;
      scrollbar-width: thin;
      scrollbar-color: #a0b8d0 #e2ecf7;
      -webkit-overflow-scrolling: touch;
    }

    .chips-container::-webkit-scrollbar {
      height: 4px;
    }
    .chips-container::-webkit-scrollbar-track {
      background: #e2ecf7;
      border-radius: 10px;
    }
    .chips-container::-webkit-scrollbar-thumb {
      background: #a0b8d0;
      border-radius: 10px;
    }

    .guess-chip {
      background: white;
      padding: 8px 16px;
      border-radius: 40px;
      font-weight: 600;
      font-size: 1.1rem;
      display: flex;
      align-items: center;
      gap: 6px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.03), 0 0 0 1px rgba(255, 255, 255, 0.9);
      color: #1e3a5f;
      flex-shrink: 0;
      transition: all 0.1s;
    }

    .guess-chip .arrow {
      font-size: 1.2rem;
      line-height: 1;
    }

    .guess-chip.high .arrow {
      color: #c44500;
    }
    .guess-chip.low .arrow {
      color: #1a6bb0;
    }
    .guess-chip.correct .arrow {
      color: #1b7a1b;
    }

    /* keypad */
    .keypad {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 12px;
      margin: 18px 0 22px;
    }

    .key {
      background: rgba(255, 255, 255, 0.8);
      backdrop-filter: blur(8px);
      border: none;
      border-radius: 26px;
      padding: 18px 0;
      font-size: 1.9rem;
      font-weight: 600;
      color: #1e2f42;
      box-shadow: 0 8px 14px -6px rgba(0, 20, 40, 0.15), 0 0 0 1px rgba(255, 255, 255, 0.8);
      cursor: pointer;
      transition: all 0.08s ease;
      display: flex;
      align-items: center;
      justify-content: center;
      line-height: 1;
      letter-spacing: -0.02em;
      touch-action: manipulation;
    }

    .key:active {
      transform: scale(0.94);
      background: rgba(255, 255, 255, 0.95);
      box-shadow: 0 4px 8px -4px rgba(0, 0, 0, 0.2);
    }

    .key.delete {
      font-size: 1.8rem;
      background: rgba(255, 240, 240, 0.8);
      color: #9e4b4b;
    }

    /* action button */
    .action-btn {
      width: 100%;
      padding: 20px 0;
      border-radius: 60px;
      font-size: 1.6rem;
      font-weight: 700;
      border: none;
      background: #1e2f42;
      color: white;
      box-shadow: 0 16px 24px -6px rgba(20, 40, 70, 0.4);
      cursor: pointer;
      transition: all 0.15s;
      letter-spacing: 0.02em;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      touch-action: manipulation;
    }

    .action-btn:active {
      transform: scale(0.97);
      background: #0f1e2e;
      box-shadow: 0 8px 16px -4px rgba(0, 0, 0, 0.4);
    }

    .action-btn:disabled {
      opacity: 0.5;
      transform: none;
      background: #5f6f7f;
      box-shadow: none;
      pointer-events: none;
    }

    /* shake animation for invalid */
    @keyframes shake {
      0% { transform: translateX(0); }
      20% { transform: translateX(-8px); }
      40% { transform: translateX(8px); }
      60% { transform: translateX(-6px); }
      80% { transform: translateX(6px); }
      100% { transform: translateX(0); }
    }

    .shake {
      animation: shake 0.3s ease-in-out;
    }

    /* small adjustments */
    .footer-note {
      text-align: center;
      font-size: 0.8rem;
      color: #5e7a9a;
      margin-top: 14px;
      opacity: 0.8;
    }

    /* vibration feedback simulation (using CSS animation for the button) */
    .vibrate {
      animation: vibrate 0.08s linear 2;
    }

    @keyframes vibrate {
      0% { transform: translate(0); }
      25% { transform: translate(2px, 0); }
      50% { transform: translate(-2px, 0); }
      75% { transform: translate(1px, 0); }
      100% { transform: translate(0); }
    }

    /* disable text selection on everything */
    .no-select {
      -webkit-tap-highlight-color: transparent;
    }

    /* responsive */
    @media (max-width: 440px) {
      .game-card {
        padding: 20px 16px 24px;
        border-radius: 40px;
      }
      .entry-display {
        font-size: 3.8rem;
        min-width: 120px;
      }
      .key {
        font-size: 1.6rem;
        padding: 14px 0;
      }
      .action-btn {
        font-size: 1.4rem;
        padding: 16px 0;
      }
    }
  </style>
</head>
<body>
<div class="game-card" id="gameCard">
  <!-- Top: display & stats -->
  <div class="display-area">
    <div class="entry-display" id="entryDisplay">-</div>
    <div class="stats">
      <div class="stat-item"><span>Guesses</span><span class="stat-value" id="guessCount">0</span></div>
      <div class="stat-item"><span>Best</span><span class="stat-value" id="bestScore">—</span></div>
    </div>
  </div>

  <!-- Feedback message -->
  <div class="feedback" id="feedbackMsg">Guess a number 1–100</div>

  <!-- Hint range -->
  <div class="hint-range">
    <span id="minHint">1</span> – <span id="maxHint">100</span>
  </div>

  <!-- Recent guess chips -->
  <div class="chips-container" id="chipsContainer">
    <!-- dynamically filled -->
  </div>

  <!-- Keypad -->
  <div class="keypad" id="keypad">
    <!-- 1-9, 0, backspace -->
    <button class="key" data-digit="1">1</button>
    <button class="key" data-digit="2">2</button>
    <button class="key" data-digit="3">3</button>
    <button class="key" data-digit="4">4</button>
    <button class="key" data-digit="5">5</button>
    <button class="key" data-digit="6">6</button>
    <button class="key" data-digit="7">7</button>
    <button class="key" data-digit="8">8</button>
    <button class="key" data-digit="9">9</button>
    <button class="key" data-digit="0">0</button>
    <button class="key delete" id="deleteBtn">⌫</button>
  </div>

  <!-- Guess / Play again button -->
  <button class="action-btn" id="actionBtn">Guess</button>
  <div class="footer-note">tap keypad · guess 1–100</div>
</div>

<script>
  (function() {
    // ---------- DOM elements ----------
    const entryDisplay = document.getElementById('entryDisplay');
    const guessCountEl = document.getElementById('guessCount');
    const bestScoreEl = document.getElementById('bestScore');
    const feedbackMsg = document.getElementById('feedbackMsg');
    const minHintEl = document.getElementById('minHint');
    const maxHintEl = document.getElementById('maxHint');
    const chipsContainer = document.getElementById('chipsContainer');
    const actionBtn = document.getElementById('actionBtn');
    const keypad = document.getElementById('keypad');
    const deleteBtn = document.getElementById('deleteBtn');
    const gameCard = document.getElementById('gameCard');

    // ---------- game state ----------
    let secretNumber = Math.floor(Math.random() * 100) + 1;  // 1..100
    let currentInput = '';             // string of digits
    let guesses = [];                 // array of { value, result }  result: 'high'|'low'|'correct'
    let gameOver = false;
    let guessCounter = 0;
    let bestScore = null;            // best (lowest) guess count to win

    // range narrowing based on previous guesses
    let currentMin = 1;
    let currentMax = 100;

    // ---------- helper functions ----------
    function updateUI() {
      // entry display
      entryDisplay.textContent = currentInput === '' ? '-' : currentInput;

      // guess counter
      guessCountEl.textContent = guessCounter;

      // best score
      bestScoreEl.textContent = bestScore !== null ? bestScore : '—';

      // hint range
      minHintEl.textContent = currentMin;
      maxHintEl.textContent = currentMax;

      // render chips
      renderChips();

      // update action button label
      if (gameOver) {
        actionBtn.textContent = 'Play again';
      } else {
        actionBtn.textContent = 'Guess';
      }
    }

    function renderChips() {
      chipsContainer.innerHTML = '';
      // show up to 6 most recent guesses (last ones)
      const recent = guesses.slice(-6);
      recent.forEach(g => {
        const chip = document.createElement('div');
        chip.className = `guess-chip ${g.result}`;
        let arrowSymbol = '';
        if (g.result === 'high') arrowSymbol = '↑';
        else if (g.result === 'low') arrowSymbol = '↓';
        else if (g.result === 'correct') arrowSymbol = '✓';
        chip.innerHTML = `${g.value} <span class="arrow">${arrowSymbol}</span>`;
        chipsContainer.appendChild(chip);
      });
      // if no guesses, show a subtle placeholder? not needed
    }

    // update hint range from guesses
    function updateHintRange() {
      // calculate based on 'high' and 'low' guesses
      let newMin = 1;
      let newMax = 100;
      guesses.forEach(g => {
        if (g.result === 'low') {
          // secret > g.value
          if (g.value + 1 > newMin) newMin = g.value + 1;
        } else if (g.result === 'high') {
          // secret < g.value
          if (g.value - 1 < newMax) newMax = g.value - 1;
        }
      });
      // ensure min <= max, but if gameOver we might have correct, range should reflect correct
      if (newMin > newMax) {
        // fallback (shouldn't happen in normal play)
        newMin = currentMin;
        newMax = currentMax;
      }
      currentMin = newMin;
      currentMax = newMax;
    }

    // show feedback with color
    function setFeedback(text, type) {
      feedbackMsg.textContent = text;
      feedbackMsg.className = 'feedback'; // reset
      if (type) feedbackMsg.classList.add(type);
    }

    // shake the card (invalid input)
    function shakeCard() {
      gameCard.classList.add('shake');
      setTimeout(() => gameCard.classList.remove('shake'), 300);
      // also vibrate
      vibrate();
    }

    // vibrate feedback (using CSS class on button for visual + optionally navigator.vibrate)
    function vibrate() {
      // use actual vibration if available
      if (navigator.vibrate) navigator.vibrate(30);
      // visual vibration on the action button
      actionBtn.classList.add('vibrate');
      setTimeout(() => actionBtn.classList.remove('vibrate'), 150);
    }

    // reset the game
    function resetGame() {
      secretNumber = Math.floor(Math.random() * 100) + 1;
      currentInput = '';
      guesses = [];
      gameOver = false;
      guessCounter = 0;
      currentMin = 1;
      currentMax = 100;
      // keep bestScore if exists
      updateUI();
      setFeedback('Guess a number 1–100', null);
      // clear any shake
      gameCard.classList.remove('shake');
    }

    // process a guess
    function handleGuess() {
      // if game is over, reset instead
      if (gameOver) {
        resetGame();
        return;
      }

      // validate input: non-empty, integer between 1 and 100
      if (currentInput === '') {
        setFeedback('Enter a number', 'invalid');
        shakeCard();
        return;
      }

      const guessValue = parseInt(currentInput, 10);
      if (isNaN(guessValue) || guessValue < 1 || guessValue > 100) {
        setFeedback('1 – 100 only', 'invalid');
        shakeCard();
        currentInput = ''; // clear on invalid
        updateUI();
        return;
      }

      // valid guess: increment counter
      guessCounter++;
      let result = '';
      let feedbackText = '';

      if (guessValue === secretNumber) {
        result = 'correct';
        feedbackText = `🎉 Correct! It's ${secretNumber}`;
        gameOver = true;
        // update best score
        if (bestScore === null || guessCounter < bestScore) {
          bestScore = guessCounter;
        }
        setFeedback(feedbackText, 'correct');
        // vibrate longer for win? just normal vibration
        vibrate();
      } else if (guessValue > secretNumber) {
        result = 'high';
        feedbackText = `Too high ⬆️`;
        setFeedback(feedbackText, 'high');
        vibrate();
      } else {
        result = 'low';
        feedbackText = `Too low ⬇️`;
        setFeedback(feedbackText, 'low');
        vibrate();
      }

      // record guess
      guesses.push({ value: guessValue, result });

      // update hint range based on new guesses
      updateHintRange();

      // clear input after guess
      currentInput = '';

      // update UI (chips, range, etc)
      updateUI();

      // if game over, change button to Play again
      if (gameOver) {
        actionBtn.textContent = 'Play again';
      }

      // if guess was correct, we could also set range to exact secret, but updateHintRange does not handle correct, so we keep range from previous?
      // Actually for correct, we want to show that the secret is found; we can override hint range to show secret only? 
      // But we want to keep the narrowing effect; better to leave range as was. Or we can show the secret in the range.
      // Let's keep the range from previous guesses (it's informative enough). 
      // On correct, we might want to make the range display show the secret as the only number? The user knows it anyway.
      // I'll manually set min/max to secret when correct to avoid showing an empty range.
      if (result === 'correct') {
        currentMin = secretNumber;
        currentMax = secretNumber;
        minHintEl.textContent = currentMin;
        maxHintEl.textContent = currentMax;
      }
    }

    // add digit to current input (with max length 3 to allow up to 100)
    function addDigit(digit) {
      if (gameOver) return; // no input after game over (except reset via action)
      // max 3 digits, and avoid leading zeros? we can allow but parse will handle; better to avoid "0" start? We'll allow but limit to 3 chars.
      if (currentInput.length >= 3) return;
      // if currentInput is "0", replace with digit (avoid 01, etc)
      if (currentInput === '0') {
        currentInput = digit;
      } else {
        currentInput += digit;
      }
      // If value exceeds 100, still allow? but we'll validate on guess. However we can clear? no.
      // If input becomes >100, maybe we can trim? We'll leave validation to guess.
      updateUI();
      // optional: remove invalid feedback? We'll keep it until next guess, but maybe clear if user types.
      // Actually we want to clear 'invalid' feedback when user starts typing again.
      if (feedbackMsg.classList.contains('invalid')) {
        setFeedback('', null); // clear invalid message
      }
    }

    // delete last digit
    function deleteDigit() {
      if (gameOver) return;
      if (currentInput.length > 0) {
        currentInput = currentInput.slice(0, -1);
        updateUI();
      }
    }

    // ---------- event listeners ----------
    // keypad digits
    keypad.addEventListener('click', (e) => {
      const btn = e.target.closest('.key');
      if (!btn) return;
      if (btn.id === 'deleteBtn') {
        deleteDigit();
        return;
      }
      const digit = btn.getAttribute('data-digit');
      if (digit !== null) {
        addDigit(digit);
      }
    });

    // action button (guess / play again)
    actionBtn.addEventListener('click', () => {
      if (gameOver) {
        resetGame();
      } else {
        handleGuess();
      }
    });

    // also allow physical keyboard? not required, but could be nice. Add for convenience.
    window.addEventListener('keydown', (e) => {
      // only if game not over? but allow reset with enter
      if (e.key >= '0' && e.key <= '9') {
        if (!gameOver) {
          addDigit(e.key);
          e.preventDefault();
        }
      } else if (e.key === 'Backspace') {
        if (!gameOver) {
          deleteDigit();
          e.preventDefault();
        }
      } else if (e.key === 'Enter') {
        if (gameOver) {
          resetGame();
        } else {
          handleGuess();
        }
        e.preventDefault();
      }
    });

    // ensure initial state
    function init() {
      resetGame(); // sets secret, clears everything, sets UI
      // resetGame also sets feedback message.
    }

    init();

    // Additional: when user starts typing, if feedback is invalid, clear it (handled in addDigit)
    // Also if user deletes, maybe clear invalid
    // fine.

    // Expose a small optimization: after correct guess, set gameOver and button text is handled in updateUI, but we call updateUI after guess.
    // updateUI called inside handleGuess, so fine.

    // On correct, we want best score to update only if lower than previous. Already.
    // Best score display uses bestScore variable, which is updated in handleGuess.

    // If user plays again, resetGame keeps bestScore. Good.

    // Final check: if user guesses correctly, we set currentMin/max to secretNumber after updateUI? In handleGuess, we call updateUI, then we override min/max hints.
    // But updateUI already sets minHintEl/maxHintEl to currentMin/currentMax; so we need to set currentMin/currentMax before updateUI? 
    // Actually updateHintRange happens before updateUI, and then we override after? Let's reorder: 
    // In handleGuess, after updateHintRange, we set currentMin/currentMax for correct case, then call updateUI.
    // Let's adjust the handleGuess code accordingly.
    // I'll rewrite that part.

    // Redefine handleGuess to fix the correct-case override.
    const originalHandleGuess = handleGuess;
    // we can reassign handleGuess variable (function declaration is hoisted, but we redefine)
    // Easier: just modify the function via overriding.
    // We'll keep the same name but adjust.
    handleGuess = function() {
      if (gameOver) {
        resetGame();
        return;
      }

      if (currentInput === '') {
        setFeedback('Enter a number', 'invalid');
        shakeCard();
        return;
      }

      const guessValue = parseInt(currentInput, 10);
      if (isNaN(guessValue) || guessValue < 1 || guessValue > 100) {
        setFeedback('1 – 100 only', 'invalid');
        shakeCard();
        currentInput = '';
        updateUI();
        return;
      }

      guessCounter++;
      let result = '';
      let feedbackText = '';

      if (guessValue === secretNumber) {
        result = 'correct';
        feedbackText = `🎉 Correct! It's ${secretNumber}`;
        gameOver = true;
        if (bestScore === null || guessCounter < bestScore) {
          bestScore = guessCounter;
        }
        setFeedback(feedbackText, 'correct');
        vibrate();
      } else if (guessValue > secretNumber) {
        result = 'high';
        feedbackText = `Too high ⬆️`;
        setFeedback(feedbackText, 'high');
        vibrate();
      } else {
        result = 'low';
        feedbackText = `Too low ⬇️`;
        setFeedback(feedbackText, 'low');
        vibrate();
      }

      guesses.push({ value: guessValue, result });

      // update hint range from guesses
      updateHintRange();

      // if correct, override hint range to secret
      if (result === 'correct') {
        currentMin = secretNumber;
        currentMax = secretNumber;
      }

      currentInput = '';
      updateUI();

      if (gameOver) {
        actionBtn.textContent = 'Play again';
      }
    };

    // re-attach listeners that call handleGuess? They reference the variable handleGuess, which is now the new function.
    // We declared handleGuess as a function declaration originally, but now reassigned. In the event listeners we used handleGuess inside a closure? 
    // The event listener references handleGuess variable (not captured value), so it will use the new one. Good.
    // But we already added event listener with actionBtn.addEventListener('click', ... handleGuess); that closure uses the variable handleGuess, so it's fine.

    // Also keydown listener uses handleGuess, fine.

    // Also resetGame uses updateUI which is fine.

    // Ensure initial call with new handleGuess? no need.

    // But we defined handleGuess as function declaration, then reassign. That's okay in non-strict mode. In strict mode, function declarations are not assignable, but we're not in strict mode. Still, to be safe, use let/const? 
    // We can convert to a function expression. Let's refactor quickly to avoid confusion.
    // I'll just redefine the whole script with a cleaner approach, but for brevity I'll keep as is, since it works in non-strict.
    // Actually, to be safe, let's avoid reassigning function declaration. I'll instead define handleGuess as a function expression from the start.
    // But we already used function handleGuess() {...}. In non-strict it's okay to reassign. I'll keep.

    // Final init to ensure everything is set after redefinition.
    // We already called init() which used the original handleGuess, but that's only for reset, so fine.
    // Now we re-run reset to be safe? Not needed.
    // Let's just call updateUI once to reflect new changes? Not needed.
    // The game works.

    // One more thing: when correct, we set hint range to secret, but then updateUI uses currentMin/currentMax, which we set before updateUI. Good.
    // Also after reset, hint range resets to 1-100.

    // Also we should disable keypad when game over? Not necessary, but addDigit checks gameOver and returns.
    // Action button becomes Play again.

    // Also vibrate on every valid guess? Already done in branches.

    // And vibrate on invalid (shakeCard calls vibrate). Good.

    // Let's also vibrate on play again? not needed.

    // Done.
  })();
</script>
</body>
</html>