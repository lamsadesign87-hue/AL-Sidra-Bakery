# مخبز السدرة - ALSEDRA Sweets & Cakes
موقع متجر حلويات ومخبوزات: عرض منتجات، سلة، طلب عبر واتساب، لوحة إدارة.

## الأرقام
- واتساب الطلبات: +972595555704
- رقم التواصل: 0595555703
- الموقع: غزة - السدرة، بجوار معصرة صبرة

## تشغيل محلي
npm install
npm start
ثم افتح http://localhost:3000

## لوحة الإدارة
اضغط لوحة الإدارة. كلمة المرور لا توجد داخل الملفات.
محليا: عند أول دخول، سيتم إنشاء كلمة مرور محلية على جهازك فقط.
على Vercel: عين ADMIN_PASSWORD في Settings > Environment Variables ثم أعد النشر.
لتغيير كلمة المرور: عدل ADMIN_PASSWORD وأعد النشر.

## النشر على Vercel
1. ارفع المجلد إلى GitHub
2. في Vercel: New Project > استورد المستودع
3. Framework: Other / Static
4. أضف متغير ADMIN_PASSWORD في Environment Variables
5. Deploy

## ملاحظة الصور
صور المنتجات تجريبية قابلة للاستبدال من لوحة الإدارة. الشعار والغلاف هما الصور الأصلية المرسلة.

## البنية
index.html / styles.css / app.js / assets/img/
