# الدرس 35 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 171 إلى 175 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 171 — What Is API
**الدرس على الموقع:** https://elzero.org/javascript-2021-what-is-api/

### الكود الموجود في الدرس
```javascript
/*
  JSON
  - API Overview
  - Tools To Test API
  - Preview Github API
*/
```

### الشرح بالعربي
هذا الدرس تعريفي نظري بالكامل، والكود الموجود عبارة عن تعليق (Comment) يوضّح محاور الدرس فقط ولا يوجد فيه أي أمر يُنفَّذ.
يشرح الدرس مفهوم الـ API: وهو واجهة برمجية تتيح لبرنامج التواصل مع برنامج آخر وطلب البيانات منه وتقديم البيانات له.
كما يعرض أدوات اختبار الـ API مثل Postman، ويقوم بتجربة حيّة على واجهة GitHub API لعرض بيانات المستخدمين والمستودعات بصيغة JSON.
النتيجة المتوقعة: لا يوجد أي مخرجات في وحدة التحكم لأن الكود تعليق فقط، والهدف هو فهم المفاهيم وتجربة الروابط المعروضة في الدرس.

## الدرس 172 — Parse And Stringify
**الدرس على الموقع:** https://elzero.org/javascript-2021-parse-and-stringify/

### الكود الموجود في الدرس
```javascript
/*
  JSON
  - JSON.parse => Convert Text Data To JS Object
  - JSON.stringify => Convert JS Object To JSON
*/

// Get From Server
const myJsonObjectFromServer = '{"Username": "Osama", "Age": 39}';
console.log(typeof myJsonObjectFromServer);
console.log(myJsonObjectFromServer);

// Convert To JS Object
const myJsObject = JSON.parse(myJsonObjectFromServer);
console.log(typeof myJsObject);
console.log(myJsObject);

// Update Data
myJsObject["Username"] = "Elzero";
myJsObject["Age"] = 40;

// Send To Server
const myJsonObjectToServer = JSON.stringify(myJsObject);
console.log(typeof myJsonObjectToServer);
console.log(myJsonObjectToServer);

```

### الشرح بالعربي
يتعلّم هذا الدرس التحويل بين نص الـ JSON وكائن جافاسكربت باستخدام دالتين أساسيتين: JSON.parse و JSON.stringify.
أولًا: المتغير myJsonObjectFromServer يمثل بيانات جاءت من الخادم على شكل نص (String)، لذا يطبع typeof هو string ثم يطبع النص كما هو.
ثانيًا: نمرّر النص إلى JSON.parse فيتم تحويله إلى كائن جافاسكربت حقيقي، فتصبح typeof هو object ويطبع الكائن بخواصه Username وAge.
ثالثًا: نعدّل بيانات الكائن مباشرة путي تعيين قيمة جديدة لـ Username وهي Elzero ولـ Age وهي 40.
رابعًا: نستخدم JSON.stringify لتحويل الكائن المعدَّل مرة أخرى إلى نص JSON حتى نستطيع إرساله إلى الخادم، فتصبح typeof هو string مجددًا ويطبع النص بصيغة JSON.
النتيجة المتوقعة عند التشغيل: طباعات تُظهر تدرّج التحويل من نص إلى كائن ثم من كائن معدَّل إلى نص، وهو ما يحدث فعليًا عند التعامل مع أي API.

## الدرس 173 — Asynchronous vs Synchronous Programming
**الدرس على الموقع:** https://elzero.org/javascript-2021-asynchronous-vs-synchronous-programming/

### الكود الموجود في الدرس
```javascript
/*
  To Understand Ajax, Fetch, Promises

  Asynchronous vs Synchronous Programming
  - Meaning

  Synchronous 
  - Operations Runs in Sequence
  - Each Operation Must Wait For The Previous One To Complete
  - Story From Real Life

  Asynchronous 
  - Operations Runs In Parallel
  - This Means That An Operation Can Occur while Another One Is Still Being Processed
  - Story From Real Life

  - Facebook As Example
  - Simulation

  Search
  - JavaScript Is A Single-Threaded
  - Multi Threaded Languages
*/

// Synchronous

// console.log("1");
// console.log("2");
// window.alert("Operation");
// console.log("3");

// Asynchronous
console.log("1");
console.log("2");
setTimeout(() => console.log("Operation"), 3000);
console.log("3");
```

### الشرح بالعربي
يوضّح الدرس الفرق بين البرمجة المتزامنة (Synchronous) والبرمجة غير المتزامنة (Asynchronous) مع مثال من الحياة اليومية لكلٍّ منهما.
الجزء المتزامن هو المعلَّق بعلامات //: كل عملية تنتظر اكتمال التي قبلها، فلو شغّلنا window.alert لوقف البرنامج عند تنبيهه ولم يطبع أي شيء بعده، لذلك سبق نتم تجاهله بالتعليق.
الجزء غير المتزامن هو الذي يعمل: يطبع "1" ثم "2" فورًا، ثم يستدعي setTimeout بمهلة 3000 مللي ثانية دون أن يوقف التنفيذ، ثم يطبع "3" مباشرة.
الدالة داخل setTimeout تُرسل إلى بيئة المتصفح وتنفَّذ لاحقًا بعد انتهاء المدة، لأن جافاسكربت لغة بخيط تنفيذ واحد (Single Threaded) ولا يصح أن تتوقف عن العمل.
النتيجة المتوقعة عند التشغيل: تظهر "1" و"2" و"3" فورًا، وبعد ثلاث ثوانٍ تقريبًا تظهر "Operation" في السطر التالي.

## الدرس 174 — Call Stack And Web API
**الدرس على الموقع:** https://elzero.org/javascript-2021-call-stack-and-web-api/

### الكود الموجود في الدرس
```javascript
/*
  To Understand Ajax, Fetch, Promises

  Call Stack || Stack Trace
  -- JavaScript Engine Uses A Call Stack To Manage Execution Contexts
  -- Mechanism To Make The Interpreter Track Your Calls
  -- When Function Called It Added To The Stack
  -- When Function Executed It Removed From The Stack
  -- After Function Is Finished Executing The Interpreter Continue From The Last Point
  -- Work Using LIFO Principle => Last In First Out
  -- Code Execution Is Synchronous.
  -- Call Stack Detect Web API Methods And Leave It To The Browser To Handle It

  Web API
  -- Methods Available From The Environment => Browser
*/

setTimeout(() => {
  console.log("Web API");
}, 0);

function one() {
  console.log("One");
}
function two() {
  one();
  console.log("Two");
}
function three() {
  two();
  console.log("Three");
}

three();

/*
=================================
console.log("One");
=================================
function one() {
  console.log("One");
}
=================================
function two() {
  one();
  console.log("Two");
}
=================================
function three() {
  two();
  console.log("Three");
}
=================================
*/

console.log("#####");
console.log("One");
console.log("Two");
console.log("Three");
```

### الشرح بالعربي
يشرح الدرس مكدّس الاستدعاءات (Call Stack) الذي يستخدمه محرّك جافاسكربت لمتابعة سياقات التنفيذ، وهو يعمل بمبدأ LIFO أي آخر ما يدخل أول ما يخرج.
كلما استُدعيت دالة أُضيفت إلى أعلى المكدّس، وعند انتهاء تنفيذها تُزال منه، ثم يستأنف المفسّر من النقطة التي توقف عندها.
الكود يبدأ بنداء setTimeout رغم صفر المهلة، لكن المكدّس يكتشف أنها من طرق Web API فيتركها للمتصفح للتعامل معها بدل التنفيذ المباشر.
ثم تُستدعى three() فتدخل إلى المكدّس، وبداخلها تستدعي two() التي تستدعي one()، فتصبح الأعلى one ثم two ثم three، وعند الخروج تُطبع One فـ Two فـ Three.
بعد ذلك يُطبع "#####" ثم One وTwo وThree من الدوال المستدعيَة قبلها، لأن أكواد التعليق الكبيرة مهملة ولا تؤثر في التنفيذ.
النتيجة المتوقعة عند التشغيل: تظهر أولاً "#####" ثم "One" و"Two" و"Three"، وأخيرًا تظهر "Web API" لأن المتصفح يعيد استدعاء الدالة بعد انتهاء المكدّس من عمله.

## الدرس 175 — Event Loop And Callback Queue
**الدرس على الموقع:** https://elzero.org/event-loop-and-callback-queue/

### الكود الموجود في الدرس
```javascript
/*
  To Understand Ajax, Fetch, Promises

  Event Loop + Callback Queue
  
  Story
  - JavaScript Is A Single Threaded Language "All Operations Executed in Single Thread"
  - Call Stack Track All Calls
  - Every Function Is Done Its Poped Out
  - When You Call Asynchronous Function It Sent To Browser API
  - Asynchronous Function Like Settimeout Start Its Own Thread
  - Browser API Act As A Second Thread
  - API Finish Waiting And Send Back The Function For Processing
  - Browser API Add The Callback To Callback Queue
  - Event Loop Wait For Call Stack To Be Empty
  - Event Loop Get Callback From Callback Queue And Add It To Call Stack
  - Callback Queue Follow FIFO "First In First Out" Rule
*/

console.log("One");
setTimeout(() => {
  console.log("Three");
}, 0);
setTimeout(() => {
  console.log("Four");
}, 0);
console.log("Two");

setTimeout(() => {
  console.log(myVar);
}, 0);

let myVar = 100;
myVar += 100;
```

### الشرح بالعربي
يشرح الدرس حلقة الأحداث (Event Loop) وقائمة الانتظار (Callback Queue) وكيف تتنافس الدوال المتزامنة وغير المتزامنة على مكدّس الاستدعاءات.
لأن جافاسكربت بخيط تنفيذ واحد، فإن كل دالة عادية تُنفَّذ فورًا وتُزال من المكدّس، أما الدوال غير المتزامنة مثل setTimeout فتُرسل إلى Browser API لتعمل هناك كخيط ثانٍ.
بعد انتهاء انتظار المهلة، تضع Browser API الدالة (Callback) في قائمة الانتظار، ثم تنتظر Event Loop أن يفرغ المكدّس قبل أن ينقلها إليه للتنفيذ، وقائمة الانتظار تتبع مبدأ FIFO.
في الكود: يُطبع "One" أولًا، ثم يمرّ setTimeout الأولى والثانية وتعطّلان في مكانهما، ثم يُطبع "Two" لأن المكدّس ما زال مشغولًا بالتعليمات المتزامنة.
بعد فراغ المكدّس تأتي الدوال بالترتيب: تُطبع "Three" ثم "Four" رغم أن المهلة صفر لأن الترتيب محدَّد بترتيب الإضافة في القائمة.
أخيرًا تنفَّذ الدالة الثالثة التي تحاول طباعة myVar، والمتغيّر موجود بالفعل بقيمة 200 بعد الجمع، فتظهر 200.
النتيجة المتوقعة عند التشغيل بالترتيب: One ثم Two ثم Three ثم Four ثم 200.
