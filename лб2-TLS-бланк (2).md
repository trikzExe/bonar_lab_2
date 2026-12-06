<!--
Бланк звіту до лабораторної роботи «TLS та сертифікати».
Скопіювати цей файл у власний публічний репозиторій звіту як README.md і заповнити.
Вивід команд вставляти текстом у блоки коду, а не знімками екрана.
Порожні поля не допускаються: якщо щось не вдалося, записати, що саме і чому.
-->

# Лабораторна робота 2. TLS та сертифікати

| Поле | Значення |
|---|---|
| ПІБ | Бонарь Владислав Дмитрович |
| Група | КБЗІ-2.01 |
| Ідентифікатор | `s4` |
| Дата виконання | 2 грудня 2026 року |
| Середовище | GitHub Codespaces |
| Версія OpenSSL | `OpenSSL 3.0.13 30 Jan 2024 (Library: OpenSSL 3.0.13 30 Jan 2024)` |

## Параметри варіанта

<!-- Переписати з картки stand/cards/<id>.md. -->

| Параметр | Значення |
|---|---|
| Віддалений сервер | `origin.s4.lab` |
| Імена для сертифіката | `www.s4.lab`, `shop.s4.lab` |
| Ваш сервер (IP) | `10.53.1.1` |

Стенд перезапустився після виконання завдань 3 і 4, до вимірювань завдання 5. Сертифікат повторно видано за кроками 3.1, 3.3 і 3.6.

## Завдання 1. HTTP і HTTPS у дампі трафіку

Вивід кроку 1.1:

```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: origin.s4.lab
SNI: 
protocol: HTTP/1.1 
client: 10.53.1.1
10 packets captured
10 packets received by filter
0 packets dropped by kernel
20:01:54.808603 IP 10.53.1.1.40262 > 10.53.0.80.80: Flags [P.], seq 1:77, ack 1, win 502, options [nop,nop,TS val 3132315462 ecr 3549533258], length 76: HTTP: GET / HTTP/1.1
..WF...JGET / HTTP/1.1
Host: origin.s4.lab
server: web
Host: origin.s4.lab
```

Вивід кроку 1.2:

```text
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
server: web
Host: origin.s4.lab
SNI: origin.s4.lab
protocol: HTTP/2.0 TLSv1.3
client: 10.53.1.1
22 packets captured
22 packets received by filter
0 packets dropped by kernel
0
1
```

| Що шукали в дампі | HTTP | HTTPS |
|---|---|---|
| рядок запиту `GET /` | Видно | Приховано |
| заголовок `Host` | Видно | Приховано |
| тіло відповіді (`server: web`) | Видно | Приховано |
| ім'я віддаленого сервера (кількість входжень) | 2 | 1 |

В обох тілах відповіді однакові рядки `server: web`, `Host: origin.s4.lab` і `client: 10.53.1.1`. Для HTTP поле `SNI` порожнє, а поле `protocol` містить `HTTP/1.1`. Для HTTPS у цих полях вказано `origin.s4.lab` і `HTTP/2.0 TLSv1.3` відповідно.

1. У якому повідомленні і в якому полі передається ім'я сервера, яке видно в дампі HTTPS?

   У відкритому повідомленні TLS `ClientHello`, у розширенні `server_name` (SNI), передається `origin.s4.lab`.

2. Чому рядок `SNI:` у відповіді сервера порожній для HTTP і заповнений для HTTPS?

   Запит по HTTP йде без рукостискання TLS, тому nginx має лише ім’я з HTTP-заголовка `Host`. Під час HTTPS-з’єднання клієнт передає ім’я у розширенні SNI, і nginx підставляє це значення в тіло відповіді.

3. Рядок `protocol:` показує HTTP/1.1 для запиту по HTTP і HTTP/2.0 для запиту по HTTPS, хоча обидва запити виконано однією командою `curl` без додаткових ключів. Що визначило версію HTTP у другому випадку?

   Під час рукостискання TLS клієнт запропонував підтримувані версії HTTP через ALPN, а сервер вибрав `h2`. У виводі 2.1 цей вибір видно в рядку `ALPN protocol: h2`.

## Завдання 2. Рукостискання по записах

Вивід кроку 2.1 (TLS 1.3):

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=324
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=118
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    EncryptedExtensions, Length=15
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Certificate, Length=975
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    CertificateVerify, Length=76
Received Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Handshake (22)
    Finished, Length=48
Sent Record
  Content Type = ApplicationData (23)
  Inner Content Type = Alert (21)
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
ALPN protocol: h2
Verify return code: 0 (ok)
```

Вивід кроку 2.2 (TLS 1.2):

```text
Sent Record
  Content Type = Handshake (22)
    ClientHello, Length=219
Received Record
  Content Type = Handshake (22)
    ServerHello, Length=74
Received Record
  Content Type = Handshake (22)
    Certificate, Length=970
Received Record
  Content Type = Handshake (22)
    ServerKeyExchange, Length=110
Received Record
  Content Type = Handshake (22)
    ServerHelloDone, Length=0
Sent Record
  Content Type = Handshake (22)
    ClientKeyExchange, Length=33
Sent Record
  Content Type = ChangeCipherSpec (20)
Sent Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = Handshake (22)
    NewSessionTicket, Length=214
Received Record
  Content Type = ChangeCipherSpec (20)
Received Record
  Content Type = Handshake (22)
    Finished, Length=12
Received Record
  Content Type = ApplicationData (23)
Sent Record
  Content Type = Alert (21)
New, TLSv1.2, Cipher is ECDHE-ECDSA-AES256-GCM-SHA384
ALPN protocol: h2
    Verify return code: 0 (ok)
```

<!-- Один рядок на кожен запис з виводу 2.1, у тому самому порядку. Напрям: К→С або С→К. -->

| № | Напрям | `Content Type` | `Inner Content Type` | Повідомлення | `Length` |
|---|---|---|---|---|---|
| 1 | К→С | Handshake (22) | — | ClientHello | 328 / 324 |
| 2 | С→К | Handshake (22) | — | ServerHello | 122 / 118 |
| 3 | С→К | ChangeCipherSpec (20) | — | ChangeCipherSpec | 1 / — |
| 4 | С→К | ApplicationData (23) | Handshake (22) | EncryptedExtensions | 36 / 15 |
| 5 | С→К | ApplicationData (23) | Handshake (22) | Certificate | 996 / 975 |
| 6 | С→К | ApplicationData (23) | Handshake (22) | CertificateVerify | 97 / 76 |
| 7 | С→К | ApplicationData (23) | Handshake (22) | Finished | 69 / 48 |
| 8 | К→С | ChangeCipherSpec (20) | — | ChangeCipherSpec | 1 / — |
| 9 | К→С | ApplicationData (23) | Handshake (22) | Finished | 69 / 48 |
| 10 | К→С | ApplicationData (23) | Alert (21) | close notify | 19 / — |

У стовпці `Length` спочатку наведено довжину запису з рядка `Length =` повного трасування, а після риски — довжину тіла повідомлення рукостискання з виводу кроку 2.1. Тире позначає відсутність відповідного поля.

Вивід кроків 2.3 і 2.4:

```text
        extension_type=server_name(0), length=18
          0000 - 00 10 00 00 0d 6f 72 69-67 69 6e 2e 73 34 2e   .....origin.s4.
          000f - 6c 61 62                                       lab
        extension_type=ec_point_formats(11), length=4
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
23 packets captured
23 packets received by filter
0 packets dropped by kernel
TLS 1.3: 0
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
21 packets captured
21 packets received by filter
0 packets dropped by kernel
TLS 1.2: 2
```

| Показник | TLS 1.3 | TLS 1.2 |
|---|---|---|
| Довжина ClientHello, байт | 324 | 219 |
| Номер першого запису, тип якого спостерігач не бачить | № 4, внутрішній тип `Handshake (22)` зашифровано | Зовнішній тип видно в кожному записі. У № 8 уперше зашифровано повідомлення всередині запису типу `Handshake (22)`. |
| Кількість RTT від ClientHello до першого HTTP-запиту | 1 | 2 |
| Чи видно сертифікат у дампі (результат 2.4) | Ні, 0 збігів | Так, 2 збіги |
| Обраний протокол ALPN | `h2` | `h2` |

1. За якими рядками виводу 2.1 визначено, з якого запису починається шифрування? Що бачить спостерігач замість типу кожного наступного запису?

   У записі № 4 уперше разом з’являються рядки `Content Type = ApplicationData (23)` та `Inner Content Type = Handshake (22)`, за ними йде `EncryptedExtensions, Length=15`. У заголовку зашифрованих записів спостерігач бачить `ApplicationData (23)`. Відкриті службові записи `ChangeCipherSpec` мають власний тип `20`.

2. Чому ClientHello у TLS 1.3 довший, ніж у TLS 1.2? Назвіть розширення, яке за рахунок цього скорочує рукостискання на один RTT.

   У TLS 1.3 клієнт додає розширення для узгодження нової версії, зокрема `key_share` з відкритою часткою ефемерного ключа. Сервер одразу відповідає своєю часткою в `ServerHello`, тож за узгодженої групи обмін ключами завершується за один RTT.

3. Довжина розширення `server_name` у виводі 2.3 становить 17 байт для імені з 12 символів. З яких частин складається це значення і яким воно буде для вашого імені?

   Дані розширення містять довжину списку імен (2 байти, `00 10`), тип імені `host_name` (1 байт, `00`), довжину імені (2 байти, `00 0d`) та саме ім’я (13 байт для `origin.s4.lab`). Разом 18 байт, як у рядку `extension_type=server_name(0), length=18`.

4. Навіщо в TLS 1.3 передається запис ChangeCipherSpec, якщо в рукостисканні він нічого не змінює?

   Це запис для сумісності з проміжними мережевими пристроями, які очікують послідовність повідомлень, схожу на TLS 1.2. У TLS 1.3 одержувач ігнорує такий запис під час рукостискання.

## Завдання 3. Сертифікат для власного сервера

Вивід кроків 3.1 і 3.2:

```text
збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 11deba
notBefore=Dec  1 20:01:21 2026 GMT
notAfter=Dec  1 20:01:21 2056 GMT
curl: (60) SSL certificate problem: self-signed certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
```

Вивід кроку 3.3 (останні рядки `lego` і рядки журналу nginx):

```text
2026/12/01 21:57:01 No key found for account admin@s4.lab. Generating a P256 key.
2026/12/01 21:57:01 Saved key to /lab/work/lego/accounts/ca.lab_14000/admin@s4.lab/keys/admin@s4.lab.key
2026/12/01 21:57:02 [INFO] acme: Registering account for admin@s4.lab
!!!! HEADS UP !!!!

Your account credentials have been saved in your Let's Encrypt
configuration directory at "/lab/work/lego/accounts".

You should make a secure backup of this folder now. This
configuration directory will also contain certificates and
private keys obtained from Let's Encrypt so making regular
backups of this folder is ideal.
2026/12/01 21:57:02 [INFO] [www.s4.lab, shop.s4.lab] acme: Obtaining SAN certificate
2026/12/01 21:57:02 [INFO] [shop.s4.lab] AuthURL: https://ca.lab:14000/authZ/MPROfgJIjhk5uw1qKydtHQPnIr6HBTzNeWNpQyIyymE
2026/12/01 21:57:02 [INFO] [www.s4.lab] AuthURL: https://ca.lab:14000/authZ/k-TQI4A92lKuyU0CG77yXsU1ZtEwgUb86zqnd7obNLk
2026/12/01 21:57:02 [INFO] [shop.s4.lab] acme: Could not find solver for: tls-alpn-01
2026/12/01 21:57:02 [INFO] [shop.s4.lab] acme: use http-01 solver
2026/12/01 21:57:02 [INFO] [www.s4.lab] acme: Could not find solver for: tls-alpn-01
2026/12/01 21:57:02 [INFO] [www.s4.lab] acme: use http-01 solver
2026/12/01 21:57:02 [INFO] [shop.s4.lab] acme: Trying to solve HTTP-01
2026/12/01 21:57:05 [INFO] [shop.s4.lab] The server validated our request
2026/12/01 21:57:05 [INFO] [www.s4.lab] acme: Trying to solve HTTP-01
2026/12/01 21:57:12 [INFO] [www.s4.lab] The server validated our request
2026/12/01 21:57:12 [INFO] [www.s4.lab, shop.s4.lab] acme: Validations succeeded; requesting certificates
2026/12/01 21:57:12 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/01 21:57:12 [INFO] [www.s4.lab] Server responded with a certificate.
10.53.0.10 - - [01/Dec/2026:21:57:02 +0000] "GET /.well-known/acme-challenge/SwpTTsy729nEXTFvt8kO_q5Ny2bLZ_vrX0ZJyxzqHdU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:02 +0000] "GET /.well-known/acme-challenge/SwpTTsy729nEXTFvt8kO_q5Ny2bLZ_vrX0ZJyxzqHdU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:02 +0000] "GET /.well-known/acme-challenge/SwpTTsy729nEXTFvt8kO_q5Ny2bLZ_vrX0ZJyxzqHdU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:05 +0000] "GET /.well-known/acme-challenge/ZSlaZuaCZvWpJjUAaEuaYlD7I0IASxn7GbOnetLkzVc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:05 +0000] "GET /.well-known/acme-challenge/ZSlaZuaCZvWpJjUAaEuaYlD7I0IASxn7GbOnetLkzVc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:05 +0000] "GET /.well-known/acme-challenge/ZSlaZuaCZvWpJjUAaEuaYlD7I0IASxn7GbOnetLkzVc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
```

Вивід кроку 3.4:

```text
subject=CN = www.s4.lab
issuer=CN = Pebble Intermediate CA 72c317
notBefore=Dec  1 21:57:12 2026 GMT
notAfter=Dec  1 21:57:11 2031 GMT
serial=626EB7EF74FB9867
X509v3 Subject Alternative Name: 
    DNS:www.s4.lab, DNS:shop.s4.lab
subject=CN = Pebble Intermediate CA 72c317
issuer=CN = Pebble Root CA 11deba
```

Вивід кроку 3.5:

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/01 21:57:12 [notice] 93#93: signal process started
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
Certificate chain
 0 s:CN = www.s4.lab
   i:CN = Pebble Intermediate CA 72c317
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec  1 21:57:12 2026 GMT; NotAfter: Dec  1 21:57:11 2031 GMT
---
Verify return code: 21 (unable to verify the first certificate)
```

Вивід кроку 3.6:

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/01 21:57:12 [notice] 101#101: signal process started
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
Certificate chain
 0 s:CN = www.s4.lab
   i:CN = Pebble Intermediate CA 72c317
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec  1 21:57:12 2026 GMT; NotAfter: Dec  1 21:57:11 2031 GMT
 1 s:CN = Pebble Intermediate CA 72c317
   i:CN = Pebble Root CA 11deba
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec  1 20:01:21 2026 GMT; NotAfter: Dec  1 20:01:21 2056 GMT
---
Verify return code: 0 (ok)
server: s4 (https)
Host: shop.s4.lab
SNI: shop.s4.lab
protocol: TLSv1.3
```

| Параметр | Значення |
|---|---|
| Видавець сертифіката сервера | `CN = Pebble Intermediate CA 72c317` |
| Видавець сертифіката видавця | `CN = Pebble Root CA 11deba` |
| Імена в SAN | `www.s4.lab`, `shop.s4.lab` |
| Строк дії (від – до) | 1 грудня 2026 року, 21:57:12 UTC – 1 грудня 2031 року, 21:57:11 UTC |
| Тип ключа сервера і алгоритм підпису | `id-ecPublicKey` (256 біт) і `RSA-SHA256` |
| Кількість сертифікатів, які надсилає сервер, у кроці 3.5 і в кроці 3.6 | 3.5 — один, 3.6 — два |

1. Хто і як перевірив, що ви контролюєте обидва імена? Вкажіть рядки виводу, які це підтверджують.

   Центр сертифікації Pebble виконав перевірку HTTP-01 для обох імен. `lego` розмістив файли перевірки в корені HTTP-сервера. Pebble звернувся до кожного імені за шляхом `/.well-known/acme-challenge/…` і перевірив вміст відповіді. У журналі nginx такі запити надійшли з `10.53.0.10` від `LetsEncrypt-Pebble-VA (linux; amd64)` і отримали статус `200`. Для `shop.s4.lab` і `www.s4.lab` у журналі `lego` є окремі рядки `The server validated our request` о 21:57:05 і 21:57:12 відповідно.

2. Чому в кроці 3.5 перевірка не пройшла, хоча корінь центру сертифікації вказано в `--cacert`, а сертифікат виданий правильно?

   Сервер надіслав лише сертифікат `www.s4.lab`. Його підписав проміжний центр `Pebble Intermediate CA 72c317`, сертифіката якого клієнту бракувало для побудови ланцюжка до довіреного кореня. OpenSSL показав єдиний запис `0 s:CN = www.s4.lab` і код `21 (unable to verify the first certificate)`.

3. У виводі ланцюжка для сертифіката сервера вказано `id-ecPublicKey` і `RSA-SHA256`. Що означає кожне з цих значень і чому вони не суперечать одне одному?

   `id-ecPublicKey` позначає відкритий ключ сервера на еліптичній кривій. `RSA-SHA256` позначає підпис сертифіката, який створив проміжний центр своїм ключем RSA з хеш-функцією SHA-256. Це характеристики двох різних ключів.

4. Що станеться з перевіркою вашого сервера після перезапуску стенда і чому? Що в реальній інфраструктурі відповідає цій ситуації?

   Pebble під час перезапуску створює нові ключі та сертифікати кореневого й проміжного центрів. Після оновлення довіреного кореня старий серверний сертифікат веде до попереднього кореня, і перевірка завершується помилкою. У реальній інфраструктурі це відповідає заміні кореневого центру, коли старий корінь уже вилучили зі сховища довіри, а сервер іще використовує виданий під ним сертифікат.

### Повторна видача після перезапуску стенда

Крок 3.1 показав зміну кореня Pebble з `11deba` на `6145d0`.

```text
збережено /lab/tls/acme-root.crt
subject=CN = Pebble Root CA 6145d0
notBefore=Dec  2 06:21:32 2026 GMT
notAfter=Dec  2 06:21:32 2056 GMT
```

У першій спробі кроку 3.3 Pebble повернув помилку `accountDoesNotExist` для попереднього облікового запису.

```text
2026/12/02 06:24:50 [INFO] [www.s4.lab, shop.s4.lab] acme: Obtaining SAN certificate
2026/12/02 06:24:50 Could not obtain certificates:
	acme: error: 400 :: POST :: https://ca.lab:14000/order-plz :: urn:ietf:params:acme:error:accountDoesNotExist :: Account https://ca.lab:14000/my-account/73721825b36e1ec not found.
```

Попередні дані облікового запису перенесено в резервну теку в `/lab/work/lego`. Повторне виконання команди кроку 3.3 зареєструвало новий обліковий запис і підтвердило обидва імені через HTTP-01. Нижче наведено вивід `lego` і журнал nginx.

```text
2026/12/02 06:25:52 No key found for account admin@s4.lab. Generating a P256 key.
2026/12/02 06:25:52 Saved key to /lab/work/lego/accounts/ca.lab_14000/admin@s4.lab/keys/admin@s4.lab.key
2026/12/02 06:25:52 [INFO] acme: Registering account for admin@s4.lab
!!!! HEADS UP !!!!

Your account credentials have been saved in your Let's Encrypt
configuration directory at "/lab/work/lego/accounts".

You should make a secure backup of this folder now. This
configuration directory will also contain certificates and
private keys obtained from Let's Encrypt so making regular
backups of this folder is ideal.
2026/12/02 06:25:52 [INFO] [www.s4.lab, shop.s4.lab] acme: Obtaining SAN certificate
2026/12/02 06:25:53 [INFO] [shop.s4.lab] AuthURL: https://ca.lab:14000/authZ/rz-GvG2podNGy02FFpYu9vn--xxU_REuFg1i0n_0uOw
2026/12/02 06:25:53 [INFO] [www.s4.lab] AuthURL: https://ca.lab:14000/authZ/dnEQxnPbNpE5De9GBvWnp2IiLmDFN0_2g7XzM-3uyLs
2026/12/02 06:25:53 [INFO] [shop.s4.lab] acme: Could not find solver for: tls-alpn-01
2026/12/02 06:25:53 [INFO] [shop.s4.lab] acme: use http-01 solver
2026/12/02 06:25:53 [INFO] [www.s4.lab] acme: Could not find solver for: tls-alpn-01
2026/12/02 06:25:53 [INFO] [www.s4.lab] acme: use http-01 solver
2026/12/02 06:25:53 [INFO] [shop.s4.lab] acme: Trying to solve HTTP-01
2026/12/02 06:25:58 [INFO] [shop.s4.lab] The server validated our request
2026/12/02 06:25:58 [INFO] [www.s4.lab] acme: Trying to solve HTTP-01
2026/12/02 06:26:03 [INFO] [www.s4.lab] The server validated our request
2026/12/02 06:26:03 [INFO] [www.s4.lab, shop.s4.lab] acme: Validations succeeded; requesting certificates
2026/12/02 06:26:03 [INFO] Wait for certificate [timeout: 30s, interval: 500ms]
2026/12/02 06:26:03 [INFO] [www.s4.lab] Server responded with a certificate.
10.53.0.10 - - [01/Dec/2026:21:57:02 +0000] "GET /.well-known/acme-challenge/SwpTTsy729nEXTFvt8kO_q5Ny2bLZ_vrX0ZJyxzqHdU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:02 +0000] "GET /.well-known/acme-challenge/SwpTTsy729nEXTFvt8kO_q5Ny2bLZ_vrX0ZJyxzqHdU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:02 +0000] "GET /.well-known/acme-challenge/SwpTTsy729nEXTFvt8kO_q5Ny2bLZ_vrX0ZJyxzqHdU HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:05 +0000] "GET /.well-known/acme-challenge/ZSlaZuaCZvWpJjUAaEuaYlD7I0IASxn7GbOnetLkzVc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:05 +0000] "GET /.well-known/acme-challenge/ZSlaZuaCZvWpJjUAaEuaYlD7I0IASxn7GbOnetLkzVc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [01/Dec/2026:21:57:05 +0000] "GET /.well-known/acme-challenge/ZSlaZuaCZvWpJjUAaEuaYlD7I0IASxn7GbOnetLkzVc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [02/Dec/2026:06:25:53 +0000] "GET /.well-known/acme-challenge/S7Q5WBncSpnrHDLmqPIITeG5eIYlFuzloBlMHLBPISc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [02/Dec/2026:06:25:53 +0000] "GET /.well-known/acme-challenge/S7Q5WBncSpnrHDLmqPIITeG5eIYlFuzloBlMHLBPISc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [02/Dec/2026:06:25:53 +0000] "GET /.well-known/acme-challenge/S7Q5WBncSpnrHDLmqPIITeG5eIYlFuzloBlMHLBPISc HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [02/Dec/2026:06:25:58 +0000] "GET /.well-known/acme-challenge/d7leTM1f2IyFNKdgmW4jle7ta41DAdNtig-rxXKScTY HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [02/Dec/2026:06:25:58 +0000] "GET /.well-known/acme-challenge/d7leTM1f2IyFNKdgmW4jle7ta41DAdNtig-rxXKScTY HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
10.53.0.10 - - [02/Dec/2026:06:25:58 +0000] "GET /.well-known/acme-challenge/d7leTM1f2IyFNKdgmW4jle7ta41DAdNtig-rxXKScTY HTTP/1.1" 200 87 "-" "LetsEncrypt-Pebble-VA (linux; amd64)"
```

У кроці 3.6 встановлено новий ланцюжок і відповідний йому ключ. Перший запит до `www.s4.lab` одразу після команди перезавантаження nginx повернув помилку. Наступні перевірки показали повний ланцюжок і успішну відповідь для `shop.s4.lab`.

```text
nginx: the configuration file /lab/nginx.conf syntax is ok
nginx: configuration file /lab/nginx.conf test is successful
2026/12/02 06:26:04 [notice] 99#99: signal process started
curl: (60) SSL certificate problem: unable to get local issuer certificate
More details here: https://curl.se/docs/sslcerts.html

curl failed to verify the legitimacy of the server and therefore could not
establish a secure connection to it. To learn more about this situation and
how to fix it, please visit the web page mentioned above.
Certificate chain
 0 s:CN = www.s4.lab
   i:CN = Pebble Intermediate CA 157d3a
   a:PKEY: id-ecPublicKey, 256 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec  2 06:26:03 2026 GMT; NotAfter: Dec  2 06:26:02 2031 GMT
 1 s:CN = Pebble Intermediate CA 157d3a
   i:CN = Pebble Root CA 6145d0
   a:PKEY: rsaEncryption, 2048 (bit); sigalg: RSA-SHA256
   v:NotBefore: Dec  2 06:21:32 2026 GMT; NotAfter: Dec  2 06:21:32 2056 GMT
---
Verify return code: 0 (ok)
server: s4 (https)
Host: shop.s4.lab
SNI: shop.s4.lab
protocol: TLSv1.3
```

Повторні запити `curl` з новим коренем Pebble успішно перевірили обидва імені.

```text
server: s4 (https)
Host: www.s4.lab
SNI: www.s4.lab
protocol: TLSv1.3
server: s4 (https)
Host: shop.s4.lab
SNI: shop.s4.lab
protocol: TLSv1.3
```

## Завдання 4. Діагностика несправностей

Вивід кроку 4.1:

```text
=== f1.s4.lab
curl: (60) SSL: no alternative certificate subject name matches target host name 'f1.s4.lab'
Certificate chain
 0 s:CN = legacy.s4.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec  1 20:01:20 2026 GMT; NotAfter: Mar  1 20:01:20 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec  1 20:01:19 2026 GMT; NotAfter: Nov 30 20:01:19 2031 GMT
---
Verify return code: 0 (ok)
=== f2.s4.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f2.s4.lab
   i:O = Foreign Org, CN = Foreign Intermediate CA
   v:NotBefore: Dec  1 20:01:20 2026 GMT; NotAfter: Mar  1 20:01:20 2027 GMT
 1 s:O = Foreign Org, CN = Foreign Intermediate CA
   i:O = Foreign Org, CN = Foreign Root CA
   v:NotBefore: Dec  1 20:01:19 2026 GMT; NotAfter: Nov 30 20:01:19 2031 GMT
---
Verify return code: 20 (unable to get local issuer certificate)
=== f3.s4.lab
curl: (60) SSL certificate problem: certificate has expired
Certificate chain
 0 s:CN = f3.s4.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: May 15 20:01:20 2026 GMT; NotAfter: Nov 11 20:01:20 2026 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec  1 20:01:19 2026 GMT; NotAfter: Nov 30 20:01:19 2031 GMT
---
Verify return code: 10 (certificate has expired)
=== f4.s4.lab
curl: (60) SSL certificate problem: unable to get local issuer certificate
Certificate chain
 0 s:CN = f4.s4.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec  1 20:01:20 2026 GMT; NotAfter: Mar  1 20:01:20 2027 GMT
---
Verify return code: 21 (unable to verify the first certificate)
=== f5.s4.lab
server: web, f5
Certificate chain
 0 s:CN = f5.s4.lab
   i:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   v:NotBefore: Dec  1 20:01:20 2026 GMT; NotAfter: Mar  1 20:01:20 2027 GMT
 1 s:O = OPISM Lab, CN = OPISM Stand Intermediate CA
   i:O = OPISM Lab, CN = OPISM Stand Root CA
   v:NotBefore: Dec  1 20:01:19 2026 GMT; NotAfter: Nov 30 20:01:19 2031 GMT
---
Verify return code: 0 (ok)
```

| Сервер | Помилка `curl` | `Verify return code` | Яка перевірка не пройшла | Рядок виводу, що це доводить | Що має змінити власник сервера |
|---|---|---|---|---|---|
| f1 | `(60) SSL: no alternative certificate subject name matches target host name 'f1.s4.lab'` | `0 (ok)` | Ім’я `f1.s4.lab` відсутнє в SAN | `curl: (60) SSL: no alternative certificate subject name matches target host name 'f1.s4.lab'` | Встановити сертифікат із `f1.s4.lab` у SAN. |
| f2 | `(60) SSL certificate problem: unable to get local issuer certificate` | `20 (unable to get local issuer certificate)` | Ланцюжок веде до кореня, якому клієнт не довіряє | `i:O = Foreign Org, CN = Foreign Root CA` у записі `1` | Встановити сертифікат від центру, якому довіряють клієнти, і надавати його проміжний сертифікат. |
| f3 | `(60) SSL certificate problem: certificate has expired` | `10 (certificate has expired)` | Строк дії сертифіката закінчився | `Verify return code: 10 (certificate has expired)` | Оновити сертифікат і встановити чинний сертифікат для `f3.s4.lab`. |
| f4 | `(60) SSL certificate problem: unable to get local issuer certificate` | `21 (unable to verify the first certificate)` | Сервер не надіслав проміжний сертифікат | Є лише запис `0 s:CN = f4.s4.lab` з видавцем `i:O = OPISM Lab, CN = OPISM Stand Intermediate CA`, за яким іде `---` | Додати `OPISM Stand Intermediate CA` після серверного сертифіката в ланцюжку, який надсилає сервер. |
| f5 | Немає | `0 (ok)` | Перевірки успішні | `server: web, f5` і `Verify return code: 0 (ok)` | Змін не потрібно. |

1. Для сервера з помилкою `unable to get local issuer certificate` визначте, яка це несправність: сервер не надсилає проміжний сертифікат чи сертифікат виданий центром, якому клієнт не довіряє. Чим ці дві несправності відрізняються у виводі `openssl s_client`?

   Таку помилку показали два сервери. `f2.s4.lab` надіслав проміжний сертифікат `Foreign Intermediate CA`. Його видавець `Foreign Root CA` відсутній у довіреному файлі `$STAND_CA`. OpenSSL повернув код `20`. У `f4.s4.lab` виведено лише сертифікат сервера, хоча в полі видавця зазначено `OPISM Stand Intermediate CA`. OpenSSL повернув код `21`, бо бракує проміжного сертифіката для побудови ланцюжка до довіреного кореня стенда.

2. Якщо серед ваших серверів є сервер з невідповідним ім'ям, чому `openssl s_client` повертає для нього `Verify return code: 0 (ok)`, а `curl` повідомляє про помилку? Якщо такого сервера немає, дайте відповідь для загального випадку.

   Для `f1.s4.lab` параметр `-servername` передає ім’я через SNI. Щоб OpenSSL додатково перевірив відповідність імені, потрібно явно задати `-verify_hostname`. У кроці 4.1 `s_client` успішно перевірив ланцюжок, а `curl` також звірив ім’я з URL із SAN сертифіката й виявив невідповідність.

3. Які з п'яти серверів відповіли б на запит `curl -k`? Що при цьому втрачається порівняно з `--cacert`?

   Усі п’ять. Опція `-k` вимикає перевірку сертифіката й імені сервера, тому клієнт втрачає підтвердження його справжності. Опція `--cacert` задає довірений корінь для перевірки та зберігає перевірку імені сервера.

## Завдання 5. Ціна нового з'єднання

**Прогноз** (записати до вимірювання). Скільки RTT мине до завершення кожного етапу:

| Етап | TLS 1.3, нове з'єднання | TLS 1.2, нове з'єднання | Повторне використання з'єднання |
|---|---|---|---|
| `time_connect` | 1 RTT | 1 RTT | 0 RTT |
| `time_appconnect` | 2 RTT | 3 RTT | 0 RTT |
| `time_starttransfer` | 3 RTT | 4 RTT | 1 RTT |

Прогноз враховує мережеві обміни після пошуку імені. У повторному запиті TCP і TLS вже встановлено.

Вивід кроків 5.2 і 5.3:

```text
0.127565 0.207781 0.257155 0.297652 0.297700 2 1
0.040474 0.080625 0.124842 0.167263 0.167318 2 1
0.040507 0.080683 0.124531 0.164853 0.164919 2 1
0.040486 0.080617 0.163881 0.204239 0.204288 2 1
0.040459 0.080601 0.163892 0.204190 0.204258 2 1
0.040473 0.080617 0.164460 0.205034 0.205099 2 1
0.040476 0.080621 0.125799 0.166092 0.166192 2 1
0.000017 0.000000 0.000000 0.040380 0.040416 2 0
0.000012 0.000000 0.000000 0.040248 0.040301 2 0
```

<!-- Значення в мілісекундах. Для нових з'єднань — медіана трьох вимірювань. -->

| Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` | `num_connects` |
|---|---|---|---|---|---|---|
| TLS 1.3, нове | 40,507 | 80,683 | 124,842 | 167,263 | 167,318 | 1 |
| TLS 1.2, нове | 40,473 | 80,617 | 163,892 | 204,239 | 204,288 | 1 |
| 5.3, перший запит | 40,476 | 80,621 | 125,799 | 166,092 | 166,192 | 1 |
| 5.3, другий запит | 0,017 | 0,000 | 0,000 | 40,380 | 40,416 | 0 |
| 5.3, третій запит | 0,012 | 0,000 | 0,000 | 40,248 | 40,301 | 0 |

RTT, визначений вимірюванням, і з якого значення його визначено:

**40,176 мс**. Встановлення TCP після пошуку імені займає приблизно один RTT. Для нових з’єднань TLS 1.3 різниця медіан `time_connect` і `time_namelookup` становить 80,683 − 40,507 = 40,176 мс. Час до першого байта у двох запитах через уже відкрите з’єднання близький до цієї оцінки (40,380 і 40,248 мс).

1. Виразіть кожне виміряне значення через RTT. Де вимірювання відрізняється від цілого числа RTT і чим це пояснюється?

   | Запит | `namelookup` | `connect` | `appconnect` | `starttransfer` | `total` |
   |---|---|---|---|---|---|
   | TLS 1.3, нове | 1,0082 | 2,0082 | 3,1074 | 4,1633 | 4,1646 |
   | TLS 1.2, нове | 1,0074 | 2,0066 | 4,0794 | 5,0836 | 5,0848 |
   | 5.3, перший запит | 1,0075 | 2,0067 | 3,1312 | 4,1341 | 4,1366 |
   | 5.3, другий запит | 0,0004 | 0 | 0 | 1,0051 | 1,0060 |
   | 5.3, третій запит | 0,0003 | 0 | 0 | 1,0018 | 1,0031 |

   Значення накопичуються від початку запиту. Якщо відняти час пошуку імені для нових з’єднань, отримаємо приблизно 1 RTT до встановлення TCP, 2 або 3 RTT до завершення TLS і 3 або 4 RTT до першого байта відповіді відповідно. Для повторних запитів `num_connects = 0`, і перший байт надходить приблизно за 1 RTT. Дробові відхилення виникають, бо виміряний час також охоплює обробку на клієнті й сервері, зокрема криптографічні операції TLS. `time_total` охоплює також отримання решти відповіді.

2. Чому `time_namelookup` не близький до нуля, хоча резолвер уже має ім'я в кеші? За яких умов він був би приблизно вдвічі більшим?

   Кеш розташований у резолвері `10.53.0.53`. Клієнт надсилає йому DNS-запит і чекає відповіді, тому навіть кешований результат коштує близько 1 RTT. Час наблизився б до 2 RTT, якби клієнту довелося виконати два послідовні DNS-обміни з таким самим RTT, наприклад запити A та AAAA один за одним.

3. Сервіс виконує 200 послідовних запитів до цього сервера. Розрахуйте, скільки часу займе лише очікування мережі, якщо кожен запит встановлює нове з'єднання TLS 1.3, нове з'єднання TLS 1.2 і якщо всі запити йдуть через одне з'єднання.

   Розрахунок за прогнозом після пошуку імені використовує RTT = 40,176 мс.

   - Нове з’єднання TLS 1.3 на кожен запит — 200 × 3 RTT = 600 RTT ≈ 24,11 с.
   - Нове з’єднання TLS 1.2 на кожен запит — 200 × 4 RTT = 800 RTT ≈ 32,14 с.
   - Одне з’єднання TLS 1.3 для всіх запитів, як у кроці 5.3 — 3 RTT для першого запиту і 199 × 1 RTT для решти. Разом 202 RTT ≈ 8,12 с.

   Якщо включити також очікування DNS, як у серіях 5.2 і 5.3, додається приблизно 1 RTT на кожне нове з’єднання. Тоді відповідні оцінки становлять 32,14 с, 40,18 с і 8,16 с.

## Висновки

**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

У першому виконанні кроку 3.6 після `web-reload` перший запит до `www.s4.lab` усе ще повернув `curl: (60) SSL certificate problem: unable to get local issuer certificate`. Наступна перевірка OpenSSL уже показала два сертифікати й `Verify return code: 0 (ok)`, а запит до `shop.s4.lab` повернув `server: s4 (https)`.

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено і що з'ясувати не вдалося:

Які саме DNS-запити припали на перше вимірювання кроку 5.2? У рядку, що починається з `0.127565 0.207781`, пошук імені тривав 127,565 мс. У наступних нових запитах цей етап тривав близько 40,5 мс. Порівняння `time_namelookup` показало, що додатковий час припав на DNS. Вивід `curl` не містить окремих DNS-обмінів, за якими можна було б встановити причину затримки.

## Декларація використання ШІ

Використовувалися інструменти ШІ: так.

<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->

| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | OpenAI Codex | Объясни простыми словами, что такое SNI и чем оно отличается от заголовка Host. Почему в дампе HTTPS видно имя origin.s4.lab, хотя сам запрос GET / зашифрован? | Використав пояснення, щоб зрозуміти, чому ім’я origin.s4.lab видно в дампі HTTPS. Самостійно зіставив пояснення з виводом команд і своїми словами сформулював відповідь у завданні 1 |
| 2 | OpenAI Codex | Объясни, зачем сервер отправляет промежуточный сертификат. Почему curl может выдать ошибку проверки, даже если я указал правильный корневой сертификат через --cacert? | Використав пояснення, щоб розібратися, чому curl видав помилку навіть із правильним кореневим сертифікатом. Самостійно порівняв вивід до й після додавання проміжного сертифіката та пояснив результат у завданні 3 |
