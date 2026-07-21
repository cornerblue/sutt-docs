# Claim Reward — Troubleshooting and FAQ

After your pull request is merged, use **Claim Reward** on [app.lightningbounties.com](https://app.lightningbounties.com/). If claim fails, work through this checklist.

## PR requirements (must all be true)

1. **Merged into the default branch** (`main` or `master`). Open/draft PRs cannot be claimed.
2. **PR description** includes a closing keyword that links the issue, for example:
   - `close #123`
   - `closes #123`
   - `fix #123`
3. You are logged into Lightning Bounties with the **same GitHub account** that opened the PR.
4. The bounty is still **open** (no trophy / winner yet) and the reward has **unlocked** (past `unlocks_at` lock time).
5. The issue is the one funded on Lightning Bounties (correct GitHub issue URL).

Platform check often returns:

> *Invalid pull request. Make sure it is merged into default branch.*

That means the PR is still open, merged to a non-default branch, or not visible as merged yet.

## Common failures and fixes

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| “Invalid pull request… merged into default branch” | PR not merged (or not on default branch) | Wait for maintainer merge; confirm base branch is default |
| “No winner found” | Issue not closed / not linked / reward not ready | Ensure `close #N` was in the **PR body** (not only a comment). After merge, issue should close. Re-claim. |
| Claim button disabled / empty balance after “success” | Reward still locked | Check lock time on the bounty card; retry after unlock |
| Wrong user | Different GitHub login | Log out of LB, log in with the PR author account |
| Forgot `close #N` on already-merged PR | No issue linkage | Edit the PR description to add `close #N` if still editable; otherwise open a tiny follow-up PR that closes the issue, or ask the maintainer to link/close it |
| Bounty already has a Winner trophy | Someone else claimed | Choose another open bounty |

## How to verify before claiming

1. On GitHub: PR shows **Merged**.
2. On GitHub: the issue shows **Closed** (ideally closed by the merge).
3. On LB: the issue page has **no Winner** trophy yet.
4. On LB: reward amount is unlocked (not showing only locked/reserved funds).

## After a successful claim

1. Balance increases under your LB profile (`free_sats`).
2. Use **Withdraw** with a Lightning invoice from your wallet.
3. Optional: spend or cash out sats (see [How to Convert Sats into Local Currencies](how-to-convert-sats-into-local-currencies.md)).

## FAQ

**Q: Can I claim with only an open PR?**  
A: No. The PR must be merged into the default branch.

**Q: Can I claim if I fixed the issue but someone else merged a different PR?**  
A: Usually only the merged solution that closes the issue can claim. Coordinate with maintainers.

**Q: Do comments like “closes #123” work?**  
A: Closing keywords must be in the **PR description/body**, not a later review comment (unless GitHub still associates the close event).

**Q: Claim worked but I don’t see sats in my personal Lightning wallet.**  
A: Funds land in your **Lightning Bounties balance** first. Withdraw with an invoice to move them to Phoenix/Breez/Coinbase/etc.

## Related

- [Working on a Bounty](working-on-the-bounty.md)
- [Withdrawing Funds](withdraw-funds.md)
- [Claim Reward Criteria & Troubleshooting Guide](https://docs.lightningbounties.com/docs/getting-started/solving-a-bounty/claim-reward-criteria-and-troubleshooting-guide) (upstream docs, if available)
