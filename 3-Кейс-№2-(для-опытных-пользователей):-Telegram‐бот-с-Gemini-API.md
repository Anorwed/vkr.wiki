### 📱 Версия для запуска в терминале (Termux) 

_Можете пропустить, только для энтузиастов_

**Разверните личного AI-ассистента Gemini 2.5 flash на любом Android-устройстве с выводом в Telegram или приложении.**
Данная версия не запускает никаких локальных ИИ-моделей, используя бесплатный API от Google

#### Требования
- Android 7.0+
- 2 GB свободной памяти
- Стабильное интернет-соединение

**Примечание: запуск может быть осуществлен в любом Linux-терминале или Командной строке Windows, однако данная быстрая установка рассчитана на Android-устройства**

#### 🔧 Подготовка

‼️ **Пользователям в РФ**: Рекомендуется включить VPN перед началом, если планируется использовать Telegram.

1.1 **Установите Termux** — [скачать APK](https://github.com/termux/termux-app/releases/download/v0.118.3/termux-app_v0.118.3+github-debug_universal.apk)
> 1.2 *Альтернатива — установка PicoClaw* — [GitHub](https://github.com/sipeed/picoclaw_fui/releases/latest/download/picoclaw_fui-android-international-universal.apk)
2. **Создайте бота в Telegram** — напишите [@BotFather](https://t.me/BotFather), получите токен
3. **Получите API-ключ Gemini** — [aistudio.google.com/api-keys](https://aistudio.google.com/api-keys)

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
# Для Gemini (по умолчанию)
model = "gemini-2.5-flash"
model = "любая-гугл-ии-доступная-в-вашем-api"
```

Настройка Telegram

Измените токен в `.env` файле:

```bash
BOT_TOKEN=your_token_here
```

---