# 概要
## 解决方案（Solution）与项目（Project）
* Solution是针对客户需求的总的解决方案
* Project是解决具体的某个问题
* Project ⊆ Solution
* 一个项目（Project）可以隶属于多个解决方案（Solution）
## 类（class）、名称空间（namespace）、类库
_**C#是完全面向对象的编程语言**_
* **类（class）：** 构成程序的主体
  > ![image](https://github.com/ZYL-Harry/C_Plus_Plus-study_notes/assets/78890300/b62d198c-14c7-4065-bb87-6849315ff800)
* **名称空间（namespace）：** 以树型结构组织类（和其他类型）
* 各名称空间同种类尽量起不同的名字，增加区分度
* **类库（dynamic link library, dll）：** 通常位于文件目录`Project/Reference`中
> 类库的引用氛围两种：
>  1. 直接引用已有类库（系统自带、第三方编写）：黑盒引用，无源码->不方便调整修改
>  2. 引用自己编写的类库：白盒引用，有源码
* 类 ⊆ 名称空间 ⊆ 类库
* 依赖关系：
> 类（或对象）之间的耦合关系最求“高内聚，低耦合”：高内聚——功能相似的放一个类中；低耦合——类与类之间尽量减少关联关系
>  * UML（通用建模语言）类图：很好地表示程序之间的关系