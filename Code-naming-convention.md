* [Атрибуты (Attribute)](https://github.com/alexeychallenger/LyraTowerDefense/wiki/Attributes)
* [Классы/структуры/интерфейсы](https://github.com/alexeychallenger/LyraTowerDefense/wiki/Class-struct-interface)
* [Основные члены классов/структур/интерфейсов](https://github.com/alexeychallenger/LyraTowerDefense/wiki/Main-members-of-class-struct-interface)
* [Перечисления (Enum)](https://github.com/alexeychallenger/LyraTowerDefense/wiki/Enum)
* [Порядок объявления членов классов/структур/интерфейсов](https://github.com/alexeychallenger/LyraTowerDefense/wiki/Define-order-of-class-struct-interface-members)
* [Правила переноса блоков кода](https://github.com/alexeychallenger/LyraTowerDefense/wiki/Code-blocks-layout-rules)

Общие правила именования:

* При использовании атрибута [SerializeField] на поле задавайте ему значение по умолчанию чтобы компилятор в Unity не выводил предупреждение (warning CS0649: Field 'X' is never assigned to, and will always have its default value null).
* Называйте вещь такой, какая она есть. Птица должна называться Птица.
* Выберите имена, которые можно произносить и запоминать. Если вы играете в майя, не называйте свой уровень QuetzalcoatisReturn.
* Быть последовательным. Когда вы выбираете имя, придерживайтесь его.
* Не используйте номера версий или слова для обозначения их прогресса (WIP, final)
* Не используйте символ "_" в именах файлов и переменных.
* Оставьте самый конкретизирующий дескриптор слева: DarkVampire, а не VampireDark; PauseButton, а не ButtonPaused. Например, легче найти кнопку паузы в инспекторе, если не все кнопки начинаются со слова «Кнопка».
* Всегда начинайте отсчет любых коллекций и массивов с 0, а не с 1.
* Не используйте сокращения: Msg должен быть Message. Исключением являются общепринятые аббревиатуры (**Id**, **Xml**, **Ftp**, **Uri** и т.д.)
* Используйте **PascalCasing** для аббревиатур от 3 и более символов (если их 2, то обе должны быть в верхнем регистре)
* Не использовать CAPS LOCK при именовании файлов и переменных.
* Не использовать **Венгерскую нотацию** для именования файлов и переменных.