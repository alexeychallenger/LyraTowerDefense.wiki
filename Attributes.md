Имя класса атрибута должно иметь суффикс **Attribute** в конце. При указании атрибута возле элемента кода суффикс **Attribute** упускается

```
public class SomeClassDescriptionAttribute : Attribute
{
    ...
}
 
[SomeClassDescription]
public class SomeClassName
{
    ...
}
```
Атрибуты полей/свойств указываются в той же строке что и поле/свойство. Исключением являются форматирующий атрибуты, не привязанные к конкретному полю (**Header**, **Space**, и т.д.)

```
public class SomeClassName
{
    [Header("params")]
 
    [HideInInspector] public int count;
    [SerializeField] private int count;
 
 
    [Space]
    [SerializeField] private int count;
}
```

Множественные атрибуты указываются раздельно каждый в своих квадратных скобках

```
[Serializable][Obsolete]
public class SomeClassName : MonoBehaviour
{
    [SerializeField][HideInInspector] private int count;
}
```

При использовании атрибута [SerializeField] необходимо всегда указывать значение поля по умолчанию

```
public class SomeClassName : MonoBehaviour
{
    [SerializeField] private int count = default;
    [SerializeField] private SomeClass someClass = default;
    [SerializeField] private float floatValue = 0.3f;
}
```
