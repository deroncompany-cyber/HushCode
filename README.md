# HushCode   
HushCode is a local AI agent for Windows with a built-in MCP server: 88 tools for files, shell, browser, GUI, media and Telegram. Works with OpenRouter, Groq and local models, with voice mode and an integrated editor. Ships as a single self-contained HushCode.exe — no .NET install or separate server needed.

Usage
Download HushCode.exe from the Releases page (latest release) and run it. No installation needed: .NET and the MCP server are bundled. On first launch the server is extracted to %USERPROFILE%\HushCodeRuntime.
Complete the short onboarding (or skip it).
Settings → Models: add a provider (OpenRouter, Groq, DeepSeek, OpenAI, Ollama…), paste your API key, pick a plan (free — only :free models), and optionally pin a model. The model can also be switched from the chip in the chat header. For offline use — Ollama at http://localhost:11434/v1.
Just type your task in the chat: the agent calls tools automatically and shows them as cards. Dangerous actions (file deletion, running commands, sending to Telegram) require confirmation. Sessions are saved automatically.
Voice — add a Groq key in the Voice section; Telegram — api_id, api_hash and phone number; editor — the button in the sidebar.
Network: no built-in VPN servers are included — use your own proxy or a system VPN. External MCP servers: HushCode.exe mcp add --transport http <name> <url>.
Offline checks: HushCode.exe --demo, --mock, --selftest.
Settings, keys and sessions live in %USERPROFILE%\HushCode\profile. Don't publish this folder — keys are stored in plain text.


HushCode — локальный ИИ-агент для Windows со встроенным MCP-сервером: 88 инструментов для файлов, терминала, браузера, GUI, мультимедиа и Telegram. Работает с OpenRouter, Groq и локальными моделями, есть голосовой режим и встроенный редактор. Поставляется одним self-contained HushCode.exe — .NET и отдельный сервер не нужны.

Использование
Скачайте HushCode.exe из раздела Releases (последний релиз) и запустите. Установка не нужна: .NET и MCP-сервер уже внутри. При первом запуске сервер распакуется в %USERPROFILE%\HushCodeRuntime.
Пройдите короткое знакомство (можно пропустить).
Настройки → Модели: добавьте провайдера (OpenRouter, Groq, DeepSeek, OpenAI, Ollama…), вставьте API-ключ, выберите тариф (бесплатный — только :free) и при необходимости закрепите модель. Модель также меняется чипом в шапке чата. Для офлайна — Ollama на http://localhost:11434/v1.
Пишите задачу в чат: агент сам вызывает инструменты и показывает их карточками. Опасные действия (удаление файлов, запуск команд, отправка в Telegram) требуют подтверждения. Сессии сохраняются автоматически.
Голос — ключ Groq в разделе «Голос»; Telegram — api_id, api_hash, телефон; редактор — кнопка в сайдбаре.
Сеть: встроенных VPN-серверов нет — укажите свой прокси или используйте системный VPN. Внешние MCP: HushCode.exe mcp add --transport http <name> <url>.
Проверка без сети: HushCode.exe --demo, --mock, --selftest.
Настройки, ключи и сессии — в %USERPROFILE%\HushCode\profile. Не публикуйте эту папку: ключи хранятся открытым текстом.
