---
title: Home
---

<div class="hero">
  <div class="container">
    <div class="heroGrid">
      <div class="card heroCard reveal">
        <div class="kicker">
          <span class="dot" aria-hidden="true"></span>
          Open browser payment rails for creators, publishers, and developers
        </div>

        <h1>Monetize the open web without lock-in.</h1>
        <p class="lead">
          WebMonetization.ca is a practical technical reference for the W3C Web Monetization API, Open Payments wallet addresses, Interledger micropayment streaming, and privacy-preserving revenue patterns.
        </p>

        <div class="heroActions">
          <a class="btn primary" href="#tracks">{% include icons.html name="down" %} Explore tracks</a>
          <a class="btn" href="{{ '/guides/link-tag-setup/' | relative_url }}">Quickstart setup {% include icons.html name="chevron" %}</a>
          <a class="pill" href="https://webapplications.ca" rel="noopener">Web + mobile siblings ↗</a>
        </div>

        <div class="search" id="searchArea">
          <div class="searchbar" role="search">
            {% include icons.html name="search" %}
            <input id="searchInput" type="search" placeholder="Filter topics: link rel=monetization, Open Payments, ILP, revshare, receipts…" aria-label="Filter topics on page">
            <button class="clearBtn" id="clearSearchBtn" type="button" hidden>Clear</button>
          </div>

          <div class="filters" aria-label="Quick filters">
            <button class="fbtn active" type="button" data-filter="all">All</button>
            <button class="fbtn" type="button" data-filter="standards">Standards</button>
            <button class="fbtn" type="button" data-filter="guides">Guides</button>
            <button class="fbtn" type="button" data-filter="patterns">Patterns</button>
            <button class="fbtn" type="button" data-filter="payments">Payments</button>
          </div>
        </div>
      </div>

      <aside class="card sideCard reveal" aria-label="Core building blocks">
        <div class="sideTop">
          <strong>Core stack</strong>
          <span class="pill">Start here</span>
        </div>

        <div class="stackGrid" id="stackGrid">
          <a class="stackItem" href="{{ '/standards/web-monetization-api/' | relative_url }}" data-title="Web Monetization API" data-tags="w3c web monetization api link rel monetization event dom" data-cat="standards payments" style="--glow: rgba(5,150,105,.48)">
            <div class="meta">Browser Spec</div>
            <div class="title">Web Monetization API</div>
            <div class="desc">Declarative <code>&lt;link rel="monetization"&gt;</code> and <code>MonetizationEvent</code> streams.</div>
          </a>

          <a class="stackItem" href="{{ '/standards/open-payments-pointers/' | relative_url }}" data-title="Open Payments & Wallet Addresses" data-tags="open payments wallet address payment pointer https json-ld" data-cat="standards payments" style="--glow: rgba(217,119,6,.48)">
            <div class="meta">Account Layer</div>
            <div class="title">Open Payments</div>
            <div class="desc">HTTP-based wallet addresses, incoming payment grants, and multi-currency quotes.</div>
          </a>

          <a class="stackItem" href="{{ '/standards/interledger-protocol/' | relative_url }}" data-title="Interledger Protocol" data-tags="interledger ilp packet streaming settlement connectors" data-cat="standards payments" style="--glow: rgba(13,148,136,.48)">
            <div class="meta">Settlement Layer</div>
            <div class="title">Interledger (ILP)</div>
            <div class="desc">Packetized micro-value routing across wallets, banks, and currencies without silos.</div>
          </a>

          <a class="stackItem" href="{{ '/guides/link-tag-setup/' | relative_url }}" data-title="HTML & Static Site Setup" data-tags="html static site jekyll link tag verification setup" data-cat="guides" style="--glow: rgba(2,132,199,.48)">
            <div class="meta">Implementation</div>
            <div class="title">5-Minute Setup</div>
            <div class="desc">Add wallet tags to Jekyll, static sites, or SPAs and verify live payment events.</div>
          </a>
        </div>
      </aside>
    </div>
  </div>
</div>

<section id="tracks">
  <div class="container">
    <div class="sectionHead">
      <div>
        <h2>Learning tracks</h2>
        <p>Structured paths from adding a single HTML link tag to verifying incoming receipts and designing reader-friendly unlocks.</p>
      </div>
      <span class="pill" id="resultsPill">Showing all references</span>
    </div>

    <div class="tiles" id="trackTiles">
      <a class="tile reveal" href="{{ '/guides/link-tag-setup/' | relative_url }}" data-title="Publisher Quickstart" data-tags="quickstart html link tag wallet address jekyll static site" data-cat="guides" style="--glow: rgba(5,150,105,.46)">
        <div class="tileTop">
          <span class="badge"><span class="dot" style="background:linear-gradient(135deg,var(--a1),var(--a3))"></span>Foundation</span>
          <span class="pill">Track 01</span>
        </div>
        <h3>Publisher quickstart</h3>
        <p>Configure a compatible wallet address, embed <code>&lt;link rel="monetization"&gt;</code>, and test browser streaming.</p>
        <div class="links"><span class="chip">Wallet Address</span><span class="chip">HTML Tag</span><span class="chip">Testing</span></div>
      </a>

      <a class="tile reveal" href="{{ '/guides/receipt-verification/' | relative_url }}" data-title="Event Streams & Verification" data-tags="monetizationevent incoming payment verification open payments api" data-cat="guides payments" style="--glow: rgba(217,119,6,.44)">
        <div class="tileTop">
          <span class="badge"><span class="dot" style="background:linear-gradient(135deg,var(--a2),var(--a1))"></span>Protocol</span>
          <span class="pill">Track 02</span>
        </div>
        <h3>Event streams &amp; verification</h3>
        <p>Listen to <code>monetization</code> DOM events and validate incoming payment receipts server-side via Open Payments.</p>
        <div class="links"><span class="chip">DOM Events</span><span class="chip">Incoming Payments</span><span class="chip">Anti-Spoof</span></div>
      </a>

      <a class="tile reveal" href="{{ '/patterns/ad-free-hybrid/' | relative_url }}" data-title="Sustainable Revenue Design" data-tags="ad-free hybrid membership tipping revshare creator economy" data-cat="patterns" style="--glow: rgba(13,148,136,.42)">
        <div class="tileTop">
          <span class="badge"><span class="dot" style="background:linear-gradient(135deg,var(--a3),var(--a4))"></span>Product</span>
          <span class="pill">Track 03</span>
        </div>
        <h3>Sustainable revenue design</h3>
        <p>Combine streaming micropayments, one-time tips, and clean ad-free experiences without invasive tracking.</p>
        <div class="links"><span class="chip">Ad-Free</span><span class="chip">Micro-Tips</span><span class="chip">Revshare</span></div>
      </a>
    </div>
  </div>
</section>

<section id="standards">
  <div class="container">
    <div class="sectionHead">
      <div>
        <h2>Standards &amp; protocol stack</h2>
        <p>How browser APIs, HTTP wallet endpoints, and packetized settlement work together across providers.</p>
      </div>
      <span class="pill">4 specifications</span>
    </div>

    <div class="featured" id="standardCards">
      <a class="featureCard reveal" href="{{ '/standards/web-monetization-api/' | relative_url }}" data-title="Web Monetization API" data-tags="w3c web monetization api link rel monetization event dom" data-cat="standards payments">
        <div class="featureTop">
          <span class="tag mono">W3C WICG</span>
          <span class="pill">Standard {% include icons.html name="arrow-up-right" %}</span>
        </div>
        <h3>Web Monetization API</h3>
        <p>Browser-native declarative payment streaming via <code>&lt;link rel="monetization"&gt;</code>, multi-tag support, and <code>MonetizationEvent</code>.</p>
        <div class="metaRow">
          <span class="kpi">HTML &lt;link&gt;</span>
          <span class="kpi">MonetizationEvent</span>
        </div>
      </a>

      <a class="featureCard reveal" href="{{ '/standards/open-payments-pointers/' | relative_url }}" data-title="Open Payments & Wallet Addresses" data-tags="open payments wallet address payment pointer https json" data-cat="standards payments">
        <div class="featureTop">
          <span class="tag mono">REST / GNAP</span>
          <span class="pill">Standard {% include icons.html name="arrow-up-right" %}</span>
        </div>
        <h3>Open Payments &amp; Wallet Addresses</h3>
        <p>Resolving <code>https://wallet.example/alice</code> endpoints, creating incoming payment resources, and scoped authorization grants.</p>
        <div class="metaRow">
          <span class="kpi">Wallet Addresses</span>
          <span class="kpi">Incoming Payments</span>
        </div>
      </a>

      <a class="featureCard reveal" href="{{ '/standards/interledger-protocol/' | relative_url }}" data-title="Interledger Protocol (ILP)" data-tags="interledger ilp stream packet routing currency conversion" data-cat="standards payments">
        <div class="featureTop">
          <span class="tag mono">ILPv4 / STREAM</span>
          <span class="pill">Standard {% include icons.html name="arrow-up-right" %}</span>
        </div>
        <h3>Interledger Protocol (ILP)</h3>
        <p>How STREAM multiplexes tiny payment packets across independent ledgers and currencies with cryptographic fulfillment.</p>
        <div class="metaRow">
          <span class="kpi">Packet Routing</span>
          <span class="kpi">FX Connectors</span>
        </div>
      </a>

      <a class="featureCard reveal" href="{{ '/standards/web-payments-api/' | relative_url }}" data-title="W3C Payment Request API" data-tags="w3c payment request api checkout browser one-time" data-cat="standards payments">
        <div class="featureTop">
          <span class="tag mono">W3C Rec</span>
          <span class="pill">Standard {% include icons.html name="arrow-up-right" %}</span>
        </div>
        <h3>W3C Payment Request API</h3>
        <p>Comparing continuous Web Monetization streams with discrete checkout flows using the W3C Payment Request API.</p>
        <div class="metaRow">
          <span class="kpi">Discrete Checkout</span>
          <span class="kpi">Complement</span>
        </div>
      </a>
    </div>
  </div>
</section>

<section id="guides">
  <div class="container">
    <div class="sectionHead">
      <div>
        <h2>Implementation guides</h2>
        <p>Step-by-step engineering documentation for integrating, verifying, and splitting web monetization streams.</p>
      </div>
      <span class="pill">4 guides live</span>
    </div>

    <div class="featured" id="guideCards">
      <a class="featureCard reveal" href="{{ '/guides/link-tag-setup/' | relative_url }}" data-title="Adding Web Monetization to HTML & Jekyll" data-tags="html jekyll static site link rel monetization setup csp" data-cat="guides">
        <div class="featureTop">
          <span class="tag">Integration</span>
          <span class="pill">Guide • 6 min</span>
        </div>
        <h3>Adding Web Monetization to HTML &amp; Jekyll</h3>
        <p>Page-level vs. site-wide wallet tags, Content Security Policy (<code>monetization-src</code>) headers, and iframe delegation.</p>
        <div class="metaRow">
          <span class="kpi">&lt;link rel="monetization"&gt;</span>
          <span class="kpi">CSP Headers</span>
        </div>
      </a>

      <a class="featureCard reveal" href="{{ '/guides/receipt-verification/' | relative_url }}" data-title="Listening to Events & Verifying Receipts" data-tags="monetizationevent incomingpayment verification server security" data-cat="guides payments">
        <div class="featureTop">
          <span class="tag">Security</span>
          <span class="pill">Guide • 7 min</span>
        </div>
        <h3>Listening to Events &amp; Verifying Receipts</h3>
        <p>Handling <code>amountSent</code> updates in JavaScript and querying <code>incomingPayment</code> URLs to prevent client-side spoofing.</p>
        <div class="metaRow">
          <span class="kpi">incomingPayment</span>
          <span class="kpi">Server Verification</span>
        </div>
      </a>

      <a class="featureCard reveal" href="{{ '/guides/probabilistic-revshare/' | relative_url }}" data-title="Probabilistic Revenue Sharing" data-tags="probabilistic revenue sharing revshare multi-author contributors" data-cat="guides">
        <div class="featureTop">
          <span class="tag">Multi-Contributor</span>
          <span class="pill">Guide • 6 min</span>
        </div>
        <h3>Probabilistic revenue sharing</h3>
        <p>Splitting streaming revenue across co-authors, open-source maintainers, and guest contributors using weighted selection or multiple tags.</p>
        <div class="metaRow">
          <span class="kpi">Weighted Split</span>
          <span class="kpi">Co-Authors</span>
        </div>
      </a>

      <a class="featureCard reveal" href="{{ '/guides/canadian-creator-payouts/' | relative_url }}" data-title="Canadian & Cross-Border Payout Operations" data-tags="canada cad usd cross-border tax accounting payouts" data-cat="guides payments">
        <div class="featureTop">
          <span class="tag">Operations</span>
          <span class="pill">Guide • 6 min</span>
        </div>
        <h3>Canadian &amp; cross-border payout operations</h3>
        <p>Wallet provider selection, CAD/USD settlement considerations, GST/HST thresholds, and recordkeeping for Canadian publishers.</p>
        <div class="metaRow">
          <span class="kpi">CAD / USD Settlement</span>
          <span class="kpi">Recordkeeping</span>
        </div>
      </a>
    </div>
  </div>
</section>

<section id="patterns">
  <div class="container">
    <div class="sectionHead">
      <div>
        <h2>Monetization patterns</h2>
        <p>Product and UX architectures that respect reader attention while generating predictable, direct support.</p>
      </div>
      <a class="btn" href="#searchArea">Filter topics {% include icons.html name="chevron" %}</a>
    </div>

    <div class="tiles" id="patternTiles">
      <a class="tile reveal" href="{{ '/patterns/streaming-micropayments/' | relative_url }}" data-title="Streaming Micropayments & Tipping" data-tags="streaming micropayments tipping continuous active tab" data-cat="patterns payments" style="--glow: rgba(5,150,105,.44)">
        <div class="tileTop">
          <span class="badge"><span class="dot" style="background:linear-gradient(135deg,var(--a1),var(--a2))"></span>Real-Time</span>
          <span class="pill">Pattern</span>
        </div>
        <h3>Streaming micropayments &amp; tipping</h3>
        <p>Active-tab rate limiting, background pause behavior, and user-initiated one-time boosts directly from the browser toolbar.</p>
        <div class="links"><span class="chip">Active Tab</span><span class="chip">One-Time Tips</span><span class="chip">Zero Friction</span></div>
      </a>

      <a class="tile reveal" href="{{ '/patterns/ad-free-hybrid/' | relative_url }}" data-title="Ad-Free & Hybrid Membership" data-tags="ad-free hybrid membership progressive enhancement privacy" data-cat="patterns" style="--glow: rgba(217,119,6,.40)">
        <div class="tileTop">
          <span class="badge"><span class="dot" style="background:linear-gradient(135deg,var(--a2),var(--a3))"></span>Publishing</span>
          <span class="pill">Pattern</span>
        </div>
        <h3>Ad-free &amp; hybrid membership</h3>
        <p>Automatically hiding display ads, unlocking bonus downloads, or granting early access for Web Monetized visitors.</p>
        <div class="links"><span class="chip">Ad Removal</span><span class="chip">Bonus Content</span><span class="chip">Graceful Fallback</span></div>
      </a>

      <a class="tile reveal" href="{{ '/patterns/oss-docs-funding/' | relative_url }}" data-title="Open-Source & Documentation Funding" data-tags="open source documentation funding oss maintainers" data-cat="patterns" style="--glow: rgba(13,148,136,.38)">
        <div class="tileTop">
          <span class="badge"><span class="dot" style="background:linear-gradient(135deg,var(--a3),var(--a1))"></span>Developer Tools</span>
          <span class="pill">Pattern</span>
        </div>
        <h3>Open-source &amp; docs funding</h3>
        <p>Monetizing high-traffic technical documentation, reference datasets, and developer hubs passively per reading session.</p>
        <div class="links"><span class="chip">Docs Sites</span><span class="chip">Open Datasets</span><span class="chip">Maintainers</span></div>
      </a>
    </div>

    <div style="height:18px"></div>

    <div class="strip reveal" id="newsletter">
      <div>
        <strong>Get open web monetization updates.</strong>
        <span>Concise dispatches on W3C spec changes, Open Payments tooling, and creator revenue benchmarks.</span>
      </div>
      <form class="stripForm" data-mock-subscribe>
        <input type="email" required placeholder="you@domain.ca" aria-label="Email address">
        <button class="btn primary" type="submit">Subscribe</button>
      </form>
    </div>
  </div>
</section>

<section id="about">
  <div class="container">
    <div class="sectionHead">
      <div>
        <h2>About WebMonetization.ca</h2>
        <p>An open, vendor-neutral technical resource focused on browser-native payment standards and sustainable Canadian &amp; global web publishing.</p>
      </div>
      <span class="pill">12 reference pages live</span>
    </div>

    <div class="tiles">
      <div class="tile reveal" style="--glow: rgba(5,150,105,.36)">
        <div class="tileTop">
          <span class="badge"><span class="dot" style="background:linear-gradient(135deg,var(--a1),var(--a3))"></span>Open Standards</span>
          <span class="pill">Interoperable</span>
        </div>
        <h3>No proprietary walled gardens</h3>
        <p>Built on W3C Web Monetization, Open Payments, and Interledger—so publishers and readers are never locked into a single processor.</p>
        <div class="links"><span class="chip">W3C</span><span class="chip">Open Payments</span><span class="chip">ILP</span></div>
      </div>

      <div class="tile reveal" style="--glow: rgba(217,119,6,.34)">
        <div class="tileTop">
          <span class="badge"><span class="dot" style="background:linear-gradient(135deg,var(--a2),var(--a1))"></span>Privacy First</span>
          <span class="pill">Zero Tracking</span>
        </div>
        <h3>Revenue without surveillance</h3>
        <p>Streaming payments compensate sites directly for reader attention without third-party ad cookies or behavioral profiling.</p>
        <div class="links"><span class="chip">No Ad Tech</span><span class="chip">Direct Value</span><span class="chip">Reader Trust</span></div>
      </div>

      <div class="tile reveal" style="--glow: rgba(13,148,136,.32)">
        <div class="tileTop">
          <span class="badge"><span class="dot" style="background:linear-gradient(135deg,var(--a3),var(--a2))"></span>Static-First</span>
          <span class="pill">Jekyll</span>
        </div>
        <h3>Built for fast static publishing</h3>
        <p>Works out of the box on Jekyll and GitHub Pages with build-time <code>/search.json</code> indexing and <code>/</code> command search.</p>
        <div class="links"><span class="chip">search.json</span><span class="chip">⌘K / /</span><span class="chip">Lightweight</span></div>
      </div>
    </div>
  </div>
</section>
