# Changelog

Составлен по истории `git log`. / Compiled from the `git log` history.

## Русский

### 1.1.1 (2026-10-05)

- **Отсутствие движка видно сразу**: при входе в мир прогрев сообщает, что движка для GPU нет. В чате появляются кликабельные ссылки [Download for GPU] и [Settings], пузырь говорящего пишет «speech is not recognized» вместо бесконечных точек, а чат подтверждает окончание, сбой или отмену загрузки.
- При изменении настроек движка устаревшая ошибка сбрасывается и прогрев запускается заново; смена модели GPU больше не конфликтует с фоновой остановкой движка.
- **Логи** (2026-10-10): весь вывод идёт через общий класс ModLog: цветной тег мода, причина сбоя в самой строке, стек только для ошибок, повторы одного предупреждения записываются один раз.

### 1.1.0 (2026-10-05)

- **Автовыбор NPU или GPU**: речь уходит на сервер FastFlowLM, если он слушает `127.0.0.1:52625`; иначе запускается `whisper-server` (whisper.cpp 1.8.4, Vulkan) дочерним процессом на свободном локальном порту.
- Среда и выбранная модель скачиваются только по кнопке в настройках или командой, проверяются по размеру и SHA-256 и идут через системный прокси Windows или прокси из окружения, при неудаче напрямую.
- При входе в мир движок прогревается секундой тишины; оставшиеся процессы завершаются при запуске.

### 1.0.0 (2026-10-04)

- Первая версия: аддон Plasmo Voice собирает декодированный голос по говорящим, режет его на фразы и отправляет WAV 16 кГц на локальный OpenAI-совместимый сервер Whisper (по умолчанию FastFlowLM на Ryzen AI NPU). Распознанный текст показывается пузырём над головой говорящего, с переносом строк и ограничением размера.

## English

### 1.1.1 (2026-10-05)

- **A missing engine is obvious in game**: on world join the warm-up reports a missing GPU engine right away. The chat notice carries clickable [Download for GPU] and [Settings] links, the speaker bubble shows "speech is not recognized" instead of endless dots, and chat confirms when the download finishes, fails or is cancelled.
- Changing engine settings clears the stale problem and warms up again; a GPU model switch no longer races a background engine stop.
- **Logging** (2026-10-10): all output goes through the shared ModLog class: a coloured mod tag, the failure reason inline, stack traces only for errors, a repeating warning logged once per cause.

### 1.1.0 (2026-10-05)

- **Automatic NPU or GPU selection**: speech goes to the FastFlowLM server when it listens on `127.0.0.1:52625`; otherwise `whisper-server` (whisper.cpp 1.8.4, Vulkan) starts as a child process on a free loopback port.
- The runtime and the chosen model are downloaded only from the settings button or command, verified by size and SHA-256, and fetched through the Windows system or environment proxy with a direct fallback.
- The engine warms up with one second of silence on world join; leftover processes are killed on start.

### 1.0.0 (2026-10-04)

- First version: a Plasmo Voice addon collects decoded voice per speaker, cuts it into phrases and sends 16 kHz WAV to a local OpenAI-compatible Whisper server (FastFlowLM on the Ryzen AI NPU by default). Recognized text appears in a wrapped, size-capped bubble above the speaker's head.
