# База данных для осуществления механизма ролей #

<table>
  <tr>
    <th><b>Поле</b></th>
    <th><b>Тип</b></th>
    <th><b>Описание</b></th>
  </tr>
  <tr>
    <td>login</td>
    <td>text</td>
    <td>Логин пользователя (уникальный идентификатор).</td>
  </tr>
  <tr>
    <td>password</td>
    <td>text</td>
    <td>Пароль пользователя.</td>
  </tr>
  <tr>
    <td>role</td>
    <td>text</td>
    <td>Роль пользователя: "user" или "admin".</td>
  </tr>
  <tr>
    <td>balance</td>
    <td>number</td>
    <td>Текущий баланс пользователя.</td>
  </tr>
  <tr>
    <td>total_bets</td>
    <td>number</td>
    <td>Общее количество сделанных ставок.</td>
  </tr>
  <tr>
    <td>total_wins</td>
    <td>number</td>
    <td>Общая сумма выигрышей пользователя.</td>
  </tr>
  <tr>
    <td>last_login</td>
    <td>timestamp</td>
    <td>Время последней авторизации пользователя.</td>
  </tr>
  <tr>
    <td>is_auth</td>
    <td>bool</td>
    <td>Флаг, указывающий, прошел ли пользователь авторизацию (true/false).</td>
  </tr>
</table>

<details>
  <summary>Ответ сервера при авторизации</summary>
  <pre>
auth & login & password → auth - (ошибка авторизации, например, неверный логин или пароль)
                        → auth + log + user (успешная авторизация обычного пользователя)
                        → auth + log + admin (успешная авторизация администратора)
  </pre>
</details>

<details>
  <summary>Ответ сервера при регистрации</summary>
  <pre>
reg & login & password → reg + (успешная регистрация нового пользователя)
                       → reg - (ошибка при регистрации, например, такой логин уже существует)
  </pre>
</details>

## Функции пользователя

<details>
  <summary>Просмотр общей статистики всех пользователей</summary>
  <pre>
Администратор может запросить статистику всех зарегистрированных пользователей:

get_all_stat —> stat & login_1 & balance & total_bets & total_wins
                          stat & login_2 & balance & total_bets & total_wins
                          ...
                          stat & login_n & balance & total_bets & total_wins
  </pre>
</details>

<details>
  <summary>Просмотр статистики конкретного пользователя</summary>
  <pre>
Администратор может запросить статистику определенного пользователя, зная его логин:

get_personal_stat & login —> stat & login & balance & total_bets & total_wins
  </pre>
</details>

<details>
  <summary>Пополнение счёта пользователя</summary>
  <pre>
Администратор может пополнить баланс определенного пользователя, зная его логин:

add_money & login 
  </pre>
</details>

<p>by <b>Ilya</b> wiki version by <b>whynotfu</b></p>
<a href= "https://docs.google.com/document/d/1gO6Yh2V4_knd8jhQvtMze9vzaqeWeUQspR_9x71TU4w/edit?tab=t.0"><p>Link to docs version of this file by <b>Ilya</b></p></a>
