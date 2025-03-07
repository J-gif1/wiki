### [Домой](https://github.com/MegaSa1nt/GMDprivateServer/wiki/Домашняя-страница) | Русский • [English](https://github.com/MegaSa1nt/GMDprivateServer/wiki/Setup-Discord-notifications)

## Установка уведомлений Discord

> [!IMPORTANT]
> ### Что нам понадобится:
> - [notepad++](https://github.com/notepad-plus-plus/notepad-plus-plus/releases) — для изменения файлов
> - Любой FTP клиент. В примерах используется [WinSCP](https://winscp.net/eng/download.php)
> - Discord сервер для вашей приватки

> [!TIP]
> - [**Создание вебхуков**](#создание-вебхуков)
> - [**Настройка уведомлений**](#настройка-уведомлений)

### Создание вебхуков

<details>
  <summary>Откройте настройки канала, в котором вы хотите видеть уведомления по чему-то</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/bd0af5c9-c7f2-4022-bdda-e86391e7a9ac" />
</details>

<details>
  <summary>Перейдите во вкладку «Интеграция»</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/9e753063-510c-499b-af67-210b129461e7" />
</details>

<details>
  <summary>Нажмите на кнопку «Создать вебхук»</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/a54813da-805d-470b-bf51-f1bb3a756fb5" />
</details>

<details>
  <summary>Настройте вебхук. Далее вам понадобится на него ссылка</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/1fc4db63-fd8e-41c4-b683-9c58f9163d22" />
</details>

### Настройка уведомлений

<details>
  <summary>Зайдите в FTP сервера и откройте файл config/discord.php</summary>
  <img src="https://github.com/user-attachments/assets/314f001a-6763-4f25-b87a-5c1da3ec0ab7" />
  <img src="https://github.com/user-attachments/assets/679ceb19-3a8b-4157-84f7-b0d2d9adce28" />
</details>

<details>
  <summary>Вы должны увидеть перед собой это</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/a4f1c017-a359-40ae-b584-d0369c66b502" />
</details>

<details>
  <summary>Пролистните ниже и настройте параметры. Рекомендуем настроить всё</summary>
  <p>• Установите «$webhooksEnabled» на «true»</p>
  <p>• Настройте вебхуки. Вставьте ссылку на вебхук, который вы сделали выше.</p>
  <p>    • Рекомендуем вставлять ссылку на вебхук в публичный канал в типы «rate» и «daily» — уведомления о рейтах/анрейтах и новые Daily/Weekly/Ивенты</p>
  <p>    • Закрытые каналы — каналы, которые видят только модераторы/администраторы</p>
  <p>• Описания уведомлений и остальные параметры вы можете прочитать в комментарии в файле</p>
  <img width="50%" src="https://github.com/user-attachments/assets/30a15736-6534-41de-959a-9446e4f4aacc" />
</details>

**Вебхуки готовы!**