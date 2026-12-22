<h1 align="center">
  <img src="public/favicon.svg" width="96" alt=""><br>
  Tank Battle: Gene Warfare
</h1>

<p align="center">
  A top-down tank battle for the browser, where every tank is born from its own <b>gene</b><br>
  and can be minted as an NFT on Solana.
</p>

<p align="center">
  <a href="https://miguelschneider.github.io/tanks-nft/"><b>▶ Play it now: miguelschneider.github.io/tanks-nft</b></a><br>
  <a href="https://miguelschneider.github.io/tanks-nft/gallery.html">🖼 NFT gallery</a>
</p>

<p align="center">
  <img src="docs/battle.png" width="800" alt="A battle: the player\'s green tank destroys enemy tanks one after another until the Battle Over scoreboard shows five kills">
</p>

No install and no account. It is played with the keyboard, so use a computer. A wallet is only needed for the NFT part.

## What it looks like

| Build your tank | Get ready for battle |
|:---:|:---:|
| <img src="docs/lobby.png" width="380" alt="Lobby with the wallet bar, the tank and its stats, the preset buttons and the mint section"> | <img src="docs/pre-battle.png" width="420" alt="Pre-battle screen with your tank, the list of bots and the controls"> |

## Every tank is different

A gene decides how a tank looks and how it fights: **6 bodies, 5 turrets, 5 barrels, 3 kinds of track**, its colour and its stats. Roll a random one, or start from a preset. These are the NFT cards the game draws for them:

| 🛡 Heavy | ⚡ Speed | 🎯 Sniper | 🔀 Random |
|:---:|:---:|:---:|:---:|
| <img src="docs/nft-heavy.png" width="200" alt="NFT card of a heavy tank"> | <img src="docs/nft-speed.png" width="200" alt="NFT card of a speed tank"> | <img src="docs/nft-sniper.png" width="200" alt="NFT card of a sniper tank"> | <img src="docs/nft-random.png" width="200" alt="NFT card of a random tank"> |

## Inside a gene

A tank is nothing but a small object of numbers. Its picture and its behaviour are both worked out from it.

<p align="center">
  <img src="docs/genes-anatomy.png" width="800" alt="A tank with labels: the barrel, turret, body and tracks and the genes that shape each one">
</p>

### The parts

<p align="center">
  <img src="docs/genes-parts.png" width="800" alt="6 bodies: Chamfered, Hexagonal, Wedge, Brick, Armored, Teardrop. 5 turrets: Round, Square, Hex, Diamond, Soft Square. 5 barrels: Standard, Double, Sniper, Howitzer, Triple. 3 tracks: Standard, Heavy Skirt, Narrow">
</p>

### The fighting genes

| | Gene | Range | What it does |
|:---:|---|---|---|
| ❤️ | `maxHp` | 65 – 180 | Damage it can take. A repair kit gives back 35%. |
| 💨 | `moveSpeed` | 1.0 – 3.2 | How fast it drives. |
| 🔄 | `rotSpeed` | 0.018 – 0.058 | How fast the body turns. |
| 🎛 | `turretSpeed` | 0.04 – 0.10 | How fast the turret turns. |
| 🔥 | `fireRate` | 0.8 – 3.5 | Shots per second (at 60 frames per second). |
| 🚀 | `bulletSpd` | 4.5 – 10 | How fast its shells fly. |
| 💥 | `bulletDmg` | 14 – 52 | Damage of each hit. |
| ⛽ | `maxFuel` | 800 – 2400 | Each frame spent driving burns 1. |

### Rolling the dice

Each press of **Random** calls `createGene()` in [`src/game/gene.js`](src/game/gene.js):

```mermaid
flowchart LR
    A[🎲 Random] --> B[8 fighting stats<br>each in its own range]
    A --> C[4 shapes<br>and their sizes]
    A --> D[1 hue<br>for the whole tank]
    B --> E((Gene))
    C --> E
    D --> E
```

Every value is equally likely and none pushes another, so a tank can be tough, fast and hard-hitting all at once. Body and turret take nearby tones of the same hue, and tracks are always dark grey.

<p align="center">
  <img src="docs/genes-rolls.png" width="800" alt="Six random tanks, each with a different shape and colour, a bar for every stat and its rarity">
</p>

### Presets

A preset fixes a few genes and leaves the rest to chance. It also picks some parts: Heavy gets the Armored body and Heavy Skirt tracks, Speed a small body and Narrow tracks, Sniper the Teardrop body and the long Sniper barrel.

<p align="center">
  <img src="docs/genes-presets.png" width="800" alt="Heavy fixes high HP and damage with low speed and turning. Speed fixes top speed, quick turning and fire rate with low HP. Sniper fixes the fastest shells and high damage with a low fire rate">
</p>

The name is random too: an adjective and a noun that suit the preset, sometimes with a `Mk.` number.

### Rarity

Four stats are each divided by their maximum and averaged:

```text
score = (maxHp/180 + moveSpeed/3.2 + bulletDmg/52 + bulletSpd/10) / 4
```

<p align="center">
  <img src="docs/genes-rarity.png" width="800" alt="Odds for a random tank: Legendary 9.6%, Epic 50%, Rare 37%, Uncommon 3.2%, Common practically never">
</p>

Since even the worst roll of each stat is well above zero, **Common all but never happens** and Epic is the usual result. Presets do better still: a Sniper is Legendary about two times in three.

## How to play

1. **Pick your tank** in the lobby and give it a name.
2. **Sandbox Battle**: add or remove bots, then launch.
3. **First to 5 kills wins.** Destroyed tanks respawn.

| Key | Action |
|:---:|---|
| ↑ ↓ | Move forward / backward |
| ← → | Rotate the tank (the turret follows) |
| A D | Turn only the turret |
| Space | Fire |
| Q | Quit to the lobby |

- 🟢 **Repair kits** restore HP.
- 🟠 **Fuel kits** refill the tank. Watch the fuel bar: no fuel, no driving.
- 🧱 **Blocks** give cover until they are shot to pieces.

## Mint your tank

1. Set your wallet (for example [Phantom](https://phantom.app/)) to **devnet** and get some devnet SOL from [faucet.solana.com](https://faucet.solana.com/).
2. Press **Connect Wallet**, then **⬡ Mint NFT**.
3. Approve what the wallet asks. There can be several requests.
4. Your tank shows up in the lobby, ready to be used in battle. Everyone's are in the [gallery](https://miguelschneider.github.io/tanks-nft/gallery.html).

> **This is a devnet toy.** The NFTs have no value, and Irys devnet uploads are temporary, so the images of old tanks can disappear.

## From gene to NFT

There is no server: your browser does everything, and your wallet signs.

```mermaid
sequenceDiagram
    participant G as Game
    participant W as Your wallet
    participant I as Irys / Arweave
    participant S as Solana devnet
    G->>G: 1. Draw the 512x512 card
    G->>W: Top up Irys if the balance is short
    W->>S: Payment
    G->>I: 2. Upload the image
    I-->>G: Image URL
    G->>I: 3. Upload the metadata with the gene
    I-->>G: Metadata URL
    G->>W: 4. Create the NFT
    W->>S: Signed transaction
    S-->>G: Mint address
```

1. **Card.** The game draws your tank on a canvas and saves it as a PNG.
2. **Image.** The PNG is uploaded through Irys. If your Irys balance does not cover it, the game first asks you to top it up.
3. **Metadata.** A JSON file goes up the same way. It holds the name, the image URL, the traits you see on marketplaces and, in `properties.gene`, the **whole gene**.
4. **NFT.** A Metaplex *programmable NFT* is created with its name, the symbol `TANK`, the URL of that JSON, 10% royalties and the Tank Battle collection.

### What lives where

| Place | What it keeps |
|---|---|
| Solana | Who owns the token, its name, its collection and the **link** to the JSON |
| Arweave (through Irys) | The image and the JSON with the gene |

The gene itself is not written on the chain: the chain points to it.

## Getting your tanks back

Nothing is saved in the game. When you connect a wallet, the tanks are rebuilt from the chain, so they are there on any computer.

```mermaid
flowchart TD
    A[Connect wallet] --> B[List its token accounts]
    B --> C[Keep those with 1 unit and 0 decimals]
    C --> D[Read the Metaplex metadata of each one]
    D --> E{Tank Battle collection?}
    E -- no --> F[Ignored]
    E -- yes --> G[Download the JSON from its link]
    G --> H[Take properties.gene]
    H --> I[Redraw the tank and show it in the lobby]
```

Click one of your tanks and its gene becomes your tank for the next battle. The picture is drawn again from the gene, not downloaded. If the JSON can no longer be downloaded, that tank does not appear.

The **gallery** works the other way round: instead of starting from a wallet, it asks Solana for every NFT that names the collection, then looks up who holds each one.

### Limits of this design

- The collection is **not verified** on the NFTs players mint, because only the wallet that created the collection can verify them.
- The gene is made in the browser. Someone who knows how could mint a tank with any stats they like.

Both are fine for a toy. A real game would need a server that rolls the gene and co-signs the mint.

## Run it locally

Needs [Node.js](https://nodejs.org/) 20.19 or newer.

```bash
npm install
```

```bash
npm run dev
```

Then open `http://localhost:5173`. `npm run build` makes the production build, and every push to `main` publishes it to GitHub Pages.

### Using your own collection

1. Create it once, with a funded devnet keypair in `~/.config/solana/id.json`:
   ```bash
   npm run create-collection
   ```
2. Copy the printed address into `src/mint.js`, `src/fetchNFTs.js` and `src/gallery/gallery-fetch.js`.

## Under the hood

- Plain JavaScript and HTML5 Canvas, bundled with [Vite](https://vitejs.dev/). No game engine.
- Every tank is drawn by code from its gene, and all sounds are synthesised with the Web Audio API.
- [web3.js](https://solana.com/) and [Metaplex Umi](https://github.com/metaplex-foundation/umi) for Solana, [Irys](https://irys.xyz/) for Arweave, and [Reown AppKit](https://reown.com/) to connect wallets.

| Folder | What it holds |
|---|---|
| `src/game/` | The game: genes, rendering, entities, world, lobby and game loop. |
| `src/gallery/` | The NFT gallery page. |
| `src/wallet.js`, `src/mint.js`, `src/fetchNFTs.js` | Wallet, minting and loading your NFTs. |
| `scripts/` | One-off collection creation. |

`CLAUDE.md` describes how it all works in more detail.

## License

All rights reserved.
