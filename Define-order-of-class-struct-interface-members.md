Порядок членов класса/структуры

```
namespace NamespaceName
{
    public class/struct ClassName : BaseClassName, IInterfaceName
    {
        //events
        public static event Action EventName;
        protected static event Action EventName;
        private static event Action EventName;
 
        public event Action EventName;
        protected event Action EventName;
        private event Action EventName;
 
        //consts
        public const FieldType ConstName = ...;
        protected const FieldType ConstName = ...;
        private const FieldType ConstName = ...;
 
        //fields
        public static FieldType fieldName;
        protected static FieldType fieldName;
        private static FieldType fieldName;
 
        public readonly FieldType fieldName;
        protected readonly FieldType fieldName;
        private readonly FieldType fieldName;
 
        public FieldType fieldName;
        protected FieldType fieldName;
        private FieldType fieldName;
 
        //propecties
        public static FieldType PropertyName { get; set; }
        protected static FieldType PropertyName { get; set; }
        private static FieldType PropertyName { get; set; }
 
        public readonly FieldType PropertyName { get; set; }
        protected readonly FieldType PropertyName { get; set; }
        private readonly FieldType PropertyName { get; set; }
 
        public FieldType PropertyName { get; set; }
        protected FieldType PropertyName { get; set; }
        private FieldType PropertyName { get; set; }
 
        //unity callbacks
        public/protected/private [abstract/virtual/override] void Awake() { ... }
        public/protected/private [abstract/virtual/override] void OnEnable() { ... }
        public/protected/private [abstract/virtual/override] void Start() { ... }
        public/protected/private [abstract/virtual/override] void Update() { ... }
        public/protected/private [abstract/virtual/override] void LateUpdate() { ... }
        public/protected/private [abstract/virtual/override] void FixedUpdate() { ... }
        public/protected/private [abstract/virtual/override] void OnDisable() { ... }
        public/protected/private [abstract/virtual/override] void OnDestroy() { ... }
 
        //constructor/destructor
        public/protected/private ClassName() { ... }
        ~ClassName() { ... }
 
        //base classes properties and methods override
        public/protected/private static override void BaseMethodName() { ... }
        public/protected/private override void BaseMethodName() { ... }
 
        //interfaces implementation
        public/protected/private static override void InterfaceMethodName() { ... }
        public/protected/private override void InterfaceMethodName() { ... }
 
        //methods
        public/protected/private static [abstract/virtual/override] void MethodName() { ... }
        public/protected/private [abstract/virtual/override] void MethodName() { ... }
 
    }
}
```