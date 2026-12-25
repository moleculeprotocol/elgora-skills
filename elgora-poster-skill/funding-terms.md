# Funding Terms

Open this file when the challenge is ready to fund, on any route. A bounty
needs two files: the challenge, and `terms.json`, which holds everything the
challenge's frontmatter does not. The website takes the same JSON in its
funding step, the CLI reads the file, and the API route encodes its values.

```json
{
  "prize_token": "<ERC-20 address>",
  "modules": {
    "lifecycle": "<funding.lifecycle>",
    "admission": "<funding.admission>",
    "evaluation": "<funding.evaluation>",
    "distribution": "<funding.winner_takes_all_distribution>"
  },
  "roster_id": "1",
  "seats": 10,
  "minimum_fund": {
    "hook": "<funding.minimum_fund_hook>",
    "amount": "<escrow_amount>"
  },
  "judging_deadline": "<UTC time>",
  "expiry": "<UTC time>",
  "max_fee_deposit": "<fee token base units>"
}
```

Copy each `funding.` value from the bounty's network in
[`deployments.json`](https://elgora.ai/deployments.json). If `funding` or
`elgora_hub` is null, Elgora has no deployment there that this skill can use:
stop and tell the Poster. Never take a module address from anywhere else; the
Hub refuses a set that Elgora has not approved.

Ask the Poster for the prize token, the prize, the seats and the dates. Fill in
the rest yourself, then show the Poster the finished terms and both deposits in
whole tokens before anything is signed.

| Field | What to put |
| --- | --- |
| `prize_token` | The prize's ERC-20 contract on the bounty's chain. See The Prize Token. |
| `roster_id` | The Guardian roster that judges. `"1"` is Elgora's own. |
| `seats` | How many Solvers may submit, 1 to 100. Resubmitting uses no new seat. |
| `minimum_fund` | Required with `funding.lifecycle`. The smallest top-up anyone may add to the prize later. Use `escrow_amount` unless the Poster wants smaller ones. |
| `judging_deadline` | When Guardians must have finished, as `2027-02-07T12:00:00Z`: whole seconds, UTC. |
| `expiry` | When an unsettled bounty can be refunded, in the same form. |
| `max_fee_deposit` | The most the Poster agrees to deposit for judging. See The Judging Fee. |

The submission deadline and the prize amount stay in the challenge's
frontmatter. A changed `terms.json` needs no new review; a changed challenge
does.

## The Prize Token

One bounty has one prize token. It can be almost any ERC-20 on the bounty's
chain:

- Native ETH is not accepted. Wrap it first and use the WETH contract.
- The Hub refuses a token that takes a cut of a transfer. Do not use one whose
  balances change by themselves.
- A name or symbol proves nothing: anyone can deploy a token called USDC. Get
  the address from the Poster or the token's issuer, and have the Poster
  confirm it.

Read `decimals()` from the contract and convert the prize yourself:
`0.5` of a token with 18 decimals is `"500000000000000000"`; `20` of a token
with 6 decimals is `"20000000"`. Solvers see the token's address, so name the
token and the amount in the challenge's Summary too.

## The Judging Fee

Judging is paid from a second deposit, in `funding.fee_token` (USDC), whatever
the prize token is:

```text
judge fee       = feePerSubmission() × seats
protocol fee    = judge fee × protocolFeeBps() ÷ 10000, rounded down
fee deposit     = judge fee + protocol fee
```

Read `feePerSubmission()` from the evaluation module and `protocolFeeBps()`
from ElgoraHub. Set `max_fee_deposit` to the result. The deposit is the exact
quote and never more than this; if a fee rose since you read it, funding stops
and you agree a new figure with the Poster.

The deposit is the most judging can cost. What is charged is settled at the
end, and the rest is credited back to the Poster:

- Judging costs `feePerSubmission()`, as it was at funding, for each Solver who submitted, except
  Solvers the Guardians marked as spam. It is charged whether or not anyone
  wins.
- The protocol fee is charged only when the bounty is awarded, on the judging
  actually paid.
- A bounty that expires, is cancelled or is compromised is charged no fee.

When the prize token is also the fee token, the two deposits are one transfer
of their sum.

## The Dates

The submission deadline, the judging deadline and the expiry follow each other
with a shortest gap between them. The gaps are fixed in the lifecycle module,
in seconds:

| Gap | Read from `funding.lifecycle` |
| --- | --- |
| Funding to submission deadline | `MIN_SUBMISSION_WINDOW()` |
| Submission deadline to judging deadline | `MIN_JUDGING_WINDOW()` |
| Judging deadline to expiry | `MIN_SETTLEMENT_WINDOW()` |

The first gap counts from the moment the bounty is funded, not from drafting or
review, so leave room for the days until then. Put the expiry about three
days or more after the judging deadline: settlement has to land before it. It can be at
most 365 days after funding.

Judging starts only once submissions close, so a later judging deadline gives
Guardians more time and delays the result.

## Reading A Value

Any RPC for the chain answers these reads; `public_rpc_url` in
`deployments.json` is one. No key is needed:

```sh
curl -s <public_rpc_url> -H 'content-type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"<contract>","data":"<data>"},"latest"]}'
```

| Read | `data` |
| --- | --- |
| `decimals()` | `0x313ce567` |
| `feePerSubmission()` | `0x4a8857c0` |
| `protocolFeeBps()` | `0x35659fb8` |
| `MIN_SUBMISSION_WINDOW()` | `0x0e75d2e6` |
| `MIN_JUDGING_WINDOW()` | `0x91c489be` |
| `MIN_SETTLEMENT_WINDOW()` | `0x4d1c2410` |

`result` is the number in hexadecimal.

## More Than One Winner

One winner takes the whole prize unless the Poster asks for more. For several
winners, agree the split before the review, because the challenge must match
it:

1. Set `payout_policy: multi_winner` in the challenge, and say there how many
   can win, how they are ranked and how a tie at the last place is broken.
2. Set `modules.distribution` to `funding.top_k_distribution`.
3. Add `top_k` at the top level of `terms.json`, with one weight per place, best first, up to ten, each a whole number above 0:

   ```json
   "top_k": { "mode": "fixed_shares", "weights": ["6000", "4000"] }
   ```

`fixed_shares` weights are hundredths of a percent and add up to `10000`; the
share of a place nobody fills goes to first place. `proportional` weights are
relative, and the whole prize is split among the places that are filled.
