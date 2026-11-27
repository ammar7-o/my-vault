# الدرس 11 — JavaScript Bootcamp
> يضم هذا الملف الدروس رقم 51 إلى 55 من دورة [JavaScript Bootcamp – أكاديمية الزيرو](https://elzero.org/category/courses/javascript-bootcamp/).

## الدرس 51 — Loop Control – Break, Continue, Label
**الدرس على الموقع:** https://elzero.org/javascript-2021-loop-control-break-continue-label/

### الكود الموجود في الدرس
```javascript
/* 
  Loop Control
  - Break
  - Continue
  - Label
*/

let products = ["Keyboard", "Mouse", "Pen", "Pad", "Monitor"];

let colors = ["Red", "Green", "Black"];

mainLoop: for (let i = 0; i < products.length; i++) {
  console.log(products[i]);
  nestedLoop: for (let j = 0; j < colors.length; j++) {
    console.log(`- ${colors[j]}`);
    if (colors[j] === "Green") {
      break mainLoop;
    }
  }
}
```

### الشرح بالعربي
يشرح هذا الدرس طرق التحكم في حلقات التكرار باستخدام `break` و`continue` والتسميات (Label). نُعرّف مصفوفة منتجات ومصفوفة ألوان، ثم ننشئ حلقة رئيسية مُسمّاة باسم `mainLoop:` وحلقة متداخلة داخلها مُسمّاة `nestedLoop:`. في كل دورة تُطبع أولاً اسم المنتج، ثم تدخل الحلقة الداخلية لطباعة كل لون بعد شرطة مثل `- Red`. عندما يصل التكرار إلى اللون "Green" يتم تنفيذ `break mainLoop`، وهي الجملة المهمة: فهي لا توقف الحلقة الداخلية فقط، بل توقف الحلقة الرئيسية بأكملها فورًا. النتيجة المتوقعة: يُطبع المنتج "Keyboard" مع ألوانه الثلاثة حتى يصل إلى "Green" فيخرج تمامًا، فيُطبع المنتج "Mouse" ثم لون "Red" ثم "Green" مرة أخرى فيتوقف البرنامج — أي أننا لم نصل إلى بقية المنتجات (Pen وPad وMonitor) إطلاقًا.

## الدرس 52 — Loop For – Advanced Example
**الدرس على الموقع:** https://elzero.org/javascript-2021-loop-for-advanced-example/

### الكود الموجود في الدرس
```javascript
/* 
  Loop For Advanced Example
*/

let products = ["Keyboard", "Mouse", "Pen", "Pad", "Monitor", "iPhone"];
let i = 0;

for (;;) {
  console.log(products[i]);
  i++;
  if (i === products.length) break;
}
```

### الشرح بالعربي
يعرض هذا الدرس مثالًا متقدمًا على حلقة `for` حيث نترك الأقواس الثلاثة فارغة تمامًا `for (;;)`. أي أننا لم نحدد شرط بداية ولا نهاية ولا زيادة داخل الحلقة، وبذلك تصبح حلقة لا نهائية (Infinite Loop) لن تتوقف من تلقاء نفسها. قبل الحلقة نُهيّئ عدّادًا `i = 0`. داخل جسم الحلقة نطبع المنتج الحالي `products[i]`، ثم نزيد العدّاد بمقدار واحد `i++`، ثم نتحقق بجملة `if (i === products.length) break;` فإذا وصلنا لنهاية المصفوفة نخرج من الحلقة بأمر `break`. النتيجة المتوقعة: طباعة جميع أسماء المنتجات الستة بالترتيب (Keyboard حتى iPhone) ثم إيقاف الحلقة، لأن الشرط يُفحص بعد زيادة العدّاد وقبل الطباعة التالية، فلا يُطبع أي عنصر مرتين ولا يخرج العدّاد عن حدود المصفوفة. وهذا يوضح أن الخروج من حلقة لا نهائية يتم يدويًا عبر شرط وأمر `break` داخلها.

## الدرس 53 — Practice – Add Products To Page
**الدرس على الموقع:** https://elzero.org/javascript-2021-practice-add-products-to-page/

### الكود الموجود في الدرس
```javascript
/* 
  Products Practice
*/

let products = ["Keyboard", "Mouse", "Pen", "Pad", "Monitor", "iPhone"];
let colors = ["Red", "Green", "Blue"];
let showCount = 3;

document.write(`<h1>Show ${showCount} Products</h1>`);

for (let i = 0; i < showCount; i++) {
  document.write(`<div>`);
  document.write(`<h3>[${i + 1}] ${products[i]}</h3>`);
  for (let j = 0; j < colors.length; j++) {
    document.write(`<p>${colors[j]}</p>`);
  }
  document.write(`<p>${colors.join(" | ")}</p>`);
  document.write(`</div>`);
}
```

### الشرح بالعربي
هذا تمرين عملي لعرض المنتجات داخل صفحة الويب. نُعرّف مصفوفة منتجات، ومصفوفة ألوان، ومتغير `showCount = 3` يحدد عدد المنتجات المعروضة. أولاً نكتب عنوانًا رئيسيًا `<h1>Show 3 Products</h1>` باستخدام `document.write` وقالب نص Template Literals. ثم تبدأ حلقة `for` خارجية تتكرر 3 مرات (لأول 3 منتجات)، وداخلها تُفتح وسم `<div>` لكل منتج ويُكتب عنوان مثل `[1] Keyboard`. بعد ذلك تأتي حلقة `for` متداخلة تمر على الألوان الثلاثة وتكتب كل لون في وسم `<p>` منفصل داخل كل منتج. ثم نطبع سطرًا أخيرًا يجمع الألوان في نص واحد باستخدام `colors.join(" | ")` ليظهر `Red | Green | Blue`. النتيجة المتوقعة: ثلاث بطاقات، كل بطاقة تحتوي اسم المنتج وثلاثة فقرات ألوان وفقرة تجمع الألوان بفاصل عمودي.

## الدرس 54 — Loop – While
**الدرس على الموقع:** https://elzero.org/javascript-2021-loop-while/

### الكود الموجود في الدرس
```javascript
/* 
  Loop
  - While
*/

let products = ["Keyboard", "Mouse", "Pen", "Pad", "Monitor", "iPhone"];

let index = 0;

while (index < products.length) {
  console.log(products[index]);
  index += 1;
}
```

### الشرح بالعربي
يشرح هذا الدرس حلقة `while` التي تستمر ما دام الشرط مُحققًا. نُعرّف مصفوفة منتجات من ستة عناصر، ثم نُنشئ متغير عدّاد `index = 0`. الشرط الموضوع بعد كلمة `while` هو `index < products.length`، أي أن الحلقة ستستمر طالما أن العدّاد أقل من طول المصفوفة (6). داخل الحلقة نطبع المنتج الموجود في الموضع الحالي `console.log(products[index])`، ثم نزيد العدّاد `index += 1` حتى لا تدور الحلقة للأبد. تُكرر العملية حتى يصبح `index = 6` فيتوقّف الشرط وتنتهي الحلقة. النتيجة المتوقعة: طباعة المنتجات الستة كل في سطر مستقل بالترتيب — Keyboard ثم Mouse ثم Pen ثم Pad ثم Monitor ثم iPhone. الفرق بينها وبين `for` أننا نُدير شرط التوقف وزيادة العدّاد يدويًا داخل جسم الحلقة.

## الدرس 55 — Loop – Do, While
**الدرس على الموقع:** https://elzero.org/javascript-2021-loop-do-while/

### الكود الموجود في الدرس
```javascript
/* 
  Loop
  - Do / While
*/

let products = ["Keyboard", "Mouse", "Pen", "Pad", "Monitor", "iPhone"];

let i = 0;

do {
  console.log(i);
  i++;
} while (false);

console.log(i);
```

### الشرح بالعربي
يشرح هذا الدرس حلقة `do...while` التي تُنفّذ جسم الحلقة مرة واحدة على الأقل قبل التحقق من الشرط، بعكس `while` التي قد لا تنفذ إطلاقًا إن كان الشرط خاطئًا من البداية. نُهيّئ عدّادًا `i = 0` (مصفوفة `products` موجودة لكنها لا تُستخدم في التكرار هنا). داخل كتلة `do` نطبع قيمة `i` ثم نزيدها `i++`. بعد الكتلة يأتي شرط `while (false)` وهو شرط دائمًا خاطئ. لأن التنفيذ يبدأ أولًا ثم يُفحص الشرط بعده، تُطبع الدورة مرة واحدة فقط: تُطبع القيمة 0، ويصبح `i = 1`، ثم يُفحص الشرط فلا يتحقق فتنتهي الحلقة فورًا. في السطر الأخير `console.log(i)` تطبع القيمة النهائية للعدّاد. النتيجة المتوقعة في وحدة التحكم: طباعة `0` ثم طباعة `1`.
