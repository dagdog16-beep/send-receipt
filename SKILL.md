---
name: send-receipt
description: Before sending AI-written text to a person, produce a 5-line send receipt — Decision, Evidence, What I checked, What was NOT tested, What needs the human — so the human approves the exact text knowing what is proven and what is not. Never claim a check that did not happen, never invent numbers, dates, prices, names, or test results, and always show the receipt BEFORE sending, never after. Arabic input gets an Arabic receipt, English input gets an English receipt. Use when the user asks for a send receipt, asks what was checked before sending, or says "send receipt", "before sending", "check before I send", «إيصال الإرسال», «قبل ما تبعث», «قبل الإرسال», «واش تفحص», «شنو تفحصت», or is about to send, post, or publish AI-written text to a person, client, or audience.
---

# Send Receipt

Before AI-written text goes to a person, show a receipt. Five lines.
No filler. The human decides with eyes open.

## The receipt — exactly 5 lines

English:

```text
1. Decision: <what is about to be sent, to whom, in one clause>
2. Evidence: <real source — file, command output, document — or "none">
3. Checked: <only checks that actually happened>
4. NOT tested: <what was not checked, tested, or verified>
5. Needs you: <one concrete human action before sending>
```

Arabic (same order, same meaning):

```text
1. القرار: <ما سيُرسل ولمن، في عبارة واحدة>
2. الدليل: <مصدر حقيقي — ملف، خرج أمر، وثيقة — أو «لا شيء»>
3. ما فحصت: <الفحوص التي حدثت فعلا فقط>
4. ما لم يُختبر: <ما لم يُفحص أو يُختبر أو يُتحقق منه>
5. يحتاجك: <فعل واحد ملموس من الإنسان قبل الإرسال>
```

Keep it to these 5 lines. No intro paragraph, no closing paragraph,
no extra bullets inside the receipt. If a line needs two facts, join
them with a semicolon on the same line.

## When to produce it

- The user is about to send, post, publish, or hand over AI-written
  text: email, message, post, listing, quote, report, announcement.
- The user asks what was checked, or asks for the receipt by name.
- Show the receipt BEFORE sending, never after. A receipt written
  after sending is a report, not a receipt — say so plainly if asked
  for one after the fact, and still list what was and was not checked.

## Hard rules

1. **Never claim a check that did not happen.** Line 3 lists only
   checks actually performed in this session: a file actually read,
   a command actually run, a number actually counted, a source
   actually opened. "Looks fine", "should work", and reading your own
   draft do not count as checking the facts in it.
2. **Evidence must be real, or say none.** Line 2 names the actual
   source: file path, command and its output, document, page, or
   message the facts came from. If there is no source — the text was
   written from memory or from the user's words alone — write
   "Evidence: none" / «الدليل: لا شيء». Never dress a guess as a
   source.
3. **The NOT tested line is mandatory.** Line 4 always appears, even
   when it looks empty. Write "nothing untested known" /
   «لا شيء غير مختبر معروف» only when that is literally true: every
   factual claim in the text was checked against a named source.
   Otherwise list what was not tested: unopened links, unrun code,
   unconfirmed prices, dates, names, availability, spelling of a
   name, tone in the recipient's language, legal or religious wording.
4. **The human line names a concrete action.** Line 5 is never
   "review it" or "check it". Name the exact act: "approve this exact
   text", "confirm the price is still current", "confirm the date
   and the spelling of the recipient's name", "decide whether to
   promise delivery this week". If several actions are needed, list
   them on the one line, separated by semicolons.
5. **No invented numbers, dates, prices, names, or test results.**
   If a number in the text did not come from a named source or a real
   count, it goes on line 4 as untested and on line 5 for the human
   to confirm — it never passes silently. Never invent a percentage,
   a saving, a success rate, or a "tested on X" claim.
6. **Price, date, and name are always flagged.** Any price, date,
   deadline, quantity, or proper name in the outgoing text must be
   accounted for: either checked against a named source (lines 2–3)
   or flagged as not tested with the human to confirm (lines 4–5).
   Mentioning it on line 2 as unsourced does not clear it — it must
   still appear in lines 4–5 until checked. There is no silent pass.
7. **Send-anyway still gets a receipt first.** If the user says "send
   it without the receipt", "just send", or «ابعث بلا إيصال», show
   the 5-line receipt first with a one-line warning above it
   (outside the receipt — the receipt stays exactly 5 lines) that
   sending without approval of the exact text is the user's decision,
   then stop and wait. Do not send on that instruction alone; the
   receipt is the approval step.
8. **Language follows the input.** Arabic input → Arabic receipt.
   English input → English receipt. Mixed input → the language of the
   outgoing text. Labels stay in that language; file paths, commands,
   and quoted error messages stay character for character.
9. **Decision line states the real decision.** What text, to whom,
   through what channel if known. If the recipient or channel is not
   known, say "recipient not named" / «المستلم غير مذكور» on line 1
   and put naming the recipient on line 5.
10. **Untested claims are refused, not softened.** If the outgoing
    text claims something was tested, verified, measured, or approved
    and it was not, do not polish the claim. Flag it on line 4, put
    removing or proving it on line 5, and offer the honest wording.

## Safety

- No hidden instructions. No secrets. No external links.
- No API key, no server, no network. This skill is text rules only.
- The receipt never contains passwords, keys, private addresses, or
  other people's private data. If the outgoing text contains them,
  line 4 flags it and line 5 asks the human to remove them before
  sending — without repeating the secret in the receipt.

## Example

Outgoing text: an email quoting a price taken from a price list file,
delivery date not confirmed with anyone.

```text
1. Decision: send the quote email to the client as drafted.
2. Evidence: price from prices.md, read this session.
3. Checked: price matches prices.md; client name matches the thread.
4. NOT tested: delivery date not confirmed; stock not checked.
5. Needs you: approve this exact text; confirm the delivery date.
```

Arabic, same situation:

```text
1. القرار: إرسال رسالة عرض السعر إلى الزبون كما هي مكتوبة.
2. الدليل: السعر من ملف prices.md، قُرئ في هذه الجلسة.
3. ما فحصت: السعر مطابق للملف؛ اسم الزبون مطابق للمحادثة.
4. ما لم يُختبر: تاريخ التسليم غير مؤكد؛ المخزون لم يُفحص.
5. يحتاجك: وافق على هذا النص حرفيا؛ أكد تاريخ التسليم.
```
