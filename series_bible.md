# المس نقيّة — بايبل الإنتاج (Higgsfield / Seedance 2.0)

مسلسل اجتماعي أردني بطابع كوميدي ساخر — 10 حلقات × ~60 ثانية.
المصدر: `source/series.pdf` (النص الكامل مستخرج في `source/series.txt`).

---

## 1. الإعدادات الثابتة

| البند | القيمة |
|---|---|
| المنصة الأساسية | Instagram Reels — **9:16** (1080×1920) |
| يوتيوب | Shorts بنفس 9:16؛ نسخة 16:9 لاحقًا بإعادة تأطير |
| الموديل | Seedance 2.0 (image-to-video / reference-to-video) على Higgsfield |
| مدة الكليب | **10 ثواني** (المشهد 20 ث = كليبين). حد Seedance الأقصى 15 ث |
| الصوت | الحوار باللهجة الأردنية داخل قسم Audio. إذا طلع النطق ضعيف → نولّد الصوت منفصل (voice clone) + lip-sync |
| النصوص العربية على الشاشة | (لافتة «الصف الثاني ب»، «شوهد»، الشهادة) **تنضاف بالمونتاج** — الموديلات بتكتب عربي غلط |

## 2. الستايل البصري (يتكرر في كل برومبت)

**EN:** Warm naturalistic realism, contemporary Jordanian public girls' school. Soft daylight through tall metal-frame windows, cream-painted walls, dark green chalkboards, worn wooden desks with metal legs, grey terrazzo floor. 35mm lens, shallow depth of field, gentle film grain, warm neutral grade. Light comedic tone, grounded performances.

**ZH:** 温暖自然写实风格，当代约旦公立女校。高大金属框窗户透入柔和日光，奶油色墙面，深绿色黑板，磨旧木质课桌配金属桌腿，灰色水磨石地面。35mm镜头，浅景深，细腻胶片颗粒，暖中性调色。轻喜剧基调，表演克制真实。

## 3. الشخصيات — مراجع الصور

> قاعدة Seedance: ما في وصف للعمر أبدًا (ولا girl / child / young). الوصف بالملابس والدور فقط، والصورة المرجعية بتحدد الشكل.

| # | الملف | الشخصية | الوصف الثابت (EN) |
|---|---|---|---|
| image_1 | `episodes/ep01/higgsfield/pictures_v2/12_naqiya_SHEET.png` | المس نقيّة | Teacher Naqiya: very short, stout woman with a round full face and very thick dark eyebrows; cream hijab with burgundy roses and a burgundy patterned border, one pearl pin under the chin; long dark teal-navy jilbab with covered buttons and embroidered cuffs; black shoes; a sly, smug look |
| image_2 | `episodes/ep01/higgsfield/pictures_v2/06_alia_SHEET.png` | المس عالية | Teacher Alia: tall, slim woman; large plain beige hijab covering all of her hair; long navy button-front jilbab; small mole below the lower lip; brown flat shoes |
| image_3 | `episodes/ep01/higgsfield/pictures_v2/09_nouran_SHEET.png` | نوران (الحلقات 1–6) | Nouran: small figure with a short dark-brown bob and straight bangs to the eyebrows; plain royal-blue school dress with a navy-edged rounded collar, two navy ribbon ties and navy buttons, no belt; white tights; white sneakers |
| image_4 | `references/04_nouran_adult.png` | نوران الكبيرة (7–10) | Nouran: woman in a taupe wrapped hijab, navy tailored blazer and wide trousers, cream silk blouse, gold watch |

**شخصيات لسا بدها صور مرجعية (نولّدها قبل الحلقات المعنية):**
- بنت نقيّة (الحلقات 8–9) — character sheet بنفس ستايل الصور الأربعة.
- نوران بعمر التوجيهي (الحلقة 7) — نسخة من image_4 بملابس بيت كاجوال بدون بليزر.
- معلّمة الإنجليزي (الحلقة 4)، زميلات الصف (سارة، ليان، مريم) — كومبارس، بنوصفهم بالملابس فقط.

## 4. الأماكن (صور مرجعية مقترحة — نولّدها مرة وحدة ونعيد استخدامها)

| ID | المكان | الحلقات |
|---|---|---|
| LOC_A | صف الصف الأول (صف عالية) | 1 |
| LOC_B | صف الصف الثاني ب (صف نقيّة) | 2–6 |
| LOC_C | ممرّ المدرسة: بابين متجاورين + درج بكل طرف | 1، 4 |
| LOC_D | غرفة المعلّمات | 2، 8 |
| LOC_E | ساحة المدرسة والطابور الصباحي | 5 |
| LOC_F | بيت عالية: صالة + مطبخ | 3، 7، 8، 10 |
| LOC_G | بيت نقيّة | 9 |
| LOC_H | حفل تخرّج جامعي | 8 |
| LOC_I | مكتب شركة هندسية | 8، 9 |

## 5. تفكيك الحلقات إلى كليبات

كل مشهد 20 ث = كليبين × 10 ث (الحلقة 10: مشهدين × 30 ث = 3 كليبات لكل مشهد).

| الحلقة | العنوان | المشاهد | الكليبات |
|---|---|---|---|
| 1 | الباب اللي جنبك | آخر يوم بالصف الأول · معلّمة الصف الثاني · أول يوم بالصف الثاني | 6 |
| 2 | أنا إلي نظرة | حصّة العربي · غرفة المعلّمات · الترويحة | 6 |
| 3 | كتاب الرياضيات | يوم عادي · الكتاب كامل · اكتشاف المصيبة | 6 |
| 4 | أربعة ونص | امتحان الإملاء · اللفّة الطويلة · عند ماما | 6 |
| 5 | أوّل الطابور | السباق الصباحي · مشاكل الصفّة · القرار الجديد | 6 |
| 6 | أربع أوائل | آخر يوم بالصف الثاني · إعلان الأوائل · عند باب الصف | 6 |
| 7 | أربعة وتسعين | بعد عشر سنوات · مكالمة نقيّة · الأيام جاي وبنشوف | 6 |
| 8 | ستّ عالية! | يوم التخرّج · بنت نقيّة · أول وظيفة | 6 |
| 9 | نفس التخصّص | ببيت نقيّة · المفاجأة · طلب المساعدة | 6 |
| 10 | واحد واصل | قبل العيد بيوم · المدير الواصل | 6 |
| | | **المجموع** | **60 كليب** |

## 6. خطوات الإنتاج لكل كليب

1. **فريم البداية:** نولّد صورة بالـ image prompt + الصور المرجعية للشخصيات (9:16).
2. **التحريك:** Seedance 2.0 بالفريم + برومبت EN (أو ZH إذا EN ما زبط).
3. **مراجعة:** ثبات الوجوه، الملابس، اتجاه الحركة، نطق الحوار.
4. **المونتاج:** وصل الكليبات، النصوص العربية، الموسيقى، الترجمة.

## 7. ملاحظات إخراج متكررة

- **«الباب اللي جنبك»** هو الموتيف البصري للمسلسل: بابين متجاورين بالممرّ. نصوّره دائمًا من نفس الزاوية (wide، الكاميرا بنص الممر، باب نقيّة يسار وباب عالية يمين) عشان الجمهور يحفظه.
- **نقيّة** بتتصوّر غالبًا من زاوية منخفضة شوي ونظرتها جانبية. **عالية** eye-level ودافية.
- **نوران الصغيرة** الكاميرا بمستوى عيونها لما تكون مع الكبار.
- **الكوميديا** من التوقيت: نخلّي نص ثانية صمت بعد punchline قبل القطع.
