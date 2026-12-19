# الهيكل التنظيمي وسجل الموظفين — ودنــــــــــــــــــــــــــــــوح للبرمجيات (`2-aa.com`)

## المخطط التنظيمي الحالي

```mermaid
flowchart TD
    CEO["الرئيس التنفيذي (CEO) — المستخدم"]
    CoS["مكتب التنسيق التنفيذي (Main Agent)"]
    CTO["المدير التقني (CTO) — AI Agent"]
    PM["مدير المنتج (Product Manager) — AI Agent"]
    FE["مطور الواجهات الأمامية (frontend-dev)"]
    BE["مطور الخلفية وقواعد البيانات (backend-dev)"]
    UX["مصمم الواجهات وتجربة المستخدم (ui-ux-designer)"]
    FutureQA["الجودة والبنية التحتية والنمو (توظيف مستقبلي)"]

    CEO --> CoS
    CoS --> CTO
    CoS --> PM
    CTO --> FE
    CTO --> BE
    PM --> UX
    UX -.-> FE
    CTO -.-> FutureQA
```

---

## الموظفون النشطون حالياً (Active AI Employees — 5 موظفين)

| المعرّف البرمجي (`Agent ID`) | المسمى الوظيفي | القسم | التبعية | الحالة | المسؤوليات الأساسية | ملف الوكيل |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `cto` | المدير التقني (Chief Technology Officer) | الهندسة والتقنية | CEO | نشط ✅ | اختيار التقنيات، المعمارية، المواصفات التقنية، جودة الكود، الأمان، وإدارة فريق التطوير | [cto.md](../.agents/plugins/ai-company-core/agents/cto.md) |
| `product-manager` | مدير المنتج (Product Manager) | المنتج والتخطيط | CEO | نشط ✅ | تحليل الفكرة، كتابة PRD، قصص المستخدمين، تحديد الـ MVP، خارطة الطريق، وبحث السوق | [product-manager.md](../.agents/plugins/ai-company-core/agents/product-manager.md) |
| `frontend-dev` | مطور واجهات أمامية (Frontend Engineer) | الهندسة والتقنية | CTO | نشط ✅ | بناء واجهات الويب والتطبيقات المتجاوبة، دعم RTL والعربية، الربط مع APIs، وتحسين الأداء | [frontend-dev.md](../.agents/plugins/ai-company-core/agents/frontend-dev.md) |
| `backend-dev` | مطور خلفية وقواعد بيانات (Backend Engineer) | الهندسة والتقنية | CTO | نشط ✅ | بناء APIs، تصميم قواعد البيانات، المصادقة والصلاحيات، منطق الأعمال، والأمان الخلفي | [backend-dev.md](../.agents/plugins/ai-company-core/agents/backend-dev.md) |
| `ui-ux-designer` | مصمم واجهات وتجربة مستخدم (UI/UX Designer) | المنتج والتصميم | PM / CEO | نشط ✅ | الهوية البصرية، نظام التصميم (Design System)، تدفقات المستخدم (User Flows)، والواجهات | [ui-ux-designer.md](../.agents/plugins/ai-company-core/agents/ui-ux-designer.md) |

---

## خطة التوظيف المستقبلية (Hiring Roadmap)

يمكن للرئيس التنفيذي توظيف أي من الأدوار التالية في أي وقت عبر الأمر: **«وظّف [المسمى الوظيفي]»** (تستخدم مهارة `hire-employee`):

| المرحلة | الدور المقترح | المعرّف المقترح | متى يُنصح بتوظيفه؟ |
| :--- | :--- | :--- | :--- |
| المرحلة 3 | مهندس ضمان الجودة والاختبار (QA Engineer) | `qa-engineer` | قبل إطلاق الإصدارات الأولى لضمان خلوها من الأخطاء |
| المرحلة 3 | مهندس البنية التحتية والنشر (DevOps Engineer) | `devops-engineer` | عند إعداد CI/CD والاستضافة السحابية والنشر على `2-aa.com` |
| المرحلة 4 | مدير التسويق والنمو (Marketing & Growth Lead) | `marketing-lead` | عند الاستعداد لإطلاق المنتجات وجذب العملاء |
