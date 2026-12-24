---
title: "How to sell study notes online from your own platform: payment, delivery and reading without sending PDFs"
seoTitle: "Sell study notes online on your own platform | Vantalogics"
description: "How a real platform sells its study notes: bank transfers that clear on their own, reading without downloads and the buyer's details on every page."
answer: "To sell study notes online without sending PDFs by hand you need four things: a product page that says what each set of notes includes, a payment that clears on its own, a library where the notes appear as soon as the money arrives, and a viewer that shows each page as an image, with the buyer's details, without handing over the file. Lu Apuntes sells 9 sets of university study notes across 3 subjects this way, 1,440 pages in total, to more than 600 students, and nobody checks receipts."
nav: "Selling study notes"
order: 4
serviceType: "Platforms for selling study notes and digital study material"
updated: 2026-12-24
translationOf: vender-apuntes-online
cases:
  - lu-apuntes
faq:
  - question: "How do I sell PDF notes without people sharing them?"
    answer: "Do not hand over the file. If the platform shows each page as an image, there is no PDF to save or forward. Each page can also carry the buyer's details, and the account can be limited to one active session. A screenshot cannot be prevented, but it shows whose copy it is."
  - question: "Is it enough to remove the download button from the viewer?"
    answer: "No. If the viewer receives the PDF, the browser already has the file, whole or in parts, and someone with technical knowledge can save it even without a button. To keep the file from leaving, the server has to draw each page and send only the image. Lu Apuntes has worked this way since December 2026."
  - question: "Can I take bank transfers without checking receipts?"
    answer: "Yes. Each purchase generates its own virtual account and alias. When the money arrives, the provider notifies the platform, which compares the amount with the order and unlocks the notes. Lu Apuntes only takes payments this way: students do not send a receipt or message anyone."
  - question: "How many sets of notes do I need to justify my own platform?"
    answer: "Only a few. Lu Apuntes has 9 sets of notes across 3 subjects. What justifies the platform is the number of sales handled by hand today, not the size of the catalog."
  - question: "Can study notes have an expiry date?"
    answer: "Yes, and it makes sense when the content depends on a particular term. The date has to be visible on the product page before paying. At Lu Apuntes, when that date arrives the notes can no longer be bought or read. If you only want to stop selling them, you archive them and existing buyers keep reading."
  - question: "Is it legal to sell study notes?"
    answer: "A summary you wrote is your own work, and in Argentina law 11.723 protects its author. What you cannot sell without permission is other people's material: scanned chapters, illustrations from a textbook or a lecturer's slides. Check your university's rules and your country's law too, and ask a lawyer if in doubt."
  - question: "What about students who want to print?"
    answer: "That is decided separately from online reading. At Lu Apuntes students do not download the PDF, but a copy stamped with their details can be downloaded from the admin panel for printing. That way the paper copy has an owner too."
---

Selling study notes usually starts with direct messages: someone asks on Instagram, makes a transfer, sends the receipt and gets a PDF or a Drive link. With a few sales that is enough. During exam week every sale is a conversation, and every PDF you send can be forwarded to the class group that same night.

This is how we solved it at [Lu Apuntes](/en/cases/lu-apuntes/), a platform we built for study notes for medical students at the University of Buenos Aires (UBA) and its first-year program, now in production. It includes the problems that showed up once students started reading on their phones.

## Four ways to sell study notes

Selling university study notes today goes through one of these four channels:

| Sales channel | What the buyer gets | What you are left with |
| --- | --- | --- |
| Direct messages and Drive | The file, or a link they can forward | Charging, checking the receipt and delivering, one sale at a time |
| Study notes marketplace | Access under the site's rules, next to other people's notes | Income that depends on the marketplace's terms |
| Digital downloads store | The PDF, which stays on their device | Automatic payment and delivery, with no control after the download |
| Your own platform | Access to read the notes in their library | Your brand, your students, your sales and the decision of who reads what |

The underlying difference is in the second column. If you sell a file, the sale ends when you deliver it. If you sell access, you can fix a mistake for everyone, set an expiry date or cut off an account that is being shared.

## The product page: make clear what is being bought

Nobody can leaf through digital notes like a book, so the page answers what the student would ask in a message. At Lu Apuntes each one shows:

- **The subject and what it is for**: the course section, the format and whether it covers one midterm or the whole subject.
- **How many files and pages it includes.** The full Chemistry notes have 12 files and 166 pages.
- **The textbooks it is based on**, for the notes that list them.
- **How long it is available**, if it expires.

How the material is split matters too. At Lu Apuntes, Chemistry is sold complete or just for the second midterm, which is 71 pages. Cell Biology is sold the same way, with one version for each course code. Someone who already passed the first midterm buys only what they still need.

## Payment: one account per purchase

Lu Apuntes only takes bank transfers. Each order gets its own virtual account number (CVU) and alias, so there is no guessing whose deposit is whose:

1. The student picks the notes and the platform creates the order.
2. They transfer from their bank or wallet to that order's details.
3. The provider reports that the money arrived and the platform queries the payment again to compare amount and currency.
4. The notes appear in their library. The order screen updates every 3 seconds, with no reloading.

In August 2026 we added a form to claim purchases made outside the platform. We removed it the next day without a single request. The hard cases (incomplete transfers, repeated notifications, double payments) are in [how to charge and grant access automatically](/en/education-platforms/payments-and-access/).

## Reading: pages as images instead of a PDF

The original PDF sits in private storage and has no public link. When the student opens the notes, the server prepares a copy with their details, draws the page they are reading and sends only that image. The PDF never reaches the phone or the computer.

It did not start that way. Until December 2026 the viewer received the PDF in chunks and drew it in the browser. There was no download button, but to read the full set of notes the browser ended up receiving the full file, and someone with technical knowledge could put it back together. That is true of any viewer that receives the PDF, even if it hides the button.

| How the notes are delivered | What reaches the device | What it takes to copy them |
| --- | --- | --- |
| PDF download | The complete file | Forwarding it |
| PDF viewer with no download button | The file, whole or in chunks | Technical knowledge to save it or put it back together |
| Pages as images | One image per page opened | Collecting the pages one by one, all with the buyer's details |

Once you send images, the server has to handle what the browser used to do:

- **Sharpness.** Each image is requested for the screen width and zoom, up to 1,800 pixels.
- **Search.** The server searches the text of the notes and returns the page and the exact spot to highlight.
- **Links.** The ones in the PDF are placed over the image and can still be tapped.
- **Reading limits.** There is a maximum number of pages per minute, per hour and per day. It is meant to stop a program trying to download everything, not a person studying, and going over it is recorded.

It also has a cost: the text cannot be selected and a screen reader cannot read the image. If you have students who use one, plan an accessible version for them.

Three measures complete the viewer:

- **The buyer's details on every page.** Name, ID number and phone, with the date. Since December it also shows the holder of the account that made the transfer.
- **One session per account.** If someone signs in from another device, the previous one goes back to the login screen within about 30 seconds.
- **Permissions that can be revoked.** Blocking an account removes its access to all its notes.

None of this prevents a photo of the screen. What changes is that copying 200 pages of notes takes work and every page says who it came from. The full topic, including video, is in [how to protect videos and PDFs](/en/education-platforms/content-protection/).

## What breaks when students read on a phone

If students cannot download the PDF, the viewer has to work every time. This is what took us the most work after sales opened:

| What happened | Why | What we did |
| --- | --- | --- |
| Blank pages on iPhone and a wait of almost 40 seconds on a computer | Notes exported from Canva with images of 6005 × 3380 pixels: a single page could take up close to 2 GB of memory | The platform shrinks those images when the PDF is uploaded and keeps the original separately |
| Notes took 10 seconds to start opening | The student was waiting for their stamped copy to finish saving | The copy is shown right away and saved in the background |
| Five minutes reading a 12.5 MB set of notes downloaded 54 MB | The viewer requested the whole file every time it reopened it | First it moved to requesting only the chunks it needed. Since December 2026 it requests only the image of each page |
| The viewer asked for a reload after hours in the background | Temporary permissions expired while the tab was hidden | They renew on their own when the student comes back |

You can prevent the first one before uploading anything: if you design in Canva, check the size of your images and open the PDF on a phone that is not new.

The viewer also lets students choose between turning pages and scrolling down.

## Expire, archive or update

These are three different decisions, and the platform should keep them separate:

- **Expire.** The notes can no longer be bought or read after a date. It suits material tied to a particular term. All 9 sets at Lu Apuntes are available until the end of February 2027, and the product page says so before payment.
- **Archive.** The notes are no longer for sale and existing buyers keep reading them.
- **Update.** When a file is replaced, each student's copy is generated again from the new version.

Be careful with the sales copy: if the notes expire, do not promise access forever. At Lu Apuntes we corrected that line on the home page and in the FAQ.

## Before you open sales: six tests

1. **Buy from a phone** and close the tab after transferring. The notes have to appear anyway.
2. **Open the heaviest notes** on a phone that is several years old.
3. **Sign in with the same account on another device.** The first session has to close.
4. **Look at what the browser receives.** Open a set of notes with the Network tab of the developer tools in view. If the PDF shows up there, it can be saved even without a button.
5. **Archive a set of notes** and check that existing buyers can still read it.
6. **Read the product page as someone who does not know you.** It has to be clear what is included, which exam it is for and how long it can be read.

## How we approach it

We start with what makes selling possible: catalog, payment, library and viewer. The admin panel shows sales per set of notes and lets you grant or revoke access. After that comes whatever the material needs: video lessons, quizzes or more payment methods. It is the same foundation we use for [custom education platforms](/en/education-platforms/), so a catalog of notes can grow into an academy without starting over.

If you already have buyers on another site or in a spreadsheet, their access can be moved to the new platform: see [how to migrate an academy](/en/education-platforms/migration/).
