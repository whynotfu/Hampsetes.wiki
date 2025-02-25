# База данных для осуществления механизма ролей

<table>
  <tr>
    <th><b>login</b></th>
    <th><b>password</b></th>
    <th><b>role</b></th>
    <th><b>task_1</b></th>
    <th><b>task_2</b></th>
    <th><b>task_3</b></th>
    <th><b>taask_4</b></th>
    <th><b>task_5</b></th>
    <th><b>is_auth</b></th>
  </tr>
  <tr>
    <td> 
         <p>логин пользователя </p>
         <p>(text) </p>
    </td>
    <td>
         <p>пароль пользователя </p>
         <p>(text) </p>
    </td>
    <td>
         <p>роль пользователь/админ</p>
         <p>(text) </p>
    </td>
    <td>
         <p>статистика по заданию №1</p>
         <p>(bool) или (number) ?</p>
    </td>
    <td>
         <p>статистика по заданию №2</p>
         <p>(bool) или (number) ?</p>
    </td>
    <td>
         <p>статистика по заданию №3</p>
         <p>(bool) или(number) ?</p>
     </td>
    <td>
         <p>статистика по заданию №4</p>
         <p>(bool) или (number) ?</p>
   </td>
    <td>
         <p>статистика по заданию №5</p>
         <p>(bool) или (number) ?</p>
    </td>
    <td>
         <p>проверка прошел ли пользователь авторизацию (для безопасности)</p>
         <p>(bool)</p>
    </td>
  </tr>
</table>
<h3>Ответ сервера при авторизации</h3>

<h3>Ответ сервера при регистрации</h3>


<h3>Функции пользователя</h3>
<ul>
  <li>Пользователь может просмотреть <b>свою статистику </b> по всем заданиям</li>
  <p>get_my_stat —> stat & task_1 & task_2 & task_3 & task_4 & task_5</p>
</ul>

<h3>Функции админа </h3>
<ul>
  <li>Администратор может просмотреть статистику <b>всех пользователей по всем заданиям</b></li>
  <p>get_all_stat —> stat & <b> login_1 </b> & task_1 & task_2 & task_3 & task_4 & task_5</p>
  <p> stat & <b> login_2 </b> & task_1 & task_2 & task_3 & task_4 & task_5 </p>
  <p> stat & <b>login_3 </b> & task_1 & task_2 & task_3 & task_4 & task_5 </p>
  <hr style = "border-bottom: dashed 1px">
  <p>
</ul>
