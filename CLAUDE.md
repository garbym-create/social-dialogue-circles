# הוראות לקלוד קוד

המטרה: לפרסם את הכלי "עדשה חברתית" ב-GitHub Pages.

1. ודא ש-gh מותקן ומחובר (`gh auth status`). אם לא – הפעל `gh auth login` והדרך את המשתמשת.
2. בתיקייה הזו: `git init`, `git add .`, `git commit -m "עדשה חברתית – גרסה ראשונה"`, ענף `main`.
3. צור מאגר ציבורי בשם `social-dialogue-circles` עם התיאור "עדשה חברתית – כלי לשיח צוות על פעלנות שיתופית" ודחוף אליו:
   `gh repo create social-dialogue-circles --public --source=. --push --description "..."`
4. הפעל GitHub Pages מענף main, תיקיית השורש:
   `gh api -X POST repos/{owner}/social-dialogue-circles/pages -f "source[branch]=main" -f "source[path]=/"`
5. המתן כדקה, בדוק עם `gh api repos/{owner}/social-dialogue-circles/pages` שהסטטוס built, ומסור למשתמשת את הקישור:
   `https://<owner>.github.io/social-dialogue-circles/`
6. אל תשנה את index.html. דבר עם המשתמשת בעברית.

עדכונים בעתיד: להחליף את index.html, ואז `git add . && git commit -m "עדכון" && git push`. האתר מתעדכן תוך דקה-שתיים.
