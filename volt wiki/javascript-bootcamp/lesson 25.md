# الدرس 25 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 121 إلى 125 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 121 — Destructuring Mixed Content
**الدرس على الموقع:** https://elzero.org/javascript-2021-destructuring-mixed-content/

### الكود الموجود في الدرس
```javascript
/*
  Destructuring
  - Destructuring Mixed Content
*/

const user = {
  theName: "Osama",
  theAge: 39,
  skills: ["HTML", "CSS", "JavaScript"],
  addresses: {
    egypt: "Cairo",
    ksa: "Riyadh",
  },
};

const {
  theName: n,
  theAge: a,
  skills: [, , three],
  addresses: { egypt: e },
} = user;

console.log(`Your Name Is: ${n}`);
console.log(`Your Age Is: ${a}`);
console.log(`Your Last Skill Is: ${three}`);
console.log(`Your Live In: ${e}`);
```

### الشرح بالعربي
في هذا الدرس نتعلّم التفكيك (Destructuring) للمحتوى المختلط، أي كائن يحتوي على قيم بسيطة ومصفوفات وكائنات متداخلة في الوقت نفسه. أولًا نُنشئ الكائن `user` الذي يضم الاسم والعمر ومصفوفة المهارات وكائن العناوين. ثم نستخدم تفكيكًا واحدًا لاستخراج كل ما نحتاجه دفعة واحدة: `theName: n` تعني خُذ قيمة الخاصية `theName` وضعها في متغير جديد اسمه `n`، وكذلك `theAge: a` تجعل العمر في المتغير `a`. أما `skills: [, , three]` فهي تفكيك مصفوفة مع تجاهل العنصرين الأول والثاني بالفواصل الفارغة، فيأخذ المتغير `three` العنصر الثالث أي `"JavaScript"`. وأخيرًا `addresses: { egypt: e }` تدخل داخل الكائن المتداخل وتستخرج قيمة `egypt` في المتغير `e`. النتيجة عند التشغيل هي طباعة الاسم Osama والعمر 39 وآخر مهارة JavaScript وبلد الإقامة Cairo في أسطر متتالية.

## الدرس 122 — Destructuring Challenge
**الدرس على الموقع:** https://elzero.org/javascript-2021-destructuring-challenge/

### الكود الموجود في الدرس
```javascript
/*
  Destructuring
  - Challenge
*/

let chosen = 3;

let myFriends = [
  { title: "Osama", age: 39, available: true, skills: ["HTML", "CSS"] },
  { title: "Ahmed", age: 25, available: false, skills: ["Python", "Django"] },
  { title: "Sayed", age: 33, available: true, skills: ["PHP", "Laravel"] },
];
```

### الشرح بالعربي
هذا الدرس عبارة عن تحدٍّ (Challenge) يقدّم لك البيانات فقط دون الحل، ويُترك الحل لك كتمرين. لدينا متغير `chosen` قيمته 3، ومصفوفة `myFriends` تحتوي على ثلاثة كائنات يمثّل كل كائن صديقًا له عنوان (`title`) وعمر (`age`) وحالة توفّر (`available`) ومصفوفة مهارات (`skills`). المطلوب عادةً هو استخدام التفكيك للوصول إلى بيانات الصديق رقم `chosen` بطريقة ديناميكية، ثم استخراج اسمه وعمره وآخر مهارة لديه والتحقق من حالة توفّره. الفكرة التعليمية هنا هي الدمج بين تفكيك المصفوفات وتفكيك الكائنات معًا. عند تشغيل الكود كما هو الآن لن يظهر ناتج ملحوظ سوى التعريفات، لأن الطباعة وكتابة منطق الحل متروكان للمتعلّم لتنفيذه.

## الدرس 123 — Set Data Type And Methods
**الدرس على الموقع:** https://elzero.org/javascript-2021-set-data-type-and-methods/

### الكود الموجود في الدرس
```javascript
/*
  - Set Data Type
  Syntax: new Set(Iterable)
  -- Object To Store Unique Values
  -- Cannot Access Elements By Index

  Properties:
  - size

  Methods:
  - add
  - delete
  - clear
  - has
*/

let myData = [1, 1, 1, 2, 3, "A"];
// let myUniqueData = new Set([1, 1, 1, 2, 3]);
// let myUniqueData = new Set(myData);
// let myUniqueData = new Set().add(1).add(1).add(1).add(2).add(3);
let myUniqueData = new Set();

myUniqueData.add(1).add(1).add(1);
myUniqueData.add(2).add(3).add("A");

console.log(`Is Set Has => A ${myUniqueData.has("a".toUpperCase())}`);

console.log(myData);
console.log(myUniqueData);

console.log(myUniqueData.size);

console.log(myData[0]);
console.log(myUniqueData[0]);

// myUniqueData.delete(2);
console.log(myUniqueData.delete(2));

console.log(myUniqueData);
console.log(myUniqueData.size);

myUniqueData.clear();

console.log(myUniqueData);
console.log(myUniqueData.size);
```

### الشرح بالعربي
الـ `Set` كائن يُستخدم لتخزين قيم فريدة فقط، فلا يسمح بالتكرار، ولا يمكن الوصول لعناصره بالفهرس كما في المصفوفة. نبدأ بمصفوفة `myData` تحتوي على قيم مكررة، ثم ننشئ `Set` فارغًا ونضيف إليه القيم عبر `add` المتسلسلة؛ ولأن المكرر يُهمَل تلقائيًا فتكون القيم المخزّنة هي `1, 2, 3, "A"` فقط. بعدها نستخدم `has` للتحقق من وجود حرف A (مع تحويله لأحرف كبيرة قبل الفحص) فتكون الإجابة true. السطر `console.log(myData[0])` يطبع أول عنصر من المصفوفة أي 1، بينما `console.log(myUniqueData[0])` يطبع `undefined` لأن الـ Set لا يدعم الفهرسة. ثم `delete(2)` تحذف القيمة 2 وتُعيد true، وبعدها تصبح الحجم 3، وأخيرًا `clear()` تفرّغ الـ Set تمامًا فيصبح حجمه 0. الخاصية `size` تُعيد عدد العناصر الموجود حاليًا.

## الدرس 124 — Set vs WeakSet And Garbage Collector
**الدرس على الموقع:** https://elzero.org/javascript-2021-set-vs-weakset-and-garbage-collector/

### الكود الموجود في الدرس
```javascript
/*
  - Set vs WeakSet
  "
    The WeakSet is weak, 
    meaning references to objects in a WeakSet are held weakly. 
    If no other references to an object stored in the WeakSet exist, 
    those objects can be garbage collected.
  "
  --
  Set     => Can Store Any Data Values
  WeakSet => Collection Of Objects Only
  --
  Set     => Have Size Property
  WeakSet => Does Not Have Size Property
  --
  Set     => Have Keys, Values, Entries 
  WeakSet => Does Not Have clear, Keys, Values And Entries
  --
  Set     => Can Use forEach
  WeakSet => Cannot Use forEach

  Usage: Store objects and removes them once they become inaccessible
*/

// Type Of Data

let mySet = new Set([1, 1, 1, 2, 3, "A", "A"]);

console.log(mySet);

// Size
console.log(`Size Of Elements Inside Set Is: ${mySet.size}`);

// Values + Keys [Alias For Values]
let iterator = mySet.keys();

console.log(iterator.next().value);
console.log(iterator.next().value);
console.log(iterator.next().value);
console.log(iterator.next().value);
console.log(iterator.next());

// forEach

mySet.forEach((el) => console.log(el));

console.log("#".repeat(20));

// Type Of Data

let myws = new WeakSet([{ A: 1, B: 2 }]);

console.log(myws);
```

### الشرح بالعربي
يقارن هذا الدرس بين `Set` و`WeakSet`. الفرق الأساسي أن `WeakSet` يحتفظ بمراجع ضعيفة للكائنات، فإذا لم يعد هناك مرجع آخر للكائن فإنه يُحذف تلقائيًا بواسطة جامع المهملات (Garbage Collector)، لذلك هو مناسب لتخزين الكائنات دون منع حذفها. في الكود ننشئ `Set` بقيم مكررة فتُخزَّن فريدة فقط وتُطبع بالشكل `{1, 2, 3, "A"}`، ثم نطبع الحجم عبر `size` ويكون 4. بعدها نستدعي `keys()` للحصول على مُكرِّر (Iterator) ونستخدم `next().value` لسحب العناصر واحدًا واحدًا بالترتيب؛ آخر استدعاء `next()` لا يجد عناصر فيطبع كائنًا فيه `value: undefined` و`done: true`. ثم نمرّ على العناصر بـ `forEach` لطباعتها، ونطبع 20 علامة `#` للفصل. أما `WeakSet` فلا يقبل إلا الكائنات ولا يملك خاصية `size` ولا دالة `forEach`، ونلاحظ عند طباعته أنه يظهر كـ `WeakSet {}` بدون عرض محتواه الداخلي.

## الدرس 125 — Map Data Type vs Object
**الدرس على الموقع:** https://elzero.org/javascript-2021-map-data-type-vs-object/

### الكود الموجود في الدرس
```javascript
/*
  - Map Data Type
  Syntax: new Map(Iterable With Key/Value)
  -- Map vs Object
  --
  ------ Map => Does Not Contain Key By Default
  ------ Object => Has Default Keys
  --
  ------ Map => Key Can Be Anything [Function, Object, Any Primitive Data Types]
  ------ Object => String Or Symbol
  --
  ------ Map => Ordered By Insertion
  ------ Object => Not 100% Till Now
  --
  ------ Map => Get Items By Size
  ------ Object => Need To Do Manually
  --
  ------ Map => Can Be Directly Iterated
  ------ Object => Not Directly And Need To Use Object.keys() And So On
  --
  ------ Map => Better Performance When Add Or Remove Data
  ------ Object => Low Performance When Comparing To Map 
*/

let myObject = {};
let myEmptyObject = Object.create(null);
let myMap = new Map();

console.log(myObject);
console.log(myEmptyObject);
console.log(myMap);

let myNewObject = {
  10: "Number",
  "10": "String",
};

console.log(myNewObject[10]);

let myNewMap = new Map();
myNewMap.set(10, "Number");
myNewMap.set("10", "String");
myNewMap.set(true, "Boolean");
myNewMap.set({a: 1, b: 2}, "Object");
myNewMap.set(function doSomething() {}, "Function");

console.log(myNewMap.get(10));
console.log(myNewMap.get("10"));

console.log("####");

console.log(myNewObject);
console.log(myNewMap);
```

### الشرح بالعربي
يقارن الدرس بين `Map` و`Object`. نبدأ بإنشاء كائن عادي `myObject` وكائن فارغ تمامًا بـ `Object.create(null)` وخريطة `myMap` فارغة. الفرق المهم أن الكائن العادي يملك مفاتيح افتراضية موروثة من النموذج الأولي، بينما الخريطة لا تحتوي على أي مفتاح افتراضي. المثال الثاني يوضح أن الكائن يحوّل المفاتيح دائمًا إلى نص، لذا `10` و`"10"` مفتاح واحد فعليًا وتكون قيمة `myNewObject[10]` هي `"String"` لأنها آخر قيمة كتبت. أما `Map` فيسمح بمفاتيح من أي نوع: رقم، نص، منطقي، كائن، دالة. لذا عندما نكتب `myNewMap.get(10)` نحصل على `"Number"` وعند `myNewMap.get("10")` نحصل على `"String"`، لأن الرقم 10 والنص "10" مفتاحان مختلفان في الخريطة. كما أن الخريطة تحافظ على ترتيب الإضافة وتُعدّ أفضل في الأداء عند الإضافة والحذف.
