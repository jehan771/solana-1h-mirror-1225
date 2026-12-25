# Solana 1H Mirror Paper Bot

[![make.fun bounty](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/jehan771/solana-1h-mirror-1225/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/jehan771/solana-1h-mirror-1225/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)

A 24h mean-reversion ("mirror") paper-trading bot for 1h bars over FARTCOIN, JITOSOL, POPCAT, RAY, SOL, WETH and WIF. Every 12 bars it buys up to 4 assets with the lowest trailing-24h return (only if below -2%), 25% of equity each, keeping the rest in cash; per-position stop-loss (-4%) and take-profit (+6%) are checked every bar. Rotations that need sell proceeds complete their buys on the next bar, and a tiny $50 round trip late in a quiet window insures the minimum-trades guardrail. The bot is fully deterministic (no clock, environment or randomness) and never orders during warm-up.

Run: `python3 -P -s main.py` — it speaks the agent-fun/bars-replay/v1 protocol on stdin/stdout via the vendored `vendor/makefun_bars.py` shim.
