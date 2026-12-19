# المواصفة التقنية والمعمارية (Tech Spec) — المقر الافتراضي ثلاثي الأبعاد لشركة ودنوح للبرمجيات (`wadnouh-vr-hq`)

- **المسؤول:** المدير التقني (`cto`)
- **الحالة:** جاهز للاعتماد والتنفيذ الفوري (MVP — Phase 1)
- **مرجع المنتج:** [`prd.md`](./prd.md)
- **مرجع الهيكل التنظيمي:** [`org-chart.md`](../../company/org-chart.md)
- **النطاق المستهدف:** `2-aa.com` (https://2-aa.com)
- **تاريخ الإنشاء:** 2026-12-19

---

## 1. النظرة المعمارية العامة (Architecture Overview)

### 1.1 القرار المعماري الاستراتيجي: معمارية `Zero-Build Static Web3D`
بناءً على فحص بيئة التشغيل الحالية (نظام **Windows** مع **PowerShell 5.1 / .NET** وبدون تثبيت `Node.js` أو `Python`) ومتطلبات السرعة الفورية والنشر المباشر على `2-aa.com`، نعتمد معمارية **ويب ثلاثية الأبعاد ساكنة بلا خطوات بناء (`Zero-Build Static Web3D`)**:

1. **تشغيل فوري في كل البيئات بدون أخطاء:**
   - عبر خادم محلي مدمج بدون أي تثبيت خارجي (`start-vr-hq.ps1` باستخدام `.NET HttpListener` على `http://localhost:8765`).
   - أو بالنقر المزدوج المباشر على `src/index.html` عبر بروتوكول `file://` (بفضل تحميل Three.js والملفات المحلية بنمط `Classic Scripts` لتجنّب قيود `ES Modules CORS` على `file://`).
   - أو بالرفع المباشر لمجلد `src/` كما هو على استضافة النطاق الرسمي `2-aa.com` (Static Hosting / Cloudflare Pages / Nginx / Apache / GitHub Pages).
2. **هندسة ثلاثية الأبعاد إجرائية فائقة الخفة (`Procedural 3D Geometry`):**
   - بناء كامل المقر (الأقسام الأربعة، المكاتب، الأفاتارات الخمسة، منصات العملاء الأربع، والشاشات المضيئة) برمجياً عبر هندسة `Three.js` الأصلية وخامات `CanvasTexture` ديناميكية — بدون ملفات `.glb` ضخمة — لضمان زمن تحميل أولي أقل من `2 ثانية` ومعدل إطارات `50–60 FPS`.
3. **فصل واضح للمسؤوليات داخل فضاء أسماء واحد (`window.WadnouhHQ`):**
   - تقسيم نظيف إلى 4 وحدات جافاسكربت مترابطة عبر نمط **البيانات المركزية والأحداث (Central Store + Pub/Sub)** مما يجعل الترقية في المرحلة الثانية (Phase 2) لربط `Backend API` عملية سلسة باستبدال محوّل التخزين فقط في `data.js`.

### 1.2 المخطط المعماري العام (System Architecture)

```mermaid
flowchart TD
    subgraph ClientBrowser["متصفح المستخدم (Desktop / VR Headset / 2-aa.com)"]
        HTML["src/index.html + src/styles.css (RTL Glassmorphic HUD)"]
        CDN["Three.js r128 + OrbitControls (CDN Classic Scripts)"]
        APP["src/app.js (Bootstrap, Error/WebGL Guard, Wiring)"]
        DATA["src/data.js (State Store, LocalStorage, Seed Data, Pub/Sub)"]
        SCENE["src/scene.js (3D HQ World, Raycaster, CanvasTexture, 4 Camera/VR Modes)"]
        HUD["src/hud.js (Top Bar, Teleport Dock, Employee Card, Command Log, Service Modal)"]
    end

    subgraph Runtime["بيئة التشغيل والنشر"]
        PS["start-vr-hq.ps1 (PowerShell .NET HttpListener :8765)"]
        FILE["فتح مباشر file://index.html"]
        PROD["استضافة 2-aa.com (HTTPS Static Hosting)"]
    end

    subgraph Phase2["المرحلة الثانية (Phase 2 — مستقبلاً)"]
        API["Backend REST API + Database (backend-dev)"]
    end

    PS --> HTML
    FILE --> HTML
    PROD --> HTML
    CDN --> SCENE
    HTML --> APP
    APP --> DATA
    APP --> SCENE
    APP --> HUD
    DATA <-->|"حفظ/استرجاع wadnouh_vr_hq_state_v1"| LS["Browser LocalStorage"]
    DATA -->|"إشعارات التحديث الحية"| SCENE
    DATA -->|"تحديث الواجهة والعدّادات"| HUD
    SCENE -->|"Raycaster: اختيار موظف/منصة"| HUD
    HUD -->|"إصدار أمر / توجيه / تنقل / وضع VR"| APP
    DATA -.->|"Phase 2 Storage Adapter"| API
```

### 1.3 هيكل الملفات المعتمد (Repository File Structure)

```text
C:\Users\wadno\Desktop\new co\projects\wadnouh-vr-hq\
├── prd.md                  # وثيقة متطلبات المنتج (معتمدة)
├── design-system.md        # نظام التصميم والألوان الفضائية (ui-ux-designer)
├── tech-spec.md            # هذه الوثيقة (المعمارية التقنية)
├── tasks.md                # خطة التنفيذ التفصيلية للمطورين
├── start-vr-hq.ps1         # خادم محلي مدمج بدون Node/Python عبر .NET HttpListener
└── src/                    # مجلد التطبيق الجاهز للنشر المباشر على 2-aa.com
    ├── index.html          # هيكل الصفحة العربية (dir="rtl")، Canvas 3D، طبقات الـ HUD
    ├── styles.css          # تنسيقات Spatial HUD الزجاجية، RTL، مؤشر التصويب، وتجاوب الشاشات
    ├── data.js             # بيانات الموظفين والخدمات، الحالة الافتراضية، LocalStorage، وPub/Sub
    ├── scene.js            # المحرك ثلاثي الأبعاد، المقر، Raycaster، CanvasTexture، وأوضاع VR
    ├── hud.js              # منطق الواجهة الفضائية، البطاقات، النماذج، السجل، والتنبيهات
    └── app.js              # نقطة البداية، فحص WebGL/Three.js، ربط الوحدات واختصارات لوحة المفاتيح
```

---

## 2. الحزمة التقنية المقترحة (Recommended Tech Stack)

| الطبقة | التقنية المقترحة | سبب الاختيار |
| :--- | :--- | :--- |
| **المحرك ثلاثي الأبعاد والواقع الافتراضي (3D & WebXR)** | **Three.js `r128`** عبر CDN (`three.min.js` + `OrbitControls.js`) بنمط Classic Scripts | استقرار عالٍ، دعم كامل لـ `WebGLRenderer`, `WebXR`, `Raycaster`, `CanvasTexture`, `StereoCamera`، والعمل المباشر عبر `http://` و`file://` دون حاجة إلى Bundler أو ESM CORS. |
| **الواجهة الأمامية (Spatial HUD)** | **Vanilla HTML5 + CSS3 + ES6 JavaScript** (`dir="rtl"`) | صفر تبعيات ثقيلة، سرعة تحميل لحظية (`< 150 KB` للكود المحلي)، توافق 100% مع العربية، وتحكم دقيق في طبقات `Glassmorphism` فوق `WebGL Canvas`. |
| **الخطوط العربية (Typography)** | خط **Cairo** / **Tajawal** عبر Google Fonts مع خط احتياطي محلي (`Segoe UI`, `Tahoma`, `sans-serif`) | وضوح فائق للعناوين والبطاقات العربية داخل الـ HUD وعلى نسيج `CanvasTexture` ثلاثي الأبعاد، مع عدم تعطل العرض عند عدم توفر الإنترنت. |
| **طبقة البيانات (MVP — Phase 1)** | **Browser `LocalStorage`** عبر طبقة تجريد (`WadnouhHQ.Store`) | حفظ فوري وموثوق للأوامر، المهام، التوجيهات الجماعية، وطلبات العملاء دون خادم خلفي في المرحلة الأولى، مع قابلية استبدال سهلة بـ API لاحقاً. |
| **طبقة الخلفية (Phase 2 — مستقبلاً)** | **REST API + PostgreSQL / SQLite** (بإشراف `backend-dev`) | تزامن مركزي لبيانات المقر، صلاحيات الـ CEO، واستقبال طلبات عملاء `2-aa.com` بشكل حقيقي. |
| **خادم التشغيل المحلي (Local Dev Server)** | **Windows PowerShell 5.1 + `.NET HttpListener`** (`start-vr-hq.ps1`) | يعمل أصلياً على Windows بدون تثبيت `Node.js` أو `Python`، ويوفر بيئة `http://localhost:8765` (Secure Context) المثالية لاختبار WebXR وPointer Lock. |
| **الاستضافة والنشر (Deployment)** | **Static HTTPS Hosting** على نطاق `2-aa.com` (مثل Cloudflare Pages أو خادم الويب الحالي) | نشر مباشر بنسخ مجلد `src/` فقط، مع دعم HTTPS الإلزامي لعمل WebXR على نظارات VR مثل Meta Quest. |

### ترتيب تحميل السكربتات في `src/index.html`
```html
<!-- Three.js r128 Classic Scripts -->
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>

<!-- Wadnouh VR HQ Modules (Zero-Build Namespace: window.WadnouhHQ) -->
<script src="./data.js"></script>
<script src="./scene.js"></script>
<script src="./hud.js"></script>
<script src="./app.js"></script>
```
> **ملاحظة مرونة:** في `app.js` يتم فحص `window.THREE` ودعم `WebGL` قبل التهيئة؛ فإذا كان الجهاز بدون إنترنت (ولم يُحمَّل CDN) أو كان WebGL معطّلاً، تظهر شاشة عربية أنيقة تشرح السبب وتعرض زر إعادة المحاولة بدلاً من شاشة سوداء أو أخطاء Console.

---

## 3. نموذج البيانات والواجهات (Data Model, Spatial Design & APIs)

### 3.1 الخريطة المكانية والإحداثيات المعتمدة (Spatial Coordinate Map — Meters, Y-Up)

أبعاد قاعة المقر الداخلية: **عرض `32m` (`X: -16 → +16`) × عمق `26m` (`Z: -13 → +13`) × ارتفاع `7.5m` (`Y: 0 → 7.5`)**.

| القسم / العنصر | المعرّف (`zoneId` / `id`) | الإحداثيات المكانية `(x, y, z)` | نقطة الكاميرا المثالية (`camPos`) | نقطة النظر (`lookAt`) |
| :--- | :--- | :--- | :--- | :--- |
| **نظرة شاملة** | `overview` | مركز القاعة `(0, 0, 0)` | `(0, 14.5, 20.5)` | `(0, 1.2, -1.0)` |
| **1. الجناح التنفيذي (CEO Suite)** | `ceo-suite` | المنصة `(0, 0.25, -8.5)`، الشاشة الجدارية `(0, 3.2, -12.3)` | `(0, 3.8, -1.2)` | `(0, 2.3, -10.5)` |
| **2. الهندسة والتقنية (Engineering)** | `engineering` | الجناح الغربي `(-10.5, 0, 0)` | `(-2.5, 4.8, 6.5)` | `(-10.8, 1.5, 0.0)` |
| ↳ المدير التقني | `cto` | `(-11.2, 0, -4.4)` | التركيز التلقائي: `(-6.8, 2.6, -2.5)` | `(-11.2, 1.4, -4.4)` |
| ↳ مطور الواجهات | `frontend-dev` | `(-11.2, 0, 0.0)` | التركيز التلقائي: `(-6.8, 2.6, 1.4)` | `(-11.2, 1.4, 0.0)` |
| ↳ مطور الخلفية | `backend-dev` | `(-11.2, 0, 4.4)` | التركيز التلقائي: `(-6.8, 2.6, 5.8)` | `(-11.2, 1.4, 4.4)` |
| **3. المنتج والتصميم (Product & Design)** | `product-design` | الجناح الشرقي `(10.5, 0, 0)` | `(2.5, 4.8, 6.5)` | `(10.8, 1.5, 0.0)` |
| ↳ مدير المنتج | `product-manager` | `(11.0, 0, -2.8)` | التركيز التلقائي: `(6.6, 2.6, -1.2)` | `(11.0, 1.4, -2.8)` |
| ↳ مصمم UI/UX | `ui-ux-designer` | `(11.0, 0, 2.8)` | التركيز التلقائي: `(6.6, 2.6, 4.2)` | `(11.0, 1.4, 2.8)` |
| **4. قاعة العملاء والاستقبال (Client Showcase)** | `client-showcase` | الجناح الجنوبي `(0, 0, 8.8)` | `(0, 4.2, 1.5)` | `(0, 1.6, 9.8)` |
| ↳ منصة 1: تطبيقات الويب | `service-web` | `(-6.0, 0, 9.6)` | `(-4.8, 2.5, 5.2)` | `(-6.0, 1.6, 9.6)` |
| ↳ منصة 2: الأنظمة المخصصة | `service-custom` | `(-2.0, 0, 10.2)` | `(-1.6, 2.5, 5.6)` | `(-2.0, 1.6, 10.2)` |
| ↳ منصة 3: تطبيقات الجوال | `service-mobile` | `(2.0, 0, 10.2)` | `(1.6, 2.5, 5.6)` | `(2.0, 1.6, 10.2)` |
| ↳ منصة 4: الذكاء الاصطناعي والأتمتة | `service-ai` | `(6.0, 0, 9.6)` | `(4.8, 2.5, 5.2)` | `(6.0, 1.6, 9.6)` |

### 3.2 مواصفات أوضاع الكاميرا والواقع الافتراضي الأربعة (Camera & VR Modes)

تُدار جميع الأوضاع عبر آلة حالات واضحة (`mode: 'orbit' | 'walkthrough' | 'autotour' | 'vr-webxr' | 'vr-stereo'`) داخل `src/scene.js` باستخدام حلقة رسم موحدة `renderer.setAnimationLoop(animate)`:

1. **وضع الكاميرا المدارية (`orbit` — الافتراضي):**
   - يعتمد على `THREE.OrbitControls` مع تخميد سلس (`enableDamping = true`, `dampingFactor = 0.06`) وتقييد زاوية الميلان (`maxPolarAngle = Math.PI / 2 - 0.05`) والمسافة (`minDistance = 3.2`, `maxDistance = 28`).
   - **الانتقال السلس (`Smooth Camera Lerp`):** عند النقر على زر قسم في شريط التنقل أو النقر على موظف/منصة، تنتقل الكاميرا ونقطة الهدف `controls.target` بدالة تسارع وتباطؤ (`easeInOutCubic`) خلال `0.95 ثانية`.
2. **وضع التجول بمنظور الشخص الأول (`walkthrough` — First-Person VR):**
   - تثبيت الكاميرا عند ارتفاع العين البشرية `y = 1.68m`.
   - حركة سلسة بمفاتيح `W / A / S / D` والأسهم (`ArrowUp/Down/Left/Right`) بسرعة `5.5 m/s` مع تقييد الاصطدام بالجدران الداخلية (`X ∈ [-14.2, 14.2]`, `Z ∈ [-11.2, 11.2]`) ومحيط المكاتب.
   - تحريك النظر بالماوس عبر `Pointer Lock API` عند النقر داخل المشهد، مع **آلية بديلة تلقائية بالسحب (Mouse Drag Look)** في حال عدم تفعيل Pointer Lock، مع إظهار **مؤشر تصويب مركزي (`Reticle`)** يتيح التفاعل مع الموظفين والمنصات.
   - الخروج الفوري بزر `Esc` أو زر العودة في الشريط العلوي.
3. **وضع الجولة السينمائية التلقائية (`autotour`):**
   - تحرك الكاميرا على مسار حلقي سلس (`CatmullRomCurve3` مغلق) يمر بالأقسام الأربعة بالترتيب: `CEO Suite → Engineering → Client Showcase → Product & Design → Overview` مع توجيه نظر سلس لكل قسم.
   - يتوقف الوضع تلقائياً وبنعومة فور أي تفاعل يدوي (نقر، عجلة الماوس، أو ضغط مفتاح حركة).
4. **وضع الواقع الافتراضي (`WebXR` + محاكاة `Stereoscopic Split-Screen`):**
   - عند النقر على زر `دخول VR`:
     - **المسار الأول (توفر نظارة VR ودعم WebXR):** يتحقق من `navigator.xr && await navigator.xr.isSessionSupported('immersive-vr')`. عند التوفر يتم تفعيل `renderer.xr.enabled = true` وبدء جلسة `immersive-vr` رسمية مع إظهار شريط خروج واضح.
     - **المسار الثاني (الشاشات العادية / بدون نظارة / `file://`):** بدون أي خطأ برمجي (`0 Console Errors`)، يفعّل فوراً **وضع محاكاة VR الثنائي المجسم (`VR Stereoscopic Split-Screen`)** باستخدام `THREE.StereoCamera` (رسم عين يسرى وعين يمنى عبر `setViewport` و`setScissor` بنسبة عمق مجسمة متزنة `eyeSep = 0.064`) مع خيار ملء الشاشة (`Fullscreen Immersive`) وحركة التجول `WASD` + إطار بصري أنيق للعدسات وزر `خروج من VR` (`Esc`).

### 3.3 نظام التفاعل (`Raycaster`) والنسيج الديناميكي (`CanvasTexture`)

- **التفاعل ثلاثي الأبعاد (`Raycaster`):**
  - يتم ربط جميع العناصر التفاعلية بمصفوفة `interactables[]` مع وسم `userData = { entityType: 'employee' | 'service', entityId: string }`.
  - **عند التمرير (`pointermove`):** فحص `Raycaster` مع حد زمني خفيف (Throttle عند الإطار)، إضاءة حلقة التحديد (`Hover Highlight`)، تكبير خفيف للنموذج أو الهولوغرام، وتغيير المؤشر إلى `pointer` مع Tooltip عائم مختصر.
  - **عند النقر (`click` بدون سحب طويل `dragDistance < 6px`):** انتقال سلس بالكاميرا إلى الموظف أو المنصة + إطلاق حدث `onSelectEntity` لفتح البطاقة المناسبة في `hud.js`.
- **تحديث الشاشات واللوحات ديناميكياً (`Dynamic CanvasTexture`):**
  - **1) الشاشة الجدارية الحية في مكتب الرئيس التنفيذي (`ceoWallCanvas`, دقة `1024 × 512`):**
    - تُرسم عبر Canvas 2D بدعم كامل للعربية (`ctx.direction = 'rtl'`) وتعرض: هوية `ودنوح للبرمجيات — 2-aa.com`، عدد الموظفين النشطين (`5`)، عدّاد المهام النشطة والمكتملة، مؤشر الأولوية العاجلة، وآخر توجيه تنفيذي جماعي (`Broadcast`) مع وقت الإصدار.
  - **2) اللوحات العائمة فوق رؤوس الموظفين الخمسة (`badgeCanvas`, دقة `512 × 220`):**
    - تُحدَّث تلقائياً لكل موظف عند إضافة/إكمال/حذف مهمة له، وتعرض: اسمه/دوره، شارة حالته اللونية (`عاجل` أحمر/كهرماني `#FF4D6D`، `يعمل` سماوي `#00E5FF`، `متاح` أخضر `#10B981`)، وعدد مهامه النشطة.
  - **3) نبض بصري ثلاثي الأبعاد (`Pulse Feedback`):** عند إصدار مهمة لموظف أو توجيه جماعي، تتوسع موجة ضوئية حول محطة الموظف (أو جميع الموظفين في التوجيه الجماعي) لتأكيد الاستلام الفوري داخل العالم الافتراضي.
  - **قاعدة الأداء:** يتم إنشاء `<canvas>` و`THREE.CanvasTexture` **مرة واحدة فقط** عند التهيئة، وعند تغير البيانات نُعيد الرسم على نفس الـ Canvas ثم نضبط `texture.needsUpdate = true` لمنع تسرب ذاكرة GPU.

### 3.4 نموذج البيانات المحلي (`LocalStorage` Schema — `src/data.js`)

مفتاح التخزين الموحد: `wadnouh_vr_hq_state_v1`

```json
{
  "version": 1,
  "tasks": [
    {
      "id": "task_seed_1",
      "assigneeId": "cto",
      "title": "تصميم معمارية wadnouh-vr-hq ومراجعة الأداء",
      "priority": "high",
      "status": "active",
      "createdAt": "2026-12-19T19:30:00.000Z"
    }
  ],
  "broadcasts": [
    {
      "id": "bc_seed_1",
      "message": "مرحباً بكم في المقر الافتراضي لشركة ودنوح للبرمجيات — 2-aa.com. الأولوية القصوى إطلاق النسخة الأولى بأعلى جودة وأداء.",
      "createdAt": "2026-12-19T19:00:00.000Z"
    }
  ],
  "serviceRequests": [
    {
      "id": "req_001",
      "serviceId": "service-web",
      "clientName": "اسم العميل",
      "contact": "email@domain.com",
      "notes": "تفاصيل المشروع المطلوب",
      "createdAt": "2026-12-19T20:00:00.000Z"
    }
  ],
  "activityLog": [
    {
      "id": "log_seed_1",
      "type": "system",
      "targetId": null,
      "text": "تم تشغيل المقر الافتراضي بنجاح وتفعيل الموظفين الخمسة.",
      "timestamp": "2026-12-19T19:00:00.000Z"
    }
  ]
}
```

#### البيانات الثابتة المرجعية المدمجة في `src/data.js`:
- **الموظفون الخمسة (`EMPLOYEES`):** `cto`, `product-manager`, `ui-ux-designer`, `frontend-dev`, `backend-dev` (مطابقون حرفياً لـ `org-chart.md` و`prd.md`، مع المهام الابتدائية الخمس المذكورة في الـ PRD).
- **الخدمات الأربع في قاعة العملاء (`SERVICES`):** مطابقون لـ `company/charter.md`:
  1. `service-web`: تطوير تطبيقات الويب (Web Applications)
  2. `service-custom`: تطوير التطبيقات والأنظمة حسب الطلب (Custom Software)
  3. `service-mobile`: تطبيقات الهواتف الذكية والحلول متعددة المنصات (Mobile & Cross-Platform)
  4. `service-ai`: حلول الذكاء الاصطناعي والأتمتة (AI & Automation)

#### واجهات الوحدات الداخلية (`window.WadnouhHQ` Contract):
- `WadnouhHQ.Data`:
  - `EMPLOYEES`, `SERVICES`, `ZONES`
  - `getState()`, `subscribe(fn)`, `getEmployeeStats(id)`, `getCompanyStats()`
  - `addTask({ assigneeId, title, priority })`, `toggleTaskDone(taskId)`, `deleteTask(taskId)`
  - `addBroadcast(message)`, `addServiceRequest({ serviceId, clientName, contact, notes })`
  - `resetToDefaults()`
- `WadnouhHQ.Scene`:
  - `init(containerEl, callbacks)`
  - `teleportToZone(zoneId)`, `focusEmployee(employeeId)`, `focusService(serviceId)`
  - `setMode(mode)` (`'orbit' | 'walkthrough' | 'autotour' | 'vr-stereo'`), `enterVR()`
  - `refreshTextures(state)`, `triggerPulse(targetIdOrAll)`
- `WadnouhHQ.HUD`:
  - `init(callbacks)`, `render(state)`
  - `openEmployeeCard(employeeId)`, `openServiceCard(serviceId)`, `toggleCommandLog(forceOpen)`
  - `setActiveModeUI(mode)`, `setActiveZoneUI(zoneId)`, `showToast(message, type)`

### 3.5 عقد الواجهات الخلفية للمرحلة الثانية (Phase 2 REST API Contract — لـ `backend-dev`)

لضمان قابلية التوسع المباشر دون إعادة كتابة الواجهة، تم تصميم `WadnouhHQ.Data` كطبقة مستودع (`Repository`) تُربط مستقبلاً بنقاط النهاية التالية:

| الطريقة | المسار (Endpoint) | الوصف | الصلاحية (Phase 2) |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/v1/hq/state` | جلب الحالة العامة للمقر، الموظفين، المهام، وآخر التوجيهات | عام (قراءة محدودة) / CEO (كامل) |
| `POST` | `/api/v1/tasks` | إصدار مهمة جديدة لموظف معين | CEO (JWT / Session) |
| `PATCH` | `/api/v1/tasks/:id` | تحديث حالة المهمة (`active` / `done`) أو أولويتها | CEO |
| `DELETE` | `/api/v1/tasks/:id` | حذف مهمة | CEO |
| `POST` | `/api/v1/broadcasts` | إصدار توجيه جماعي للفريق | CEO |
| `POST` | `/api/v1/service-requests` | استقبال طلب خدمة جديد من زوار قاعة العملاء على `2-aa.com` | عام (مع Rate Limiting) |

---

## 4. الأمان والأداء (Security & Performance)

### 4.1 الأمان وحماية البيانات (Security)
1. **منع ثغرات XSS في النصوص الديناميكية:**
   - جميع النصوص المدخلة من المستخدم (عناوين المهام، التوجيهات الجماعية، طلبات العملاء) تُعرض في الـ DOM عبر `textContent` أو دالة تعقيم صارمة (`escapeHTML`) قبل أي حقن في القوالب، ولا يُستخدم `eval` أو إدراج HTML غير موثوق أبداً.
2. **أمان خادم التشغيل المحلي (`start-vr-hq.ps1`):**
   - الاستماع حصرياً على الواجهة المحلية `http://localhost:8765/` (وليس `0.0.0.0`) لمنع أي وصول خارجي من الشبكة.
   - حماية صارمة ضد اجتياز المسارات (**Path Traversal Protection**): التحقق من أن المسار الكامل للملف المطلوب يبدأ فعلياً بمسار مجلد `src\`، ورفض أي طلب خارج المجلد برمز `403 Forbidden`.
3. **حماية الأسرار والخصوصية:**
   - عدم تضمين أي مفاتيح API أو كلمات مرور في ملفات `src/`.
   - استخدام `try/catch` حول `localStorage` لتجنب أي انهيار في وضع التصفح الخاص الصارم (Strict Private Mode).
4. **أمان المرحلة الثانية (`Phase 2`):**
   - عند النشر المتصل بخادم خلفي على `2-aa.com`، يُفصل وضع الزائر (قراءة + إرسال طلبات خدمة مع Rate Limit) عن وضع القيادة التنفيذية المحمي بمصادقة الـ CEO.

### 4.2 الأداء وتجربة الـ 60 FPS (Performance Engineering)
1. **ميزانية الإطارات والرسوميات (Render Budget):**
   - تقييد كثافة البكسل: `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))` للحفاظ على سلاسة `50–60 FPS` حتى على شاشات `4K / Retina`.
   - مشاركة الهندسات والخامات المتكررة (`Shared Geometries & Materials`) بين المكاتب والأفاتارات والأعمدة لتقليل استدعاءات الرسم (`Draw Calls < 120`).
   - إضاءة محسّنة: استخدام `HemisphereLight` + `DirectionalLight` واحد بظلال ناعمة (`PCFSoftShadowMap`, `1024x1024`) + عدد محدود من `PointLight` للأقسام (`<= 5` أضواء نقطية) لتفادي بطء الـ Shaders.
   - استخدام `CanvasTexture` كسلطة تحديث عند الطلب (**Event-Driven Texture Redraw**)، وليس داخل حلقة `animate()` في كل إطار.
2. **استقرار دورة الحياة والاستجابة (Lifecycle & Resize):**
   - معالجة `window.resize` بتحديث `camera.aspect` و`renderer.setSize` فوراً بدون تشويه (بما في ذلك وضع Split-Screen).
   - إيقاف حركة الجزيئات الثقيلة تلقائياً أو تقليل التحديث عند إخفاء التبويب (`document.hidden`).
3. **مقاومة الأخطاء (Zero-Error Resilience):**
   - فحص وجود `THREE` و`WebGL` عند التشغيل وإظهار شاشة بديلة واضحة باللغة العربية عند غيابهما.
   - تغليف استدعاءات `PointerLock`, `Fullscreen`, و`navigator.xr` بـ `try/catch` ومعالجات وعود آمنة لعدم ظهور أي أخطاء حمراء في Console عبر Chrome وEdge وFirefox.

---

## 5. خطة التنفيذ والمراحل (Implementation Plan & Milestones)

التفاصيل الكاملة للمهام ومعايير قبولها موثّقة في [`tasks.md`](./tasks.md)، وتُنفَّذ على 4 مراحل متتابعة سريعة:

1. **المرحلة 1 — التأسيس وخادم التشغيل المحلي (Foundation & Local Server):**
   - إنشاء `start-vr-hq.ps1` (خادم `.NET HttpListener` على المنفذ `8765` + فتح المتصفح تلقائياً).
   - إنشاء الهيكل الأساسي لـ `src/index.html` و`src/styles.css` بنمط `RTL Glassmorphic Spatial HUD` مع شاشة التحميل وشاشة WebGL البديلة.
2. **المرحلة 2 — طبقة البيانات والحالة الحية (`src/data.js`):**
   - تأسيس بيانات الموظفين الخمسة، الخدمات الأربع، الإحداثيات المكانية، المهام الابتدائية، الحفظ في `LocalStorage`، ونظام الاشتراك (`Pub/Sub`).
3. **المرحلة 3 — المحرك ثلاثي الأبعاد والواقع الافتراضي (`src/scene.js`):**
   - بناء معمارية المقر (الأقسام الأربعة، الإضاءة السينمائية، الأرضية الشبكية المضيئة).
   - بناء الموظفين الخمسة (أفاتار + مكتب + شاشات + حلقة حالة + لافتة `CanvasTexture`) ومنصات الخدمات الأربع بهولوغرامات متحركة + الشاشة الجدارية الحية في مكتب الـ CEO.
   - تنفيذ `Raycaster`، وأوضاع الكاميرا الأربعة (`Orbit` + `Smooth Lerp`، `First-Person WASD`، `Auto-Tour`، `WebXR + VR Stereoscopic Split-Screen`).
4. **المرحلة 4 — لوحة القيادة والربط والتحقق (`src/hud.js` + `src/app.js` + QA):**
   - تنفيذ كافة عناصر الـ HUD (الشريط العلوي، شريط التنقل السفلي، بطاقة الموظف وإصدار المهام، نافذة سجل الأوامر والتوجيه الجماعي، بطاقة الخدمة ونموذج طلب المشروع).
   - الربط الكامل في `src/app.js` والتحقق من جميع معايير القبول (`0 Console Errors`, `>= 50 FPS`, بقاء البيانات بعد `F5`, تشغيل عبر `localhost:8765` و`file://`).

---

## 6. المخاطر التقنية وتوصيات التوظيف (Risks & Staffing)

### 6.1 المخاطر التقنية وخطط التخفيف (Risk Mitigation)

| المخاطرة التقنية | الاحتمالية / الأثر | خطة التخفيف المعتمدة |
| :--- | :--- | :--- |
| **عدم توفر اتصال إنترنت لتحميل Three.js من CDN** | متوسط / مرتفع | كشف صريح لغياب `window.THREE` وإظهار شاشة إرشادية واضحة؛ وتوصية لمرحلة النشر على `2-aa.com` بنسخ `three.min.js` و`OrbitControls.js` محلياً داخل `src/vendor/` لضمان استقلالية 100%. |
| **عدم توفر نظارة VR أو التشغيل عبر `file://` (ليس Secure Context لـ WebXR)** | مرتفع / متوسط | توفير مسارين متكاملين: WebXR حقيقي عند توفر النظارة على `localhost`/`HTTPS`، ووضع **VR Stereoscopic Split-Screen + Fullscreen** كبديل فوري غامر على الشاشات العادية بدون أي أخطاء. |
| **تقطع النصوص العربية أو قلب اتجاهها داخل `CanvasTexture`** | متوسط / متوسط | ضبط `ctx.direction = 'rtl'` و`ctx.textAlign = 'right'` أو `'center'` بدقة مع تحديد الخط العربي وحساب التفاف الأسطر (Word Wrap) برمجياً في دوال مخصصة. |
| **اختلاف سلوك `Pointer Lock` عند الفتح عبر `file://`** | متوسط / منخفض | توفير تحريك النظر بالسحب بالماوس (`Mouse Drag`) كبديل فوري داخل وضع `First-Person WASD` بالإضافة إلى `Pointer Lock`. |
| **انخفاض الأداء على الأجهزة ذات كروت الشاشة المدمجة** | منخفض / متوسط | تقييد `pixelRatio <= 2`، تقليل الظلال والأضواء النقطية، مشاركة الهندسات، وتحديث `CanvasTexture` عند تغير الحالة فقط. |

### 6.2 توصيات الفريق والتوظيف (Staffing Recommendations)

- **للتنفيذ الفوري للنسخة الأولى (MVP — Phase 1):** الفريق النشط حالياً في [`org-chart.md`](../../company/org-chart.md) **كافٍ تماماً (لا حاجة لتوظيف فوري)**:
  - `ui-ux-designer`: إتمام `design-system.md` (الألوان والخطوط والـ Spatial HUD).
  - `frontend-dev`: تنفيذ كامل ملفات `src/` و`start-vr-hq.ps1` وفق هذه الوثيقة و`tasks.md`.
  - `cto`: مراجعة الكود والأداء واعتماد الجاهزية التقنية.
- **للمرحلة الثانية والنشر الرسمي على `2-aa.com` (Phase 2 / 3):**
  - تفعيل `backend-dev` (موظف نشط حالياً) لبناء واجهات الـ REST API وربط طلبات العملاء ومصادقة الـ CEO.
  - يوصى مستقبلاً بتوظيف **`qa-engineer`** (لاختبار التوافق الشامل عبر المتصفحات ونظارات VR) و**`devops-engineer`** (لإعداد النشر المستمر وHTTPS على `2-aa.com`).
