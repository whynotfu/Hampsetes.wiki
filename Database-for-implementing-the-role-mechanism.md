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