## Relationships beteewn classes
**三种关系：**
* Composition(复合)
* Delegation(委托)
* Inheritance(继承)
### Composition(复合)
Composition(复合)，表示has-a
#### Composition(复合)的方法与示例
* Method：Adepter
```cpp
template <class T>
class queue
{
...
protected:
    deque<T> c;		//底层容器
public:
　　/*底层容器的函数换一种面貌出现------deque的功能开放给queue使用【queue--->deque】*/
    bool empty() const { return c.empty(); }
    size_type size() const { return c.size(); }
    reference front() { return c.front(); }
    reference back() { return c.back(); }
	
    void push(const value_type& x) { c.push_back(x); }
    void pop() { c.pop_front(); }
};
```
#### Composition(复合)关系下的内存大小：
例子：\
【queue--->deque--->Itr】
```cpp
/*Sizeof:40*/
template <class T>
class queue
{
protected:
	deque<T> c;
	...
};
```
```cpp
/*Sizeof:16*2+4+4*/
template<class T>
class deque
{
protected:
	Itr<T> start;
	Itr<T> finish;
	T** map;
	unsigned int map_size;
};
```
```cpp
/*Sizeof:4*4*/
template <class T>
struct Itr
{
	T* cur;
	T* first;
	T* last;
	T** node;
	...
};
```
#### Composition(复合)关系下的构造和析构
**【从内存的角度分析，Container object是包含了Component part的】**
* 构造：由内而外\
　　　　Container的构造函数首先调用Component的default构造函数(如果是有特殊要求的构造函数而非默认的，则需要自己写)，然后才执行自己的构造函数\
　　　　范例：\
　　　　　　　　`Container::Container(...):Component() { ... };	//注意：其中Component的构造函数在构造函数的初始化部分进行`
* 析构：由外而内\
　　　　Container的析构函数首先执行自己的析构函数，然后才调用Component的析构函数\
　　　　范例：\
　　　　　　　　`Container::~Container(...) { ... ~Component() };`
### Delegation(委托)
Delegation(委托)------Composition by reference\
【对比Composition的好处是：因为是指针，所以包含项可能没有产生，而选择Composition的时候一定同时产生】
#### Delegation(委托)的方法与示例
* Method：Handle/Body(pimpl)
```cpp
class String
{
public:
	String();
	String(const char* s);
	String(const String& s);				//拷贝构造函数
	String &operator = (const String& s);	//拷贝赋值函数
	~String();								//析构函数
...
private:
	StringRep* rep;		//pimpl【String--->StringRep】
};
//提供接口

#include "String.hpp"
namespce
{
class StringRep
{
friend class String;
	StringRep(const char* s);
	~StringRep();
	int count;
	char* rep;
};
}
//具体工作
```
另：如果想改变其中的一个值，因为是指针，所以不能直接改变数值，需要通过拷贝蓝本，再进行数据的改变[copy out write]
### Inheritance(继承)
Inheritance(继承)，表示is-a\
父类(Base)的数据可以完全继承到子类(Derived)
#### Inheritance(继承)的示例
【Base<---Derived】
```cpp
/*父类(Base)*/
struct _List_node_base
{
    _List_node_base* _M_next;
    _List_node_base* _M_prev;
};

/*子类(Derived)*/
template<typename _Tp>
struct _List_node_base
    :public _List_node_base	//可以直接使用父类的语句/数据
{
    _Tp _M_data;	
};
```
#### Inheritance(继承)关系下的构造和析构
**【从内存的角度分析，子类(Derived)是大于父类(Base)的】**
* 构造：由内而外\
　　　　Derived的构造函数首先调用Base的default构造函数(如果是有特殊要求的构造函数而非默认的，则需要自己写)，然后才执行自己的构造函数\
　　　　范例：\
　　　　　　　　`Derived::Derived(...):Base() { ... };	//注意：其中Base的构造函数在构造函数的初始化部分进行`
* 析构：由外而内\
　　　　Derived的析构函数首先执行自己的析构函数，然后才调用Base的析构函数\
　　　　范例：\
　　　　　　　　`Derived::~Derived(...) { ... ~Base() };	//注意：base class的析构函数(dtor)必须是virtual，否则会出现undefined behavior`
#### Inheritance(继承) with virtual function(虚函数)
函数的三种类型：
1. non-virtual函数：不希望derived class重新定义(override,覆写)它
2. virtual函数：希望derived class重新定义(override,覆写)它，且事先对它已有默认定义
3. pure virtual函数：希望derived class一定要重新定义(voerride,覆写)它，事先对它没有默认定义\
例子：
```cpp
class Shape
{
public:
	virtual void draw() const = 0;				//pure virtual
	virtual void error(const std::string& msg);	//impure virtual
	int objectID() const;						//non-virtual
	...
};
class Rectangle:public Shape { ... };
class Ellipse:public Shape { ... };
```
#### Inheritance(继承)的完整示例
【CDocument(Base)<---CMyDoc(Derived)】
* 父类---Base：
```cpp
class CDocument 
{
public:
    void OnFileOpen();
    virtual void Serialize() {  };
};
```
* 父类的成员函数的定义：
```cpp
CDocument::OnFileOpen()
{
    //每个cout输出代表一个实际操作
    cout << "dialog..." <<endl;
    cout << "check file status..." << endl;
    cout << "open file..." << endl;
    Serialize()	//在使用CDocument::OnFileOpen函数时，在运行到使用Serialize函数时，重新回到子函数中使用子函数中的虚函数Serialize
    cout << "close file..." << endl;
    cout << "update all views..." << endl;
}
```
* 子类---Derived
```cpp
class CMyDoc:public CDocument
{
    virtual Serialize() 
    { 
        //只有应用程序本身才知道如何读取自己的文件
        cout << "CMyDoc::Serialize()" << endl;
    }
};
```
* 主函数：
```cpp
main()
{
    CMyDoc myDoc;
    ...
    myDoc.OnFileOpen();	//直接使用父类的函数CDocument::OnFileOpen(&myDoc);
}
```
### Inheritance(继承)+Composition(复合)
#### Inheritance(继承)+Composition(复合)关系下的构造和析构
1. 【Base<---(Derived--->Component)】\
　　　从内存的角度分析，Derived object中包含了Base part和Component part，且Base part和Component part是独立的
2. 【(Base--->Component)<---Derived】\
　　　从内存的角度分析，Derived object中包含了Base part和Component part，且Component part是包含于Base part中的
### Delegation(委托)+Inheritance(继承)
* Method1：Observer\
　　用于多框图同时工作，互相匹配通知\
例子：
【Subject(Container)<---Observer(Component)】
```cpp
class Subject
{
    int m_value;
    vector<Observer*>m_views;
public:
    void attach(Observer* obs)
    {
        m_views.push_back(obs);
    }
    void set_val(int value)
    {
        m_value = value;
        notify();
    }
    void notify()
    {
        for(int i=0; i<m_vies.size(); ++i)
            m_views[i]->update(this, m_value);
    }
};
class Observer
{
public:
    virtual void update(Subject* sub, int value) = 0;
};
```
* Method2：Composite\
　　对于file system：Composite不仅需要存放左边的file，也需要存放右边的其他的Composite\
例子：\
父类---Base：
```cpp
class Component
{
    int value;
public:
    Component(int val) { value = val; }
    virtual void add(Component*) {  }
};
```
子类1---Derived：
```cpp
class Primitive:public Component
{
public:
    Primitive(int val):Component(val) {  }
};
```
子类2---Derived：
```cpp
class Composite:public Component
{
    vector<Component*>c;
public:
    Composite(int val):Component(val) {  }
    void add(Component* elem)
    {
        c.push_back(elem);
    }
};
```
* Method3：Prototype\
例子：
```cpp
#include<iostream.h>
enum imageType
{
	LSAT,SPOT
};
```
父类---Base
```cpp
class Image
{
public:
    virtual void draw() = 0;
    static Image *findAndClone(imageType);
protected:
    virtual imageType returnType() = ;
    virtual Image *clone() = 0;
    //AS each subclass of Image is declared, it registers its prototype
    static void addPrototype(Image *image)
    {
        _prototypes[_nextSlot++] = image;
    }
private:
    //addPrototype() save each registered prototype here
    static Image *_prototypes[10];
    static int _nextSlot;
};
Image *Image::prototypes[];
int Image::_nextSlot;
//Client calls this public static member function when it needs an instance of an Image subclass
Image *Image::findAndClone(imageType tyoe)
{
    for(int i=0; i<_nextSlot; i++)
        if(_prototypes[i]->returnType() == type)
            return _prototypes[i]->clone();
}
```
子类1---Derived
```cpp
class LandSatImage:public Image
{
public:
    imageType returnType()
    {
        return LSAT;
    }
    void draw()
    {
        cout << "LandSatImage::draw" << _id << endl;
    }
    //When clone() is called, call the one-argument ctor with a dummy arg
    Image *clone()
    {
        return new LandSatImage(1);
    }
protected:
    //This is only called from clone()
    LandSatImage(int dummy)
    {
        _id = count++;
    }
private:
    //Mechanism for initializing an Image subclass-this causes the default ctor to be called, which registers the subclass's prototype
    static LandSatImage
    //This is only called when the private static data member is inited
    LandSatImage()
    {
        addPrototype();
    }
    //Nominal "state" per instance mechanism
    int _id;
    static int count;
};
//Register the subclass's prototype
LandSatImage LandSatImage::
//Initialize the "state" per instance mechanism
int LandSatImage::count = 1;
```
子类2---Derived
```cpp
class SpotImage:public Image
{
    ...
};
```