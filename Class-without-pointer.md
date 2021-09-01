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