# BRAINIAC Crypto Address Screen

Exact-match OFAC SDN crypto address screen via BRAINIAC API.

## Usage

```yaml
name: BRAINIAC Crypto Address Screen
on:
  pull_request:

permissions:
  contents: read

jobs:
  brainiac:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dmytropaduchak/brainiac-crypto-address-screen@v0.1.0
        with:
          api-key: ${{ secrets.BRAINIAC_API_KEY }}
          address: "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"
```

Optional API key: create one yourself at https://www.brainiac.software/pricing (self-serve). Without a key, unpaid calls follow x402 pay-as-you-go (HTTP 402) — see https://www.brainiac.software/how-it-works.

Docs: https://www.brainiac.software/api/exclusion/crypto-address-screen
