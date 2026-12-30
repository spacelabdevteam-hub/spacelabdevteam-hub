# 🌿 Space Journey Research Lab (`spacelabdevteam-hub`)

<p>
  <a href="https://doi.org/10.5281/zenodo.22756473"><img src="./assets/badges/doi.svg" alt="CERN Zenodo DOI 10.5281/zenodo.22756473" height="20" /></a>
  <a href="https://spacejourney.app/standards/sensory-impact-score/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss"><img src="./assets/badges/who.svg" alt="WHO Environmental Noise Guideline 53 dB Lden" height="20" /></a>
  <a href="https://space-journey-engine.spacelab-mcp.workers.dev/mcp"><img src="./assets/badges/mcp.svg" alt="Live MCP Server on Cloudflare Workers" height="20" /></a>
  <a href="https://glama.ai/mcp/connectors/dev.workers.spacelab-mcp.space-journey-engine/space-journey"><img src="https://glama.ai/mcp/connectors/dev.workers.spacelab-mcp.space-journey-engine/space-journey/badges/score.svg" alt="Space Journey MCP connector" height="20" /></a>
  <a href="https://glama.ai/mcp/servers/spacelabdevteam-hub/space-journey-mcp-engine"><img src="https://glama.ai/mcp/servers/spacelabdevteam-hub/space-journey-mcp-engine/badges/score.svg" alt="spacelabdevteam-hub/space-journey-mcp-engine MCP server" height="20" /></a>
  <br />
  <a href="https://github.com/spacelabdevteam-hub/space-journey-mcp-engine/blob/main/LICENSE"><img src="./assets/badges/license.svg" alt="Open Source MIT & Open Data CC-BY-4.0" height="20" /></a>
  <a href="https://huggingface.co/spacejourney"><img src="./assets/badges/huggingface.svg" alt="Hugging Face Open Datasets: spacejourney" height="20" /></a>
  <a href="https://huggingface.co/blog/spacejourney/measuring-urban-quiet-acoustic-telemetry-elevation"><img src="./assets/badges/paper.svg" alt="Technical Whitepaper: Sensory Impact Score v3.0" height="20" /></a>
  <a href="https://colab.research.google.com/github/spacelabdevteam-hub/sensory-impact-score-datasets/blob/main/explore_global_sensory_benchmark.ipynb"><img src="./assets/badges/colab.svg" alt="Reproducible Google Colab Benchmark Notebook" height="20" /></a>
  <br />
  <a href="https://spacejourney.app/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss"><img src="./assets/badges/web.svg" alt="Space Journey Official Web Portal" height="20" /></a>
  <a href="https://spacejourney.app/earth/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss"><img src="./assets/badges/sensory-earth.svg" alt="Sensory Earth 3D Globe — 227 Countries" height="20" /></a>
  <a href="https://github.com/spacelabdevteam-hub/space-journey-mcp-engine/discussions/5"><img src="./assets/badges/discussions.svg" alt="GitHub Discussions — Peer Review Debate #5" height="20" /></a>
</p>

Open acoustic standards, FAIR urban datasets, and vendor-neutral AI tools for quiet, contemplative travel. Aligned with WHO 53 dB Lden guidelines, archived at CERN Zenodo ([`10.5281/zenodo.22756473`](https://doi.org/10.5281/zenodo.22756473)), with 3,000+ monthly Hugging Face dataset downloads.

<div align="center">
  <a href="https://spacejourney.app/earth/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss">
    <img src="./assets/sensory-earth-continuous.gif" width="100%" alt="Sensory Earth — animated 3D globe preview; click to open the interactive experience" />
  </a>
  <p>
    <b>Technical Publication (Hugging Face Blog):</b>
    <a href="https://huggingface.co/blog/spacejourney/measuring-urban-quiet-acoustic-telemetry-elevation">
      <em>Measuring Urban Quiet: Acoustic Telemetry, Elevation Profiles, and the Open Sensory Impact Score (SIS v3.0)</em>
    </a>
    <br />
    <sub>Daniel Adolfo Duque Romero &amp; Space Lab Research Team · Permanent CERN Zenodo Archive: <a href="https://doi.org/10.5281/zenodo.22756473"><code>10.5281/zenodo.22756473</code></a></sub>
  </p>
</div>

---

## ⚡ Local-First & Vendor-Neutral Interoperability (Zero Lock-In)

All core specifications are plain Markdown (`SKILL.md`), standard JSON-RPC MCP, and CC-BY-4.0 open data. They run offline and locally with open-weights models (**Mistral, Llama, Ollama, OpenWebUI, OpenCode**) via `git clone` and Python `stdio`, as well as any hosted MCP client:

```bash
# Option A: Direct local clone (zero external registry required)
git clone https://github.com/spacelabdevteam-hub/space-journey-mcp-engine.git

# Option B: Optional 1-command convenience installer for npm-based agent harnesses
npx skills add spacelabdevteam-hub/space-journey-mcp-engine
npx skills add spacelabdevteam-hub/social-seo-agent-skill
```

---

## 🏛️ Open Digital Commons — Core Research & Infrastructure Repositories

| Repository | Layer | Purpose & Live Open Access |
| :--- | :---: | :--- |
| 🧠 **[`space-journey-mcp-engine`](https://github.com/spacelabdevteam-hub/space-journey-mcp-engine)** | **Open MCP + Skill** | Vendor-neutral Python `stdio` & Streamable HTTP MCP server (`v3.9.5`) for acoustic health, contemplative mobility, and civic/cultural interoperability (`https://space-journey-engine.spacelab-mcp.workers.dev/mcp`). |
| 🏆 **[`cultural-grounding-benchmark`](https://github.com/spacelabdevteam-hub/cultural-grounding-benchmark)** | **Open LLM Eval** | **380 trilingual evals (ES/EN/PT)** testing 13 cloud & local Ollama models on cultural hallucination, citation fidelity, and route integrity · [Live Gradio 5 Leaderboard](https://huggingface.co/spaces/spacejourney/cultural-grounding-leaderboard) |
| 📊 **[`sensory-impact-score-datasets`](https://github.com/spacelabdevteam-hub/sensory-impact-score-datasets)** | **Open Data (CC-BY-4.0)** | Verified acoustic (`dB`), photic (`lx`), and **ESA Copernicus DEM GLO-90** urban benchmarks across **6 capitals & 94 sanctuaries** + zero-dependency validators & Colab notebooks. |
| 🎮 **[`the-sensory-atlas-prototype`](https://github.com/spacelabdevteam-hub/the-sensory-atlas-prototype)** | **Spatial WebGL (`r170`)** | Modular Three.js isometric viewer connected live to FAIR datasets and Copernicus DEM relief · [Rome Atlas](https://spacejourney.app/play/roma-atlas/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss) |
| 🎵 **[`music-library-kit`](https://github.com/spacelabdevteam-hub/music-library-kit)** | **Data Portability** | Dependency-free CSV/JSON music metadata preparer with local browser worker & [Hugging Face Space](https://huggingface.co/spaces/spacejourney/music-library-kit). |
| 📰 **[`editorial-travel-guides`](https://github.com/spacelabdevteam-hub/editorial-travel-guides)** | **Editorial Open Index** | Structured heritage, nature & slow-travel guides index syncing autonomously to Hugging Face and MCP ([spacejourney.app/editorial/](https://spacejourney.app/editorial/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss)). |

### Independent Community & Creator Utilities ([Space Lab](https://www.spacelab.network?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss) · MIT)
- 🔍 **[`social-seo-agent-skill`](https://github.com/spacelabdevteam-hub/social-seo-agent-skill):** Standalone open-source 3-layer Social SEO & AI Search agent skill + zero-dependency Python `0–100` pre-publish auditor for TikTok, Instagram Reels, YouTube Shorts, Pinterest, and Google Search Console Social Channels (`sc-creator-profile`), field-tested on Space Journey.

---

## 🌍 Live Ecosystem & Canonical Archives

- **Canonical Web & Open Standards:** [spacejourney.app](https://spacejourney.app/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss) · [Space Lab](https://www.spacelab.network/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss) · [SIS Technical Standard](https://spacejourney.app/standards/sensory-impact-score/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss) · [Interactive Planner](https://spacejourney.app/en/itinerary-planner/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss) · [Sensory Earth 3D](https://spacejourney.app/earth/?utm_source=github&utm_medium=profile_readme&utm_campaign=spacelab_oss) · [`llms.txt`](https://spacejourney.app/llms.txt)
- **Open Science & AI Archives:** [CERN Zenodo DOI `10.5281/zenodo.22756473`](https://doi.org/10.5281/zenodo.22756473) · [Hugging Face (11 Datasets + 4 Spaces)](https://huggingface.co/spacejourney) · [GitHub Discussions](https://github.com/spacelabdevteam-hub/space-journey-mcp-engine/discussions)
- **Community Channels:** [YouTube](https://www.youtube.com/@SpaceJourney-by-SpaceLab) · [Instagram](https://www.instagram.com/spacejourney.app/) · [TikTok](https://www.tiktok.com/@spacejourney.app) · [Pinterest](https://co.pinterest.com/spacejourneytravel/)
