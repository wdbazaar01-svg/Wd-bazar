# WD BAZAR — नया Android ऐप

यह पूरा Android Studio प्रोजेक्ट है। पुराने ऐप से अलग नया प्रोजेक्ट है और GitHub Actions से APK बनाया जा सकता है।

## APK बनाने का तरीका (सिर्फ Android फोन से)
1. GitHub पर नया repository बनाएं: `WD-bazar_new` (या अपना repository)।
2. इस ZIP को extract करके इसके अंदर की सभी फाइलें repository के root में upload करें। ZIP फाइल को अकेले upload न करें।
3. GitHub में **Actions** खोलें → **Build WD BAZAR APK** → **Run workflow**।
4. सफल build के बाद workflow run में नीचे **Artifacts** में `WD-BAZAR-APK` डाउनलोड करें।
5. ZIP डाउनलोड करके उसमें `app-debug.apk` मिलेगा। फोन में install करते समय अनुमति दें।

## Admin
पहला PIN: `1234`। Admin Login के बाद स्टॉक, प्रोडक्ट और दुकान GPS सेट करें। PIN बदलना उपलब्ध है।

## शुरू के प्रोडक्ट
- Amul Shakti 500 ml — ₹34.50
- Amul S&T 500 ml — ₹27.50
- Amul Taza 160 ml — ₹9.50
- Amul S&T 300 ml — ₹15.00

पहली बार सभी शुरुआती प्रोडक्ट का स्टॉक 0 है; Admin Panel में मात्रा भरें और बिक्री कीमत/खरीद कीमत दर्ज करें।

## जरूरी जानकारी
- यह पहला offline/local-device संस्करण है। ग्राहक/एडमिन का डेटा उसी फोन के WebView storage में रहता है; अलग-अलग ग्राहकों के फोन में साझा स्टॉक/ऑर्डर या cloud sync अभी शामिल नहीं है।
- WhatsApp ऑर्डर नंबर: 7779998885।
- 3 KM की दूरी जांचने के लिए Admin को उसी फोन पर दुकान की GPS लोकेशन सेट करनी होगी।
- नेट प्रॉफिट तभी सही निकलेगा जब Admin हर प्रोडक्ट की खरीद कीमत दर्ज करेगा।
