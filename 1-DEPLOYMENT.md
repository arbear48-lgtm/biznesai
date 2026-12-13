# توثيق النشر والنسخ الاحتياطي — biznesai / لقطة

آخر تحديث: 13 ديسمبر 2026

الملف ده مرجع لأي حد يفتح الريبو بعد شهور: فيه النسختين المنشورتين، قاعدة التزامن بينهم، مكان النسخ
المستقلة، وخطوات الاستعادة واختبارها.

---

## 1. النسختان المنشورتان

| النسخة | الرابط | الاستضافة | المصدر |
|---|---|---|---|
| النسخة الرئيسية | https://biznesai.pages.dev | Cloudflare Pages | النشر المباشر على كلاودفلير |
| النسخة الاحتياطية العامة | https://arbear48-lgtm.github.io/biznesai | GitHub Pages | ريبو `arbear48-lgtm/biznesai` (public) |

الريبو: https://github.com/arbear48-lgtm/biznesai

- صفحة الخدمة المدفوعة (فيديوهات إعلانية): `/videos` — الملف `videos.html` في جذر الريبو.
- صفحة الخدمة بتحمّل صورها وفيديوهاتها بمسارات نسبية: `la2ta-media/...` و`la2ta-media/thumbs/...`.
  أي نقل لملف من مكانه بيكسر الصفحة، فالبنية لازم تفضل زي ما هي.
- الريبو فيه كل حاجة الصفحة محتاجاها: `videos.html` + 22 صورة في `la2ta-media/thumbs/` + 26 فيديو في `la2ta-media/`
  (22 منهم مستخدمين في صفحة الخدمة، و4 في صفحات الكتالوج).

---

## 2. قاعدة التزامن (قاعدة صارمة)

> ممنوع تغيير محتوى نسخة من غير تحديث النسخة التانية، والتحقق إن الاتنين متطابقين.
> الشغل ما بيتعدّش خلص قبل ما البصمة (md5) تتطابق.

الخطوة العملية بعد أي تعديل:

1. عدّل الملف في مكان واحد (الريبو أو كلاودفلير).
2. ارفع نفس التعديل للنسخة التانية (نفس الملف، نفس المسار).
3. قارن البصمة بين النسختين. لازم تتطابق حرف بحرف:

```bash
# بصمة الملف على كلاودفلير
curl -sS https://biznesai.pages.dev/videos | md5sum

# بصمة نفس الملف في الريبو
curl -sS https://raw.githubusercontent.com/arbear48-lgtm/biznesai/main/videos.html | md5sum
```

الرقمين لازم يطلعوا نفس القيمة. لو مختلفين، التعديل لسه ماوصلش للنسخة التانية (أو انتظار بناء
GitHub Pages لسه شغال — خد دقيقة وجرب تاني).

4. للملفات الكبيرة (فيديوهات/صور) قارن الحجم والبصمة:

```bash
curl -sS -o /tmp/a.mp4 https://biznesai.pages.dev/la2ta-media/5-la2ta-winterbundle-ad.mp4
curl -sS -o /tmp/b.mp4 https://raw.githubusercontent.com/arbear48-lgtm/biznesai/main/la2ta-media/5-la2ta-winterbundle-ad.mp4
md5sum /tmp/a.mp4 /tmp/b.mp4
```

5. بعد التطابق، اتأكد إن كل مسار في الصفحة بيرجع 200 على النسختين (الصور والفيديوهات).

مثال بصمة مرجعية وقت كتابة الملف: `videos.html` على كلاودفلير وفي الريبو =
`26d7374d39bb19779c6cd44bcea594f5`.

---

## 3. النسختان المستقلتان (خارج الريبو وخارج كلاودفلير)

### أ) فولدر درايف

- الاسم: `biznesai backup 2026-12-13`
- الرابط: https://drive.google.com/drive/folders/1UdSyZXjcpf37lbiKGVRnmP9DsFWoOrc-
- المحتوى: 7 أجزاء `biznesai-backup-part-00` … `part-06` (كل جزء 20 ميجا ما عدا الأخير 8.4 ميجا)
  + ملف `README-restore.txt` فيه أمر التجميع والبصمة.

### ب) الأرشيف المحلي

- الاسم: `biznesai-full-site-backup-2026-12-13.tar.gz` (123 ميجا)
- جواه: `videos.html`، الـ22 صورة، الـ26 فيديو، `index.html`، `index-old.html`، `catalog.html`،
  `catalog-v1.html`، `catalog-v3.html`، و`MANIFEST.md` فيه بصمة SHA-256 لكل ملف + خطوات الاستعادة.
- بصمة الأرشيف كامل (SHA-256):
  `e801f8f9fb6a09676bf1195805658c7d5840b40d7191e4578d7ae15baa69730d`

النسختين مستقلتين عن بعض وعن الريبو. لو الريبو أو حساب كلاودفلير ضاع، الاستعادة بتتم من أي واحدة فيهم.

---

## 4. خطوات الاستعادة الكاملة

### من الأرشيف المحلي

```bash
# 1) تأكد إن الأرشيف سليم (البصمة لازم تطابق الرقم اللي فوق)
sha256sum biznesai-full-site-backup-2026-12-13.tar.gz

# 2) فك الأرشيف في فولدر فاضي
mkdir -p restore && tar xzf biznesai-full-site-backup-2026-12-13.tar.gz -C restore

# 3) اتأكد إن الملفات كلها موجودة
ls restore/videos.html
ls restore/la2ta-media/thumbs | wc -l    # المتوقع 22
ls restore/la2ta-media/*.mp4 | wc -l     # المتوقع 26

# 4) شغّل نسخة محلية واختبر الصفحة
cd restore && python3 -m http.server 8080
# افتح http://localhost:8080/videos وتأكد إن الصور والفيديوهات بتظهر
```

### من أجزاء درايف

```bash
# 1) نزّل الأجزاء السبعة من الفولدر في مكان واحد
# 2) جمّعهم في أرشيف واحد
cat biznesai-backup-part-* > biznesai-full-site-backup-2026-12-13.tar.gz

# 3) تأكد من البصمة قبل أي حاجة
sha256sum biznesai-full-site-backup-2026-12-13.tar.gz
# لازم تطلع: e801f8f9fb6a09676bf1195805658c7d5840b40d7191e4578d7ae15baa69730d

# 4) كمّل بنفس خطوات الأرشيف المحلي (فك + اختبار)
```

### إعادة النشر بعد الاستعادة

- كلاودفلير: ارفع محتوى الفولدر المستعاد كما هو (بنفس بنية المسارات) على مشروع Pages.
- GitHub: اعمل commit للملفات المستعادة على `main` في الريبو، وGitHub Pages هيبني النسخة الاحتياطية لوحده.

---

## 5. اختبار الاستعادة الدوري (شهريًا)

الهدف: التأكد إن النسخة الاحتياطية لسه بتشتغل فعلًا، من غير أي لمس للموقع المنشور.

1. اعمل فولدر فاضي جديد (مثلًا `~/restore-test-YYYY-MM`).
2. نزّل الأرشيف (أو أجزاء درايف وجمّعها) وتأكد من بصمة SHA-256.
3. فك الأرشيف جوه الفولدر الفاضي.
4. شغّل سيرفر محلي على بورت مختلف: `python3 -m http.server 8090` من جوه الفولدر.
5. افتح `http://localhost:8090/videos` وتأكد إن:
   - الصفحة بتفتح وفيها العروض والأسعار وزر واتساب.
   - الـ22 صورة (posters) ظاهرة.
   - فيديو أو اتنين بيتشغلوا فعليًا لما تدوس عليهم.
6. قارن بصمة `videos.html` المستعاد بالبصمة المنشورة على كلاودفلير — لازم تتطابق.
7. سجّل نتيجة الاختبار (التاريخ / نجح أو فشل / أي ملاحظة) في آخر الملف ده أو في أي سجل متابعة.

قواعد مهمة للاختبار:
- ممنوع أي تعديل أو رفع على الموقع المنشور أو الريبو أثناء الاختبار.
- السيرفر المحلي على بورت مختلف، ومتقفلوش غير بعد ما تخلص.
- لو أي خطوة فشلت، النسخة الاحتياطية بتتعتبر غير موثوقة لحد ما تتعمل نسخة جديدة سليمة.

سجل الاختبارات:

| التاريخ | المصدر | النتيجة | ملاحظات |
|---|---|---|---|
| 2026-12-13 | الأرشيف المحلي + أجزاء درايف | ناجح | فك الأرشيف وتحقّق SHA-256، و22 صورة و26 فيديو و`videos.html` مطابق للمنشور |

---

## 6. ملاحظة عن خصوصية الريبو

GitHub Pages على الخطة المجانية بينشر من الريبوهات العامة بس. يعني طول ما الريبو `public`، النسخة
الاحتياطية على `arbear48-lgtm.github.io` شغالة. لو الريبو اتحوّل `private` على الخطة المجانية، النسخة
الاحتياطية دي بتقف.

عشان كده: **الريبو يفضل public**. مفيش أسرار ولا مفاتيح ولا كلمات مرور في الريبو ولا في تاريخه — المحتوى
كله صفحات تسويق ووسائط منشورة بالفعل على الموقع. لو احتاج الريبو يبقى private في المستقبل، لازم الأول:

1. تتأكد من إعدادات مشروع كلاودفلير إن مفيش ربط Git بالريبو ده (النسخة الرئيسية مش بتتبني منه).
2. تقبل إن نسخة `github.io` هتقف، أو تنقلها مكان تاني قبل التحويل.
3. أو ترقية الحساب لخطة مدفوعة (Pages بيشتغل من ريبوهات private عليها) وتعيد الاختبار بعد التحويل.

---

## English summary

- Main site: https://biznesai.pages.dev (Cloudflare Pages). Public mirror: https://arbear48-lgtm.github.io/biznesai
  (GitHub Pages, from the public repo `arbear48-lgtm/biznesai`).
- Rule: never change one copy without updating the other and proving they match. After any edit, compare the
  md5 of the file on Cloudflare with the same file in the repo; the work is not done until the two hashes match.
- Independent copies: Google Drive folder `biznesai backup 2026-12-13` (7 parts + `README-restore.txt`) and the
  local archive `biznesai-full-site-backup-2026-12-13.tar.gz` with `MANIFEST.md`. Archive SHA-256:
  `e801f8f9fb6a09676bf1195805658c7d5840b40d7191e4578d7ae15baa69730d`.
- Restore: join Drive parts with `cat`, check the SHA-256, extract into an empty folder, serve it locally and
  open `/videos`. Never restore straight over the live site.
- Monthly: repeat the restore into an empty folder on a spare port, check posters and videos play, compare the
  `videos.html` hash with the live one, and log the result. No changes to the published site during a test.
- GitHub Pages needs a public repo on the free plan, so the repo must stay public or the mirror goes down.
