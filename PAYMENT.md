<!--
  Payment Page - Single-file HTML (Blue theme, responsive, logo)
  Instructions:
  1) Replace placeholders:
     - YOUR_PAYPAL_LINK -> your PayPal.me or PayPal checkout link
     - YOUR_WALLET_ADDRESS -> your crypto wallet address
     - YOUR_QR_IMAGE_URL -> direct link to the QR image (.png/.jpg)
     - <title> and meta as desired
  2) Save this file as index.html and push to a GitHub repo named: username.github.io
     or create a repo and enable GitHub Pages (main branch, / (root)).
  3) Access your site at https://username.github.io

  Notes:
  - This file is fully client-side: no VPS or backend required.
  - Images should be hosted on a static host (GitHub, Imgur, or any CDN). For the logo,
    you can keep the inline SVG or replace the <img> src with your uploaded logo URL.
-->

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Payment Information</title>
  <meta name="description" content="Secure payment page - PayPal, Crypto, QR.">
  <style>
    :root{
      --bg:#0b1220;
      --card:#0f1724;
      --muted:#9aa6bf;
      --accent:#2ea0ff; /* blue */
      --accent-2:#1e70d1;
      --glass: rgba(255,255,255,0.03);
      --radius:14px;
      --maxw:920px;
      --shadow: 0 6px 20px rgba(2,6,23,0.7);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    body{
      margin:0; background: linear-gradient(180deg,var(--bg), #071124); color:#e6eef8; min-height:100vh; display:flex; align-items:center; justify-content:center; padding:36px;
    }
    .wrap{width:100%; max-width:var(--maxw);}

    header{display:flex; gap:18px; align-items:center; margin-bottom:18px}
    .logo{display:flex; gap:12px; align-items:center}
    .brand-name{font-weight:700; font-size:20px; letter-spacing:0.2px}
    .sub{color:var(--muted); font-size:13px}

    .grid{display:grid; grid-template-columns: 1fr 360px; gap:20px}
    @media (max-width:880px){.grid{grid-template-columns:1fr} .side{order:-1}}

    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); padding:26px; border-radius:var(--radius); box-shadow:var(--shadow); border:1px solid rgba(255,255,255,0.03)}

    h1{margin:0; font-size:22px}
    p.lead{color:var(--muted); margin-top:8px}

    .section{margin-top:18px}
    .pay-btn{display:inline-flex; gap:10px; align-items:center; background:linear-gradient(90deg,var(--accent),var(--accent-2)); padding:12px 14px; border-radius:10px; color:white; text-decoration:none; font-weight:600}

    .field{background:var(--glass); padding:14px; border-radius:10px; display:flex; align-items:center; justify-content:space-between; gap:12px}
    .field .left{flex:1}
    .muted{color:var(--muted)}
    .copy-btn{background:transparent; border:1px solid rgba(255,255,255,0.06); padding:8px 10px; border-radius:8px; cursor:pointer; color:var(--accent); font-weight:600}

    .crypto-list{display:flex; flex-direction:column; gap:10px}
    .small{font-size:13px}

    .side{display:flex; flex-direction:column; gap:14px}
    .qr{display:block; width:100%; border-radius:10px; overflow:hidden; border:1px solid rgba(255,255,255,0.04)}
    .qr img{width:100%; height:auto; display:block}

    footer{margin-top:14px; color:var(--muted); font-size:13px}

    /* toast */
    .toast{position:fixed; right:20px; bottom:20px; background:#0b1220; color:white; padding:12px 16px; border-radius:10px; border:1px solid rgba(255,255,255,0.04); box-shadow:0 8px 30px rgba(0,0,0,0.6); display:none}

    /* logo svg sizing */
    .logo svg{width:46px; height:46px}

    .badge{background:rgba(255,255,255,0.03); padding:6px 10px; border-radius:999px; font-weight:700}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo">
        <!-- Inline SVG logo: replace or keep -->
        <svg viewBox="0 0 48 48" fill="none" xmlns="http://www.w3.org/2000/svg" aria-hidden>
          <rect width="48" height="48" rx="10" fill="url(#g)" />
          <defs>
            <linearGradient id="g" x1="0" x2="1" y1="0" y2="1">
              <stop offset="0" stop-color="#2ea0ff" />
              <stop offset="1" stop-color="#1e70d1" />
            </linearGradient>
          </defs>
          <g transform="translate(8,8) scale(0.8)" fill="#fff">
            <path d="M12 2a10 10 0 100 20 10 10 0 000-20zm-1 5v6l5 3" fill-opacity="0.95"/>
          </g>
        </svg>
        <div>
          <div class="brand-name">Payment Gateway</div>
          <div class="sub">Secure · Fast · No server needed</div>
        </div>
      </div>
      <div style="margin-left:auto; display:flex; gap:10px; align-items:center">
        <span class="badge">Blue Theme</span>
      </div>
    </header>

    <main class="grid">
      <section class="card">
        <h1>💳 Payment Information</h1>
        <p class="lead">Choose a payment option below. After payment, please upload or send your proof of transaction.</p>

        <div class="section">
          <div style="display:flex; align-items:center; gap:12px; margin-bottom:10px">
            <strong style="font-size:15px">Pay via PayPal</strong>
            <span class="muted small">(secure checkout)</span>
          </div>
          <div class="field">
            <div class="left">
              <div class="small muted">PayPal</div>
              <div style="font-weight:700; margin-top:6px">Pay with PayPal</div>
            </div>
            <!-- Replace YOUR_PAYPAL_LINK below -->
            <a class="pay-btn" id="paypalBtn" href="https://paypal.me/YOUR_PAYPAL_LINK" target="_blank" rel="noopener">PayPal →</a>
          </div>
        </div>

        <div class="section">
          <div style="display:flex; align-items:center; gap:12px; margin-bottom:10px">
            <strong style="font-size:15px">Crypto</strong>
            <span class="muted small">(USDT, BTC, ETH)</span>
          </div>

          <div class="crypto-list">
            <div class="field">
              <div class="left">
                <div class="muted small">USDT (TRC20 / ERC20)</div>
                <div style="font-weight:700; margin-top:6px" id="addr-usdt">YOUR_WALLET_ADDRESS</div>
                <div class="muted small">Double-check network before sending.</div>
              </div>
              <div style="display:flex; flex-direction:column; gap:8px; align-items:flex-end">
                <button class="copy-btn" data-copy="addr-usdt">Copy</button>
                <a class="copy-btn" href="#qr" onclick="document.getElementById('qr').scrollIntoView({behavior:'smooth'})">QR</a>
              </div>
            </div>

            <div class="field">
              <div class="left">
                <div class="muted small">BTC</div>
                <div style="font-weight:700; margin-top:6px" id="addr-btc">YOUR_BTC_ADDRESS</div>
              </div>
              <div style="display:flex; flex-direction:column; gap:8px; align-items:flex-end">
                <button class="copy-btn" data-copy="addr-btc">Copy</button>
              </div>
            </div>

            <div class="field">
              <div class="left">
                <div class="muted small">ETH</div>
                <div style="font-weight:700; margin-top:6px" id="addr-eth">YOUR_ETH_ADDRESS</div>
              </div>
              <div style="display:flex; flex-direction:column; gap:8px; align-items:flex-end">
                <button class="copy-btn" data-copy="addr-eth">Copy</button>
              </div>
            </div>

          </div>
        </div>

        <div class="section">
          <strong style="font-size:15px">Notes</strong>
          <ul style="color:var(--muted); margin-top:8px">
            <li>Please include your name or invoice note in the transaction description.</li>
            <li>Crypto transfers are irreversible — confirm the address & network.</li>
            <li>After payment, send proof (screenshot/txid) to our Discord or email.</li>
          </ul>
        </div>

        <footer>
          <div>Need help? Contact support or reply on Discord with your payment proof.</div>
        </footer>
      </section>

      <aside class="side">
        <div class="card" id="qr">
          <div style="display:flex; align-items:center; justify-content:space-between; margin-bottom:8px">
            <div>
              <strong>📲 Quick Pay (QR)</strong>
              <div class="muted small">Scan to pay</div>
            </div>
            <div class="muted small">Tip: Save QR to phone</div>
          </div>
          <div class="qr">
            <!-- Replace YOUR_QR_IMAGE_URL below with direct image link (.png/.jpg) -->
            <img src="YOUR_QR_IMAGE_URL" alt="QR code for payment" onerror="this.style.opacity=0.6; this.previousSibling&&this.previousSibling.remove();">
          </div>
          <div style="margin-top:10px; display:flex; gap:8px">
            <button class="copy-btn" onclick="downloadQR()">Download QR</button>
            <a class="copy-btn" href="https://paypal.me/YOUR_PAYPAL_LINK" target="_blank">PayPal</a>
          </div>
        </div>

        <div class="card">
          <div style="display:flex; align-items:center; gap:10px; margin-bottom:8px">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5" stroke="#9aa6bf" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/></svg>
            <div>
              <strong>Security</strong>
              <div class="muted small">No personal data stored. Client-side only.</div>
            </div>
          </div>
          <div class="muted small">This page is a static page; do not share private keys. Always verify addresses before sending crypto.</div>
        </div>

      </aside>
    </main>
  </div>

  <div class="toast" id="toast">Copied to clipboard</div>

  <script>
    // Copy to clipboard logic
    document.querySelectorAll('[data-copy]').forEach(btn => {
      btn.addEventListener('click', async e => {
        const id = e.currentTarget.getAttribute('data-copy');
        const el = document.getElementById(id);
        if (!el) return;
        const text = el.textContent.trim();
        try{
          await navigator.clipboard.writeText(text);
          showToast('Copied: ' + (text.length>40? text.slice(0,40)+'...': text));
        }catch(err){
          // fallback
          const ta = document.createElement('textarea'); ta.value = text; document.body.appendChild(ta); ta.select(); try{ document.execCommand('copy'); showToast('Copied'); }catch(e){ alert('Copy failed: '+e); } ta.remove();
        }
      })
    })

    function showToast(msg){
      const t = document.getElementById('toast'); t.textContent = msg; t.style.display = 'block'; setTimeout(()=>t.style.display='none',2200);
    }

    function downloadQR(){
      const img = document.querySelector('#qr img');
      if(!img || !img.src) { alert('No QR image provided. Replace YOUR_QR_IMAGE_URL in the HTML.'); return; }
      const link = document.createElement('a'); link.href = img.src; link.download = 'payment-qr.png'; document.body.appendChild(link); link.click(); link.remove();
    }

    // smooth scroll on load hash
    if(location.hash) {
      const el = document.querySelector(location.hash);
      if(el) el.scrollIntoView({behavior:'smooth'});
    }
  </script>
</body>
</html>
