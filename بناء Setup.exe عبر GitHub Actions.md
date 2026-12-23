# بناء Setup.exe عبر GitHub Actions

1. أنشئ مستودعًا خاصًا أو عامًا جديدًا على GitHub باسم `najm-el-bahr-management`.
2. ارفع محتويات هذا المشروع إلى المستودع، مع مجلد `.github/workflows`.
3. افتح تبويب **Actions** ثم اختر **Build Windows x64 Installer** واضغط **Run workflow**.
4. بعد نجاح التشغيل افتح صفحة الـ Workflow ثم قسم **Artifacts** ونزّل `najm-el-bahr-windows-x64-installer`.
5. فك ضغط الـ Artifact فقط للحصول على ملف `Setup.exe` وتشغيله.

يعمل Workflow تلقائيًا أيضًا عند كل Push إلى فرع `main`. لا يحتاج المستخدم النهائي إلى Node.js أو npm.

## حماية البيانات

معرّف التطبيق ثابت في `package.json`، ومسار SQLite يعتمد على `app.getPath('userData')`، لذلك لا يتغير عند تحديث البرنامج. إعداد NSIS لا يحذف بيانات التطبيق عند إلغاء التثبيت، ولا يحتوي Workflow على أي خطوة تحذف ملفات بيانات المستخدم. ملف SQLite لا يدخل ضمن حزمة التثبيت ولا يتم استبداله أثناء التحديث.
