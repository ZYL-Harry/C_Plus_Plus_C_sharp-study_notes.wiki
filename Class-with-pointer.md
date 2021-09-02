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
### class的声明(declaration)
```cpp
class String
{
public:
    String(const char* cstr = 0);
	
    /*Big Three：三个特殊函数：拷贝构造函数、拷贝赋值函数、析构函数*/
    String(const String& str);					//拷贝构造函数
    String& operator = (const String& str)		//拷贝赋值函数
    ~String();									//析构函数
	
    char* get_c_str() const { return m_data; }
private:
    char* m_data;			//指针：起到动态分配的作用
};
```
在主函数中
```cpp
int main()
{
    String s1();
    String s2("hello");
	
    /*拷贝构造*/
    String s3(s1);
    cout << s3 << endl;
	
    /*拷贝赋值*/
    s3 = s2;
    cout << s3 << endl;
}
```
* 对于class里带指针，需要自己写拷贝构造函数和拷贝赋值函数，而不能用编译器自动生成的拷贝构造函数和拷贝赋值函数
* 对于class里不带指针，可以使用编译器自动生成拷贝构造函数和拷贝赋值函数\
**原因：因为，编译器自己生成的拷贝构造函数和拷贝赋值函数是一位一位(bit)的，而指针所指向的不一定多少位(bit)**
### ctor(构造函数)和dtor(析构函数)
>由于指针是服从动态分配的，如果不清除就会发生内存泄漏 ---> 所以new必然要搭配delete

#### ctor(构造函数)
```cpp
inline
String::String(const char* cstr == 0)
{
    if(cstr)	//如果给定初值
    {
        m_data = new char [ strlen(cstr) + 1 ];
        strcpy(m_data, cstr);
    }
    else	//如果未给定初值
    {
        m_data = new char [1];
        *m_data = '\0';
    }
}
```
#### dtor(析构函数)
```cpp
inline
String::String()
{
    delete[] m_data;
}
```