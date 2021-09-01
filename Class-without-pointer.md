## Complex
### Header(头文件)中的防御式声明
```cpp
#ifndef __COMPLEX__
#define __COMPLEX__
...
#endif
```
### Header(头文件)的布局
```cpp
#ifndef __COMPLEX__
#define __COMPLEX__
/*--------------------------------------------------------------------------*/
/*forward declaration(前置声明)*/
#include<...>
class ostream;
class complex;
complex&
__doapl(complex* ths, const complex& r);	//非成员函数的声明？
/*--------------------------------------------------------------------------*/
/*class declaration(类的声明)*/
class complex
{
...
};
/*--------------------------------------------------------------------------*/
/*class definition(类的相关的定义)*/
complex::function...	//成员函数的定义
function...		//非成员函数的定义
	
#endif
```
### class的声明(declaration)
```cpp
class complex				/*class without pointer members(不带指针的类)*/
{
public:	
    complex(double r = 0; double i = 0)
    :re(r),im(i) 	//Initialization list
    {}
    complex& operator += (const complex&);	    //在声明函数时，在不确定参数名称的情况下，只需写出参数类型即可

    /*有些函数在此直接定义，有些函数在class body外定义*/
    double real() const {return re;}
    double imag() const {return im;}
private:
    double re, im;

    friend complex& __doapl(complex*, const complex&);    //在声明函数时，在不确定参数名称的情况下，只需写出参数类型即可
};
```
使用complex的例子
````cpp
{
    complex c1(2,1);
    complex c2;
}
````
### class template(模板)简介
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
使用class template的例子
```cpp
//使用模板时，此时才去定使用哪种类型，明确指出typename
{
    complex<double> c1(2.5,1.5);	
    complex<int> c2(2,6);
}
```
### inline(内联)函数
1、函数若在class body内定义完成，便自动成为inline候选人
2、函数若不在class body内定义，需要在其定义时写明inline才能成为inline候选人
```cpp
class complex
{
public:	
    complex(double r = 0; double i = 0)
    :re(r),im(i) 	//Initialization list
    {}	//1、函数在class body内定义完成，自动成为inline候选人
    complex& operator += (const complex&);
	
    double real() const {return re;}	//1、函数在class body内定义完成，自动成为inline候选人
    double imag() const {return im;}	//1、函数在class body内定义完成，自动成为inline候选人
private:
    double re, im;

    friend complex& __doapl(complex*, const complex&);
};
```
```cpp
inline double	//2、函数不在class body内定义，需要在其定义时写明inline才能成为inline候选人
imag(const complex& x)
{
    return x.imag();
}
```
### access level(访问级别)
* public：包含的是要被外界调用的函数
* private：包含需要存储的数据，只能在内部使用
```cpp
class complex
{
public:		//包含要被外界调用的函数
    complex(double r = 0; double i = 0)
    :re(r),im(i) 	//Initialization list
    {}
    complex& operator += (const complex&);
	
    double real() const {return re;}
    double imag() const {return im;}
private:	//包含需要存储的数据，只在内部使用
    double re, im;

    friend complex& __doapl(complex*, const complex&);
};
```
使用方法
```cpp
{
    complex c1(2,1);
    //只能通过调用public中的函数才能取得private中的数据
    cout << c1.real();	//不能	cout << c1.re;
    cout << c1.imag();	//不能  cout << c1.im;
}
```
### constructor(ctor,构造函数)
```cpp
class complex
{
public:
    complex(double r = 0; double i = 0)	        //在构造函数的参数中先赋予default argument(默认实参)
    :re(r),im(i) 	//Initialization list	//数值设定阶段：1、初始化(Initialization list)	2、赋值-->写成{re = r; im = i;}
    {}
	
    complex& operator += (const complex&);
	
    double real() const {return re;}
    double imag() const {return im;}
private:	//包含需要存储的数据，只在内部使用
    double re, im;

    friend complex& __doapl(complex*, const complex&);
};
```
使用例子\
【注：不可能在程序中直接调用构造函数，只能是创建对象，创建过程中相应的构造函数会被自行调用】
```cpp
{
    complex c1(2,1);
    complex c2;
    complex* p = new complex(4);
}
```