# صفحات رَمز للمتاجر

ثلاث صفحات (عربي + إنجليزي بنفس الصفحة) بنفس شكل التطبيق:

| الملف | شو هو | وين ينحط رابطه |
|---|---|---|
| `privacy.html` | سياسة الخصوصية | Google Play: App content ← Privacy policy · App Store Connect: App Privacy ← Privacy Policy URL (إجباري بالمتجرين) |
| `support.html` | الدعم والتواصل + أسئلة شائعة | App Store Connect: Support URL (إجباري عند أبل) · Google Play: Store settings ← Website (اختياري) |
| `index.html` | صفحة تعريف بالتطبيق | App Store Connect: Marketing URL (اختياري) |

ما في صفحة حذف حساب، لأن التطبيق ما فيه حسابات.

## اسم المطوّر والبريد
- Google Play: Alhasan labs · App Store: Alhasan farag
- البريد: Alhasanfarg3@gmail.com

## الروابط الجاهزة على Claude
نسخة منشورة من صفحتي الخصوصية والدعم (خاصة لحد ما تشاركها للعامة من زر Share على كل صفحة):
- الخصوصية: https://claude.ai/artifact/HreVQ5whnzzVXd2sytMPna
- الدعم: https://claude.ai/artifact/9mQZSu7aRzJw8khjtnBKn7

هاي النسخ ملف واحد لكل صفحة (`_tools/build_artifacts.py` بيبنيها من نفس الملفات)، وبتحمّل الخط من Google Fonts.

## النشر على GitHub Pages (مجاني)
1. اعمل مستودع جديد **عام** على GitHub، مثلًا `ramz`.
2. ارفع كل محتويات هذا المجلد (مع مجلد `fonts` وملف `.nojekyll`). مجلد `_tools` مش ضروري.
3. Settings ← Pages ← Source: Deploy from a branch ← `main` و `/ (root)` ← Save.
4. بعد دقيقة بتصير الروابط:
   `https://اسمك.github.io/ramz/privacy.html` و `.../support.html`

---

## نموذج Google Play: Data safety
الجواب مبني على الكود: التطبيق نفسه ما بيرسل إشي، بس على أندرويد مكتبة ML Kit من Google (اللي بتقرأ الرمز) بترسل لGoogle بيانات تشخيص واستخدام حسب صفحة Google:
https://developers.google.com/ml-kit/android-data-disclosure

- هل التطبيق بيجمع أو بيشارك بيانات؟ **نعم**
- هل كل البيانات مشفّرة أثناء النقل؟ **نعم**
- هل في طريقة يطلب فيها المستخدم حذف بياناته؟ **لا** (ما في حسابات، والسجل أصلًا على الجهاز)
- أنواع البيانات:
  - **App info and performance ← Diagnostics**: Collected نعم · Shared لا · Ephemeral لا · Required (ما بيقدر يطفيها) · Purpose: Analytics
  - **Device or other IDs**: نفس الأجوبة اللي فوق
- ما تعلّم الصور ولا الكاميرا ولا السجل: ما بتطلع من الجهاز.

## نموذج Apple: App Privacy
- Do you or your third-party partners collect data from this app? **No, we do not collect data from this app**
- النتيجة على المتجر: **Data Not Collected**
- السبب: على iOS قراءة الرمز بأدوات Apple نفسها، وما في مكتبة بتبعت بيانات.

## أسئلة ثانية بتطلع بالمتجرين
- Ads: **لا**
- App access (Google): كل الميزات شغالة بدون تسجيل دخول.
- Tracking (Apple): **لا**

## بعد إضافة رَمز برو (١٧ ديسمبر ٢٠٢٦)
- صفحة جديدة `terms.html` (شروط الاستخدام + شروط الاشتراك والتجديد التلقائي). على أندرويد التطبيق بيفتحها من شاشة الاشتراك؛ على الآيفون بيفتح اتفاقية Apple القياسية (EULA).
- `privacy.html` فيها قسم جديد رقم ٦ عن الاشتراك: الشراء عند Apple/Google، وإحنا ما بنستلم بيانات دفع، والتطبيق بيحفظ حالة الاشتراك على الجهاز بس.
- **Apple App Privacy:** بيضل **Data Not Collected**. الشراء بيصير بـ StoreKit عند Apple وما في إشي بيوصلنا.
- **Google Play Data safety:** حسب قراءتنا ما في تغيير، لأن الشراء بيصير عن طريق Google Play نفسه وما في سيرفر عنا بيستلم سجل المشتريات. ما لقيت نص صريح من Google عن مكتبة Play Billing لحالها، فهاي قراءة مش تأكيد.
- App Store Connect ← صفحة التطبيق ← App Information: ممكن تحط رابط الشروط بخانة "License Agreement" إذا بدك بدل اتفاقية Apple القياسية.
