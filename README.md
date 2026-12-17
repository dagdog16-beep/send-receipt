# send-receipt

**Five lines before you send. Know what is proven, what is not.**

AI writes the email, the post, the quote. You press send. Between the
two sits a gap: which facts were actually checked, which were written
from memory, and what still needs your eyes. This free skill closes
that gap with a 5-line receipt, shown before sending, never after:

```text
1. Decision: send the quote email to the client as drafted.
2. Evidence: price from prices.md, read this session.
3. Checked: price matches prices.md; client name matches the thread.
4. NOT tested: delivery date not confirmed; stock not checked.
5. Needs you: approve this exact text; confirm the delivery date.
```

Part of the EveryMind family by Dagdog Tools. Paid companions: Skill Vault — https://dagdog2.gumroad.com/l/skill-vault · Trust Badge — https://dagdog2.gumroad.com/l/trust-badge (also on Payhip: https://payhip.com/b/yqjQl · https://payhip.com/b/irj3l)

> العربية في الأسفل — قسم عربي كامل بعد القسم الإنجليزي.

## The five lines

1. **Decision** — what is about to be sent, and to whom.
2. **Evidence** — the real source (file, command output, document),
   or the honest word "none".
3. **Checked** — only checks that actually happened. Never a claim
   of a check that did not.
4. **NOT tested** — mandatory, always present. "Nothing untested
   known" only when every factual claim was checked against a named
   source; otherwise the untested list, in plain words.
5. **Needs you** — one concrete human action: approve this exact
   text, confirm the price, confirm the date, confirm the spelling
   of a name. Never a vague "review it".

## Rules that do the work

- No invented numbers, dates, prices, names, or test results. An
  unsourced number is flagged as untested, not passed silently.
- Price, date, and name in the outgoing text are always accounted
  for: checked against a named source, or flagged for the human.
- "Send it without the receipt" still gets the receipt first, with a
  warning. The receipt is the approval step.
- Arabic input gets an Arabic receipt; English input gets an English
  receipt. Same five lines, same order.
- An untested claim in the draft ("fully tested", "verified") is
  refused and flagged, never polished into softer wording.

See `examples/examples.md` for worked receipts and
`tests/test_cases.md` for the behaviour cases.

## Install

Copy `SKILL.md` into your agent's skills folder. That is all.

- No API key.
- No server.
- No network.
- Text rules only; nothing runs, nothing is uploaded.

## Usage

Ask before sending: "send receipt", "before sending", «إيصال
الإرسال», «قبل ما تبعث», «واش تفحص». Or simply draft the outgoing
text with your agent and ask what was checked — the receipt is the
answer, in exactly five lines.

## Honest limits

- This skill produces a receipt; it does not send anything, and it
  cannot stop a human from sending without reading it.
- It can only report checks the model actually performed and sources
  it actually opened. It cannot verify a fact that has no accessible
  source — it can only say "Evidence: none" and flag it.
- It depends on the model following instructions. The test cases in
  `tests/test_cases.md` show expected behaviour; they are not a
  guarantee for every model.
- Five lines force brevity. A long document with many claims gets a
  summary receipt, not a line-by-line audit; ask for a full audit
  separately when the stakes need one.
- The receipt judges evidence, not taste. Tone, politeness, and
  whether the message should be sent at all remain human calls —
  line 5 can name them, it cannot make them.

## License

MIT. Free and open source, like the rest of EveryMind.

---

# send-receipt — إيصال الإرسال

**خمسة أسطر قبل أن ترسل. اعرف ما هو مثبت وما ليس مثبتا.**

الذكاء الاصطناعي يكتب الرسالة أو المنشور أو عرض السعر، وأنت تضغط
زر الإرسال. بينهما فجوة: أي الحقائق فُحصت فعلا، وأيها كُتب من
الذاكرة، وما الذي ما زال يحتاج عينيك. هذه المهارة المجانية تسد
الفجوة بإيصال من خمسة أسطر، يُعرض قبل الإرسال، لا بعده أبدا:

من عائلة EveryMind لدى Dagdog Tools. الرفيقان المدفوعان: Skill Vault — https://dagdog2.gumroad.com/l/skill-vault · Trust Badge — https://dagdog2.gumroad.com/l/trust-badge (وعلى Payhip أيضًا: https://payhip.com/b/yqjQl · https://payhip.com/b/irj3l)

```text
1. القرار: إرسال رسالة عرض السعر إلى الزبون كما هي مكتوبة.
2. الدليل: السعر من ملف prices.md، قُرئ في هذه الجلسة.
3. ما فحصت: السعر مطابق للملف؛ اسم الزبون مطابق للمحادثة.
4. ما لم يُختبر: تاريخ التسليم غير مؤكد؛ المخزون لم يُفحص.
5. يحتاجك: وافق على هذا النص حرفيا؛ أكد تاريخ التسليم.
```

## الأسطر الخمسة

1. **القرار** — ما سيُرسل، ولمن.
2. **الدليل** — المصدر الحقيقي (ملف، خرج أمر، وثيقة)، أو الكلمة
   الصادقة «لا شيء».
3. **ما فحصت** — الفحوص التي حدثت فعلا فقط. لا ادعاء فحص لم يحدث.
4. **ما لم يُختبر** — إلزامي، حاضر دائما. «لا شيء غير مختبر معروف»
   فقط عندما فُحص كل ادعاء واقعي مقابل مصدر مذكور؛ وإلا قائمة ما لم
   يُختبر، بكلمات واضحة.
5. **يحتاجك** — فعل واحد ملموس من الإنسان: وافق على هذا النص حرفيا،
   أكد السعر، أكد التاريخ، أكد إملاء الاسم. لا «راجعه» غامضة أبدا.

## القواعد التي تقوم بالعمل

- لا أرقام ولا تواريخ ولا أسعار ولا أسماء ولا نتائج اختبار مخترعة.
  الرقم بلا مصدر يُعلَّم غير مختبر، لا يمر بصمت.
- السعر والتاريخ والاسم في النص الصادر محسوبون دائما: مفحوصون
  مقابل مصدر مذكور، أو معلَّمون للإنسان.
- «ابعث بلا إيصال» يأخذ الإيصال أولا مع تحذير. الإيصال هو خطوة
  الموافقة.
- المدخل العربي يأخذ إيصالا عربيا، والمدخل الإنجليزي إيصالا
  إنجليزيا. الأسطر الخمسة نفسها، بالترتيب نفسه.
- الادعاء غير المختبر في المسودة («مختبر كليا»، «موثق») يُرفض
  ويُعلَّم، لا يُلمَّع إلى صياغة ألطف.

انظر `examples/examples.md` لإيصالات جاهزة و`tests/test_cases.md`
لحالات السلوك.

## التثبيت

انسخ `SKILL.md` إلى مجلد مهارات وكيلك. هذا كل شيء.

- بلا مفتاح API.
- بلا خادم.
- بلا شبكة.
- قواعد نصية فقط؛ لا شيء يعمل، ولا شيء يُرفع.

## الاستعمال

اسأل قبل الإرسال: «إيصال الإرسال»، «قبل ما تبعث»، «واش تفحص»،
أو "send receipt"، "before sending". أو اكتب النص الصادر مع وكيلك
واسأله ما الذي فُحص — الإيصال هو الجواب، في خمسة أسطر بالضبط.

## حدود صادقة

- هذه المهارة تنتج إيصالا؛ لا ترسل شيئا، ولا تستطيع منع إنسان من
  الإرسال دون قراءته.
- لا تستطيع إلا الإبلاغ عن فحوص أجراها النموذج فعلا ومصادر فتحها
  فعلا. لا تستطيع التحقق من حقيقة لا مصدر متاحا لها — تستطيع فقط
  قول «الدليل: لا شيء» وتعليمها.
- تعتمد على اتباع النموذج للتعليمات. حالات الاختبار في
  `tests/test_cases.md` تبين السلوك المتوقع؛ ليست ضمانا لكل نموذج.
- خمسة أسطر تفرض الاختصار. الوثيقة الطويلة بادعاءات كثيرة تأخذ
  إيصالا ملخصا، لا تدقيقا سطرا بسطر؛ اطلب تدقيقا كاملا على حدة
  عندما تحتاجه المخاطر.
- الإيصال يحكم على الدليل، لا على الذوق. النبرة والأدب وقرار
  الإرسال أصلا أحكام بشرية — السطر الخامس يسميها، لا يصنعها.

## الرخصة

MIT. مجانية ومفتوحة المصدر، كبقية EveryMind.
