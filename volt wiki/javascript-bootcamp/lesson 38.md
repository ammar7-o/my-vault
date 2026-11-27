# الدرس 38 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 186 إلى 188 (نهاية الدورة) من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 186 — Await And Training
**الدرس على الموقع:** https://elzero.org/javascript-2021-await-and-training/

### الكود الموجود في الدرس
```javascript
/*
  Await
  - Await Works Only Inside Asnyc Functions
  - Await Make JavaScript Wait For The Promise Result
  - Await Is More Elegant Syntax Of Getting Promise Result
*/

const myPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    // resolve("Iam The Good Promise");
    reject(Error("Iam The Bad Promise"));
  }, 3000);
});

async function readData() {
  console.log("Before Promise");
  // myPromise.then((resolvedValue) => console.log(resolvedValue));
  // console.log(await myPromise);
  console.log(await myPromise.catch((err) => err));
  console.log("After Promise");
}

readData();
```

### الشرح بالعربي
هذا الدرس يشرح مفتاح `await` وتمرين عملي عليه، وأهم نقاطه مذكورة في تعليق البداية:

1. `await` لا يعمل إلا داخل دوال `async`، أي دالة مُعلَّمة بكلمة `async`.
2. `await` يجعل جافاسكربت تنتظر نتيجة الـ Promise قبل أن تكمل تنفيذ باقي الأسطر.
3. `await` هو طريقة أكثر أنيقية وأسهل للحصول على نتيجة الـ Promise مقارنة بـ `.then()`.

شرح الكود سطرًا بسطر:

- `const myPromise = new Promise(...)` — يُنشئ وعدًا (Promise) جديدًا. داخله `setTimeout` يُنفّذ الدالة بعد 3 ثوانٍ.
- السطر `// resolve("Iam The Good Promise");` مُعلَّق (مُعطَّل)، وبدلاً منه يُستدعى `reject(Error("Iam The Bad Promise"));` أي أن الـ Promise ينتهي بفشل (rejected) مع رسالة خطأ.
- `async function readData() { ... }` — دالة غير متزامنة، بداخلها يمكن استخدام `await`.
- `console.log("Before Promise");` — يُطبع أولاً مباشرة، قبل أي انتظار.
- السطر `// myPromise.then(...)` مُعلَّق، كان هو الطريقة القديمة للحصول على النتيجة.
- السطر `// console.log(await myPromise);` مُعلَّق أيضاً؛ لو شُغِّل لكان سيرمي خطأ (لأن الـ Promise مرفوض) دون معالجة.
- `console.log(await myPromise.catch((err) => err));` — هنا نستخدم `await` مع `.catch()`: الانتظار يحصل حتى تنتهي مهلة الـ 3 ثوانٍ، وبما أن الـ Promise مرفوض فـ `.catch` يلتقط الخطأ وتعود القيمة `Error("Iam The Bad Promise")`، ثم تُطبع في الكونسول.
- `console.log("After Promise");` — يُطبع بعد انتهاء الـ Promise ومعالجته، لأن `await` أوقف التنفيذ حتى ذلك الحين.

النتيجة المتوقعة عند التشغيل: تُطبع `Before Promise` فوراً، وبعد حوالي 3 ثوانٍ تُطبع رسالة الخطأ `Error: Iam The Bad Promise`، ثم تُطبع `After Promise`.

## الدرس 187 — Try, Catch, Finally With Fetch
**الدرس على الموقع:** https://elzero.org/javascript-2021-try-catch-finally-with-fetch/

### الكود الموجود في الدرس
```javascript
/*
  Async & Await With Try, Catch, Finally
*/

const myPromise = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("Iam The Good Promise");
  }, 3000);
});

// async function readData() {
//   console.log("Before Promise");
//   try {
//     console.log(await myPromise);
//   } catch (reason) {
//     console.log(`Reason: ${reason}`);
//   } finally {
//     console.log("After Promise");
//   }
// }

// readData();

// "https://api.github.com/users/elzerowebschool/repos"

async function fetchData() {
  console.log("Before Fetch");
  try {
    let myData = await fetch("https://api.github.com/users/elzerowebschool/repos");
    console.log(await myData.json());
  } catch (reason) {
    console.log(`Reason: ${reason}`);
  } finally {
    console.log("After Fetch");
  }
}

fetchData();
```

### الشرح بالعربي
الدرس يجمع بين `async/await` وبنية `try / catch / finally` لمعالجة الوعود (Promises) والطلبات الشبكية بطريقة منظمة وواضحة.

شرح الكود:

- `const myPromise = new Promise(...)` — وعد جديد ينتهي بنجاح `resolve("Iam The Good Promise")` بعد 3 ثوانٍ عبر `setTimeout`.
- الدالة `readData()` بالكامل مُعلَّقة (مُعلَّمة بـ `//`)، وهي مثال توضيحي:
  - `try { console.log(await myPromise); }` — تحاول تنفيذ العملية التي قد تفشل، وهي انتظار نتيجة الـ Promise.
  - `catch (reason) { console.log(`Reason: ${reason}`); }` — إذا حدث خطأ أثناء `try` تُمسك به هنا ويُطبع سببه.
  - `finally { console.log("After Promise"); }` — يُنفَّذ دائماً سواء نجحت العملية أم فشلت (بعد `try` أو `catch`).
- `// "https://api.github.com/users/elzerowebschool/repos"` — رابط الـ API المستخدم في المثال، مكتوب كتعليق فقط للتوثيق.
- `async function fetchData() { ... }` — الدالة الفعّالة في هذا الدرس:
  - `console.log("Before Fetch");` — تُطبع فور استدعاء الدالة قبل بدء الطلب.
  - `try { ... }` — داخلها:
    - `let myData = await fetch("https://api.github.com/users/elzerowebschool/repos");` — يرسل طلب `fetch` إلى رابط مستودعات حساب ElzeroWebSchool على GitHub، وينتظر `await` حتى تصل الاستجابة.
    - `console.log(await myData.json());` — تُحوَّل الاستجابة من JSON إلى كائن جافاسكربت (بانتظار `await` مرة أخرى) ثم تُطبع.
  - `catch (reason) { console.log(`Reason: ${reason}`); }` — لو فشل الطلب (مثلاً انقطع الاتصال أو حدث خطأ في الشبكة) يُطبع سبب الخطأ.
  - `finally { console.log("After Fetch"); }` — يُطبع دائماً بعد انتهاء الطلب بنجاح أو بفشل.
- `fetchData();` — استدعاء الدالة لبدء التنفيذ.

النتيجة المتوقعة عند التشغيل: تُطبع `Before Fetch` فوراً، وبعد وصول الطلب تُطبع قائمة المستودعات بصيغة JSON في الكونسول، ثم تُطبع `After Fetch`. ولو فشل الطلب لطبع `Reason: ...` ثم `After Fetch`.

## الدرس 188 — The End And Advices
**الدرس على الموقع:** https://elzero.org/javascript-2021-the-end-and-advices/

### الكود الموجود في الدرس
```javascript
/*
  The End
  - Other Information => Practice + Tutorials
  - Problem Solving
  - Search In Lessons
  - Advanced Books
*/
```

### الشرح بالعربي
هذا هو الدرس الختامي لدورة JavaScript Bootcamp، وفيه يهنئنا الأساتذة على إنهاء الدورة ويقدّم نصائح للمتابعة بعد الانتهاء، وهي مذكورة داخل التعليق في الكود:

1. **Other Information => Practice + Tutorials** — احصل على معلومات وممارسة إضافية من خلال التدريبات (Practice) والشروحات العملية (Tutorials) المتاحة على الموقع.
2. **Problem Solving** — تدرّب على حل المشكلات (Problem Solving)؛ فهذا ما يصنع المبرمج الحقيقي ويرفع مستواك.
3. **Search In Lessons** — لا تتردد في العودة والبحث داخل الدروس السابقة عند الحاجة، فالمراجعة جزء طبيعي من التعلّم.
4. **Advanced Books** — اقرأ كتب متقدمة في جافاسكربت لتوسيع معرفتك بعد إنهاء دورة الـ Bootcamp.

لا يحتوي هذا الدرس على كود تطبيقي يُشغَّل، بل هو شرائح (Slides) ختامية بالنصائح والتوجيهات لمتابعة رحلة التعلّم.
