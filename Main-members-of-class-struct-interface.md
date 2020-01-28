Для имен событий (**event**) используется **PascalCasing** стиль с именем события в прошлом времени

```
public class SomeClassName
{
    public static event Action SomeEntityAdded;
 
 
    public event Action SomeObjectRemoved;
}
```


Для имен событий типа (**GameEvent**) используется **camelCasing** стиль с именем события в прошлом времени и префиксом "**on**" в начале. Ключевое слово **event** не может быть использовано. Так при указании ивента необходимо использовать ключевое слово **readonly** и инициализатор при объявлении.

```
public class SomeClassName
{
    public readonly GameEvent onSomeEntityAdded = new GameEvent();
}
```


Для имен констант (**const**) используется **PascalCasing** стиль

```
public class SomeClassName
{
    public const int SomeConstName = 12;
}
```


Для имен любых **полей** используется **camelCasing** стиль

```
public class SomeClassName
{
    public static bool someStaticFieldName = false;
 
 
    protected readonly string someReadonlyFieldName = "string value";
 
 
    private byte itemCount = 12;
}
```


Для имен любых **свойств** используется **PascalCasing** стиль

```
public class SomeClassName
{
    public static bool SomeStaticPropertyName => false;
 
    public string SomePropertyName 
    {
        get => return someField
        private set => someField = value;
    }
}
```


Для имен любых **методов** используется **PascalCasing** стиль с кратким описанием действия метода в текущем времени

```
public class SomeClassName : SomeBaseClassName
{
    public static void PrintSomeData()
    {
        ...
    }
 
 
    provected override int GetObjectsCount()
    {
        ...
    }
 
 
    private void SaveData(object data)
    {
        ...
    }
}
```