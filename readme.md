# 🏛️ Karrot Shrine

**Ritual UI + Audio Experience for Karrot Protocol**

The Shrine is the spiritual frontend of the Karrot ecosystem - a dramatic, immersive interface for interacting with vaults, staking, and governance.

---

## Features

- 🎭 **Ritual UI** - Ember particles, dramatic visuals, shrine aesthetic
- 🔊 **Voice Pack** - Interactive audio responses and sound effects
- 💰 **Vault Integration** - Deposit/withdraw from stabilization vault
- 🛡️ **Peg Defense** - Execute peg defense strategies
- 🎮 **AI Integration** - Neural network powered interface (`Ai/` folder)

---

## Contracts

| Contract | Purpose |
|----------|---------|
| `KarrotStabilizationVault.sol` | mxDAI stability vault with circuit breaker |
| `KSVGovernanceToken.sol` | Governance token for protocol voting |
| `RewardMinterV2.sol` | Reward distribution system |
| `VaultStabilizerV2.sol` | Advanced stabilization mechanisms |
| `EntropyBurnLoop.sol` | Token burn cycles |

---

## Quick Start

```bash
# Open shrine
open index.html

# Or serve locally
npx serve . -p 3000
```

---

## File Structure

| File | Purpose |
|------|---------|
| `index.html` | Main shrine interface |
| `karrot-logic.js` | Web3 connection + contract interactions |
| `karrot-voicepack1.js` | Audio layer |
| `voicepack.js/voicepack2.js` | Additional voice variants |
| `Ai/karrot-brain.js` | AI personality layer |
| `ABIs/*.js` | Contract ABIs |

---

## Audio Experience

The shrine includes ritual audio - enable voice pack for:
- Wallet connection sounds
- Transaction confirmations
- Error warnings
- Ambient shrine atmosphere

---

## Vault Operations

```javascript
// Deposit to vault
deposit(amount, assetAddress)

// Withdraw from vault
withdraw(amount, assetAddress)

// Defend peg
defendPeg(maxSpend, minBuy)

// Check vault balance
getVaultBalance(assetAddress)
```

---

## Part of Karrot Protocol

This is the frontend component. See the full system at:
- [KARROT-PROTOCOL](https://github.com/KARROT369/KARROT-PROTOCOL)

---

MIT License
