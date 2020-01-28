Для имен классов (**class**) и структур (**struct**) используется **PascalCasing** стиль. Имя класса/структуры должно быть существительным или словосочетанием

```
public class Employee
{
    ...
}
 
public class BusinessLocation
{
    ...
}
 
public sctuct DocumentCollection
{
    ...
}
```


Для имен интерфейсов (**interface**) используется **PascalCasing** стиль с префиксом "**I**" . Имя интерфейса должно быть существительным, словосочетанием или прилагательным.

```
public interface IShape
{
    ...
}
public interface IShapeCollection
{
    ...
}
public interface IGroupable
{
    ...
}
```


Имя файла исходного кода должно совпадать с именем класса/интерфейса/структуры/перечисления

```
//находится в файле SomeClassName.cs
public class SomeClassName : SomeBaseClassName
{
    ...
}

//находится в файле IShape.cs
public interface IShape
{
    ...
}
 
//находится в файле SomeTypes.cs
public enum SomeTypes
{
    ...
}
 
//находится в файле Vector.cs
public struct Vector
{
    ...
}
```


В одном файле исходного кода должен находится только один **class/struct/enum/interface**. Исключение составляют только **private/protected class/struct/enum/interface** которые используются только внутри основного **class/struct/enum/interface** в честь которого назван файл. В других случаях class/struct/enum/interface должен быть выделен в отдельный исходный файл.

```
//находится в файле SomeClassName.cs
public namespace ProjectName.Core
{
    private enum SomeClassInternalStates
    {
        State1,
        State2,
        State3
    }
 
    public class SomeClassName
    {
        private SomeClassInternalStates state = SomeClassInternalStates.State1;
    }
}
```