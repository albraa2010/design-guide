# دليل التصميم — مشاريع وصفحات وفيديوهات براء

مستخرج من ٩ أدوات مفتوحة المصدر (تويتة Diko، ١ يناير ٢٠٢٧)، ومطبَّق فعليًا على صفحتين: `english-exam` و `booklet3d`.

## ١) الأدوات التسعة

| # | الأداة | اللينك | وظيفتها | ينفع في صفحة ساكنة خفيفة؟ |
|---|--------|--------|---------|---------------------------|
| 1 | UI/UX Pro Max | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | مهارة تصميم للوكيل: قواعد UX، باليتات، خطوط، RTL | نعم — قواعد بس، مفيش كود |
| 2 | Awesome DESIGN.md | https://github.com/VoltAgent/awesome-design-md | ملفات DESIGN.md لأنظمة تصميم شركات كبيرة | نعم — ملف مرجعي |
| 3 | Impeccable | https://github.com/pbakaus/impeccable | مفردات نقد وتقييم للواجهة | نعم — قواعد نقد |
| 4 | Hallmark | https://github.com/nutlope/hallmark | بوابات جودة ضد «شكل الذكاء الاصطناعي» | نعم — قواعد صارمة |
| 5 | Open Design | https://github.com/nexu-io/open-design | كانفاس تصميم بالذكاء الاصطناعي (تطبيق) | لا — أداة منفصلة |
| 6 | React Bits | https://github.com/davidhdev/react-bits | كومبوننتس حركة وتفاعل | لا — محتاج React |
| 7 | Motion | https://github.com/motiondivision/motion | محرك أنيميشن فيزيائي | لا — مكتبة خارجية |
| 8 | React Three Fiber | https://github.com/pmndrs/react-three-fiber | 3D داخل React | لا — محتاج React |
| 9 | Chrome DevTools MCP | https://github.com/ChromeDevTools/chrome-devtools-mcp | فحص الصفحة وهي شغالة في متصفح حقيقي | نعم — للفحص قبل النشر |

## ٢) اللي بنستخدمه من هنا ورايح

- **Hallmark** — بوابات الجودة (الأساس اللي بنقيس عليه أي صفحة).
- **UI/UX Pro Max** — قواعد التخطيط والطباعة و RTL.
- **Chrome DevTools MCP** — الفحص البصري والوظيفي على المتصفح قبل كل نشر (بديلنا: فحص بلقطات حقيقية).
- **Impeccable** — مراجعة نقدية بعد التنفيذ.
- **Unslop Anything** — كاشف شكل الـ AI على HTML/CSS عادي.
- **Taste Skill** — اتجاه فني وذوق قبل ما نبدأ.
- **Make Interfaces Feel Better** — تفاصيل الإحساس (hover، ظلال، مساحات لمس).
- **Lucide** (SVG inline) و **Uiverse** (CSS جاهز) — أيقونات وعناصر من غير مكتبة.
- **GSAP / Remotion / HyperFrames** — مراجع الحركة للفيديوهات (تفاصيلهم في القسم ٨).

React Bits و Motion و React Three Fiber متستخدمينش، لأن صفحاته ملف واحد بدون React وبدون مكتبات خارجية (نت ضعيف). مبادئ Motion (الحركة الفيزيائية) بتتنفذ بـ CSS/JS خفيف.

## ٣) القواعد

1. **ممنوع** تدرجات بنفسجي→أزرق أو بنفسجي→وردي أو سماوي على خلفية غامقة، وممنوع نص بتدرج لوني.
2. **ممنوع** `#000` و `#fff` كألوان: كل محايد يميل لهوى الصفحة شوية.
3. تباين كافٍ، `focus-visible` واضح لكل عنصر بيتفاعل، واحترام `prefers-reduced-motion`.
4. اللون المميز (accent) ميعديش ~٥٪ من الشاشة؛ الباقي محايد.
5. ممنوع: سطر صغير فوق كل عنوان، تسميات CAPS متباعدة، كلمة واحدة ملوّنة في العنوان، فورم اشتراك في آخر كل صفحة.
6. سلّم طباعي واضح (عنوان / نص / تسمية)، سطر عربي ١.٧–١.٨، والنص الإنجليزي بخط سيريف مقروء.
7. **RTL أولًا**: خصائص منطقية (`inset-inline`, `padding-inline`)، وعزل الأرقام بـ `unicode-bidi:isolate` عشان «٣٥ / ٨٩» تظهر صح.
8. نص مرن: مفيش قطع، الأزرار ≥ ٤٤px، والتسمية الطويلة تتلف سطرين من غير ما تكسر الشكل.
9. حركة: ١٨٠–٤٠٠ms، تباطؤ طبيعي، دخول متدرج للعناصر، ومفيش حركة لما الجهاز يطلب تقليلها.
10. **الشكل أهم من سرعة الفتح** (قاعدة براء، ١ يناير ٢٠٢٧): مسموح React والمكتبات والخطوط لو هتحسّن الشكل فعلاً. الحجم يفضل معقول ومش مبالغ فيه، لكنه مش على حساب الجمال. الافتراض إننا نبدأ بالحل الأخف، ونطلع لمكتبة/React لما تستاهل الفرق.
11. أي تغيير مي كسربش وظيفة موجودة: كل حاجة تتجرب قبل النشر، والقديم يفضل شغال زي الأول.
12. مفيش أي أثر لـ Instinct ولا تسجيل دخول في أي صفحة.

## ٤) إيه يتطبق على إيه

**الصفحات:** القواعد ١–١٢ كلها + فحص قبل النشر: كل زرار/حالة (صح، غلط، نتيجة، إعادة) + الوضع الفاتح والغامق + موبايل ٣٩٠px. الصفحة تبدأ خفيفة (ملف واحد)، ولو الشكل محتاج React أو مكتبة نستخدمها.

**الفيديوهات:** من نفس المنطق — باليتة واحدة ثابتة، تدرج هرمي واضح، إيقاع حركة متسق (نفس مدة الانتقالات في الفيديو)، ممنوع تدرجات بنفسجية أو نص بتدرج، عنوان الثمنيل بنص واضح مش مبهرج، والنص العربي RTL. شاشة واحدة = فكرة واحدة، من غير حشو.

## ٥) تشيك ليست قبل أي نشر

- [ ] الصفحة شغالة من أولها لآخرها في متصفح حقيقي (مش بس في الكود).
- [ ] فاتح + غامق + موبايل.
- [ ] مفيش طلبات شبكة خارجية.
- [ ] الحجم معقول، ومفيش مكتبة ضخمة اتضافت من غير داعي.
- [ ] لقطة قبل/بعد محفوظة.

## ٦) مراجع إضافية — قائمة ١ (٨ مكتبات)

المفتاح: ✅ ينفع في صفحة ساكنة · ❌ محتاج React · 🎬 فيديو · 📐 مهارة قواعد · ⚠️ ينفع بـ CDN بس

| # | الاسم | اللينك | وظيفتها | التصنيف |
|---|-------|--------|---------|---------|
| 1 | Recordmee | https://recordmee.com | كود Next.js + Tailwind + prompt + design.md لأي تصميم | ❌ (ناخد منه design.md والفكرة) |
| 2 | Recordmee animated charts | https://design.recordmee.com | تشارتس متحركة بنفس النظام | ❌ |
| 3 | Lounchpad | https://lounchpad.com | بيحوّل على recordmee.com (نفس العائلة) | ❌ |
| 4 | BeUI | https://beui.dev | كومبوننتس متحركة (Framer Motion + Tailwind) | ❌ |
| 5 | COSS UI | https://coss.com/ui | مكتبة كومبوننتس React من فريق Cal.com | ❌ |
| 6 | Magic UI | https://magicui.design | كومبوننتس متحركة copy-paste | ❌ |
| 7 | React Bits | https://reactbits.dev | أكبر مكتبة حركة وتفاعل | ❌ |
| 8 | Rolldot | https://github.com/rolldot/rolldot | كومبوننتس Remotion + قوالب فيديو | 🎬 |

> ملاحظة: اللينك المكتوب في القايمة «recodmee.com» مش شغال؛ الصح recordmee.com (وبيشتغل عليه design.recordmee.com كمان).

## ٧) مراجع إضافية — قائمة ٢ (٢٠ أداة)

| # | الاسم | اللينك | وظيفتها | التصنيف |
|---|-------|--------|---------|---------|
| 1 | Taste Skill | https://github.com/Leonxlnx/taste-skill | مهارة ذوق واتجاه فني للوكيل | 📐 |
| 2 | Impeccable | https://github.com/pbakaus/impeccable | مفردات نقد وتقييم الواجهة | 📐 |
| 3 | Unslop Anything | https://github.com/erkamyaman/unslop-anything | يلاقي ويصلح شكل الـ AI، وبيشتغل على HTML/CSS عادي | 📐 ✅ |
| 4 | Astryx | https://github.com/meta/astryx | نظام تصميم من ميتا (React 19 + StyleX، بيتا) | ❌ |
| 5 | shadcn/ui | https://ui.shadcn.com | كومبوننتس React | ❌ |
| 6 | Lucide | https://lucide.dev | أيقونات SVG | ✅ (SVG inline) |
| 7 | Uiverse Galaxy | https://uiverse.io | عناصر CSS/HTML جاهزة | ✅ (CSS) |
| 8 | NumberFlow | https://number-flow.barvian.me | أرقام متحركة (React/Vue/Svelte/JS) | ⚠️ |
| 9 | Motion | https://motion.dev | أنيميشن، فيه نسخة JS عادية | ⚠️ |
| 10 | Embla Carousel | https://www.embla-carousel.com | سلايدر JS خفيف | ⚠️ |
| 11 | Make Interfaces Feel Better | https://github.com/jakubkrehel/make-interfaces-feel-better | تفاصيل الإحساس: hover، حدود متداخلة، ظلال، مساحات لمس | 📐 ✅ |
| 12 | GSAP Skills | https://github.com/greensock/gsap-skills | مهارات GSAP الرسمية للوكيل | 🎬 (+ CDN للصفحات) |
| 13 | React Bits | https://reactbits.dev | حركة وتفاعل | ❌ (مكرر مع قائمة ١) |
| 14 | Three.js | https://threejs.org | 3D في المتصفح | ⚠️ (تقيل ~600KB) |
| 15 | React Three Fiber | https://github.com/pmndrs/react-three-fiber | 3D جوه React | ❌ |
| 16 | Claude Code Game Studios | https://github.com/Donchitos/Claude-Code-Game-Studios | إعداد Claude Code لصناعة ألعاب (٤٩ وكيل) | ❌ مش للويب |
| 17 | OpenMontage | https://openmontage.com | «Git للمونتاج» تتبّع نسخ الفيديو | 🎬 |
| 18 | Remotion Skills | https://github.com/remotion-dev/skills | فيديو بالكود (Remotion) | 🎬 |
| 19 | HyperFrames | https://hyperframes.studio | محرر فيديو AI | 🎬 |
| 20 | Playwright | https://playwright.dev | فحص الصفحة وتشغيل المتصفح آليًا | 🔍 للفحص قبل النشر |

## ٨) الفيديوهات: مراجع الحركة

للفيديوهات هنستخدم **GSAP** و **Remotion** و **HyperFrames** كمراجع حركة أساسية، ومعاهم **Rolldot** (قوالب Remotion) و **OpenMontage** (تتبّع نسخ المونتاج).

اللي بيتنقل من المراجع دي للصفحات الساكنة: **مبادئ الحركة** بس (التوقيت، الـ easing، دخول العناصر، الإيقاع)، مش المكتبة نفسها. أي مكتبة React بتتقرا كمرجع أفكار، والتنفيذ يفضل CSS/JS خفيف.

## ٩) تصنيف سريع عند أي أداة جديدة

- **صفحة ساكنة:** مهارة قواعد، SVG، CSS، أو CDN خفيف — البداية الافتراضية.
- **React:** مسموح لو هيحسّن الشكل فعلاً (كومبوننت جاهز نستخدمه زي ما هو، أو نبني بـ React من الأول).
- **فيديو:** يروح لمراجع الحركة (GSAP / Remotion / HyperFrames).
- **فحص:** Playwright أو لقطات حقيقية قبل النشر.

## ١٠) ألعاب المتصفح

بنعمل ألعاب ويب بسيطة تشتغل على الموبايل واللابتوب (لمس + كيبورد + ماوس)، بـ HTML/JS عادي أو React، وأي أفكتات حركة من GSAP / Remotion (أو مبادئهم) لو حسّنت اللعبة.

قواعد اللعبة:
- تشتغل على شاشة موبايل ٣٩٠px وعلى اللابتوب من غير ما تبوظ.
- تحكم واضح: لمس + كيبورد، وأزرار ≥ ٤٤px.
- مفيش اعتماد على نت قوي: الأصل إن اللعبة تفتح وتشتغل بسرعة، والأصول الثقيلة تتحمّل بعد بدء اللعب.
- الشكل والحركة أهم من الحجم (نفس القاعدة ١٠).
