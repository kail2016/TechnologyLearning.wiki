# Kotlin 核心技术

## 一、kotlin 基础

### (一) 、空值检测机制

1. java中可以不赋值，但kt中必须赋值；
2. null是危险信号，大家必须注意啦:使用就必须给出补救措施
3. name是null，使用就必须给出补救措施。有三种比较措施，如下：

```kotlin
var name: String? = null
     //补救措施1：? 如果name是null，后面的代码就不执行（内部控制不执行）
    name?.length
    //补救措施2：!!,不管name是不是null，一定为执行。同java
    name!!.length
    //补救措施3：同java
    if (name != null) {
        name.length
    }
```

### (二 )、 var 可读可写，val不可写

### (三) 、KT 函数/方法的区别
	kt的函数是一等公民，可以放在类中，也可以放在类内；但java的方法必须放在类内部

### 问题： KT是动态语言，还是静态语音？
是静态语言。编译器已经决定了变量类型，所以是静态语言。 下面js不会报错。
```kotlin
  var age3 = 99
  age3 = "ddd"
```

### (五) 类型推断

```kotlin
//五、类型推断 int
fun add3(number1: Int, number2: Int) = number1 + number2
//类型推断 double
fun add4(number1: Int, number2: Int) = number1 + number2.toDouble()
//类型推断 String
fun add5(number1: Int, number2: Int) = number1 + number2.toLong()
```

### 需求：如果输入的数值大于9就返回null，否则返回100

java做到不到，但Kt可以做到

```

fun getInt(number: Int): Int? {
    if (number > 9) {
        return null
    } else {
        return 100
    }
}
```

## 二、lamda表达式

### （一）例子 

```kotlin
    // （1）这是一个函数
    val method: (String, String) -> Unit = { aStr, bStr -> println("a:$aStr b:$bStr") }
    method("Bright", "man")
  
	// （2）  method02() 等价于 method02.invoke()
    val method02 = { println("Bright") }
    method02()
    method02.invoke()

	//（3） 只有一个参数时，it默认指代参数
    val method03: (String) -> Unit = {
        println("你传入的是：$it")
    }
    method03("李元霸")

	//（3.1）when...else 等价也 java中的 switch ... case
    val method04: (Int) -> Unit = {
        when (it) {
            1 -> println("你是等于1")
            in 20..30 -> println("你是 20~30的数字")
            else -> println("都不满足")
        }
    }
    method04(20)

	//(4) 废掉一个参数， 可以用_
    val method05: (Int, Int) -> Unit = { num1, _ ->
        println("第一个参数$num1")
    }
    method05(88, 99)

    //问题 两个str是什么？参数和返回值
    val method06: (String) -> String = { str -> str }
//    println("$method06('success')")
    println("result "+method06("success"))
    val result = method06("success")
    println(result)
```

### （二）什么是lambda表达式

lambda ：参数是一段代码

语法结构
	{参数名1: 参数类型, **参数名2: 参数类型 -> 函数体**}
	**最后一行代码作为lambda的返回值**

```kotlin
val list = listof("apple","banana","orange")
val lambda = {fruit:String -> fruit.length}
val maxLengthFruit = list.maxBy(lambda)
	 
val maxLengthFruit2 = list.maxBy( {fruit:String -> fruit.length} )
```
### （三）四条简化规则

1. ​	当lambda参数是函数的**最后一个参数**时，可以将表达式，移动到**函数体括号外面**
   ​		例：val max3 = list.maxBy***( ) {  fruit:String -> fruit.length  }***
2. ​	当lambda参数是**唯一**的参数时，可以将函数的**括号省略**
   ​		例：val max4 = list.**maxBy{**  fruit:String -> fruit.length  }
3. ​	由于Kotlin拥有出色的类型推导机制，Lambda表达式中的**参数列表其实在大多数情况下也不必声明参数类型**。
   ​		例如：val max5 = list.maxBy { fruit->fruit.lenghth }
4. ​	 当Lambda表达式的参数列表中**只有一个参数**时，也不必声明参数名，而是可以使用**it关键字**来代替。
   ​		例如：val max6 = list.maxBy {  it.length  }

## 三、高阶函数

### （一）基本概念

如果一个函数，**参数**是个函数，或者**返回值**是个函数，则为高阶函数

**作用：允许函数类型，来决定函数逻辑**，如下：函数method的函数体实际上是在，引用的地方test02函数中的参数lambda表达式定义的；这个与java的方法相反；eg：业务场景：**参数一定，但逻辑方法可变**。

```kotlin
//定义
fun method(func: (String, Int) -> Unit) {
    func("hello", 123)
}

//使用
fun test02() {
    val func: (String, Int) -> Unit = { str, num -> println("str:$str,num:$num") }
    method(){str, num -> println("str:$str,num:$num")}
}
```
### （二）内联函数

#### 	inline

​		引入原因
​			lambda表达式，在底层被转换为匿名类的实现方式，每次调用一次都会创建一个新的匿名类实例，产生了内存和性能消耗
​		解决
​			使用内联函数，自动**替换**到调用的地方

#### 	noinline

​		多个lambda表达式，某个不内联
​			例如： inline  fun method(block:()->unit, **noinline**  block2:()->Unit){  ... }

#### 	crossinline

​		保证内联函数中不会使用return
​	
​		

## 四、泛型

**java的泛型 相通的；**

### （一） 开发权限in、out

-  **Out**：只能获取，不能修改。out 能够获取: 等价于 ? extends Person 
  
  - **协变**：如果你想要用泛型的子类型对象代替泛型的父类型对象，那么你可以通过在泛型类型前面加上前缀out实现
- **in**：不能获取，只能修改。in 能够获取: 等价于 ? super Student
  - 逆变

  **Worker Student的父类是Person**

```kotlin

fun main(args: Array<String>) {
    val person = Person()
    val student = Student()
    val worker = Worker()
    //只能获取，不能修改。out 能够获取: 等价于 ? extends Person
    var list: MutableList<out Person> = ArrayList<Student>()
    //不能获取，只能修改。in 能够获取: 等价于 ? super Student
    val list2: MutableList<in Student> = ArrayList<Person>()

}
```

```java
    private Person person = new Person();
    private Student student = new Student();
    private Worker worker = new Worker();

    void test() {
        //? extends Person 只能获取，不能修改
        List<? extends Person> list = new ArrayList<Student>();
    //  list.add(student); //不能修改
        Person person = list.get(0) ;//能获取
    }

    void test2() {
	//  ? extends Person 不能获取，能修改
        List<? super Student> list = new ArrayList<Person>();
        list.add(student); //只能修改
//    Person person = list.get(0);      //不能获取
    }
```

（一） 对于整个类的声明处，"放行权限"的控制（in/out）, 但java做不到

```kotlin
class TestKt2<out T> {
    //只能获取
    fun getData(): T? = null
    //不能修改
//    fun setData(d: T) {
//
//    }
}
```

### （二） 通配符 java是? ，而 Kotlin是 *

​	因为kotlin中，？主要用于检查机制



## 五、设计模式

git代码样例：https://github.com/dbacinski/Design-Patterns-In-Kotlin

https://juejin.cn/post/6844903662922235918

21个优秀的学习资源Kotlin

https://www.jianshu.com/p/dbfa950cf8fd

https://android.jlelse.eu/learn-kotlin-while-developing-an-android-app-introduction-567e21ff9664

### （一）创建型模式

#### 1 静态工厂

```kotlin
package desigemodel.factory
interface IComputer {
    val cpu: String
}
enum class ComputerType {
    PC, Server
}
class PC(override val cpu: String = "Core") : IComputer
class Server(override val cpu: String = "Xeon") : IComputer
class ComputerFactory0 {
    fun produce(type: ComputerType): IComputer {
        return when (type) {
            ComputerType.PC -> PC()
            ComputerType.Server -> Server()
        }
    }
}
```
利用Kotlin的特性的几种简化

```kotlin
fun main(args: Array<String>) {
    //简化 1：普通的静态工厂方法
    val comp0 = ComputerFactory0().produce(ComputerType.PC)
    println(comp0.cpu + " 工厂方法：")

    //简化 2：省掉()
    val comp = ComputerFactory.produce(ComputerType.PC)
    println(comp.cpu + " 用单例代替工厂类：comp.cpu")

    //简化 3：省略produce
    val comp2 = ComputerFactory2(ComputerType.PC)
    println(comp2.cpu)

    //简化4：我们是否可以直接通过Computer()而不是ComputerFactory()来创建一个实例呢？
    val comp3 = IComputer2(ComputerType.PC)
    println(comp3.cpu + "")
//    val comp4 = IComputer2.Factory(ComputerType.PC)
//    println(comp4.cpu + "")

    //简化5： 需求：Computer是第三方库无法修改，但我们想给Computer增加一种功能。通过CPU型号来判断电脑类型
    val com = IComputer2.formCpu("Core")
    println(com)
}
```
怎么简化
```kotlin
//1.用单例代替工厂类
object ComputerFactory {
    fun produce(type: ComputerType): IComputer {
        return when (type) {
            ComputerType.PC -> PC()
            ComputerType.Server -> Server()
        }
    }
}

//简化：通过operator操作符重载invoke方法，代替produce
object ComputerFactory2 {
    operator fun invoke(type: ComputerType): IComputer {
        return when (type) {
            ComputerType.PC -> PC()
            ComputerType.Server -> Server()
        }
    }
}

/**-----------------------------------------------------------------------------**/
//2.伴生对象创建静态工厂方法
class PC2(override val cpu: String = "Core") : IComputer2
class Server2(override val cpu: String = "Xeon") : IComputer2
interface IComputer2 {
    val cpu: String

    companion object {
        operator fun invoke(type: ComputerType): IComputer2 {
            return when (type) {
                ComputerType.PC -> PC2()
                ComputerType.Server -> Server2()
            }
        }
    }

    //我们可以用Factory来命名Computer的伴生对象
//    companion object Factory{
//        operator fun invoke(type: ComputerType): IComputer2 {
//            return when (type) {
//                ComputerType.PC -> PC2()
//                ComputerType.Server -> Server2()
//            }
//        }
//    }
}

/**---------------------3.扩展伴生对象方法-------------------------------------------------------**/
fun IComputer2.Companion.formCpu(cpu: String): ComputerType? = when (cpu) {
    "Core" -> ComputerType.PC
    "Xeom" -> ComputerType.Server
    else -> null
}
```

#### 2 抽象工厂

定义：为创建一组相关或相互依赖的对象提供一个接口，而且无须指定它们的具体类。
接上面场景，再引入品牌商：Dell、Asus、Acer

```kotlin

fun main(args: Array<String>) {

    //简化0： 抽象工厂
    val dellFactory = AbstractFactory(DellFactory())
    val dell = dellFactory.produce()
    println(dell)

    //简化1：当你每次创建具体的工厂类时，都需要传入一个具体的工厂类对象作为参数进行构造，这个在语法上显然不是很优雅
    val dellFactory2 = AbstractFactory<Dell>()
    val dell2 = dellFactory2.produce()
    println(dell2)
}
```

```kotlin
interface IComputerB {
    val cpu: String
    val brand: String
}

class Dell(override val cpu: String = "Core", override val brand: String = "dell") : IComputerB
class Asus(override val cpu: String = "Core", override val brand: String = "Asus") : IComputerB
class Acer(override val cpu: String = "Core", override val brand: String = "Acer") : IComputerB

abstract class AbstractFactory {
    abstract fun produce(): IComputerB
    
    companion object {
        operator fun invoke(factory: AbstractFactory): AbstractFactory {
            return factory
        }
    }
}
class DellFactory : AbstractFactory() {
    override fun produce() = Dell()
}
class AsusFactory : AbstractFactory() {
    override fun produce() = Asus()
}
class AcerFactory : AbstractFactory() {
    override fun produce() = Acer()
}
```

怎么做

```kotlin
abstract class AbstractFactory {
    abstract fun produce(): IComputerB

//    companion object {
//        operator fun invoke(factory: AbstractFactory): AbstractFactory {
//            return factory
//        }
//    }

    companion object {
        // reified关键字，使用具体化参数类型的语法特性
        inline operator fun <reified T : IComputerB> invoke(): AbstractFactory =
            when (T::class) {
                Dell::class -> DellFactory()
                Asus::class -> AsusFactory()
                Acer::class -> AcerFactory()
                else -> throw IllegalArgumentException()
            }
    }
}
```

#### 3 构建者模式

**总的来说**，在Kotlin中我们应该尽量避免使用构建者模式，因为Kotlin支持具名的可选参数，这让我们可以在构造一个具有多个可选参数类的场景中。

```kotlin
fun main(args: Array<String>) {
    // 构建者模式
    val robot = Robot.Builder("007")
        .setBattery("R6")
        .setHeight(100)
        .setWeight(80)
        .build()

    // 简化1：
    val robot1 = Robot2(code = "007")
    val robot2 = Robot2(code = "007", battery = "R6")

    //简化2：Battery should be determined when setting weight
    val robot23 = Robot2(code = "007", weight = 100)

}
```

使用kotlin实现java中的构建者模式

```kotlin
class Robot private constructor(val code: String, val battery: String?, val height: Int?, val weight: Int?) {

    class Builder(val code: String) {
        private var battery: String? = null
        private var height: Int? = null
        private var weight: Int? = null

        fun setBattery(battery: String?): Builder {
            this.battery = battery
            return this
        }

        fun setHeight(height: Int?): Builder {
            this.height = height
            return this
        }

        fun setWeight(weight: Int?): Builder {
            this.weight = weight
            return this
        }

        fun build(): Robot {
            if (weight != null && battery == null) {
                throw IllegalArgumentException("Battery should be determined when setting weight")
            }
            return Robot(code, battery, height, weight)
        }
    }
}
```

怎么简化

```kotlin
/*******************2．具名的可选参数***********************/
/*******************3．require方法对参数进行约束***********************/
class Robot2(
    val code: String,
    val battery: String? = null,
    val height: Int? = null,
    val weight: Int? = null
) {
    init {
        //3．require方法对参数进行约束，在创建Robot对象时有不符合require条件的行为，就会导致抛出异常
        require(weight != null && battery == null) {
            IllegalArgumentException("Battery should be determined when setting weight")
        }
    }
}
```
#### 4 单例模式

##### 双重校验锁式

```kotlin
//双重校验锁式（无参数）
class SingletonDemo private constructor() {
    companion object {
        val instance: SingletonDemo by lazy(mode = LazyThreadSafetyMode.SYNCHRONIZED) {
            SingletonDemo()
        }
    }
}

//双重校验锁式（带参数）
class SingletonDemo2 private constructor(private val property: Int) {
    companion object {
        private var instance: SingletonDemo2? = null
        fun getInstance(property: Int) = instance ?: synchronized(this) {
            instance ?: SingletonDemo2(property).also { instance = it }
        }
    }
}
```

##### 静态内部类-单例

```kotlin
//静态内部类-单例
class SingletonDemo3 private constructor() {
    companion object {
        val instance = SingletonHolder.holder
    }

    private object SingletonHolder {
        val holder = SingletonDemo3()
    }
}
```

### （二）行为型模式

#### 1 观察者模式

```kotlin
fun main(args: Array<String>) {

    //简化0： 观察者模式
    val su = StockUpdate()
    val sd = StockDisplay()
    su.observers.add(sd)
    su.setStockChanged(100)


    //扩展1：使用Delegates.observable()的方案更加灵活。提供3个参数，依次代表委托属性的元数据KProperty对象、旧值以及新值
    val su1 = StockUpdate2()
    val sd1 = StockShow()
    su1.listeners.add(sd1)
    su1.price = 100
    su1.price = 200

    //扩展2：Delegates.vetoable.在被赋新值生效之前提前进行截获，然后判断是否接受它。
    var value: Int by Delegates.vetoable(100) { prop, old, new ->
        new > 0
    }
    value = -1
    println(value)
}
```

用Kotlin 写 java的观察者模式

```kotlin
// 发布者：publisher
class StockUpdate : Observable() {
    val observers = mutableSetOf<Observer>()

    fun setStockChanged(price: Int) {
        this.observers.forEach {
            it.update(this, price)
        }
    }
}

// 订阅者: observer
class StockDisplay : Observer {
    override fun update(o: Observable?, price: Any?) {
        if (o is StockUpdate) {
            println("The lastest stock price is $price.")
        }
    }
}
```
利用kotlin的委托，实现观察者模式

```kotlin
//扩展1： Kotlin的标准库额外引入了可被观察的委托属性，也可以利用它来实现同样的场景。
interface StockUpdateListener {
    fun onRise(price: Int)
    fun onFall(price: Int)
}

class StockShow : StockUpdateListener {
    override fun onRise(price: Int) {
        println("The last stock place  has risen to $price")
    }

    override fun onFall(price: Int) {
        println("The last stock place  has fell to $price")
    }
}

class StockUpdate2 {

    var listeners = mutableSetOf<StockUpdateListener>()
    var price: Int by Delegates.observable(100) { _, old, new ->
        listeners.forEach {
            if (new > old) it.onRise(price) else it.onFall(price)
        }
    }
}
```

#### 2  策略模式

策略模式：将不同的行为策略（Strategy）进行独立封装，与类在逻辑上解耦

```kotlin
fun main(args: Array<String>) {

    //简化0：策略模式
    val weekendShaw = Swimmer(BreastStroke())
    weekendShaw.swim()
    val weekdaysShaw = Swimmer(BackStroke())
    weekdaysShaw.swim()

    //简化1：高阶函数抽象算法
    val freestyleShaw = Swimmer2(::freestyle2) //函数引用的语法:双冒号操作符:表示把一个方法当做一个参数,传递到另一个方法中进行使用,通俗的来讲就是引用一个方法
    freestyleShaw.swim()
}
```

```kotlin
interface SwimStrategy {
    fun swim()
}

//蛙泳
class BreastStroke : SwimStrategy {
    override fun swim() {
        println("I am BreastStroke...")
    }
}

class BackStroke : SwimStrategy {
    override fun swim() {
        println("I am BackStroke...")
    }
}

class Freestyle : SwimStrategy {
    override fun swim() {
        println("I am Freestyle...")
    }
}

class Swimmer(val strategy: SwimStrategy) {
    fun swim() {
        strategy.swim()
    }
}
```



```kotlin
/*********************高阶函数抽象算法*********************/
class Swimmer2(val swimming: () -> Unit) {
    fun swim() {
        swimming()
    }
}

fun freestyle2() {
    println("I am Freestyle...")
}
```



#### 3  模板方法模式

模板方法模式：**高阶函数代替继承**

```kotlin
fun main(args: Array<String>) {

    //模板方法
    val pss = PullSocialSecurity()
    pss.execute()

    val afcc = ApplyForCitizenCard()
    afcc.execute()

    //简化：模板方法
    CivicCenterTask2().execute(::askForHelp2)

}
```

```kotlin
bstract class CivicCenterTask {
    fun execute() {
        lineUp()
        askForHelp()
        evaluate()
    }

    private fun lineUp() {
        println("line up to take a number")
    }

    private fun evaluate() {
        println("evaluation service attitude")
    }

    abstract fun askForHelp()
}

class PullSocialSecurity : CivicCenterTask() {
    override fun askForHelp() {
        println("ask for pulling the social security")
    }
}

class ApplyForCitizenCard : CivicCenterTask() {
    override fun askForHelp() {
        println("apply for a citizen card")
    }

}
```

高阶函数简化。**几乎不存在模板方法啦！**

```kotlin
/*****************高阶函数简化模板方法***************/
class CivicCenterTask2 {
    fun execute(askForHelp: () -> Unit) {
        lineUp()
        askForHelp()
        evaluate()
    }

    private fun lineUp() {
        println("line up to take a number")
    }

    private fun evaluate() {
        println("evaluation service attitude")
    }
}

fun askForHelp2() {
    println("askForHelp2......")
}
```

#### 4 迭代器模式

这种模式不常用，主要了解一下kotlin扩展函数的功能

```kotlin
/**
 * 迭代器模式-运算符重载
 * 迭代器模式，它的核心作用就是将遍历和实现分离开来，在遍历的同时不需要暴露对象的内部表示。
 */
data class Book(val name: String)

//方案1：实现Iterator接口
class Bookcase(val books: List<Book>) : Iterator<Book> {

    private val iterator: Iterator<Book> = books.iterator()

    override fun hasNext() = this.iterator.hasNext()
    override fun next() = this.iterator.next()
}

fun main(args: Array<String>) {
    val bookcase = Bookcase1(
        listOf(Book("Dive into Kotlin"), Book("Thinking in java"))
    )
//    while (bookcase.hasNext()) {
//        println("The book name is ${bookcase.next().name}")
//    }
    for (book in bookcase) {
        println("The book name is ${book.name}")
    }

}
```

```kotlin
//方案2：通过operater关键字重载Bookcase 的 iterator方法
class Bookcase1(val books: List<Book>) {
    operator fun iterator(): Iterator<Book> = books.iterator()
}

//方案3：扩展函数（Bookcase2是个引入类，我们不能修改它的源码）
class Bookcase2(val books: List<Book>)

operator fun Bookcase2.iterator(): Iterator<Book> = books.iterator()

//方案4: 通过object表达式，实现对迭代逻辑有更多的控制
class Bookcase3(val books: List<Book>)

operator fun Bookcase3.iterator(): Iterator<Book> = object : Iterator<Book> {
    val iterable = books.iterator()
    override fun hasNext() = iterable.hasNext()
    override fun next() = iterable.next()
}
```

#### 5 责任链模式-偏函数

避免请求的发送者和接收者之间的耦合关系，将这个对象连成一条链，并沿着这条链传递该请求，直到有一个对象处理它为止。

偏函数是个数学中的概念，指的是定义域X中可能存在某些值在值域Y中没有对应的值。

infix函数，增加了可读性，让我们的代码更易读懂。
- 只有一个参数
- 在方法前必须加infix关键字
- 必须是成员方法或者扩展方法

```kotlin
fun main(args: Array<String>) {
    val college = College(null)
    val president = President(college)
    val groupLeader = GroupLeader(president)
    groupLeader.handleEvent(ApplyEvent(100, "buy a pen"))
    groupLeader.handleEvent(ApplyEvent(300, "buy a bike"))
    groupLeader.handleEvent(ApplyEvent(1200, "buy a car"))

    //偏函数简化责任链模式
    val applyChain = groupLeader2 orElse president2 orElse college2
    applyChain(ApplyEvent(200, "buy a pen"))
}
```

责任链

```kotlin
import java.lang.IllegalArgumentException

data class ApplyEvent(val money: Int, val title: String)
interface ApplyHandler {
    val successor: ApplyHandler?
    fun handleEvent(event: ApplyEvent)
}

class GroupLeader(override val successor: ApplyHandler?) : ApplyHandler {
    override fun handleEvent(event: ApplyEvent) {
        when {
            event.money <= 100 -> println("Group Leader handled application:${event.title}")
            else -> when (successor) {
                is ApplyHandler -> successor.handleEvent(event)
                else -> println("Group Leader:This Application can not be handle")
            }
        }
    }
}

class President(override val successor: ApplyHandler?) : ApplyHandler {
    override fun handleEvent(event: ApplyEvent) {
        when {
            event.money <= 500 -> println("President handled application:${event.title}")
            else -> when (successor) {
                is ApplyHandler -> successor.handleEvent(event)
                else -> println("President:This Application can not be handle")
            }
        }
    }
}

class College(override val successor: ApplyHandler?) : ApplyHandler {
    override fun handleEvent(event: ApplyEvent) {
        when {
            event.money > 1000 -> println("College:This Application is refused")
            else -> println("College handled application:${event.title}")
        }
    }
}
```

偏函数简化后的责任链

```kotlin
//方案2：实现一个偏函数，并用infix关键字定义中缀函数orElse，让链式调用变得更加直观
val groupLeader2 = {
    val defineAt: (ApplyEvent) -> Boolean = {
        it.money < 200
    }
    val handler: (ApplyEvent) -> Unit = {
        println("GroupLeader2 handled application:${it.title}")
    }
    PartialFunction(defineAt, handler)
}()

val president2 = {
    val defineAt: (ApplyEvent) -> Boolean = {
        it.money <= 500
    }
    val handler: (ApplyEvent) -> Unit = {
        println("president2 handled application:${it.title}")
    }
    PartialFunction(defineAt, handler)
}()

val college2 = {
    val defineAt: (ApplyEvent) -> Boolean = { true }

    val handler: (ApplyEvent) -> Unit = {
        when {
            it.money > 1000 -> println("College2：This application is refused")
            else -> println("College handled application：${it.title}")
        }
    }
    PartialFunction(defineAt, handler)
}()


infix fun <P1, R> PartialFunction<P1, R>.orElse(that: PartialFunction<P1, R>):
        PartialFunction<P1, R> {
    return PartialFunction({ this.isDefinedAt(it) || that.isDefinedAt(it) }) {
        when {
            this.isDefinedAt(it) -> this(it)
            else -> that(it)
        }
    }
}

/**
 * 偏函数类型-虽然Kotlin的标准库并没有支持PartialFunction，然而一些开源库（如funKTionale）已经实现了这个功能
 * （1）声明类对象时需接收两个构造参数，其中definetAt为校验函数，f为处理函数
 * （2）当PartialFunction类对象执行invoke方法时，definetAt会对输出参数p1进行有效性校验
 */
class PartialFunction<in P1, out R>(private val defineAt: (P1) -> Boolean, private val f: (P1) -> R) {
    operator fun invoke(p1: P1): R {
        if (defineAt(p1)) {
            return f(p1)
        } else {
            throw IllegalArgumentException("Value:($p1) isn't supported by this function")
        }
    }

    fun isDefinedAt(p1: P1) = defineAt(p1)
}
```

#### （三）结构型模式

#### 1 装饰者

 用类委托减少样板代码

```kotlin
fun main(args: Array<String>) {
    //装饰类
    val macBookPro = MacBookPro()
    val upgradeMacbookPro = MacBookPro.ProcessorUpgradeMacbookPro(macBookPro)
    println(upgradeMacbookPro.getCost())

    //方案二：通过扩展代替装饰类
    MacBookPro().run {
        startDraw { getDesc() }
        println(getProDate())
    }
}
```

```kotlin
interface MacBook {
    fun getCost(): Int
    fun getDesc(): String
    fun getProDate(): String
}

class MacBookPro : MacBook {
    override fun getCost() = 100

    override fun getDesc() = "mac book pro"

    override fun getProDate() = "Late 2011"

    //方案1：用类委托较少样板代码
    class ProcessorUpgradeMacbookPro(val macBook: MacBook) : MacBook by macBook {
        override fun getCost() = macBook.getCost() + 219
        override fun getDesc() = macBook.getDesc() + ",+1G memory"
    }
}
```

通过扩展 代替装饰类

```kotlin
//方案二：通过扩展代替装饰类
fun MacBookPro.startDraw(decorated: MacBookPro.() -> String) {
    println("++start+++")
    println(this.decorated())
    println("+++end+++")
}
```
