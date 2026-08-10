<h1 align="center">Nova Studios</h1>

<p align="center">
  Complete software for small businesses — the storefront, the back-office that
  runs the operation, and the mobile app.<br/>
  Not a template, and not one slice of the job handed to someone else.
</p>

<p align="center">
  <a href="https://albertsgold.vercel.app"><strong>Live demo</strong></a> ·
  <a href="#selected-work">Selected work</a> ·
  <a href="#how-i-work">How I work</a>
</p>

<br/>

## Selected work

### Albert's Gold and Silver — bullion platform

<a href="https://albertsgold.vercel.app">
  <img src="assets/featured-gold.png" alt="Albert's Gold and Silver storefront" width="100%"/>
</a>

Storefront, staff portal and mobile app for a precious-metals dealer, all
reading a single live market feed. Gold is polled from the market and cached
server-side, so one upstream call serves every visitor — and when the provider
goes down the site falls back and says so rather than showing a broken price.

<table>
<tr>
<td width="50%">
  <img src="assets/featured-hedging.png" alt="Hedging calculator" width="100%"/>
  <p><strong>End-of-day hedging</strong><br/>
  The part a dealer actually loses money on. Selling metal leaves the dealer
  short — stock has left the vault and must be replaced. The calculator nets
  the day's committed orders and states what to trade to flatten before close.
  Gold and silver are hedged separately; they settle in different contract sizes.</p>
</td>
<td width="50%">
  <img src="assets/featured-app.png" alt="Mobile application" width="100%"/>
  <p><strong>Mobile</strong><br/>
  The same data on a phone — approvals, exposure, vault levels. Shown at real
  device viewports including a foldable in both cover and unfolded states, so
  the responsive behaviour is demonstrated rather than asserted.</p>
</td>
</tr>
</table>

<sub><code>Next.js 14</code> · <code>TypeScript</code> · <code>Tailwind</code> · <code>real-time market data</code> — <a href="https://github.com/viralfaceless25-sketch/gold-website">Source</a> · <a href="https://albertsgold.vercel.app">Live</a></sub>

<br/>

### Maitri Diamond Inventory — multi-office sales system

Shared inventory across three offices. Sales reps browse combined stock and
raise review-first requests; inventory staff scan, partially fulfil and confirm
them in real time. One login system spanning reps, inventory and administrators.

<sub><code>inventory management</code> · <code>role-based access</code> · <code>B2B</code> — <a href="https://github.com/viralfaceless25-sketch/DIMS-Diamond-Inventory-sales-Management-System-">Source</a></sub>

<br/>

### Avatar Companion — native macOS agent

A draggable, always-on-top desktop companion built natively for macOS, with
app-agnostic discovery, consent gating before any action, and an audit trail.

<sub><code>Swift</code> · <code>macOS</code> · <code>agent design</code> — <a href="https://github.com/viralfaceless25-sketch/-OSPA-OSPetAgent.">Source</a></sub>

<br/>

## Also built

| Project | What it is | Stack |
|---|---|---|
| [arch-jewelers](https://github.com/viralfaceless25-sketch/arch-jewelers) | Wholesale jewellery B2B catalogue and retailer onboarding | Next.js · TypeScript |
| [Gjw_website](https://github.com/viralfaceless25-sketch/Gjw_website) | Headless Shopify storefront | Hydrogen · Remix · GraphQL |
| [megaicesite](https://github.com/viralfaceless25-sketch/megaicesite) | Delivery site with a 3D hero | React Three Fiber · WebGL |
| [gym-app](https://github.com/viralfaceless25-sketch/gym-app) | Cross-platform mobile authentication | Expo · Firebase |
| [orbit-os](https://github.com/viralfaceless25-sketch/orbit-os) | Desktop environment in the browser | Next.js |
| [fantasy-diamonds](https://github.com/viralfaceless25-sketch/fantasy-diamonds) | Static-first retail storefront | Astro |
| [ai-account-dashboard](https://github.com/viralfaceless25-sketch/ai-account-dashboard) | Desktop app tracking AI usage and spend | Electron · React |

<br/>

## How I work

**Understand the money first.** I learn how the business actually makes and
loses money before writing anything. For a bullion dealer that meant the
hedging calculator. For a diamond wholesaler it meant a request flow that a
sales rep and an inventory clerk could both trust.

**Build things that degrade, not break.** External services fail. When the
market feed goes down, the site falls back to a known state and tells you which
feed it is on — it never presents a derived price as a live one.

**Verify against the rendered page.** Contrast, type size and layout are
measured in a real browser rather than assumed from the stylesheet.

<br/>

---

<p align="center">
  <sub>Open to project work · reach me through any repository's issues</sub>
</p>
