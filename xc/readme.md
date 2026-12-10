بر اساس `popup.html` و کتابخانه `jalalidatepicker` — چون `popup.js` را نفرستادی، این جدول «حداقل روت‌های لازم و پیشنهادی» برای بک‌اند است. اگر `popup.js` را بفرستی می‌توانم دقیقاً با نام فیلدهای همان فایل تطبیق بدهم.

| # | کاربرد در UI | متد | مسیر پیشنهادی | ورودی | خروجی | احراز هویت | توضیح |
|---|---|---|---|---|---|---|---|
| 1 | ورود کاربر (`loginBtn`) | `POST` | `/api/auth/login` | `{ username, password }` | `{ token, user: { id, name, username } }` | ❌ | توکن را در `localStorage` ذخیره کن. |
| 2 | بازیابی کاربر فعلی (`userDisplay`) | `GET` | `/api/auth/me` | — | `{ id, name, username }` | ✅ | اختیاری ولی برای رفرش پاپ‌آپ و نمایش نام کاربر لازم است. |
| 3 | خروج (`logoutBtn`) | `POST` | `/api/auth/logout` | — | `204` یا `{ success: true }` | ✅ | اگر JWT stateless است، فقط سمت کلاینت توکن پاک شود؛ این روت اختیاری است. |
| 4 | پر کردن `newProjectSelect` | `GET` | `/api/projects` | — | `[{ id, name }]` | ✅ | لیست پروژه‌ها برای سلکت پروژه. |
| 5 | پر کردن `newTaskSelect` بعد از انتخاب پروژه | `GET` | `/api/projects/{projectId}/tasks` | `projectId` در مسیر | `[{ id, title, projectId }]` | ✅ | با تغییر پروژه صدا زده شود. جایگزین: `GET /api/tasks?projectId=...` |
| 6 | ساخت تسک جدید (`addTaskBtn`) | `POST` | `/api/tasks` | `{ projectId, title }` | `{ id, projectId, title }` | ✅ | بعد از ساخت، لیست تسک‌های همان پروژه دوباره گرفته شود. |
| 7 | ثبت نهایی زمان (`submitLogBtn`) | `POST` | `/api/time-logs` | `{ startAt, endAt, durationSeconds, projectId, taskId, note? }` | `{ id, startAt, endAt, durationSeconds, projectId, taskId }` | ✅ | `startAt` و `endAt` احتمالاً به فرمت جلالی `YYYY/MM/DD HH:mm:ss` هستند. بهتر است بک‌اند `durationSeconds` را هم دوباره محاسبه/اعتبارسنجی کند. |
| 8 | نمایش لاگ‌های اخیر (`recentLogListContainer`) و دکمه بروزرسانی | `GET` | `/api/time-logs?limit=10&page=1&sort=desc` | کوئری‌های `limit`, `page`, `sort` | `{ items: [{ id, projectName, taskTitle, startAt, endAt, durationSeconds }], total, page }` | ✅ | دکمه `refreshLogsBtn` همان این روت را دوباره صدا می‌زند؛ روت جدا لازم نیست. |
| 9 | ویرایش لاگ در لیست (`log-item.editing`) | `PATCH` | `/api/time-logs/{id}` | `{ startAt?, endAt?, durationSeconds?, projectId?, taskId?, note? }` | لاگ به‌روزرسانی‌شده | ✅ | اگر ویرایش کامل است از `PUT` هم می‌شود استفاده کرد. |
| 10 | حذف لاگ از لیست | `DELETE` | `/api/time-logs/{id}` | `id` در مسیر | `204` یا `{ success: true }` | ✅ | برای حذف لاگ‌های ثبت‌شده. |
| 11 | دریافت یک لاگ برای ویرایش | `GET` | `/api/time-logs/{id}` | `id` در مسیر | یک لاگ کامل | ✅ | اختیاری؛ اگر داده‌های لیست برای فرم ویرایش کافی باشد لازم نیست. |
| 12 | شروع/توقف تایمر سمت سرور | `POST` | `/api/timers/start` و `/api/timers/{id}/stop` | `{ projectId?, taskId? }` / — | `{ timerId, startedAt }` / `{ endedAt, durationSeconds }` | ✅ | اختیاری. در UI فعلی تایمر احتمالاً سمت کلاینت است و فقط «ثبت نهایی» به بک‌اند می‌رود. |
| 13 | ساخت پروژه جدید | `POST` | `/api/projects` | `{ name }` | `{ id, name }` | ✅ | در UI فعلی دکمه‌ای برای ساخت پروژه نیست؛ فقط اگر بخواهی اضافه کنی. |

### نکات قرارداد API

- هدر احراز هویت:  
  `Authorization: Bearer <token>`
- فرمت تاریخ جلالی پیشنهادی:  
  `YYYY/MM/DD HH:mm:ss` مثل `1403/05/12 14:30:00`
- بهتر است بک‌اند `durationSeconds` را از `startAt` و `endAt` دوباره محاسبه کند تا داده دستکاری‌شده ثبت نشود.
- خطاها بهتر است ساختار یکسان داشته باشند:  
  `{ success: false, message: "...", errors: {...} }`
- اگر این پاپ‌آپ داخل Chrome Extension اجرا می‌شود، بک‌اند باید CORS را برای Origin افزونه و هدر `Authorization` مجاز کند.
- روت‌های 2، 3، 11، 12 و 13 اختیاری هستند؛ روت‌های 1، 4، 5، 6، 7، 8، 9 و 10 برای عملکرد اصلی UI ضروری‌اند.