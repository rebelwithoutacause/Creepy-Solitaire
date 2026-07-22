# 🎃 Creepy Solitaire

**Haunted Solitaire — Halloween Edition**

Браузърна игра на пасианс тип **Клондайк** (Klondike Solitaire), обвита в Halloween/хоръри визуален стил — тъмна тема, шрифт "Creepster", кървави капки, призрачни съобщения и анимации.

Изцяло клиентско приложение — само отваряш `index.html` в браузър, без сървър, без build стъпка, без инсталация на пакети.

---

## 1. Общ преглед

`Creepy Solitaire` е класически Klondike пасианс с Halloween тематика. Проектът е самостоятелен и статичен — не изисква сървър, build стъпка или инсталация на пакети.

Репото съдържа само 4 файла, качени с **един-единствен commit**, т.е. няма history на разработка, branches, issues или CI — типично за бързо качен/генериран учебен или demo проект.

---

## 2. Структура на файловете

```
Creepy Solitaire/
├── index.html                  # Цялата логика на играта (HTML + вграден JS) — 1391 реда
├── styles.css                  # Всички стилове и анимации — 761 реда
├── halloween.jpg                # Декоративно изображение
└── scary-happy-halloween.jpg    # Декоративно изображение (показва се между тестето и фондацията)
```

Няма `package.json`, няма build tool (Webpack/Vite/др.), няма тестове, няма `.gitignore`, няма LICENSE файл.

Единствената външна зависимост е Google Fonts CDN за шрифта **Creepster**:
```css
@import url('https://fonts.googleapis.com/css2?family=Creepster&display=swap');
```

---

## 3. Стек и архитектура

| Слой | Технология |
|---|---|
| Разметка | Чист HTML5 |
| Стилове | Чист CSS3 (custom properties, keyframe анимации, media queries за responsive) |
| Логика | Vanilla JavaScript (ES6+), всичко в **едно IIFE** (`(function(){ ... })()`) вътре в `<script>` таг в `index.html` |
| Persistence | `localStorage` (статистика/резултати, ключ `hauntedSolitaireStats`) |
| Рендиране | Императивен DOM manipulation (`innerHTML`, `createElement`) — без framework (React/Vue/etc.) |

Целият state на играта се пази в един обект `gameState`:
```js
let gameState = {
  deck: [], stock: [], waste: [],
  foundations: [[], [], [], []],
  tableau: [],
  selected: null,
  autoMove: false,
  isDarkMode: true,
  moveCount: 0,
  startTime: null
};
```

Архитектурата следва прост "render on state change" модел: всяка мутация на `gameState` е последвана от ръчно извикване на `render()`, което презаписва DOM-а на stock/waste/foundations/tableau наново (`renderStock`, `renderWaste`, `renderFoundations`, `renderTableau`).

---

## 4. Игрови екрани и UI поток

1. **Intro Screen** (`#introScreen`) — начален екран с бутони: Start, Instructions, Score.
2. **Instructions Modal** — обяснение на правилата на Klondike.
3. **Scores Modal** — статистика (изиграни игри, спечелени, win rate) и списък с последните до 50 резултата, сортирани по брой ходове/време.
4. **Halloween Facts Modal** — 20 забавни факта за Halloween, чисто декоративно съдържание.
5. **Game Screen** (`#gameScreen`) — самата дъска: stock, waste, 4 фондации, 7 tableau колони, брояч на ходове и таймер.

Навигацията между екраните е чрез `classList` toggling на `.hidden`, без router.

---

## 5. Игрова логика (Klondike правила)

- Стандартно тесте от 52 карти (4 масти × 13 ранга), shuffle чрез Fisher–Yates (`utils.shuffle`).
- Раздаване: 7 tableau колони с нарастващ брой карти (1..7), само последната карта във всяка колона е лицева нагоре — стандартно Klondike раздаване.
- **Foundations:** приемат само аса първо, после нарастващо по маст (A→K).
- **Tableau:** builds надолу с редуващи се цветове (червено/черно), може да мести последователности от карти наведнъж (валидирано в `getMovingCards`).
- **Празна колона:** приема само крал (`K`).
- **Stock/Waste:** клик върху тестето тегли карта към отпадъчната купчина; когато тестето свърши, "recycle" от waste обратно в stock (реплика ефект "The dead rise again...").
- Взаимодействие е **click-to-select / click-to-move**, не drag-and-drop:
  - Клик върху карта я селектира (оранжев outline).
  - Клик върху дестинация се опитва да премести селектираната карта/поредица.
  - Клик върху лицева-надолу горна карта я обръща.
- **Auto-move to foundation:** при клик върху карта, играта първо се опитва автоматично да я премести на фондация, ако е валидно (`tryAutoMoveToFoundation`) — с изкуствено улеснение, автоматично се местят карти с ранг ≤ 6.
- **"Spirit Guide" (Hint) бутон:** `findHint()` търси в ред: waste→foundation, tableau→foundation, tableau→tableau, и подсвектва картата с жълт border + pulse анимация за 3 секунди.
- **"Auto-Move" toggle бутон:** при активиране автоматично прави всички възможни ходове към фондациите на цикъл (максимум 50 хода за защита от безкраен loop).
- **Победа:** проверява се дали всичките 4 фондации имат по 13 карти → показва win overlay анимация ("🎃 VICTORY! 🎃"), спира таймера и записва резултата в `localStorage`.

---

## 6. Допълнителни функционалности

- **Таймер и брояч на ходове** — обновяват се на живо (`setInterval`, 1s tick).
- **Тъмен/светъл режим** (`themeBtn`) — превключва CSS филтри (`sepia`) и градиентен фон, не е истинска light theme, а "по-светла" версия на същата тъмна тема.
- **Клавиатурни shortcuts:**
  - `Ctrl/Cmd+N` — нова игра
  - `H` — hint
  - `A` — toggle auto-move
  - `Escape` — деселектиране
  - `Space` — тегли карта от stock
- **Touch/swipe поддръжка за мобилни устройства** — swipe надясно тегли карта, swipe наляво иска hint.
- **Персистентна статистика** в `localStorage`: брой изиграни игри, спечелени игри, win rate %, последните 50 резултата (дата, ходове, време, победа/загуба).
- **Атмосферни детайли:** случайни "spooky" съобщения за различни събития (нова игра, обръщане на карта, успешен ход, победа и т.н.) от предефинирани масиви в `MESSAGES`.

---

## 7. Визуален стил

- Тъмна, "хоръри" естетика: тъмночервено/лилаво градиенти, "дишащ" фон (`@keyframes breathe`), плаващи частици (`@keyframes float`), трепкащ текст (`flicker`, `ghostText`), капеща "кръв" анимация върху stock купчината (`.blood-drip`, `@keyframes drip`).
  Всички карти на гърба показват статичен череп 💀 (`SPOOKY_SYMBOL`).
- Шрифт "Creepster" за целия текст (хоръри стил).
- Responsive: media queries на 768px и 480px за по-малки размери на картите и spacing на мобилни устройства.
- Модалните прозорци (Instructions/Scores/Halloween Facts) използват fade/scale-in анимации.

---

## 8. Как да се стартира

Не е нужен build процес:

1. Клонирай репото:
   ```bash
   git clone https://github.com/rebelwithoutacause/Creepy-Solitaire.git
   ```
2. Отвори `Creepy Solitaire/index.html` директно в браузър (или го обслужи през прост локален сървър, ако искаш относителните пътища до изображенията/CSS да работят коректно откъм `file://`).

Няма нужда от `npm install` или каквато и да е зависимост извън интернет връзка за Google Fonts.

---

## 9. Известни ограничения / потенциални подобрения

- **Няма drag-and-drop** — само click-to-move взаимодействие.
- **Няма build/lint/test tooling** — целият JS е в един голям inline `<script>` блок (>1000 реда).
- **Няма LICENSE файл** — не е ясно под какъв лиценз е публикуван кодът.
- **Achievements/undo/redo липсват** — типични Klondike функции като "undo last move" не са реализирани.
- Стойността "auto-move до ранг 6 на фондация" е нестандартно правило, което улеснява играта спрямо класически Klondike (съзнателно design решение, но си струва да се отбележи, защото променя трудността).
