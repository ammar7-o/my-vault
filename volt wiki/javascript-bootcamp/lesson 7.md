# الدرس 7 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 31 إلى 35 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 31 — Comparison Operators
**الدرس على الموقع:** https://elzero.org/javascript-2021-comparison-operators/

### الكود الموجود في الدرس
```javascript
/* 
  Comparison Operators
  - == Equal
  - != Not Equal

  - === Identical
  - !== Not Identical

  - > Larger Than
  - >= Larger Than Or Equal

  - < Smaller Than
  - <= Smaller Than Or Equal
*/

console.log(10 == "10"); // Compare Value Only
console.log(-100 == "-100"); // Compare Value Only
console.log(10 != "10"); // Compare Value Only

console.log(10 === "10"); // Compare Value + Type
console.log(10 !== "10"); // Compare Value + Type
console.log(10 !== 10); // Compare Value + Type

console.log(10 > 20);
console.log(10 > 10);
console.log(10 >= 10);

console.log(10 < 20);
console.log(10 < 10);
console.log(10 <= 10);

console.log(typeof "Osama" === typeof "Ahmed");
```

### الشرح بالعربي
يشرح هذا الدرس عمليات المقارنة (Comparison Operators) في جافاسكريبت، وهي التي تُرجع دائمًا true أو false.
المقارنات `==` و `!=` تقارن **القيمة فقط**، فلذلك `10 == "10"` تُرجع true لأن النص يُحوَّل إلى رقم قبل المقارنة، و `10 != "10"` تُرجع false للسبب نفسه.
أما `===` و `!==` فتقارن **القيمة والنوع معًا**، لذا `10 === "10"` تُرجع false (رقم مقابل نص) بينما `10 !== 10` تُرجع false لأن القيمة والنوع متطابقان فعلًا.
ثم علامات الأكبر والأصغر: `10 > 20` تُرجع false، و `10 > 10` تُرجع false، و `10 >= 10` تُرجع true لأنها تقبل التساوي.
بالمثل: `10 < 20` تُرجع true، و `10 < 10` تُرجع false، و `10 <= 10` تُرجع true.
وأخيرًا `typeof "Osama" === typeof "Ahmed"` تقارن نوع القيمتين، وكلاهما string فالنتيجة true.
النتيجة المتوقعة عند التشغيل في الكونسول: true, true, false, false, true, false, false, false, true, true, false, true, true.
ملاحظة مهمة: يُفضَّل استخدام `===` و `!==` دائمًا لتجنّب أخطاء التحويل التلقائي غير المتوقع.

## الدرس 32 — Logical Operators
**الدرس على الموقع:** https://elzero.org/javascript-2021-logical-operators/

### الكود الموجود في الدرس
```javascript
/* 
  Logical Operators
  - ! Not
  - && And
  - || Or
*/

console.log(true);
console.log(!true);

console.log(!(10 == "10"));

console.log(10 == "10" && 10 > 8 && 10 > 50);

console.log(10 == "10" || 10 > 80 || 10 > 50);
```

### الشرح بالعربي
يشرح هذا الدرس عوامل الترابط المنطقي الثلاثة: `!` (Not للنفي) و `&&` (And) و `||` (Or).
السطر `console.log(true)` يطبع true مباشرة، و `console.log(!true)` تنقلب الحالة فتطبع false.
أما `!(10 == "10")` فداخلها مقارنة `==` تُرجع true (لأنها تقارن القيمة فقط) ثم يقلبها النفي `!` فتصبح النتيجة false.
عامل `&&` (و) لا تُرجع true إلا إذا كانت **كل** العبارات صادقة؛ هنا `10 == "10"` صحيحة و `10 > 8` صحيحة لكن `10 > 50` خاطئة، فالنتيجة false.
عامل `||` (أو) تُرجع true إذا كانت **واحدة على الأقل** صادقة؛ هنا العبارة الأولى صحيحة، فالنتيجة true مهما كانت باقي العبارات خاطئة.
النتيجة المتوقعة في الكونسول بالترتيب: true, false, false, false, true.
القاعدة الحافظة: `&&` تحتاج كل الشروط لتنجح، و `||` تكفيها شرط واحد.

## الدرس 33 — If Conditions
**الدرس على الموقع:** https://elzero.org/javascript-2021-if-conditions/

### الكود الموجود في الدرس
```javascript
/* 
  Control Flow
  - if
  - else if 
  - else

  if (Condition) {
    // Block Of Code
  }

*/

let price = 100;
let discount = true;
let discountAmount = 30;
let country = "KSA";

if (discount === true) {
  price -= discountAmount; // price = price - discountAmount
} else if (country === "Egypt") {
  price -= 40;
} else if (country === "Syria") {
  price -= 50;
} else {
  price -= 10;
}

console.log(price);
```

### الشرح بالعربي
يشرح هذا الدرس تدفق التحكم (Control Flow) باستخدام `if` و `else if` و `else` لاتخاذ قرار حسب شرط معين.
نبدأ بتعريف المتغيرات: السعر price = 100، وحالة الخصم discount = true، ومقدار الخصم 30، والدولة "KSA".
يُفحص الشرط الأول `discount === true` وهو صحيح، فيُنفَّذ الكود داخله: `price -= discountAmount` أي `price = price - discountAmount` فيصبح السعر 70.
وبمجرد تحقق أي شرط، تتوقف باقي الشروط وتُتجاهل تمامًا، لذلك لن تُفحص عبارات `else if` ولا `else` هنا.
لو كان discount = false لاُنصرف التحكم إلى `else if (country === "Egypt")` ثم `else if (country === "Syria")` ثم `else` الذي يخصم 10 في نهاية المطاف.
النتيجة المتوقعة عند التشغيل: طباعة 70 في الكونسول.
القاعدة: يُشغَّل فرع واحد فقط من الفروع حتى لو تحقق أكثر من شرط، وهو دائمًا أول شرط يتحقق من الأعلى إلى الأسفل.

## الدرس 34 — Nested If Conditions
**الدرس على الموقع:** https://elzero.org/javascript-2021-nested-if-conditions/

### الكود الموجود في الدرس
```javascript
/* 
  Nested If
*/

let price = 100;
let discount = false;
let discountAmount = 30;
let country = "Egypt";
let student = true;

if (discount === true) {

  price -= discountAmount;

} else if (country === "Egypt") {

  if (student === true) {

    price -= discountAmount + 30;

  } else {

    price -= discountAmount + 10;

  }

} else {

  price -= 10;
  
}

console.log(price);
```

### الشرح بالعربي
يشرح هذا الدرس الشروط المتداخلة (Nested If)، أي وضع عبارة `if / else` كاملة **داخل** فرع آخر من شرط سابق.
القيم الابتدائية: السعر 100، والخصم discount = false، والدولة "Egypt"، والطالب student = true.
الشرط الأول `discount === true` غير متحقق (false)، فيُتجاهَل فرعه وننتقل إلى `else if (country === "Egypt")` وهو صحيح، فندخل إلى جسمه.
داخل هذا الفرع يوجد شرط ثانٍ `if (student === true)` وهو صحيح أيضًا، فيُنفَّذ `price -= discountAmount + 30` أي خصم 30 + 30 = 60، فيصبح السعر 40.
لو كان student = false لاُنفِّذ الفرع else داخل الشروط المتداخلة ويُخصم 40 فقط فيصبح السعر 60.
ولو لم تكن الدولة "Egypt" أصلًا لاُنصرف إلى آخر else ويُخصم 10 فقط فيصبح السعر 90.
النتيجة المتوقعة عند التشغيل: طباعة 40 في الكونسول.
تُستخدم الشروط المتداخلة عندما يحتاج القرار الواحد إلى أكثر من مستوى من الفحص.

## الدرس 35 — Conditional Ternary Operator
**الدرس على الموقع:** https://elzero.org/javascript-2021-conditional-ternary-operator/

### الكود الموجود في الدرس
```javascript
/* 
  Conditional (Ternary) Operator
*/

let theName = "Mona";
let theGender = "Female";
let theAge = 30;

if (theGender === "Male") {
  console.log("Mr");
} else {
  console.log("Mrs");
}

// Condition ? If True : If False

theGender === "Male" ? console.log("Mr") : console.log("Mrs");

let result = theGender === "Male" ? "Mr" : "Mrs";

document.write(result);

console.log(theGender === "Male" ? "Mr" : "Mrs");

console.log(`Hello ${theGender === "Male" ? "Mr" : "Mrs"} ${theName}`);

theAge < 20
  ? console.log(20)
  : theAge > 20 && theAge < 60
  ? console.log("20 To 60")
  : theAge > 60
  ? console.log("Larger Than 60")
  : console.log("Unknown");
```

### الشرح بالعربي
يشرح هذا الدرس العامل الثلاثي الشرطي (Conditional Ternary Operator) الذي يُعبِّر عن نفس منطق `if / else` في سطر واحد بالصيغة: `شرط ? إذا صحيح : إذا خاطئ`.
نُعلن أولًا: theName = "Mona"، و theGender = "Female"، و theAge = 30.
أول كتلة `if / else` الكلاسيكية تطبع "Mrs" لأن theGender ليست "Male".
ثم يأتي نفس المنطق عبر الثلاثي: `theGender === "Male" ? console.log("Mr") : console.log("Mrs")` وتطبع "Mrs" هي أيضًا.
يمكن تخزين ناتج الثلاثي في متغير: `let result = ... ? "Mr" : "Mrs"` فتصير قيمته "Mrs"، ثم عرضها بـ `document.write(result)` فيظهر "Mrs" في الصفحة.
ويمكن دمج الثلاثي داخل template literal لطباعة الجملة "Hello Mrs Mona" دفعة واحدة.
وأخيرًا سلسلة قيود ثلاثية متسلسلة لتصنيف العمر: أقل من 20 يطبع 20، وإلا إذا كان بين 20 و60 يطبع "20 To 60"، وإلا إذا كان أكبر من 60 يطبع "Larger Than 60"، وإلا يطبع "Unknown".
بما أن theAge = 30، فالنتيجة المتوقعة عند التشغيل: "Mrs" ثم "Mrs" ثم ظهور "Mrs" في الصفحة، ثم "Mrs"، ثم "Hello Mrs Mona"، وأخيرًا "20 To 60".
