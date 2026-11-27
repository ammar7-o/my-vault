في Reveal.js يمكنك التحكم في كل جزء من العرض: تقسيم الشرائح، وضع الصورة بجانب النص، إضافة خلفيات، إنشاء رسوم متحركة، والتحكم في طريقة ظهور المحتوى.

## 1. جدول بأهم ميزات Reveal.js

| الميزة             | المثال                              | ماذا تفعل؟                           |
| ------------------ | ----------------------------------- | ------------------------------------ |
| شريحة جديدة        | `<section>...</section>`            | إنشاء شريحة                          |
| ظهور تدريجي        | `class="fragment"`                  | إظهار العنصر عند النقر               |
| ترتيب الظهور       | `data-fragment-index="1"`           | تحديد ترتيب ظهور العناصر             |
| صورة خلفية         | `data-background-image="img.jpg"`   | وضع صورة خلفية                       |
| لون الخلفية        | `data-background-color="#101820"`   | تغيير لون خلفية الشريحة              |
| فيديو كخلفية       | `data-background-video="video.mp4"` | عرض فيديو في الخلفية                 |
| رقم الشريحة        | `slideNumber: true`                 | إظهار أرقام الشرائح                  |
| الانتقال           | `transition: 'fade'`                | جعل الانتقال بين الشرائح متلاشيًا    |
| انتقال رأسي        | شرائح `<section>` متداخلة           | إنشاء شرائح فرعية                    |
| إخفاء عناصر التحكم | `controls: false`                   | إخفاء أسهم التنقل                    |
| شريط التقدم        | `progress: true`                    | عرض مدى التقدم في العرض              |
| ملء الشاشة         | `F`                                 | عرض الشرائح بملء الشاشة              |
| عرض الملاحظات      | `S`                                 | فتح شاشة مقدم العرض                  |
| إظهار شريحة معينة  | `Reveal.slide(2)`                   | الانتقال إلى الشريحة الثالثة برمجيًا |
| تضمين فيديو        | `<video>`                           | إضافة فيديو داخل الشريحة             |
| تضمين رابط         | `<a href="...">`                    | إنشاء رابط قابل للنقر                |
| أيقونات            | Font Awesome                        | إضافة أيقونات احترافية               |
| تنسيق مخصص         | `class="two-columns"`               | إنشاء تخطيط خاص باستخدام CSS         |

للتعرف على جميع الخيارات، راجع [إعدادات Reveal.js](https://revealjs.com/config/?utm_source=chatgpt.com) و[الظهور التدريجي](https://revealjs.com/fragments/?utm_source=chatgpt.com).

## 2. كيف تقسّم الشريحة إلى صورة ونص؟

هذه من أهم التقنيات لإنشاء عروض احترافية. يمكنك وضع الصورة على اليسار والنص على اليمين، أو العكس، باستخدام HTML وCSS Flexbox.

التصميم الأول: الصورة يسارًا والنص يمينًا

![OpenSky Kft — Open Source Solutions for the AI Era](https://images.openai.com/static-rsc-4/PvBGNm9SpEwxNDXysLfvANzDndJx9JiOZD8L_hl7Ps9V9K4kR9fNdOvaNgOeMiJ13_L7sxp-lzZB4pr6E5fP65QzyICCL4VE8mipAaPWmlRGtmA7LyXfY1kM_R_ez9kYJ1mmZMP7cnK9Z2LVURXJkwQ_ftxkuptJiDxInOGUTVk?purpose=inline)

## Artificial Intelligence

AI enables machines to learn, reason, and solve problems.

● Machine Learning

● Deep Learning

التصميم الثاني: النص يسارًا والصورة يمينًا

## The Future of AI

Intelligent systems are transforming our world.

Discover what's next →

![The Future of Voice AI – Where It’s Headed](https://images.openai.com/static-rsc-4/x0pQ-61gSZnVMA4_EuEEggRVQfjH4LEjjvpDo8x97NElWb5tLYQ4MjABu4hds0w6DeIALemeqZu4XvIX0RPvVS22hVfptloqZuCUR_8buWPlauqy2ELsjyZ4jalYPHtbBeob-1cBMdBPQdK7Fx-ZbhoOM6Sn9HDf_3-TJf5aH5s?purpose=inline)

### الكود الذي تحتاجه

ضع هذا الجزء داخل `<head>` في ملف HTML، ضمن وسم `<style>`:

```

/* Two-column slide layout */
.two-columns {
  display: flex;
  align-items: center;
  gap: 40px;
  text-align: left;
}

.two-columns .text {
  flex: 1;
  min-width: 0;
}

.two-columns .image {
  flex: 1;
  min-width: 0;
}

.two-columns .image img {
  display: block;
  width: 100%;
  max-height: 420px;
  object-fit: cover;
  border: 0;
  border-radius: 18px;
  margin: 0;
}

/* Smaller screens */
@media (max-width: 600px) {
  .two-columns {
    flex-direction: column;
    gap: 12px;
  }

  .two-columns .image img {
    max-height: 260px;
  }
}
```

ثم أضف هذه الشريحة داخل `<div class="slides">`:

```

<section>
  <div class="two-columns">

    <div class="image">
      <img
        src="images/ai.jpg"
        alt="Artificial intelligence technology">
    </div>

    <div class="text">
      <h2>What is AI?</h2>

      <p>
        Artificial intelligence allows computers
        to perform tasks that usually require
        human intelligence.
      </p>

      <ul>
        <li class="fragment">Learning from data</li>
        <li class="fragment">Recognizing patterns</li>
        <li class="fragment">Solving complex problems</li>
      </ul>
    </div>

  </div>
</section>
```

أنشئ مجلدًا باسم `images` داخل مشروعك، وضع الصورة فيه باسم `ai.jpg`. يمكنك استخدام صورة من [Pexels — Artificial Intelligence](https://www.pexels.com/search/artificial%20intelligence/?utm_source=chatgpt.com).

كيف يعمل هذا الكود؟

- `display: flex` يقسم الشريحة إلى عمودين.
    
- `flex: 1` يجعل الصورة والنص يتقاسمان المساحة.
    
- `gap: 40px` يحدد المسافة بينهما.
    
- `object-fit: cover` يجعل الصورة تملأ مساحتها دون تشويه.
    
- `class="fragment"` يجعل كل نقطة تظهر عند النقر.
    
- `flex-direction: column` يضع الصورة والنص فوق بعضهما على الشاشات الصغيرة.
    

## 3. مزيد من تخطيطات الشرائح

يمكنك إعادة استخدام الفكرة نفسها بتغييرات بسيطة:

```

/* Image on the right */
.image-right {
  flex-direction: row-reverse;
}

/* Image above the text */
.image-top {
  flex-direction: column;
}

/* Text centered */
.text-center {
  text-align: center;
}

/* Full-screen background image */
.full-background {
  background-size: cover;
  background-position: center;
}

/* Three equal columns */
.three-columns {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}
```

لتطبيق `image-right`، مثلًا، أضف الصنف إلى الحاوية:

```
<div class="two-columns image-right">
  ...
</div>
```

ملاحظة: الصنف `full-background` وحده لا يضيف صورة؛ استخدم معه `data-background-image` على عنصر `<section>`.

## 4. خيارات الانتقال بين الشرائح

يمكنك تغيير إعداد `Reveal.initialize`:

```

Reveal.initialize({
  hash: true,
  slideNumber: true,
  controls: true,
  progress: true,

  transition: 'fade',
  backgroundTransition: 'fade',

  width: 1280,
  height: 720,
  margin: 0.06
});
```

من قيم `transition` المتاحة: `slide` و`fade` و`convex` و`concave` و`zoom` و`none`.

## 5. ما الذي أنصحك باستخدامه لعرض الذكاء الاصطناعي؟

- شريحة المقدمة: صورة خلفية كبيرة مع عنوان واضح.
    
- شرح المفاهيم: صورة على اليسار ونص على اليمين.
    
- المقارنة بين التقنيات: ثلاثة أعمدة باستخدام Grid.
    
- شرح مراحل العمل: ظهور تدريجي باستخدام `fragment`.
    
- الخاتمة: خلفية داكنة مع أيقونات Font Awesome ورسالة قصيرة.
    

يمكنك دراسة أمثلة التصميم والانتقالات في [موقع Reveal.js الرسمي](https://revealjs.com/?utm_source=chatgpt.com).