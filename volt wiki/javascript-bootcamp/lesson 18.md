# الدرس 18 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 86 إلى 90 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 86 — What Is DOM ? And Select Elements
**الدرس على الموقع:** https://elzero.org/javascript-2021-what-is-dom-and-select-elements/

### الكود الموجود في الدرس
```javascript
/* 
  DOM
  - What Is DOM
  - DOM Selectors
  --- Find Element By ID
  --- Find Element By Tag Name
  --- Find Element By Class Name
  --- Find Element By CSS Selectors
  --- Find Element By Collection
  ------ title
  ------ body
  ------ images
  ------ forms
  ------ links
*/

let myIdElement = document.getElementById("my-div");
let myTagElements = document.getElementsByTagName("p");
let myClassElement = document.getElementsByClassName("my-span");
let myQueryElement = document.querySelector(".my-span");
let myQueryAllElement = document.querySelectorAll(".my-span");

console.log(myIdElement);
console.log(myTagElements[1]);
console.log(myClassElement[1]);
console.log(myQueryElement);
console.log(myQueryAllElement[1]);

console.log(document.title);
console.log(document.body);
console.log(document.forms[0].one.value);
console.log(document.links[1].href);
```

### الشرح بالعربي
يشرح هذا الدرس ما هو الـ DOM: وهو تمثيل الشجرة الذي ينشئه المتصفح لصفحة HTML ليتحكم فيه عبر JavaScript.
السطر الأول يبحث عن عنصر بمعرّفه ID عبر `getElementById("my-div")` ويخزّنه في متغيّر.
ثم `getElementsByTagName("p")` يعيد كل عناصر `<p>` فيصفحة، و`getElementsByClassName("my-span")` يعيد كل العناصر التي تحمل هذا الاسم (الكلاس).
أما `querySelector(".my-span")` فيعيد العنصر الأول فقط المطابق لواحد CSS، و`querySelectorAll` يعيد كل العناصر المطابقة على شكل قائمة (NodeList).
الطباعة في الـ Console تُظهر النتائج: العنصر الأول بالمعرّف، والعنصر رقم 1 (الثاني) من كل قائمة.
ثم نتعرف على خصائص مجموعة `document` الجاهزة: `document.title` عنوان الصفحة، و`document.body` جسم الصفحة.
و`document.forms[0].one.value` يقرأ قيمة حقل نموذج اسمه `one` في أول استمارة، و`document.links[1].href` يقرأ رابط الرابط الثاني في الصفحة.
النتيجة المتوقعة: طباعة عناصر الصفحة المختلفة في الـ Console حسب طريقة اختيار كل منها.

## الدرس 87 — Get, Set Elements Content And Attributes
**الدرس على الموقع:** https://elzero.org/javascript-2021-get-set-elements-content-and-attributes/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Get / Set Elements Content And Attributes]
  - innerHTML
  - textContent
  - Change Attributes Directly
  - Change Attributes With Methods
  --- getAttribute
  --- setAttribute

  Search
  - innerText
*/

let myElement = document.querySelector(".js");

console.log(myElement.innerHTML);
console.log(myElement.textContent);

myElement.innerHTML = "Text From <span>Main.js</span> File";
myElement.textContent = "Text From <span>Main.js</span> File";

document.images[0].src = "https://google.com";
document.images[0].alt = "Alternate";
document.images[0].title = "Picture";
document.images[0].id = "pic";
document.images[0].className = "img";

let myLink = document.querySelector(".link");

console.log(myLink.getAttribute("class"));
console.log(myLink.getAttribute("href"));

myLink.setAttribute("href", "https://twitter.com");
myLink.setAttribute("title", "Twitter");
```

### الشرح بالعربي
يتعلّم هنا الطالب قراءة وتعديل محتوى العناصر وسماتها (Attributes) بطريقتين: مباشرة أو عبر طرق (Methods).
أولًا: `querySelector(".js")` يختار أول عنصر يحمل الكلاس `js` ويحفظه في `myElement`.
`innerHTML` يقرأ المحتوى كاملاً مع وسوم HTML، بينما `textContent` يقرأ النص فقط بدون الوسوم.
عند التعيين: `innerHTML = "Text From <span>Main.js</span> File"` يُنشئ عنصر `<span>` فعليًا داخل الصفحة، أما `textContent` فيكتب النص الحرفي كما هو بدون أي وسوم.
ثم يتم تعديل سمات الصورة الأولى مباشرة كأنها خاصية: `src` و`alt` و`title` و`id` و`className`.
وبالنسبة للرابط: `getAttribute("class")` و`getAttribute("href")` تقرأ قيمة السمة، و`setAttribute` تعدّلها أو تضيف سمة جديدة مثل `title`.
النتيجة المتوقعة: طباعة القيم القديمة ثم تغيّر محتوى العنصر والصورة والرابط في الصفحة فورًا.

## الدرس 88 — Check Attributes And Examples
**الدرس على الموقع:** https://elzero.org/javascript-2021-check-attributes-and-examples/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Check Attributes]
  - Element.attributes
  - Element.hasAttribute
  - Element.hasAttributes
  - Element.removeAttribute
*/

console.log(document.getElementsByTagName("p")[0].attributes);

let myP = document.getElementsByTagName("p")[0];

if (myP.hasAttribute("data-src")) {
  if (myP.getAttribute("data-src") === "") {
    myP.removeAttribute("data-src");
  } else {
    myP.setAttribute("data-src", "New Value");
  }
} else {
  console.log(`Not Found`);
}

if (myP.hasAttributes()) {
  console.log(`Has Attributes`);
}

if (document.getElementsByTagName("div")[0].hasAttributes()) {
  console.log(`Has Attributes`);
} else {
  console.log(`Div Has No Attributes`);
}
```

### الشرح بالعربي
هذا الدرس يشرح كيف نفحص سمات العناصر ونضيفها أو نحذفها باستخدام `attributes` و`hasAttribute` و`hasAttributes` و`removeAttribute`.
أول سطر يطبع كل سمات أول عنصر `<p>` في الصفحة عبر الخاصية `attributes`.
ثم يخزّن نفس العنصر في `myP` ليبدأ فحصًا منطقيًا: هل يوجد سمة اسمها `data-src`؟
إذا وُجدت فنقرأ قيمتها بـ `getAttribute`: إذا كانت فارغة نحذفها بـ `removeAttribute`، وإذا كانت لها قيمة نستبدلها بالقيمة "New Value".
وإذا لم تكن موجودة أصلًا يطبع في الـ Console `Not Found`.
بعد ذلك يفحص `myP.hasAttributes()` لمعرفة هل يحمل العنصر أي سمات على الإطلاق ويطبع `Has Attributes` عند وجودها.
ثم يفحص أول عنصر `<div>` بنفس الطريقة ويطبع `Has Attributes` أو `Div Has No Attributes` حسب الحالة.
النتيجة المتوقعة: رسائل في الـ Console توضح السمات الموجودة وتمت إزالة أو تعديل سمة `data-src`.

## الدرس 89 — Create And Append Elements
**الدرس على الموقع:** https://elzero.org/javascript-2021-create-and-append-elements/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Create Elements]
  - createElement
  - createComment
  - createTextNode
  - createAttribute
  - appendChild
*/

let myElement = document.createElement("div");
let myAttr = document.createAttribute("data-custom");
let myText = document.createTextNode("Product One");
let myComment = document.createComment("This Is Div");

myElement.className = "product";
myElement.setAttributeNode(myAttr);
myElement.setAttribute("data-test", "Testing");

// Append Comment To Element
myElement.appendChild(myComment);

// Append Text To Element
myElement.appendChild(myText);

// Append Element To Body
document.body.appendChild(myElement);
```

### الشرح بالعربي
يشرح هذا الدرس إنشاء عناصر DOM جديدة من الصفر برمجيًا وإضافتها إلى الصفحة.
`createElement("div")` يُنشئ عنصر `<div>` جديدًا لكنه غير موجود في الصفحة بعد، ويُخزَّن في `myElement`.
`createAttribute("data-custom")` يُنشئ سمة، و`createTextNode` يُنشئ نصًا، و`createComment` يُنشئ تعليقًا HTML.
ثم نضيف سمة للكلاس مباشرة بـ `className = "product"`، ونرفق السمة المُنشأة عبر `setAttributeNode`، ونضيف سمة أخرى بـ `setAttribute`.
`appendChild(myComment)` يضع التعليق داخل الـ div، ثم `appendChild(myText)` يضع النص بعده، فتصير العناصر أبناء وليس مجرد نصوص.
أخيرًا `document.body.appendChild(myElement)` هو الخطوة الأهم: إدراج العنصر النهائي داخل جسم الصفحة ليظهر فعليًا.
النتيجة المتوقعة: ظهور `<div class="product" data-custom data-test="Testing">` يحوي تعليقًا ونص "Product One" في نهاية الصفحة.

## الدرس 90 — Product With Heading And Paragraph Practice
**الدرس على الموقع:** https://elzero.org/javascript-2021-product-with-heading-and-paragraph/

### الكود الموجود في الدرس
```javascript
/* 
  DOM [Create Elements]
  - Practice Product With Heading And Paragraph
*/

let myMainElement = document.createElement("div");
let myHeading = document.createElement("h2");
let myParagraph = document.createElement("p");

let myHeadingText = document.createTextNode("Product Title");
let myParagraphText = document.createTextNode("Product Description");

// Add Heading Text
myHeading.appendChild(myHeadingText);

// Add Heading To Main Element
myMainElement.appendChild(myHeading);

// Add Paragraph Text
myParagraph.appendChild(myParagraphText);

// Add Paragraph To Main Element
myMainElement.appendChild(myParagraph);

myMainElement.className = "product";

document.body.appendChild(myMainElement);
```

### الشرح بالعربي
تمرين عملي يطبّق ما سبق لبناء بطاقة منتج كاملة برمجيًا دون كتابة أي HTML في الملف.
أولًا نُنشئ ثلاث عناصر: حاوية `<div>` رئيسية، وعنوان `<h2>`، وفقرة `<p>`، وكلها موجودة في الذاكرة فقط.
ثم نُنشئ نصين منفصلين بـ `createTextNode`: عنوان المنتج "Product Title" ووصفه "Product Description".
نضيف نص العنوان داخل عنصر `<h2>` أولًا بـ `appendChild`، ثم نضع العنوان نفسه داخل الحاوية الرئيسية.
ونكرر نفس الترتيب تمامًا مع الفقرة: نص الفقرة داخل `<p>`، ثم الفقرة داخل الحاوية.
وبعد ذلك نعطي الحاوية الرئيسية كلاس `product` عبر `className` ليتم تنسيقها لاحقًا بالـ CSS.
أخيرًا نضيف الحاوية إلى `document.body` فتظهر في الصفحة.
النتيجة المتوقعة: ظهور منتج في الصفحة يتكوّن من عنوان "Product Title" وفقرة "Product Description" داخل عنصر له الكلاس `product`.
