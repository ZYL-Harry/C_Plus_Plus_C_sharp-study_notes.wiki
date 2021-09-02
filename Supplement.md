## Some extra knowledge
### Stack(栈)和Heap(堆)
* Stack(栈)\
  指存在于某作用域(scope)的一堆内存空间(memory space)\
  例如：当调用函数，函数本身即会形成一个stack用来放置它所接收的参数，以及返回地址，在函数本身(function body)内声明的任何变量，其所使用的内存块对都取自上述stack\
	【理解：调用函数时，形成scope和stack，scope中的变量的信息存在于stack中有memeory space中】\
  --->>>对于stack，离开作用域时，会自动delete！！！
					
* Heap(堆)(system heap)\
  指由操作系统提供的一堆global内存空间，程序可动态分配(dynamic allocated)从中获得若干区块(blocks)\
	【理解：调用时，对象/变量由global中动态分配得到空间】\
  --->>>对于heap，需要在离开作用域前，需要写析构函数来delete它！！！\
举例
```cpp
class Complex { ... };
...
{
    Complex c1(1,2);			//c1所占用的空间来自stack
    Complex* p = new Complex(3);	//Complex(3)是个临时对象 ，其所占用的空间乃是以new自heap动态分配而得，由p指向
}
```
### stack objects的生命期
```cpp
class Complex { ... };
...
{
    Complex c1(1,2);
}
```
  其中的c1是stack object，其生命在作用域(scope)结束之后，就结束了，\
  这种作用域内的object，又称为auto object，因为它会被自动删除(由系统自行产生的析构函数来delete)
### static local objects的生命期
```cpp
class Complex { ... };
...
{
    static Complex c2(1,2);
}
```
  其中的c2是static local object，其生命在作用域结束之后，仍然存在，直到整个程序结束
### global objects的生命期
global objects------写在所有作用域(大括号)之外
```cpp
class Complex { ... };
...
Complex c3(1,2);	//global object

int main()
{
    ...
}
```
  其中c3是global object，其生命在整个程序结束之后才结束，可以将其视为一种static object，其作用域是整个程序
### heap objects的生命期
```cpp
class Complex { ... };
...
{
    Complex* p = new Complex;;
    ...
    delete p;
}
```
>其中p所指向的是heap object，其生命在它被delete之后结束 
>>防止出现内存泄漏(memory leak)【内存是重要而有限的资源】，因为当作用域结束，p所指向的heap object仍然存在【动态分布的内容仍然存在，memory中有一块仍被占用，但指针本身被删除】，但指针p的生命却结束，作用域之外再也看不到p
### new的语法
规则：先分配memory，在调用ctor
语句：
```cpp
Complex* pc = new Complex(1,2);
```
编译器转化为：
```cpp
Complex *pc;
void* mem = operator new (sizeof(Complex));		//分配内存          ------>>>其内部调用malloc(n)
pc = static_cast<Complex*>(mem);			//转型(void->Complex)
pc->Complex::Complex(1,2);				//构造函数(ctor)	    ------>>>Complex::Complex(this,1,2);    //this即pc
```
### delete的语法
规则：先调用dtor，在释放memory\
**【注：对于new语句构造的heap，要自行写delete，对于非指针没有必要，没有动态分配的内容，系统自动生成delete】**
```cpp
String* ps = new String("Hello");
...
delete ps;
```
编译器转化为：
```cpp
String:~String(ps);		//析构函数---------先删除动态分布的内容
operator delete(ps);		//释放内存，内部调用free(ps)---------删除字符串本身的指针
```
### 内存的分配
#### 非数组
* 动态分配所得的内存块(memory block),in VC：
* 对于类Complex(8 bits)，对于类String(4 bits)---指针--->>>【主要】
* 处于调试模块时，Complex object上有8个debug header，Complex object下有1个debug header;对于非调试模块，则不需要--->>>【区别(调试模式&非调试模式)】
* 其两端均有cookie块---------用于记录长度( 长度(十进制)的16进制 )，调用函数库的malloc函数，最后一位代表收/发(收:0,发:1)，分配是发
* 由于VC操作系统系统每一个区块(内存块)一定是16的倍数，所以，如果区块存储量不是16的倍数，则需要另加空快填补
#### 数组
* 动态分配所得的array
如：Complex* p = new Complex[3];	String* p = new String[3];\
--->>>基本同上(非数组)--->>>数组的内存块连在一起
### array new & array delete
**【array new 一定要搭配array delete】**
```cpp
{
    String* p = new String[3];
    ...
    delete[] p;	    //唤起3次析构函数dtor--------->>>错误：delete p;	//仅唤起1次析构函数dtor
}
```
**只有这样写能知道删除数组，要调用3次析构函数去删除动态分配的内容；否则动态分配的内容删不全（只调用1次析构函数）**
