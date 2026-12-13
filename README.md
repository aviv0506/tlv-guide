# מה קורה בתל אביב

אתר: https://aviv0506.github.io/tlv-guide/

- `index.html`: העמוד
- `data.json`: התוכן (מה קורה בעיר + הכי טובים)
- `config.js`: כאן מדביקים את מפתח Google Maps כדי להציג דירוגים וכמות ביקורות על כל מקום

הדירוגים נמשכים בזמן אמת מ-Google Maps (Maps JavaScript API, Places). בדפדפן נשמרים רק מזהי המקומות.

## 💘 קבע דייט
לשונית שבודקת ביומני Google של שניכם מתי אתם פנויים בערב, ושולחת הזמנה ליומן.
כדי להפעיל: להדביק Client ID של Google (OAuth, סוג Web application, עם origin `https://aviv0506.github.io`) ב-`config.js`, ו-Google Calendar API צריך להיות מופעל בפרויקט.
