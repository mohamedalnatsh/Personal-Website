# قالب موقع شخصي

<div dir="ltr">

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![Font Awesome](https://img.shields.io/badge/Font%20Awesome-528DD7?style=flat-square&logo=fontawesome&logoColor=white) ![Live Demo](https://img.shields.io/badge/Live%20Demo-2F855A?style=flat-square&logo=githubpages&logoColor=white)

</div>

🌐 [English](README.md)

قالب موقع شخصي ثابت: واجهة بداية، قسم عنّي، خدمات، خبرات، ونموذج تواصل، بـ HTML وCSS فقط.

**[افتح النسخة الحية](https://mohamedalnatsh.github.io/Personal-Website/)**

---

## نظرة عامة

موقع شخصي في صفحة واحدة يمكنك تعبئته بنفسك. يبدأ بصورة ونص تعريفي، ثم قسم عنّي، وقائمة خدمات، وقسم خبرات، ونموذج تواصل، كل ذلك في `index.html` واحد وملف تنسيق واحد. النصوص المرفقة نص بديل (placeholder).

## المميزات

- **صفحة واحدة بأقسام**: عنّي، الخدمات، الخبرات، والتواصل، ولكل قسم مرساة (`#about` و`#services` و`#experiences` و`#contact`).
- **واجهة بصورة شخصية** بجانب النص التعريفي.
- **نموذج تواصل** بتنسيق جاهز لربطه بخلفية.
- **بلا مكتبات** إلا Font Awesome للأيقونات، وبلا خطوة بناء.

## التقنيات المستخدمة

| المجال | التقنيات |
| :--- | :--- |
| البنية | HTML5 |
| التنسيق | CSS3 |
| الأيقونات | Font Awesome 6 |
| الاستضافة | GitHub Pages |

## لقطات الشاشة

![الرئيسية](images/1.png)
![قسم عنّي](images/2png.png)

## التشغيل والإعداد

لا خطوة بناء ولا مكتبات. استنسخ المستودع:

```bash
git clone https://github.com/mohamedalnatsh/Personal-Website.git
cd Personal-Website
```

افتح `index.html` مباشرة، أو شغّل سيرفراً محلياً:

```bash
python -m http.server 8000
```

ثم افتح <http://localhost:8000>.

## التخصيص

- **النصوص**: الصفحة تأتي بنص بديل («I am Anderson Coper»)؛ استبدله في `index.html`.
- **الصور**: استبدل ملفات `images/` أو وجّه الترميز إلى صور جديدة.
- **الأقسام**: كل قسم `<section>` وله معرّفه. احذف ما لا تحتاجه وحدّث روابط التنقّل.
- **نموذج التواصل**: بلا خلفية؛ اضبط `action` على نقطة نهاية عندك أو خدمة نماذج.
- **الألوان والخطوط**: كلها في `style.css`، بلا إطار عمل يعقّد التعديل.

## هيكل المشروع

```text
Personal-Website/
├── index.html      # البداية وعنّي والخدمات والخبرات والتواصل
├── style.css
└── images/         # الصورة الشخصية ولقطات الأقسام
```

## المؤلف

**محمد عبد النبي (النتشة)**، مطوّر واجهات أمامية وبرمجيات.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- الموقع الشخصي: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- البريد: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## الترخيص

المستودع لا يحتوي على ملف ترخيص. راجع المؤلف قبل إعادة استخدام الكود.
