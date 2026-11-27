# الدرس 9 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 41 إلى 45 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 41 — Using Length With Array
**الدرس على الموقع:** https://elzero.org/javascript-2021-using-length-with-array/

### الكود الموجود في الدرس
```javascript
/*
  Array Methods
  - Length
*/

// Index Start From 0 [ 0, 1, 2, 3, 4 ]

let myFriends = ["Ahmed", "Mohamed", "Sayed", "Alaa"];

myFriends.length = 2;

console.log(myFriends);
```

### الشرح بالعربي
نشئ مصفوفة اسمها `myFriends` تحتوي على أربعة عناصر، وترقيم العناصر في المصفوفة يبدأ من الصفر. الخاصية `length` تعطي عدد عناصر المصفوفة، وهي ليست للقراءة فقط: يمكننا تعديلها لنتيجة مهمة. هنا نجعل `myFriends.length = 2` فتُقص المصفوفة لتصبح تحتوي على العنصرين الأولين فقط، ويُحذف كل ما بعدهما. النتيجة عند التشغيل في Console هي المصفوفة `["Ahmed", "Mohamed"]`، أي أن تغيير `length` إلى عدد أصغر يحذف العناصر الزائدة من النهاية بشكل دائم.

## الدرس 42 — Add And Remove From Array
**الدرس على الموقع:** https://elzero.org/javascript-2021-add-and-remove-from-array/

### الكود الموجود في الدرس
```javascript
/*
  Arrays Methods [Adding And Removing]
  - unshift("", "") Add Element To The First
  - push("", "") Add Element To The End
  - shift() Remove First Element From Array
  - pop() Remove Last Element From Array 
*/

let myFriends = ["Ahmed", "Mohamed", "Sayed", "Alaa"];

console.log(myFriends);

myFriends.unshift("Osama", "Nabil");

console.log(myFriends);

myFriends.push("Samah", "Eman");

console.log(myFriends);

let first = myFriends.shift();

console.log(myFriends);

console.log(`First Name Is ${first}`);

let last = myFriends.pop();

console.log(myFriends);

console.log(`Last Name Is ${last}`);
```

### الشرح بالعربي
نبدأ بمصفوفة من أربعة أسماء ونطبعها. ثم نستخدم `unshift` لإضافة عنصرين في **بداية** المصفوفة فتصبح البداية `["Osama", "Nabil", ...]`. بعد ذلك نستخدم `push` لإضافة عنصرين في **نهاية** المصفوفة. ثم نستدعي `shift()` الذي يحذف **أول** عنصر ويرجعه لنا، فنحفظه في المتغير `first` ونطبعه مع رسالة `First Name Is ...`. وبالمثل `pop()` يحذف **آخر** عنصر ويرجعه، فنحفظه في `last` ونطبعه. ملاحظة مهمة: `shift` و`pop` تُغيّر المصفوفة نفسها (تحذف منها)، بينما القيمة المُرجعة تُستخدم لمجرد معرفة ما الذي حُذف.

## الدرس 43 — Searching Array
**الدرس على الموقع:** https://elzero.org/javascript-2021-searching-array/

### الكود الموجود في الدرس
```javascript
/*
  Arrays Methods [Search]
  - indexOf(Search Element, From Index [Opt])
  - lastIndexOf(Search Element, From Index [Opt])
  - includes(valueToFind, fromIndex [Opt]) [ES7]
*/

let myFriends = ["Ahmed", "Mohamed", "Sayed", "Alaa", "Ahmed"];

console.log(myFriends);

console.log(myFriends.indexOf("Ahmed"));
console.log(myFriends.indexOf("Ahmed", 2));

console.log(myFriends.lastIndexOf("Ahmed"));
console.log(myFriends.lastIndexOf("Ahmed", -2));

console.log(myFriends.includes("Ahmed"));
console.log(myFriends.includes("Ahmed", 2));

if (myFriends.lastIndexOf("Osama") === -1) {
  console.log("Not Found");
}

console.log(myFriends.indexOf("Osama"));
console.log(myFriends.lastIndexOf("Osama"));
```

### الشرح بالعربي
نشئ مصفوفة فيها اسم "Ahmed" مكرر في أولها وآخرها. `indexOf("Ahmed")` يرجع رقم أول ظهور، وهو 0. أما `indexOf("Ahmed", 2)` فتبدأ البحث من رقم العنصر 2 فتجد النسخة الأخيرة فيرجع 4. و`lastIndexOf` تعكس ذلك: تبحث من النهاية للبداية، ورقم العنصر السالب يعني البدء من النهاية، فـ `lastIndexOf("Ahmed", -2)` ترجع 4. الدالة `includes` لا ترجع رقمًا بل ترجع `true` أو `false` حسب وجود القيمة. أما الاسم "Osama" غير موجود، فيرجع `-1` ولهذا نطبع "Not Found" داخل شرط `if`. أخيرًا نطبع `indexOf` و`lastIndexOf` الخاصين بـ "Osama" فتظهر `-1` في الحالتين لأن القيمة غير موجودة إطلاقًا.

## الدرس 44 — Sorting Array
**الدرس على الموقع:** https://elzero.org/javascript-2021-sorting-array/

### الكود الموجود في الدرس
```javascript
/*
  Arrays Methods [Sort]
  - sort(Function [Opt])
  - reverse
*/

let myFriends = [10, "Sayed", "Mohamed", "90", 9000, 100, 20, "10", -20, -10];

console.log(myFriends);
console.log(myFriends.sort().reverse());
```

### الشرح بالعربي
ننشئ مصفوفة مختلطة فيها أرقام ونصوص وبقيم سالبة، ونطبعها كما هي. ثم نستدعي `sort()` بدون دالة معاملة، وهذا يجعل الترتيب يتم **كنصوص** (أبجديًا/بشكل خلوي) وليس كأرقام، ثم نربط بها `reverse()` فتنعكس النتيجة. النتيجة المتوقعة: `["Sayed", "Mohamed", "هنا الترتيب النصي المعكوس"]` أي عناصر مثل `-20` و`-10` و`"10"` و`"90"` و`100` و`10` و`20` و`9000` تظهر كنصوص مرتبة معكوسًا، لأن الدمج بين نصوص وأرقام يعاملها كلها كنصوص. ملاحظة: النداء `sort()` يُغيّر المصفوفة الأصلية نفسها، ولهذا نطبعها بعد التعديل فنرى الترتيب الجديد.

## الدرس 45 — Slicing Array
**الدرس على الموقع:** https://elzero.org/javascript-2021-slicing-array/

### الكود الموجود في الدرس
```javascript
/*
  Arrays Methods [Slicing]
  - slice(Start [Opt], End [Opt] Not Including End)
  --- slice() => All Array
  --- If Start Is Undefined => 0
  --- Negative Count From End
  --- If End Is Undefined || > Indexes => Slice To The End Array.length
  --- Return New Array
  - splice(Start [Mand], DeleteCount [Opt] [0 No Remove], The Items To Add [Opt])
  --- If Negative => Start From The End
*/

let myFriends = ["Ahmed", "Sayed", "Ali", "Osama", "Gamal", "Ameer"];
console.log(myFriends);
console.log(myFriends.slice());
console.log(myFriends.slice(1));
console.log(myFriends.slice(1, 3));
console.log(myFriends.slice(-3));
console.log(myFriends.slice(1, -2));
console.log(myFriends.slice(-4, -2));
console.log(myFriends);

myFriends.splice(1, 2, "Sameer", "Samara");

console.log(myFriends);
```

### الشرح بالعربي
نشئ مصفوفة من 6 أسماء ونطبعها، ثم نستكشف `slice` التي تُرجع **مصفوفة جديدة** ولا تُمس الأصل. `slice()` بلا معاملات ترجع نسخة كاملة، و`slice(1)` تبدأ من الرقم 1 حتى النهاية، و`slice(1, 3)` تأخذ العنصرين في الموضعين 1 و2 فقط لأن النهاية لا تُحسب. القيم السالبة تُعدّ من آخر المصفوفة: `slice(-3)` تأخذ آخر 3 عناصر، و`slice(1, -2)` تأخذ من الرقم 1 حتى عنصرين قبل النهاية، و`slice(-4, -2)` تأخذ من 4 عناصر قبل النهاية حتى عنصر قبل الأخير. طباعة المصفوفة بعدها تثبت أنها لم تتغير إطلاقًا. أخيرًا `splice(1, 2, "Sameer", "Samara")` تبدأ من الرقم 1 وتحذف عنصرين وتضع عنصرين جديدين مكانهما، فتصبح النتيجة `["Ahmed", "Sameer", "Samara", "Osama", "Gamal", "Ameer"]` — وهنا بعكس `slice` فإن `splice` تعدّل المصفوفة الأصلية.
