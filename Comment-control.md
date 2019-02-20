```javascript
<html>
    <head>

        <style>
            .icon {
                display: inline-block;
                width: 1em;
                height: 1em;
                stroke-width: 0;
                stroke: currentColor;
                fill: currentColor;
            }

            .icon-images {
                width: 1.125em;
            }

            .comment-control-text {
                -moz-appearance: textfield;
                -webkit-appearance: textfield;
                background-color: white;
                background-color: -moz-field;
                border: 1px solid darkgray;
                border-radius: 5px;
                box-shadow: 1px 1px 1px 0 lightgray inset;  
                font: -moz-field;
                font: -webkit-small-control;
                margin-top: 5px;
                padding: 10px;
                overflow: hidden;
                font-size: 1.5em;
            }

            .comment-control-text[contenteditable="true"]:active,
                                 [contenteditable="true"]:focus {
                outline: none;
            }

            .comment-control-text[contenteditable=true]:empty:before{
                content: attr(placeholder);
                display: block;
                color: gray;
            }

            .comment-control-footer {
                opacity: 0;
                -webkit-transition: all 1s ease-in-out;
                -moz-transition: all 1s ease-in-out;
                -ms-transition: all 1s ease-in-out;
                -o-transition: all 1s ease-in-out;
                transition: all 1s ease-in-out;
            }
        </style>

    </head>
    <body>
        <svg aria-hidden="true" style="position: absolute; width: 0; height: 0; overflow: hidden;" version="1.1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink">
            <defs>
                <symbol id="icon-images" viewBox="0 0 36 32">
                    <title>images</title>
                    <path d="M34 4h-2v-2c0-1.1-0.9-2-2-2h-28c-1.1 0-2 0.9-2 2v24c0 1.1 0.9 2 2 2h2v2c0 1.1 0.9 2 2 2h28c1.1 0 2-0.9 2-2v-24c0-1.1-0.9-2-2-2zM4 6v20h-1.996c-0.001-0.001-0.003-0.002-0.004-0.004v-23.993c0.001-0.001 0.002-0.003 0.004-0.004h27.993c0.001 0.001 0.003 0.002 0.004 0.004v1.996h-24c-1.1 0-2 0.9-2 2v0zM34 29.996c-0.001 0.001-0.002 0.003-0.004 0.004h-27.993c-0.001-0.001-0.003-0.002-0.004-0.004v-23.993c0.001-0.001 0.002-0.003 0.004-0.004h27.993c0.001 0.001 0.003 0.002 0.004 0.004v23.993z"></path>
                    <path d="M30 11c0 1.657-1.343 3-3 3s-3-1.343-3-3 1.343-3 3-3 3 1.343 3 3z"></path>
                    <path d="M32 28h-24v-4l7-12 8 10h2l7-6z"></path>
                </symbol>
                <symbol id="icon-play" viewBox="0 0 32 32">
                    <title>play</title>
                    <path d="M30.662 1.003c-4.488-0.645-9.448-1.003-14.662-1.003s-10.174 0.358-14.662 1.003c-0.86 3.366-1.338 7.086-1.338 10.997s0.477 7.63 1.338 10.997c4.489 0.645 9.448 1.003 14.662 1.003s10.174-0.358 14.662-1.003c0.86-3.366 1.338-7.086 1.338-10.997s-0.477-7.63-1.338-10.997zM12 18v-12l10 6-10 6z"></path>
                </symbol>
            </defs>
        </svg>

        <div id="comment_edit" width="240px" height="16px"></div>
    </body>

    <script>
        window.onload = function() {
            const elem = document.getElementById("comment_edit");
            const comment = new CommentTextField(elem, {
                width: "200px",
                maxLines: 3,
                placeholder: "Введите текст"
            });
        }

        class CommentTextField {
            constructor(el, props) {
                // Чтобы потом не копаться каким может быть props сразу отгружу необходиммые поля, 3 след. строки
                const placeholder = props.placeholder || '';
                const width = props.width || this.el.offsetWidth;
                this.maxLines = props.maxLines || 50;
                this.el = this.replaceBaseElement(el); // Вызов заменяет и возвращает полученный объект
                this.el.insertAdjacentHTML('afterbegin', this.render()); // Добавляю html сразу в DOM в начало внутреннего тега
                this.elText = this.el.querySelector('.comment-control-text'); // Сохраняю ссылку на тектовое поле элемента
                this.elText.style.wordWrap = true; // Говорю что ему надо будет переносить вниз слитные строки, т.е. ставить перенос строки там, где нет пробелов, это если по простому
                this.elText.setAttribute('placeholder', placeholder); // Задаю текст для пустого объекта, смотрите css
                this.adjustWidth(width); // Ставлю ширину объектам которые для меня важны, т.е. те которым важна ширина
                this.handleHeightChange(); // Здесь добавляю слушателя на изменение высоты и если мы достигаем предрасчитаного максимума, то добавляем скролл к текстовому полю
                this.handleFocusShowButtons(); // Очень простой фейд-оут для нижних контролок в футере
            }

            replaceBaseElement(el) { // метод замены базовго элемента
                const parent = el.parentElement; // получаю родителя базового объекта
                const divControl = document.createElement('div'); // создаю элемент ДИВ, чтобы заменить им базовый в DOM
                divControl.id = "comment-control-" + el.id + "-wrapper"; // накидываю свой id основываясь на базовом, тут не принициально, но с одной стороны, лучше оставить старый id
                parent.replaceChild(divControl, el); // замена объекта полностью в ту же позицию в DOM
                return divControl; // возвращаю полученый объект
            }

            adjustWidth(width) { // метод выставления широт
                this.el.style.width = width; // задание ширины обертке
                this.elText.style.width = width; // задание ширины текстовому полю
            }

            handleHeightChange() { // метод слушания изменения высоты
                // расчет необходимых отступов, не достаточно мягко получился, надо будет проверять почему
                const fonSize = parseInt(window.getComputedStyle(this.elText).fontSize);
                const paddings = parseInt(window.getComputedStyle(this.elText).paddingTop) + parseInt(window.getComputedStyle(this.elText).paddingBottom);
                const borders = parseInt(window.getComputedStyle(this.elText).borderTop) + parseInt(window.getComputedStyle(this.elText).borderBottom);
                this.heightMax = (fonSize * this.maxLines) + (paddings + borders);
                this.lettersInField = 0; // очень важный объект, благодаря нему мы узнали когда перешли на css со скролом, надо проверить, можно ли его сломать, если вставлять текст в середину после добавления скролла
                this.elText.onkeyup = (k) => { // подписываюсь на событие после нажатия, это важно, т.к. вставка уже была проделана и высота уже изменилась
                    if (this.lettersInField > 0 && 
                        this.lettersInField <= this.elText.innerText.length) // проверка что мы не стирали символы
                        return;
                    
                    if (this.elText.offsetHeight > this.heightMax 
                        && this.lettersInField === 0) { // тут проверяем что мы еще не добавили скролл 
                        this.lettersInField = this.elText.innerText.length; // сохранение кол-ва символов которые нарушили высотные границы
                        this.elText.style.height = this.heightMax; // установление строгого значения высоты
                        this.elText.style.overflowY = "scroll"; // добавление скролла
                    } else {
                        this.lettersInField = 0; // убираем значение кол-ва символов, чтобы наши условия выполнялись корректно
                        this.elText.style.height = ""; // убираем строгое значение высоты
                        this.elText.style.overflowY = ""; // убираем скролл
                    }
                };
            }

            handleFocusShowButtons() { // добавление выплывания футера 
                this.elFooter = this.el.querySelector('.comment-control-footer'); // создаю ссылку для доступа к объекту подвала
                // прячу ее классическим методом
                this.elFooter.style.visibility = "hidden"; 
                this.elFooter.style.display = "gone";
                this.elText.onfocus = () => { // когда наш объект получает фокус на себе
                    // возвращаю настройки видимости подвалу
                    this.elFooter.style.visibility = "visible";
                    this.elFooter.style.display = "block";
                    this.el.querySelector('.comment-control-footer').style.opacity = 1; // убираю полную прозрачность, на полное видение
                };
                this.elText.onblur = () => { // когда фокус был потерян
                    // прячу подвал классическим методом
                    this.elFooter.style.visibility = "hidden";
                    this.elFooter.style.display = "gone";
                    this.el.querySelector('.comment-control-footer').style.opacity = 0; // добавляю полную прозрачность
                };
            }

            render() { // так выглядит html внутри нашей обертки
                return `<div class='comment-control-header'></div>
                        <div class='comment-control-content'>
                            <span class='comment-control-text' contenteditable="true"></span>
                        </div>
                        <div class='comment-control-footer'>
                            <svg class="icon icon-images"><use xlink:href="#icon-images"></use></svg>
                            <svg class="icon icon-play"><use xlink:href="#icon-play"></use></svg>
                        </div>`;
            }
        }
    </script>

</html>
```