<p align="center">
  <img src="assets/logo.png" alt="oinkonto" width="560" />
</p>

<h3 align="center">Quel che resta è tuo.</h3>
<p align="center"><i>What's left is yours.</i></p>

<p align="center">
  <a href="https://oinkonto.com"><b>oinkonto.com</b></a> ·
  Next.js 16 · React 19 · TypeScript strict · Supabase · Vercel
</p>

---

> **This is a showcase repo.** oinkonto is a live product and its source code is private.
> Here you'll find what it does, how it's built and why, with screenshots taken in demo mode.
> The invoices you see are made up.

## The problem

If you're a freelancer or a small business in Italy, the money in your bank account is **not yours**.
Part of it is VAT you'll hand over, part is income tax, part belongs to suppliers, and part goes to
rent and subscriptions next month. Your bank app shows one big number, and you find out the real one
when the VAT advance is due.

## What oinkonto does

It reads your invoices from **Fatture in Cloud** (read-only), takes out everything that isn't yours,
and tells you **how much you can actually spend**.

<p align="center">
  <img src="assets/desk-riepilogo.jpg" alt="Overview: 'Puoi spendere 6.701,90 €' with Oink the pig holding the sign" width="100%" />
</p>

- **Puoi spendere ("you can spend").** Starts from your balance and subtracts VAT, taxes, suppliers to pay and fixed costs, then shows the step-by-step math under "Come ci arrivo".
- **Da confermare ("to confirm").** Nothing enters the numbers without your OK. New invoices show up as cards: confirm, skip, or decide later. An invoice that changes on Fatture in Cloud comes back to confirm.
- **Salvadanaio ("piggy bank").** How much you need to invoice each month to break even, based on your fixed costs.
- **I conti ("the numbers").** Margin without VAT, cash with VAT, collected, paid, fixed costs and the VAT advance calendar.

<table>
  <tr>
    <td width="62%"><img src="assets/desk-conferma.jpg" alt="Confirm screen: one invoice card at a time, Oink pointing at it" /></td>
    <td width="38%"><img src="assets/mob-riepilogo.jpg" alt="Mobile overview" /></td>
  </tr>
  <tr>
    <td><img src="assets/desk-salvadanaio.jpg" alt="Piggy bank: how much do you need to invoice to break even?" /></td>
    <td><img src="assets/desk-conti.jpg" alt="The numbers: fixed costs, margin and cash" /></td>
  </tr>
</table>

## Meet Oink

Oink is the mascot and the interface at the same time: it holds the "you can spend" sign, points at
the invoice you're confirming and waves when the piggy bank is empty. It is drawn and animated in
code with a small spring-physics engine: poses say where it stands, moods what it feels, gestures what
it does (nod, shake, jump, wave, drop a coin). No video files, no animation library.

## Architecture

```
            ┌──────────────────────────┐
  browser ─▶│ Next.js 16 (App Router)  │  Vercel, Frankfurt (fra1)
            │  React 19 UI + Oink      │
            └──────┬──────────┬────────┘
                   │          │
        GET only   │          │  PostgREST
                   ▼          ▼
        ┌────────────────┐  ┌──────────────────────────┐
        │ Fatture in     │  │ Supabase (PostgreSQL)    │
        │ Cloud API      │  │ confirmations, fixed     │
        │ OAuth 2, read  │  │ costs, encrypted tokens  │
        └────────────────┘  └──────────────────────────┘
```

| Layer | What lives there |
|---|---|
| `lib/calcoli/` | The whole money logic: confirm cards, "you can spend", VAT, break-even, self-billed invoices. **Pure functions: no network, no database.** That keeps it fast to test and easy to trust. |
| `lib/server/` | Fatture in Cloud client (GET only), OAuth login, storage (in memory for tests and dev, Supabase in production), the service behind `/api/*`. |
| `components/` | The React page and Oink. |
| `supabase/` | Tables and access rules, as plain SQL migrations. |

### Choices that matter

- **Read-only, by design.** oinkonto asks Fatture in Cloud for read scopes only and only ever sends GET requests. It can't issue, change or delete an invoice.
- **Tokens encrypted at rest.** OAuth tokens are stored with **AES-256-GCM**, with the user context bound as additional authenticated data. Sessions use a random, `HttpOnly` cookie.
- **Money in integer cents.** No floating point anywhere near euros.
- **Human in the loop.** Nothing is counted until you confirm it. Self-billed invoices (*autofatture*) are suggested, never decided for you.
- **An estimate, not tax advice.** The app says so on every page and leaves the tax rate to your accountant.
- **Demo mode.** In development the app runs on made-up invoices and never touches the production database. That's what these screenshots show.

### Quality

- TypeScript `strict`, no runtime dependencies beyond Next and React.
- 46 Vitest tests on the money logic, storage, access and cash flow.
- `npm run verifica` (types + tests + build) has to pass before every deploy.

## Status

Live at **[oinkonto.com](https://oinkonto.com)**. Works with Fatture in Cloud today; other Italian
invoicing platforms, automatic invoice import and an in-app feedback channel are on the roadmap.

## Who made it

Designed and built by **[Melania Rizzuto](https://github.com/Melrizzuto)** at
**[c.lab studio](https://clabstudiomilano.com)**, Milan: brand, mascot, product design and code.
It started from a real need: a studio owner looking at the bank balance and not knowing how much of
it was really theirs.

<sub>oinkonto is an independent product, not affiliated with Fatture in Cloud or TeamSystem. Screenshots use invented data.</sub>
