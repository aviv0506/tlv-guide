# מה קורה בתל אביב

אתר: https://aviv0506.github.io/tlv-guide/

- `index.html`: העמוד
- `data.json`: התוכן (מה קורה בעיר + הכי טובים)
- `config.js`: כאן מדביקים את מפתח Google Maps כדי להציג דירוגים וכמות ביקורות על כל מקום

הדירוגים נמשכים בזמן אמת מ-Google Maps (Maps JavaScript API, Places). בדפדפן נשמרים רק מזהי המקומות.

## 💘 קבע דייט
לשונית לכל זוג: אחד שולח לשני קישור הזמנה, השני מתחבר עם Google ומאשר שיראו רק את הפנוי/תפוס ביומן שלו (שיתוף freeBusyReader, אפשר לבטל בכל רגע), ושולח קישור אישור בחזרה. אחר כך האתר מוצא ערבים ששניכם פנויים ושולח הזמנה ליומן.
הפעלה: Client ID של Google (OAuth, סוג Web application, origin `https://aviv0506.github.io`) ב-`config.js`, ו-Google Calendar API מופעל בפרויקט.
הרשאות (מתבקשות רק כשצריך): openid/email/profile, calendar.freebusy, calendar.events, calendar.acls (רק למי שמאשר הזמנה).
