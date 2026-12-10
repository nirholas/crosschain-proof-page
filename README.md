# Crosschain Proof Page

Crosschain Proof Page (the `crosschain-proof-page` repository) is a static browser tool that turns `key=value` lines (the built-in example uses `chainId`, `creator` and `message`) into a SHA-256 hashed JSON record that also carries the text as `0x` hex, and measures it against the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/crosschain-proof-page/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it does not link Solana signatures to EVM transaction hashes and does not create a page. The code makes no RPC call and has no signature or transaction-hash handling; it cannot verify that anything happened on either chain. The only artifact is the JSON in the output box, which you copy or download.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   chainId=8453
   creator=0x0000000000000000000000000000000000000000
   message=first across two execution worlds
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`evm`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as an `evm` object, `calldata` (`0x` plus the hex of the trimmed input text's UTF-8 bytes, key names included), and `solanaEnvelope: "first/1"`. Values are copied as typed and not validated.
3. The meter shows the JSON's UTF-8 size (the hex roughly doubles the text), how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `crosschain-proof-page-payload.json`.
5. **Connect wallet** asks an injected EIP-1193 wallet (`window.ethereum`) for accounts and shows the shortened address. If there is none, it falls back to Wallet Standard and labels the button `v1` or `no v1` from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature.

It does not look up or verify a Solana signature or an EVM transaction hash, publish a page, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/crosschain-proof-page
cd crosschain-proof-page
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Crosschain Proof Page?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that records a few text fields as a hashed JSON object with hex calldata and shows how it sizes against Solana transaction v1.

### Does it link Solana signatures and EVM transaction hashes?

No. There is no field for either in the code and nothing is fetched from a chain. If you type a signature or a hash on a line, it is copied into the `evm` object as plain text and is covered by the content hash, but it is not checked or resolved.

### Does it create a shareable proof page?

No. It produces a JSON text and a download named `crosschain-proof-page-payload.json`. The only page is this tool itself. Hosting or rendering a proof from that JSON is up to you.

### What does the hash prove?

That a given text matches a given SHA-256. Anyone holding the same trimmed text can recompute `contentHash`. The JSON also has a `createdAt` timestamp set by your browser clock, and there is no signature, so it does not prove who wrote it or when.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The `calldata` is too. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `evm` object (they still end up in the calldata), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only requests accounts from an EVM wallet, or connects through Wallet Standard and reads which Solana transaction versions it supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/crosschain-proof-page&type=Date)](https://www.star-history.com/#nirholas/crosschain-proof-page&Date)

<!-- three.ws:growth -->
## Support the project

If crosschain-proof-page saves you time, **[star it on GitHub](https://github.com/nirholas/crosschain-proof-page)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=crosschain-proof-page%3A%20Hash%20chainId%2C%20creator%20and%20message%20fields%20into%20a%20JSON%20record%20with%20hex%20calldata&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcrosschain-proof-page) · [Share on Bluesky](https://bsky.app/intent/compose?text=crosschain-proof-page%3A%20Hash%20chainId%2C%20creator%20and%20message%20fields%20into%20a%20JSON%20record%20with%20hex%20calldata%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fcrosschain-proof-page) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcrosschain-proof-page) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcrosschain-proof-page&t=crosschain-proof-page%3A%20Hash%20chainId%2C%20creator%20and%20message%20fields%20into%20a%20JSON%20record%20with%20hex%20calldata) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcrosschain-proof-page&title=crosschain-proof-page%3A%20Hash%20chainId%2C%20creator%20and%20message%20fields%20into%20a%20JSON%20record%20with%20hex%20calldata)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/crosschain-proof-page` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/crosschain-proof-page/issues) or [start a discussion](https://github.com/nirholas/crosschain-proof-page/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/crosschain-proof-page)](https://github.com/nirholas/crosschain-proof-page/graphs/contributors)

<!-- /three.ws:growth -->
