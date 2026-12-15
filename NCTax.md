# North Carolina Tax Information

## TrackYourFunds (TYF) Implementation Note

> ✅ **TYF calculates and rounds tax on each individual line item.**
> When entering a payment or purchase order with multiple line items, TYF computes the tax for each line separately, rounds it to the nearest cent, and then adds those rounded amounts together for the transaction total.
>
> **Why TYF uses this method:** When all line items on a payment go to the same account, either rounding method produces a balanced ledger. However, when line items are coded to different accounts — which is common in school fund accounting — each line creates its own separate entry in the ledger. Those entries must add up to exactly what the check cleared the bank for. If tax is rounded once at the transaction total and then posted line by line, the ledger entries can sum to a different amount than the check by one cent, creating an unexplained difference in bank reconciliation. Rounding the tax on each line before it is posted means the ledger entries are always built from the same rounded values that make up the check total, so the books stay in balance regardless of how the line items are distributed across accounts.
>
> North Carolina General Statutes § 105-164.10 permits either item-level or transaction-level rounding. TYF uses item-level rounding because it is the only method that guarantees the ledger balances when a payment spans multiple accounts.

---

## For Auditors

**Statutory basis:** TYF's item-level method is an election under NC General Statutes § 105-164.10, which explicitly permits a taxpayer to compute tax on either an item or invoice basis. TYF uses item-level rounding because payments and purchase orders routinely span multiple accounts; rounding per line ensures that the sum of the ledger entries always matches the check amount exactly, preventing one-cent discrepancies in bank reconciliation. Item-level rounding is also the more conservative of the two permitted methods.

**Consistency:** The item-level election is applied uniformly to all payments and purchase orders entered in TYF. The rounding rule — carry to the third decimal place, round up when the third decimal is greater than 4 — is applied identically to every taxable line item across all transactions.

**Verifying calculations:** The Sales Tax Register report in TYF displays the rounded per-line tax amount for each transaction. The sum of those rounded line amounts will equal the tax total reflected in the ledger and on the payment. Any variance between the Sales Tax Register total and a vendor invoice that used transaction-level rounding will not exceed one cent per transaction.

---

## Reference

[NC General Statutes - Chapter 105, Article 5](https://www.ncleg.gov/EnactedLegislation/Statutes/PDF/ByArticle/Chapter_105/Article_5.pdf)

---

## 105-164.10. Retail Tax Calculation

For the convenience of the retailer in collecting the tax due under this Article, the Secretary must prescribe tables that compute the tax due on sales. The Secretary must issue a separate table for each rate of tax that may apply to a sale. A retailer is not required to collect tax due under this Article based on a bracket system.

*NC General Statutes - Chapter 105 Article 5 46*

In computing tax due under this Article, the tax computation must be carried to the third decimal place and must round up to the next cent whenever the third decimal place is greater than four. A person liable for tax under this Article may elect to compute the tax due on a transaction on an item or invoice basis and the rounding rule is applied to the aggregate tax due.

*(1957, c. 1340, s. 5; 1961, c. 826, s. 2; 1973, c. 476, s. 193; 1991, c. 689, s. 313; 2013-316, s. 5(e); 2014-3, s. 5.1(f); 2017-204, s. 2.9(h).)*

---

## Explanation of Tax Calculation Methods

The statute permits two approaches for computing sales tax on a transaction. The key difference lies in **when** the rounding rule is applied.

### Item-Level (Detail Line) Tax Calculation ✅ TYF uses this method

In this method, tax is calculated and rounded **individually on each line item** within a payment or purchase order.

**How it works:**
1. For each line item, multiply the taxable amount by the applicable tax rate.
2. Carry the result to the third decimal place.
3. If the third decimal place is **greater than 4**, round **up** to the next cent; otherwise, drop it.
4. Add up all the individually rounded line-item taxes for the transaction total.

**Why this matters for your books:**
When a payment or purchase order has line items coded to different accounts, each line needs its own correctly rounded tax amount so that the ledger entries balance. Rounding the tax once at the end of a multi-account transaction can cause the total posted to the accounts to differ from the check amount by one cent, creating a discrepancy in bank reconciliation.

**Example** (7.25% tax rate):

| Line | Amount | Tax (unrounded) | Tax (rounded) |
|------|--------|-----------------|---------------|
| 1 | $10.00 | $0.725 | $0.73 |
| 2 | $5.00 | $0.3625 | $0.36 |
| 3 | $8.00 | $0.580 | $0.58 |
| **Total** | | | **$1.67** |

> Each line is rounded independently before being added to the total.

---

### Transaction-Level (Invoice) Tax Calculation

In this method, tax is calculated on the **combined total** of all taxable line items in the transaction, and rounding is applied **once** to that combined amount.

**How it works:**
1. Add up all taxable line item amounts into a single subtotal.
2. Multiply the subtotal by the applicable tax rate.
3. Carry the result to the third decimal place.
4. Apply the rounding rule once to that combined tax amount.

**Example** (same 7.25% tax rate):

| Line | Amount |
|------|--------|
| 1 | $10.00 |
| 2 | $5.00 |
| 3 | $8.00 |
| **Total** | **$23.00** |

> $23.00 × 7.25% = $1.6675 → third decimal is **7** (greater than 4) → rounds up to **$1.67**

---

### Why the Two Methods Can Produce Different Results

Because rounding is applied at different stages, the two methods can produce a **1-cent difference** on the same transaction. The difference appears when a line item's tax lands on a midpoint — exactly halfway between two cents — where rounding that line by itself gives a different result than rounding the combined total.

The statute explicitly allows a business to **elect** either method, but the chosen method must be applied consistently to the transaction.

---

## 5-Line Detail Example: Item-Level vs. Transaction-Level

The following example uses a **7.25% tax rate** and shows how the two methods can produce a different result on the same purchase order.

### Line Items

| Line | Description | Amount |
|------|-------------|--------|
| 1 | Office Supplies | $12.49 |
| 2 | Printer Paper | $34.99 |
| 3 | Ink Cartridges | $27.15 |
| 4 | Stapler | $8.75 |
| 5 | USB Drive | $19.99 |

---

### Method 1: Item-Level — TYF

Tax is computed and rounded on **each line individually**, then the rounded amounts are added together.

| Line | Amount | Calculation | Tax (3 decimals) | 3rd Decimal | Rounded Tax |
|------|--------|-------------|------------------|-------------|-------------|
| 1 | $12.49 | $12.49 × 0.0725 | $0.905 | 5 > 4 → ↑ | $0.91 |
| 2 | $34.99 | $34.99 × 0.0725 | $2.536 | 6 > 4 → ↑ | $2.54 |
| 3 | $27.15 | $27.15 × 0.0725 | $1.968 | 8 > 4 → ↑ | $1.97 |
| 4 | $8.75 | $8.75 × 0.0725 | $0.634 | 4 ≤ 4 → = | $0.63 |
| 5 | $19.99 | $19.99 × 0.0725 | $1.449 | 9 > 4 → ↑ | $1.45 |
| **Total** | | | | | **$7.50** |

> Line 4 ($0.634) is **not** rounded up because the third decimal is exactly **4**, which is not *greater than* 4.

---

### Method 2: Transaction-Level

All line amounts are **added together first**, then tax is computed and rounded **once** on the combined total.

| Line | Amount |
|------|--------|
| 1 | $12.49 |
| 2 | $34.99 |
| 3 | $27.15 |
| 4 | $8.75 |
| 5 | $19.99 |
| **Subtotal** | **$103.37** |

> $103.37 × 0.0725 = **$7.494** → third decimal is **4** (not greater than 4) → **no round up**

| Combined Tax (3 decimals) | 3rd Decimal | Rounded Tax |
|---------------------------|-------------|-------------|
| $7.494 | 4 ≤ 4 → = | **$7.49** |

---

### Comparison

| Method | Tax Due | Used by TYF |
|--------|---------|-------------|
| Item-Level | $7.50 | ✅ Yes |
| Transaction-Level | $7.49 | ❌ No |
| **Difference** | **$0.01** | |

> The item-level method produces a **1-cent higher result** in this example. TYF uses item-level rounding so that each line's tax is correctly stated in the ledger, keeping your books in balance when line items are spread across multiple accounts.

---

## Example for Bookkeepers: Multi-Account Payment

This example shows a payment where line items are coded to two different accounts. TYF calculates and rounds tax on each line before posting to the ledger.

**Payment:** Check to Stitch Palette | NC state + county tax rate: 6.75% (4.75% state + 2.00% county)

| Line | Description | Account | Amount | Tax (unrounded) | Tax (rounded) | Line Total |
|------|-------------|---------|--------|-----------------|---------------|------------|
| 1 | Small Shirts | 200.00 Supplies | $45.00 | $3.0375 | $3.04 | $48.04 |
| 2 | Setup Fee | 210.00 Fees | $50.00 | $3.375 | $3.38 | $53.38 |
| 3 | Art Fee | 200.00 Supplies | $37.50 | $2.531 | $2.53 | $40.03 |

**What TYF posts to the ledger:**

| Account | Amount Posted |
|---------|--------------|
| 200.00 Supplies | $88.07 ($48.04 + $40.03) |
| 210.00 Fees | $53.38 |
| Checking Account | $141.45 |

**Check total: $141.45** (sum of all three line totals)

> Notice that the Setup Fee (Line 2) has a tax of $3.375 — exactly halfway between $3.37 and $3.38. Because the third decimal is 5, which is greater than 4, TYF rounds it **up** to $3.38. If the tax had been rounded on the combined total instead, the rounding might go differently and the accounts would not balance to the check amount.

---

## Example for Auditors: Tracing and Verifying Tax Calculations

This example shows how to independently verify that TYF has applied item-level rounding correctly to a transaction.

**Transaction under review:** Same Stitch Palette payment above | Tax rate: 6.75%

**Step 1 — Obtain the transaction detail from TYF.**
Pull the payment from the Payment Register or open the check. Note the amount, tax, and account for each line item.

**Step 2 — Verify each line's tax independently.**

| Line | Amount | Rate | Unrounded Tax | 3rd Decimal | Rule | Expected Rounded Tax | TYF Posted |
|------|--------|------|---------------|-------------|------|----------------------|------------|
| 1 | $45.00 | 6.75% | $3.0375 | 7 > 4 → ↑ | Round up | $3.04 | $3.04 ✅ |
| 2 | $50.00 | 6.75% | $3.3750 | 5 > 4 → ↑ | Round up | $3.38 | $3.38 ✅ |
| 3 | $37.50 | 6.75% | $2.5313 | 1 ≤ 4 → = | No round up | $2.53 | $2.53 ✅ |

**Step 3 — Confirm the tax total on the Sales Tax Register.**
The Sales Tax Register report will show $3.04 + $3.38 + $2.53 = **$8.95** as the tax total for this payment.

**Step 4 — Confirm the check amount ties to the ledger.**

| Account | Ledger Entry | Derivation |
|---------|-------------|------------|
| 200.00 Supplies | $88.07 | ($45.00 + $3.04) + ($37.50 + $2.53) |
| 210.00 Fees | $53.38 | $50.00 + $3.38 |
| **Check Total** | **$141.45** | $88.07 + $53.38 |

> If a vendor invoice shows a different tax total (e.g., $8.94 under transaction-level rounding), the difference will be no more than one cent and is explained by the statutory election. The TYF-calculated amounts are correct under the item-level method.
