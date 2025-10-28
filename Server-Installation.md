### [Home](https://github.com/MegaSa1nt/GMDprivateServer/wiki) | [Русский](https://github.com/MegaSa1nt/GMDprivateServer/wiki/Домашняя-страница) • English

## Server Installation

> [!IMPORTANT]
> ### Prerequisites:
> - Basic understanding of web development
> - Any web server that supports PHP (Apache/nginx)
>     - *GMDprivateServer officially only supports Apache and nginx*
> - PHP 7.0+
> - MySQL or MariaDB
> - Any FTP client. [WinSCP](https://winscp.net/eng/download.php) is used in this tutorial

### File setup

<details>
  <summary>Войдите в FTP вашего сервера</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/7ef6e4ee-db02-4afc-b206-f2f66c6f9d02" />
</details>

<details>
  <summary>Загрузите файлы в папку, где находится ваша приватка. На хостингах этой папкой обычно является public_html, htdocs или www</summary>
  <img src="https://github.com/user-attachments/assets/75637880-c71a-4de3-af2f-70898d0fb1a8" />
</details>

<details>
  <summary>Откройте <a href="https://github.com/MegaSa1nt/GMDprivateServer/blob/new/config/connection.php">этот файл</a> (config/connection.php) и введите данные вашего сервера в MySQL</summary>
  <img src="https://github.com/user-attachments/assets/8367b5e1-2512-40a5-a44c-d9d5c6249829" />
</details>

### Server setup

<details>
  <summary>Подключитесь к вашему MySQL серверу через любой клиент. Стандартным клиентом для хостингов является phpMyAdmin</summary>
  <img src="https://github.com/user-attachments/assets/bdd9e380-fc03-4ec1-ac8e-4aff90ad89b9" />
</details>

<details>
  <summary>Выберите вашу базу данных (или создайте новую) и импортируйте <a href="https://github.com/MegaSa1nt/GMDprivateServer/blob/new/database.sql">этот файл</a></summary>
  <img src="https://github.com/user-attachments/assets/3010a222-483e-484b-a830-517574dbbea5" />
  <img width="60%" src="https://github.com/user-attachments/assets/e301ca87-a26a-4d3c-a142-28c9bd30d0c7" />
</details>

### Приватка установлена! [Перейти к этапу создания клиентов GD](https://github.com/MegaSa1nt/GMDprivateServer/wiki/Создание-клиентов-GD)

