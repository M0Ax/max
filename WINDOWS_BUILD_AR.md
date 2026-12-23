# بناء نسخة Windows 64-bit

هذه التعليمات تنشئ مثبتًا بصيغة EXE لا يحتاج المستخدم النهائي معه إلى Node.js أو npm.

## المتطلبات

استخدم جهاز Windows 10/11 بنظام 64-bit وثبّت Node.js LTS من https://nodejs.org. افتح PowerShell داخل مجلد المشروع وتحقق من `node --version` و`npm --version`.

## البناء

فك ضغط المشروع، ثم نفّذ:

```powershell
cd C:\Projects\najm7
npm install
npm run check
npm test
npm run build:win
```

سيظهر المثبت داخل مجلد `release` باسم قريب من `نجم البحر لأدوات الصيد Setup 0.1.0.exe`. شغّل الملف، اختر مجلد التثبيت، ثم افتح البرنامج من الاختصار.

## التشغيل بعد التثبيت

لا يحتاج المستخدم إلى VS Code أو Node.js أو npm. قاعدة البيانات تنشأ تلقائيًا داخل مجلد بيانات التطبيق في `%APPDATA%` باسم `najm-el-bahr.sqlite`.

## ملاحظات التغليف

الهدف المحدد في `package.json` هو NSIS. يتم تشغيل `electron-builder --win nsis` من `npm run build:win`، ويتم إعادة بناء `better-sqlite3` تلقائيًا للإصدار المستخدم من Electron. لا تنقل مجلد `resources` من مكانه بعد التثبيت.

## التحقق قبل التسليم

يجب أن تنجح أوامر `npm run check` و`npm test` و`npm run build:win`. اختبر على Windows: فتح البرنامج، إضافة صنف، إنشاء فاتورة، إغلاق البرنامج وإعادة فتحه، تسجيل مرتجع، إنشاء شحنة، حفظ نسخة احتياطية، استعادة النسخة، وتصدير التقرير.
