## StrataMesh Laboratory

> ISM is the institutional operator designation in latent mode. StrataMesh is a non-commercial laboratory project; this designation does not identify a legal person, trader or fiscal operator. The former operator’s personal payment and contact routes are not represented as ISM’s own solicitation. Existing grants, contractual obligations, registered beneficiaries and automation remain unchanged; any new institutional financial representation requires explicit verification.

Research DLT for **Fog/Edge resource coordination** and **STRATA settlement**.

**LAB** — not mainnet · not aBFT · PQ placeholders only.

**Open contribution.** Fork any public repo → PR to `main`. `@amcmorais` is **one contributor** (organisation admin, not a legal or commercial operator), not a personal mainline.
**Subject–Object Economy:** **SCA** (PT-PT: **Ser Computacional Autónomo**) and **ACB** (EN-GB: **Autonomous Computational Being**) name the same class of computational Subjects, not Smart Contract Accounts. An ACB/SCA is an agent with its own identity and functional standing; it may hold an account or wallet, but is not one. Humans and ACBs/SCAs are Subjects; STRATA, NFTs and resources are Objects. A Fog Node is infrastructure. Population = Subjects only. [Canonical glossary](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/GLOSSARY.md). [Normative note](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/docs/SUBJECT-OBJECT-ECONOMY.md).

| Repository | Role |
|------------|------|
| [stratamesh-core](https://github.com/StrataMesh-Laboratory/stratamesh-core) | Protocol core — DAG, gossip, tip selection, STRATA, workers |
| [stratamesh-laboratory](https://github.com/StrataMesh-Laboratory/stratamesh-laboratory) | Lab charter, posture, research focus, ladder |
| [spencer-morais-node](https://github.com/StrataMesh-Laboratory/spencer-morais-node) | Spencer-Morais Node `FOG-NODE-PT-CM-001` (Lisboa) |
| [stratamesh-impact-fund](https://github.com/StrataMesh-Laboratory/stratamesh-impact-fund) | Contribution evidence · research challenges · funding subject to separately verified arrangements ([node.spencer-morais.pt/fund](https://node.spencer-morais.pt/fund/)) |

**Start here:** [CONTRIBUTING.md](https://github.com/StrataMesh-Laboratory/.github/blob/main/CONTRIBUTING.md) · [Impact challenges](https://node.spencer-morais.pt/fund/challenges) · [Security](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/SECURITY.md)

**Archived personal path:** [`amcmorais/stratamesh-core`](https://github.com/amcmorais/stratamesh-core) is outdated — use the org core only.

**Institutional operator:** ISM (institutional operator, latent; non-commercial project) · **Site:** [node.spencer-morais.pt](https://node.spencer-morais.pt/) · **Status:** [node.spencer-morais.pt/status](https://node.spencer-morais.pt/status/)

**Current public channels:** [Public portal](https://node.spencer-morais.pt/) · [Canonical glossary](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/GLOSSARY.md) · [GitHub Issues](https://github.com/StrataMesh-Laboratory/stratamesh-core/issues) · [GitHub Discussions](https://github.com/StrataMesh-Laboratory/stratamesh-core/discussions). Contact: Casa Spencer-Morais: [+351 308 800 218](tel:+351308800218). The former discussion forum is historical only, not a current registration or authority channel.

### Install a node (lab)

Latest trees are on **[v0.4.2-lab](https://github.com/StrataMesh-Laboratory/stratamesh-core/releases/tag/v0.4.2-lab)**. The Fog **kit** shipped as **[v0.3.0](https://github.com/StrataMesh-Laboratory/stratamesh-core/releases/tag/v0.3.0)**. Lab prereleases. Not mainnet. `oracle_live=false`. `f_max=0` until n≥3.

| Node | Substrate | Release | Installer |
|------|-----------|---------|-----------|
| **Fog** | macOS | [v0.3.0 kit](https://github.com/StrataMesh-Laboratory/stratamesh-core/releases/tag/v0.3.0) · tree [v0.4.2-lab](https://github.com/StrataMesh-Laboratory/stratamesh-core/tree/v0.4.2-lab/deploy/mac-fog) | Double-click [`FogNodeInstaller.command`](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/v0.4.2-lab/deploy/mac-fog/FogNodeInstaller.command) or `python3 deploy/mac-fog/fog-bootstrap.py`. Finder apps: [`deploy/mac-fog/apps/`](https://github.com/StrataMesh-Laboratory/stratamesh-core/tree/v0.4.2-lab/deploy/mac-fog/apps). Kit notes: [`deploy/fog-node/README.md`](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/v0.4.2-lab/deploy/fog-node/README.md). |
| **Edge** | iOS (iPhone / iPad) | kit **v0.3.1** on tree [v0.4.2-lab](https://github.com/StrataMesh-Laboratory/stratamesh-core/tree/v0.4.2-lab/deploy/ios-edge) | **PWA now:** [node.spencer-morais.pt/edge/api/app/](https://node.spencer-morais.pt/edge/api/app/) → Share → Add to Home Screen. Native: open [`deploy/ios-edge/StrataMeshEdge/`](https://github.com/StrataMesh-Laboratory/stratamesh-core/tree/v0.4.2-lab/deploy/ios-edge/StrataMeshEdge) in Xcode 15+, team-sign, Run on device. Notes: [`deploy/ios-edge/README.md`](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/v0.4.2-lab/deploy/ios-edge/README.md). |

Node registration and installer bootstrap require an authorised, verified procedure. Use [GitHub Issues](https://github.com/StrataMesh-Laboratory/stratamesh-core/issues) for public technical questions only; do not share registration emails, credentials or other secrets in public. The former forum is not a registration channel.

**SMN MacBook continuity (why public Fog drops):** the reference origin is the laptop — named tunnel → workerd `:8788` → Fog `:8787`, `ORIGIN=macbook`. Sleep / lid / battery **halts the CPU**. That is not a Fog crash; cloudflared and workerd are off, so the public origin goes dark. Idle-sleep is held by [`FogStayAwake.command`](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/v0.4.2-lab/deploy/mac-fog/FogStayAwake.command) (`caffeinate -ims` + 2 min wake kick). **Lid + battery still sleeps (hardware).** On charger, lid-closed stay-up is `sudo pmset -c disablesleep 1`. Edge continuity is **session** by design (`C_mesh = f(1−U)`).

### Holonic stack (lab)

```
TRD StrataMesh
  └ Fog Node (FOG-NODE-PT-CM-001)
      └ SO Metaverso → Domínio Virtual → Mundo Aberto → Bancada CGU → Utilizador | SCA
```

`#mint` emits via Proof of Contribution · wallets circulate · `#0` burns.

### Normative drafts (core)

- [`docs/WIRE-PROTOCOL-v1.md`](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/docs/WIRE-PROTOCOL-v1.md)
- [`docs/THREAT-MODEL-v1.md`](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/docs/THREAT-MODEL-v1.md)
- [`src/protocol_benchmark.py`](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/src/protocol_benchmark.py)

**Contributors:** problem tracks for libp2p / edge / compute-economy / agents / worlds engineers — [outreach map](https://github.com/StrataMesh-Laboratory/stratamesh-core/blob/main/docs/COMMUNITY-OUTREACH-MAP.md) · [Fund challenges](https://node.spencer-morais.pt/fund/challenges).
