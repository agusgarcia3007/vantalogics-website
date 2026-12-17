---
title: "WhatsApp groups for online courses: how to grant and remove access"
seoTitle: "WhatsApp Groups for Online Courses | Vantalogics"
description: "How to grant and remove access to a paid course's WhatsApp group, why the official API falls short (8 people per group) and what belongs on your own platform."
answer: "To run the WhatsApp group of a paid course, the list of who may be in it has to come from current purchases, not from the group. The platform emails the link when the payment clears, an admin approves whoever joins and, when access expires, the platform checks whether the person renewed before they are removed. WhatsApp's official Groups API allows 8 participants per group, so it does not work for a whole course."
nav: "WhatsApp groups"
order: 5
serviceType: "Education platforms with course groups and community"
updated: 2026-12-17
translationOf: grupos-de-whatsapp-para-cursos
cases:
  - apoyo-escolar-rv
faq:
  - question: "Can students be added to a WhatsApp group automatically when they buy a course?"
    answer: "The part worth automating is the invitation: when the payment clears, the platform emails the student the group link and they decide to join. WhatsApp's official API does not let a business add people directly either, only invite them with a link, and it allows 8 participants per group."
  - question: "How many people fit in a WhatsApp group?"
    answer: "Up to 1,024 in a group created in the app. In groups created with the official business API the maximum is 8. If a course has more than 1,024 students you need several groups, or you move the conversation to the platform."
  - question: "How do I keep out people who did not buy the course?"
    answer: "A group link can be forwarded, so it is not enough on its own. Turn on the option to approve new members, which is off by default, and only approve phone numbers that match a current purchase. If the link leaked, reset it: the previous one stops working."
  - question: "How do I remove students from the group when their course access expires?"
    answer: "The platform knows the day each purchase expires, so it can prepare the list of removals. Before removing anyone, check that they have not renewed and that no other current purchase includes the same group. The account doing the removal has to be a group admin, or the removal fails."
  - question: "Can WhatsApp block the course's number?"
    answer: "Yes. WhatsApp says its products are not designed for automated or bulk messaging and that using them that way violates its terms. That is why the number behind the groups should not be the one you sell with, and no material or access should exist only inside the group."
  - question: "Is a WhatsApp group better than a chat inside the platform?"
    answer: "They do different jobs. WhatsApp has the advantage that students already use it, and it works for announcements and everyday contact. The platform's chat and forum follow each student's access without anyone updating them, and answers stay organized by course and lesson. At Apoyo Escolar RV the two coexist."
---

The WhatsApp group is the first thing almost every academy sets up and the last thing anyone tidies. At the start, the teacher adds each student by hand. With a hundred students per course the problems show up: people who paid and never got the link, people who came in through a forwarded link, and people whose course expired months ago and are still inside.

This guide comes from [Apoyo Escolar RV](/en/cases/apoyo-escolar-rv/), a platform we built that has Q&A groups per course. It covers what can be automated, what cannot, and what is better kept out of WhatsApp.

## Four ways to run a group for your course

| Option | How many people | How the student joins | What to watch |
| --- | --- | --- | --- |
| Group created in the app | [Up to 1,024](https://faq.whatsapp.com/3242937609289432) | With a link, or added by an admin | A person handles every addition and removal |
| Official Groups API | [Up to 8 per group](https://developers.facebook.com/documentation/business-messaging/whatsapp/groups/) | Only with a link | Requires an official business account. Works for small tutoring groups, not for a whole course |
| Unofficial tool connected to a number | Same as a regular group | Depends on the tool | WhatsApp can block the number |
| Chat or forum on your platform | As many as you decide | With their account, while they have the course | The student has to open the platform |

The official API looks like the obvious answer for managing student groups, but Meta's documentation sets a maximum of 8 participants. On that route, a course with 200 students would need 25 groups.

On the third, WhatsApp is explicit: its products [are not designed for automated or bulk messaging](https://faq.whatsapp.com/5957850900902049), and using them that way violates its terms. If you still choose that route, do it knowing the number can be lost.

## Joining: send the link, do not add the person

At Apoyo Escolar RV the platform does not add anyone to a group. When a purchase clears and its plan includes Q&A with the teacher, the platform emails the student the link to their course group. If the plan does not include Q&A, the email is not sent.

Inviting instead of adding has two advantages. The student decides whether to join with their number, which the other members will see. And the academy does not add dozens of people at once who do not have it in their contacts, which they may report as spam.

It also has a consequence worth knowing: **the platform knows who it invited, not who is in the group**. When we reviewed 10,709 join records, 10,184 only said that the link had been sent by email. Whether the person tapped it, the database did not know. A report of "students in the group" built from invitations sent gives a false number.

### The link gets forwarded

A group link is the same for everyone, and anyone can share it. Three measures make up for that:

- **Approve new members.** It is an option in the group permissions and it is [off by default](https://faq.whatsapp.com/1110600769849613). With it on, whoever opens the link waits until an admin accepts them.
- **Match the phone number against purchases.** Whoever approves needs a list of phone numbers with current access to that course. For them to match, the platform stores every number in the same format, with its country code.
- **One group per course.** If two courses share a group, removing someone because one expired cuts them off from the other, which may still be paid for.

## Leaving: check before you remove

The expiry date is what keeps everything in order. On the platform, each purchase schedules its own expiry the day it clears, and an hourly check looks for any that were left unprocessed. If the scheduled task is lost, access is still cut off.

The group needs an extra step, because removing a paying student by mistake is worse than leaving an expired one in for another day:

1. **Did they renew?** Look for another current purchase of the same course. If there is one, nothing changes. An early renewal moves the date, so check the current one and not the one scheduled at purchase.
2. **Are they in the group?** They may never have joined, or may have left on their own. That counts as a completed removal, not as an error.
3. **Is the account doing the removal an admin?** If it is not, WhatsApp rejects the removal. That rejection has to raise an alert, because from the outside everything looks fine.
4. **Was it recorded?** Who left, from which course, when and why. It is what lets you answer when someone writes "I was removed from the group".

There is also a prior condition: the sales page has to say how long the group lasts. Someone who bought without knowing will feel the removal as a change in the rules.

## When the group is lost

A group can end up blocked or unusable overnight. If it was the only place your students were, the academy has nobody to notify. In August 2026 we prepared Apoyo Escolar RV to move an entire group, and these are the decisions that stayed:

- **The list comes from purchases.** The people invited are those entitled to be there, with a cleared, current purchase that includes Q&A. There is no attempt to rebuild who was in the old group.
- **One person, one email.** Someone who renewed has two purchases of the same course and gets a single notice.
- **Simulate first.** The send button stays disabled until a simulation has been run with that exact list. If the list changes, it has to be simulated again.
- **Send slowly.** 30 emails per minute. For 5,000 students that is about three hours, and nobody misses a lesson because the link arrived later.
- **Pressing twice does not send twice.** Each message has a fixed identifier per group and student.

The same applies to actions left waiting when the number does not respond. Since October 2026, before running a delayed action the platform looks at the purchase again: it does not invite someone who no longer has access, and it does not remove someone who renewed in the meantime.

## What belongs on WhatsApp and what belongs on the platform

The group works well for anything immediate. Whatever has to last, or depends on who paid, works better in a place that knows about purchases.

| What | Where it fits | Why |
| --- | --- | --- |
| Daily announcements, schedule changes, encouragement before an exam | WhatsApp | Students see it without opening anything else |
| Questions about a lesson | Platform forum | The question stays next to its lesson and helps the next student |
| Conversation between classmates | Either one | On the platform nobody shows their phone number |
| PDFs, videos and lesson links | Platform | Whatever is uploaded to a group can be forwarded and never expires |
| Recordings and Q&A material | Platform | Whoever joins later needs it too |

At Apoyo Escolar RV, each course has a chat for students with a current purchase and a Q&A forum for plans that include it, where each question shows which lesson it came from. When the purchase expires, the student can no longer open either one. There is no list to update, because the purchase itself is the permission.

Course material is the most delicate point. A PDF sent to the group is already out of your control, even if you later remove everyone. How to look after it is covered in [how to protect videos and PDFs](/en/education-platforms/content-protection/).

## Seven things to check in your groups today

1. Pick ten random members of a group and look up their purchase. It is the fastest way to see how messy it is.
2. Look for three students whose course has expired. If they are still inside, removals are not working.
3. Turn on the option to approve new members.
4. Reset the link if you ever posted it on social media or on an open page.
5. Make sure there are at least two admins, on two different phones.
6. Confirm that the number behind the groups is not the one you use for sales.
7. Keep a list of students with their email outside WhatsApp. If the group disappears tomorrow, it is the only thing that lets you bring them back together.

## How we approach it

We start with the fact everything else depends on: which purchase gives a right to which group, and until when. Once that is settled, the invitation goes out on its own when [the payment clears](/en/education-platforms/payments-and-access/) and the list of removals is prepared every day. Then we look at which part of the conversation is worth bringing to [your own platform](/en/education-platforms/), course by course, without closing the groups that already work.

If your students are on another platform and spread across several groups today, move the purchases first and the groups second: see [how to migrate an academy](/en/education-platforms/migration/).
