# Haneen's Claude Skills · مجموعة سكيلز Claude

مجموعة مختارة من سكيلز وإضافات **Claude Code** مفتوحة المصدر، للتصميم والفيديو والمحتوى والتسويق. كل وحدة جاية من مصدرها الأصلي، ومحتفظة برخصتها وحقوق أصحابها.

A curated set of open-source Claude Code skills and plugins. Each folder is an unmodified copy of the original project (one rename noted below) and keeps its own license. All credit goes to the original authors linked in the table.

---

## التثبيت

**محتاج:** [Claude Code](https://claude.com/claude-code) نسخة حديثة.

### أمر واحد لكل إضافة
من الـterminal:
```bash
claude plugin install taste-skill --marketplace haneenra/my-claude-skills
```
أو من جوّا Claude Code:
```text
/plugin install taste-skill --marketplace haneenra/my-claude-skills
```
بدّل `taste-skill` باسم الإضافة اللي بدك ياها من الجدول تحت. أول مرة، المتجر بينضاف لحاله.

### أو أضف المتجر مرة وحدة، واختار من القائمة
```text
/plugin marketplace add haneenra/my-claude-skills
/plugin
```

### أو السكيلز بس (بتشتغل كمان مع Codex و Cursor وغيرهم)
```bash
npx skills add haneenra/my-claude-skills
```
بيطلعلك قائمة، وبتختار منها.

---

## شو في جوّا

| الإضافة | شو بتعمل | المصدر الأصلي | الرخصة |
|---|---|---|---|
| `taste-skill` | تصميم مواقع وصفحات هبوط مميزة، باتجاه فني وفحص بالمتصفح، ونصوص بلغة بسيطة | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | MIT |
| `impeccable` | مراجعة ونقد التصميم وتلميعه، فيها 24 أمر، وبتكشف الشكل الجاهز تبع الـAI | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 |
| `playwright-cli` | Claude بيفتح موقعك بمتصفح حقيقي وبيجرّبه | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) | Apache-2.0 |
| `diagram-design` | مخططات مرتّبة بهوية براندك (بنية، flowchart، خط زمني، رحلة مستخدم، رسوم بيانية) | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | MIT |
| `logo-design` | تصميم شعار وهوية من البريف لملفات نهائية، ومعها مكتبة 1,400 شعار | [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) | MIT |
| `hyperframes` | فيديو من HTML: ريلز، وشروحات، وكابشنز، و450 قطعة جاهزة | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Apache-2.0 |
| `cinematic-skill` | وثائقي قصير بتعليق صوتي، مبني كله بالكود | [Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill) | MIT |
| `instagram-agent` | 13 سكيل لانستغرام: ريلز، وكابشن، وكاروسيل، وستوري، وبحث عن المحتوى الرائج | [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) | MIT |
| `agent-reach` | Claude بيقرأ YouTube و Reddit و GitHub و X والويب | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | MIT |
| `replica-skill` | 11 سكيل لبناء نسخة من أي تطبيق: تفكيك، وبناء، واختبار، وإطلاق | [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) | MIT |
| `agency-design`، `agency-marketing`، `agency-paid-media`، `agency-product`، `agency-sales` | وكلاء AI متخصصين: 10 و37 و7 و6 و9 | [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | MIT |
| `superpowers` | brainstorming، وخطط، وTDD، وdebugging منظم، وتأكد قبل «خلصت» | [obra/superpowers](https://github.com/obra/superpowers) | MIT |
| `seo-suite` | تحليل SEO كامل: 30 سكيل و20 وكيل | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | MIT |
| `marketing-skills` | 53 سكيل تسويق: copywriting، وCRO، وتسعير، وعروض، وإيميلات، وإعلانات | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | MIT |
| `paid-ads` | إعلانات مدفوعة على 12 منصة: فحص للقراءة بس، وأي تغيير بيطلع كمسودة | [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads) | MIT |
| `kw-design` | من Anthropic: نقد تصميم، وaccessibility، ونظام تصميم، وتسليم للمبرمج، ونصوص الواجهة | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Apache-2.0 |
| `kw-marketing` | من Anthropic: خطط حملات، ومحتوى، وسلاسل إيميلات، ومراجعة براند | [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | Apache-2.0 |

---

## قبل ما تثبّت

- **إضافات بتشتغل لحالها بكل جلسة:**
  - `impeccable` بتشغّل فحص بعد كل تعديل ملف.
  - `superpowers` بتحقن تعليمات ببداية كل جلسة.
  - `seo-suite` فيها فحص أمان قبل قراءة الملفات.
  لإيقاف أي وحدة: `claude plugin disable <الاسم>@haneen-skills`
- **إضافات بدها برامج إضافية:**
  - `playwright-cli` بدها `npm install -g @playwright/cli@latest`.
  - `agent-reach` بدها أداة Agent Reach، والخطوات بـ [09-agent-reach/install.md](09-agent-reach/install.md).
  - `cinematic-skill` بدها ffmpeg وحزم Python. السكيل نفسها بتساعدك تثبّتهم أول مرة.
- **ما تثبّت كل إشي مرة وحدة:** كل سكيل بتاخد مساحة من ذاكرة Claude بكل جلسة. ثبّت اللي بتحتاجه بس.
- **اقرأ قبل ما تثبّت:** هدول مشاريع ناس ثانيين. كل مجلد فيه `SOURCE.md` برابط المصدر ورقم النسخة.

## الرخص والحقوق

هاد الريبو ما بيعطي رخصة جديدة. كل مجلد محتفظ برخصته الأصلية (MIT أو Apache-2.0) وبحقوق أصحابه، وملف الرخصة موجود جوّا المجلد. التعديل الوحيد إنه اسم إضافة `claude-seo` صار `seo-suite`، لأن Claude Code ما بيسمح لمتاجر غير Anthropic تستعمل أسماء بتبلّش بـ `claude-`.

إذا كنت صاحب أي مشروع هون وبدك يتشال أو يتعدّل، افتح Issue.
