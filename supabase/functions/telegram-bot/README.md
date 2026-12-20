# ربات تلگرام «سبزینه» — نسخه‌ی زنده

این فایل **کد واقعی ربات روی سرور** است، نه یک نمونه.

- جایی که اجرا می‌شود: Supabase Edge Function با نام `telegram-bot`
  در پروژه‌ی `duriybbjwnjyeyoirgpa` (همان «Sanat Sabz»).
- آدرس وب‌هوک:
  `https://duriybbjwnjyeyoirgpa.supabase.co/functions/v1/telegram-bot`
- دقیقاً از همان دیتابیسی می‌خواند که سایت Vercel
  (`https://sanat-sabz-erp.vercel.app`) از آن می‌خواند.
  پس عددهای ربات و عددهای سایت از یک منبع می‌آیند.

## توکن و رمزها
توکن ربات و رمز وب‌هوک در جدول `bot_config` (ردیف `main`) نگهداری می‌شوند،
نه در این فایل و نه در متغیرهای محیطی. هیچ رمزی داخل این مخزن نیست.

## نکته‌ی امنیتی
رمز وب‌هوک (`bot_config.webhook_secret`) یک بار در خروجی یک ابزار دیده شد.
بهتر است عوض شود: در BotFather دستور `/revoke`، سپس ثبت دوباره‌ی وب‌هوک با
`secret_token` تازه و به‌روزرسانی همان مقدار در `bot_config`.

## استقرار نسخه‌ی جدید
هر تغییری در `index.ts` باید دوباره روی Supabase مستقر شود
(Edge Functions → telegram-bot). فایل داخل مخزن به تنهایی ربات را عوض نمی‌کند.
