<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,50:6d28d9,100:8b5cf6&height=190&section=header&text=Shrinjali%20Kumar&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=ZK%20cryptography%20%C2%B7%20Web3%20%C2%B7%20open%20source%20systems&descSize=17&descAlignY=58&animation=fadeIn" alt="Shrinjali Kumar" width="100%" />
</p>

<p align="center">
  <a href="https://shrinjali.vercel.app">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3200&pause=900&color=8B5CF6&center=true&vCenter=true&width=640&lines=79+merged+PRs+upstream%2C+71+of+them+in+OpenPrinting;Proving+things+without+revealing+them+(ZK);Shipping+on+Midnight%2C+Stellar+and+EVM;CSE+%40+IEM+Kolkata+%C2%B7+hackathon+winner" alt="typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://shrinjali.vercel.app"><img src="https://img.shields.io/badge/Portfolio-shrinjali.vercel.app-8b5cf6?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/shrinjali/"><img src="https://img.shields.io/badge/LinkedIn-shrinjali-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/Shrinjali2"><img src="https://img.shields.io/badge/X-@Shrinjali2-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:shrinjalik@gmail.com"><img src="https://img.shields.io/badge/Email-say%20hi-ea4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://leetcode.com/u/shrinjali/"><img src="https://img.shields.io/badge/LeetCode-shrinjali-ffa116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
</p>

---

### 👋 Hi, I'm Shrinjali

I'm a second-year CSE student at **IEM Kolkata**. I build privacy-first systems: zero-knowledge credentials, on-chain protocols, and AI agents that can act on their own without anyone having to trust them blindly. Most weeks you'll find me in C, digging through printing-stack internals for **OpenPrinting**.

- 🔬 **Research Intern** at ISI Kolkata · **AI/ML Research Intern** at ONGC (NL→SQL agents over well data)
- 🧪 **Undergraduate researcher** at IEM Research Foundation, working on collusion-resistant ZK credentials ([CRCS](https://github.com/rue19/ZKP-CRCS))
- 🏆 **Joint First Prize**, ISEA Hackathon 2026 (MeitY, at ISI Kolkata) · **Winner**, Ledger N3XT Bounty · **1st Solana track**, Hexafalls MLH
- 📣 Social Media Lead @ GDG IEM · Treasurer @ IEM Toastmasters · Rise In Inner Circle
- 💬 Ask me about: Compact/Midnight circuits, Groth16 & Circom, Soroban, CUPS raster internals, fuzzing

---

### 🖨️ Open source: OpenPrinting

<table>
<tr>
<td width="62%" valign="top">

**71 merged PRs across 25 OpenPrinting repositories**, plus [accordproject](https://github.com/accordproject) and [metacall](https://github.com/metacall).

- **Fixed [CUPS #1857](https://github.com/OpenPrinting/cups/issues/1857)**: `cupsRasterReadPixels()` / `WritePixels()` now handle several whole lines per call. Merged into CUPS and backported through `cups-snap` and the Ghostscript, Gutenprint, HPLIP and PostScript printer apps
- **Built [`raster-driver-check`](https://github.com/rue19/raster-driver-check)**, which runs real distro printer drivers against different libcups builds and diffs the output byte for byte so regressions like #1857 get caught before users hit them
- **OpenSSL 4 build fix** in both `cups` and `libcups`
- Moved four printer-app snaps to **core26** and made them build from upstream master
- **Least-privilege CI permissions** rolled out across 20+ repos
- In review: **OSS-Fuzz fuzzers** for raster round-trips, PAPPL's SNMP / device-ID / form parsers, `go-mfp` and `ipp-usb`

</td>
<td width="38%" valign="top">

**Elsewhere**

- 🧩 [`zed-metacall`](https://github.com/rue19/zed-metacall): Zed extension for MetaCall's polyglot LSP (Rust, SHA-256-verified binary downloads)
- 📜 accordproject: QuickJS sandbox, exact decimal arithmetic, and a determinism linter for `template-engine` (open)
- 🔐 hyperledger/fabric-private-chaincode: re-enabled the confidential-escrow tests (open)
- 🌱 22+ merged PRs during GSSoC & SSoC 2025, where I was also a GSSoC campus ambassador

<a href="https://github.com/pulls?q=is%3Apr+author%3Arue19+is%3Amerged+-user%3Arue19">→ every merged PR</a>

</td>
</tr>
</table>

---

### 🚀 Featured work

<table>
<tr>
<td width="50%" valign="top">

#### 🕵️ [MuleNet](https://github.com/rue19/mulenet)
Banks can prove *"≥ k institutions flagged this account as a mule"* without any of them learning who else flagged it. Uses a threshold OPRF (RFC 9497), anonymous Merkle-tree flags, and warrant-gated disclosure through 2-of-3 guardians.
<br/><sub>`Midnight` `Compact` `TypeScript` `ZK`</sub>

</td>
<td width="50%" valign="top">

#### 🤖 [KREDIT](https://github.com/rue19/KREDIT)
A privacy-preserving credit protocol for autonomous AI agents. ZK-proved behavioural claims turn into undercollateralised credit with hard on-chain spending limits. 15 circuits, 50 tests. ([EVM version](https://github.com/rue19/agentkredit): Circom + Groth16, 78 tests)
<br/><sub>`Midnight` `Compact` `Circom` `Solidity`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🪪 [CRCS](https://github.com/rue19/ZKP-CRCS) · 🥇 ISEA 2026
Collusion-resistant credentials: prove "over 18" or "income above X" to several verifiers, and even if they pool their transcripts they can't link you. Built with Groth16 over BN254, Poseidon commitments and (t,n) secret sharing.
<br/><sub>`Circom` `Groth16` `Research`</sub>

</td>
<td width="50%" valign="top">

#### 💧 [RAW$](https://github.com/rue19/raws-protocol) · [live](https://rawstellar.vercel.app)
A Stellar-native yield vault deployed on **mainnet**. Single-token deposits, auto-compounding keeper, and a *Net Effective Yield* metric (fees minus impermanent loss). 49/49 tests.
<br/><sub>`Soroban` `Rust` `Next.js` `Fastify`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### ⛽ [AetherDust](https://github.com/rue19/aetherdust)
Self-hostable gas sponsorship for Midnight DApps. Users with zero DUST can still transact, and the developer controls budget, policy and abuse limits. Includes an API, a policy engine, a dashboard and Docker deploys.
<br/><sub>`TypeScript` `Midnight` `Drizzle` `Docker`</sub>

</td>
<td width="50%" valign="top">

#### 🛡️ [LedgerGuard](https://github.com/rue19/ledgerguard) · 🏆 Ledger N3XT
An AI treasury agent whose proposals go through a five-rule policy engine and are rendered as human-readable intents, then signed on a Ledger hardware wallet.
<br/><sub>`Claude` `Ledger` `JavaScript`</sub>

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it is |
|---|---|
| [BLACKOUT](https://github.com/rue19/BLACKOUT) | Chaos testing for a company's knowledge graph: shows what gets forgotten when a person or system disappears (Hack Hydra 2026) |
| [AgentMesh](https://github.com/rue19/agentmesh) | Multi-agent research with ERC-7715/7710 delegations and x402 pay-per-inference (MetaMask × Venice AI) |
| [NL2SQL Agent](https://github.com/rue19/nltosql) | Natural language → Oracle SQL over oil & gas data, with Gemini plus an offline Qwen fallback |
| [SentinelFi](https://github.com/rue19/sentinelfi) | AI guardian for Injective perp positions, with MCP and automated guardrails |
| [BloodChain](https://github.com/rue19/bloodchain) | Emergency blood-donor registry on Soroban |
| [Pardafaash](https://github.com/rue19/Pardafaash_App) | Deepfake detection across image, audio and video (EfficientNet-B5) |

</details>

---

### 🛠️ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,c,cpp,ts,js,python,java,solidity&theme=dark" alt="languages" /><br/>
  <img src="https://skillicons.dev/icons?i=react,nextjs,nodejs,fastapi,angular,tailwind,mongodb,postgres&theme=dark" alt="frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,docker,linux,git,githubactions,vercel,vscode&theme=dark" alt="tools" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Compact-Midnight-6366f1?style=flat-square" alt="Compact" />
  <img src="https://img.shields.io/badge/Circom-Groth16-8b5cf6?style=flat-square" alt="Circom" />
  <img src="https://img.shields.io/badge/Soroban-Stellar-0f172a?style=flat-square&logo=stellar&logoColor=white" alt="Soroban" />
  <img src="https://img.shields.io/badge/OSS--Fuzz-libFuzzer-4285f4?style=flat-square&logo=google&logoColor=white" alt="OSS-Fuzz" />
  <img src="https://img.shields.io/badge/Snapcraft-core26-e95420?style=flat-square&logo=snapcraft&logoColor=white" alt="Snapcraft" />
</p>

---

### 📊 GitHub

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=rue19&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=8b5cf6&icon_color=8b5cf6&text_color=c9d1d9&ring_color=8b5cf6" />
    <img height="170" src="https://github-readme-stats.vercel.app/api?username=rue19&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&title_color=6d28d9&icon_color=6d28d9&ring_color=6d28d9" alt="GitHub stats" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=rue19&hide_border=true&background=0d1117&ring=8b5cf6&fire=8b5cf6&currStreakLabel=8b5cf6&sideLabels=c9d1d9&currStreakNum=ffffff&sideNums=ffffff&dates=8b949e" />
    <img height="170" src="https://streak-stats.demolab.com?user=rue19&hide_border=true&ring=6d28d9&fire=6d28d9&currStreakLabel=6d28d9" alt="GitHub streak" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rue19/rue19/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/rue19/rue19/output/github-snake.svg" alt="contribution snake" />
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,50:6d28d9,100:1e1b4b&height=110&section=footer" width="100%" alt="" />
</p>
