# الدرس 4 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 16 إلى 20 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 16 — Template Literals (Template Strings)
**الدرس على الموقع:** https://elzero.org/javascript-2021-template-literals-template-strings/

### الكود الموجود في الدرس
```javascript
/*
  Template Literals (Template Strings)
*/

// First Example

let a = "We Love";
let b = "JavaScript";
let c = "And";
let d = "Programming";

console.log(a = " \"\" " + b + 
"\n" + c + " " + d);

console.log(`${a} "" '' \\ ${b}
${c} ${d}`);

// Second Example

let title = "Elzero";
let desc = "Elzero Web School";

let markup = `
  <div class="card">
    <div class="child">
      <h2>${title}</h2>
      <p>${desc}</p>
    </div>
  </div>
`;

document.write(markup);
```

### الشرح بالعربي
يشرح الدرس الطريقة الحديثة لكتابة النصوص المركبة باستخدام Template Literals (القوالب النصية) التي تُكتب بين علامتين مائلتين عكسيتين (`` ` ``) بدلًا من علامتي التنصيص العاديتين.
المتغيرات a و b و c و d تحتوي على كلمات نصية، والطريقة القديمة تجمع النصوص بعلامة + وتضع "\n" لعمل سطر جديد، وهي معقدة وبطيئة القراءة.
أما داخل القالب النصي فنكتب ${ المتغير } مباشرة، فيضع جافاسكربت قيمة المتغير مكانه، ويمكن كسر السطر داخل القالب نفسه دون أي رمز إضافي.
في المثال الأول يطبع السطران النتيجة نفسها تقريبًا، لكن القالب النصي أوضح وأسهل في التعديل.
في المثال الثاني يُبنى متغيّر markup يحتوي على كود HTML كامل (div و h2 و p) مع إدراج قيم title و desc داخله عبر ${}.
يمرر document.write(markup) الكود المُبنى إلى الصفحة، فتظهر بطاقة فيها عنوان Elzero ووصف Elzero Web School.
النتيجة المتوقعة: يُطبع النص المركب في الكونسول مرتين، ثم تظهر البطاقة المبنية داخل صفحة المتصفح.

## الدرس 17 — Variable And Concatenation Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-variable-and-concatenation-challenge/

### الكود الموجود في الدرس
```txt
===========================================
== Variables And Concatenation Challenge ==
===========================================

[1] Create 3 Variables [Title, Desctiption, Date]
-- All In One Statement
-- Variable Name Must Be Two Words
-- Title Content Is "Elzero"
-- Description Content Is "Elzero Web School"
-- Date Content Is "25/10"
[2] Create Variable Contains Div And This Div Contains
-- H3 For Title
-- P For Paragraph
-- Span For Time
[3] Add This Card To Page 4 Times
[4] Use Template Literals For Concatenate

Extra
- Use ES6 Repeat
```

### الشرح بالعربي
هذا الدرس عبارة عن تحدٍّ تطبيقي (Challenge)، والمحتوى أعلاه هو نص التحدي فقط بتنسيق language-txt وليس كودًا جاهزًا يُنفَّذ.
المطلوب أولًا: إنشاء ثلاث متغيرات (العنوان، الوصف، التاريخ) في جملة واحدة فقط، وأسماء المتغيرات تتكون من كلمتين، وقيمها "Elzero" و"Elzero Web School" و"25/10".
المطلوب ثانيًا: إنشاء متغيّر يحتوي على عنصر div يضم بداخله عنصر h3 للعنوان، وعنصر p للفقرة، وعنصر span للوقت.
المطلوب ثالثًا: إضافة هذه البطاقة إلى الصفحة أربع مرات.
المطلوب رابعًا: استخدام Template Literals بدلًا من طريقة الدمج القديمة بعلامة + لوضع القيم داخل HTML.
كخطوة إضافية (Extra): استخدام دالة repeat المتاحة منذ ES6 لتكرار البطاقة بدل تكرار الكود يدويًا.
النتيجة المتوقعة: أربع بطاقات متطابقة معروضة على الصفحة، كل بطاقة فيها العنوان والوصف والوقت.

## الدرس 18 — Arithmetic Operators
**الدرس على الموقع:** https://elzero.org/javascript-2021-arithmetic-operators/

### الكود الموجود في الدرس
```javascript
/*
  Arithmetic Operators
  + Addition
  - Subtraction
  * Multiplication
  / Division
  ** Exponentiation (ES7)
  % Modulus (Division Remainder)
  ++ Increment [ Post / Pre ]
  -- Decrement [ Post / Pre ]
*/

console.log(10 + 20);
console.log(10 + "Osama");

console.log(10 - 20);
console.log(10 - "Osama"); // NaN
console.log(typeof NaN);

console.log(10 * 20);
console.log(10 * -20);

console.log(20 / 5);
console.log(20 / 3);

console.log(2 ** 4);
console.log(2 * 2 * 2 * 2);

console.log(10 % 2);
console.log(11 % 2); // Remove 1
```

### الشرح بالعربي
يعرّف الدرس عوامل العملية الحسابية: + للجمع، - للطرح، * للضرب، / للقسمة، ** للأس (منذ ES7)، % باقي القسمة، و ++ و -- للزيادة والنقصان (قبل وبعد).
السطران الأولان يطبعان 30، ثم يظهر سطر 10 + "Osama" فتتحول النتيجة إلى "10Osama" لأن + مع نص تعني الدمج لا الجمع.
في الطرف 10 - "Osama" لا يمكن الدمج فيه، فيتحول النص إلى الرقم غير الصحيح NaN، و typeof NaN يطبع "number" رغم أن معناها "ليس رقمًا".
الضرب 10 * 20 يساوي 200، و 10 * -20 يساوي -200، ويقبل الضرب الأرقام السالبة.
القسمة 20 / 5 تعطي 4، بينما 20 / 3 تعطي 6.666... لأن القسمة قد تنتج كسرًا عشريًا.
الأس 2 ** 4 يساوي 16 وهو يعادل 2 * 2 * 2 * 2 تمامًا.
باقي القسمة % : 10 % 2 يساوي 0 لأن 10 يقبل القسمة على 2 تمامًا، و 11 % 2 يساوي 1 أي باقي القسمة (تُستخدم غالبًا للتحقق من الزوجية والفردية).
النتيجة المتوقعة: تطبع الكونسول نتائج كل العمليات المذكورة واحدة تحت الأخرى بالترتيب.

## الدرس 19 — Unary Plus And Negation Operators
**الدرس على الموقع:** https://elzero.org/javascript-2021-unary-plus-and-negation-operators/

### الكود الموجود في الدرس
```javascript
/*
  - + Unary Plus [Return Number If Its Not Number]
  - - Unary Negation [Return Number If Its Not Number + Negates It]
  Tests
  - Normal Number
  - String Number
  - String Negative Number
  - String Text
  - Float
  - Hexadecimal Numeral System => 0xFF
  - null
  - false
  - true
*/

console.log(+100);
console.log(+"100");
console.log(+"-100");
console.log(+"Osama");
console.log(+"15.5");
console.log(+0xff);
console.log(+null);
console.log(+false);
console.log(+true);

console.log(-100);
console.log(-"100");
console.log(-"-100");
console.log(-"Osama");
console.log(-"15.5");
console.log(-0xff);
console.log(-null);
console.log(-false);
console.log(-true);

console.log(Number("100"));
```

### الشرح بالعربي
يشرح الدرس عاملَي الوحدة (Unary Operators): علامة + التي تُرجع رقمًا إذا لم تكن القيمة رقمًا، وعلامة - التي تفعل الشيء نفسه لكنها تعكس الإشارة أيضًا.
+100 و +"100" و +"-100" و +"15.5" كلها تنتج أرقامًا (100 و 100 و -100 و 15.5) لأن + تُخرج الرقم من داخل النص.
+0xff يطبع 255 لأن النظام الست عشري يُحوَّل إلى النظام العشري.
+null و +false يساويان 0، و +true يساوي 1، لأن هذه القيم تملك مكافئًا رقميًا عند التحويل إلى رقم.
+ "Osama" ينتج NaN لأن النص لا يمثل رقمًا.
أما علامة - فالنتيجة نفسها مع عكس الإشارة: -"100" تساوي -100، و -"-100" تساوي 100، و -"Osama" تساوي NaN، و -0xff تعطي -255.
و -true تعطي -1، بينما -null و -false تعطيان صفرًا سالبًا (0-).
السطر الأخير يستخدم الدالة Number("100") التي تُنتج نفس نتيجة + وهي الطريقة الصريحة للتحويل إلى رقم.
النتيجة المتوقعة: سلسلة أرقام مطبوعة في الكونسول توضح تحويل كل أنواع القيم إلى نوع number.

## الدرس 20 — Type Coercion
**الدرس على الموقع:** https://elzero.org/javascript-2021-type-coercion/

### الكود الموجود في الدرس
```javascript
/*
  Type Coercion (Type Casting)
  - +
  - -
  - "" - 2
  - false - true
*/

let a = "100";
let b = 20;
let c = true;

console.log(+a + b + c);
```

### الشرح بالعربي
يشرح الدرس التحويل الضمني للأنواع (Type Coercion أو Type Casting): أن جافاسكربت تحوّل نوع القيمة تلقائيًا لتناسب العملية التي نُجريها.
في الكود: a نص "100"، و b رقم 20، و c منطقي true.
الكتابة +a تستخدم علامة + كعامل وحدة (Unary Plus) فتُحوّل النص "100" إلى الرقم 100.
عندها يصبح التعبير 100 + 20 + c، وبما أن c منطقي فتُحوَّل إلى رقم أثناء الجمع، و true تساوي 1.
النتيجة النهائية 121 وتُطبع في الكونسول.
خلاصة الدرس: عندما تختلط الأنواع في عملية حسابية تُحوَّل جافاسكربت القيم إلى رقم تلقائيًا ما أمكن، وتظهر أمثلة أخرى للتحويل مثل "" - 2 الناتج 0-، و false - true الناتج -1.
