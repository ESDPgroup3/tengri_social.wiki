В отличие от версии с jQuery, все пользовательские события возвращают только один параметр: event. В этом параметре есть дополнительный атрибут detail, который содержит массив дополнительных параметров.

Имя события	Доп. параметры (event.detail)	Срабатывают
ajax:before		Перед всем ajax-бизнесом.
ajax:beforeSend	[xhr, options]	Перед отправкой запроса.
ajax:send	[xhr]	Когда запрос отправлен.
ajax:stopped		Когда запрос остановлен.
ajax:success	[response, status, xhr]	После завершения, если отклик был success.
ajax:error	[response, status, xhr]	После завершения, если отклик был error.
ajax:complete	[xhr, status]	После завершения запроса, независимо от результата.


** Пример использования: **

document.body.addEventListener('ajax:success', function(event) {
  var detail = event.detail;
  var data = detail[0], status = detail[1], xhr = detail[2];
})



Можно остановить выполнение запроса Ajax, выполнив event.preventDefault() из обработчиков методов ajax:before или ajax:beforeSend. Событие ajax:before может манипулировать данными формы перед сериализацией и событие ajax:beforeSend полезно для добавления пользовательских заголовков запроса.

Если остановить событие ajax:aborted:file, поведение по умолчанию, позволяющее браузеру отправлять форму обычным способом (то есть не-Ajax представление), будет отменено и форма вообще не будет отправлена. Это полезно для реализации вашего собственного Ajax способа загрузки файлов.

Обратите внимание, необходимо использовать return false, чтобы предотвратить событие для jquery-ujs и e.preventDefault() для rails-ujs.




Пример использования
Когда на сервере не удалось обработать запрос, он может вернуть сообщение об ошибке в виде HTML:

$ ( ' #account_settings ' ). on ( ' ajax: error ' , function ( event , xhr , status , error ) {
   // вставить сообщение об ошибке в элемент "#account_settings" 
  $ ( this ). append ( xhr . responseText )
});
Установите пользовательские заголовки HTTP только для определенного типа форм:

$ ( ' form.new_conversation ' ). on ( ' ajax: beforeSend ' , function ( event , xhr , settings ) {
   xhr . setRequestHeader ( ' X-Awesome ' , ' enabled ' );
});
 

**Дополнительная инфа [тут](https://www.alfajango.com/blog/rails-jquery-ujs-now-interactive/) **






