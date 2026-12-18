# إجازاتي — النسخة الخفيفة

تطبيق ويب تقدمي (PWA) عربي، يعمل محلياً دون إنترنت باستخدام IndexedDB، مع مزامنة اختيارية عبر Supabase عند توفر الاتصال.

## ما الموجود في النسخة الأولية
- مدير واحد على مستوى التطبيق المحلي.
- إضافة وتعديل وحذف الموظفين.
- أنواع استحقاق سنوي 73 / 82 / 96 يوماً أو بدون استحقاق تلقائي.
- رصيد افتتاحي لكل موظف.
- تسجيل الإجازات السنوية والعارضة والمرضية وبدون أجر وغيرها.
- حالة الإجازة: معتمدة / معلقة / مرفوضة.
- تصدير واستيراد نسخة JSON.
- دعم التثبيت والعمل دون اتصال بعد أول تحميل.

## إعداد المزامنة السحابية
تحتاج مشروع Supabase مجاني أو قائم:

1. أنشئ مشروعاً في Supabase.
2. من Authentication > Users أنشئ مستخدم المدير بالبريد وكلمة المرور.
3. افتح SQL Editor ونفذ التالي:

```sql
create table if not exists public.leave_data (
  id bigint primary key check (id = 1),
  payload jsonb not null default '{"employees":[],"leaves":[]}'::jsonb,
  updated_at timestamptz not null default now()
);

alter table public.leave_data enable row level security;
create policy "authenticated manager can read leave data"
  on public.leave_data for select to authenticated using (true);
create policy "authenticated manager can insert leave data"
  on public.leave_data for insert to authenticated with check (true);
create policy "authenticated manager can update leave data"
  on public.leave_data for update to authenticated using (true) with check (true);
insert into public.leave_data(id,payload)
values (1, '{"employees":[],"leaves":[]}'::jsonb)
on conflict (id) do nothing;
```

4. من Project Settings > API انسخ Project URL و anon/publishable key.
5. افتح التطبيق > الإعدادات وأدخل الرابط والمفتاح وبريد المدير وكلمة مرور مستخدم Supabase.
6. اضغط حفظ إعدادات المزامنة ثم مزامنة الآن.
7. كرر إدخال إعدادات Supabase على الجهاز الثاني. سجّل الدخول بكلمة مرور التطبيق المحلية على كل جهاز، ثم ستتم المزامنة بعد الاتصال.

## التشغيل والنشر
- ارفع محتويات المجلد إلى مستودع GitHub جديد أو استضافة صفحات ثابتة تدعم HTTPS.
- افتح رابط الموقع مرة مع الإنترنت، ثم اختر تثبيت التطبيق / Add to Home Screen.
- يمكن فتح `index.html` مباشرة للتجربة المحلية، لكن التثبيت وService Worker والمزامنة يحتاجون HTTPS أو localhost.

## ملاحظات مهمة قبل الاستخدام الفعلي
- كلمة مرور التطبيق الافتراضية على كل جهاز هي `123456`، ويجب تغييرها فور أول دخول. كلمة المرور المحلية لا تنتقل تلقائياً بين الأجهزة.
- هذه نسخة تأسيسية للاختبار وليست اعتماداً نهائياً لحساب أرصدة الإجازات؛ لا يتم حالياً احتساب الاستحقاق الشهري أو الرصيد المرحّل تلقائياً.
- المزامنة تدمج كل سجل بحسب أحدث `updatedAt` لكل سجل. استخدم جهازاً واحداً لإجراء تعديلات متزامنة على نفس السجل، وخذ نسخة احتياطية دورية.
- سياسات RLS الحالية تسمح لأي مستخدم authenticated بقراءة/تعديل صف البيانات الوحيد؛ لا تنشئ أي حسابات أخرى في مشروع Supabase، واحتفظ بمفتاح الخدمة السري خارج التطبيق تماماً.
