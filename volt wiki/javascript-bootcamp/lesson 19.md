# الدرس 19 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 91 إلى 95 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 91 — Deal With Childrens
**الدرس على الموقع:** https://elzero.org/javascript-2021-deal-with-childrens/

### الكود الموجود في الدرس
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <title>Learn JavaScript</title>
  </head>
  <body>
    <div><!-- Osama -->Hello Div<p>Hello P</p><span>Hello Span</span><!-- Comment -->Hello</div>
    <script src="main.js">&lt;/script>
  </body>
</html>
```

```javascript
/* 
  DOM [Deal With Childrens]
  - children
  - childNodes
  - firstChild
  - lastChild
  - firstElementChild
  - lastElementChild
*/

let myElement = document.querySelector("div");

console.log(myElement);
console.log(myElement.children);
console.log(myElement.children[0]);
console.log(myElement.childNodes);
console.log(myElement.childNodes[0]);

console.log(myElement.firstChild);
console.log(myElement.lastChild);

console.log(myElement.firstElementChild);
console.log(myElement.lastElementChild);
```

### الشرح بالعربي
يشرح هذا الدرس كيف نصل إلى أبناء عنصر ما داخل الـ DOM. الكود الأول صفحة HTML بسيطة، جوهرها `div` واحد يحتوي نصوصًا عادية وتعليقين (Comment) وعنصرين هما `p` و `span`، وقد كُتب إغلاق بلوك الـ script هكذا `&lt;/script>` حتى لا يُغلق بلوك الكود الموجود داخل الصفحة مبكرًا. أما الكود الثاني فيختار نفس الـ `div` باستخدام `querySelector` ثم يطبع في الكونسول خصائص الأبناء المختلفة. الخاصية `children` تُرجع مجموعة من العناصر (HTMLCollection) تحتوي العناصر فقط، ويمكن الوصول لأي منها بالفهرس مثل `children[0]`. أما `childNodes` فتُرجع كل العقد (Nodes) بما فيها النصوص والتعليقات والمسافات، لذا قد يكون `childNodes[0]` عقدة نصية وليست عنصرًا. ونفس الفرق موجود بين `firstChild` و `lastChild` اللذين يرجعان أول وآخر عقدة مهما كان نوعها، وبين `firstElementChild` و `lastElementChild` اللذين يرجعان أول وآخر عنصر فقط. النتيجة عند التشغيل: نرى في الكونسول فرقًا واضحًا بين قيم العناصر وقيم العقد لنفس الـ div.

## الدرس 92 — DOM Events
**الدرس على الموقع:** https://elzero.org/javascript-2021-dom-events/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Events]
  - Use Events On HTML
  - Use Events On JS
  --- onclick
  --- oncontextmenu
  --- onmouseenter
  --- onmouseleave

  --- onload
  --- onscroll
  --- onresize

  --- onfocus
  --- onblur
  --- onsubmit
*/

let myBtn = document.getElementById("btn");

myBtn.onmouseleave = function () {
  console.log("Clicked");
};

window.onresize = function () {
  console.log("Scroll");
};
```

### الشرح بالعربي
يعرض الدرس أحداث الـ DOM وكيفية استخدامها، إما داخل HTML أو من داخل JavaScript. التعليقات في بداية الكود تذكر أمثلة شائعة من الأحداث مثل `onclick` و `oncontextmenu` و `onmouseenter` و `onmouseleave` و `onload` و `onscroll` و `onresize` و `onfocus` و `onblur` و `onsubmit`. أما الشيفرة نفسها فتحصل أولاً على الزر ذا المعرّف `btn` باستخدام `getElementById` وتخزنه في المتغير `myBtn`. ثم يُسنَد للزر الحدث `onmouseleave` في صورة دالة، فعندما يخرج مؤشر الفأرة من الزر يُطبع النص `Clicked` في الكونسول. كذلك يُسنَد للكائن `window` الحدث `onresize` في صورة دالة، فعند تغيير حجم نافذة المتصفح يُطبع النص `Scroll` في الكونسول. النتيجة المتوقعة: لا يظهر شيء قبل وقوع الحدث، وعند حدوثه يظهر النص المقابل فقط.

## الدرس 93 — Validate Form And Prevent Default
**الدرس على الموقع:** https://elzero.org/javascript-2021-validate-form-and-prevent-default/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Events]
  - Validate Form Practice
  - Prevent Default
*/

let userInput = document.querySelector("[name='username']");
let ageInput = document.querySelector("[name='age']");

document.forms[0].onsubmit = function (e) {
  let userValid = false;
  let ageValid = false;

  if (userInput.value !== "" && userInput.value.length <= 10) {
    userValid = true;
  }

  if (ageInput.value !== "") {
    ageValid = true;
  }

  if (userValid === false || ageValid === false) {
    e.preventDefault();
  }
};

document.links[0].onclick = function (event) {
  console.log(event);
  event.preventDefault();
};
```

### الشرح بالعربي
يجمع هذا الدرس بين التحقق من بيانات النموذج (Form) ومنع الحدث الافتراضي `preventDefault`. أولاً يُحدَّد حقلا الإدخال: حقل اسم المستخدم عبر `querySelector` بخاصية `name` وقيمتها `username`، وحقل العمر بخاصية `name` وقيمتها `age`. ثم يُسنَد حدث `onsubmit` على أول نموذج في الصفحة `document.forms[0]` في صورة دالة تستقبل كائن الحدث `e`. داخل الدالة يبدأ المتغيران `userValid` و `ageValid` بالقيمة `false`، ثم يُفحص أن حقل الاسم ليس فارغًا وأن طول قيمته لا يتجاوز 10 أحرف، وإن تحقّق الشرطان يصبح `userValid` بقيمة `true`. كذلك يُفحص أن حقل العمر ليس فارغًا فقط ليصبح `ageValid` بقيمة `true`. وإذا كان أحدهما ما زال `false` تُستدعى `e.preventDefault()` فتُمنع عملية الإرسال وتبقى الصفحة كما هي بدون أي رسالة خطأ. وفي آخر الكود يُسنَد `onclick` على أول عنصر رابط في الصفحة `document.links[0]`، يطبع كائن الحدث كاملًا في الكونسول ثم يمنع حدثه الافتراضي أيضًا، فلن يُفتح الرابط عند النقر عليه.

## الدرس 94 — Event Simulation – Click, Focus, Blur
**الدرس على الموقع:** https://elzero.org/javascript-2021-event-simulation-click-focus-blur/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Events Simulation]
  - click
  - focus
  - blur
*/

let one = document.querySelector(".one");
let two = document.querySelector(".two");

window.onload = function () {
  two.focus();
};

one.onblur = function () {
  document.links[0].click();
};
```

### الشرح بالعربي
يوضح هذا الدرس كيف نحاكي الأحداث برمجيًا بدل انتظار تفاعل المستخدم، وهي طريقة لإطلاق الأحداث `click` و `focus` و `blur` يدويًا. الكود يجلب عنصرين بال classes هما `one` و `two` باستخدام `querySelector`. عند اكتمال تحميل الصفحة بالكامل يُستدعى `two.focus()` داخل `window.onload`، فتنتقل التركيز إلى العنصر `two` تلقائيًا دون أي تدخل من المستخدم. وعندما يفقد العنصر `one` تركيزه يُستدعى الحدث `onblur`، وعندها يُنقر على أول عنصر رابط في الصفحة عبر `document.links[0].click()`. أي أننا استبدلنا نقرة المستخدم الحقيقية بنداء الدالة `click()` البرمجي. النتيجة المتوقعة: التركيز ينتقل للعنصر `two` فور فتح الصفحة، وعند مغارة التركيز من `one` يتم تنفيذ ما يرتبط بالرابط الأول مثل فتحه.

## الدرس 95 — ClassList Object and Methods
**الدرس على الموقع:** https://elzero.org/javascript-2021-classlist-object-and-methods/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Class List]
  - classList
  --- length
  --- contains
  --- item(index)
  --- add
  --- remove
  --- toggle
*/

let element = document.getElementById("my-div");

console.log(element.classList);
console.log(typeof element.classList);
console.log(element.classList.contains("osama"));
console.log(element.classList.contains("show"));
console.log(element.classList.item("3"));

element.onclick = function () {
  element.classList.toggle("show");
};
```

### الشرح بالعربي
يعرّف هذا الدرس كائن `classList` الذي يمثّل قائمة أصناف (Classes) للعنصر، مع طرقه الأساسية. الكود يختار عنصر `div` ذا المعرّف `my-div` ثم يطبع `classList` في الكونسول، ويطبع أيضًا نوعه بـ `typeof` وسنجد أنه `object`. من الخصائص والطرق المذكورة في التعليقات: `length` لعدد الأصناف، و `contains` للتحقق من وجود صنف معين، و `item(index)` لجلب الصنف الموجود عند رقم معيّن، و `add` لإضافة صنف، و `remove` لحذف صنف، و `toggle` للتبديل. عمليًا يطبع `contains("osama")` و `contains("show")` فنرى `false` أو `true` حسب وجود الصنف، ويطبع `item("3")` لجلب الصنف الرابع من القائمة (تُعدّ العدّ من الصفر). وأخيرًا عند النقر على العنصر تُستدعى `toggle("show")` فتُضيف الصنف `show` إن لم يكن موجودًا وتزيله إن كان موجودًا، فتتبدل حالة التنسيق ذهابًا وإيابًا مع كل نقرة.
