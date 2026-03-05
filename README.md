# מילון ארמי-עברי - Android App

## תכונות האפליקציה
- **חיפוש מילה** - חפש מילה ארמית או עברית במילון (20,366 מילים)
- **המילון המלא** - צפה בכל המילים לפי א-ב עם ניווט מהיר לאות
- **תרגום קטע** - תרגם קטע ארמי שלם מילה-מילה
- **מבחן אמריקאי** - 20 שאלות עם 4 אפשרויות + מעקב התקדמות

## הוראות בנייה

### דרישות
- Android Studio Hedgehog (2023.1.1) ומעלה
- JDK 17 ומעלה
- Android SDK compileSdk 34

### שלבים
1. פתח Android Studio
2. בחר **File → Open** ובחר את תיקיית `AramaicDict`
3. המתן לסיום סנכרון Gradle
4. חבר מכשיר אנדרואיד או הפעל אמולטור
5. לחץ **Run ▶** או `Shift+F10`

### לבנייה של APK
1. **Build → Build Bundle(s)/APK(s) → Build APK(s)**
2. האפליקציה תיבנה ב: `app/build/outputs/apk/debug/app-debug.apk`

### לבנייה של APK חתום (Release)
1. **Build → Generate Signed Bundle/APK**
2. בחר APK ועקוב אחרי ההוראות

## מבנה הפרויקט
```
AramaicDict/
├── app/src/main/
│   ├── assets/
│   │   └── dict1.sqlite          ← בסיס הנתונים (20,366 מילים)
│   ├── java/com/aramaicdict/
│   │   ├── MainActivity.java     ← מסך ראשי
│   │   ├── DatabaseHelper.java   ← ניהול SQLite
│   │   ├── SearchActivity.java   ← חיפוש
│   │   ├── DictionaryActivity.java ← מילון מלא
│   │   ├── TranslateActivity.java ← תרגום
│   │   ├── QuizActivity.java     ← מבחן
│   │   ├── QuizProgress.java     ← מעקב התקדמות
│   │   ├── DictEntry.java        ← מודל נתונים
│   │   └── DictEntryAdapter.java ← RecyclerView Adapter
│   └── res/
│       ├── layout/               ← כל ה-XML של המסכים
│       └── values/               ← צבעים, מחרוזות, ערכות נושא
└── README.md
```

## הערות
- בסיס הנתונים מועתק מ-assets לאחסון הפנימי בהפעלה ראשונה
- ההתקדמות במבחן נשמרת ב-SharedPreferences
- האפליקציה תומכת ב-Android 5.0 (API 21) ומעלה
