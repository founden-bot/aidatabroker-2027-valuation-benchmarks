# January 2027 AI Training Data Pricing & Valuation Benchmarks

**As of:** 2 January 2027 | **Source:** [AIData.Broker](https://aidata.broker/prices) (1,879 sourced prices, 1,267 primary sources, 729 companies valued, 785 dataset cards audited)

## 1. Robotics & Physical-World Telemetry

- **Bulk ambient video or sensor recording:** $0.79 to $3 per hour of recording
- **Specification-matched task footage:** $6 to $21 per hour of recording
- **Synchronized robot teleoperation trajectories:** $31 to $62 per hour of recording
- **Commercial dataset licence audit:** 33 of 47 tracked robotics datasets allow commercial training (26 unconditionally, 7 with conditions); 13 restrict commercial use (31 recorded, 13 simulated).
- **Primary pages:** [aidata.broker/licensable-datasets/robotics](https://aidata.broker/licensable-datasets/robotics) | [aidata.broker/data/physical-world](https://aidata.broker/data/physical-world)

## 2. Audio, Speech & Recorded Calls

- **Off-the-shelf commercial dataset asking median:** $178 per hour of audio
- **Completed commercial licences median:** $73 per hour of audio
- **Call-centre & recorded-call archives (IQR):** $2.81 to $21 per hour of audio
- **Arms-length licence split:** speech recognition median $71/hr vs expressive voice median $3,040/hr
- **Commercial dataset licence audit:** 349 speech datasets audited (78 with published fees, median $31.8K per dataset / $228 per hour; 183 quote on request; 27 free).
- **Primary pages:** [aidata.broker/guides/sell-audio-and-speech-data](https://aidata.broker/guides/sell-audio-and-speech-data) | [aidata.broker/licensable-datasets/speech](https://aidata.broker/licensable-datasets/speech)

## 3. Medical & Clinical Archives (De-Identification & Provider Intake)

- **Statutory baseline (US):** HIPAA Privacy Rule 45 CFR 164.514(b) Safe Harbor (all 18 identifiers) or Expert Determination; additional controls under 42 CFR Part 2, 45 CFR 164.508(a)(2), 410 ILCS 513 (Illinois genetic consent), and Minn. Stat. 144.293.
- **Zero intermediary PHI custody:** raw patient files and samples never pass through AIData.Broker; verified de-identified objects transfer directly from provider or contracted business associate to authorized storage.
- **Primary pages:** [aidata.broker/clinical-data](https://aidata.broker/clinical-data) and the four clinical de-identification guides under `/dossiers/*`.

## 4. Specialized Enterprise Archives & Company Records

- **729 companies valued (355 company-record archives, 341 with indicative valuations):** $61,000 overall median ($13,000 for 1 to 9 people; $39,000 for 10 to 49; $130,000 for 50 to 199; $220,000 for 200+).
- **Published price board:** $131K to $548K IQR per company ($300K median published offer; $120K median completed company licence); 35 of 52 tracked buyers publish eligibility rules for company records.
- **Core enterprise systems (332 named archives):** Google Workspace 63%, Microsoft 365 35%, Slack 32%, QuickBooks 26%, Call or meeting recordings 25%, GitHub 23% (median 5 years history, 5 record families).
- **Primary pages:** [aidata.broker/data/company-records](https://aidata.broker/data/company-records) | [aidata.broker/valuation-findings](https://aidata.broker/valuation-findings) | [aidata.broker/value](https://aidata.broker/value)

## 5. Self-Serve Access for AI Buyers & Analysts

- **Market Data Licence ($490/month or $4,900/year per organisation):** Instant corporate card checkout via Stripe at [aidata.broker/datasets#licence](https://aidata.broker/datasets#licence) (or AWS Marketplace) unlocks all 1,879 sourced prices, 147 disclosed deals, 785 dataset cards, and 52 buyer term sheets as CSV, JSON, API, and authenticated MCP.
- **Free Agent & Developer Endpoints:** Remote MCP (`https://aidata.broker/mcp`), A2A JSON-RPC 2.0 (`https://aidata.broker/api/a2a`), Keyless Dataset Fit & AB 2013 Verifier (`https://aidata.broker/datasets/verify`).
