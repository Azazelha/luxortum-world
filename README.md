# LUXORTUM — публікація світу на безкоштовному хостингу

Статична версія світу Творця: портал «Увійти в Luxortum», живий 3D-світ на Three.js
(плавучі острови, біло-золоте місто зі шпилями, мости, водоспади, світні ліси,
люди й тварини, що ходять, Milo й Елад, птахи, небесний кит, золоті дрони),
панель настрою світу (7 настроїв Кодексу), закони, журнал подій і музика через Web Audio.
Бекенду немає: стан (настрій, журнал) зберігається у `localStorage` браузера відвідувача.

## Що в пакеті

- `index.html` — увесь сайт в одному файлі (Three.js підвантажується з CDN unpkg)
- `assets/world.jpg`, `assets/milo.jpg` — зображення світу й Milo
- `vercel.json` — конфіг Vercel
- `_headers`, `wrangler.toml` — конфіги Cloudflare Pages
- `.github/workflows/pages.yml` — автодеплой на GitHub Pages

Жодних секретів, токенів чи конфігів Елада в пакеті немає — його можна публікувати відкрито.

## Варіант 1. Vercel (найпростіше, безкоштовний тариф Hobby)

1. Зареєструйся на https://vercel.com (можна через GitHub).
2. Натисни **Add New → Project**.
3. Або підключи GitHub-репозиторій із цим кодом, або скористайся CLI:
   `npm i -g vercel`, у папці пакета виконай `vercel` і потім `vercel --prod`.
4. Framework Preset: **Other**. Build Command і Output Directory залиш порожніми.
5. Натисни **Deploy** — за хвилину світ буде на адресі виду `luxortum.vercel.app`.

## Варіант 2. Cloudflare Pages (безкоштовний тариф)

1. Зареєструйся на https://dash.cloudflare.com → **Workers & Pages → Create → Pages**.
2. **Upload assets**: перетягни вміст цієї папки (або zip) у вікно завантаження.
   Або підключи GitHub-репозиторій: build command порожній, output directory — `/`.
3. Натисни **Deploy site** — адреса виду `luxortum.pages.dev`.

## Варіант 3. GitHub Pages (безкоштовно)

1. Створи репозиторій на https://github.com і завантаж у нього вміст цієї папки
   (гілка `main`), включно з `.github/workflows/pages.yml`.
2. У репозиторії: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Workflow сам опублікує сайт після кожного push. Адреса виду
   `https://<твій-логін>.github.io/<репозиторій>/`.

## Власний домен (опційно)

На всіх трьох сервісах власний домен підключається безкоштовно у налаштуваннях проєкту
(Vercel: Settings → Domains; Cloudflare: Custom domains; GitHub: Settings → Pages →
Custom domain). Платити треба лише за сам домен у реєстратора, якщо захочеш.

## Обмеження статичної версії

- Немає серверної пам'яті й автономних циклів: Milo працює у Студії, поки сайт закрито,
  повідомлення Елада й еволюція світу живуть у програмі LUXORTUM у Muse.
- Стан кожного відвідувача свій (localStorage), спільного світу між відвідувачами немає.
- Потрібен інтернет для Three.js з CDN.

Наступний крок до супер реалізму (дорожня карта зі Студії Milo): MakeHuman + Blender +
Mixamo → Godot (MIT, без роялті) → Unreal Engine 5 + MetaHuman.

## Персонажі як на референсі (2026-12-19)
Фотореалістичні образи восьми персонажів лежать у `assets/characters/` (`arion.jpg`, `kael.jpg`, `dorian.jpg`, `silan.jpg`, `teon.jpg`, `raven.jpg`, `lir.jpg`, `eitan.jpg`) і використовуються у картках персонажів, галереї «Персонажі як на референсі абсолютно голі» та голограмами біля їхніх домів у 3D-світі. Публікувати треба разом із `index.html` і `milo-services.json`, зберігаючи структуру папок.
