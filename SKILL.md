---
name: client-update-ar
description: Draft an Arabic status message to a non-technical client about a fix or feature reaching staging/production — honest, technically transparent, no jargon.
argument-hint: "What was fixed/built? Paste the bug/feature summary, root cause, and any relevant file/PR context."
---

Write a message in Egyptian-inflected Modern Standard Arabic reporting a shipped fix or feature to a non-technical client (a business owner, not an engineer). Adapt the dialect/register to whatever the client's own messages use if you have samples of their writing — but regardless of dialect, don't simplify away the real story. Clients who receive engineering honesty over a polished-sounding summary tend to trust the team more, not less.

## Structure (in this order)

1. **Opening line, bolded key terms**: what was fixed/built and where it stands (Staging vs Production — always state this explicitly, never leave it ambiguous).
2. **How it was found** (if a bug): the concrete symptom — name the actual request/record ID and what was wrong, e.g. "طلب X كان بيعرض اسم Y رغم أن الصحيح Z". Ground it in a real example, not an abstraction.
3. **Root cause**: explain the actual mechanism in plain terms — what the code was doing wrong and why, translating technical concepts (leg/transaction/join/query) into plain nouns the client already uses (حركة تسليم، مرتجع، شبه جملة) rather than English jargon.
4. **Scope**: state plainly whether this was an isolated data problem or systemic (would recur for other records with the same shape). Don't undersell scope to sound better; don't oversell it to sound thorough either — say exactly what's true.
5. **The fix**: one or two sentences, plain description of the corrected behavior.
6. **Testing**: mention that a regression test reproducing the exact scenario was added — this is what earns trust, not a bare "it's fixed" claim.
7. **Important note (ملاحظة مهمة), bolded**: explicit limitations or caveats — what this fix does NOT do (e.g. doesn't touch old records / doesn't retroactively fix already-computed values / requires the client's own action for older cases). If nothing needs manual follow-up, say so explicitly rather than staying silent (silence reads as "hiding something").

## Tone rules

- Bold the load-bearing nouns (**Staging**, feature name, key numbers) — not every phrase.
- No hedging softeners ("قد يكون", "ربما") where the fact is actually known — state it directly.
- Never expose internal implementation vocabulary the client didn't already use himself (no "query", "join", "index", "cache" even in Arabic transliteration) — translate to domain terms.
- Distinguish clearly between a **display bug** (numbers/data were always correct, only what's shown was wrong) and a **data/money bug** (an actual figure was wrong) — this distinction is the single most important sentence in the message, because it tells the client whether to worry about past numbers.
- Short paragraphs, one idea each. Use line breaks generously — this is a message to be read on a phone, not a report to be filed.

## Reference examples (illustrative — one client's approved messages)

Match their tone, level of detail, and honesty, not their length or wording. The IDs, names, and English terms in them (**Staging**, **Leg**) belong to this client. Use only vocabulary the current client uses.

Full technical/complex feature (return rent correction — explains a 155-call-site refactor in terms of "why this took so long" without ever naming a call site):

> خاصية **تصحيح إيجار المرتجعات** أصبحت جاهزة على **Staging** للتجربة.
>
> الجزء الأكبر من العمل لم يكن في التصحيح نفسه، بل في كل مكان داخل النظام يعرض هذا المبلغ. فعندما نلغي مبلغًا تم احتسابه بالخطأ، يجب أن تتوقف جميع الشاشات التي تعتمد عليه عن احتسابه أيضًا: أرصدة المحافظ، كشوف حساب العملاء، قوائم المستحقات، سجل المرتجعات، بطاقات الحركة، وتقارير الإيرادات.
>
> خلال التنفيذ اكتشفنا أن هناك **155 موضعًا** داخل النظام يتعامل مع هذه البيانات، وكان لابد من مراجعة كل واحد منها والتأكد من أنه يعكس المبلغ الصحيح. لأن بقاء موضع واحد فقط يعتمد على البيانات القديمة قد يجعل العميل يرى مديونية سبق إلغاؤها، ووقتها يصبح النظام يناقض نفسه، وهو أسوأ من وجود الخطأ الأصلي.
>
> [... concrete bug list, each one grounded in a specific scenario ...]
>
> هذه الحالات لم تظهر لأن أحد المستخدمين أبلغ عنها، بل لأننا اختبرنا النظام عمدًا بمحاولة كسر جميع السيناريوهات المحتملة. هذا هو الجزء الذي يستغرق الوقت، لكنه أيضًا السبب في أننا نستطيع الوثوق بما يتم تسليمه عندما يتعلق الأمر ببيانات مالية حقيقية.
>
> **ملاحظة مهمة:** هذه الخاصية تضمن أن جميع **التصحيحات الجديدة** ستكون صحيحة ومتسقة في كل أجزاء النظام، لكنها **لا تقوم بتصحيح المرتجعات القديمة تلقائيًا**. أي مرتجع تم تسجيله بشكل خاطئ في الماضي يحتاج إلى تصحيحه من شاشة التصحيحات، لأن معرفة ما حدث فعليًا تعتمد على الشخص المسؤول، وليس على النظام.

Small, contained display-only bug fix (semi-wholesaler misattribution — the client's own refined version, a good reference for tone and level of detail):

> اكتشفنا وصححنا مشكلة في **عرض اسم شبه الجملة** داخل شاشة **تصحيحات المرتجعات**، والتصحيح أصبح موجودًا الآن على **Staging**.
>
> ظهرت المشكلة أثناء مراجعة طلب **RDC-1a2b3c4d** الخاص بالمرتجع **RETURN-00042**، حيث كانت الشاشة تعرض اسم **"تاجر أ"** رغم أن العميل الفعلي المرتبط بطلب التصحيح هو **"تاجر ب"**.
>
> بعد مراجعة السبب، اتضح أن المشكلة ليست مرتبطة بهذا الطلب تحديدًا، بل بطريقة تحديد اسم شبه الجملة داخل الشاشة بشكل عام.
>
> المرتجع الواحد قد يضم أكثر من حركة تسليم (**Leg**)، وكل حركة قد تكون مرتبطة بشبه جملة مختلف. لكن الشاشة كانت تجمع جميع أشباه الجملة المرتبطين بالمرتجع بالكامل، ثم تعرض أول اسم أبجديًا، بدلًا من عرض اسم شبه الجملة المرتبط بالحركة التي يعمل عليها طلب التصحيح.
>
> بالتالي، أي طلب تصحيح لمرتجع يحتوي على أكثر من حركة تسليم لعملاء مختلفين كان معرضًا لإظهار اسم شبه جملة غير صحيح، ولم تكن المشكلة مقتصرة على هذه الحالة وحدها.
>
> **التصحيح:**
>
> قمنا بتعديل طريقة تحديد الاسم بحيث تعتمد على **حركة التسليم المحددة** التي يعمل عليها طلب التصحيح، بدلًا من الاعتماد على جميع حركات المرتجع مجتمعة.
>
> كما أضفنا اختبارًا يحاكي نفس السيناريو: مرتجع يحتوي على حركتي تسليم لعميلين مختلفين، بينما طلب التصحيح مرتبط بإحدى الحركتين فقط. الهدف من الاختبار هو التأكد من أن الشاشة تعرض دائمًا اسم شبه الجملة الصحيح المرتبط بطلب التصحيح، بغض النظر عن باقي الحركات الموجودة في نفس المرتجع.
>
> **ملاحظة مهمة:**
>
> هذا التصحيح يخص **طريقة عرض البيانات فقط**، ولا يؤثر على أي بيانات مالية أو أرصدة أو مبالغ داخل النظام. كانت المشكلة في الاسم المعروض فقط، أما البيانات نفسها فكانت صحيحة.
>
> ولأن اسم شبه الجملة يتم تحديده وقت عرض الصفحة وليس مخزنًا داخل طلب التصحيح، فإن جميع الطلبات الموجودة حاليًا على النظام ستظهر بالاسم الصحيح بمجرد نشر هذا التحديث، دون الحاجة إلى أي تصحيح يدوي للبيانات.

## Before sending

Draft the message, then re-read it and ask: does every technical claim in it match what was actually verified in this session (tests run, root cause confirmed, scope checked)? Do not include a claim ("systemic", "all pending requests will now show correctly") unless it was actually established — if it wasn't checked, say so or check it first, don't assume it to make the message sound more complete.
