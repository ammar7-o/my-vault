# الدرس 26 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 126 إلى 130 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 126 — Map Methods
**الدرس على الموقع:** https://elzero.org/javascript-2021-map-methods/

### الكود الموجود في الدرس
```javascript
/*
  - Map Data Type
  Methods
  --- set
  --- get
  --- delete
  --- clear
  --- has

  Properties
  --- size
*/

let myMap = new Map([
  [10, "Number"],
  ["Name", "String"],
  [false, "Boolean"],
]);

// myMap.set(10, "Number");
// myMap.set("Name", "String");

console.log(myMap);

console.log(myMap.get(10));
console.log(myMap.get("Name"));
console.log(myMap.get(false));

console.log("####");

console.log(myMap.has("Name"));

console.log("####");

console.log(myMap.size);

console.log(myMap.delete("Name"));

console.log(myMap.size);

myMap.clear();

console.log(myMap.size);
```

### الشرح بالعربي
يقدّم هذا الدرس نوع البيانات `Map`، وهو يشبه الكائن العادي لكنه يحفظ أزواجًا من مفتاح وقيمة مع ميزات إضافية. ننشئ الخريطة عبر `new Map()` ونمرّر لها مصفوفة من المصفوفات، كل مصفوفة داخلية تحتوي على عنصرين: المفتاح أولًا ثم القيمة، فتكون لدينا المفاتيح `10` و`"Name"` و`false`. الطباعة الأولى تُظهر محتوى الخريطة كاملًا بترتيب الإضافة.

الدالة `get` تجلب القيمة المرتبطة بمفتاح معيّن، مثل `myMap.get(10)` التي تُرجع النص `"Number"`. لاحظ أن المقارنة بين المفاتيح تعتمد على النوع، لذلك المفتاح الرقمي `10` يختلف عن النص `"10"`. الدالة `has` تتحقق من وجود مفتاح وتُعيد `true` أو `false`، وهنا تُعيد `true` لأن `"Name"` موجود.

الخاصية `size` تُعطي عدد العناصر الحالية داخل الخريطة. أما `delete` فتحذف عنصرًا بمفتاحه وتُعيد `true` عند نجاح الحذف، وبعدها يقلّ حجم الخريطة بواحد. وأخيرًا `clear` تمسح كل العناصر دفعة واحدة، فتصبح `size` مساوية للصفر. النتيجة المتوقعة عند التشغيل هي رؤية محتوى الخريطة ثم القيم المطلوبة ثم عمليات التحقق والحذف تنتهي بالحجم صفر.

## الدرس 127 — Map vs WeakMap
**الدرس على الموقع:** https://elzero.org/javascript-2021-map-vs-weakmap/

### الكود الموجود في الدرس
```javascript
/*
  - Map vs WeakMap
  "
    WeakMap Allows Garbage Collector To Do Its Task But Not Map.
  "
  --
  Map     => Key Can Be Anything
  WeakMap => Key Can Be Object Only
  --
*/

let mapUser = { theName: "Elzero" };

let myMap = new Map();

myMap.set(mapUser, "Object Value");

mapUser = null; // Override The Reference

console.log(myMap);

console.log("#".repeat(20));

let wMapUser = { theName: "Elzero" };

let myWeakMap = new WeakMap();

myWeakMap.set(wMapUser, "Object Value");

wMapUser = null; // Override The Reference

console.log(myWeakMap);
```

### الشرح بالعربي
يعقد هذا الدرس مقارنة بين `Map` و`WeakMap`. الفرق الجوهري أن `Map` يسمح بأن يكون المفتاح أي نوع من البيانات (رقم أو نص أو كائن)، بينما `WeakMap` يشترط أن يكون المفتاح كائنًا فقط، ومحاولة استخدام مفتاح غير كائن تُسبّب خطأً.

الفرق الأهم متعلق بإدارة الذاكرة. في المثال ننشئ كائنًا `mapUser` ونستخدمه مفتاحًا في `myMap` عبر `set`، ثم نجعل المتغيّر `mapUser` يساوي `null` لفصل المرجع عنه. ومع ذلك يبقى الكائن حيًّا داخل الخريطة لأن `Map` تحتفظ بمرجع قوي إليه، فيمنع جامع النفايات من حذفه، ويظهر العنصر في الطباعة.

في الجزء الثاني نفعل الشيء نفسه مع `WeakMap`، وبعد جعل `wMapUser` يساوي `null` يصبح الكائن بلا مراجع قوية، فيسمح `WeakMap` لجامع النفايات (Garbage Collector) بإزالة الكائن. النتيجة المتوقعة أن يبدو `myWeakMap` فارغًا أو يُطبع بطريقة لا تُظهر محتواه، لأن العنصر قابض للحذف ولا يمكن حصره.

## الدرس 128 — Array.from Method
**الدرس على الموقع:** https://elzero.org/javascript-2021-array-from-method/

### الكود الموجود في الدرس
```javascript
/*
  Array Methods
  - Array.from(Iterable, MapFunc, This)
  --- Variable
  --- String Numbers
  --- Set
  --- Using The Map Function
  --- Arrow Function
  --- Shorten The Method + Use arguments
*/

console.log(Array.from("Osama"));
console.log(
  Array.from("12345", function (n) {
    return +n + +n;
  })
);
console.log(Array.from("12345", (n) => +n + +n));

let myArray = [1, 1, 1, 2, 3, 4];

let mySet = new Set(myArray);

console.log(Array.from(mySet));

// console.log([...new Set(myArray)]); // Future

function af() {
  return Array.from(arguments);
}

console.log(af("Osama", "Ahmed", "sayed", 1, 2, 3));
```

### الشرح بالعربي
الدالة `Array.from` تحوّل أي شيء قابل للتكرار (Iterable) إلى مصفوفة حقيقية. في أول سطر نحوّل النص `"Osama"` إلى مصفوفة حروف، فتصبح النتيجة `["O", "s", "a", "m", "a"]` لأن النصوص تُكرَّر حرفًا حرفًا.

الوسيط الثاني اختياري وهو دالة تُطبَّق على كل عنصر أثناء التحويل، تمامًا مثل `map`. عند تمرير النص `"12345"` مع دالة تجمع كل رقم مع نفسه باستخدام المعامل `+n` لتحويله إلى رقم، نحصل على `[2, 4, 6, 8, 10]`. ثم نكتب الدالة نفسها بصيغة السهم المختصرة `(n) => +n + +n` فنحصل على النتيجة ذاتها، وهذا يوضّح الفرق بين الكتابة التقليدية والقصيرة.

بعد ذلك ننشئ مجموعة `Set` من مصفوفة فيها قيم مكرّرة `[1, 1, 1, 2, 3, 4]`، والمجموعة تتخلّص من التكرار تلقائيًا، ثم `Array.from(mySet)` ترجّعها مصفوفة نظيفة `[1, 2, 3, 4]`. أخيرًا نستخدم `Array.from(arguments)` داخل دالة عادية لتحويل كائن الوسائط `arguments` إلى مصفوفة حقيقية يمكن التعامل معها بطرق المصفوفات، فتطبع كل القيم الممرّرة.

## الدرس 129 — Array.copyWithin Method
**الدرس على الموقع:** https://elzero.org/javascript-2021-array-copywithin-method/

### الكود الموجود في الدرس
```javascript
/*
  Array Methods
  - Array.copyWithin(Target, Start => Optional, End => Optional)
  "Copy Part Of An Array To Another Location in The Same Array"
  -- Any Negative Value Will Count From The End
  -- Target
  ---- Index To Copy Part To
  ---- If At Or Greater Than Array Length Nothing Will Be Copied
  -- Start
  ---- Index To Start Copying From
  ---- If Ommited = Start From Index 0
  -- End
  ---- Index To End Copying From
  ---- Not Including End
  ---- If Ommited = Reach The End
*/

let myArray = [10, 20, 30, 40, 50, "A", "B"];

// myArray.copyWithin(3); // [10, 20, 30, 10, 20, 30, 40]

// myArray.copyWithin(4, 6); // [10, 20, 30, 40, "B", "A", "B"]

// myArray.copyWithin(4, -1); // [10, 20, 30, 40, "B", "A", "B"]

// myArray.copyWithin(1, -2); // [10, "A", "B", 40, 50, "A", "B"]

myArray.copyWithin(1, -2, -1); // [10, "A", 30, 40, 50, "A", "B"]

console.log(myArray);
```

### الشرح بالعربي
الدالة `copyWithin` تنسخ جزءًا من المصفوفة إلى موقع آخر داخلها، دون أن تغيّر طول المصفوفة، بل تستبدل القيم الموجودة. تأخذ ثلاث وسائط: `Target` وهو الفهرس الذي سننسخ إليه، و`Start` وهو فهرس بداية الجزء المنسوخ، و`End` وهو فهرس نهاية جزء النسخ على أن لا تُحتسب قيمة هذا الفهرس.

القيم السالبة تُحسب من نهاية المصفوفة، فمثلًا `-1` تعني العنصر الأخير و`-2` تعني ما قبل الأخير. إذا حُذف `Start` يبدأ النسخ من الفهرس صفر، وإذا حُذف `End` يستمر حتى نهاية المصفوفة. وإذا كان `Target` مساويًا لطول المصفوفة أو أكبر منه فلا يُنسخ شيء.

في المثال السطر الفعّال هو `myArray.copyWithin(1, -2, -1)`. البداية هي `-2` أي الفهرس `5` الذي يحتوي القيمة `"A"`، والنهاية `-1` أي الفهرس `6` وهو غير محتسب، فيكون الجزء المنسوخ هو القيمة `"A"` وحدها. ثم نلصقها بدءًا من الفهرس `1`، أي أن القيمة `20` في الفهرس `1` تُستبدل بـ`"A"`. النتيجة المتوقعة عند الطباعة هي `[10, "A", 30, 40, 50, "A", "B"]`. الأسطر المعلّقة توضّح نتائج حالات أخرى لتجربتها بنفسك.

## الدرس 130 — Array.some Method
**الدرس على الموقع:** https://elzero.org/javascript-2021-array-some-method/

### الكود الموجود في الدرس
```javascript
/*
  Array Methods
  - Array.some(CallbackFunc(Element, Index, Array), This Argument)
  --- CallbackFunc => Function To Run On Every Element On The Given Array
  ------ Element => The Current Element To Process
  ------ Index => Index Of Current Element
  ------ Array => The Current Array Working With
  --- This Argument => Value To Use As This When Executing CallbackFunc
  --
  Using
  - Check if Element Exists In Array
  - Check If Number In Range
*/

let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let myNumber = 10;

// let check = nums.some(function (e) {
//   console.log("Test");
//   return e > 5;
// });

let check = nums.some(function (e) {
  return e > this;
}, myNumber);

// let check = nums.some((e) => e > 5);

console.log(check);

function checkValues(arr, val) {
  return arr.some(function (e) {
    return e === val;
  });
}

console.log(checkValues(nums, 20));
console.log(checkValues(nums, 5));

let range = {
  min: 10,
  max: 20,
};

let checkNumberInRange = nums.some(function (e) {
  // console.log(this.min);
  // console.log(this.max);
  return e >= this.min && e <= this.max;
}, range);

console.log(checkNumberInRange);
```

### الشرح بالعربي
الدالة `some` تفحص عناصر المصفوفة وتُعيد `true` إذا حقّق عنصر واحد على الأقل الشرط المطلوب، أو `false` إذا لم يحقّقه أي عنصر. وتتوقف عن الفحص بمجرد العثور على أول عنصر مطابق، وهذا سبب وجود سطر `console.log("Test")` داخل المثال المعلّق لتوضيح عدد مرات تنفيذ الدالة.

الدالة تأخذ دالة رد نداء (Callback) تُنفَّذ على كل عنصر، ويمكنها استقبال ثلاثة معاملات: العنصر الحالي `Element` وفهرسه `Index` والمصفوفة نفسها `Array`. كما تأخذ وسيطًا ثانيًا اختياريًا هو قيمة `this` التي ستُستخدم داخل الدالة.

في أول مثال نمرّر `myNumber` وهي تساوي `10` كقيمة لـ`this`، والشرط `e > this` يتحقق إذا كان أي عنصر أكبر من `10`، وبما أن أكبر عنصر هو `10` فالناتج `false`. ثم نعرّف دالة `checkValues` للتحقق من وجود قيمة معيّنة في المصفوفة؛ استدعاؤها بالقيمة `20` يُعيد `false` لعدم وجودها، وبالقيمة `5` يُعيد `true`. أخيرًا نستخدم كائن `range` بحدّيه `min` و`max` كقيمة `this`، والشرط يفحص وجود أي رقم بين `10` و`20`، وبما أن العدد `10` موجود فالناتج `true`. هذه الطريقة مفيدة للتحقق من وجود عنصر أو من وقوع رقم داخل مدى معيّن.
