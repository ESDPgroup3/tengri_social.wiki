Подход до html 5:


Начнем с простой задачи - создания базового шаблона:

`<html>`
    `<head></head>`
    `<body>`
        `<textarea id="comment" type="text"></textarea>`
    `</body>`

    `<script>`
        `// аналогично $(document).ready(fn);`
        `// либо как у вас $(document).on("turbolinks.load", fn);`
        `window.onload = function() {`
        `}`
    `</script>`
`</html>`

В нашей script области создадим набросок будущего класса, который возьмет на себя управление комментарием:

`window.onload = function() {`
    `const textarea = document.getElementById("comment"); // получение элемента из DOM, который мы будем использовать как "реальный" объект`
    `const commentTF = new CommentTextField(textarea); // Создание нашего собственного объекта`
`}`

`class CommentTextField {`
    `constructor(elTextarea) { // передаем в конструктор элемент, который мы собираемся замещать`
        `this.elTextarea = elTextarea; // так определяются локальные переменные (по другому "поля класса")`
    `}`
`}`

Скроем главный эелемнт в конструкторе, т.к. нам не надо чтобы им мог пользоваться пользователь, есть три варианта, нам интересен 2-ой, но покажу все доступные:

1) это способ срытия элемента для input и подобных объектов
`this.elTextarea.hidden = true;`

2) это способ срытия за счет отображения, по факту объект существует на странице и полностью функционирует
`this.elTextarea.style.zIndex = -100; `
`this.elTextarea.style.opacity = 0;`

3) через стили, самый применяемый способ


Следом за скрытием опишем метод отрисовки, чтобы мы могли в родительский элемент вложить наше представление о textarea, наш класс стал выглядеть так:

`class CommentTextField {`
    `constructor(elTextarea) { // конструктор нашего объекта, в js можно иметь только один конструктор`
        `this.elTextarea = elTextarea; // так определяются локальные переменные (по другому "поля класса")`
        `this.width = this.elTextarea.offsetWidth; // сохраняем реальное значение длины`
        `this.height = this.elTextarea.offsetHeight; // и ширины`
        `this.id = this.elTextarea.id + "_comment_wrapper"; // сгенерирую имя будущего id для нашей обертки`
        `// скроем главный элемент, но скрываем за счет позиции и прозрачности, т.к. если будет использовать атрибуты hidden или visible, или display`
        `// , то нам станет не доступна возможность фокусировки на обхекте, что приведет к проблеме обработки keypress event (и подобных)`
        `this.elTextarea.style.zIndex = -100; // ставлю на задний план для всех объектов страницы, так делаю запас на случай если с кем-то пересечься, лишь подстраховка`
        `this.elTextarea.style.opacity = 0; // от 0 до 1, определяет прозрачность элемента`
        `this.show();`
    `}`

    `show() { // описываем метод отрисовки`
        `this.elTextarea.insertAdjacentHTML('afterend', this.render()); // добавляем html с нашим новым объектом, отрисовка которого выносится в метод, который берет данную ответственность на себя`
        `this.elTextareaWrapper = document.getElementById(this.id); // сохраняю объект, который теперь станет для нас основным`
        `this.elTextareaWrapper.style.width = this.width + "px"; // задаем размеры через стили`
        `this.elTextareaWrapper.style.height = this.height + "px"; // задаем размеры через стили`
    `}`
`}`

Обратите внимание, что появился новый метод рендер, он так же является методом класса CommentTextField и он будет забирать на себя ответственность о том, как выглядит html код, сам метод выглядит:

`render() {`
    `return `<div id="${this.id}" class="text-box"></div>`; // в данном примере используется интерполяция (${...}), вместо классической конкатинации, обратите внимание на ковычки!`
`}`

Но чтобы вставка объекта прошла успешно, мы должны воспользоваться методом 

`element.insertAdjacentHTML('afterend', this.render());`

Есть возможность по разному добавить объект в дом, худшая из этих возможностей это изменение свойства innerHtml, т.к. он перестроит все дерево DOM, либо объекты зависимые рядом, еще одна из возможностей это создать Node внутри js, что будет корректно со стороны js, но очень накладно в реализации

Теперь немного магии css чтобы наш div засеял как настоящий крутой контрол:

`.text-box {`
    `-moz-appearance: textfield;`
    `-webkit-appearance: textfield;`
    `background-color: white;`
    `background-color: -moz-field;`
    `border: 1px solid darkgray;`
    `border-radius: 5px;`
    `box-shadow: 1px 1px 1px 0 lightgray inset;  `
    `font: -moz-field;`
    `font: -webkit-small-control;`
    `margin-top: 5px;`
    `padding: 2px 3px;`
`}`

Основная магия работы с объектом начнется прямо сейчас, именно реакции на события, подпишем наш объект на слушание клавишь и вывод текста на экран в несколько шагов:

Шаг первый, добавление обработчика основному объекту на ввод с клавиатуры, добавляем его в конструктор класса:

`this.elTextarea.onkeyup = this.textareaKeyUp.bind(this);`

Самое интересное что здесь есть, это некий метод this.textareaKeyUp.bind(this), он делится на две составляющие, this.textareaKeyUp (метод описаный в нашем классе), .bind(Object) переопределяет контекст внутри метода обработчика.

Шаг второй, в методе show() после того, как мы создали наши элементы, добавить фокусировку на textarea базовый, чтобы мы стали отлавливать нажатия клавишь

`this.elTextareaWrapper.onclick = () => { this.elTextarea.focus(); }; `// переводим фокус на базовый класс textarea, чтобы обрабатывать нажатия в него

Теперь, когда мы жмем на кнопки нашей клавиатуры они невидимым образом записываются в textarea и мы не знаем об этом, а хочется видеть, что мы пишем, поэтому реализуем наш метод обработки нажатия клавиши на то, чтобы выводить тект в div элемент, но нам надо будет разделить эти объекты, сейчас у нас внутри div обертки находится наш textarea, мы не можем писать туда, а значит что надо ввести новый элемент в нашу обертку, чтобы она отображала введденые символы, и это будет span, теперь функция render имеет вид:

`return `<div id="${this.id}" class="text-box"><span id="${this.textId}"></span></div>`;`

и передаем значение нашего textarea в элемент span:

`textareaKeyUp(key) {`
    `this.elSpanWrapper.innerText = this.elTextarea.value;`
`}`

где this.elSpanWrapper это объект указывающий на элемент span, мы его получили еще в методе show(), чтобы сократить кол-во вызовов поиска объекта


Весь пример, до того, как коллега рассказал, что будет лучше:

`<html>`
    `<head>`
        `<style>`
            `.text-box {`
                `-moz-appearance: textfield;`
                `-webkit-appearance: textfield;`
                `background-color: white;`
                `background-color: -moz-field;`
                `border: 1px solid darkgray;`
                `border-radius: 5px;`
                `box-shadow: 1px 1px 1px 0 lightgray inset;  `
                `font: -moz-field;`
                `font: -webkit-small-control;`
                `margin-top: 5px;`
                `padding: 2px 3px;`
            `}`
        `</style>`
    `</head>`
    `<body>`
        `<textarea id="comment" type="text"></textarea>`
    `</body>`
    `<script>`
        `window.onload = function() {`
            `const textarea = document.getElementById("comment");`
            `const commentTF = new CommentTextField(textarea);`
        `}`

        `class CommentTextField {`
            `constructor(elTextarea) { // конструктор нашего объекта, в js можно иметь только один конструктор`
                `this.elTextarea = elTextarea; // так определяются локальные переменные (по другому "поля класса")`
                `this.width = this.elTextarea.offsetWidth; // сохраняем реальное значение длины`
                `this.height = this.elTextarea.offsetHeight; // и ширины`
                `this.id = this.elTextarea.id + "_comment_wrapper"; // сгенерирую имя будущего id для нашей обертки`
                `this.textId = this.elTextarea.id + "_comment_wrapper_text"; // сгенерирую имя будущего id для элемента отображения текста`
                `// скроем главный элемент, но скрываем за счет позиции и прозрачности, т.к. если будет использовать атрибуты hidden или visible, или display`
                `// , то нам станет не доступна возможность фокусировки на обхекте, что приведет к проблеме обработки keypress event (и подобных)`
                `this.elTextarea.style.zIndex = -100; // ставлю на задний план для всех объектов страницы, так делаю запас на случай если с кем-то пересечься, лишь подстраховка`
                `this.elTextarea.style.opacity = 0; // от 0 до 1, определяет прозрачность элемента`
                `this.elTextarea.onkeyup = this.textareaKeyUp.bind(this); // подписываем свой обработчик на нажатие клавиши в объекте textarea, сохраняем контекст класса с помощью bind метода`
                `this.show();`
            `}`

            `show() { // описываем метод отрисовки`
                `this.elTextarea.insertAdjacentHTML('beforebegin', this.render()); // добавляем html с нашим новым объектом, отрисовка которого выносится в метод, который берет данную ответственность на себя`
                `this.elTextareaWrapper = document.getElementById(this.id); // сохраняю объект, который теперь станет для нас основным`
                `this.elTextareaWrapper.appendChild(this.elTextarea); // ротирую элементы в их порядке - переношу textarea в нутрь дива, чтобы не терять, они все же зависимы`
                `this.elTextareaWrapper.style.width = this.width + "px"; // задаем размеры через стили`
                `this.elTextareaWrapper.style.height = this.height + "px"; // задаем размеры через стили`
                `this.elTextareaWrapper.onclick = () => { this.elTextarea.focus(); }; // переводим фокус на базовый класс textarea, чтобы обрабатывать нажатия в него`
                `this.elSpanWrapper = this.elTextareaWrapper.querySelector(`#${this.textId}`); // получаем ссылку на наш элемент вывода текста, чтобы не искать каждый раз его в DOM'е`
                `this.elSpanWrapper.style.wordWrap = "break-word"; // перенос очень длинных слов, если не вмещаются`
            `}`

            `render() {`
                `return `<div id="${this.id}" class="text-box"><span id="${this.textId}"></span></div>`;`
            `}`

            `textareaKeyUp(key) {`
                `this.elSpanWrapper.innerText = this.elTextarea.value;`
            `}`
        `}`
    `</script>`
`</html>`