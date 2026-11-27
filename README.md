# WDC Treasury · الخزينة

سيستم خزينة أندية وادي دجلة — نسخة مستقلة على Firebase، بتتنزّل كبرنامج على الكمبيوتر والموبايل.

- الرابط: https://ramzghaly.github.io/WDC-Treasury/
- قاعدة البيانات: Firebase project `wdc-treasury` (Firestore + Authentication Email/Password)
- كل البيانات متشفرة AES-256 في المتصفح قبل ما تتبعت للسيرفر؛ الباسورد بتاع كل مستخدم هو اللي بيفتح المفتاح.
- قواعد الأمان في `firestore.rules` — تتحط في Firebase ← Firestore Database ← Rules ← Publish.
