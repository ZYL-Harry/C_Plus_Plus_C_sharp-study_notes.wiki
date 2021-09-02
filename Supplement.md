## Some extra knowledge
### Stack(栈)和Heap(堆)
* Stack(栈)\
  指存在于某作用域(scope)的一堆内存空间(memory space)\
  例如：当调用函数，函数本身即会形成一个stack用来放置它所接收的参数，以及返回地址，在函数本身(function body)内声明的任何变量，其所使用的内存块对都取自上述stack\
	（理解：调用函数时，形成scope和stack，scope中的变量的信息存在于stack中有memeory space中）\
  --->>>对于stack，离开作用域时，会自动delete！！！
					
* Heap(堆)(system heap)\
  指由操作系统提供的一堆global内存空间，程序可动态分配(dynamic allocated)从中获得若干区块(blocks)\
	（理解：调用时，对象/变量由global中动态分配得到空间）\
  --->>>对于heap，需要在离开作用域前，需要写析构函数来delete它！！！