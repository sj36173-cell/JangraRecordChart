JANGRA RECORD CHART - Android APK project

यह प्रोजेक्ट Android WebView में आपका ऑफलाइन रिकॉर्ड चार्ट चलाता है।
APK अपने-आप GitHub Actions से बन सकता है।

मोबाइल से बिल्ड करने के लिए:
1. GitHub पर अपना account बनाएं/लॉगिन करें।
2. नया Public या Private repository बनाएं, नाम: JangraRecordChart
3. इस ZIP को फोन में Extract करें।
4. Extract किए गए सभी files/folders को repository में upload करें। ZIP फाइल अकेली upload न करें।
   ध्यान दें: .github नाम का hidden folder भी upload होना चाहिए।
5. Repository में Actions tab खोलें।
6. "Build Android APK" workflow चुनें और "Run workflow" दबाएं।
7. Build पूरा होने पर नीचे Artifacts में Jangra-Record-Chart-APK डाउनलोड करें।
8. ZIP artifact को Extract करें। app-debug.apk पर tap करके install करें।
9. Android पूछे तो Chrome/Files के लिए "Install unknown apps" की अनुमति दें।

जरूरी:
- APK अभी debug-signed है; अपने निजी फोन पर install करने के लिए ठीक है।
- रिकॉर्ड ऐप के local storage में सेव होते हैं। फोन/ऐप का data clear या uninstall करने से रिकॉर्ड मिट सकता है।
  ऐप में मौजूद Backup Download का इस्तेमाल करके JSON backup सुरक्षित रखें।
- इस प्रोजेक्ट में इंटरनेट permission नहीं है; ऐप offline चलता है।
