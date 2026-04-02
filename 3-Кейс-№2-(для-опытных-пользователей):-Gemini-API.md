## Telegram-бот и PicoClaw
‼️ _Можете пропустить, только для энтузиастов и опытных пользователей ПК_

**Разверните личного AI-ассистента Gemini-2.5(3)-flash на любом устройстве.**
Данная версия не запускает никаких локальных ИИ-моделей, используя бесплатный API от Google

#### 🔧 Подготовка
1. **Пользователям в РФ**: Рекомендуется включить VPN перед началом для доступа к Telegram и Gemini API.
2. **Установите Termux** — [скачать APK](https://github.com/termux/termux-app/releases/download/v0.118.3/termux-app_v0.118.3+github-debug_universal.apk)
3. **Создайте бота в Telegram** — напишите [@BotFather](https://t.me/BotFather), получите токен (необходимо для Варианта №2)
4. **Получите API-ключ Gemini** — [aistudio.google.com/api-keys](https://aistudio.google.com/api-keys)

### Вариант №1 для систем Android, Windows, Linux, MacOS
Прочтите документацию [PicoClaw](https://github.com/sipeed/picoclaw)

Установка приложения [PicoClaw](https://picoclaw.io/download/)

### Вариант №2 для Android систем
Требования:
- Android 7.0+
- 2 GB свободной памяти
- Стабильное интернет-соединение

**Примечание: запуск может быть осуществлен в любом Linux-терминале, однако данная быстрая установка рассчитана на Android-устройства**

#### 📥 Установка в терминале (одной командой)

Откройте Termux, вставьте команду и нажмите **Enter**:

```bash
pkg install wget -y && wget -O setupbot.sh https://raw.githubusercontent.com/Anorwed/vkr/main/setupbot.sh && chmod +x setupbot.sh && ./setupbot.sh
```

> 💡 Совет: Долгий тап в Termux = вставка из буфера обмена

🔄 Перезапуск бота

Если закрыли Termux или нужно перезапустить:

```bash
proot-distro login debian -- bash -c "cd /root/chemistry_bot && source venv/bin/activate && python3 main.py"
```

⏹️ Остановка бота

Нажмите `Ctrl + C` в окне Termux.

---

⚙️ Конфигурация

Смена модели AI

Отредактируйте `core/ai.py`:

```python
model = "gemini-2.5-flash" # по умолчанию 
model = "gemini-3-flash"
model = "любая-гугл-ии-доступная-в-вашем-api"
```
Настройка Telegram

Измените токен в `.env` файле:

```bash
BOT_TOKEN=your_token_here
```