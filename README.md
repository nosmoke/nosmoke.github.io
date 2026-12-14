# nosmoke.github.io

- `google8fa07ea9ede16436.html`: אימות הבעלות על הדומיין ב-Google Search Console.
- `__/auth/`, `__/firebase/init.json`: קבצי העזר של ההתחברות של Firebase לאפליקציה [weekly-meal-planner](https://github.com/nosmoke/weekly-meal-planner), כדי שההתחברות תעבור דרך `nosmoke.github.io` (ה-`authDomain` של האפליקציה). ה-workflow ‏`Sync Firebase auth helpers` מוריד אותם מ-`weekly-meal-planner-27213.firebaseapp.com` פעם בשבוע ומעדכן אם השתנו. אפשר גם להריץ אותו ידנית (Actions → Run workflow).
- `.nojekyll`: בלעדיו GitHub Pages מדלג על תיקיות שמתחילות בקו תחתון (`__`).
