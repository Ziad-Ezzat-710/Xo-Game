لعبة XO أونلاين — ملفات البداية

المتطلبات:
- حساب Google.
- مشروع Firebase مع Realtime Database.
- تفعيل Anonymous Authentication.
- استضافة ملفات الموقع (Netlify أو GitHub Pages).

إعداد Firebase:
1) افتح https://console.firebase.google.com/ وأنشئ مشروعًا.
2) من Project settings > General أضف Web App (أيقونة </>) وانسخ إعدادات firebaseConfig.
3) من Build > Authentication > Sign-in method فعّل Anonymous.
4) من Build > Realtime Database أنشئ قاعدة بيانات.
5) انسخ رابط قاعدة البيانات (databaseURL) وباقي القيم إلى أعلى ملف index.html مكان النصوص التوضيحية.

قواعد Realtime Database (للتجربة الأولية):
{
  "rules": {
    "rooms": {
      "$room": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    }
  }
}

تنبيه أمني:
هذه قواعد مبسطة لتجربة أولية، وتسمح لأي مستخدم مسجل دخول مجهولًا بقراءة/تعديل الغرف إذا عرف كودها. لا تستخدمها للعبة عامة كبيرة أو بيانات حساسة. قبل الإطلاق العام ينبغي تقييد صلاحيات كل غرفة والتحقق من الحركات على خادم موثوق.

النشر على Netlify:
1) ارفع ملف index.html إلى Netlify عبر صفحة الاستضافة/السحب والإفلات، أو اربط مستودع GitHub.
2) افتح رابط الموقع على موبايلك.
3) أنشئ غرفة وابعث كودها لصاحبك، ويستخدم نفس رابط الموقع.

ملاحظة:
الملف يحتاج اتصال إنترنت، وإعداد Firebase مرة واحدة. لا تضع مفاتيح أو بيانات سرية أخرى داخل ملفات الواجهة.
