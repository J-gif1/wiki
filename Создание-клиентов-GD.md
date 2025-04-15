### [Домой](https://github.com/MegaSa1nt/GMDprivateServer/wiki/Домашняя-страница) | Русский • [English](https://github.com/MegaSa1nt/GMDprivateServer/wiki/Create-GD-clients)

## Создание клиентов Geometry Dash

> [!IMPORTANT]
> ### Что нам понадобится:
> - Нужная вам версия Geometry Dash
> - [notepad++](https://github.com/notepad-plus-plus/notepad-plus-plus/releases) — для изменения файлов
> - [base64.ru](https://base64.ru) — для конвертации ссылки в base64
> - Знать, какая у вас ссылка на файлы (эндпоинты) приватки
> - [APKToolGD](https://drive.google.com/file/d/1brPwr9I-Xx-lHE9b4QnExJDPdhokoCpo/view?usp=sharing) — для Android версии приватки

> [!WARNING]
> Сервер, который вы заменяете и сервер, которым вы заменяете, должны иметь **одинаковое** количество символов!
> 
> Изменение количества даже на один приведёт к тому, что ваш клиент не будет работать.

> [!TIP]
> - [**Geometry Dash версии 2.2 и выше**](#geometry-dash-версии-22-и-выше)
> - [**Geometry Dash версии 2.1**](#geometry-dash-версии-21)
> - [**Geometry Dash версии 2.0 и ниже**](#geometry-dash-версии-20-и-ниже)
> - [**Создание клиента для Android**](#создание-клиента-для-android)
> - [**Создание клиента для iOS**](#создание-клиента-для-ios)

> [!NOTE]
> ### Geometry Dash версии 2.2 и выше
> Сервер Geometry Dash — `https://www.boomlings.com/database` — 34 символа<br>
> Base64 — `aHR0cDovL3d3dy5ib29tbGluZ3MuY29tL2RhdGFiYXNl` — 44 символа<br>
> Музыка с библиотек — `https://www.newgrounds.com/audio/download/%i` — 44 символа

**Нам нужно заменить ссылки сервера с оригинальных на наши**

<details>
  <summary>Откройте .exe или .so файл вашего сервера в notepad++</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/3b231d8a-e009-4614-9daa-afb42cc87e30" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/59e17762-3107-43dc-b075-9973df09c2df" />
</details>

**Теперь заменяем base64 ссылки**

<details>
  <summary>Откройте сайт для конвертации base64 и введите туда свою ссылку</summary>
  <p><i>Если ссылка короче, добавляйте "/" в конец</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/457ae2fb-11b8-47f9-8c73-c3acf9c264a6" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/fdaf3414-b7b2-4932-9ffe-bac0783fe66e" />
</details>

**Далее нам нужно заменить ссылку для правильной работы музыки с библиотек**

Ссылка, которой мы заменяем музыку с библиотек — `https://ваш_домен/music/%i`

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/69eee80e-ed44-485b-a45f-bcbb11fa5c9c" />
</details>

Если вы делаете клиент на Android или iOS, перейдите по соответствующей ссылке:
- [**Создание клиента для Android**](#создание-клиента-для-android)
- [**Создание клиента для iOS**](#создание-клиента-для-ios)

**Ваш клиент готов!**

> [!NOTE]
> ### Geometry Dash версии 2.1
> Сервер Geometry Dash — `http://www.boomlings.com/database` — 33 символа<br>
> Base64 — `aHR0cDovL3d3dy5ib29tbGluZ3MuY29tL2RhdGFiYXNl` — 44 символа

**Нам нужно заменить ссылки сервера с оригинальных на наши**

<details>
  <summary>Откройте .exe или .so файл вашего сервера в notepad++</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/3b231d8a-e009-4614-9daa-afb42cc87e30" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/59e17762-3107-43dc-b075-9973df09c2df" />
</details>

**Теперь заменяем base64 ссылки**

<details>
  <summary>Откройте сайт для конвертации base64 и введите туда свою ссылку</summary>
  <p><i>Если ссылка короче, добавляйте "/" в конец</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/457ae2fb-11b8-47f9-8c73-c3acf9c264a6" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/fdaf3414-b7b2-4932-9ffe-bac0783fe66e" />
</details>

Если вы делаете клиент на Android или iOS, перейдите по соответствующей ссылке:
- [**Создание клиента для Android**](#создание-клиента-для-android)
- [**Создание клиента для iOS**](#создание-клиента-для-ios)

**Ваш клиент готов!**

> [!NOTE]
> ### Geometry Dash версии 2.0 и ниже
> Сервер Geometry Dash — `http://www.boomlings.com/database` — 33 символа

**Нам нужно заменить ссылки сервера с оригинальных на наши**

<details>
  <summary>Откройте .exe или .so файл вашего сервера в notepad++</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/3b231d8a-e009-4614-9daa-afb42cc87e30" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/59e17762-3107-43dc-b075-9973df09c2df" />
</details>

Если вы делаете клиент на Android или iOS, перейдите по соответствующей ссылке:
- [**Создание клиента для Android**](#создание-клиента-для-android)
- [**Создание клиента для iOS**](#создание-клиента-для-ios)

**Ваш клиент готов!**

> [!NOTE]
> ### Создание клиента для Android
> Был написан [@ausansdev](https://github.com/ausansdev)
> 
> Сервер Geometry Dash — `https://www.boomlings.com/database` — 34 символа<br>
> Base64 — `aHR0cDovL3d3dy5ib29tbGluZ3MuY29tL2RhdGFiYXNl` — 44 символа<br>
> Музыка с библиотек — `https://www.newgrounds.com/audio/download/%i` — 44 символа<br>
> Название пакета Geometry Dash — `com.robtopx.geometryjump` — `robtopx` — 7 символов, `geometryjump` — 12 символов

**Установка инструмента для создания Android версии**

Скачайте APKToolGD и разархивируйте файлы в любую папку.

<details>
  <summary>Переместите .apk файл из Geometry Dash в нашу папку</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/20536491-b7a6-4774-bf2c-580dcbb27707" />
</details>

Откройте `tool.bat` или `tool.sh` (в зависимости от вашей операционной системы).

<details>
  <summary>Введите название вашего .apk файла (с расширением)</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/76be02f5-5fc8-4971-86ee-dd5d57f4b226" />
</details>

**Cоздание Android версии**

<details>
  <summary>В меню введите цифру 1 и нажмите Enter.</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/b8108b14-75ef-4f50-a449-73a615b94705" />
</details>

<details>
  <summary>Ожидайте появления сообщения `Press Enter to continue...`</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/e0f308cc-4af6-4c50-9a8b-4c37a286c66f" />
</details>

<details>
  <summary>В директории появится новая папка, название которой зависит от вашего .apk файла</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/f6b3aff1-30a3-4786-a5be-74e585414604" />
</details>

<details>
  <summary>Перейдите в папку lib в папке вашего клиента</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/a3cbb886-d04f-4a22-b644-4c413f55e3f4" />
</details>

<details>
  <summary>В данной папке будет находиться ещё несколько папок, вам нужны все</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/5fc379d8-6a7f-4e62-80e7-44eb49ef6e50" />
</details>

<details>
  <summary>Заходите поочерёдно в каждую папку, открывайте файл libcocos2dcpp.so и выполняйте действия с заменой ссылок</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/34231dd7-c82f-483d-8ba6-c7fec18eb7d1" />
</details>

Действия с заменой ссылок расписаны в туториалах выше
- [**Geometry Dash версии 2.2 и выше**](#geometry-dash-версии-22-и-выше)
- [**Geometry Dash версии 2.1**](#geometry-dash-версии-21)
- [**Geometry Dash версии 2.0 и ниже**](#geometry-dash-версии-20-и-ниже)

**Изменение пакета приложения**

<details>
  <summary>Перейдите в папку с клиентом и откройте файл `AndroidManifest.xml` с помощью Notepad++</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/151e0cb7-3da8-474d-8731-355502b4a3c7" />
</details>

1. Перейдите в папку декомпилированного apk, затем в папку `smali` -> `com`. Найдите папку `robtopx` и измените её название (можно использовать любое имя на латинице, главное, чтобы оно совпадало по количеству символов). Также измените название папки `geometryjump` внутри `robtopx`.

<details>
  <summary>Затем откройте Notepad++ и нажмите Ctrl+F, перейдите в раздел "Найти в файлах". Введите данные, показанные на картинке, и нажмите "Заменить в файлах"</summary>
  <p>Удостоверьтесь, что папка снизу — папка вашего клиента!</p>
  <img width="50%" src="https://github.com/user-attachments/assets/2452696a-7758-4f0b-8e3c-cca20a895754" />
</details>

<details>
  <summary>Повторите ту же процедуру, добавив `L` в начале и заменив точки на `/`. Нажмите "Заменить в файлах"</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/bd3f2da3-b58d-4ddb-be86-58f2d034b058" />
</details>

**Компиляция вашего клиента**

Вернитесь в папку, где находится скрипт, и запустите его снова.

<details>
  <summary>Введите число 2 и нажмите Enter</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/b8108b14-75ef-4f50-a449-73a615b94705" />
</details>

Если при выполнении ошибок не возникло, у вас должен появиться новый .apk файл.

**Ваш клиент готов!**

> [!NOTE]
> ### Создание клиента для iOS
> Не готово.

.