# الدرس 29 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 141 إلى 145 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 141 — Regular Expression – Quantifiers Part 2
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-quantifiers-part-2/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression

  Quantifiers
  n{x}   => Number of 
  n{x,y} => Range
  n{x,}  => At Least x 
*/

let serials = "S100S S3000S S50000S S950000S";

console.log(serials.match(/s\d{3}s/ig)); // S[Three Number]S
console.log(serials.match(/s\d{4,5}s/ig)); // S[Four Or Five Number]S
console.log(serials.match(/s\d{4,}s/ig)); // S[At Least Four]S
```

### الشرح بالعربي
يكمّل هذا الدرس الكوانتيفيرات (Quantifiers) بصيغ تحديد عدد تكرار العنصر: `n{x}` تعني عددًا محددًا x مرة بالضبط، و`n{x,y}` تعني نطاقًا من x إلى y مرة، و`n{x,}` تعني x مرة على الأقل دون حدّ أعلى. النص `serials` يحوي أرقامًا تسلسلية محاطة من الجهتين بحرف S: `S100S S3000S S50000S S950000S`. أول نمط `/s\d{3}s/ig` يبحث عن حرف s يليه ثلاثة أرقام بالضبط ثم s، والعلامة `i` تجعل المطابقة غير حساسة لحالة الحرف و`g` تلتقط كل التطابقات، فتكون النتيجة `["S100S"]` لأنها الوحيدة ذات ثلاثة أرقام. ثم النمط `/s\d{4,5}s/ig` يلتقط ما يحوي من أربعة إلى خمسة أرقام فقط، فتكون النتيجة `["S3000S", "S50000S"]`. وأخيرًا `/s\d{4,}s/ig` يلتقط كل ما فيه أربعة أرقام فأكثر بلا حدّ أعلى، فتعطي `["S3000S", "S50000S", "S950000S"]`.

## الدرس 142 — Regular Expression – Quantifiers Part 3
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-quantifiers-part-3/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression

  Quantifiers
  $  => End With Something
  ^  => Start With Something
  ?= => Followed By Something
  ?! => Not Followed By Something
*/

let myString = "We Love Programming";
let names = "1OsamaZ 2AhmedZ 3Mohammed 4MoustafaZ 5GamalZ";

console.log(/ing$/ig.test(myString));
console.log(/^we/ig.test(myString));
console.log(/lz$/ig.test(names));
console.log(/^\d/ig.test(names));

console.log(names.match(/\d\w{5}(?=Z)/ig));
console.log(names.match(/\d\w{8}(?!Z)/ig));
```

### الشرح بالعربي
يعرّف الدرس أربع رموز مهمة: `$` تعني "ينتهي عند" (يتحقق من نهاية النص)، و`^` تعني "يبدأ بـ" (يتحقق من بدايته)، و`(?=...)` معنى "يجب أن يتبعها" (Lookahead موجب)، و`(?!...)` معنى "لا يجب أن يتبعها" (Lookahead سالب). السطر الأول `/ing$/ig.test(myString)` يسأل: هل النص "We Love Programming" ينتهي بـ ing؟ والنتيجة `true`. والثاني `/^we/ig.test(myString)` يسأل هل يبدأ بـ we مع مراعاة حالة الحرف بفضل `i` فتكون النتيجة `true` أيضًا. ثم `/lz$/ig.test(names)` يتحقق هل النص `names` ينتهي بـ lz، وبما أنه ينتهي بـ `GamalZ` فالنتيجة `false`. أما `/^\d/ig.test(names)` فيتحقق هل النص يبدأ برقم، ويبدأ بالرقم 1 فالنتيجة `true`. أما `match(/\d\w{5}(?=Z)/ig)` فيلتقط رقمًا يليه خمسة أحرف شرطًا أن تتوالى بحرف Z، فنحصل على `["1Osama", "2Ahmed", "5Gamal"]` لأن أسماء مثل 3Mohammed و4MoustafaZ لا يتوالى بعد خمسة أحرف منها Z مباشرة. وأخيرًا `match(/\d\w{8}(?!Z)/ig)` يلتقط رقمًا يليه ثمانية أحرف بشرط ألّا يكون الحرف التالي Z، فتكون النتيجة `["3Mohammed"]`.

## الدرس 143 — Regular Expression – Replace With Pattern
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-replace-with-pattern/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression

  - replace
  - replaceAll
*/

let txt = "We Love Programming And @ Because @ Is Amazing";
console.log(txt.replace("@", "JavaScript"));
console.log(txt.replaceAll("@", "JavaScript"));
let re = /@/ig;
console.log(txt.replaceAll(re, "JavaScript"));
console.log(txt.replaceAll(/@/ig, "JavaScript"));
```

### الشرح بالعربي
يتعلّم هنا طرق استبدال التواقيع داخل النص باستخدام النمط. النص `txt` يحوي رمزتَين @. أول سطر `txt.replace("@", "JavaScript")` يستبدل **أول تطابق فقط**، فتكون النتيجة `We Love Programming And JavaScript Because @ Is Amazing` (يبقى @ الثاني كما هو). ثم `txt.replaceAll("@", "JavaScript")` يستبدل **كل** التواقيع دفعة واحدة، فتتحول النتيجة إلى `We Love Programming And JavaScript Because JavaScript Is Amazing`. بعد ذلك يُعرَّف متغيّر `re` كتعبير نمطي `/@/ig` (العلامة `g` مسؤولة عن كل التطابقات)، وتُستخدم `replaceAll` معه فتعطي النتيجة نفسها، وأخيرًا يُمرَّر التعبير النمطي `//@/ig` مباشرة داخل `replaceAll` دون متغيّر وسيط وبنفس النتيجة. الخلاصة: `replace` العادية تكتفي بأول تطابق، أما `replaceAll` أو استخدام علامة `g` فيستبدلان كل التواقيع في النص.

## الدرس 144 — Regular Expression – Form Validation
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-form-validation/

### الكود الموجود في الدرس
```html
<form id="register" action="" method="get">
  <input type="text" id="phone" name="the-phone" maxlength="15" />
  <input type="submit" value="Register" />
</form>
```

```javascript
/*
  Regular Expression
  - Input Form Validation Practice
*/

document.getElementById("register").onsubmit = function () {
  let phoneInput = document.getElementById("phone").value;
  let phoneRe = /\(\d{4}\)\s\d{3}-\d{4}/; // (1234) 567-8910
  let validationResult = phoneRe.test(phoneInput);
  if (validationResult === false) {
    return false;
  }
  return true;
}
```

### الشرح بالعربي
تطبيق عملي على شكل نموذج (Form) للاتحقق من رقم الهاتف. أول كود HTML ينشئ نموذجًا فيه حقل نصّي للمعرف بـ `id="phone"` وحد أقصى 15 حرفًا، وزر إرسال بقيمة Register. أما كود JavaScript فيربط دالة بحدث `onsubmit` لنفس النموذج، أي تُنفَّذ عند الضغط على زر الإرسال: أولًا نأخذ قيمة الحقل عبر `document.getElementById("phone").value` ونخزّنها في `phoneInput`. ثم نعرّف التعبير النمطي `/\(\d{4}\)\s\d{3}-\d{4}/` الذي يطابق الصيغة `(1234) 567-8910`: القوس المفتوح `(` مُهرَّب بـ `\(`، ثم أربعة أرقام بالضبط `\d{4}`، ثم قوس مغلق `\)`, ثم مسافة واحدة `\s`، ثم ثلاثة أرقام `\d{3}`، ثم شرطة `-`، وأربعة أرقام أخيرة `\d{4}`. بعد ذلك نستدعي `phoneRe.test(phoneInput)` التي تُرجع `true` أو `false`. إذا كانت النتيجة `false` نُرجع `false` من الدالة فيمنع المتصفّح إرسال النموذج، وإذا كانت `true` نُرجع `true` فيُرسَل النموذج بشكل طبيعي — أي أن الإرسال لا يتم إلا إذا كان الرقم مكتوبًا بالصيغة الصحيحة تمامًا.

## الدرس 145 — Test Your Regular Expression And Discussions
**الدرس على الموقع:** https://elzero.org/javascript-2021-test-your-regular-expression-and-discussions/

### الكود الموجود في الدرس
هذا الدرس يحتوي على شرائح (Slides) فقط بدون كود

### الشرح بالعربي
هذا الدرس ختامي لوحدة التعبيرات النمطية ويعرض المواقع المجانية التي يمكنك اختبار تعابيرك النمطية عليها وتجربتها قبل استخدامها في مشروعك: موقع **Regexr** على الرابط regexr.com، وموقع **RegExTester** على regextester.com، وموقع **RegEx101** على regex101.com. كل ما عليك فعله أن تكتب النص (String) الذي تريد البحث فيه، ثم تكتب النمط (Pattern) ليعرض لك التطابقات وشرحًا مفصّلًا لكل جزء من النمط، مع أمثلة وتمارين للتدريب. يُنصح باستخدام أحدها أثناء حلّ التمارين لرؤية سلوك النمط لحظة بلحظة بدل الاعتماد على الـ Console فقط.
