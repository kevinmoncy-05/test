---
name: opp-to-quote
description: >
  Create a Quote (Order Form) and Order in Salesforce from an Opportunity link.
  Use whenever the user drops a Salesforce Opportunity URL or Opportunity ID
  (starts with 006) and wants a quote, order form, or order created/prepared
  for it — e.g. "make a quote for this opp", "generate the order form",
  or just pastes an opportunity link with no other context.
---

# Opportunity → Quote (Order Form) + Order

Turn a Salesforce Opportunity link into a ready-to-go Quote (Order Form) and
Order. This org runs **Nue CPQ** (`Ruby__*` fields): the Quote **is** the
Order Form, and the Order is normally generated from the *primary* quote by
automation at close-won.

**This is a production org. Never create or update any record without showing
the user the exact prepared field values and getting explicit confirmation
first.**

## Step 1 — Parse the Opportunity link

Accept any of these and extract the 15/18-char ID starting with `006`:

- `https://<org>.lightning.force.com/lightning/r/Opportunity/006.../view`
- `https://<org>.my.salesforce.com/006...`
- A bare `006...` ID

Keep the instance base URL (e.g. `https://<org>.lightning.force.com`) — it is
needed for deep links in Step 5. If the user gave a bare ID, build links from
the `urls` in `get_user_info` instead.

## Step 2 — Pull the Opportunity bundle

Connector limits to respect (both verified against this org):
- **Max 2 subqueries per SOQL** — 3+ is rejected as "Query too complex".
- **No `CurrencyIsoCode`** — single-currency org; the field does not exist.

Query 1 — opportunity, account, lines, contacts (validated):

```sql
SELECT Id, Name, AccountId, Account.Name, Account.BillingStreet,
       Account.BillingCity, Account.BillingState, Account.BillingPostalCode,
       Account.BillingCountry, Amount, CloseDate, StageName, OwnerId,
       Pricebook2Id,
       (SELECT Id, Product2Id, Product2.Name, PricebookEntryId, Quantity,
               UnitPrice, TotalPrice, Description FROM OpportunityLineItems),
       (SELECT ContactId, Contact.Name, Contact.Email, IsPrimary, Role
        FROM OpportunityContactRoles)
FROM Opportunity WHERE Id = '<OPP_ID>'
```

Query 2 — existing quotes on the opp (validated):

```sql
SELECT Id, Name, Status, QuoteNumber, Ruby__IsPrimaryQuote__c, Quote_Type__c,
       Contract_Type__c, Ruby__SubscriptionStartDate__c,
       Ruby__SubscriptionTerm__c, Ruby__TotalAmount__c
FROM Quote WHERE OpportunityId = '<OPP_ID>' ORDER BY CreatedDate DESC
```

If a quote already exists, tell the user before doing anything else — they may
want to reuse or clone it rather than create a duplicate. If one is already
`Ruby__IsPrimaryQuote__c = true`, the new quote must NOT be marked primary.

If the opportunity has no line items, say so and ask whether to proceed with a
header-only quote (line items can be added in the Nue quote editor).

## Step 3 — Ask for what can't be derived

Ask the user (one round of questions, with sensible defaults offered):

| Field | Default to offer |
|---|---|
| Subscription start date (`Ruby__SubscriptionStartDate__c`) | Opportunity CloseDate (or 1st of next month) |
| Subscription term, months (`Ruby__SubscriptionTerm__c`) | 12 |
| Quote type (`Quote_Type__c`) | `Standard OF` (others: Public Sector OF, Reseller OF, Addendum/Vertex OF, Enterprise Self-Serve) |
| Contract type (`Contract_Type__c`) | `New Contract` (others: Amendment, Renewal, Superseding Contract) |
| Payment term (`Ruby__PaymentTerm__c`) | `Net 30` |
| Billing period (`Ruby__BillingFrequency__c`) | `Annual` |

Skip the round-trip if the user already supplied these in their message.

## Step 4 — Build the records

### Quote (Order Form) header

| Quote field | Value |
|---|---|
| `Name` | `<Opportunity Name> - OF <YYYY-MM-DD>` (≤255 chars) |
| `OpportunityId` | the opp ID |
| `Pricebook2Id` | Opportunity `Pricebook2Id` |
| `ContactId` | primary OpportunityContactRole's ContactId (if any) |
| `Status` | `Draft` |
| `ExpirationDate` | CloseDate + 30 days |
| `BillingName` / `BillingStreet` / `BillingCity` / `BillingState` / `BillingPostalCode` / `BillingCountry` | from Account billing address |
| `Quote_Type__c`, `Contract_Type__c`, `Ruby__SubscriptionStartDate__c`, `Ruby__SubscriptionTerm__c`, `Ruby__PaymentTerm__c`, `Ruby__BillingFrequency__c` | from Step 3 |
| `Ruby__IsPrimaryQuote__c` | `true` **only if** no existing primary quote on the opp |

Never set: `Approval_Status__c` (restricted), any read-only rollup
(`Total_*`, `*_Count__c`, `Ruby__TCV__c`, ...), or approval/discount
machinery fields. Nue recalculates totals from line items — do not write
totals on the header.

### Quote line items (one per OpportunityLineItem)

| QuoteLineItem field | Value |
|---|---|
| `QuoteId` | the new quote's ID |
| `Product2Id` / `PricebookEntryId` | from the opp line |
| `Quantity` / `UnitPrice` | from the opp line (starting point — Nue's pricing engine recalculates on save) |
| `Description` | from the opp line, if present |
| `Ruby__SubscriptionStartDate__c` | quote's subscription start |

### Order (only if the user explicitly wants one now)

Orders here are normally **auto-generated from the primary quote at
close-won** — creating one by hand is the exception. Warn the user, and only
proceed if they confirm they want a manual Draft order:

| Order field | Value |
|---|---|
| `AccountId`, `OpportunityId`, `Pricebook2Id` | from the opp |
| `QuoteId` | the new quote |
| `Name` | same convention as the quote |
| `Status` | `Draft` |
| `EffectiveDate` | subscription start date |
| Billing address fields | from Account |

## Step 5 — Create, or fall back to a prefilled form

First check `salesforce_list_enabled_objects`. **As of the last check, Quote,
QuoteLineItem, Order, and OrderItem are NOT create-enabled through this
connector** — only Account, Contact, Lead, Opportunity,
OpportunityContactRole and a few custom objects are. Check at runtime anyway;
the allowlist may have changed.

**If create is enabled:** show the full field table from Step 4, get explicit
user confirmation, then `salesforce_create_object` the Quote, then each
QuoteLineItem (then the Order + OrderItems if requested). Report every created
record with its link:
`<instance>/lightning/r/Quote/<Id>/view`.

**If create is NOT enabled (current state):** deliver a prefilled package
instead — do not present this as a failure, it is the expected path:

1. A Lightning **deep link that opens the New Quote form prefilled**:

   ```
   <instance>/lightning/o/Quote/new?defaultFieldValues=
     OpportunityId=<OPP_ID>,Name=<url-encoded name>,ExpirationDate=<YYYY-MM-DD>
   ```

   Field pairs are comma-separated; URL-encode values (spaces → `%20`).
   Only simple writable fields work in `defaultFieldValues` — keep it to
   OpportunityId, Name, dates, and picklist values.

2. The complete field tables from Step 4 (header + line items) so the user
   can fill the rest of the form in one pass.

3. A note that an org admin can enable Quote/Order writes for this connector
   if they want one-click creation in the future.

## Step 6 — Wrap up

End with a short summary: what was created (or prepared), links to the
opportunity and quote, and any follow-ups (e.g. "quote is Draft — submit for
approval in Salesforce when pricing is final"; "order will be auto-generated
at close-won from the primary quote").
