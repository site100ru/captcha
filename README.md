# Капча «Пример на сложение» + маска телефона

## Состав

```
captcha/              ← копируете на сайт
├── captcha.php       — картинка с примером
├── captcha-check.php — проверки captcha_is_valid() и captcha_phone_is_valid()
├── captcha.js        — загрузка/обновление картинки
├── tel-mask.js       — маска телефона для полей с классом telMask
└── inputmask.min.js  — библиотека Inputmask 5.0.6 (MIT)

example/              ← рабочий пример (index.php — форма, send.php — обработчик)
```

## Что куда подключать (тема WordPress)

Папку `captcha` положить в папку темы. Дальше — 5 мест.

### 1. Начало страницы с формой (например, `index.php`) — запустить сессию

Самая первая строка файла:

```php
<?php session_start(); ?>
```

### 2. Форма — куда отправлять, картинка и поля

В `action` формы указать файл-обработчик (например, `send.php` в папке темы):

```php
<form method="post" action="<?php echo get_template_directory_uri(); ?>/send.php">
```

Внутри формы — картинка и поле ответа:

```html
<img class="captchaImg" width="120" height="40">
<input type="text" name="captcha" required>
```

- класс `captchaImg` обязателен, `src` не писать;
- имя поля строго `captcha`.

Полю телефона добавить класс `telMask` и имя `tel`:

```html
<input type="text" name="tel" class="telMask">
```

### 3. Перед `</body>` — три скрипта, в этом порядке

```php
<script src="<?php echo get_template_directory_uri(); ?>/captcha/inputmask.min.js"></script>
<script src="<?php echo get_template_directory_uri(); ?>/captcha/tel-mask.js"></script>
<script src="<?php echo get_template_directory_uri(); ?>/captcha/captcha.js"></script>
```

### 4. Обработчик (`send.php`) — проверка и возврат на страницу

В начале файла:

```php
<?php
// WordPress — нужен для wp_mail() и add_action()
require_once $_SERVER["DOCUMENT_ROOT"] . "/wp-load.php";

// Капча
require_once __DIR__ . "/captcha/captcha-check.php";

// куда вернуть посетителя — на страницу, откуда пришла форма
$back = !empty($_SERVER["HTTP_REFERER"]) ? $_SERVER["HTTP_REFERER"] : "/";

// Капча
if (!captcha_is_valid(isset($_POST["captcha"]) ? $_POST["captcha"] : null)) {
	$_SESSION["captcha_message"] = "Ошибка! Неверный ответ на пример.";
	header("Location: " . $back);
	exit;
}

// Телефон
if (!captcha_phone_is_valid(isset($_POST["tel"]) ? $_POST["tel"] : null)) {
	$_SESSION["captcha_message"] = "Ошибка! Введите телефон полностью.";
	header("Location: " . $back);
	exit;
}
```

> ### ❗ Дальше ваш код отправки письма. После него — сообщение и возврат:

```php
$_SESSION["captcha_message"] = "Спасибо за заявку!";
header("Location: " . $back);
exit;
```

### 5. Страница с формой — показать сообщение

В том месте страницы, где должно появиться сообщение:

```php
<?php if (!empty($_SESSION["captcha_message"])): ?>
	<p><?php echo htmlspecialchars($_SESSION["captcha_message"]); ?></p>
	<?php unset($_SESSION["captcha_message"]); ?>
<?php endif; ?>
```
