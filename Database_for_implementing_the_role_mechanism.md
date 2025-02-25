# База данных для осуществления механизма ролей #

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
    </td>
    <td>
         <p>пароль пользователя </p>
    </td>
    <td>
         <p>роль пользователь/админ</p>
    </td>
    <td>
         <p>статистика по заданию №1</p>
    </td>
    <td>
         <p>статистика по заданию №2</p>
    </td>
    <td>
         <p>статистика по заданию №3</p>
     </td>
    <td>
         <p>статистика по заданию №4</p>
   </td>
    <td>
         <p>статистика по заданию №5</p>
    </td>
    <td>
         <p>проверка прошел ли пользователь авторизацию (для безопасности)</p>
    </td>
  </tr>
   <tr>
    <td> 
         <p>(text) </p>
    </td>
    <td>
         <p>(text) </p>
    </td>
    <td>
         <p>(text) </p>
    </td>
    <td>
         <p>(bool) или (number) ?</p>
    </td>
    <td>
         <p>(bool) или (number) ?</p>
    </td>
    <td>
         <p>(bool) или(number) ?</p>
     </td>
    <td>
         <p>(bool) или (number) ?</p>
   </td>
    <td>
         <p>(bool) или (number) ?</p>
    </td>
    <td>
         <p>(bool)</p>
    </td>
  </tr>
</table>
<details>
 <summary>Ответ сервера при авторизации</summary>
<pre>
auth & login & password → auth - (ошибка авторизации)
                        → auth + log + user (авторизован пользователь)
                        → auth + log + admin (авторизован админ)

</pre>

</details>
<details>
<summary>Ответ сервера при регистрации</summary>
<pre>
reg & login & password → reg + (удачная регистрация)
                       → reg - (ошибка при регистрации, например, такой логин уже существует)
</pre>

</details>
<details>
<summary>Функции пользователя</summary>
<ul>
  <li><p>Пользователь может просмотреть <b>свою статистику </b> по всем заданиям</p></li>
  <pre>get_my_stat → stat & task_1 & task_2 & task_3 & task_4 & task_5</pre>
</ul>
</details>

<details>
<summary>Функции админа</summary>
<ul>
  <li><p>Администратор может просмотреть статистику <b>всех пользователей по всем заданиям</b></p></li>
<pre>
get_all_stat → stat & <b>login_1</b> & task_1 & task_2 & task_3 & task_4 & task_5
               stat & <b>login_2</b> & task_1 & task_2 & task_3 & task_4 & task_5
               stat & <b>login_3</b> & task_1 & task_2 & task_3 & task_4 & task_5
               ...................................................
               stat & <b>login_n</b> & task_1 & task_2 & task_3 & task_4 & task_5
</pre>
<ul>
  <li><p>Администратор может просмотреть статистику <b> определенного пользователя (зная его логин) по всем заданиям</b></p></li>
</ul> 
  <pre>
   get_personal_stat & login → stat & login & task_1 & task_2 & task_3 & task_4 & task_5 
  </pre>
<ul>
  <li><p>Администратор может просмотреть статистику <b> определенного пользователя (зная его логин) по определенному заданию<b></p></li>
</ul> 
<pre>
get_personal_stat & login & number → stat & login & task_1 & task_2 & task_3 & task_4 & task_5 
</pre>
</details>
</ul>
<hr>
<p>by <b>Ilya</b> wiki version by <b>whynotfu</b></p>
<a href= "https://docs.google.com/document/d/1gO6Yh2V4_knd8jhQvtMze9vzaqeWeUQspR_9x71TU4w/edit?tab=t.0"><p>Link to docs version of this file by <b>Ilya</b></p></a>
