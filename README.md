# ShippedCards

ShippedCards is a private, personal-use Discord bot that helps track Pokémon TCG card listings on eBay and estimates fair market value from current asking prices.

## What it does

- Watches a small, hand-picked list of tracked cards on an hourly cycle
- Looks up listings on demand via Discord slash commands
- Estimates a realistic market value for each card using a statistical model (outlier trimming, weighting by seller feedback and listing recency) rather than a simple average
- Flags listings that are priced meaningfully below that estimated value
- Runs entirely within a single private Discord server for personal use - no public app, no other users, no commercial product

## Why it exists

Card pricing on eBay varies a lot listing to listing. This tool exists to save time manually checking listings by surfacing ones worth a closer look, based on a consistent, repeatable pricing method rather than gut feel.

## Status

Actively developed and used personally. Not a commercial product, not for resale or redistribution of data, and not open for public use.

## Technical notes

- Built in Python, using eBay's Browse API
- All API usage is rate-limited against a strict daily call budget to stay well within eBay's usage limits
- Source code is kept private; this repository exists to describe the project for verification purposes (e.g. eBay Developer Program applications)
