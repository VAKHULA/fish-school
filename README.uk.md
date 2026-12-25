[English](README.md) · **Українська**

# fish-school

Невелика зграя рибок із кілець плаває екраном. Клацніть або торкніться будь-де, і всі рибки 2 секунди плистимуть до цієї точки.

Чистий HTML і Canvas в одному файлі. Без бібліотек і без збирання: Yarn потрібен лише для локального dev-сервера.

<p align="center">
  <a href="https://vakhula.github.io/fish-school/">
    <img src="fish.webp" alt="Зграя рибок із кілець: відкрити живу версію" width="100%">
  </a>
</p>

**Превʼю:** https://vakhula.github.io/fish-school

**Код:** https://github.com/VAKHULA/fish-school

**Натхнення:** відео [A simple procedural animation technique](https://youtu.be/qlfh_rv6khY?si=00ENn64RoiVAAJLo) від argonaut

```
index.html     увесь проєкт: сторінка, симуляція і малювання
404.html       сторінка «не знайдено»
fish.webp      зациклена анімація для цього README
package.json   dev-сервер (five-server)
.nvmrc         версія Node.js (26)
.nojekyll      каже GitHub публікувати файли як є
```

## Як це працює

- **Тіло:** кожна рибка є ланцюжком із 12 суглобів, який рахується від голови до хвоста, з інерцією та обмеженням згину: товста передня частина жорстка, тонкий хвіст гнучкий.
- **Зіткнення:** рибки не пропливають крізь себе, одна одну чи краї екрана.
- **Поведінка:** кожна рибка пливе від однієї випадкової точки до наступної, випадково змінює темп і відвертає від інших рибок та країв.
- **Час:** симуляція робить рівно 60 кроків на секунду, тому однаково поводиться на екранах 60 Гц і 120 Гц.

## Налаштування

Це константи на початку скрипта в `index.html`. Найкорисніші:

| Константа | Значення | Що змінює |
| --- | --- | --- |
| `FISH_COUNT` | `6` | кількість рибок |
| `SCALE` | `0.25` | середній розмір рибки |
| `SIZE_VARIATION` | `0.2` | розкид розмірів, ±20% |
| `SPEED` | `12` | звичайна швидкість (залежить і від розміру рибки) |
| `MIN_PACE`, `MAX_PACE` | `0.5`, `1.8` | найповільніший і найшвидший темп, частка від `SPEED` |
| `CALL_STEPS` | `120` | скільки рибки пливуть на клік, у кроках (60 = 1 с) |

## Dev-сервер

Потрібні Node.js 26 і Yarn. Якщо у вас nvm, перемкніться на потрібну версію Node.js у папці проєкту:

```sh
nvm use
```

Один раз встановіть залежності:

```sh
yarn install
```

Потім запускайте:

```sh
yarn dev
```

Відкриється `http://localhost:3000`, і сторінка перезавантажуватиметься щоразу, коли ви зберігаєте файл.

## Публікація

Один раз:

1. Створіть публічний репозиторій `fish-school` на github.com і запуште файли:
   ```sh
   git init -b main
   git add -A && git commit -m "Перша версія"
   git remote add origin https://github.com/VAKHULA/fish-school.git
   git push -u origin main
   ```
2. На GitHub відкрийте Settings → Pages → *Deploy from a branch* → `main` → `/ (root)` → Save.

Далі публікуйте кожну зміну так:

```sh
git add -A && git commit -m "Що змінилось" && git push
```

Якщо репозиторій називатиметься інакше або сайт матиме власний домен, змініть посилання `/fish-school/` у `404.html`.

## Подяки

- Рух: стаття [Constraints](https://zalo.github.io/blog/constraints/) від zalo.
- Ширина тіла й обмеження згину: [animal-proc-anim](https://github.com/argonautcode/animal-proc-anim) від argonaut, ліцензія MIT. Її текст наприкінці `index.html`.
- Структура проєкту: [github-pages-starter](https://github.com/VAKHULA/github-pages-starter).
