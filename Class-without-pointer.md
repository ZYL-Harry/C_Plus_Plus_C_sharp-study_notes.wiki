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
* private：包含需要存储的数据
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
private:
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
### constructor(ctor,构造函数)可以由很多个-overloading(重载)
可以有相同名字、使用的是不同创建对象方法的多个函数-->对应不同的构造函数
```cpp
class complex
{
public:
    complex(double r = 0; double i = 0)
    :re(r),im(i)
    {}
	
    /*complex():re(0),im(0){}<--错误：有默认参数值的函数后，不能再有无参数的函数，这样会引起冲？？？！！！*/
	
    complex& operator += (const complex&);
	
    double real() const {return re;}
    double imag() const {return im;}
private:
    double re, im;

    friend complex& __doapl(complex*, const complex&);
};

```
从上面的程序中可以发现，在class body内部有函数
```cpp
    double real() const { return re; }
```
如果在class body外部有函数
```cpp
    void real(double r) { re = r; }
```
但是，两个real函数编译后的实际名称(取决于编译器)可能是：\
(1)?real@Complex@@QBENXZ;\
(2)?real@Complex@@QAENABN@Z\
**所以，表面看起来相同的函数名，其实在编译器看来是不同的！！！**
### const member functions(常量成员函数)
函数分为两种：\
1、会改变数据；\
2、不会改变数据(如：仅有返回功能的函数)\
**对于不会改变数据的函数，需要加上const保证程序的正确性**
>如：若加入的函数参数是常量const，但是函数本身不是const，会改变常量的值，这就违反了规则，是错误的！！！
```cpp
class complex
{
public:
    complex(double r = 0; double i = 0)
    :re(r),im(i) 	//Initialization list
    {}
    complex& operator += (const complex&);
	
    double real() const {return re;}    //常量成员函数
    double imag() const {return im;}    //常量成员函数
private:
    double re, im;

    friend complex& __doapl(complex*, const complex&);
};
```
### 参数传递
* pass by value
* pass by reference(to const)\
**注：尽量pass by reference，因为效率通常较高，而且如果传入的数不希望被改变就需要添加const**
```cpp
class complex
{
public:
    complex(double r = 0; double i = 0)		        //pass by value
    :re(r),im(i) 	//Initialization list
    {}
    complex& operator += (const complex&);	        //pass by reference
	
    double real() const {return re;}
    double imag() const {return im;}
private:
    double re, im;

    friend complex& __doapl(complex*, const complex&);	//pass by reference
};
```
```cpp
ostream&
operator << (ostream& os, const complex& x)	        //pass by reference
{
	return os << '(' << real(x) << ',' << imag(x) << ')';
}
```
### 返回值传递
* return by value
* return by reference(to const)\
**注：尽量return by reference，因为效率**
```cpp
class complex
{
public:
    complex(double r = 0; double i = 0)
    :re(r),im(i) 	//Initialization list
    {}
    complex& operator += (const complex&);	        //return by reference
	
    double real() const {return re;}		        //return by value
    double imag() const {return im;}		        //return by value
private:
    double re, im;

    friend complex& __doapl(complex*, const complex&);	//return by reference
};
```
```cpp
ostream&	                                        //return by reference
operator << (ostream& os, const complex& x)
{
	return os << '(' << real(x) << ',' << imag(x) << ')';
}
```
### friend(友元)
* 朋友：直接拿private中的数据
* 非朋友：只能通过函数才能拿到private中的数据
```cpp
class complex
{
public:
    complex(double r = 0; double i = 0)
    :re(r),im(i) 	//Initialization list
    {}
    complex& operator += (const complex&);
	
    double real() const {return re;}
    double imag() const {return im;}
private:
    double re, im;

    friend complex& __doapl(complex*, const complex&);    //友元
};
```
```cpp
inline complex&
__doapl(complex* ths, const complex& r)
{
    /*（友元函数中？）可以自由取得friend的private的成员值*/
    ths->re += r.re;
    ths->im += r.im;
    return *ths;
}
```
相同class的各个objects互为friends
```cpp
class complex
{
public:
    complex(double r = 0; double i = 0)
    :re(r),im(i) 	//Initialization list
    {}
	
    int func(const complex& param)
    { return param.re + param.im; }	//因为param和this都是相同class(complex)的对象，所以可以互为友元(friend)
	
private:
    double re, im;
};
```
使用例子
```cpp
{
    complex c1(2,1);
    complex c2;
		
    c2.func(c1);
}
```
### operator overloading(操作符重载)
#### member function(成员函数)
**注：对于成员函数，系统自行提供参数this**\
程序
```cpp
/*成员函数*/
inline complex&				   //return by reference 以防出现连串输出：c3 += c2 += c1;
complex::operator += (const complex& r)
{
	return __doapl(this, r);
}

inline complex&	//return by reference
__doapl(complex* ths, const complex& r)
{
    ths->re += r.re;
    ths->im += r.im;
    return *ths;	//传回指针数值，虽然传回的是指针数值，但是是以reference形式接收，传递者无需知道接收者是以reference形式接收
}
```
成员函数在程序运行中的实际样子
```cpp
inline complex&					//return by reference 以防出现连串输出：c3 += c2 += c1;
complex::operator += (this, const complex& r)	//参数this是编译器编译的时候自动添加的，不需要写出
{
    return __doapl(this, r);
}

inline complex&	//return by reference
__doapl(complex* ths, const complex& r)
{
    ths->re += r.re;
    ths->im += r.im;
    return *ths;	//传回指针数值，虽然传回的是指针数值，但是是以reference形式接收，传递者无需知道接收者是以reference形式接收
}
```
例子
```cpp
{
    complex c1(2,1);
    complex c2(5);
	
    c2 += c1;	//结果值给左边的值
}
```
#### non-member function(非成员函数)
**注：对于非成员函数，系统不会提供参数this**
>进行非成员函数的定义的原因：考虑到加法可能在复数与实数之间进行，会有许多种方式，所以选择非成员函数

>【区别：有无this】

>不是在更新旧的东西，而是会创建出新的东西--->>>所以绝不可以return by reference，因为其必定是个local object(临时对象),只能是return by value！！！

* 非成员函数定义的例子1(加法)
```cpp
//complex--->临时对象[typename();]
inline complex	                     //该函数产生新的东西，决不可return by reference，因为其返回的必定是个local object(临时变量)，只能是return by value
operator + (const complex& x, const complex& y)
{
    return complex( real(x) + real(y), imag(x) + imag(y) );
}

inline complex                       //该函数产生新的东西，决不可return by reference，因为其返回的必定是个local object(临时变量)，只能是return by value
operator + (const complex& x, double y)
{
    return complex( real(x) + y, imag(x) );
}

inline complex                       //该函数产生新的东西，决不可return by reference，因为其返回的必定是个local object(临时变量)，只能是return by value
operator + (double x, const complex& y)
{
    return complex( x + real(y), imag(y) );
}
```
调用上述非成员函数(加法)的例子
```cpp
{
    complex c1(2,1);
    complex c2;
	
    //产生新的值给左边的值
    c2 = c1 + c2;
    c2 = c1 + 5;
    c2 = 7 + c1;
}
```
* 非成员函数定义的例子(正、负)
```cpp
inline complex				//该函数没有产生新的东西，可以return by reference
operator + (const complex& x)	
{
    return x;
}

inline complex				//该函数产生新的东西，决不可return by reference，因为其返回的必定是个local object(临时变量)，只能是return by value
operator - (const complex& x)
{
    return complex(-real(x), -imag(x));
}
```
调用上述非成员函数(正、负)的例子
```cpp
{
    complex c1(2,1);
    complex c2;
	
    cout << -c1;
    cout << +c1;
}
```
* 非成员函数定义的例子(等于)
```cpp
inline bool
operator == (const complex& x, const complex& y)
{
    return real(x) == real(y) && imag(x) == imag(y);
}

inline bool
operator == (const complex& x, double y)
{
    return real(x) == y && imag(x) == 0;
}

inline bool
operator == (double x, const complex& y)
{
    return x == real(y) && imag(y) == 0;
}
```
调用上述非成员函数(等于)的例子
```cpp
{
    complex c1(2,1);
    complex c2;
	
    cout << (c1 == c2);
    cout << (c1 == 2);
    cout << (0 == c2);
}
```
* 非成员函数定义的例子(不等于)
```cpp
inline bool
operator != (const complex& x, const complex& y)
{
    return real(x) != real(y) && imag(x) != imag(y);
}

inline bool
operator != (const complex& x, double y)
{
    return real(x) != y && imag(x) != 0;
}

inline bool
operator != (double x, const complex& y)
{
    return x != real(y) && imag(y) != 0;
}
```
调用上述非成员函数(不等于)的例子
```cpp
{
    complex c1(2,1);
    complex c2;
	
    cout << (c1 != c2);
    cout << (c1 != 2);
    cout << (0 != c2);
}
```
* 非成员函数定义的例子(共轭复数)
```cpp
inline complex
conj(const complex& x)
{
    return complex(real(x), -imag(x));
}

/*输出函数*/
#include<iostream.h>
ostream&
operator << (ostream& os, const complex& x)	
/*重载运算符如果是成员函数，那么运算符左边的对象(编译器默认this)就必须是成员函数所属的class，就变成 s1 << cout 了，不符合习惯*/
{
    return os << '(' << real(x) << ',' << imag(x) << ')';
}
```
调用上述非成员函数(共轭复数&输出)的例子
```cpp
{
    complex c1(2,1);
    cout << conj(c1);
    cout << c1 << conj(c1);		//由于连串输出，所以只能用return by reference
}
```