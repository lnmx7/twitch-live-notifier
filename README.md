# Twitch Live Notifier for Discord

> Checks every minute whether the streamer started streaming and sends one notification to the channel you choose with the game name, viewer count and stream preview. Requires Node 18 or newer.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/twitch-live-notifier)

**Language:** JavaScript  
`Discord` `discord.js` `Twitch` `Notifications` `Streaming` `Bot` `Code`

## 🚀 Setup
1. Create an app at https://dev.twitch.tv/console and put `TWITCH_ID` and `TWITCH_SECRET` in your environment variables
2. Put the code in a `twitch-live.js` file, change `CHANNEL_ID` and `STREAMER`, and call it once the bot is ready: `client.once('ready', () => require('./twitch-live')(client));`
3. Start with {{Run command}}

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. أنشئ تطبيق في https://dev.twitch.tv/console وضع `TWITCH_ID` و`TWITCH_SECRET` في متغيرات البيئة
2. ضع الكود في ملف `twitch-live.js`، غيّر `CHANNEL_ID` و`STREAMER`، واستدعه بعد جاهزية البوت: `client.once('ready', () => require('./twitch-live')(client));`
3. شغّل {{أمر التشغيل}}

## 💻 Code

See [`twitch-live.js`](twitch-live.js).

## 📝 بالعربي

**كود إشعار بث تويتش في ديسكورد**

يفحص كل دقيقة إذا كان الستريمر بدأ البث، ويرسل إشعار مرة واحدة في روم تحدده مع اسم اللعبة وعدد المشاهدين وصورة البث. يحتاج Node 18 أو أحدث.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/twitch-live-notifier/releases)
