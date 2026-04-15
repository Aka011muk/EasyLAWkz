# Webhook Setup Guide 🚀

Бот теперь поддерживает **webhook** режим вместо polling.

## Как использовать Webhook

### 1️⃣ Локально (тестирование - нужен HTTPS туннель)

```powershell
# Установите ngrok: https://ngrok.com/download

ngrok http 8443

# Скопируйте URL типа: https://abc123.ngrok.io

# В .env напишите:
USE_WEBHOOK=true
WEBHOOK_URL=https://abc123.ngrok.io/webhook
WEBHOOK_PORT=8443

# Запустите бот
python bot.py
```

### 2️⃣ На Render (рекомендуется)

**Шаг 1**: GitHub репо готов с новыми файлами:
- `Procfile` ✓
- `runtime.txt` ✓
- `.env.example` ✓

**Шаг 2**: На Render.com → New Web Service → GitHub

**Шаг 3**: Environment переменные:
```
BOT_TOKEN=ваш_токен
GROQ_API_KEY=ваш_ключ
USE_WEBHOOK=true
WEBHOOK_URL=https://your-app-name.onrender.com/webhook
WEBHOOK_PORT=8443
```

**Шаг 4**: Deploy!

Render сам предоставит вам HTTPS домен.

### 3️⃣ На VPS (например DigitalOcean)

```bash
# SSH подключение
ssh root@ваша_ip

# Установка
apt update && apt install python3-pip -y
cd /app
git clone ваш_репо .
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Если у вас свой домен и SSL сертификат (Let's Encrypt):
USE_WEBHOOK=true
WEBHOOK_URL=https://ваш-домен.com/webhook
WEBHOOK_PORT=8443

# Запуск в фоне
nohup python3 bot.py > bot.log 2>&1 &
```

## ⚙️ Режимы работы

### Polling (старый способ - по умолчанию)
```env
USE_WEBHOOK=false
```
- Простой, работает везде
- Немного больше ресурсов
- Легче для разработки

### Webhook (новый способ - для production)
```env
USE_WEBHOOK=true
WEBHOOK_URL=https://ваш-домен/webhook
WEBHOOK_PORT=8443
```
- Более эффективен
- Нужен HTTPS
- Быстрее реагирует на сообщения
- Лучше для продакшена

## 📝 Необходимые файлы

Проверьте, что есть в папке проекта:
```
✓ bot.py
✓ requirements.txt (с aiohttp)
✓ .env.example
✓ Procfile
✓ runtime.txt
✓ .env (ваш с токенами)
```

## 🔍 Проверка работы

### На локальной машине (polling)
```powershell
python bot.py
# Должно показать: Starting EasyLAW Bot with Polling...
```

### На локальной машине (webhook)
```powershell
# Сначала ngrok
ngrok http 8443

# Потом в .env
USE_WEBHOOK=true
WEBHOOK_URL=https://abc123.ngrok.io/webhook

python bot.py
# Должно показать: Starting EasyLAW Bot with Webhook: https://abc123.ngrok.io/webhook
```

### На хостинге (Render/VPS)
```bash
# Смотрите логи
tail -f bot.log

# Должно содержать: Starting EasyLAW Bot with Webhook: https://your-domain.com/webhook
```

## 🆘 Проблемы

### "Connection refused"
- Проверьте, что `WEBHOOK_URL` правильный и доступен
- На локальной машине нужен ngrok туннель

### "SSL certificate verify failed"
- На локальной машине с самоподписанным сертификатом могут быть проблемы
- На Render/hостинге с Let's Encrypt это работает автоматически

### "Port already in use"
- Измените `WEBHOOK_PORT` в .env на другой (например 8444)

## 💡 Рекомендация

**Для хакатона используйте:**
- **Локально**: `USE_WEBHOOK=false` (polling - проще)
- **На хостинге**: `USE_WEBHOOK=true` (webhook - профессиональнее)

Оба способа работают, выбирайте что удобнее! ✅
