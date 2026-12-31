# Terminal Aman — Solana Trading Terminal with Token Safety Scores

Phase C of the BountyCard ID suite, built for the [Vibed Hackathon](https://vibed.cards/hackathon)
on Solana by [Robetz1487](https://github.com/robetz1487), a solo smart-contract security
researcher from Indonesia. Track: Social trading.

**Terminal Aman** ("Safe Terminal") is a Bahasa Indonesia companion page for a Vibed
white-label trading terminal, adding the layer a security researcher would want before any
trade: a transparent 0–100 token safety score. No profit promises, no buy recommendations —
the score only surfaces structural risk: rug pulls, unlimited minting, unilateral freezes,
holder concentration, and thin liquidity.

> **Demo mode:** this static page runs an interactive demo with clearly marked fictional
> sample tokens, a score simulator, and a fee calculator. No real trade happens here. The
> real terminal runs on Vibed's hosted link (`vibed.cards/t/<name>`) after partner-panel
> setup, which is an account-owner step that has not been done yet — so no official hosted
> link exists at the time of writing, and the page says so plainly.

## The safety score (100 points)

| Factor | Weight | What it catches |
|---|---|---|
| Liquidity | 25 | Thin pools you cannot exit; price moved by one wallet |
| Mint authority | 20 | Deployer can still inflate supply at will |
| Freeze authority | 15 | Deployer can freeze your tokens so they cannot be sold |
| Holder concentration | 25 | Top-10 wallets controlling most of the supply |
| Token age | 15 | Days-old tokens that have survived nothing yet |

Bands: 80+ relatively low structural risk, 50–79 caution, below 50 high structural risk.
A high score is **not** a safety guarantee and says nothing about price direction.

## How it maps to the Vibed Terminal API

Verified from public docs (vibed.cards/llms.txt, "Terminal API" section, read 2026-12-31):

- Setup in the partner panel (vibed.cards/developers, Terminal tab): name, logo, accent
  colour, builder fee **0–1.8% per trade** paid in USDC straight to the payout wallet in the
  same transaction; Vibed adds **0.2%**. Proposed Terminal Aman fee: 0.5% (0.7% total).
- Hosted terminal at `https://vibed.cards/t/<your-name>` plus a publishable key
  (`pk_term_…`, header `x-vibed-key`, safe in a browser, CORS open) for embedding in your
  own app. Base URL `https://vibed.cards/api/v1/terminal`.
- `GET /config` — brand and total fee. `GET /tokens`, `GET /search` — token list/search with
  price, market cap, liquidity, holders. `GET /tokens/{mint}` plus `/candles`, `/trades`,
  `/holders` — the data behind the score's liquidity and concentration factors.
- `POST /quote` — exact amounts and fee before signing (buy $1–$10,000 USDC; sells pay out
  USDC). `POST /build` — transaction for the user's own wallet to sign unchanged.
  `POST /submit` — sends the signed transaction and counts the trade.
- The user's wallet (Phantom, Solflare, Backpack) signs every trade; Vibed never holds user
  funds. Buys pay USDC, sells pay out USDC, and the wallet needs a little SOL for network fees.
- Honest limits: the Terminal API does not itself expose mint/freeze authority or token age —
  those score factors come from Solana on-chain data. There is no sandbox mentioned for the
  terminal; rate limit errors return 429.

## The suite

- **Phase A — BountyCard ID (live):** Telegram card bot [@BountyCardIDBot](https://t.me/BountyCardIDBot),
  [join link](https://vibed.cards/join/bountycardid),
  [landing page](https://robetz1487.github.io/bountycard-id/).
- **Phase B — ShieldCard (live):** disposable online cards via the Cards API,
  [demo](https://robetz1487.github.io/shieldcard/).
- **Phase C — Terminal Aman (this repo):** trading terminal with token safety scores.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Static single page, no dependencies, ready for GitHub Pages.

---

# Terminal Aman (Bahasa Indonesia)

Fase C dari suite BountyCard ID untuk Vibed Hackathon di Solana, track Social trading.
Terminal Aman adalah terminal trading white-label Vibed dengan skor keamanan token 0–100
berbahasa Indonesia: likuiditas (25), mint authority (20), freeze authority (15), konsentrasi
holder (25), umur token (15). Tanpa janji keuntungan dan tanpa rekomendasi beli.

Halaman ini mode demo dengan token contoh fiktif yang jelas ditandai; tidak ada transaksi
sungguhan. Terminal sungguhan berjalan di link hosted Vibed setelah setup tab Terminal di
partner panel oleh pemilik akun — langkah itu belum dilakukan, jadi link resmi belum ada dan
halaman menyatakannya apa adanya. Fee usulan: builder 0,5% + Vibed 0,2% = total 0,7% per trade,
di luar slippage, dampak harga, dan fee jaringan Solana.
