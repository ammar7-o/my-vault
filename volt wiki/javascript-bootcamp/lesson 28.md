# الدرس 28 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 136 إلى 140 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 136 — Regular Expression – Ranges Part 1
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-ranges-part-1/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression

  Ranges

  - Part 1
  (X|Y) => X Or Y
  [0-9] => 0 To 9
  [^0-9] => Any Character Not 0 To 9
  Practice 

  - Part 2
  [a-z]
  [^a-z]
  [A-Z]
  [^A-Z]
  [abc]
  [^abc]
  
*/

let tld = "Com Net Org Info Code Io";
let tldRe = /(info|org|io)/ig;
console.log(tld.match(tldRe));

let nums = "12345678910";
let numsRe = /[0-2]/g;
console.log(nums.match(numsRe));

let notNums = "12345678910";
let notNsRe = /[^0-2]/g;
console.log(notNums.match(notNsRe));

let specialNums = "1!2@3#4$5%678910";
let specialNumsRe = /[^0-9]/g;
console.log(specialNums.match(specialNumsRe));

let practice = "Os1 Os1Os Os2 Os8 Os8Os";
let practiceRe = /Os[5-9]Os/g;
console.log(practice.match(practiceRe));
```

### الشرح بالعربي
بدأ الدرس بشرح النطاقات (Ranges) داخل التعبيرات النمطية: الصيغة `(X|Y)` تعني "X أو Y"، و`[0-9]` تعني أي رقم من 0 إلى 9، و`[^0-2]` تعني أي حرف ليس ضمن المجال 0 إلى 2. النتيجة الأولى من `tld.match(tldRe)` هي `["Info", "Org", "Io"]` لأن النمط يطابق الكلمات info و org و io داخل النص بشرط عدم التمييز بين الأحرف الكبيرة والصغيرة. ثم `numsRe = /[0-2]/g` يُرجع كل الأرقام من 0 إلى 2 في `nums` وهي `["1","2","1","0"]` بالترتيب. أما `notNsRe = /[^0-2]/g` فيعطي العكس: كل الأرقام خارج المجال من 0 إلى 2 فنحصل على `["3","4","5","6","7","8","9"]`. ومع `specialNumsRe = /[^0-9]/g` نلتقط الرموز الخاصة فقط من النص مثل `! @ # $ %`. وأخيرًا تطبيق عملي: `Os[5-9]Os` يطابق فقط "Os" يتبعها رقم من 5 إلى 9 ثم "Os"، فتكون النتيجة `["Os8Os"]`.

## الدرس 137 — Regular Expression – Ranges Part 2
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-ranges-part-2/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression

  Ranges

  - Part 1
  (X|Y) => X Or Y
  [0-9] => 0 To 9
  [^0-9] => Any Character Not 0 To 9
  Practice 

  - Part 2
  [a-z]
  [^a-z]
  [A-Z]
  [^A-Z]
  [abc]
  [^abc]
  
*/

let myString = "AaBbcdefG123!234%^&*";
let atozSmall = /[a-z]/g;
let NotAtozSmall = /[^a-z]/g;
let atozCapital = /[A-Z]/g;
let NotAtozCapital = /[^A-Z]/g;
let aAndcAnde = /[ace]/g;
let NotaAndcAnde = /[^ace]/g;
let lettersCapsAndSmall = /[a-zA-Z]/g;
let numsAndSpecials = /[^a-zA-Z]/g;
let specials = /[^a-zA-Z0-9]/g;
console.log(myString.match(atozSmall));
console.log(myString.match(NotAtozSmall));
console.log(myString.match(atozCapital));
console.log(myString.match(NotAtozCapital));
console.log(myString.match(aAndcAnde));
console.log(myString.match(NotaAndcAnde));
console.log(myString.match(lettersCapsAndSmall));
console.log(myString.match(numsAndSpecials));
console.log(myString.match(specials));
```

### الشرح بالعربي
يتوسع هذا الدرس في النطاقات لتشمل الأحرف: `[a-z]` تعني أي حرف صغير من a إلى z، و`[^a-z]` تعني أي حرف ليس حرفًا صغيرًا، وهكذا مع `[A-Z]` و`[^A-Z]`، و`[ace]` تعني أحد الأحرف a أو c أو e فقط و`[^ace]` تعني ما عداها. النص المستخدَم هو `"AaBbcdefG123!234%^&*"`. أول `match` يُرجع كل الأحرف الصغيرة في النص، والثاني يُرجع ما ليس حرفًا صغيرًا (الأرقام والرموز والأحرف الكبيرة). ثم `[A-Z]` يلتقط الحروف الكبيرة فقط مثل `A, B, G`، وعكسها يلتقط الباقي. `[ace]` يُرجع `["a","c","e"]` و`[^ace]` يُرجع كل ما عداها. النمط `[a-zA-Z]` يجمع الحروف الكبيرة والصغيرة معًا، و`[^a-zA-Z]` يلتقط الأرقام والرموز، وأخيرًا `[^a-zA-Z0-9]` يفصل الرموز الخاصة وحدها مثل `! % ^ & *`. ملاحظة مهمة: علامة `^` داخل أقواس المجموعة `[...]` تعني النفي (ليس) وليس بداية النص.

## الدرس 138 — Regular Expression – Character Classes Part 1
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-character-classes-part-1/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression
  Character Classes
  . => matches any character, except newline or other line terminators.
  \w => matches word characters. [a-z, A-Z, 0-9 And Underscore]
  \W => matches Non word characters
  \d => matches digits from 0 to 9.
  \D => matches non-digit characters.
  \s => matches whitespace character.
  \S => matches non whitespace character.
*/

let email = 'O@@@g...com O@g.com O@g.net A@Y.com O-g.com o@s.org 1@1.com';
let dot = /./g;
let word = /\w/g;
let valid = /\w@\w.(com|net)/g;
console.log(email.match(dot));
console.log(email.match(word));
console.log(email.match(valid));
```

### الشرح بالعربي
يقدّم الدرس فئات الأحرف (Character Classes) الاختصارية: النقطة `.` تطابق أي حرف (عدا نهاية السطر)، و`\w` تعني حرف كلمة من a-z أو A-Z أو 0-9 أو الشرطة السفلية، و`\W` عكسها، و`\d` أي رقم و`\D` أي ليس رقمًا، و`\s` مسافة و`\S` ليس مسافة. النمط `dot = /./g` يطابق كل حرف في نص البريد فتظهر النتيجة كمصفوفة بكل الأحرف بترتيبها. أما `word = /\w/g` فيلتقط كل الأحرف الرقمية والأبجدية ويتجاهل الرموز مثل `@` والنقطات والفواصل. وأخيرًا `valid = /\w@\w.(com|net)/g` يحاول التقاط صيغ مشابهة للبريد: حرف كلمة ثم `@` ثم حرف كلمة ثم أي حرف ثم إحدى القيم `com` أو `net`، فنحصل على `["O@g.com", "O@g.net", "A@Y.com", "1@1.com"]`.

## الدرس 139 — Regular Expression – Character Classes Part 2
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-character-classes-part-2/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression
  Character Classes
  \b => matches at the beginning or end of a word.
  \B => matches NOT at the beginning/end of a word.

  Test Method
  pattern.test(input)
*/

let names = "Sayed 1Spam 2Spam 3Spam Spam4 Spam5 Osama Ahmed Aspamo";
let re = /(\bspam|spam\b)/ig;
console.log(names.match(re));

console.log(re.test(names));
console.log(/(\bspam|spam\b)/ig.test("Osama"));
console.log(/(\bspam|spam\b)/ig.test("1Spam"));
console.log(/(\bspam|spam\b)/ig.test("Spam1"));
```

### الشرح بالعربي
يشرح الدرس حدود الكلمة: `\b` تطابق عندما نكون عند بداية الكلمة أو نهايتها، و`\B` تطابق عندما لا نكون عند حدود الكلمة، ثم يعرض دالة `test()` التي تُرجع `true` أو `false` بدل إرجاع المطابقات. النمط `(\bspam|spam\b)` بحالة غير حساسة للأحرف يبحث عن كلمة "spam" بحدّها الأيسر أو الأيمن: `\bspam` تلتقط "Spam" إذا كانت في بداية كلمة (مثل `Spam4`)، و`spam\b` تلتقطها إذا كانت في نهاية كلمة (مثل `1Spam`). أول `match` يُرجع `["Spam", "Spam", "Spam", "Spam", "Spam"]` لأنها توجد خمس مرات: في `1Spam` و`2Spam` و`3Spam` عن طريق `spam\b`، وفي `Spam4` و`Spam5` عن طريق `\bspam`، بينما لا تُطابق `Osama` و`Ahmed` و`Aspamo`. ثم `re.test(names)` تُرجع `true` لوجود تطابق واحد على الأقل. الاختبارات اللاحقة: `test("Osama")` تُرجع `false` لعدم وجود الكلمة، و`test("1Spam")` تُرجع `true` لأن الكلمة تنتهي عند نهاية النص (حد كلمة)، و`test("Spam1")` تُرجع `true` لأن الكلمة تبدأ من بداية النص.

## الدرس 140 — Regular Expression – Quantifiers Part 1
**الدرس على الموقع:** https://elzero.org/javascript-2021-regular-expression-quantifiers-part-1/

### الكود الموجود في الدرس
```javascript
/*
  Regular Expression

  Quantifiers
  n+    => One Or More
  n*    => zero or more
  n?    => zero or one
*/

let mails = "o@nn.sa osama@gmail.com elzero@gmail.net osama@mail.ru"; // All Emails
// let mailsRe = /\w+@\w+.(com|net)/ig;
let mailsRe = /\w+@\w+.\w+/ig;
console.log(mails.match(mailsRe));

let nums = "0110 10 150 05120 0560 350 00"; // 0 Numbers Or No 0
let numsRe = /0\d*0/ig;
console.log(nums.match(numsRe));

let urls = "https://google.com http://www.website.net web.com"; // http + https
let urlsRe = /(https?:\/\/)?(www.)?\w+.\w+/ig;
console.log(urls.match(urlsRe));
```

### الشرح بالعربي
يقدم الدرس الكوانتيفيرات (Quantifiers) أي كميات التكرار: `n+` تعني حرفًا واحدًا أو أكثر، و`n*` تعني صفرًا أو أكثر، و`n?` تعني صفرًا أو واحدًا. في المثال الأول `\w+@\w+.\w+` يطابق عناوين البريد: `\w+` تأخذ حروفًا قبل `@` وبعدها، ثم النقطة أي حرف، ثم الامتداد، فتظهر كل العناوين مثل `["o@nn.sa", "osama@gmail.com", ...]`. المثال الثاني `0\d*0` يبحث عن نص يبدأ بـ0 ثم أي عدد من الأرقام (قد يكون صفرًا) ثم 0، فتلتقط مثل `["0110", "05120", "0560", "00"]`. المثال الثالث للروابط: `https?` تسمح بوجود `s` اختيارية فيصبح `http` أو `https`، والجزئان `(https?:\/\/)?` و`(www.)?` كلاهما اختياري بفضل `?`، فتُطابق الروابط الثلاثة كاملة: `https://google.com` و`http://www.website.net` و`web.com`.
