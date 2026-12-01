# Craft-программы

На 2026-12-01 в каталоге лаунчера 18 официальных программ и 3 сторонние (community).
Каждая повторяет известный профессиональный продукт. Написаны с нуля на Rust, лицензия
Apache-2.0 (у некоторых MIT или Apache-2.0). Каталог лаунчера — подписанный
`https://getartcraft.com/launcher-catalog.toml` (id, репозиторий, издатель, описание).

Что добавилось после 2026-10-25 (по каталогу и релизам, 2026-12-01):

| Программа | Аналог | Версия | Для чего нам |
|---|---|---|---|
| [AniCraft](https://github.com/storytold/anicraft) | Adobe Animate | 0.3.0 | 2D-векторная анимация: motion- и shape-tween, кости с IK и пружинами, warp-булавки, камера, **`sound.lip_sync`** (липсинк по звуку), трассировка растра, импорт `.fla` и SVG, экспорт видео, Lottie, спрайт-листа, GIF/APNG/WebP. 406 команд, CLI и MCP (`anicraft-cli mcp`). Проверена только справка CLI |
| [TextureCraft](https://github.com/storytold/texturecraft) | Substance Painter | 0.6.1 | Рисование текстур по 3D-модели |
| [MaterialCraft](https://github.com/storytold/materialcraft) | Substance Designer | 0.4.1 | Процедурные материалы на нодах |
| [Craft Anything](https://github.com/storytold/craft-anything) | — | 0.6.1 | Изучает чужой сайт, программу или игру и поручает агенту-программисту собрать свою версию |
| StencilCraft | Cricut Design Space | — | Подготовка к резке винила и лазеру, релизов нет |
| SolidCraft (community, Tangency Labs) | SolidWorks | 0.53.0 | Параметрический 3D CAD |
| MailCraft (community, UCS Labs) | Outlook | 0.16.0 | Почта, календарь, контакты. Для видео не нужна |
| NoteCraft (community, AlienTech) | OneNote | — | Заметки |

Рядом с лаунчером лежит `craft-ai-mcp.exe` (0.1.0): **один MCP-сервер на все программы**, 4
инструмента (`craft_list_apps`, `craft_find_tools`, `craft_describe_tool`, `craft_call_tool`).
Пока выключен: «AI agents are turned off… Turn on ArtCraft Launcher › Settings › AI agents ›
Let AI agents use Craft apps» (проверено 2026-12-01). Подробнее в [mcp.md](mcp.md).

Общее для всех программ:

- Windows, macOS, Linux, FreeBSD и браузер (WebAssembly).
- Бесплатно, без аккаунта и подписки.
- Каждое действие — команда из общего списка (400–650+ команд). Её можно вызвать из
  интерфейса, через CLI, через JSON-канал управления или через **MCP**. Значит, агент
  может делать всё, что делает человек. Подробнее в [mcp.md](mcp.md).
- **Альфа.** Работает, но заменой оригиналу для ежедневной работы пока не стала. У
  каждого репозитория есть `ROADMAP.md` и `docs/gaps.md` со списком того, чего не хватает.

Версии ниже — на 2026-10-25.

## Видео, фото, эффекты, графика

| Программа | Аналог | Версия | Для чего | Пример |
|---|---|---|---|---|
| [EffectCraft](https://github.com/storytold/effectcraft) | After Effects | 0.17.0 | Моушн-графика и композитинг: слои, ключевые кадры, маски, эффекты (Warp, Turbulent Displace, Fractal Noise, цветокоррекция), puppet-пины, выражения на JS (`wiggle`, `loopOut`), трекинг. Импорт и экспорт **Lottie**. Видео с прозрачностью: ProRes 4444, WebM VP9. Проект хранится в JSON (`.ecproj`). Кодеки свои, без FFmpeg | Анимированная заставка, плашка «подпишись», экспорт в Lottie для сайта или Remotion |
| [FilmCraft](https://github.com/storytold/filmcraft) | Premiere / Final Cut | 0.13.0 | Нелинейный монтаж, цвет (Lumetri), звук. Свои кодеки H.264, HEVC, ProRes, AAC. Обмен проектами через FCP 7 XML. Больше 650 команд | Ролик из нескольких клипов с цветокоррекцией и сведением звука |
| [PhotoCraft](https://github.com/storytold/photocraft) | Photoshop | 0.15.1 | Слои, маски, корректирующие слои, текст, фигуры, лечащая кисть, штамп, Content-Aware. Открывает и сохраняет настоящие PSD. Больше 500 команд. Генеративных ИИ-функций пока нет | Ретушь, коллаж, открыть чужой PSD |
| [LightCraft](https://github.com/storytold/lightcraft) | Lightroom | 0.14.0 | Каталог, проявка RAW, недеструктивная правка, локальные маски, пресеты, лица. ИИ-маски через SAM 3 и ИИ-шумодав — необязательные, модели ставятся отдельно | Обработать съёмку одним пресетом, затемнить небо маской |
| [VectorCraft](https://github.com/storytold/vectorcraft) | Illustrator | 0.17.0 | Векторная графика. SVG, PDF, `.ai`, EPS, DXF, EMF. Готовность около 65% | Логотип, иконки, постер |
| [DesignCraft](https://github.com/storytold/designcraft) | InDesign | 0.13.0 | Вёрстка страниц и макетов. Файлы InDesign читает [indd-utils](https://github.com/storytold/indd-utils) | Буклет, журнал, меню |
| [FigCraft](https://github.com/storytold/figcraft) | Figma | 0.10.0 | Дизайн интерфейсов, компоненты, прототипы, генерация React-кода | Макет приложения с кликабельным прототипом |
| [AniCraft](https://github.com/storytold/anicraft) | Adobe Animate | — | На 2026-10-25 была заготовкой; с 0.1.0 (2026-11-11) полноценная программа, см. таблицу выше | — |

## Остальные

| Программа | Аналог | Пример |
|---|---|---|
| [SoundCraft](https://github.com/storytold/soundcraft) | Pro Tools | Запись и сведение звука |
| [CADCraft](https://github.com/storytold/cadcraft) | AutoCAD | Чертёж DWG/DXF |
| [PdfCraft](https://github.com/storytold/pdfcraft) | Acrobat | Читать, править, подписывать PDF |
| [WordCraft](https://github.com/storytold/wordcraft) | Word | Документы .docx |
| [GridCraft](https://github.com/storytold/gridcraft) | Excel | Таблицы и формулы |
| [DeckCraft](https://github.com/storytold/deckcraft) | PowerPoint | Презентации |

## Новое в версиях ноября 2026

Проверено 2026-12-01 на EffectCraft 0.26.0, FilmCraft 0.21.0, PhotoCraft 0.23.1,
VectorCraft 0.25.1, SoundCraft 0.21.0 (пробы в `sandbox/whats-new/`). Что не помечено
«проверено», взято из списка команд `<app>-cli commands` и заметок к релизам.

**EffectCraft** (766 команд, 308 эффектов):

- Шаблоны Essential Graphics: контролы `essential.*`, файл `.ectemplate`, рендер из CLI
  `render --template T.ectemplate --values V.json` — **проверено**. 8 встроенных шаблонов
  (`templates.list`): Lower Third, Title Card, Logo Reveal, Kinetic Type, Social Square,
  Vertical 9:16 Story, Slideshow, 3D Text Orbit.
- Roto Brush на SAM 2.1 / MobileSAM (`roto.*`) — **проверено** на мультяшном кадре: вырезает
  героя почти целиком с одного мазка, чего не умел PhotoCraft. Трекинг лица MediaPipe
  (`face.model.*`, `track.mask {method: faceOutline}`), Warp Stabilizer, трекинг камеры.
- Пресеты анимации текста `layer.applyTextPreset` (typewriter и ещё 7) — **проверено**.
- `layer.quickSetAnchor` и Lottie `textAsShapes` — **проверено**, снимают две старые ловушки
  (точка привязки после замены картинки, шрифт в Lottie).
- 3D: слои-модели `.gltf/.glb/.obj/.stl/.fbx` (`layer.newModel`), примитивы, Advanced 3D, свет.
- Импорт и экспорт `.aep` (After Effects), экспорт таймлайна в Premiere XML / FCPXML / OTIO.
- `layer.unprecompose`, `layer.autoTrace`, `motion.sketch`.

**FilmCraft** (748 команд):

- Расшифровка Whisper (`transcript.generate`, модели tiny/base/small 150–970 МБ, скачиваются
  командой `transcript.downloadModel`), монтаж по тексту: `transcript.removePauses`,
  `transcript.removeFillers`, `transcript.extract`, субтитры `transcript.createCaptions`.
- Встроенная озвучка `tts.*`: робот-голос без скачивания или Kokoro-82M (335 МБ, Apache-2.0),
  **только английский** (`tts.voices`, проверено). Пауза в тексте — `[pause 1s]`.
- `clip.sceneEditDetection` (резать длинный клип по сменам планов), `essentialSound.*`
  (шумодав, автодакинг музыки под голос `generateDucking`), `lumetri.applyMatch`, пресеты
  экспорта TikTok / Reels / Shorts, запись закадра `audio.voiceover.*`.

**SoundCraft** (485 команд): MIDI и встроенные инструменты (`subtractive_synth`, `drum_synth`,
`sampler`), хостинг VST3/CLAP, `edit.strip_silence`, `file.bounce_stems`, импорт видео.

**VectorCraft** (1641 команда): переменные и наборы данных (`variable.*`, `dataset.*`,
импорт CSV) — пакет одинаковых карточек с разным текстом и картинками; графики `graph.*`;
3D-эффекты на группах; библиотеки кистей и символов.

**PhotoCraft**: `select.sky`, `paint.remove`, `paint.contentAwareMove`, импорт экшенов
Photoshop `.atn`, Liquify.

Ловушки (проверено 2026-12-01):

- JS-скрипт EffectCraft не пишет файлы без настройки Allow Scripts to Write Files.
  Экспортировать шаблоны и прочее — командами через `effectcraft-cli run <id> <json>`.
- Во встроенных шаблонах слой «Preview Background (delete over footage)»: удалить
  (`edit.clear`), иначе ProRes с альфой непрозрачный.
- SAM 2.1 нельзя скачать из программы, только `roto.model.install` из файла.
- `textAsShapes` запекает текст на момент 0: аниматоры текста пропадают.

## ИИ в Craft-программах

Облачной генерации за деньги **нет**. Всё, что есть, необязательное и работает на
своём компьютере (на 2026-12-01 ещё Whisper и Kokoro в FilmCraft, SAM 2 и MediaPipe в
EffectCraft — см. выше):

- LightCraft: выделение объектов (SAM 3), ИИ-шумодав. Веса ставятся отдельно.
- FilmCraft: распознавание речи, по умолчанию выключено.
- PhotoCraft: генеративных функций пока нет, авторы называют это главным пробелом.

Проверено 2026-11-03 на мультяшных кадрах канала (PhotoCraft 0.16):

- «Удалить фон» (`layer.removeBackground`) из такого кадра берёт только лицо героя. Героя целиком
  вырезает бесплатная модель rembg `isnet-anime`, но иногда вместе с куском фона.
- Content-Aware Fill (заливка с учётом содержимого) через MCP работает после выделения лассо
  (`select.lasso`), но на больших дырах дорисовывает чужие предметы. Убрать героя из кадра
  лучше правкой того же кадра в Gemini: фон остаётся на месте до долей пикселя.

Общий модуль [craft-ai-integrations](https://github.com/storytold/craft-ai-integrations)
(черновик) — одно ИИ-подключение на все программы. Можно подставить свой ключ
OpenAI-совместимого API, FLUX (Black Forest Labs), Gemini (Vertex), Seedance (BytePlus),
API-ключ ArtCraft или локальный ComfyUI и SAM. Платить придётся, только если сами
подключите платный сервис.

## Установка: ArtCraft Launcher

[storytold/craft-launcher](https://github.com/storytold/craft-launcher). Одно окно, из
которого ставятся и обновляются все 13 программ. Лаунчер сам выбирает сборку под ОС и
процессор и сверяет SHA-256. Интерфейс есть на русском.

- Windows x64: [artcraft-launcher-0.7.0-windows-x64.msi](https://github.com/storytold/craft-launcher/releases/download/v0.7.0/artcraft-launcher-0.7.0-windows-x64.msi)
  (или portable.zip). Свежие версии: [releases/latest](https://github.com/storytold/craft-launcher/releases/latest).
- Каждую программу можно скачать и отдельно, с её страницы релизов (`.msi` или portable.zip).
- Сам ArtCraft лаунчер не ставит, его качают с getartcraft.com.
