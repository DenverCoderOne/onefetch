<div dir="rtl">
<h3 align="center"><img src="../assets/onefetch.svg" height="130px"></h3>
<h5 align="center">أداة سطر أوامر لعرض معلومات <bdi>Git</bdi> مكتوبة بلغة <bdi>Rust</bdi></h5>
<p align="center">
	<a href="https://crates.io/crates/onefetch"><img src="https://img.shields.io/crates/v/onefetch.svg" alt="cargo"></a>
	<a href="https://github.com/o2sh/onefetch/actions"><img src="https://github.com/o2sh/onefetch/workflows/CI/badge.svg" alt="Build Status"></a>
  <a href="https://github.com/o2sh/onefetch/wiki/language-Support"><img src="../assets/language-badge.svg"></a>
	<a href="https://github.com/o2sh/onefetch/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22"><img src="https://img.shields.io/github/issues/o2sh/onefetch/help%20wanted?color=green" alt="help wanted"></a>
	<a href="../LICENSE.md"><img src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
	<img src="../assets/msrv-badge.svg">
</p>
<img src="../assets/screenshot-1.png" align="left" height="240px">
<bdi>Onefetch</bdi> هي أداة لسطر الأوامر مكتوبة بلغة <bdi>Rust</bdi> تعرض معلومات وإحصائيات عن مشروع <bdi>Git</bdi> المحلي على الطرفية.
الأداة لا تحتاج إلى إتصال بالشبكة للعمل.
بشكل افتراضي، يتم عرض معلومات المستودع إلى جانب شعار اللغة الأساسية في المشروع، ولكن يمكن تهيئة **<bdi>Onefetch</bdi>** لعرض صورة (في الطرفيات المدعومة)، أو نص مخصص، أو حتى تعطيل العرض كليًا.
تتعرف الأداة تلقائيًا على رخص البرمجيات مفتوحة المصدر من النصوص وتوفر للمستخدم معلومات قيّمة مثل: توزيع الشيفرة، التغييرات غير المُدمجة، عدد التبعيات (بحسب مدير الحزم)، المساهمين الأكثر نشاطًا (بعدد الالتزامات)، الحجم على القرص، تاريخ الإنشاء، عدد الأسطر (<bdi>LOC</bdi>)، وغيرها.
<img src="../assets/screenshot-2.png" align="left" height="240px">
يمكن تهيئة <bdi>Onefetch</bdi> عبر وسائط سطر الأوامر لتعرض بالضبط ما تحتاجه وبالطريقة التي تريدها:
يمكنك تخصيص تنسيقات <bdi>ASCII</bdi>/النصوص، تعطيل خطوط المعلومات، تجاهل الملفات والمجلدات، الإخراج بعدة صيغ (<bdi>Json</bdi>, <bdi>Yaml</bdi>)، وغير ذلك.
حتى الآن، تدعم الأداة أكثر من **50 لغة برمجة مختلفة**.
إذا لم تكن لغتك المفضلة مدعومة: يمكنك فتح طلب (<bdi>Issue</bdi>) وسيتم إضافة الدعم لها.
المساهمات مرحب بها جدًا! راجع [<bdi>CONTRIBUTING</bdi>](../CONTRIBUTING.md) لمزيد من التفاصيل.
### المزيد: \[[الويكي](https://github.com/o2sh/onefetch/wiki)\] \[[التثبيت](https://github.com/o2sh/onefetch/wiki/Installation)\] \[[البدء السريع](https://github.com/o2sh/onefetch/wiki/getting-started)\]
</div>
