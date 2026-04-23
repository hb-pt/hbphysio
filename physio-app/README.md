# 🏠 פיזיותרפיה ביתית HB — מדריך התקנה

## מה תקבל בסוף
- אפליקציה עם כתובת אינטרנט משלה (לדוגמה: hbphysio.vercel.app)
- כל המטפלים רואים אותן פניות בזמן אמת
- ניתן להוסיף לאייקון על מסך הבית של הטלפון
- התראה קולית כשנכנסת פנייה חדשה
- מיילים אוטומטיים אליך על כל פעולה

---

## שלב 1 — Firebase (מסד נתונים)

### 1.1 פתח חשבון
1. כנס ל: **https://console.firebase.google.com**
2. התחבר עם חשבון Google (Gmail)
3. לחץ **"Create a project"** (או "הוסף פרויקט")

### 1.2 צור פרויקט
1. שם הפרויקט: `hbphysio` (או כל שם שתרצה)
2. בטל את Google Analytics (לא נדרש)
3. לחץ **"Create project"** — המתן כ-30 שניות

### 1.3 צור מסד נתונים
1. בתפריט השמאלי לחץ **"Realtime Database"**
2. לחץ **"Create Database"**
3. בחר אזור: `Europe-west1` (הקרוב ביותר)
4. בחר **"Start in test mode"** → לחץ Enable

### 1.4 הגדר כללי אבטחה
1. לחץ על הלשונית **"Rules"**
2. מחק את כל הטקסט הקיים
3. הדבק את הטקסט הזה:
```json
{
  "rules": {
    "referrals": {
      ".read": true,
      ".write": true
    }
  }
}
```
4. לחץ **"Publish"**

### 1.5 קבל את פרטי החיבור
1. לחץ על גלגל השיניים ⚙️ (למעלה שמאל) → **"Project settings"**
2. גלול למטה לאזור **"Your apps"**
3. לחץ על הסמל **`</>`** (Web app)
4. שם האפליקציה: `physio` → לחץ **"Register app"**
5. תראה קוד שנראה כך:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",
  authDomain: "hbphysio.firebaseapp.com",
  databaseURL: "https://hbphysio-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "hbphysio",
  storageBucket: "hbphysio.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

---

## שלב 2 — עדכון הקוד

1. פתח את הקובץ **`index.html`** בעורך טקסט (Notepad, TextEdit, או VS Code)
2. מצא בראש הקובץ את הקטע:
```javascript
const FIREBASE_CONFIG = {
  apiKey:            "PASTE_YOUR_apiKey_HERE",
  ...
```
3. החלף כל ערך ב-`"PASTE_YOUR_..."` בערך האמיתי מ-Firebase
4. שמור את הקובץ

**דוגמה לאחר העדכון:**
```javascript
const FIREBASE_CONFIG = {
  apiKey:            "AIzaSyXXXXXXXXXXXXXXX",
  authDomain:        "hbphysio.firebaseapp.com",
  databaseURL:       "https://hbphysio-default-rtdb.europe-west1.firebasedatabase.app",
  projectId:         "hbphysio",
  storageBucket:     "hbphysio.appspot.com",
  messagingSenderId: "123456789",
  appId:             "1:123456789:web:abc123",
};
```

---

## שלב 3 — הוספת אייקון

1. צור תמונה ריבועית עם הלוגו שלך (או השתמש בכל תמונה)
2. שמור אותה בשם **`icon-192.png`** (192×192 פיקסל) בתיקיית הפרויקט
3. שמור עותק נוסף בשם **`icon-512.png`** (512×512 פיקסל)

> **טיפ:** אפשר ליצור אייקון בחינם ב-https://favicon.io

---

## שלב 4 — העלאה ל-Vercel

### 4.1 פתח חשבון
1. כנס ל: **https://vercel.com**
2. לחץ **"Sign Up"** → התחבר עם GitHub או Gmail

### 4.2 העלה את הקבצים
**אפשרות א׳ — גרירה (הכי פשוטה):**
1. כנס ל: **https://vercel.com/new**
2. גרור את כל תיקיית `physio-app` לתוך הדפדפן
3. לחץ **"Deploy"**
4. המתן ~1 דקה
5. תקבל כתובת כמו: `physio-app-xyz.vercel.app`

**אפשרות ב׳ — דרך GitHub:**
1. צור repository חדש ב-GitHub ושים שם את הקבצים
2. ב-Vercel חבר את ה-repository → Deploy

### 4.3 שם מותאם אישית (אופציונלי)
ב-Vercel אפשר לשנות את הכתובת ל-`hbphysio.vercel.app` בחינם
(Settings → Domains)

---

## שלב 5 — הוספה למסך הבית

### אייפון (iOS):
1. פתח את הכתובת בספארי (חייב ספארי!)
2. לחץ על כפתור השיתוף 📤
3. בחר **"Add to Home Screen"** / "הוסף למסך הבית"
4. שנה שם ל-**"פיזיו HB"**
5. לחץ **"Add"**

### אנדרואיד:
1. פתח את הכתובת בכרום
2. לחץ על 3 הנקודות ⋮
3. בחר **"Add to Home Screen"** / "הוסף למסך הבית"
4. לחץ **"Add"**

---

## שלב 6 — שיתוף עם המטפלים

שלח לכל מטפל:
> "היי! הנה קישור לאפליקציה שלנו לניהול פניות:
> **https://hbphysio.vercel.app**
> 
> אפשר גם להוסיף לאייקון במסך הבית:
> אייפון: ספארי → שיתוף 📤 → הוסף למסך הבית
> אנדרואיד: כרום → תפריט ⋮ → הוסף למסך הבית"

---

## שאלות נפוצות

**שאלה: האם זה בחינם?**
כן! Firebase חינמי עד 1GB נתונים ו-100 משתמשים בו-זמנית.
Vercel חינמי ללא הגבלה לפרויקטים אישיים.

**שאלה: האם הנתונים מאובטחים?**
הנתונים שמורים בשרתי Google בלבד. לאבטחה מלאה ניתן להוסיף
התחברות עם סיסמה בעתיד.

**שאלה: מה אם אין אינטרנט?**
האפליקציה תמשיך לעבוד (offline mode) אבל שינויים יסתנכרנו
רק כשיחזור אינטרנט.

---

## יצירת קשר לתמיכה טכנית
אם נתקלת בבעיה, שלח צילום מסך ל: hb@hbphysio.com
