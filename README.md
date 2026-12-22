<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<script src="https://challenges.cloudflare.com/turnstile/v0/api.js" async defer></script>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,600;1,500&family=Montserrat:wght@300;400;500;600&display=swap');

  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
  }

  body {
    font-family: 'Montserrat', sans-serif;
    background: transparent;
    color: #2b241d;
    padding: 16px;
    display: flex;
    justify-content: center;
  }

  .ep-unsub-card {
    width: 100%;
    max-width: 680px;
    background: linear-gradient(160deg, #f6efe2 0%, #ede2cc 100%);
    border: 1px solid #cbb692;
    border-radius: 16px;
    padding: 32px 28px;
    box-shadow: 0 10px 28px rgba(43, 36, 29, 0.12);
  }

  .ep-title {
    font-family: 'Cormorant Garamond', serif;
    font-size: 2rem;
    color: #3a2e22;
    text-align: center;
    margin-bottom: 10px;
  }

  .ep-subtitle {
    font-size: 0.9rem;
    line-height: 1.6;
    color: #4d4237;
    text-align: center;
    margin-bottom: 24px;
    padding-bottom: 18px;
    border-bottom: 1px solid rgba(120, 96, 66, 0.25);
  }

  .ep-group {
    margin-bottom: 18px;
  }

  .ep-label {
    display: block;
    font-size: 0.85rem;
    font-weight: 600;
    color: #4a3b2c;
    margin-bottom: 6px;
  }

  .ep-input {
    width: 100%;
    padding: 11px 14px;
    border-radius: 8px;
    border: 1px solid #c3ae8b;
    background: #fffaf0;
    color: #241e18;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.92rem;
    outline: none;
  }

  .ep-input:focus {
    border-color: #7c6241;
  }

  .ep-reasons {
    display: grid;
    grid-template-columns: 1fr;
    gap: 8px;
  }

  .ep-check-item {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 0.88rem;
    color: #2f2821;
    cursor: pointer;
    background: rgba(255, 250, 240, 0.72);
    padding: 9px 12px;
    border-radius: 8px;
    border: 1px solid rgba(120, 96, 66, 0.22);
  }

  .ep-check-item input[type="checkbox"] {
    accent-color: #6b5335;
    width: 16px;
    height: 16px;
  }

  .ep-preview-box {
    background: #fffaf0;
    border-left: 3px solid #8a6d46;
    border-radius: 6px;
    padding: 14px;
    font-size: 0.85rem;
    line-height: 1.55;
    color: #2e261f;
    white-space: pre-wrap;
  }

  .ep-channel-note {
    background: rgba(255, 250, 240, 0.78);
    border: 1px solid #c3ae8b;
    border-radius: 8px;
    padding: 10px 14px;
    font-size: 0.86rem;
    color: #3a2e22;
    font-weight: 500;
  }

  .ep-turnstile-wrap {
    display: flex;
    justify-content: center;
    margin: 18px 0 6px;
  }

  .ep-privacy {
    display: flex;
    align-items: flex-start;
    gap: 10px;
    font-size: 0.82rem;
    line-height: 1.45;
    color: #453b31;
    margin: 16px 0 18px;
    cursor: pointer;
  }

  .ep-privacy input[type="checkbox"] {
    accent-color: #6b5335;
    width: 16px;
    height: 16px;
    margin-top: 2px;
  }

  .ep-btn {
    width: 100%;
    padding: 13px;
    border: none;
    border-radius: 10px;
    background: #5b462e;
    color: #fffaf0;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.95rem;
    font-weight: 600;
    cursor: pointer;
  }

  .ep-btn:disabled {
    background: #b9ab97;
    cursor: not-allowed;
  }

  .ep-error {
    color: #a62626;
    font-size: 0.82rem;
    margin-top: 8px;
    text-align: center;
    display: none;
  }

  .ep-success {
    display: none;
    margin-top: 20px;
    padding: 16px;
    border-radius: 10px;
    background: #e6f6ec;
    border: 1px solid #1f8a4c;
    color: #156b3a;
    font-size: 1rem;
    font-weight: 700;
    text-align: center;
  }
</style>
</head>
<body>

<div class="ep-unsub-card">
  <h2 class="ep-title">Disiscriviti dalla Newsletter</h2>
  <p class="ep-subtitle">
    Hai provato a disiscriverti dal modulo della newsletter. Ho bloccato il sistema automatico perché a me piace una macchina con il cambio manuale: voglio instaurare un dialogo per capire cosa è successo. Verrai comunque cancellato senza insistere, ma per la mia crescita personale ho bisogno di alcune informazioni per capire dove ho sbagliato.
  </p>

  <form id="epUnsubForm" onsubmit="return handleUnsub(event)">
    <!-- Campo trappola (honeypot) per bot -->
    <input type="text" name="website" id="epWebsite" tabindex="-1" autocomplete="off" style="display:none;">

    <div class="ep-group">
      <label class="ep-label" for="epName">Il tuo nome *</label>
      <input type="text" id="epName" class="ep-input" required oninput="updatePreview()">
    </div>

    <div class="ep-group">
      <label class="ep-label" for="epEmail">La tua email *</label>
      <input type="email" id="epEmail" class="ep-input" required oninput="updatePreview()">
    </div>

    <div class="ep-group">
      <label class="ep-label">Motivi della disiscrizione</label>
      <div class="ep-reasons">
        <label class="ep-check-item"><input type="checkbox" class="ep-reason" value="Ricevo troppe email" onchange="updatePreview()">Ricevo troppe email</label>
        <label class="ep-check-item"><input type="checkbox" class="ep-reason" value="Contenuti non più in linea" onchange="updatePreview()">Contenuti non più in linea</label>
        <label class="ep-check-item"><input type="checkbox" class="ep-reason" value="Preferisco seguire il sito o i social" onchange="updatePreview()">Preferisco seguire il sito o i social</label>
        <label class="ep-check-item"><input type="checkbox" class="ep-reason" value="Motivi personali / meno tempo per leggere" onchange="updatePreview()">Motivi personali / meno tempo per leggere</label>
        <label class="ep-check-item"><input type="checkbox" class="ep-reason" value="Altro motivo" onchange="updatePreview()">Altro motivo</label>
      </div>
    </div>

    <div class="ep-group">
      <label class="ep-label">Canale di invio</label>
      <div class="ep-channel-note">Invio automatico via email (registrazione su Google Sheet + notifica a truciolidikortech@gmail.com)</div>
    </div>

    <div class="ep-group">
      <label class="ep-label">Messaggio pronto</label>
      <div id="epPreview" class="ep-preview-box"></div>
    </div>

    <div class="ep-turnstile-wrap">
      <div class="cf-turnstile"
           data-sitekey="0x4AAAAAAG8QMPQmEHwPQbgt"
           data-callback="onTurnstileSuccess"
           data-expired-callback="onTurnstileExpired"
           data-error-callback="onTurnstileExpired"></div>
    </div>

    <label class="ep-privacy">
      <input type="checkbox" id="epPrivacy" onchange="updateButtonState()">
      <span>Dichiaro di aver letto e accettato la privacy.</span>
    </label>

    <button type="submit" id="epSubmitBtn" class="ep-btn" disabled>Invia</button>
    <div id="epError" class="ep-error">Compila nome, email, completa la verifica e spunta la privacy.</div>
  </form>

  <div id="epSuccess" class="ep-success">La tua disiscrizione dalla newsletter è avvenuta.</div>
</div>

<script>
  const DEST_EMAIL = "truciolidikortech@gmail.com";
  const ENDPOINT_URL = "https://script.google.com/macros/s/AKfycby9AtzKoA8qnMfWtU453kcrzND3kbKEMtjyTgm1fyd17YbZ9Ec94TQSG33Hj3qe0tFcKg/exec";

  let turnstileToken = "";
  let isSubmitted = false;

  function onTurnstileSuccess(token) {
    turnstileToken = token || "";
    updateButtonState();
  }

  function onTurnstileExpired() {
    turnstileToken = "";
    updateButtonState();
  }

  function buildMessage() {
    const name = document.getElementById("epName").value.trim() || "[nome]";
    const email = document.getElementById("epEmail").value.trim() || "[email]";
    const reasons = Array.from(document.querySelectorAll(".ep-reason:checked")).map(c => "- " + c.value);
    const reasonsText = reasons.length ? reasons.join("\n") : "- Nessun motivo selezionato";

    return `Buongiorno Alessandro, vorrei richiedere l'annullamento della newsletter su Essenza Poetica.\n\n` +
           `Io mi chiamo ${name}, questa è la mia mail: ${email}.\n\n` +
           `Motivi:\n${reasonsText}`;
  }

  function updatePreview() {
    document.getElementById("epPreview").textContent = buildMessage();
  }

  function updateButtonState() {
    const privacyChecked = document.getElementById("epPrivacy").checked;
    document.getElementById("epSubmitBtn").disabled = isSubmitted || !(privacyChecked && turnstileToken);
  }

  async function handleUnsub(event) {
    event.preventDefault();
    const honeypot = document.getElementById("epWebsite").value.trim();
    if (honeypot) return false;

    const name = document.getElementById("epName").value.trim();
    const email = document.getElementById("epEmail").value.trim();
    const privacy = document.getElementById("epPrivacy").checked;
    const errorEl = document.getElementById("epError");
    const btn = document.getElementById("epSubmitBtn");

    if (!name || !email || !privacy || !turnstileToken) {
      errorEl.textContent = "Compila nome, email, completa la verifica di sicurezza e spunta la privacy.";
      errorEl.style.display = "block";
      return false;
    }

    errorEl.style.display = "none";
    btn.disabled = true;
    btn.textContent = "Invio in corso...";

    const message = buildMessage();

    try {
      await fetch(ENDPOINT_URL, {
        method: "POST",
        mode: "no-cors",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          to: DEST_EMAIL,
          subject: "Disiscrizione Newsletter - Essenza Poetica",
          name,
          email,
          privacyAccepted: true,
          message,
          turnstileToken
        })
      });

      isSubmitted = true;
      document.getElementById("epSuccess").style.display = "block";
      btn.textContent = "Inviato";
    } catch (err) {
      errorEl.textContent = "Errore durante l'invio automatico. Riprova tra poco.";
      errorEl.style.display = "block";
      btn.textContent = "Invia";
      updateButtonState();
    }

    return false;
  }

  updatePreview();
  updateButtonState();
</script>
</body>
</html>
