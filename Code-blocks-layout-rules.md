Фигурные скобки необходимо выравнивать по вертикали

```
//Correct
class Program
{
    static void Main(string[] args)
    {
    }
}
```

Блоки кода после ключевых слов if...else, for(...), foreach(...), while(...) должны всегда указываться явно, с вертикальным выравниванием.

```
if (true)
{
    CallMethod1();
}
else
{
    CallMethod2();
}
 
//исключения только для ключевых слов break, return, continue
if (true) continue;
else break;
 
while(true)
{
    CallMethod();
}
 
 
for(int i = 0; i < 50; i++)
{
    CallMethod(i);
}
 
 
foreach(var member in members)
{
    member.CallMethod();
}
```


При передачи большого количества параметров в метод необходимо выровнять круглые скобки вертикально и передавать параметры построчно для облегчения читаемости кода

```
var direction = new Vector3
(
    transform.position.x,
    transform.position.y,
    transform.position.z
)
 
 
CallSomeMethod
(
    parametrer1,
    parametrer2,
    parametrer3,
    parametrer4,
    parametrer5
);
```


При использовании длинного тернарного оператора следует производить перенос на следующую строку с последующим выравниванием

```
var someVar = CallLongNamedCkeckingMethod()
    ? value1
    : value1;
```