# My Personal Proxy — работа с TLS-сертификатами

Прокси работает по HTTPS: браузер подключается к Xray по TLS. Так как подключение
идёт **по IP** (без домена), используется самоподписанный сертификат, который
вручную добавляется в доверенные на компьютере-клиенте.

Сертификат привязан к конкретному IP (он зашит в поле `subjectAltName`).
Поэтому при смене IP сервера сертификат нужно перевыпускать — см. раздел
[«Смена IP»](#смена-ip).

---

## Что где лежит

**Сервер** (каталог `~/https`):

```
~/https/
├── config.json            # конфиг Xray (HTTP-прокси + TLS)
├── docker-compose.yml
└── cert/
    ├── fullchain.pem       # сертификат (публичный)
    └── privkey.pem         # приватный ключ (секретный, только на сервере!)
```

**Клиент (Windows):** копия `fullchain.pem`, добавленная в
«Доверенные корневые центры сертификации».

**Расширение Chrome:** в настройках сервера в поле «IP или домен» указан IP,
который должен **точно совпадать** с IP в сертификате.

> ⚠️ `privkey.pem` — секретный. Он остаётся только на сервере, его никуда не
> копируют. На клиент переносится **только** `fullchain.pem` (он публичный).

---

## Выпуск сертификата

Выполняется **на сервере**, в каталоге `~/https`. Подставьте реальный IP
сервера в двух местах (`ВАШ_IP`):

```bash
cd ~/https
openssl req -x509 -newkey rsa:2048 -nodes \
  -keyout cert/privkey.pem -out cert/fullchain.pem \
  -days 3650 \
  -subj "/CN=ВАШ_IP" \
  -addext "subjectAltName=IP:ВАШ_IP"
```

Пояснения:
- `-days 3650` — срок 10 лет. Для вручную добавленного в доверенные сертификата
  ограничение в 398 дней не действует, перевыпускать по сроку не нужно.
- `subjectAltName=IP:ВАШ_IP` — **обязательно**. Chrome проверяет именно SAN, а не
  CN. Для IP нужен `IP:...`, а не `DNS:...`, иначе будет `ERR_CERT_COMMON_NAME_INVALID`.

Проверить, что IP попал в сертификат правильно:

```bash
openssl x509 -in cert/fullchain.pem -noout -text | grep -A1 "Subject Alternative Name"
# должно быть: IP Address:ВАШ_IP
```

---

## Установка сертификата на клиент (Windows)

Сертификат `fullchain.pem` — обычный текст, копировать по scp не обязательно.
На сервере выведите его в терминал:

```bash
cat ~/https/cert/fullchain.pem
```

Скопируйте весь вывод (включая строки `-----BEGIN CERTIFICATE-----` и
`-----END CERTIFICATE-----`), на Windows вставьте в Блокнот и сохраните как
`myproxy.crt` (тип файла — «Все файлы»).

Импорт в доверенные:

1. `Win + R` → `certmgr.msc`
2. **Доверенные корневые центры сертификации → Сертификаты**
3. ПКМ → **Все задачи → Импорт** → выбрать `myproxy.crt`
   (в диалоге выбора файлов включить фильтр «Все файлы»)
4. Полностью перезапустить Chrome

---

## Применение сертификата на сервере

Файлы `fullchain.pem` и `privkey.pem` должны лежать в `~/https/cert/`.
Пути и ALPN уже прописаны в `config.json`:

```json
"tlsSettings": {
  "alpn": ["http/1.1"],
  "certificates": [
    { "certificateFile": "/etc/xray/cert/fullchain.pem",
      "keyFile": "/etc/xray/cert/privkey.pem" }
  ]
}
```

> `"alpn": ["http/1.1"]` обязателен. Без него Xray анонсирует `h2`, Chrome пытается
> говорить с прокси по HTTP/2 и рвёт соединение с `ERR_HTTP2_PROTOCOL_ERROR`.

Перезапуск контейнера:

```bash
cd ~/https
docker-compose down
docker-compose up -d
```

> На этом сервере стоит `docker-compose` v1.29.2, который падает с
> `KeyError: 'ContainerConfig'` при `up --force-recreate`. Поэтому используем
> связку `down` + `up -d` (либо `docker rm -f <контейнер>` перед `up`).

Проверка:

```bash
docker ps                        # статус Up, без Restarting
docker logs $(docker ps -q -f name=chrome-proxy) --tail 5   # "Xray ... started", без Failed
ss -tlnp | grep 8080             # порт слушается
```

---

## Смена IP

Когда меняется внешний IP сервера, старый сертификат перестаёт подходить
(в нём зашит прежний IP). Порядок действий:

**На сервере:**

1. Перевыпустить сертификат с новым IP:
   ```bash
   cd ~/https
   openssl req -x509 -newkey rsa:2048 -nodes \
     -keyout cert/privkey.pem -out cert/fullchain.pem \
     -days 3650 \
     -subj "/CN=НОВЫЙ_IP" \
     -addext "subjectAltName=IP:НОВЫЙ_IP"
   ```
2. Перезапустить контейнер:
   ```bash
   docker-compose down && docker-compose up -d
   ```
3. Убедиться, что открыт входящий TCP **8080** в группе безопасности ВМ
   (в облаке) — при смене IP правила иногда сбрасываются.

**На клиенте (Windows):**

4. Удалить старый сертификат из доверенных: `certmgr.msc` → «Доверенные
   корневые центры сертификации» → найти старый `myproxy` (по старому IP в
   имени) → удалить.
5. Импортировать новый `fullchain.pem` (см. раздел «Установка на клиент»).
6. В расширении Chrome открыть настройки сервера и заменить IP в поле
   «IP или домен» на новый. Сохранить.
7. Перезагрузить расширение на `chrome://extensions` (кнопка ↻) и проверить.

---

## Быстрая диагностика

| Симптом | Причина | Что делать |
|---|---|---|
| `ERR_PROXY_CONNECTION_FAILED` | контейнер не запущен / порт недоступен | `docker ps`, `docker logs`, проверить `cert/`, файрвол 8080 |
| `Failed to start ... no such file` в логах | нет файлов в `cert/` | положить `fullchain.pem` и `privkey.pem` в `~/https/cert/` |
| контейнер в `Restarting` | ошибка конфига/сертификата | `docker logs`, исправить, `down` + `up -d` |
| `ERR_HTTP2_PROTOCOL_ERROR` | нет `alpn: ["http/1.1"]` | добавить ALPN в `config.json`, перезапустить |
| `ERR_CERT_COMMON_NAME_INVALID` | нет IP в SAN / IP не совпадает | перевыпустить с `subjectAltName=IP:...` |
| `ERR_CERT_AUTHORITY_INVALID` | сертификат не в доверенных / импортирован не тот | переимпортировать актуальный `fullchain.pem`, перезапустить Chrome |
| `KeyError: 'ContainerConfig'` при `up` | баг docker-compose v1.29.2 | `docker-compose down` + `up -d` |

---

## Проверка доступности порта снаружи

С клиента (PowerShell):

```powershell
Test-NetConnection ВАШ_IP -Port 8080
```

`TcpTestSucceeded : True` — сеть в порядке. `False` — закрыт порт 8080
(группа безопасности ВМ или локальный `ufw` на сервере).
