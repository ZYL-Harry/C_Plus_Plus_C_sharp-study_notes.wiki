## Header(头文件)的格式和布局：
```
Header(头文件)中的防御式声明：
	#ifndef __COMPLEX__
	#define __COMPLEX__
	...
	#endif

Header(头文件)的布局：
	#ifndef __COMPLEX__
	#define __COMPLEX__
	--------------------------------------------------------------------------
	/*forward declaration(前置声明)*/
	#include<...>
	class ostream;
	class complex;
	complex&
		__doapl(complex* ths, const complex& r);	//非成员函数的声明？
	--------------------------------------------------------------------------
	/*class declaration(类的声明)*/
	class complex
	{
	...
	};
	--------------------------------------------------------------------------
	/*class definition(类的相关的定义)*/
	complex::function...	//成员函数的定义
	function...				//非成员函数的定义
	
	#endif
```