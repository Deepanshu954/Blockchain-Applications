# Blockchain Applications

An article about blockchain technology that you can try out while you read. It covers consensus, cryptography, platforms, security and scaling, with animated diagrams, small simulations and a list of over 40 references.

**[Read it online](https://blockchain-applications-medc.vercel.app/)**

| Start page | Consensus, step by step |
| :--: | :--: |
| ![Title page with an overview of sections and references](docs/start.png) | ![Diagram that compares Proof of Work, Proof of Stake and Byzantine Fault Tolerance](docs/consensus.png) |

## What you can try

- **Consensus:** compare how Proof of Work, Proof of Stake and BFT networks agree on a block.
- **Cryptography:** see how hashes, Merkle trees and signatures work.
- **Scaling:** look at Layer 2 networks and an animation of Ethereum's sharding plans.
- **Examples:** follow a delivery through a supply chain, a digital identity, energy trading between neighbours and an electronic vote.
- **DeFi table:** current values from the [DefiLlama API](https://defillama.com/docs/api). All other numbers are fixed and come from the references.

## Run it

You need Node.js 20 or newer.

```bash
git clone https://github.com/Deepanshu954/Blockchain-Applications.git
cd Blockchain-Applications
npm ci
npm run dev
```

Open <http://localhost:3000>. `npm run build` writes a static site to `out/`, which any web server can host.

## Files

| Folder | Content |
| --- | --- |
| `app/page.tsx` | The article |
| `components/scrolly/` | Sections and the interactive parts of the main text |
| `components/visualizations/` | The larger examples, such as the supply chain and the vote |

Built with Next.js 16, React 19, TypeScript, Tailwind CSS, Framer Motion and Three.js. [MIT license](LICENSE)
