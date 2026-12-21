---
title: "How to migrate a membership to another platform: cards, renewals and access"
seoTitle: "How to Migrate a Membership Site | Vantalogics"
description: "What happens to cards and active subscriptions when you change membership platforms, which members have to subscribe again and how to avoid double billing."
answer: "To migrate a membership to another platform, first find out who stores the cards. If payments land in your own Stripe account or another processor of yours, subscriptions can be kept or transferred without the member doing anything. If the platform charges on your behalf, as Hotmart or Patreon do, each member has to subscribe again. In both cases every person is imported with the date they have already paid through, and the old billing stops before the new one starts."
nav: "Migrate a membership"
order: 6
serviceType: "Membership and subscription migration to a platform of your own"
updated: 2026-12-21
translationOf: migrar-una-membresia
cases:
  - apoyo-escolar-rv
faq:
  - question: "Do members have to enter their card again?"
    answer: "It depends on who stores it. If you charge through your own Stripe account, the card is already in your account and can keep being used. If you change processors, the two of them can transfer the cards through an encrypted process, as long as both are PCI compliant. If the platform is the one charging, as with Hotmart or Patreon, the member has to subscribe again."
  - question: "How do I avoid charging a member twice during the migration?"
    answer: "Only one system can have each person's next charge scheduled. The new subscription is created with a start date after the last period billed on the old one, and the old one is cancelled before its next charge. It helps to move members in groups by renewal date and to check the first full cycle member by member."
  - question: "How long does it take to transfer stored cards?"
    answer: "According to Stripe's documentation, the previous processor can take anywhere from a few days to several months to deliver the data, and the import typically completes within 10 business days of receiving it. Request it before you set the date of the move. In the meantime you can keep charging on the previous processor."
  - question: "What do I do with members who cancelled but still have paid time left?"
    answer: "Import them too, with access until the date they paid for and no renewal scheduled. They are the ones most often forgotten, because the export lists them as cancelled. They are also the most likely to complain, and they are right to."
  - question: "Can I pause subscriptions while I move?"
    answer: "For a short time. On Mercado Pago, a subscription paused for 90 days is cancelled automatically and can no longer be reactivated, and pausing does not stop a charge already in progress. If the move drags on, it is safer to leave the old subscription active and move each member right after they are charged."
  - question: "Can a membership work without automatic billing?"
    answer: "Yes. The member buys a plan with a fixed length and renews it when it is about to expire. That is how Apoyo Escolar RV works: the plan can be renewed from 15 days before and, when paid through Mercado Pago, the new period starts when the current one ends. A membership like this is simpler to migrate, because there is no card to transfer."
---

Moving a course that was sold once means moving a purchase. Moving a membership means moving a charge that is due to repeat. If something goes wrong, the member pays twice, or does not pay and nobody notices until the following month.

This guide covers the recurring part: cards, renewals and time-based access. What every move has in common, such as exports, duplicate emails and the dry run, is in [how to migrate an online academy](/en/education-platforms/migration/).

## Who stores the card decides almost everything

Before comparing platforms, open the place where you see the money from your charges. Is it a processor account in your name, or the platform's dashboard?

| How you charge today | What can be moved | What the member has to do |
| --- | --- | --- |
| Through your own Stripe account, connected to the platform | Cards and subscriptions are already in your account. The new platform can use them | Nothing, if the previous connection allows it (see below) |
| Through your account at one processor, and you want to switch to another | The cards, [between PCI-compliant processors](https://docs.stripe.com/get-started/data-migrations/pan-export). Subscriptions are created again | Nothing, unless their payment method cannot be transferred |
| Through PayPal Standard inside WooCommerce | History and dates. The subscription [cannot be imported](https://woocommerce.com/document/subscriptions/migrating-subscribers-woocommerce-subscriptions/) | Subscribe again |
| The platform charges for you and pays you out, as Hotmart or Patreon do | The member list. Patreon has [no direct path](https://docs.ghost.org/migration/patreon) for taking paid subscriptions with you | Subscribe again |
| Fixed-length plans the member renews by hand | Everything: you only import the date they paid through | Nothing |

The second case surprises many people. The card does not travel in a file you download: one processor hands it to the other, encrypted. Stripe does this [in both directions](https://docs.stripe.com/get-started/data-migrations/pan-import), and warns that the previous processor can take from a few days to several months to prepare the data. That lead time sets the date of the move far more than development does.

### If you use your own Stripe account, ask what happens when you disconnect

Owning the account is not enough. What matters is how the platform created each subscription. [Stripe documents](https://docs.stripe.com/connect/subscriptions) that disconnecting a platform does not cancel subscriptions automatically, and that what happens next depends on the charge type:

- With direct charges, they keep running in your account. If they carried a fee for the platform, **that fee keeps being collected** until you remove it.
- In the other setups, invoices keep being generated, but they may never be charged, or be charged without the money reaching you.

That is why you should not disconnect anything on day one. First look at a real subscription in the Stripe dashboard, then decide.

### If you charge through Mercado Pago

The subscription lives in Mercado Pago and is managed through its API. [Three rules in its documentation](https://www.mercadopago.com.ar/developers/es/docs/subscriptions/subscription-management) matter in a move:

- **Cancelling is final.** A cancelled subscription cannot be reactivated: you have to create another one, and the member has to authorize it.
- **Pausing has a limit.** After 90 days paused, it is cancelled automatically.
- **Pausing does not stop a charge in progress.** Nor its retries.

Before cancelling anything, confirm with the current platform which account the subscriptions were created with and whether they can be managed from another application.

## The one field you cannot skip: how far each member has paid

In a membership, "active" is not enough. You need a date per person. The file you import carries at least: email, plan, status, date of the last charge, date of the next one, member since, the customer ID at the processor, and any special terms, such as a discount or an old price you promised to keep.

With that, every status has a destination:

| Status on the old platform | How it enters the new one | Common mistake |
| --- | --- | --- |
| Active | Access until the next charge, plus a few days of grace | Giving them a month from the day of the import |
| On trial | Access until the trial ends, with the first charge that day | Charging them on moving day |
| With a failed payment | Resolved on the old platform before moving them | Importing them as active and losing that charge |
| Paused | No access, with the date they planned to return | Reactivating them by accident |
| Cancelled, with paid time left | Access until the date they paid for, no renewal | Leaving them out because it says "cancelled" |
| Cancelled and expired | No access. A contact, not a member | Sending them the welcome email |

An example with dates. Someone pays on the 14th of every month and the move is on March 1. They enter the new platform with access until March 14. If they have to subscribe again, their new plan starts on the 14th, not the 1st. If they pay on the 5th, it still starts on the 14th. Paying early must not cost them days.

## Moving the billing in six steps

1. **Close sign-ups on the old platform.** New members go straight to the new one. From that day on, the list to move only gets shorter.
2. **Import everyone with their date.** Without touching any billing yet. Every member can already use the new platform while the old one keeps charging them.
3. **Rehearse with a small group.** Ten members in different situations: one monthly, one annual, one with a discount, one cancelled with paid time left. Follow each of them past their renewal.
4. **Move by renewal date.** Each member moves right after the old platform charges them. That gives you almost a full period to fix a problem before the next charge.
5. **Create the new one and cancel the old one, in that order and with separate dates.** The new one starts when the paid time ends. The old one is cancelled before its next charge. Stripe recommends [scheduling the start after the last charge from the old subscription](https://docs.stripe.com/billing/subscriptions/import-subscriptions-toolkit) precisely to avoid billing twice.
6. **Watch the first full cycle.** Each member should have one charge, in one system, on the right date. Annual plans take a year to come around: put that check on the calendar now.

The old platform's automatic emails are turned off in step 5. A member who gets "your subscription has been cancelled" with no context writes to support, or thinks you removed them.

## When members have to subscribe again

There is no way to avoid losing some people at this step, and it is worth distrusting anyone who promises a percentage. You can make coming back easy:

- **They lose nothing by moving.** Same price, same member-since date and the days they already paid for.
- **A personal link.** They open it, see their plan already selected and only add a payment method.
- **Notify them close to their renewal, not everyone on the same day.** Someone who paid yesterday has no reason to act today.
- **Give them a specific date.** "Your current access runs until March 14" is clearer than "we are migrating".
- **Keep the old one active until they move.** While they keep paying there, they have to keep their access on the new one.

Measure it as a funnel: how many got the notice, how many opened their link and how many ended up with the new subscription. If the drop is in the last step, the problem is usually the payment method and not the email.

## What we have done and what we have not

[Apoyo Escolar RV](/en/cases/apoyo-escolar-rv/) sells time-based access, but it does not bill automatically: each plan lasts a number of months and the student renews it. What we say about dates and access comes from there. What we say about transferring cards and subscriptions comes from each processor's documentation, linked at each point.

That migration left four rules that work for any membership:

- **Imported access counts from the original purchase.** Every purchase coming from Tiendup or WooCommerce was set to expire 12 months after its original date, not after the import.
- **Renewing early does not cost days.** The plan can be renewed from 15 days before. Until November 2026 the new period counted from the payment, so anyone renewing ten days early lost them. With Mercado Pago it now starts when the current one expires.
- **Expiry has two checks.** Each purchase schedules its own closing, and an hourly sweep looks for any left open.
- **Access is not calculated by reading payments.** It is a permission with its own date. That is why you can import someone who never paid on the new platform without making up an order for them. The detail is in [payments and automatic access](/en/education-platforms/payments-and-access/).

## How to protect a membership's content

A membership has a risk that a single course does not: someone pays for a month, downloads everything and cancels. Three decisions reduce it, and the move is a good time to make them:

- **Access ends with the paid period**, files included. A download link that never expires keeps working after they leave.
- **The back catalogue opens gradually.** Someone who joins today does not need three years of lessons on day one. It can be unlocked by month or by module.
- **PDFs carry the email of whoever downloaded them.** If one circulates, you know which account it came from.

What each measure stops, and what it does not, is in [how to protect videos and PDFs](/en/education-platforms/content-protection/). If the membership includes a group, the removal has to reach it too: we explain it in [WhatsApp groups for courses](/en/education-platforms/whatsapp-groups-for-online-courses/).

## Six tests before moving the first group

1. A monthly member charged yesterday: do they see the right date for their next charge?
2. A cancelled member with paid time left: can they get in today, and do they lose access on the right day?
3. Someone who subscribes again ten days early: do they keep those ten days?
4. A failed payment on the new platform: does the member get a notice and some time before losing access?
5. A member on an old price: do they keep it on the second renewal, and not only on the first?
6. The list of upcoming charges from both systems, matched by email: is anyone on both?

The sixth is the most important. Repeat it every day while the move lasts.

## How we approach it

We start by finding out where the cards are and building the list with each member's status and date. That tells you how many will move without noticing and how many have to subscribe again, before you commit to a date. Then we build billing and access, rehearse with a small group and move by renewal date.

If your membership is just starting, the order is the same with fewer steps: charge from day one through an account of your own, so the next move does not depend on anyone. What a complete platform includes is in [custom education platform development](/en/education-platforms/).
