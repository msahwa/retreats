# الدوال — نظام محاسبة مكتب الرحلات (retreats)

كل الدوال في `index.html`. مقسّمة على وظيفتها.

---

# ١) الثوابت والإعدادات

| العنصر | إيه ده |
|---|---|
| `firebaseConfig` | إعدادات مشروع Firebase (بتتغيّر لمشروعك) |
| `CONFIG_IS_PLACEHOLDER` | فحص إن الإعدادات لسه بالقيمة الافتراضية `YOUR_API_KEY` |
| `MAIN_TRIP_ID` | معرّف الرحلة الرئيسية (`main-center`) |
| `ENTITIES` | تعريف الكيانات وحقولها (trips، clients، expenseCategories، revenues، expenses، returns) |
| `NAV` | شاشات القائمة ومجموعاتها، و`adminOnly` للشاشات الإدارية |
| `ICONS` | أيقونات الواجهة |

# ٢) أدوات صغيرة

| الدالة | بتعمل إيه |
|---|---|
| `fmt(n)` | تنسيق رقم |
| `todayStr()` | تاريخ اليوم `YYYY-MM-DD` |
| `uid()` | معرّف عشوائي |
| `toast(msg, kind)` | رسالة للمستخدم |
| `escapeHtml(s)` | تأمين النص المعروض |
| `nameOf(col, id)` | اسم عنصر من معرّفه |

# ٣) Firebase والدخول

| الدالة | بتعمل إيه |
|---|---|
| `attachListeners()` | ربط مستمعي Firestore وتحديث الحالة |
| `ensureMainTrip()` | التأكد من وجود الرحلة الرئيسية |
| `initAuth()` | تهيئة حالة المصادقة |
| `checkFirstRun()` | هل ده أول تشغيل (مفيش مستخدمين) |
| `doLogin(email, pass)` | تسجيل الدخول |
| `doCreateFirstAdmin(email, pass, name)` | إنشاء أول مدير |
| `mapAuthError(e)` | ترجمة أخطاء Firebase لرسائل عربية |
| `doLogout()` | خروج |

# ٤) البيانات

| الدالة | بتعمل إيه |
|---|---|
| `saveEntity(entityKey, id, values)` | حفظ (إضافة/تعديل) أي كيان |
| `deleteEntity(entityKey, id)` | حذف عنصر |
| `tripTotals(tripId)` | إيرادات/مصروفات/مرتجعات رحلة |
| `grandTotals()` | المجاميع العامة |

# ٥) العرض والربط

| الدالة | الشاشة/الجزء |
|---|---|
| `render()` | الرسم الرئيسي حسب الحالة |
| `renderPendingScreen()` | شاشة انتظار التحميل |
| `renderDisabledScreen()` | شاشة التعطيل |
| `renderAuthScreen()` / `renderLoginError(msg)` / `bindAuthScreen()` | الدخول |
| `renderShell()` / `bindShell()` | الإطار والقائمة |
| `pageTitle()` / `pageSubtitle()` | عنوان الشاشة |
| `renderView()` / `bindViewEvents()` | توجيه الشاشة الحالية |
| `renderDashboard()` / `bindDashboard()` | لوحة التحكم |
| `renderTrips()` / `bindTrips()` | الرحلات |
| `renderTripDetail(tripId)` | تفاصيل رحلة |
| `miniTable(entityKey, rows)` | جدول صغير داخل شاشة |
| `renderCellValue(field, row)` | عرض قيمة خلية حسب نوعها |
| `renderGenericList(entityKey)` / `bindGenericList(entityKey)` | قائمة عامة لأي كيان (العملاء، الإيرادات، المصروفات، المرتجعات، الأقسام) |
| `openModal(entityKey, id, prefill)` / `closeModal()` / `renderModal()` / `bindModalEvents()` | نافذة إضافة/تعديل |
| `renderField(f, editing, prefill, isMainTrip)` | رسم حقل في النافذة حسب نوعه |
| `renderUsers()` / `bindUsers()` | المستخدمون |
| `renderUserModal()` / `bindUserModal()` | نافذة مستخدم |
| `renderSetupGuide()` | دليل الإعداد |

# ٦) التصدير

| الدالة | بتعمل إيه |
|---|---|
| `exportEntity(entityKey)` | تصدير كيان واحد إلى Excel |
| `exportFullReport()` | تصدير تقرير كامل (كل الكيانات) إلى Excel |

# ٧) البيانات في Firestore

المجموعات: `trips`، `clients`، `expenseCategories`، `revenues`، `expenses`، `returns`،
`users`، و`settings` (إعدادات التطبيق). كل كتابة بتمر على `saveEntity`، والحذف على
`deleteEntity`.
