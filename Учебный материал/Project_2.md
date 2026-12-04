# Проект 2 - Вёрстка

<details> <summary><strong>Тест-кейсы</strong></summary>

<table> <thead> <tr> <th align="center">ID тест-кейса</th> <th align="center">Заголовок тест-кейса</th> <th align="center">Тело тест-кейса</th> <th align="center">Ожидаемый результат</th> <th align="center">Статус проверки</th> <th align="center">ID багов</th> </tr> </thead> <tbody> <tr> <td align="left">1</td> <td align="left">Оформление главной страницы</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Обратить внимание на оформление страницы.</td> <td align="left">- Фон: белый<br>- Картинка: Брейни<br>- Есть заголовок<br>- Есть подзаголовок<br>- Есть поле ввода баллов<br>- Есть кнопка "Посчитать результаты"</td> <td align="left">Passed</td> <td align="left"></td> </tr> <tr> <td align="left">2</td> <td align="left">Заголовок "Узнай свой уровень английского" — внешний вид</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Обратить внимание на заголовок.</td> <td align="left">- Цвет заголовка: чёрный<br>- Размер заголовка: большой<br>- Стиль: жирный<br>- Расположение: левый край, верхняя половина</td> <td align="left">Passed</td> <td align="left"></td> </tr> <tr> <td align="left">3</td> <td align="left">Подзаголовок: "по результатам IELTS прямо сейчас!"</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Обратить внимание на подзаголовок.</td> <td align="left">- Цвет: серый<br>- Размер: средний<br>- Стиль: стандартный<br>- Расположение: левый край, под заголовком</td> <td align="left">Passed</td> <td align="left"></td> </tr> <tr> <td align="left">4</td> <td align="left">Поле для ввода данных</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Обратить внимание на поле ввода данных.</td> <td align="left">- Пустое поле<br>- Поле ввода выделено линией (нижнее подчёркивание)<br>- Цвет: серый</td> <td align="left">Failed</td> <td align="left">BUG1</td> </tr> <tr> <td align="left">5</td> <td align="left">Кнопка "Посчитать результаты"</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Обратить внимание на кнопку "Посчитать результаты".</td> <td align="left">- Форма: прямоугольная со скруглёнными углами<br>- Цвет: оранжевый<br>- Стиль формы кнопки: с тенью<br>- Выравнивание: по левой стороне</td> <td align="left">Failed</td> <td align="left">BUG2</td> </tr> <tr> <td align="left">6</td> <td align="left">Текст кнопки "Посчитать результаты"</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Обратить внимание на кнопку "Посчитать результаты".</td> <td align="left">- Цвет текста: белый<br>- Размер текста: средний<br>- Стиль текста: стандартный<br>- Выравнивание текста: по центру<br>- При вводе баллов и нажатии кнопки "Посчитать результаты" открывается страница с результатами</td> <td align="left">Passed</td> <td align="left"></td> </tr> <tr> <td align="left">7</td> <td align="left">Страница с результатом</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Ввести балл в поле для ввода данных (0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5, 5.5, 6, 6.5, 7, 7.5, 8, 8.5, 9).<br>2. Нажать "Посчитать результаты".</td> <td align="left">- Фон страницы: белый<br>- На странице присутствует карточка с результатом<br>- На странице появилась картинка с уровнем английского языка</td> <td align="left">Failed</td> <td align="left">BUG3</td> </tr> <tr> <td align="left">8</td> <td align="left">Карточка с результатом</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Ввести балл в поле для ввода данных.<br>2. Нажать "Посчитать результаты".<br>3. Обратить внимание на карточку с результатом.</td> <td align="left">- Форма карточки: прямоугольная с закруглёнными углами<br>- Есть заголовок<br>- Есть текст с результатом<br>- Есть картинка с результатом</td> <td align="left">Passed</td> <td align="left"></td> </tr> <tr> <td align="left">9</td> <td align="left">Заголовок в карточке с результатом</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Ввести балл в поле для ввода данных.<br>2. Нажать "Посчитать результаты".<br>3. Обратить внимание на текст в карточке с результатом.</td> <td align="left">- Заголовок "Ваш результат"<br>- Цвет заголовка: чёрный<br>- Размер заголовка: большой<br>- Стиль: жирный<br>- Выравнивание: по левому краю карточки</td> <td align="left">Failed</td> <td align="left">BUG4</td> </tr> <tr> <td align="left">10</td> <td align="left">Текст в карточке с результатом</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Ввести балл в поле для ввода данных.<br>2. Нажать "Посчитать результаты".<br>3. Обратить внимание на текст в карточке с результатом.</td> <td align="left">- Текст "Ваш уровень по системе IELTS — ..."<br>- Цвет: серый<br>- Размер: средний<br>- Стиль: стандартный<br>- Выравнивание: по левому краю карточки</td> <td align="left">Failed</td> <td align="left">BUG4</td> </tr> <tr> <td align="left">11</td> <td align="left">Результат в карточке с результатом</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Ввести балл в поле для ввода данных.<br>2. Нажать "Посчитать результаты".<br>3. Обратить внимание на текст в карточке с результатом.</td> <td align="left">- Результат "Буква + Цифра (A1, A2, B1, B2, C1, C2) и в скобках расшифровка"<br>- Расшифровка написана на русском языке<br>- Цвет: серый<br>- Размер: средний<br>- Стиль: жирный<br>- Выравнивание: по левому краю карточки</td> <td align="left">Failed</td> <td align="left">BUG4</td> </tr> <tr> <td align="left">12</td> <td align="left">Стрелка "Назад"</td> <td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Ввести балл в поле для ввода данных.<br>2. Нажать "Посчитать результаты".<br>3. Обратить внимание на стрелку в левом верхнем углу страницы.</td> <td align="left">- Цвет: серый<br>- Размер: средний<br>- Выравнивание: верхний левый угол экрана<br>- Отступ: небольшой отступ от левого края</td> <td align="left">Failed</td> <td align="left">BUG5</td> </tr> </tbody> </table>

</details>

<details>
<summary><strong>Баг-репорты</strong></summary>

<table>
<thead>
<tr>
<th align="center">ID бага</th>
<th align="center">Заголовок</th>
<th align="center">Как воспроизводить?</th>
<th align="center">Ожидаемый результат</th>
<th align="center">Фактический результат</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left">1</td>
<td align="left">Главная страница калькулятора знания английского языка. Лишний текст "Полученный балл".</td>
<td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Обратить внимание на поле ввода данных.</td>
<td align="left">- Пустое поле.</td>
<td align="left">Присутствует текст "Полученный балл" — его не должно быть.</td>
</tr>
<tr>
<td align="left">2</td>
<td align="left">Главная страница. Кнопка имеет отступ от левого края, его не должно быть.</td>
<td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Обратить внимание на кнопку "Посчитать результаты".</td>
<td align="left">- Выравнивание: по левой стороне.</td>
<td align="left">У кнопки присутствует отступ от левого края.</td>
</tr>
<tr>
<td align="left">3</td>
<td align="left">Отсутствует картинка в результате уровня A2 (Elementary).</td>
<td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Ввести в поле "Полученный балл" значения 3 и 3.5.<br>2. Нажать на кнопку подсчёта результатов.</td>
<td align="left">- На странице результата есть картинка с уровнем знания языка.</td>
<td align="left">Картинка с уровнем знания языка отсутствует.</td>
</tr>
<tr>
<td align="left">4</td>
<td align="left">Страница с результатом. Выравнивание по центру, а должно быть по левому краю.</td>
<td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Ввести любой балл в поле "Полученный балл".<br>2. Нажать на кнопку подсчёта результатов.</td>
<td align="left"><strong>Заголовок в карточке с результатом:</strong><br>- Выравнивание: по левому краю карточки.<br><br><strong>Текст в карточке с результатом:</strong><br>- Выравнивание: по левому краю карточки.<br><br><strong>Результат в карточке с результатом:</strong><br>- Цвет: серый.<br>- Выравнивание: по левому краю карточки.<br>- Расшифровка уровня на русском языке.</td>
<td align="left"><strong>Заголовок, текст и результат:</strong><br>- Выравнивание: по центру.<br><br><strong>Результат:</strong><br>- Цвет: серый.<br>- Расшифровка: текст на английском языке.</td>
</tr>
<tr>
<td align="left">5</td>
<td align="left">Страница с результатом. Стрелка "Назад" маленькая, чёрного цвета.</td>
<td align="left"><strong>Предусловие:</strong> открыт сайт <a href="https://brainy-qa.github.io/ielts-score/">IELTS Score</a><br><br><strong>Шаги воспроизведения:</strong><br>1. Ввести балл в поле для ввода данных.<br>2. Нажать "Посчитать результаты".<br>3. Обратить внимание на стрелку в левом верхнем углу страницы.</td>
<td align="left">- Цвет: серый.<br>- Размер: средний.<br>- Отступ: небольшой отступ от левого и верхнего края.</td>
<td align="left">- Цвет: чёрный.<br>- Размер: маленький.<br>- Отступ: отсутствует.</td>
</tr>
</tbody>
</table>

</details>
