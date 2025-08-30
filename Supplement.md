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
String:~String(ps);		//析构函数---------先删除对象的资源（包括动态分配的内存，即指针指向的内存，不写delete会保留这个内存）
operator delete(ps);		//释放内存，内部调用free(ps)---------将对象所占的空间释放掉（即指针本身）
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
### 进一步补充
#### static
* 对于data：
1. data members
2. static data members(如：利润)
* 对于function：
1. member functions(同一个函数，通过this pointer来处理对象)
2. static member functions(没有this pointer，只能处理(存取)静态数据)\
举例：\
member functions：
```cpp
class complex
{
    public:
    double real() const { return this->re; }
};

{
    complex c1, c2, c3;
    cout << c1.real();			//--------->>>cout << complex::real(&c1);
    cout << c2.real();			//--------->>>cout << complex::real(&c2);
}
```
关于静态数据和静态函数的例子
```cpp
class Account
{
public:
    tatic double m_rate(5.0);		//静态数据的声明
    static void set_rate(const double& x) { m_rate = x; }		
};
double Account::m_rate = 8.0;		//静态数据的定义：静态数据在类的外面需要进行定义（初始化）
/*静态数据：脱离对象，属于类！！！***/

int main()
{
    Account::set_rate(5.0);		//1、通过【class name】来调用静态函数
	
    Account a;
    a.set_rate(7.0);			//2、直接用静态数据【object】来调用静态函数
}
```
#### 把构造函数(ctors)放在private区
在private中创建构造函数，意味着只有自己能创建唯一一个对象(数据)，然后，在public中设计一个函数来取出这唯一的a\
例子：
```cpp
class A 
{
public:
    static A& getInstance(return a;);
    setup(){ ... }
private：
    A();
    A(const A& rhs);	//private中的构造函数(ctors)
    static A a;
    ...
};
A& A::getInstance()
{
    static A a;		//在函数里定义，这样只有使用时才能出现数据，而不占用空间
    return a;
}
```
执行语句：
```cpp
A::getInstance().setup();
```
#### cout
```cpp
class ostream:virtual public iostream
{
public:
    ostream& operator<<(char c);
    ostream& operator<<(unsigned char c) { return(*this) << (char)c };
    ostream& operator<<(signed char c) { return(*this) << (char)c };
    ostream& operator<<(const char *s);
    ostream& operator<<(const unsigned char *s)
        { return (*this) << (const char*)s; }
    ostream& operator<<(const signed char *s)
        { return (*this) << (const char*)s; }
    ostream& operator<<(const void *p);
    ostream& operator<<(int n);
    ostream& operator<<(unsigned int n);
    ostream& operator<<(long n);
    ostream& operator<<(unsigned long n);
    ...
}
```
#### class template(类模板)
```cpp
template<typename T>
class complex
{
public:	
    complex(T r = 0; T i = 0)
    :re(r),im(i) 	//Initialization list
    {}
    complex& operator += (const complex&);
	
    T real() const {return re;}
    T imag() const {return im;}
private:
    T re, im;

    friend complex& __doapl(complex*, const complex&);
};
```
使用例子
```cpp
//使用时，需要明确指出typename
{
    complex<double> c1(2.5,1.5);	
    complex<int> c2(2,6);
}
```
#### function template(函数模板)
```cpp
Template <class T>
inline
const T& min(const T& a, const T& b)
{
	return b < a ? b : a;
}
```
在使用函数模板中的函数时，编译器会对function template进行引数推荐(argument deduction)\
例子：\
模板语句：
```cpp
Template <class T>
inline
const T& min(const T& a, const T& b)
{
    return b < a ? b : a;
}
```
基本语句：
```cpp
class stone
{
public:
    stone(int w, int h, int we)
    :_w(w), _h(h), _weight(we)
    {  }
    bool operator < (const stone& rhs) const
    { return _weight < rhs._weight; }
private:
    int _w, _h, _weight;
};
```
调用语句：
```cpp
{
   stone r1(2,3), r2(3,3), r3;
   r3 = min(r1, r2);			//引数推导的结果，T为stone，于是调用stone::operator<
}
```
#### namespace
定义：所有写的东西被包装在一个单元里，自己定义时也可以分段来写\
【C++标准程序库中的所有标识符都被定义于一个名为std的namespace中】
```cpp
namespace std
{
...
}
```
两种使用方式：
1. using directive
```cpp
#include<iostream.h>
using namespace std;
int main()
{
    cin << ...;			//把std全部打开，于是在使用其中的内容时不用写全名
    cout << ...;
    return 0;
}
```
2. using declaration
```cpp
#include<iostream.h>
using std::cout;
int main()
{
    std::cin << ...;	//一条一条打开std，于是在使用已经打开的内容时不用加全名，其余的使用时需要加全名
    cout << ...;
    return 0;
}
```