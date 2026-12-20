# מצב וסטטוס (CURRENT_WORK)

קובץ זה מכיל **רק עבודה פתוחה**. עבודה שהסתיימה עוברת כשורה אחת ל-`log.md`.
הטקסט שלפני הניקוי ב-2026-10-01: `docs/history/CURRENT_WORK-archive-2026-10-01.md`.

## פתוח
- **[Claude]** 2026-10-13: אטווד נדחף לאתר (רק `Atwood/atwood-lab.html` בגיט; שאר תיקיית `Atwood/` — מקור, בדיקות, גיבויים — נשארה מקומית בלבד). ממתין לבדיקה של המשתמש באתר החי.
- **[Claude]** 2026-10-14: `Atwood-A/` מוזגה לתוך `Atwood/` ונמחקה (פרטים ב-`Atwood/CURRENT_WORK.md`). סבב שיפורים מתוכנן ב-`Atwood/TASKS.md` וממתין לביצוע. לא לבצע: גרף אנרגיה, גלגלת עם מסה או חיכוך.
- **[Antigravity]** 2026-11-17: תוקן סרטון הקוף והצייד בקינמטיקה דו-מימדית (הוחלף ל-MkKEwrshYWs) ונוסף סרטון ירי מול הפלה חופשית של הרווארד (zMF4CD7i3hg). הוקם עמוד חדש למתמטיקה (math.html) עם 3 פרקים (פונקציות ליניאריות וריבועיות, פתירת משוואות ריבועיות, חשבון וקטורי), עודכנו content.js ו-app.js, והוטמעה מעבדת הוקטורים VecMath מתיקיית Downloads. עודכן index.html עם כרטיס מתמטיקה והועלו מספרי הגרסה (?v=) למניעת בעיות cache.
- **[Antigravity]** 2026-11-17: בפרק כוחות וחוקי ניוטון (`newton`) הוסרה הסימולציה של Walter Fendt (`newtonlaw2_en.htm`), ונוסף קישור ישיר למעבדת `Atwood/atwood-lab.html?v=2` גם בלשונית הפעילויות (בנוסף להטמעה הקיימת בלשונית סרטונים וסימולציות). הועלה `?v=15` ל-`content.js` בכל דפי ה-HTML.
- **[Antigravity]** 2026-11-17: בוצעה הפרדה מלאה של לשוניות התוכן בכל פרקי האתר לשתי לשוניות נפרדות: **סרטוני הסבר** (`videos`, 42 סרטוני הרצאה/הסבר) ו**סימולציות ופעילויות** (`simulations` + `activities`, 55 סימולציות/הדגמות כולל PhET, Atwood, VecMath + 14 פעילויות). עודכנו `assets/app.js`, `data/content.js`, `mechanics.html` וכל דפי ה-HTML (`?v=16` / `?v=9`).
- **[Antigravity]** 2026-11-21: הועלתה אפליקציית שדה חשמלי, קווי שדה וקווים שווי-פוטנציאל מ-`Downloads/Electric_Field.html` אל `ElectricField/electric-field.html` (עם קישור חזרה לפורטל במצב מסך מלא). שולבה בפרק `אלקטרוסטטיקה` (`data/content.js`) הן כהטמעה בלשונית `סימולציות ופעילויות` (תחת "שדה חשמלי וקווי שדה") והן כקישור ישיר למסך מלא ב-`activities`.
- **[Antigravity]** 2026-11-21: הועלה סימולטור המחשבון המדעי מ-`Downloads/scientific_calculator.html` אל `ScientificCalculator/scientific-calculator.html` (עם קישור חזרה לפורטל במצב מסך מלא) ושולב בעמוד מתמטיקה תחת פרק `חשבון וקטורי` (`vectors` ב-`data/content.js`) בסיכום התיאוריה, בלשונית `סימולציות ופעילויות` (הטמעה לצד VecMath) וב-`activities`. הועלה `?v=18` ל-`content.js` בכל דפי ה-HTML ונדחף ל-GitHub Pages.
- **[Antigravity]** 2026-12-20: הועלתה מצגת שבוע 1 בגלים ("פולסים חד־ממדיים") אל `files/waves/week1-1d-pulses.pdf` ושולבה בלשונית המצגות של פרק `גלים מכניים` (`mechanical_waves` ב-`data/content.js`). הועלה `?v=19` ל-`content.js` בכל דפי ה-HTML ונדחף ל-GitHub Pages.
