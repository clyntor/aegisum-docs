---
title: Bug Bounty
fullscreen: false
hidden: true
---
The Aegisum Blockchain Bug Bounty Program invites security researchers to identify and responsibly disclose vulnerabilities in the Aegisum ecosystem, including its blockchain, associated websites, applications, and services. Our goal is to enhance the security of the Aegisum network and protect our users by rewarding valid, previously unknown vulnerabilities. Rewards are determined based on severity and impact, at the sole discretion of the Aegisum Security Team.

Scope\
The following components are in scope for the bug bounty program:
Blockchain Components
Aegisum Core Blockchain: Consensus mechanisms, transaction validation, and node software (including full nodes and validators).
Core Wallet: Official Aegisum wallet software for desktop and mobile (e.g., key management, transaction signing, and recovery mechanisms).
Web Wallet: Browser-based wallet interface (wallet.aegisum.com).
Block Explorer: Aegisum Explorer (explorer.aegisum.com) for tracking transactions, blocks, and wallet activity.
Faucets: Official Testnet faucets for distributing Testnet AEGS coins.
Backend APIs/Integrations: Public-facing APIs for wallet, explorer, or third-party integrations (e.g., JSON-RPC endpoints, Web3 SDKs).

Community and Bot Services\
Discord Bots: Official Aegisum bots for community engagement, notifications, or wallet interactions.
Telegram Bots: Bots for price tracking, wallet management, or faucets
Reddit Bots: Bots for community moderation or updates on Aegisum-related subreddits.

Additional Components\
Third-Party Integrations: SDKs (e.g., JavaScript SDK), oracles, and other infrastructure supporting Aegisum.
Mobile Apps: Official Aegisum iOS and Android apps for wallet or explorer functionality.
Documentation Sites: Official documentation portals (e.g., docs.aegisum.com) vulnerable to XSS or data leaks.

Out of Scope\
Third-party services not directly controlled by Aegisum (Tip.cc, Gemma).
Social engineering, phishing, or physical attacks.
Denial-of-service (DoS) attacks, unless they lead to critical blockchain disruption.
Vulnerabilities in Testnet branches, unless they impact Mainnet security.
Issues already known or reported to the Aegisum Security Team.

Severity Levels and Reward Structure\
Rewards are based on the severity of the vulnerability, assessed using the CVSS (Common Vulnerability Scoring System) and the potential impact on the Aegisum ecosystem. Below is the reward matrix, with all rewards paid in AEGS coins:
Severity
Description
Reward Range (AEGS)
Examples
Critical
Vulnerabilities that cause loss/theft of funds, permanent network disruption, or complete compromise of core components (e.g., consensus bypass, private key leakage).
2,500 - 10,000

* Double-spending in blockchain
* Exploit draining funds
* Core wallet private key exposure\
  High
  Vulnerabilities enabling significant but recoverable damage, such as temporary network disruption or unauthorized access to sensitive data.
  500 - 2,500
* API endpoint allowing unauthorized transaction signing
* RCE in block explorer
* Privilege escalation in wallet\
  Medium
  Issues with moderate impact, such as partial data leaks or non-critical bugs.
  100 - 500
* XSS in web wallet interface
* API rate-limiting bypass
* Bot command injection\
  Low
  Minor issues with limited impact, such as UI bugs or non-exploitable misconfigurations.
  10 - 100
* CSRF in documentation site
* Misconfigured CORS in API
* Low-impact bot spam\
  Note: Rewards are paid exclusively in AEGS coins. Critical bounties may include a lock-up period (e.g., 1 year) for large payouts, at the discretion of the Aegisum Security Team.

Eligibility Criteria\
The vulnerability must be previously unknown and not publicly disclosed.
Submissions must include a clear description, reproduction steps, and proof of concept (PoC). For vulnerabilities, test on a Mainnet fork, not live Mainnet or Testnet, to avoid front-running.
Reports must be submitted via the official Aegisum bug bounty platform
Researchers must adhere to responsible disclosure and not exploit vulnerabilities beyond what is necessary for PoC.

Submission Guidelines\
Report Submission: Submit reports to [bounty@aegisum.com](mailto:bounty@aegisum.com) or through the official bug bounty platform (to be announced).
Required Details:
Component affected (e.g., core blockchain, web wallet).
Vulnerability type (e.g., RCE, SQLi).
Detailed description and impact.
PoC code or steps to reproduce.
Suggested mitigation (optional).
Testing Guidelines:
Do not test exploits on Mainnet or Testnet; use a Mainnet fork for testing.
Avoid disrupting live services or user data.
Do not disclose vulnerabilities publicly before resolution.
Response Time:
Acknowledgment within 48 hours.
Initial severity assessment within 7 days.
Resolution and reward processing within 30 days.

Contact\
For inquiries, contact [bounty@aegisum.com](mailto:bounty@aegisum.com) or join our official Discord/Telegram channels. Stay updated via the Aegisum bug bounty page (to be hosted at bugbounty.aegisum.com).
Extended Guidelines
Scope: Includes Aegisum website, block explorer, core wallet, Discord bots, and any backend APIs or infrastructure.
Severity Tiers:
Critical: Security flaws with major impact (up to 1,000 AEGS)
High: Significant bugs affecting functionality or privacy (up to 500 AEGS)
Medium: Moderate issues with limited impact (up to 200 AEGS)
Low: Minor bugs or cosmetic issues (up to 50 AEGS)
Submission: Via secure form or email, with optional Discord integration for community reporting.
Platform-Specific Bounty Matrix

1. Aegisum Website\
   Severity
   Examples
   Reward
   Critical
   SQL injection, auth bypass
   800–1,000 AEGS
   High
   XSS, CSRF, sensitive data exposure
   400–600 AEGS
   Medium
   Broken dashboard features, caching issues
   150–250 AEGS
   Low
   Typos, layout bugs, broken links
   25–50 AEGS
2. Block Explorer\
   Severity
   Examples
   Reward
   Critical
   Incorrect transaction data, privacy leaks
   800–1,000 AEGS
   High
   Broken search, validator misreporting
   400–600 AEGS
   Medium
   UI glitches, pagination bugs
   150–250 AEGS
   Low
   Visual inconsistencies, tooltip errors
   25–50 AEGS
3. Core Wallet (Desktop/Web)\
   Severity
   Examples
   Reward
   Critical
   Private key exposure, transaction spoofing
   800–10,000 AEGS
   High
   Wallet lock bypass, incorrect balances
   400–600 AEGS
   Medium
   Sync issues, broken send/receive flow
   150–250 AEGS
   Low
   Display bugs, minor UI quirks
   25–50 AEGS
4. Discord Bots (PixelRank, Omni or others)\
   Severity
   Examples
   Reward
   Critical
   Command injection, coin leaks
   600–1,000 AEGS
   High
   Role misassignment, spam bypass
   300–500 AEGS
   Medium
   Broken commands, UX issues
   100–200 AEGS
   Low
   Grammar errors, emoji misfires
   25–50 AEGS
5. 🔧 Backend APIs / Infrastructure\
   Severity
   Examples
   Reward
   Critical
   Unauthorized access, data leaks
   800–1,000 AEGS
   High
   Rate limit bypass, logic flaws
   400–600 AEGS
   Medium
   Error handling issues, logging bugs
   150–250 AEGS
   Low
   Inconsistent responses, minor endpoint issues
   25–50 AEGS