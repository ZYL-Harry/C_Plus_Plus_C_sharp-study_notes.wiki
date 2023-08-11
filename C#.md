# 概要
## 解决方案（Solution）与项目（Project）
* Solution是针对客户需求的总的解决方案
* Project是解决具体的某个问题
* Project ⊆ Solution
* 一个项目（Project）可以隶属于多个解决方案（Solution）
## 类（class）、名称空间（namespace）、类库
_**C#是完全面向对象的编程语言**_
* **类（class）：** 构成程序的主体
  > ![image](https://github.com/ZYL-Harry/C_Plus_Plus-study_notes/assets/78890300/b62d198c-14c7-4065-bb87-6849315ff800)
* **名称空间（namespace）：** 以树型结构组织类（和其他类型）
* 各名称空间同种类尽量起不同的名字，增加区分度
* **类库（dynamic link library, dll）：** 通常位于文件目录`Project/Reference`中
  > **类库的引用分为两种：（只有先引用了类库才能通过`using ...`来引用其中的名称空间）**
  >  1. 直接引用已有类库（系统自带、第三方编写）：黑盒引用，无源码->不方便调整修改
  >  2. 引用自己编写的类库：白盒引用，有源码
* 类 ⊆ 名称空间 ⊆ 类库
* 依赖关系：
  > 类（或对象）之间的耦合关系最求“高内聚，低耦合”：高内聚——功能相似的放一个类中；低耦合——类与类之间尽量减少关联关系
  >  * UML（通用建模语言）类图：很好地表示程序之间的关系
## 类、对象
* **类：** 对现实世界事物进行抽象所得到的结果，例：飞机
  > * **属性（Property）：** 存储数据，组合起来表示类或者对象当前的状态
  > * **方法（Method）：** 由C语言中函数（function）而来，表示类或者对象有哪些功能（“能做什么”）
  > * **事件（Event）：** 类或者对象通知其他类或者对象的机制，C#特有
  > * **侧重点不同的类：**
    >> * 模型类或对象侧重属性，如`Entity Framework`
    >> * 工具类或对象侧重方法，如`Math`，`Console`
    >> * 通知类或对象侧重事件，如`Timer`
* **对象（实例）：** 类经过“实例化”后得到的内存中的实体，例：一架飞机
* **生成方法示例：** `Form form = new Form();`，其中`form`是声明的引用变量
  * **引用变量：** 方便多次访问同一个实例，多个引用变量可以指向同一个实例
* **静态（static）成员：** 语义上表示“类的成员”，一个大类固有的特性
* **实例（非静态）成员：** 语义上表示“对象的成员”，一个大类中各个对象特有的特性
* **“.”操作符：** 成员访问操作符
* **绑定（binding）：** 编译器如何将一个成员于类或者对象关联起来，分为——早绑定、晚绑定
### 访问级别
* **public：** 可以跨数据集或由其他类进行访问
* **internal：** 仅供该程序集中其他类访问
* **protected：** 仅供该类对象及其子类对象访问
* **private：** 仅供该类对象访问，所有其他类均无法访问该类成员
## 基本元素
* **关键字（Keyword）**
* **操作符（Operator）**
* **标识符（Identifier）**
* **标点符号**
* **文本（字面值）**
* **注释与空白**
* 其中，关键字、操作符、标识符、标点符号、文本统称为**标记（Token）**
## 类型、变量、方法
* **类型（Type）：** int（整型，32位）、long（长整型，64位）、float（单精度浮点型，）、double（双精度浮点型）……
* **变量（数据）：** 声明、使用
* **方法（函数，算法）：** 声明、调用
* **程序 = 变量 + 算法**
# 类型、变量、对象
## 类型
* **定义：** A data type is a homogeneous collection of values, effectively presented, equipped with a set of operators which manipulate these values.
* **C#五大数据类型：**（基类——Object）
  * **类（Class，引用类型（Reference Type））：** Windows，Forms，Console，String……
  * **结构体（Structure，值类型（Value Type））：** int32，int64，single，double……
  * **枚举（Enumeration，值类型（Value Type））：** HorizontalAlignment，Visibility……
  * **接口（Interface，引用类型（Reference Type））**
  * **委托（Delegates，引用类型（Reference Type））**
* 数据在内存中存储时的型号，不同类型数据需要占有的内存量不同
* 编程语言的数据类型与数学中的数据类型不完全相同
* **强类型语言&弱类型语言：** 编程语言受数据类型的约束的强弱，**C#属于强类型数据，引入`dynamic`来模仿弱类型语言**
  > ```C#
  > dynamic myVariable = 100;
  > Console.WriteLine(myVariable);
  > myVariable = "Mr. OK";
  > Console.WriteLine(myVariable);
  >```
  >> 输出：
  >>```
  >> 100
  >> Mr. OK
  >>```
* **查看数据类型方法：** `Type myType = typeof(Form);`
* **类型在C#中的作用：** \
  ![image](https://github.com/ZYL-Harry/C_Plus_Plus-study_notes/assets/78890300/8c6592d8-f09f-4183-9d00-3615b43a3e73)
### 栈和堆
* 关于栈和堆的具体内容参见：[栈和堆](https://github.com/ZYL-Harry/C_Plus_Plus-study_notes/wiki/Supplement#stack%E6%A0%88%E5%92%8Cheap%E5%A0%86)
* **栈溢出（StackOverflow）：**
  ```C#
  //由于陷入死循环，不断在新方法（函数）中生成x，导致栈溢出
  public void BadMethod()
  {
    int x = 100;
    this.BadMethod();
  }
  ```
* 使用Performance Monitor查看进程中内存的使用：[监控堆内存教程视频](https://s19.aconvert.com/convert/p3r68-cdx67/4y65d-hy6xi.gif)
## 变量
* **定义：** 以变量名所对应的内存地址为起点，以其数据类型所要求的存储空间为长度的一块内存区域
* **用途：** 存储数据，表示存储位置
* 每个变量对应一个存储类型
* **变量的七种类型：**
  * 静态变量：
    ```C#
    public static int Amount;
    ```
  * 实例变量（成员变量）:
    ```C#
    public int Age;
    ```
  * 数组元素：
    ```C#
    int[] array = new int[100];
    array[0] = 1;
    ```
  * 值参数：
    ```C#
    public static double Add(double a, double b)
    {
      ...
    }
    ```
  * 引用参数
    ```C#
    public static double Add(ref double a, ref double b)
    {
      ...
    }
    ```
  * 输出形参
    ```C#
    public static double Add(out double a, out double b)
    {
      ...
    }
    ```
  * 局部变量：方法体（函数体）中定义的变量
    ```C#
    int x;
    ```
* **变量的声明：** 有效的修饰符组合（可选）+**类型名**+**变量名**+初始化器（可选）
  ```C#
  public static int a = 0;
  ```
  其中， `public static`是有效的修饰符组合，`int`是类型名，`a`是变量名，`= 0`是初始化器
  * 变量声明时避免同行声明多个变量——可读性
* **引用类型变量存的值是实例在堆内存上的起始地址**
* **装箱与拆箱：**
  * 装箱：把栈上的值类型变量的值封装成基类（object）的实例放在堆上
    ```C#
    int x = 100;
    object obj;
    obj = x;
    ```
  * 拆箱：把堆上基类（object）的实例里的值拆成目标数据类型并放在栈上
    ```C#
    int y = (int)obj
    ```
  * 装箱和拆箱会损失程序的性能
## 字段与属性
* **字段的声明：**
  ```C#
  private int age;
  ```
* **属性的声明：**
  ```C#
  public int Age {get; set;}
  ```
* **区别：**
  * 字段没有特定的范围的数值限制，属性可以根据需要限制数值，从而保证数据的正确性
  * 属性除了可以作为带限制数值的字段，还可以实现一些其他功能，如实现输出显示等功能
  * 字段可以存储数据，属性无法存储数据，属性只能通过字段保留需要的数据
## 方法
* **方法的声明：** 方法头 & 方法体\
  **方法头：** 特性（可选）+有效的修饰符组合（可选）+partial（可选）+**返回值类型**+**方法的名字**+可选类型列表（可选）+ **(** 形式参数列表（可选） **)** +对类型参数的约束（可选）\
  **方法体：** 块或者；
  ```C#
  public double GetCircleArea(double r)
  {
    return Math.PI * r * r;
  }
  ```
  其中，`public`是有效的修饰符组合，`double`是返回值类型，`GetCircleArea`是方法的名字，`double r`是形式参数列表，`{...}`是方法体
  * 方法的名字：动词，Pascal法命名
* **方法的调用：** 实参（argument）列表与声明方法时的形参（parameter）列表相匹配，**形参是变量，实参是值**
* **方法的好处：**
  * 隐藏复杂的逻辑
  * 把大算法分解为小算法
  * 复用
  ```C#
  class Calculator
  {
    public double GetCircleArea(double r)
    {
      // 隐藏复杂逻辑
      return Math.PI * r * r;
    }
    public double GetCylinderVolume(double r, double h)
    {
      //大算法分解为小算法
      //复用
      return GetCircleArea(r) * h;
    }
  }
  ```
## 构造器
* constructor，构造函数，狭义——实例构造器
```C#
class Student
{
  //不带参数
  public Student()
  {
    this.ID = 1;
    this.Name = "No name";
  }
  //带参数
  public Student(int initID, int initName)
  {
    this.ID = initID;
    this.Name = initName;
  }
}
```
```C#
Student student = new Student();
Student student = new Student(10, "Mr. OK");
```
* **实例构造函数的签名：** 由每一个形参的类型和种类组成
## 方法的重载
```C#
class Calculator
{
  public int Add(int a, int b)
  {
    return a + b;
  }
  public int Add(int a, int b, int c)
  {
    return a + b + c;
  }
  public double Add(double a, double b)
  {
    return a + b;
  }
}
```
* **方法签名：** 由方法的名称、类型形参的个数、每个形参的类型和种类（值、引用、输出）组成，不包含返回值类型
* **重载决策：** 根据给定的参数列表，再给出的候选函数成员中，选择一个最佳函数成员来调用
# 操作符
![image](https://github.com/ZYL-Harry/C_Plus_Plus_C_sharp-study_notes/assets/78890300/706961b8-6252-427e-8cb8-65fa931757e4)
* 操作符（Operator），操作数（Operand）
* **本质：** 函数的“简记法”
* 操作符与数学中的“运算符”区别在于其受限于**数据类型**
* 存在“**数值提升**”（类型）
* new操作符：
  * 创建类型实例， 调用实例构造器；
  * 若声明了引用变量，则new操作符把拿到的实例内存地址通过赋值操作符交给引用变量；
  * 调用初始化器
# 类的继承相关
* **继承：** 子类在完整接收父类成员（字段、属性、方法、事件）的前提下，对父类进行横向的扩展
  * 另：父类的构造器无法被子类所继承
* **访问关系：** 子类访问级别不能超过父类访问级别；类成员访问级别不能超过类访问级别
* **继承中类成员的扩展：**
  * 横向扩展：增加类成员
  * 纵向扩展：对类成员的版本进行补充（更新），例：重写（override）
# 委托与事件
## 委托
* **委托**是一种类（class），其声明位置于普通类同级（避免声明成嵌套类型）
* **自定义声明委托：**
  ```C#
  delegate double Calc(double x, double y);
      double Add(double x, double y) {return x + y;}
      double Sub(double x, double y) {return x - y;}
  ```
  **注意：** 委托与所封装的方法必须“类型兼容”
* **常用委托：** `Func`——有返回值时；`Action`——无返回值时
  * `Func`——有返回值时
    ```C#
    Func<Product> func1 = Func<Product>(AClass.MethodWithReturn);
    ```
  * `Action`——无返回值时
    ```C#
    Action<Product> log = Action<Product>(BClass.MethodWithoutReturn);
    ```
## 事件
* **事件的五个组成部分：**
  * **event source** ——事件的拥有者
  * **event** ——事件（成员）
  * **event subscriber** ——事件的响应者
  * **event handler** ——事件的处理器
  * **event subscribing** ——事件的订阅
* **事件的本质：**
  * 委托字段的一个**包装器**
  * 事件对外界隐藏了委托实例的大部分功能，**仅暴露添加/移除事件处理器的功能**
* 事件声明中，委托类型的实例将用于存储（引用）事件处理器
* **事件使用过程：**
  
# 重写、多态、抽象类、接口
## 重写与多态
* **重写的意义：** 类成员的“纵向扩展”（行为改变，版本增高），一定发生在父类与子类之间
* **重写的条件：** 名称、参数列表、返回值类型相同
* **多态（polymorphism）：** 基于重写机制，对象函数成员的具体行为（版本）由对象自身决定
* 编程写法：
  ```C#
  class Vehicle
  {
    public virtual void Run()
    {
      Console.WriteLine("I'm running.")
    }
  }
  
  class Car: Vehicle
  {
    public override void Run()
    {
      Console.WriteLine("Car is running.")
    }
  }
  ```
* 重写的对象可以是**方法**，也可以是**属性**
## 抽象类与接口相关
* **抽象类使用方法（父类不一定要对函数成员做定义）：**
  ```C#
  abstract class Vehicle
  {
    public void Stop() { ... }
    public abstract void Run();
  }

  class Car: Vehicle
  {
    public override void Run() { ... }
  }
  ```
* **纯抽象类：** 抽象类中所有函数成员都是抽象的
  ```C#
  abstract class VehicleBase
  {
    abstract public void Stop();
    abstract public void Run();
  }
  ```
* **接口：** 纯抽象类等同于接口，一般用接口代替，接口中所有成员被强制为public，无需写明，且**扩展类中无需写`override`**
  ```C#
  interface IVehicle
  {
    void Stop();
    void Run();
  }
  class Car:IVehicle
  {
    public void Stop() {...}
    public void Run() {...}
  }
  ```
# 泛型与lambda表达式
* **泛型：** 为了避免类型膨胀或者成员膨胀而引出的概念
  * **类型膨胀：**
    ```C#
    class Apple
    {
      public string Color { get; set; }
    }
    class Book
    {
      public string Name { get; set; }
    }
    // 需要各自用一个类（盒子）（各含对应的不同的类型）来匹配，引发类型膨胀
    class AppleBox
    {
      public Apple Cargo { get; set; }
    }
    class BookBox
    {
      public Book Cargo { get; set; }
    }
    ```
  * **成员膨胀：**
    ```C#
    class Apple
    {
      public string Color { get; set; }
    }
    class Book
    {
      public string Name { get; set; }
    }
    // 在Box类中需要设置n个属性（对应每种货物），引发成员膨胀
    class Box
    {
      public Apple apple { get; set; }
      public Book book { get; set; }
    }
    ```
* **泛型化解决方式：**
  ```C#
  class Box<TCargo>
  {
    public TCargo Cargo { get; set; }
  }
  ```
  main函数中使用方式：
  ```C#
  Box<Apple> boxApple = new Box<Apple>(){Cargo=apple};
  ```
* **泛型接口：**
  ```C#
  interface IUnique<TId>
  {
    TId ID { get; set; }
  }
  class Student<TId>:IUnique<TId>
  {
    public TId ID { get; set; }
    public string Name { get; set; }
  }
  ```
  main函数中使用方式：
  ```C#
  Student<int> student = new Student<int>();
  ```
* **泛型列表：**
  ```C#
  List<int> list = new List<int>();
  ```
* **泛型字典：**
  ```C#
  Dictionary<int, string> dict = new Dictionary<int, string>();
  ```
* **泛型方法：**\
  例：返回值为列表类型的泛型方法
  ```C#
  static T[] Zip<T>(T[] a, T[] b)
  {
    T[] zipped = new T[a.Length + b.Length];
    ...
  }
  ```
  main函数中使用方式：
  ```C#
  int[] a1 = {1, 2, 3};
  int[] a2 = {1, 2, 3};
  var result =Zip(a3, a4)  // 引用泛型方法无需显示地写明<int>
  ```
* **泛型委托：**
  * 无返回值——`Action`：
    ```C#
    Action<string> a1 = Say;
    a1.Invoke("Abc");
    
    # 成员方法
    static void Say(string str)
    {
      ...
    }
    ```
  * 有返回值——`Func`：
    ```C#
    Func<int, int, int> func1 = Add;  //<int, int, int>中前面是参数列表类型，最后一个是返回值类型
    var result = func1(100, 200);

    //成员方法
    static int Add(int a, int b)
    {
      return a + b;
    }
    ```
    或者使用**lamba表达式：**
    ```C#
    Func<int, int, int> func1 = (a, b) => { return a + b; };
    ```