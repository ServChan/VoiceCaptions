<p><img src="src/client/resources/assets/voicecaptions/icon.png" width="64" height="64" alt=""></p>

# Voice Captions

**Minecraft 26.3 · Fabric · Java 25 · Plasmo Voice 2.1.17+ · только клиент**

Субтитры над говорящим игроком вместо строки в общем чате. Подходит, если расслышать фразу трудно, а читать ее удобнее прямо рядом с собеседником. Мод распознает уже полученный голос Plasmo Voice, а не заменяет голосовой чат.

[Быстрый старт](#быстрый-старт) · [Установка](#установка) · [Руководство](docs/USER_GUIDE_RU.md) · [English guide](docs/USER_GUIDE_EN.md) · [Сообщить о проблеме](https://github.com/ServChan/VoiceCaptions/issues)

## Быстрый старт

1. В игре введи `/voicecaptions` или открой **Mod Menu → Voice Captions**.
2. Оставь режим **Авто**. Он использует локальный FastFlowLM, если тот уже запущен, или локальный Whisper на видеокарте. Для второй схемы на Windows x64 нажми **Скачать для видеокарты**. Если пользуешься отдельным сервером распознавания, задай его адрес в режиме **Свой сервер**.
3. Нажми **Проверить сервер**, чтобы увидеть ответ движка. Команда `/voicecaptions test Всем привет` рисует пример облака без записи и распознавания звука. Если рядом никого нет, посмотри на него от третьего лица (`F5`).
4. На вкладке **Вид** подстрой размер, число строк, фон и время показа. Команда `/voicecaptions toggle` включает и выключает субтитры; для этого же действия можно назначить клавишу в настройках управления Minecraft.

| Что нужно | Куда идти |
| --- | --- |
| Проверить выбранный движок | `/voicecaptions check` |
| Посмотреть состояние установки | `/voicecaptions engine` |
| Ограничить субтитры прямой видимостью | **Вид** → отключить показ сквозь стены |
| Разобраться с моделью или FastFlowLM | [Установка и диагностика](docs/USER_GUIDE_RU.md) |

При локальном распознавании движок работает на твоем компьютере. В режиме **Свой сервер** аудиофрагменты передаются по адресу, который ты указал.

## Как это работает

Это **иллюстрации, не скриншоты**. Первая показывает идею облака рядом с говорящим, вторая схематично описывает локальный путь от Plasmo Voice к субтитру. [Редактируемые исходники PhotoCraft](docs/media/source).

![Иллюстрация расположения субтитра рядом с говорящим игроком](docs/media/01-speaker.png)

![Plasmo Voice передает фразу локальному Whisper, Voice Captions показывает текст в игре](docs/media/02-local-flow.png)

## Кадр из игры

Окно настроек в отдельном тестовом профиле Minecraft 26.3. На кадре только встроенные настройки, без мира, записи голоса и подключения к серверу.

![Реальный экран настроек Voice Captions, вкладка «Распознавание»](docs/media/03-settings-game.png)

[Вкладка «Вид» при 320×240 GUI-пикселей](docs/media/04-appearance-compact-game.png)

## Установка

Установи **Fabric Loader 0.19.3 или новее**, **Fabric API** и [Plasmo Voice 2.1.17 или новее](https://modrinth.com/mod/plasmo-voice) для Minecraft 26.3. Mod Menu необязателен. Voice Captions ставится только на клиент.

В этой ветке кандидат **1.1.2-rc.1**; публичная основная ветка содержит **1.1.1**. Готовый JAR в GitHub Releases не опубликован. Для локальной сборки кандидата с Java 25:

```powershell
.\gradlew.bat build
```

В `mods/` копируй `build/libs/voice-captions-1.1.2-rc.1-mc26.3-fabric.jar`, не `-sources.jar`.

## English

Voice Captions adds subtitles next to the speaking player in Plasmo Voice. Run `/voicecaptions` to configure recognition and appearance, `/voicecaptions check` to check the engine, or `/voicecaptions test [text]` to preview a bubble without recording sound. Audio is processed on your PC in local modes; custom-server mode sends audio to the endpoint you configure.

This branch contains the **1.1.2-rc.1** candidate. The public base is **1.1.1**, with no GitHub release binary. Build with Java 25 and the included wrapper, then install the runtime JAR alongside Fabric API and Plasmo Voice. The two plates above are illustrations, not in-game captures. [Full guide](docs/USER_GUIDE_EN.md) · [Report an issue](https://github.com/ServChan/VoiceCaptions/issues).

License: [MIT](LICENSE).
