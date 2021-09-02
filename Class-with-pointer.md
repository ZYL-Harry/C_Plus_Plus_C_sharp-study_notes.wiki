## String
### Header(头文件)中的防御式声明
```cpp
#ifndef __STRING__
#define __STRING__
...
#endif
```
### Header(头文件)的布局
```cpp
#ifndef __STRING__
#define __STRING__
/*---------------------------------------------------------------------------*/
/*forward declaration(前置声明)*/
#include<...>
class ostream;
class String;
String&
......			//非成员函数的声明？
/*---------------------------------------------------------------------------*/
/*class declaration(类的声明)*/
class String
{
...
};
/*---------------------------------------------------------------------------*/
/*class definition(类的相关的定义)*/
String::function(...)...		//成员函数的定义
function(...)...			//非成员函数的定义(包含Global-function)
	
#endif
```
