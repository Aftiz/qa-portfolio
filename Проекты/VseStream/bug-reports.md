
# Баг-репорты, которые я встретил как пользователь платформы

## Баг-репорт #1

<table border="1" cellpadding="6" cellspacing="0" width="100%">
<tr>
<td width="30%" bgcolor="#c9daf8"><strong>Заголовок</strong></td>
<td>В интеграции чата при выборе загруженного шрифта применяется стандартный</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Описание</strong></td>
<td>Если загрузить свой шрифт и выбрать его, всё равно отображается шрифт из стандартного списка. Новый шрифт появляется и его можно выбрать, но визуально шрифт остаётся стандартным.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Шаги воспроизведения</strong></td>
<td>
<strong>Предусловие:</strong>
<ol>
<li>Нужно открыть сайт и быть залогиненным на нём: <a href="https://vsestream.live/">https://vsestream.live/</a></li>
<li>Заранее скачать любой шрифт, например: <a href="https://www.fonts.uprock.ru/fonts/pixel-ultima">Pixel Ultima</a></li>
</ol>
<strong>Шаги:</strong>
<ol>
<li>Выбрать раздел «Интеграция»</li>
<li>В боковом меню войти в раздел «ОБС»</li>
<li>Выбрать подраздел «Чат на экране»</li>
<li>В разделе «Оформление» найти блок «Текст»</li>
<li>В строке «Свой шрифт» нажать «Заменить»</li>
<li>Выбрать заранее скачанный шрифт</li>
<li>Выбрать его в блоке «Текст», в строке «Шрифт»</li>
</ol>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Ожидаемый результат</strong></td>
<td>Шрифт применяется и отображается в предпросмотре и в ОБС.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Фактический результат</strong></td>
<td>Шрифт применяется, но в предпросмотре и в ОБС всё равно отображается стандартный шрифт.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Скриншоты</strong></td>
<td>
<a href="https://github.com/Aftiz/qa-portfolio/blob/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-001-1.png">
<img src="https://raw.githubusercontent.com/Aftiz/qa-portfolio/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-001-1.png" width="48%" alt="BUG-001-1">
</a>
<a href="https://github.com/Aftiz/qa-portfolio/blob/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-001-2.png">
<img src="https://raw.githubusercontent.com/Aftiz/qa-portfolio/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-001-2.png" width="48%" alt="BUG-001-2">
</a>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Окружение</strong></td>
<td>
<ul>
<li>Прод</li>
<li>Браузер Google Chrome Версия 158.0.8127.89, Yandex Browser Версия 26.11.1.1152</li>
</ul>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Тестовое устройство</strong></td>
<td>ПК (кастомная сборка): AMD Ryzen 7 7700, AMD Radeon RX 7800 XT (драйвер Adrenalin 26.11.2), 32 ГБ DDR5, SSD, Windows 11 Pro 26H2, монитор 2560×1440 165 Гц.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Исполнитель</strong></td>
<td>Разработчик</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Наблюдатели</strong></td>
<td>Менеджеры</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Автор</strong></td>
<td>Дуков Максим</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Статус</strong></td>
<td>Бэклог</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Дата создания</strong></td>
<td>15.11.2026</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Серьёзность</strong></td>
<td>Normal (Можно выбрать любой другой шрифт, на функционал самого чата не влияет, только внешний вид)</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Приоритет</strong></td>
<td>Normal</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Статус</strong></td>
<td>Исправлен</td>
</tr>
</table>

## Баг-репорт #2

<table border="1" cellpadding="6" cellspacing="0" width="100%">
<tr>
<td width="30%" bgcolor="#c9daf8"><strong>Заголовок</strong></td>
<td>Отображается желтый квадрат в оверлее в ОБС</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Описание</strong></td>
<td>Когда пользователь заказывает музыку на стрим, в левом верхнем углу оверлея появляется жёлтый квадрат.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Шаги воспроизведения</strong></td>
<td>
<strong>Предусловие:</strong>
<ol>
<li>Нужно открыть сайт и быть залогиненным на нём: <a href="https://vsestream.live/">https://vsestream.live/</a></li>
</ol>
<strong>Шаги:</strong>
<ol>
<li>Выбрать раздел «Интеграция»</li>
<li>В боковом меню войти в раздел «ОБС»</li>
<li>Выбрать подраздел «Заказ музыки/видео»</li>
<li>Нажать «Настройки»</li>
<li>Нажать «Вид на стриме»</li>
<li>В блоке «Вид оверлея» выбрать «Карточка - пластинка или обложка»</li>
<li>Нажать «Сохранить»</li>
<li>Открыть ОБС, сцену, где установлен данный оверлей.</li>
<li>На сайте обратить внимание на поле ввода «Вставьте ссылку на видео» в подразделе «Заказ музыки/видео»</li>
<li>Вставить ссылку на любую песню, например <a href="https://youtu.be/jIBzRw6XHno?si=lrZQuwbYjlic3sWv">https://youtu.be/jIBzRw6XHno</a> и нажать кнопку «Сохранить»</li>
<li>Дождаться, когда появится оверлей с песней в ОБС</li>
</ol>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Ожидаемый результат</strong></td>
<td>Чистый оверлей без лишних деталей.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Фактический результат</strong></td>
<td>В левом верхнем углу появляется жёлтый квадрат.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Скриншот</strong></td>
<td>
<a href="https://github.com/Aftiz/qa-portfolio/blob/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-002.png">
<img src="https://raw.githubusercontent.com/Aftiz/qa-portfolio/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-002.png" width="70%" alt="BUG-002">
</a>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Окружение</strong></td>
<td>
<ul>
<li>Прод</li>
<li>Браузер Google Chrome Версия 158.0.8127.89</li>
<li>OBS Studio v. 33.0.3</li>
</ul>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Тестовое устройство</strong></td>
<td>ПК (кастомная сборка): AMD Ryzen 7 7700, AMD Radeon RX 7800 XT (драйвер Adrenalin 26.11.2), 32 ГБ DDR5, SSD, Windows 11 Pro 26H2, монитор 2560×1440 165 Гц.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Исполнитель</strong></td>
<td>Разработчик</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Наблюдатели</strong></td>
<td>Менеджеры</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Автор</strong></td>
<td>Дуков Максим</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Статус</strong></td>
<td>Бэклог</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Дата создания</strong></td>
<td>20.11.2026</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Серьёзность</strong></td>
<td>Minor (Всё работает корректно, присутствует только небольшой графический артефакт)</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Приоритет</strong></td>
<td>Minor</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Статус</strong></td>
<td>Исправлен</td>
</tr>
</table>

## Баг-репорт #3

<table border="1" cellpadding="6" cellspacing="0" width="100%">
<tr>
<td width="30%" bgcolor="#c9daf8"><strong>Заголовок</strong></td>
<td>Панель модератора, ползунок звука не сохраняет установленную громкость после смены трека</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Описание</strong></td>
<td>Модератор регулирует громкость музыки ползунком, но когда зритель заказывает новый трек и он начинает воспроизводиться, звук автоматически выставляется на 100%, а ползунок остаётся в позиции, которую выбрал модератор.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Шаги воспроизведения</strong></td>
<td>
<strong>Предусловие:</strong>
<ol>
<li>Открыть панель модератора</li>
</ol>
<strong>Шаги:</strong>
<ol>
<li>Выбрать раздел «Интеграция»</li>
<li>В боковом меню войти в раздел «ОБС»</li>
<li>Выбрать подраздел «Заказ музыки/видео»</li>
<li>На сайте обратить внимание на поле ввода «Вставьте ссылку на видео» в подразделе «Заказ музыки/видео»</li>
<li>Вставить ссылку на любую песню, например <a href="https://youtu.be/jIBzRw6XHno?si=lrZQuwbYjlic3sWv">https://youtu.be/jIBzRw6XHno</a> и нажать кнопку «Сохранить»</li>
<li>Вставить второй любой трек в очередь, например <a href="https://youtu.be/GnEndI-3nq0?si=nCTfnQ64Xvotx6kL">https://youtu.be/GnEndI-3nq0</a> и нажать кнопку «Сохранить»</li>
<li>Дождаться, когда появится оверлей и заиграет музыка в ОБС</li>
<li>В панели модератора уменьшить или увеличить громкость музыки, например на 25%</li>
<li>Дождаться, когда трек закончится и заиграет следующий</li>
<li>Обратить внимание, что громкость в новом треке 100%, а в панели модератора выставлено 25%</li>
</ol>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Ожидаемый результат</strong></td>
<td>При смене трека громкость будет соответствовать громкости, выставленной модератором.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Фактический результат</strong></td>
<td>Громкость сбрасывается на 100%, а ползунок остаётся в положении, которое выставил модератор. Например, ползунок стоит на 25%, а по факту звук идёт на 100%. При этом уменьшить громкость теперь можно максимум на 25%, так как ниже 0 ползунок опустить нельзя.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Скриншот</strong></td>
<td>
<a href="https://github.com/Aftiz/qa-portfolio/blob/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-003.png">
<img src="https://raw.githubusercontent.com/Aftiz/qa-portfolio/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-003.png" width="70%" alt="BUG-003">
</a>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Окружение</strong></td>
<td>
<ul>
<li>Прод</li>
<li>Браузер Google Chrome Версия 158.0.8127.89</li>
</ul>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Тестовое устройство</strong></td>
<td>ПК (кастомная сборка): AMD Ryzen 7 7700, AMD Radeon RX 7800 XT (драйвер Adrenalin 26.11.2), 32 ГБ DDR5, SSD, Windows 11 Pro 26H2, монитор 2560×1440 165 Гц.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Исполнитель</strong></td>
<td>Разработчик</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Наблюдатели</strong></td>
<td>Менеджеры</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Автор</strong></td>
<td>Дуков Максим</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Статус</strong></td>
<td>Бэклог</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Дата создания</strong></td>
<td>20.11.2026</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Серьёзность</strong></td>
<td>Critical (возможность модератору редактировать громкость музыки на стриме, чтобы стример не отвлекался от стрима)</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Приоритет</strong></td>
<td>Normal</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Статус</strong></td>
<td>Исправлен</td>
</tr>
</table>

## Баг-репорт #4

<table border="1" cellpadding="6" cellspacing="0" width="100%">
<tr>
<td width="30%" bgcolor="#c9daf8"><strong>Заголовок</strong></td>
<td>Расширение для браузера, в чате Twitch при нажатии на никнейм пользователя появляется сообщение «Не удалось загрузить данные»</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Описание</strong></td>
<td>Не загружается информация и статистика о пользователе при нажатии на никнейм пользователя в чате Twitch.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Шаги воспроизведения</strong></td>
<td>
<strong>Предусловие:</strong>
<ol>
<li>Установить расширение <a href="https://chromewebstore.google.com/">VSTTV - смайлы и гифки для Twitch</a></li>
</ol>
<strong>Шаги:</strong>
<ol>
<li>Зайти на любой канал, например <a href="https://www.twitch.tv/aftiz">https://www.twitch.tv/aftiz</a></li>
<li>Открыть раздел «Чат»</li>
<li>Написать что-нибудь в чат</li>
<li>Нажать на свой никнейм или другого пользователя</li>
</ol>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Ожидаемый результат</strong></td>
<td>Открывается карточка с подробной информацией о пользователе и его статистикой на данном канале.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Фактический результат</strong></td>
<td>Открывается карточка с текстом «Не удалось загрузить данные».</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Скриншот</strong></td>
<td>
<a href="https://github.com/Aftiz/qa-portfolio/blob/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-004.png">
<img src="https://raw.githubusercontent.com/Aftiz/qa-portfolio/main/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B/VseStream/screenshots/BUG-004.png" width="70%" alt="BUG-004">
</a>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Окружение</strong></td>
<td>
<ul>
<li>Прод</li>
<li>Браузер Google Chrome Версия 158.0.8127.89</li>
<li>Yandex Browser Версия 26.11.1.1152</li>
</ul>
</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Тестовое устройство</strong></td>
<td>ПК (кастомная сборка): AMD Ryzen 7 7700, AMD Radeon RX 7800 XT (драйвер Adrenalin 26.11.2), 32 ГБ DDR5, SSD, Windows 11 Pro 26H2, монитор 2560×1440 165 Гц.</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Исполнитель</strong></td>
<td>Разработчик</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Наблюдатели</strong></td>
<td>Менеджеры</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Автор</strong></td>
<td>Дуков Максим</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Статус</strong></td>
<td>Бэклог</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Дата создания</strong></td>
<td>20.11.2026</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Серьёзность</strong></td>
<td>Critical (нельзя посмотреть профиль пользователя)</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Приоритет</strong></td>
<td>Normal</td>
</tr>
<tr>
<td bgcolor="#c9daf8"><strong>Статус</strong></td>
<td>Исправлен</td>
</tr>
</table>

