# Banking Secrecy as Code

Threshold-governed lawful disclosure of client data linked to tokenised securities (Art. 47 BankG).

> **Status:** research prototype. Not audited. Synthetic data and test networks only. Nothing in this repository is legal, tax or investment advice.

## Why this exists

Swiss banking secrecy binds people, not data. When client data linked to tokens sits on infrastructure no bank controls, the question becomes who holds the keys. This project encrypts the link between token addresses and client identities under a key that no single party holds. A record opens only when a threshold of independent Swiss custodians each confirm a documented legal ground, and every opening is logged.

The design follows the working paper *Banking Secrecy as Code: Split Keys, Post-Quantum Sealing and Due-Process Disclosure for Client Data Linked to Tokenised Securities* by Robin Lefebvre, included in [docs/paper/](docs/paper/) as PDF and Word files, with the provisions it cites in full in French. It is an ongoing working paper, updated as regulation and technology evolve.

## Goal

A working proof of concept on Ethereum Sepolia, then a limited mainnet proof of concept once the audit and legal gates are passed. See [docs/PILOT.md](docs/PILOT.md).

## What is in this repository

- `src/records.js`: encrypted identity records. Each record has its own AES-256-GCM key, split 3 of 5 with Privy's audited Shamir library; one share is sealed to each custodian, and the institution keeps no copy of the key. Release and opening are bound to one request and one authority.
- `src/kem.js`: hybrid encryption of the shares, X25519 together with ML-KEM-768 (NIST FIPS 203), both built into Node.js. A share stays protected as long as either of the two holds.
- `src/request.js`, `src/legal-bases.js`: formal check of a request (Swiss authority, known legal ground, decision reference, exactly one record).
- `src/log.js`: append-only, hash-chained disclosure log, with no decrypted data in it.
- `contracts/HashAnchor.sol`: about 40 lines; puts hashes of encrypted records and of the log on Sepolia, never personal data.
- `app/`: a local interface (Node.js, no framework) where you act as the institution, the authority and each of the five custodians.
- `test/`: tests of the cryptography, the release rules and the interface; `test/foundry`: tests of the contract.

## What is deliberately not here (yet)

- Custodians on separate premises with hardware security modules. In the pilot, the five synthetic custodians share one computer, each with its own key file.
- Re-sharing when a custodian leaves, merges or loses its independence (open question).
- The custodians' policy documents and contracts.
- Daily business access, which stays in the institution's operational layer.

## Layout

```
src/                  records, hybrid encryption, request check, log, threshold rule (own code, Apache-2.0)
contracts/            HashAnchor.sol (own code)
script/Deploy.s.sol   Sepolia deployment (Foundry)
app/                  local interface
test/                 JavaScript tests; test/foundry: contract tests
deployments/          address of the Sepolia deployment, written on first start
docs/                 architecture, legal basis, sources, open questions, pilot plan
```

## Quick start

Requires **Node.js 24.7 or later** (ML-KEM-768 in `node:crypto`; with nvm: `nvm install 24`), and [Foundry](https://getfoundry.sh/) for the contract.

```bash
git clone https://github.com/RobinLefebvreZH/banking-secrecy-as-code.git
cd banking-secrecy-as-code
git submodule update --init --depth 1
npm ci
npm test
forge test
npm run ui
```

`npm run ui` works without any setting: everything runs locally and nothing is anchored. It prints `http://127.0.0.1:8791`. From that page:

1. **create encrypted record** (institution): a synthetic client and token address. The record is encrypted, its key split and sealed to the five custodians, then forgotten;
2. **send request** (authority): one token address, one legal ground, a decision reference. Tick "foreign authority" to see the refusal;
3. **c1 decide** to **c5 decide** (custodians): each checks the form of the request and, if valid, re-seals its own share to the authority for this request only;
4. **open the record** (authority): with three releases, the record opens for the authority, shown once and never stored. The opening is logged;
5. **verify**: recomputes every hash and checks the log chain, and the anchors on Sepolia if they are on.

### Sepolia anchoring (optional)

Deploy the anchor once, from an account whose key is in Foundry's encrypted keystore, never in `.env`:

```bash
cp .env.example .env
forge script script/Deploy.s.sol --rpc-url sepolia --account pilot-admin --broadcast --slow --skip-simulation --with-gas-price 100000 --priority-gas-price 10000
npm run ui
```

Fill in `SEPOLIA_RPC_URL` in `.env` first (the same Alchemy URL as the other pilots). At startup, the interface asks for the keystore password once, checks that the account owns the anchor, and anchors each new record hash and log head. If an anchoring fails, nothing is lost: **anchor missing hashes** sends it again.

The pilot's anchor is [0x2dcAe86D299A36EcAb4E775b85DF9f24B5CB21CF](https://sepolia.etherscan.io/address/0x2dcAe86D299A36EcAb4E775b85DF9f24B5CB21CF#code). Its source code is verified on Etherscan: the link opens the **Contract** tab, where the published source can be read and compared with this repository.

## Design decisions

- **Split keys rather than threshold decryption.** Every record has its own key, so rebuilding one key opens one record and nothing else. Shamir's scheme is fifty years old and well studied, and Privy's library was audited twice. True threshold decryption (Zama threshold-fhe) would spare the authority from ever holding a key, but it is heavier, its audit status is unclear, and commercial use needs Zama's patent licence.
- **Shares travel sealed.** A custodian never hands over its share in clear: it re-seals it to the authority's key, bound to the request's hash. A release cannot be reused for another request or by another authority.
- **Hybrid encryption against "harvest now, decrypt later".** Art. 47 BankG never expires, while today's encryption may fall to quantum computers. X25519 and ML-KEM-768 are combined, so an attacker must break both.
- **Only hashes on-chain.** Sepolia receives the SHA-256 of each encrypted record and of each new log head. That proves the files were not changed afterwards, without publishing anything about the client.
- **Anchoring never blocks.** If Sepolia is unreachable, the disclosure still happens and is logged; the hash is anchored later.
- **No own cryptography.** AES-256-GCM, X25519, ML-KEM-768, HKDF and SHA-256 come from Node.js (OpenSSL); Shamir from Privy's audited library. Own code only assembles them.

## Configuration

Copy `.env.example` to `.env` only for Sepolia anchoring. `.env` is ignored by git and must never contain a private key or any other secret value; keys stay in Foundry's encrypted keystore and the password is typed at startup. See [SECURITY.md](SECURITY.md).

## Known limitations

- **The authority rebuilds the record key.** With Shamir, the key of the requested record exists in clear for a moment, on the authority's side. It opens that record only, but a future version could use threshold decryption so that it never exists anywhere.
- **The five custodians share one computer in the pilot.** Their keys sit in `~/.local/share/banking-secrecy-as-code/keys` (owner-only, excluded from Time Machine on macOS). In a real deployment, each custodian keeps its key on its own premises.
- **A custodian is not checked for honesty.** A custodian who returns a wrong share makes the opening fail (it is detected, never silently wrong), but the pilot cannot tell which custodian it was. Verifiable secret sharing would; it is not in the audited library.
- **Privy's library version.** Version 0.0.4 includes a change to the sampling of coefficients that Cure53 recommended in April 2024; Privy's post on it does not mention a new audit of that change.
- **Metadata on-chain.** The number and timing of anchored hashes reveal how many records exist and when openings happen, though not for whom.
- **Notification.** The log records the date after which the client may be informed, as set by the authority. The interface does not notify anyone.

## Legal basis

Every provision below is reproduced **in full, in French and German**, with links to the official source, in [docs/LEGAL_BASIS.md](docs/LEGAL_BASIS.md).

| Provision | Why it matters here |
|---|---|
| Art. 47 BankG | The duty of secrecy. Para. 5 reserves federal and cantonal duties to testify and to inform authorities, which is exactly what the custodians check. |
| Art. 263 and 265 StPO | Seizure and production orders of Swiss criminal authorities. |
| Art. 9 and 11a GwG | Reports to MROS and MROS requests for further information; Art. 11a para. 4 forbids informing the client, hence the delayed notification in the log. |
| Art. 29 FINMAG | FINMA's supervisory requests for information. |
| Art. 6 and 8 FADP | Proportionality and data security; one record per release mirrors the scope of the legal basis. |

## Documentation

- [Paper](docs/paper/): the working paper behind this project
- [Pilot plan](docs/PILOT.md): Sepolia, then mainnet, with gates
- [Architecture](docs/ARCHITECTURE.md): components, flows, trade-offs
- [Legal basis](docs/LEGAL_BASIS.md): full legal texts (FR/DE) with sources
- [Sources](docs/SOURCES.md): every reused component and reference, with links, versions and licences
- [Open questions](docs/OPEN_QUESTIONS.md): legal uncertainties and technical bottlenecks

## Licence and attribution

Code and documentation are licensed under the [Apache License 2.0](LICENSE). The working paper in `docs/paper/` is licensed under [CC BY-ND 4.0](docs/paper/LICENSE.md): it may be shared with attribution, but not altered. Keep the [NOTICE](NOTICE) file and credit the author in any copy or derivative work. [TERMS.md](TERMS.md) sets out the attribution rules, Swiss law and the jurisdiction of the courts of Zurich. Contact: robin.lefebvre.zh@gmail.com. Third-party components keep their own licences ([docs/SOURCES.md](docs/SOURCES.md)).

## Author

Robin Lefebvre, Zurich. [github.com/RobinLefebvreZH](https://github.com/RobinLefebvreZH)
