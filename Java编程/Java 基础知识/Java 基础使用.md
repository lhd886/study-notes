# Java 基础使用

## 一、类(class)

### 1.  继承（extends）

#### (1) 使用格式

```java
class A extends B{}
// A:子类、派生类、subclass
// B:父类、超类、基类、superclass
```

#### (2)  java继承性的规定

- 一个类可以被多个子类继承
- Java中类的单继承性：一个类只能有一个父类
- 子父类是相对的概念。
- 子类直接继承的父类，称为：直接父类。间接继承的父类称为：间接父类
- 子类继承父类以后，就获取了直接父类以及所有间接父类中声明的属性和方法
- **所有的java类（除java.lang.Object类之外）都直接或间接的继承于java.lang.Object类**

### 2. 方法的重写(override)

#### (1) 重写

- 子类继承父类以后，可以对父类中同名同参数的方法，进行覆盖操作

#### (2) 重写的规定

````java
方法的声明： 权限修饰符  返回值类型  方法名(形参列表) throws 异常的类型{
 					//方法体
  					}
// 约定俗称：子类中的叫重写的方法，父类中的叫被重写的方法
````

- 子类重写的方法的方法名和形参列表与父类被重写的方法的方法名和形参列表相同
- 子类重写的方法的权限修饰符不小于父类被重写的方法的权限修饰符

		> **特殊情况**：子类不能重写父类中声明为private权限的方法

- 返回值类型

  > a. 父类被重写的方法的返回值类型是A类型，则子类重写的方法的返回值类型可以是A类或A类的子类
  >
  > b. 其他情况返回相同类型

- 子类重写的方法抛出的异常类型不大于父类被重写的方法抛出的异常类型

### 3. super 关键字

- super理解为：父类的

- super可以用来调用：属性、方法、构造器

- super的使用：调用属性和方法

  >>a. 我们可以在子类的方法或构造器中。通过使用"super.属性"或"super.方法"的方式，显式的调用父类中声明的属性或方法
  >
  >>b. 特殊情况：当子类和父类中定义了同名的属性时，我们要想在子类中调用父类中声明的属性，则必须显式的使用"super.属性"的方式，表明调用的是父类中声明的属性。
  >
  >>c. 特殊情况：当子类重写了父类中的方法以后，我们想在子类的方法中调用父类中被重写的方法时，则必须显式的使用"super.方法"的方式，表明调用的是父类中被重写的方法。

- super调用构造器

  > a. 我们可以在子类的构造器中显式的使用"super(形参列表)"的方式，调用父类中声明的指定的构造器
  >
  > 
  >
  > b. "super(形参列表)"的使用，必须声明在子类构造器的首行！
  >
  > 
  >
  > c. 我们在类的构造器中，针对于"this(形参列表)"或"super(形参列表)"只能二选一，不能同时出现
  >
  > 
  >
  > d. 在构造器的首行，没有显式的声明"this(形参列表)"或"super(形参列表)"，则默认调用的是父类中空参的构造器：super()
  >
  > 
  >
  > c. 在类的多个构造器中，至少有一个类的构造器中使用了"super(形参列表)"，调用父类中的构造器

### 4. 多态性

1. 多态性：对象的多态性：父类的引用指向子类的对象（或子类的对象赋给父类的引用）

2. 多态的使用:

   - 有了对象的多态性以后，我们在编译期，只能调用父类中声明的方法，但在运行期，我们实际执行的是子类重写父类的方法

   ```java
   /对象的多态性：父类的引用指向子类的对象
   		Person p2 = new Man();
   //		Person p3 = new Woman();
   		//多态的使用：当调用子父类同名同参数的方法时，实际执行的是子类重写父类的方法 ---虚拟方法调用
   		p2.eat();
   		p2.walk();
   		
   //		p2.earnMoney();
   ```

   - 总结：编译，看左边；运行，看右边。

	3. 多态性的使用前提: ① 类的继承关系  ② 方法的重写
	3. 对象的多态性，只适用于方法，不适用于属性（编译和运行都看左边）

### 5. abstract 关键字

1. abstract (抽象的): 可以用来修饰的结构：类、方法

   ```java
   abstract class A{
       //抽象方法
   	public abstract void aFunction();
   }
   ```

2. abstract修饰类：抽象类

   > 1.  **此类不能实例化**
   >
   > 2.  抽象类中一定有构造器，便于子类实例化时调用（涉及：子类对象实例化的全过程）
   >
   > 3.  开发中，都会提供抽象类的子类，让子类对象实例化，完成相关的操作

3. abstract修饰方法：抽象方法

   > 1.  抽象方法只有方法的声明，没有方法体
   >
   > 2.  包含抽象方法的类，一定是一个抽象类。反之，抽象类中可以没有抽象方法的。
   >
   > 3.  若子类重写了父类中的所有的抽象方法后，此子类方可实例化
   >
   > 	若子类没有重写父类中的所有的抽象方法，则此子类也是一个抽象类，需要使用abstract修饰

4. abstract使用上的**注意点**

   > 1. abstract不能用来修饰：属性、构造器等结构
   >
   > 2. abstract不能用来修饰私有方法、静态方法、final的方法、final的类

5. 抽象类的匿名

   ```java
   public static void main(String[] args) {
   		
       	//1. 匿名对象
   		method(new Student());
   		
       	//2. 非匿名的类非匿名的对象
   		Worker worker = new Worker();
   		method1(worker);
   		
       	//3. 非匿名的类匿名的对象
   		method1(new Worker());
   	
   		
   		//4. 创建了一匿名子类的对象：
   		Person p = new Person(){
   
   			@Override
   			public void eat() {
   				System.out.println("吃东西");
   			}
   
   			@Override
   			public void breath() {
   				System.out.println("好好呼吸");
   			}
   			
   		};
   		method1(p);
   		
   		//5. 创建匿名子类的匿名对象
   		method1(new Person(){
   			@Override
   			public void eat() {
   				System.out.println("吃好吃东西");
   			}
   
   			@Override
   			public void breath() {
   				System.out.println("好好呼吸新鲜空气");
   			}
   		});
   	}
   ```

   

## 二、接口(interface)

### 1. 使用格式

```java
// 创建接口
interface B{
    public static final int DMEO=0;
    
    //抽象方法
	public abstract void FUN1();
    
    //省略了public abstract
	void FUN2();
}
// 类使用接口
class A extends R implements B,C,D{
    @Override
	public void FUN1() {
		System.out.println("FUN1");
	}

	@Override
	public void FUN2() {
		System.out.println("FUN2");
	}
}

// 接口使用接口
interface CC extends AA,BB{
	
}
```

### 2. 定义接口成员

- **全局常量**：public static final的.但是书写时，可以省略不写

- 抽象方法：public abstract的

- JDK8: 还可以定义静态方法、默认方法

  ```java
  public interface CompareA {
  	
  	//静态方法
  	public static void method1(){
  		System.out.println("CompareA:北京");
  	}
  	//默认方法
  	public default void method2(){
  		System.out.println("CompareA：上海");
  	}
  	
  	default void method3(){
  		System.out.println("CompareA：上海");
  	}
  }
  ```

  >知识点1：接口中定义的静态方法，只能通过接口来调用。
  >
  >
  >
  >知识点2：通过实现类的对象，可以调用接口中的默认方法。
  >
  >如果实现类重写了接口中的默认方法，调用时，仍然调用的是重写以后的方法
  >
  >
  >
  >知识点3：如果子类(或实现类)继承的父类和实现的接口中声明了同名同参数的默认方法，那么子类在没有重写此方法的情况下，默认调用的是父类中的同名同参数的方法。-->类优先原则
  >
  >
  >
  >知识点4：如果实现类实现了多个接口，而这多个接口中定义了同名同参数的默认方法，那么在实现类没有重写此方法的情况下，报错。-->接口冲突。
  >
  >这就需要我们必须在实现类中重写此方法

  

- **注意**：接口中不能定义构造器的！意味着接口**不可以实例化**



## 三、内部类(InnerClass)

#### (1) 基本说明

1. Java中允许将一个类A声明在另一个类B中，则类A就是内部类，类B称为外部类

2. 内部类的分类：成员内部类（静态、非静态）  vs 局部内部类(方法内、代码块内、构造器内)

3. 成员内部类:

   一方面，作为外部类的成员

   > a. 调用外部类的结构
   >
   > b. 可以被static修饰
   >
   > c. 可以被4种不同的权限修饰

   另一方面，作为一个类：

   > a. 类内可以定义属性、方法、构造器等
   >
   > b. 可以被final修饰，表示此类不能被继承。言外之意，不使用final，就可以被继承
   >
   > c. 可以被abstract修饰

#### (2) 内部类的声明

##### a. 在类中声明

```java
public MainClass(){
	//局部非静态内部类
	class InnreClass{
			public void method(){
                // 调用外部类的非静态属性
                MainClass.this.非静态方法名();
            }
	}
    
    //局部静态内部类
    static class StaticInnerClass{
        	public void method(){
                // 调用外部类的非静态属性
               	外部非静态方法名();
            }
    }
}

//创建非静态InnreClass实例
MainClass.InnreClass innreClass = new MainClass.InnreClass();

//创建静态StaticInnerClass实例
MainClass mainClass = new MainClass();
MainClass.StaticInnerClass staticInnerClass = MainClass.new StaticInnerClass();
```

##### b. 在方法中声明

```java
//开发中很少见
public void method(){
	//局部内部类
	class InnreClass{
			
	}
}

```

```java
//返回一个实现了Comparable接口的类的对象
	public Comparable getComparable(){
		
		//创建一个实现了Comparable接口的类:局部内部类
		//方式一：
//		class MyComparable implements Comparable{
//
//			@Override
//			public int compareTo(Object o) {
//				return 0;
//			}
//			
//		}
//		
//		return new MyComparable();
		
		//方式二：
		return new Comparable(){

			@Override
			public int compareTo(Object o) {
				return 0;
			}
			
		};
		
 }
```



##### (3) 在代码块中声明

```java
{
	//局部内部类
	class InnreClass{
		
	}
}
```



## 四、异常处理(Exception)

### 1. 异常体系结构

> java.lang.Throwable
>
>  * |-----java.lang.Error:一般不编写针对性的代码进行处理。
>  * |-----java.lang.Exception:可以进行异常的处理
>    * |------编译时异常(checked)
>      * |-----IOException
>        * |-----FileNotFoundException
>    * |-----ClassNotFoundException
>      * |------运行时异常(unchecked,RuntimeException)
>      * |-----NullPointerException
>      * |-----ArrayIndexOutOfBoundsException
>      * |-----ClassCastException
>      * |-----NumberFormatException
>      * |-----InputMismatchException
>      * |-----ArithmeticException

### 2. 异常的处理

#### (1). 抓抛模型

#### (2). try-catch-finally的使用

```java
try{
  		//可能出现异常的代码
  
  }catch(异常类型1 变量名1){
  		//处理异常的方式1
  }catch(异常类型2 变量名2){
  		//处理异常的方式2
  }catch(异常类型3 变量名3){
  		//处理异常的方式3
  }
  ....
  finally{
  		//一定会执行的代码
  }
```

> - finally是可选的
> - 使用try将可能出现异常代码包装起来，在执行过程中，一旦出现异常，就会生成一个对应异常类的对象，根据此对象的类型，去catch中进行匹配
> - 一旦try中的异常对象匹配到某一个catch时，就进入catch中进行异常的处理。一旦处理完成，就跳出当前的try-catch结构（在没有写finally的情况）。继续执行其后的代码
> - catch中的异常类型如果没有子父类关系，则谁声明在上，谁声明在下无所谓。catch中的异常类型如果满足子父类关系，则要求子类一定声明在父类的上面。否则，报错
> - 常用的异常对象处理的方式： ① String  getMessage()    ② printStackTrace()
> - 在try结构中声明的变量，再出了try结构以后，就不能再被调用
> -  try-catch-finally结构可以嵌套
>   - 体会1：使用try-catch-finally处理编译时异常，是得程序在编译时就不再报错，但是运行时仍可能报错。 相当于我们使用try-catch-finally将一个编译时可能出现的异常，延迟到运行时出现。
>   - 体会2：开发中，由于运行时异常比较常见，所以我们通常就不针对运行时异常编写try-catch-finally了。针对于编译时异常，我们说一定要考虑异常的处理。

#### (3). throws + 异常类型

> - "throws + 异常类型"写在方法的声明处。指明此方法执行时，可能会抛出的异常类型。
>         一旦当方法体执行时，出现异常，仍会在异常代码处生成一个异常类的对象，此对象满足throws后异常
>         类型时，就会被抛出。异常代码后续的代码，就不再执行！
> - 体会：try-catch-finally:真正的将异常给处理掉了。
>            throws的方式只是将异常抛给了方法的调用者。  并没有真正将异常处理掉。  
> - 开发中如何选择使用try-catch-finally 还是使用throws？
>   - 如果父类中被重写的方法没有throws方式处理异常，则子类重写的方法也不能使用throws，意味着如果
>             子类重写的方法中有异常，必须使用try-catch-finally方式处理。
>   - 执行的方法a中，先后又调用了另外的几个方法，这几个方法是递进关系执行的。我们建议这几个方法使用throws
>             的方式进行处理。而执行的方法a可以考虑使用try-catch-finally方式进行处理。

#### (4). finally的使用

> - finally是可选的
> - finally中声明的是一定会被执行的代码。即使catch中又出现异常了，try中有return语句，catch中有return语句等情况。
> - 像数据库连接、输入输出流、网络编程Socket等资源，JVM是不能自动的回收的，我们需要自己手动的进行资源的释放。此时的资源释放，就需要声明在finally中。

#### (5) 手动抛出异常

```java
throw new Exception(msg);//msg错误的提示信息
```

### 3.自定义异常

> **自定义异常类**
>
> 1. 继承于现有的异常结构：RuntimeException 、Exception
> 2. 提供全局常量：serialVersionUID
> 3. 提供重载的构造器

```java
public class MyException extends Exception{
	
	static final long serialVersionUID = -7034897193246939L;
	
	public MyException(){
		
	}
	
	public MyException(String msg){
		super(msg);
	}
}
```



## 五、线程 (Thread)

###  1. 线程基础

#### (1) 线程常用方法

| 方法                  | 功能                                                         |
| --------------------- | ------------------------------------------------------------ |
| start()               | 启动当前线程；调用当前线程的run()                            |
| run()                 | 通常需要重写Thread类中的此方法，将创建的线程要执行的操作声明在此方法中 |
| currentThread()       | 静态方法，**返回**执行当前代码的**线程**                     |
| getName()             | 获取当前线程的名字                                           |
| setName()             | 设置当前线程的名字                                           |
| yield()               | 释放当前cpu的执行权                                          |
| join()                | 在线程a中调用线程b的join(),此时线程a就进入**阻塞**状态，直到线程b完全执行完以后，线程a才结束阻塞状态。 |
| sleep(long millitime) | 让当前线程“睡眠”指定的millitime毫秒。在指定的millitime毫秒时间内，当前线程是阻塞状态。 |
| isAlive()             | 判断当前线程是否存活                                         |
| getPriority()         | 获取线程的优先级                                             |
| setPriority(int p)    | 设置线程的优先级                                             |

#### (2) 线程的优先级

| 名称          | 级别            |
| ------------- | --------------- |
| MAX_PRIORITY  | 10              |
| MIN _PRIORITY | 1               |
| NORM_PRIORITY | 5  (默认优先级) |

> **说明**
>
> 	高优先级的线程要抢占低优先级线程cpu的执行权。但是只是从概率上讲，高优先级的线程高概率的情况下被执行。并不意味着只有当高优先级的线程执行完以后，低优先级的线程才执行。

### 2. 线程创建

#### (1) 匿名创建

```java
public static void main(String[] args) {
     
    new Thread(){
        @Override
        public void run(){//代码方法块}
    }.start();
 }
```

#### (2) 继承Thread类

```java
class MyThread extends Thread{

    @Override
    public void run(){}
    
}

```

```java
public static void main(String[] args) {
	
    // 创建继承了Thread类的MyThread类
    MyThread myThread = new MyThread();
    myThread.start();
  
}
```

#### (3) 实现Runnable接口

```java
class MyThread implements Runnable{

    @Override
    public void run(){}
    
}
```

```java
public static void main(String[] args) {
	
    	//1. 创建实现类的对象
        MyThread myThread = new MyThread();
    
        //2. 将此对象作为参数传递到Thread类的构造器中，创建Thread类的对象
        Thread thread = new Thread(myThread);
        thread.setName("线程1");
    
        //3. 通过Thread类的对象调用start():① 启动线程 ②调用当前线程的run()-->调用了Runnable类型的target的run()
        thread.start();
  
}
```

> **比较创建线程的两种方式**
>
>  * 开发中：优先选择：实现Runnable接口的方式
>
>  * 原因：1. 实现的方式没有类的单继承性的局限性
>
>              2. 实现的方式更适合来处理多个线程有共享数据的情况。
>
> 
>
>  * 联系：public class Thread implements Runnable
>
>  * 相同点：两种方式都需要重写run(),将线程要执行的逻辑声明在run()中。

#### (4) 实现Callable接口

```java

class MyThread implements Callable<Object>{// 可以接受泛型
    
    //实现call方法，将此线程需要执行的操作声明在call()中
     @Override
    public Object call() throws Exception {
        
        // 代码块
        
    }
}

```

```java
public static void main(String[] args) {
    
    // 1.创建Callable接口实现类的对象
    MyThread myThread = new MyThread();
    
    // 2.将此Callable接口实现类的对象作为传递到FutureTask构造器中，创建FutureTask的对象
    FutureTask futureTask = new FutureTask(myThread);
    
    // 3.将FutureTask的对象作为参数传递到Thread类的构造器中，创建Thread对象，并调用start()
    new Thread(futureTask).start();
    
    try {
            // 获取Callable中call方法的返回值
            // get()返回值即为FutureTask构造器参数Callable实现类重写的call()的返回值。
            Object sum = futureTask.get();
        
        } catch (InterruptedException e) {
            e.printStackTrace();
        } catch (ExecutionException e) {
            e.printStackTrace();
        }
}
```

> **说明**
>
> 1. call()可以有返回值的。
> 2. call()可以抛出异常，被外面的操作捕获，获取异常的信息
> 3. Callable是支持泛型的

#### (5) 使用线程池

```java
class MyThread implements Runnable{
    @Override
    public void run() {
		// 代码块
    }
}
My
class MyThread1 implements Runnable{
    @Override
    public void run() {
		// 代码块
    }
}
```

```java
//线程池的使用
public class ThreadPool {

    public static void main(String[] args) {
        //1. 提供指定线程数量的线程池
        ExecutorService service = Executors.newFixedThreadPool(10);
        ThreadPoolExecutor service1 = (ThreadPoolExecutor) service;
        
        //设置线程池的属性
//        System.out.println(service.getClass());
//        service1.setCorePoolSize(15);
//        service1.setKeepAliveTime();


        //2.执行指定的线程的操作。需要提供实现Runnable接口或Callable接口实现类的对象
        service.execute(new MyThread());//适合适用于Runnable
        service.execute(new MyThread1());//适合适用于Runnable

//        service.submit(Callable callable);//适合使用于Callable
        
        //3.关闭连接池
        service.shutdown();
    }

}

```

> **好处**
>
> 1. 提高响应速度（减少了创建新线程的时间）
>
> 2. 降低资源消耗（重复利用线程池中线程，不需要每次都创建）
>
> 3. 便于线程管理
>
>    | 方法            | 功能                                   |
>    | --------------- | -------------------------------------- |
>    | corePoolSize    | 核心池的大小                           |
>    | maximumPoolSize | 最大线程数                             |
>    | keepAliveTime   | 线程没有任务时最多保持多长时间后会终止 |

### 3. 线程同步

#### (1) 同步代码块

```java
   synchronized(同步监视器){
       
      //需要被同步的代码
   }
```

> **说明**
>
> 1.操作共享数据的代码，即为需要被同步的代码。  -->不能包含代码多了，也不能包含代码少了。
>
> 2.共享数据：多个线程共同操作的变量。比如：ticket就是共享数据。
>
> 3.同步监视器，俗称：锁。任何一个类的对象，都可以充当锁。

> **要求**：**多个线程必须要共用同一把锁**。(类**this.getClass()**,对象 **this**)
>
> **补充**：在实现Runnable接口创建多线程的方式中，我们可以考虑使用**this**充当同步监视器。

```java
/*
* 实例
*/
// 线程类
class MyThread implements Runnable{
    @Override
    public void run() {
        while(true){
            // 也可以用this.getClass()，MyThread.class作为锁;
            synchronized(this){
                //同步代码块
            }
        }
    }
}
// 举例
public static void main(String[] args) {
    	//保证对象this的唯一性
     	MyThread myThread = new MyThread();

        Thread t1 = new Thread(myThread);
        Thread t2 = new Thread(myThread);
        Thread t3 = new Thread(myThread);

        t1.setName("myThread1");
        t2.setName("myThread2");
        t3.setName("myThread3");

        t1.start();
        t2.start();
        t3.start();
}

```



#### (2) 同步方法

```java
// 非静态方法
修饰限制符 synchronized 返回值类型 方法名(){ //同步监视器为this
    //同步代码块
}

// 静态方法
修饰限制符 static synchronized 返回值类型 方法名(){ //同步监视器为MyThread.class
    //同步代码块
}
```

> **总结**
>
> 1. 同步方法仍然涉及到同步监视器，只是不需要我们显式的声明。
>
> 2. 非静态的同步方法，同步监视器是：this
>
>    静态的同步方法，同步监视器是：当前类本身

```java
//单例饿汉式 双锁

class Bank{

    private Bank(){}

    private static Bank instance = null;

    public static Bank getInstance(){
        //方式一：效率稍差
//        synchronized (Bank.class) {
//            if(instance == null){
//
//                instance = new Bank();
//            }
//            return instance;
//        }
        //方式二：效率更高
        if(instance == null){ //第一个锁

            synchronized (Bank.class) { //第二个锁 线程安全
                if(instance == null){

                    instance = new Bank();
                }

            }
        }
        return instance;
    }

}
```

#### (3) Lock锁

```java
class MyThread implements Runnable{
    
    private ReentrantLock lock = new new ReentrantLock();
    
    public void run(){
        while(true){
            try{
                // 调用锁定方法lock()
                lock.lock();
                
                //同步代码块
                
            }finally{
                // 调用解锁方法：unlock()
                lock.unlock();
            }
        }
    }
}
```

> **说明**
>
> 1. 面试题：synchronized 与 Lock的异同？
>
>    相同：二者都可以解决线程安全问题
>
>    不同：synchronized机制在执行完相应的同步代码以后，自动的释放同步监视器
>
>    		  Lock需要手动的启动同步（lock()），同时结束同步也需要手动的实现（unlock()）
>
> 2. 优先使用顺序：
>
>    Lock >同步代码块（已经进入了方法体，分配了相应资源) >同步方法（在方法体之外）

### 4. 线程通信

#### (1) 线程通信方法

| 方法        | 功能                                                         |
| ----------- | ------------------------------------------------------------ |
| wait()      | 一旦执行此方法，当前线程就进入阻塞状态，并释放同步监视器。   |
| notify()    | 一旦执行此方法，就会唤醒被wait的一个线程。如果有多个线程被wait，就唤醒优先级高的那个。 |
| notifyAll() | 一旦执行此方法，就会唤醒所有被wait的线程。                   |

> **说明**
>
> 1. wait()，notify()，notifyAll()三个方法必须使用在同步代码块或同步方法中。
> 2. wait()，notify()，notifyAll()三个方法的调用者必须是同步代码块或同步方法中的同步监视器。否则，会出现IllegalMonitorStateException异常
> 3. wait()，notify()，notifyAll()三个方法是定义在java.lang.Object类中。

> **面试题**
>
> 1. 相同点：一旦执行方法，都可以使得当前的线程进入阻塞状态
> 2. 不同点：
>    1. 两个方法声明的位置不同：Thread类中声明sleep() , Object类中声明wait()
>    2. 调用的要求不同：sleep()可以在任何需要的场景下调用。 wait()必须使用在同步代码块或同步方法中
>    3. 关于是否释放同步监视器：如果两个方法都使用在同步代码块或同步方法中，sleep()不会释放锁，wait()会释放锁。

#### (2) 线程通信的使用

```java
cclass Number implements Runnable{
    private int number = 1;
    private Object obj = new Object();
    @Override
    public void run() {

        while(true){

            synchronized (obj) {

                obj.notify();

                if(number <= 100){

                    try {
                        Thread.sleep(10);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }

                    System.out.println(Thread.currentThread().getName() + ":" + number);
                    number++;

                    try {
                        //使得调用如下wait()方法的线程进入阻塞状态
                        obj.wait();
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }

                }else{
                    break;
                }
            }

        }

    }
}
```

#### (3) 生产者消费者问题

```java
/**
 * 线程通信的应用：经典例题：生产者/消费者问题
 */
class Clerk{

    private int productCount = 0;
    //生产产品
    public synchronized void produceProduct() {

        if(productCount < 20){
            productCount++;
            System.out.println(Thread.currentThread().getName() + ":开始生产第" + productCount + "个产品");

            notify();

        }else{
            //等待
            try {
                wait();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }

    }
    //消费产品
    public synchronized void consumeProduct() {
        if(productCount > 0){
            System.out.println(Thread.currentThread().getName() + ":开始消费第" + productCount + "个产品");
            productCount--;

            notify();
        }else{
            //等待
            try {
                wait();
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }

    }
}

class Producer extends Thread{//生产者

    private Clerk clerk;

    public Producer(Clerk clerk) {
        this.clerk = clerk;
    }

    @Override
    public void run() {
        System.out.println(getName() + ":开始生产产品.....");

        while(true){

            try {
                Thread.sleep(10);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }

            clerk.produceProduct();
        }

    }
}

class Consumer extends Thread{//消费者
    private Clerk clerk;

    public Consumer(Clerk clerk) {
        this.clerk = clerk;
    }

    @Override
    public void run() {
        System.out.println(getName() + ":开始消费产品.....");

        while(true){

            try {
                Thread.sleep(20);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }

            clerk.consumeProduct();
        }
    }
}

public class ProductTest {

    public static void main(String[] args) {
        Clerk clerk = new Clerk();

        Producer p1 = new Producer(clerk);
        p1.setName("生产者1");

        Consumer c1 = new Consumer(clerk);
        c1.setName("消费者1");
        Consumer c2 = new Consumer(clerk);
        c2.setName("消费者2");

        p1.start();
        c1.start();
        c2.start();

    }
}

```

## 六、常用类 (common Class)

### 1. String 字符串类

#### (1) String的定义

1. String声明为final的，不可被继承

2. String实现了**Serializable接口**：表示字符串是支持**序列化**的。

   		  实现了**Comparable接口**：表示String可以**比较大小**

3. String内部定义了final char[] value用于存储字符串数据

4. String:代表不可变的字符序列。简称：**不可变性**。

   - 当对字符串重新赋值时，需要重写指定内存区域赋值，不能使用原有的value进行赋值。
   - 当对现有的字符串进行连接操作时，也需要重新指定内存区域赋值，不能使用原有的value进行赋值。
   - 当调用String的replace()方法修改指定字符或字符串时，也需要重新指定内存区域赋值，不能使用原有的value进行赋值。

5. 通过字面量的方式（区别于new）给一个字符串赋值，此时的字符串值声明在字符串常量池中。

6. 字符串常量池中是不会存储相同内容的字符串的。

#### (2) String的实例化

> **实例化方式**
>
> 1. 方式一：通过字面量定义的方式
> 2. 方式二：通过new + 构造器的方式
>
> **面试题**
>
> String s = new String("abc");方式创建对象，在内存中创建了几个对象？
>
> **答**：两个:一个是堆空间中new结构，另一个是char[]对应的常量池中的数据："abc"

```java
// 通过字面量定义的方式创建String
// 此时的s1和s2的数据javaEE声明在方法区中的字符串常量池中。
String s1 = "javaEE";
String s2 = "javaEE"
```

```java
// 通过new + 构造器的方式
// 此时的s3和s4保存的地址值，是数据在堆空间中开辟空间以后对应的地址值。
String s3 = new String("javaEE");
String s4 = new String("javaEE");
```

#### (3) String的拼接

```java
	String s1 = "javaEEhadoop";
    String s2 = "javaEE";
    String s3 = s2 + "hadoop";
    System.out.println(s1 == s3);//false

    final String s4 = "javaEE";//s4:常量
    String s5 = s4 + "hadoop";
    System.out.println(s1 == s5);//true
```

> **结论**
>
> 1. 常量与常量的拼接结果在常量池。且常量池中不会存在相同内容的常量。
> 2. 只要其中有一个是变量，结果就在堆中。
> 3. 如果拼接的结果调用intern()方法，返回值就在常量池中

#### (4) String与其他类型的转换

1. String 与 byte[]之间的转换

   ```java
   //默认字符串 
   
   String strCoding = "StringTest";
   byte[] bytes = str.getBytes();//使用默认的字符集，进行编码。
   
   System.out.println(Arrays.toString(bytes));
   String strDeCode = new String(bytes);//使用默认的字符集，进行解码。
   ```

   ```java
   //gbk字符串
   
   String strGBK = "StringTest";
   byte[] bytes = strGBK.getBytes("gbk");//使用gbk字符集进行编码
   
   System.out.println(Arrays.toString(bytes));
   String strDeCode = new String(bytes,"gbk");//使用gbk解码集解码    
   ```

   > **总结**
   >
   > 1. 编码：String --> byte[]:调用String的getBytes()
   > 2. 解码：byte[] --> String:调用String的构造器
   >
   > **注意**：解码时，要求解码使用的字符集必须与编码时使用的字符集一致，否则会出现乱码。

2. String 与 char[]之间的转换

   ```java
   // String --> char[]
   
   String str = "StringTest";
   
   char[] charArray = str.toCharArray();
   ```

   ```java
   // char[] --> String
   
   char[] charArray = new char[]{'S','t','r','i','n','g'};
   
   String str = new String(charArray);
   ```

   > **总结**
   >
   > - String --> char[]:调用String的toCharArray()
   > - char[] --> String:调用String的构造器

3. String 与基本数据类型、包装类之间的转换。

   ```java
   String strInt = "123";
   
   // String --> Int
   int num = Integer.parseInt(strInt);
   
   // Int --> String
   String str = String.ValueOf(num);
   // String str = num +""; 字面量方式
   ```

#### (5) String的常用方法

| 方法名                                                       | 功能                                                         |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| String replace(char oldChar, char newChar)                   | 返回一个新的字符串，它是通过用 newChar 替换此字符串中出现的所有 oldChar 得到的。 |
| String replace(CharSequence target, CharSequence replacement) | 使用指定的字面值替换序列替换此字符串所有匹配字面值目标序列的子字符串。 |
| String replaceAll(String regex, String replacement)          | 使用给定的 replacement 替换此字符串所有匹配给定的正则表达式的子字符串。 |
| String replaceFirst(String regex, String replacement)        | 使用给定的 replacement 替换此字符串匹配给定的正则表达式的第一个子字符串。 |
| boolean matches(String regex)                                | 告知此字符串是否匹配给定的正则表达式。                       |
| String[] split(String regex)                                 | 根据给定正则表达式的匹配拆分此字符串。                       |
| String[] split(String regex, int limit)                      | 根据匹配给定的正则表达式来拆分此字符串，最多不超过limit个，如果超过了，剩下的全部都放到最后一个元素中 |
| boolean endsWith(String suffix)                              | 测试此字符串是否以指定的后缀结束                             |
| boolean startsWith(String prefix)                            | 测试此字符串是否以指定的前缀开始                             |
| boolean startsWith(String prefix, int toffset)               | 测试此字符串从指定索引开始的子字符串是否以指定前缀开始       |
| boolean contains(CharSequence s)                             | 当且仅当此字符串包含指定的 char 值序列时，返回 true          |
| int indexOf(String str)                                      | 返回指定子字符串在此字符串中第一次出现处的索引,未找到返回-1  |
| int indexOf(String str, int fromIndex)                       | 返回指定子字符串在此字符串中第一次出现处的索引，从指定的索引开始 |
| int lastIndexOf(String str)                                  | 返回指定子字符串在此字符串中最右边出现处的索引,未找到返回-1  |
| int lastIndexOf(String str, int fromIndex)                   | 返回指定子字符串在此字符串中最后一次出现处的索引，从指定的索引开始反向搜索,未找到返回-1 |
| int length()                                                 | 返回字符串的长度： return value.length                       |
| char charAt(int index)                                       | 返回某索引处的字符return value[index]                        |
| boolean isEmpty()                                            | 判断是否是空字符串：return value.length == 0                 |
| String toLowerCase()                                         | 使用默认语言环境，将 String 中的所有字符转换为小写           |
| String toUpperCase()                                         | 使用默认语言环境，将 String 中的所有字符转换为大写           |
| String trim()                                                | 返回字符串的副本，忽略前导空白和尾部空白                     |
| boolean equals(Object obj)                                   | 比较字符串的内容是否相同                                     |
| boolean equalsIgnoreCase(String anotherString)               | 与equals方法类似，忽略大小写                                 |
| String concat(String str)                                    | 将指定字符串连接到此字符串的结尾。 等价于用“+”               |
| int compareTo(String anotherString)                          | 比较两个字符串的大小                                         |
| String substring(int beginIndex)                             | 返回一个新的字符串，它是此字符串的从beginIndex开始截取到最后的一个子字符串。 |
| String substring(int beginIndex, int endIndex)               | 返回一个新字符串，它是此字符串从beginIndex开始截取到endIndex(不包含)的一个子字符串。 |

### 2. StringBuffer和StringBuilder

#### (1) 基本使用

```java
//效率从高到低排列：StringBuilder > StringBuffer > String

StringBuffer buffer = new StringBuffer("");
StringBuilder builder = new StringBuilder("");
```

#### (2) StringBuffer的常用方法

| 方法名                                               | 功能                                                     |
| ---------------------------------------------------- | -------------------------------------------------------- |
| StringBuffer append(xxx)                             | 提供了很多的append()方法，用于进行字符串拼接             |
| StringBuffer delete(int start,int end)               | 删除指定位置的内容                                       |
| StringBuffer replace(int start, int end, String str) | 把[start,end)位置替换为str                               |
| StringBuffer insert(int offset, xxx)                 | 在指定位置插入xxx                                        |
| StringBuffer reverse()                               | 当前字符序列逆转                                         |
| public String substring(int start,int end)           | 返回一个从start开始到end索引结束的左闭右开区间的子字符串 |

> **总结**
>
> 		增：append(xxx)
> 	 删：delete(int start,int end)
> 	 改：setCharAt(int n ,char ch) / replace(int start, int end, String str)
> 	 查：charAt(int n )
> 	 插：insert(int offset, xxx)
> 	 长度：length();
> 	 遍历：for() + charAt() / toString()

#### (3) 三者异同

> **String、StringBuffer、StringBuilder三者的异同**
>
> - String:不可变的字符序列；底层使用char[]存储
> - StringBuffer:可变的字符序列；线程安全的，效率低；底层使用char[]存储
> - StringBuilder:可变的字符序列；jdk5.0新增的，线程不安全的，效率高；底层使用char[]存储

```java
// 源码分析

	String str = new String();//char[] value = new char[0];
    String str1 = new String("abc");//char[] value = new char[]{'a','b','c'};

    StringBuffer sb1 = new StringBuffer();//char[] value = new char[16];底层创建了一个长度是16的数组。
    System.out.println(sb1.length());//
    sb1.append('a');//value[0] = 'a';
    sb1.append('b');//value[1] = 'b';

    StringBuffer sb2 = new StringBuffer("abc");//char[] value = new char["abc".length()


// 问题1. System.out.println(sb2.length())
// 问题2. 扩容问题:如果要添加的数据底层数组盛不下了，那就需要扩容底层的数组。

// 默认情况下，扩容为原来容量的2倍 + 2，同时将原有数组中的元素复制到新的数组中。
// 指导意义：开发中建议大家使用：StringBuffer(int capacity) 或 StringBuilder(int capacity)
```

### 3. 时间日期类

#### (1) Date的创建

> **两个构造器的使用**
>
>      构造器一：Date()：创建一个对应当前时间的Date对象
>      构造器二：创建指定毫秒数的Date对象
>
> **两个方法的使用**
>
>      toString():显示当前的年、月、日、时、分、秒
>      getTime():获取当前Date对象对应的毫秒数。（时间戳）

```java
//构造器一：Date()：创建一个对应当前时间的Date对象
Date date1 = new Date();
System.out.println(date1.toString());//Sat Feb 16 16:35:31 GMT+08:00 20XX

//构造器二：创建指定毫秒数的Date对象
Date date2 = new Date(155030620410L);
System.out.println(date2.toString());

//创建java.sql.Date对象
java.sql.Date date3 = new java.sql.Date(35235325345L);
System.out.println(date3);//1971-02-13
```

```java
// 将java.util.Date对象转换为java.sql.Date对象

//情况一：
Date date4 = new java.sql.Date(2343243242323L);
java.sql.Date date5 = (java.sql.Date) date4;

//情况二：
Date date6 = new Date();
java.sql.Date date7 = new java.sql.Date(date6.getTime());
```

```java
// System类中的currentTimeMillis()

long time = System.currentTimeMillis();
//返回当前时间与1970年1月1日0时0分0秒之间以毫秒为单位的时间差。
//称为时间戳
System.out.println(time);
```

#### (2) Date的解析与格式化

> **操作**
>
> 1. 格式化：日期 --->字符串
> 2. 解析：格式化的逆过程，字符串 ---> 日期
> 3. **SimpleDateFormat的使用**：SimpleDateFormat对日期Date类的格式化和解析

- **一般解析、格式化**

```java
// 1.实例化SimpleDateFormat:使用默认的构造器
SimpleDateFormat sdf = new SimpleDateFormat();

// 2.格式化：日期 --->字符串
Date date = new Date();
String format = sdf.format(date);

// 3.解析：字符串 ---> 日期
String str = "19-12-18 上午11:43";
Date date1 = sdf.parse(str);
```

- 按照**指定的方式**格式化和解析：调用带参的构造器

```java
// SimpleDateFormat sdf = new SimpleDateFormat("yyyyy.MMMMM.dd GGG hh:mm aaa");
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd hh:mm:ss");

// 格式化
String format1 = sdf.format(date);
System.out.println(format1);//2019-02-18 11:48:27

// 解析:要求字符串必须是符合SimpleDateFormat识别的格式(通过构造器参数体现),
// 否则，抛异常
Date date2 = sdf1.parse("2020-02-18 11:48:27");
System.out.println(date2);
```

#### (3) Calendar日历类

- 实例化

```java
//方式一：创建其子类（GregorianCalendar）的对象
//方式二：调用其静态方法getInstance()

Calendar calendar = Calendar.getInstance();
```

- 常用方法

```java
// get()
int days = calendar.get(Calendar.DAY_OF_MONTH);
System.out.println(days);
System.out.println(calendar.get(Calendar.DAY_OF_YEAR));


// set() calendar可变性
calendar.set(Calendar.DAY_OF_MONTH,22);
days = calendar.get(Calendar.DAY_OF_MONTH);
System.out.println(days);

//add()
calendar.add(Calendar.DAY_OF_MONTH,-3);
days = calendar.get(Calendar.DAY_OF_MONTH);
System.out.println(days);

```

- Date 与 日历类的转换

```java
//getTime():日历类---> Date
Date date = calendar.getTime();
System.out.println(date);

//setTime():Date ---> 日历类
Date date1 = new Date();
calendar.setTime(date1);
days = calendar.get(Calendar.DAY_OF_MONTH);
System.out.println(days);
```

#### (4) LocalDateTime(JDK8)

- 获取当前的日期、时间、日期+时间

```java
// now()
LocalDate localDate = LocalDate.now();
LocalTime localTime = LocalTime.now();
LocalDateTime localDateTime = LocalDateTime.now();
```

- 设置指定的年、月、日、时、分、秒。没有偏移量

```java
// of()
LocalDateTime localDateTime = LocalDateTime.of(2020, 10, 6, 13, 23, 43);
```

- 设置相关的属性

```java
// withXxx() 体现不可变性
LocalDate localDate = localDate.withDayOfMonth(22);
System.out.println(localDate);

LocalDateTime localDateTime = localDateTime.withHour(4);
System.out.println(localDateTime);
```

- 不可变性

```java
LocalDateTime localDateTime1 = localDateTime.plusMonths(3);

LocalDateTime localDateTime2 = localDateTime.minusDays(6);
```

#### (5) Instant(标准时间 JDK8)

```java
// now():获取本初子午线对应的标准时间
Instant instant = Instant.now();
System.out.println(instant);//2019-02-18T07:29:41.719Z


// 添加时间的偏移量
OffsetDateTime offsetDateTime = instant.atOffset(ZoneOffset.ofHours(8));
System.out.println(offsetDateTime);//2019-02-18T15:32:50.611+08:00


// toEpochMilli():获取自1970年1月1日0时0分0秒（UTC）开始的毫秒数  ---> Date类的getTime()
long milli = instant.toEpochMilli();
System.out.println(milli);


// ofEpochMilli():通过给定的毫秒数，获取Instant实例  -->Date(long millis)
Instant instant1 = Instant.ofEpochMilli(1550475314878L);
System.out.println(instant1);
```

#### (6) LocalDateTime格式化或解析

- 方式一：预定义的标准格式。如：ISO_LOCAL_DATE_TIME;ISO_LOCAL_DATE;ISO_LOCAL_TIME

```java
DateTimeFormatter formatter = DateTimeFormatter.ISO_LOCAL_DATE_TIME;
//格式化:日期-->字符串
LocalDateTime localDateTime = LocalDateTime.now();
String str = formatter.format(localDateTime);

//解析：字符串 -->日期
TemporalAccessor parse = formatter.parse("2019-02-18T15:42:18.797");
```

- 方式二：本地化相关的格式。

```java
// ofLocalizedDateTime() 
// FormatStyle.LONG / FormatStyle.MEDIUM / FormatStyle.SHORT :适用于LocalDateTime
DateTimeFormatter formatter1 = DateTimeFormatter.ofLocalizedDateTime(FormatStyle.LONG);

//格式化
String str = formatter1.format(localDateTime);

```

```java
// ofLocalizedDate()
// FormatStyle.FULL / FormatStyle.LONG / FormatStyle.MEDIUM / FormatStyle.SHORT
DateTimeFormatter formatter = DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM)

String str = formatter.format(LocalDate.now());//2019-2-18
```

- 方式三：自定义的格式

```java
// ofPattern(“yyyy-MM-dd hh:mm:ss”)
DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd hh:mm:ss");

//格式化
String str = formatter.format(LocalDateTime.now());

// 解析
TemporalAccessor accessor = formatter3.parse("2019-02-18 03:52:09");
```

### 4. 对象比较

#### (1) Comparable接口

> **Comparable接口的使用举例: 自然排序**
>
> 1. 像String、包装类等实现了Comparable接口，重写了compareTo(obj)方法，给出了比较两个对象大小的方式。
>
> 2. 像String、包装类重写compareTo()方法以后，进行了从小到大的排列
>
> 3. **重写compareTo(**obj)的规则：
>
>    如果当前对象this大于形参对象obj，则返回正整数，
>
>    如果当前对象this小于形参对象obj，则返回负整数，
>
>    如果当前对象this等于形参对象obj，则返回零。
>
> 4. 对于自定义类来说，如果需要排序，我们可以让自定义类实现Comparable接口，重写compareTo(obj)方法。在compareTo(obj)方法中指明如何排序

```java
String[] arr = new String[]{"AA","CC","KK","MM","GG","JJ","DD"};
Arrays.sort(arr);

MyClass arr = new MyClass[n];
Arrays.sort(arr);
```

```java
// 泛型比较
class MyClass implements Comparable<MyClass>{
    String name;
    public int compareTo(MyClass o){
        // String类继承了接口comparable接口
        return this.name.compareTo(o.name);
    }
}
```



#### (2) Comparator接口

> **Comparator接口的使用：定制排序**
>
> 1. 背景：
>        当元素的类型没有实现java.lang.Comparable接口而又不方便修改代码，
>        或者实现了java.lang.Comparable接口的排序规则不适合当前的操作，
>        那么可以考虑使用 Comparator 的对象来排序
> 2. 重写compare(Object o1,Object o2)方法，比较o1和o2的大小：
>        如果方法返回正整数，则表示o1大于o2；
>        如果返回0，表示相等；
>        返回负整数，表示o1小于o2。

```java
		Goods[] arr = new Goods[6];
        arr[0] = new Goods("lenovoMouse",34);
        arr[1] = new Goods("dellMouse",43);
        arr[2] = new Goods("xiaomiMouse",12);
        arr[3] = new Goods("huaweiMouse",65);
        arr[4] = new Goods("huaweiMouse",224);
        arr[5] = new Goods("microsoftMouse",43);

        Arrays.sort(arr, new Comparator() {
            //指明商品比较大小的方式:按照产品名称从低到高排序,再按照价格从高到低排序
            @Override
            public int compare(Object o1, Object o2) {
                if(o1 instanceof Goods && o2 instanceof Goods){
                    Goods g1 = (Goods)o1;
                    Goods g2 = (Goods)o2;
                    if(g1.getName().equals(g2.getName())){
                        return -Double.compare(g1.getPrice(),g2.getPrice());
                    }else{
                        return g1.getName().compareTo(g2.getName());
                    }
                }
                throw new RuntimeException("输入的数据类型不一致");
            }
        });

        System.out.println(Arrays.toString(arr));
    }
```



## 七、枚举类 (enum Class) 

> - 枚举类的理解：类的对象只有有限个，确定的。我们称此类为枚举类
> - 当需要定义一组常量时，强烈建议使用枚举类
> - 如果枚举类中只有一个对象，则可以作为单例模式的实现方式。

#### (1) 创建枚举类

> - 定义的对象常量属性为public static final,直接省略了
> - 常量对象直接调用构造器

```java
interface Info{
    void show();
}

//使用enum关键字枚举类
enum Season implements Info{
    //1.提供当前枚举类的对象，多个对象之间用","隔开，末尾对象";"结束
    // 原型：public static final Season SPRING = new Season("春天","春暖花开");
    SPRING("春天","春暖花开"){
        @Override
        public void show() {
            System.out.println("春天在哪里？");
        }
    },
    SUMMER("夏天","夏日炎炎"){
        @Override
        public void show() {
            System.out.println("宁夏");
        }
    },
    AUTUMN("秋天","秋高气爽"){
        @Override
        public void show() {
            System.out.println("秋天不回来");
        }
    },
    WINTER("冬天","冰天雪地"){
        @Override
        public void show() {
            System.out.println("大约在冬季");
        }
    };

    //2.声明Season对象的属性:private final修饰
    private final String seasonName;
    private final String seasonDesc;

    //2.私有化类的构造器,并给对象属性赋值

    private Season1(String seasonName,String seasonDesc){
        this.seasonName = seasonName;
        this.seasonDesc = seasonDesc;
    }

    //4.其他诉求1：获取枚举类对象的属性
    public String getSeasonName() {
        return seasonName;
    }

    public String getSeasonDesc() {
        return seasonDesc;
    }
//    //4.其他诉求1：提供toString()
//
//    @Override
//    public String toString() {
//        return "Season1{" +
//                "seasonName='" + seasonName + '\'' +
//                ", seasonDesc='" + seasonDesc + '\'' +
//                '}';
//    }


//    @Override
//    public void show() {
//        System.out.println("这是一个季节");
//    }
}
```

#### (2) 枚举类常用方法

| 方法名              | 功能                                                         |
| ------------------- | ------------------------------------------------------------ |
| values()            | 返回枚举类型的对象数组。该方法可以很方便地遍历所有的枚举值。 |
| valueOf(String str) | 可以把一个字符串转为对应的枚举类对象。要求字符串必须是枚举类对象的“名字”。如不是，会有运行时异常：IllegalArgumentException。 |
| toString()          | 返回当前枚举类对象常量的名称,重写后返回自己写的函数字符串，否者调用父类直接返回常量名 |

## 八、注解 (Annotation)

#### (1) 注解说明

>- jdk 5.0 新增的功能
>- Annotation 其实就是代码里的特殊标记, 这些标记可以在编译, 类加载, 运行时被读取, 并执行相应的处理。通过使用 Annotation,程序员可以在不改变原有逻辑的情况下, 在源文件中嵌入一些补充信息。
>- 在JavaSE中，注解的使用目的比较简单，例如标记过时的功能，忽略警告等。在JavaEE/Android中注解占据了更重要的角色，例如用来配置应用程序的任何切面，代替JavaEE旧版中所遗留的繁冗代码和XML配置等。

#### (2)  Annocation的使用示例

> 示例一：生成文档相关的注解
>
> 示例二：在编译时进行格式检查(JDK内置的三个基本注解)
>
> 示例三：跟踪代码依赖性，实现替代配置文件功能

| 注解名            | 作用                                                         |
| ----------------- | ------------------------------------------------------------ |
| @Override         | 限定重写父类方法, 该注解只能用于方法                         |
| @Deprecated       | 用于表示所修饰的元素(类, 方法等)已过时。通常是因为所修饰的结构危险或存在更好的选择 |
| @SuppressWarnings | 抑制编译器警告                                               |

#### (3) 自定义注解

> **自定义说明**
>
> - 注解声明为：@interface
> - 内部定义成员，通常使用value表示
> - 可以指定成员的默认值，使用default定义
> - 如果自定义注解没有成员，表明是一个标识作用。
>
> 如果注解有成员，在使用注解时，需要指明成员的值。
>
> 自定义注解必须配上注解的信息处理流程(使用反射)才有意义。
>
> 自定义注解通过都会指明两个元注解：**Retention**、**Target**

> **可重复注解**
>
> - 在MyAnnotation上声明@Repeatable，成员值为MyAnnotations.class
> - MyAnnotation的Target和Retention等元注解与MyAnnotations相同。

> **类型注解**
>
> - **ElementType.TYPE_PARAMETER** 表示该注解能写在类型变量的声明语句中（如：泛型声明）。
> - **ElementType.TYPE_USE** 表示该注解能写在使用类型的任何语句中。

```java
@Inherited
// 可重复注解
@Repeatable(MyAnnotations.class)
@Retention(RetentionPolicy.RUNTIME)
@Target({TYPE, FIELD, METHOD, PARAMETER, CONSTRUCTOR, LOCAL_VARIABLE})
public @interface MyAnnotations {
    MyAnnotation[] value();
}

```

#### (4) 元注解

> 元注解：**对现有的注解进行解释说明的注解**

| 元注解名称 | 功能                                                         |
| ---------- | ------------------------------------------------------------ |
| Retention  | 指定所修饰的 Annotation 的生命周期：SOURCE\CLASS（默认行为）\RUNTIME只有声明为RUNTIME生命周期的注解，才能通过反射获取。 |
| Target     | 用于指定被修饰的 Annotation 能用于修饰哪些程序元素           |
| Documented | 表示所修饰的注解在被javadoc解析时，保留下来。                |
| Inherited  | 被它修饰的 Annotation 将具有继承性。                         |



## 九、集合(Collection)

### 1. 概述

> **数组缺点**
>
> - 一旦初始化以后，其长度就不可修改。
> - 数组中提供的方法非常有限，对于添加、删除、插入数据等操作，非常不便，同时效率不高。
> - 获取数组中实际元素的个数的需求，数组没有现成的属性或方法可用
> - 数组存储数据的特点：有序、可重复。对于无序、不可重复的需求，不能满足。
>

### 2. 单列集合

#### (1) Collection 接口结构

> **接口结构**
>
> |----Collection接口：单列集合，用来存储一个一个的对象
>
> 	|----List接口：存储有序的、可重复的数据。  -->“动态”数组,替换原有的数组
> 			
> 			|----ArrayList：作为List接口的主要实现类；线程不安全的，效率高；底层使用Object[] elementData存储
> 			
> 			|----LinkedList：对于频繁的插入、删除操作，使用此类效率比ArrayList高；底层使用双向链表存储
> 			
> 			|----Vector：作为List接口的古老实现类；线程安全的，效率低；底层使用Object[] elementData存储
>
> 
>
> 	|----Set接口：存储无序的、不可重复的数据   -->高中讲的“集合”
> 			
> 			|----HashSet：作为Set接口的主要实现类；线程不安全的；可以存储null值
> 			
> 					|----LinkHashSet：作为Set接口的主要实现类；线程不安全的；可以存储null值
> 			
> 			|----TreeSet：可以按照添加对象的指定属性，进行排序。

```java
Collection coll = new ArrayList();

// add(Object e):将元素e添加到集合coll中
coll.add(new Date());
coll.add(123);//自动装箱

// size():获取添加的元素的个数
System.out.println(coll.size());

//addAll(Collection coll1):将coll1集合中的元素添加到当前的集合中
Collection coll1 = new ArrayList();
coll1.add(456);
coll1.add("CC");
coll.addAll(coll1);

//clear():清空集合元素
coll.clear();

//isEmpty():判断当前集合是否为空  
System.out.println(coll.isEmpty());
```

#### (2) List 接口

##### a. 常用方法

| 方法名                                     | 功能                                                         |
| ------------------------------------------ | ------------------------------------------------------------ |
| void add(int index, Object ele)            | 在index位置插入ele元素                                       |
| boolean addAll(int index, Collection eles) | 从index位置开始将eles中的所有元素添加进来                    |
| Object get(int index)                      | 获取指定index位置的元素                                      |
| int indexOf(Object obj)                    | 返回obj在集合中首次出现的位置                                |
| int lastIndexOf(Object obj)                | 返回obj在当前集合中末次出现的位置                            |
| Object remove(int index)                   | 移除指定index位置的元素，并返回此元素                        |
| Object remove(Object obj)                  | 移除相同的对象，通过equals判断                               |
| removeAll(Collection coll)                 | **差集**：从当前集合中移除coll1中所有的元素。                |
| Object set(int index, Object ele)          | 设置指定index位置的元素为ele                                 |
| List subList(int fromIndex, int toIndex)   | 返回从fromIndex到toIndex位置的子集合                         |
| contains(Object obj)                       | 判断当前集合中是否包含obj，判断时会调用obj对象所在类的equals()。 |
| containsAll(Collection coll)               | 判断形参coll1中的所有元素是否都存在于当前集合中。            |
| retainAll(Collection coll1)                | **交集**：获取当前集合和coll1集合的交集，并返回给当前集合    |
| equals(Object obj)                         | 要想返回true，需要当前集合和形参集合的元素都相同。           |
| hashCode()                                 | 返回当前对象的**哈希值**                                     |
| toArray()                                  | 集合 --->数组                                                |
| asList()                                   | 数组 --->集合                                                |
| iterator()                                 | 返回Iterator接口的实例，用于遍历集合元素。放在IteratorTest.java中测试 |

```java
// 集合 --->数组：toArray()
Object[] arr = coll.toArray();

// 数组 --->集合:调用Arrays类的静态方法asList()
List<String> list = Arrays.asList(new String[]{"AA", "BB", "CC"});
```



> **总结**
>
> 总结：常用方法
> 增：add(Object obj)
> 删：remove(int index) / remove(Object obj)
> 改：set(int index, Object ele)
> 查：get(int index)
> 插：add(int index, Object ele)
> 长度：size()
> 遍历：① Iterator迭代器方式
>   	 ② 增强for循环
>   	 ③ 普通的循环

##### 	b. ArrayList

```java
// 集合实例化
ArrayList<E> arrayList = new ArrayList<E>();

// 泛型遍历
Iterator<Integer> integerIterator = arrayList.iterator(); 
```



> **源码分析**
>
> - ArrayList list = new ArrayList();//底层Object[] elementData初始化为{}.并没有创建长度为10的数组
> - list.add(123);//第一次调用add()时，底层才创建了长度10的数组，并将数据123添加到elementData[0]
> - 默认情况下，每次扩容为原来的容量的1.5倍，同时需要将原有数组中的数据复制到新的数组中。
> - Vector的源码分析：jdk7和jdk8中通过Vector()构造器创建对象时，底层都创建了长度为10的数组。在扩容方面，默认扩容为原来的数组长度的2倍。

> **小结**
>
> 	jdk7中的ArrayList的对象的创建类似于单例的饿汉式，而jdk8中的ArrayList的对象的创建类似于单例的懒汉式，延迟了数组的创建，节省内存。

##### 	c. LinkedList

> **源码分析**
>
> - LinkedList list = new LinkedList(); 内部声明了Node类型的first和last属性，默认值为null
> - list.add(123);//将123封装到Node中，创建了Node对象。

```java
// LinkedList的双向链表结构体

// 通过内部类定义

private static class Node<E> {
             E item;
             Node<E> next;
             Node<E> prev;

             Node(Node<E> prev, E element, Node<E> next) 			{
             this.item = element;
             this.next = next;
             this.prev = prev;
             }
}
```

##### d. 遍历

```java
ArrayList list = new ArrayList();

// 方式一：Iterator迭代器方式
// 集合对象每次调用iterator()方法都得到一个全新的迭代器对象

Iterator iterator = list.iterator();
while(iterator.hasNext()){
	//next():①指针下移 ②将下移以后集合位置上的元素返回
	System.out.println(iterator.next());
}

//方式二：增强for循环
for(Object obj : list){
	System.out.println(obj);
}

//方式三：普通for循环
for(int i = 0;i < list.size();i++){
	System.out.println(list.get(i));
}
```

#### (3) Set接口

##### (1) HashSet

> **概述**
>
> 1. Set：存储无序的、不可重复的数据
>
>    - 无序性：不等于随机性。存储的数据在底层数组中并非按照数组索引的顺序添加，而是根据数据的哈希值决定的。
>    - 不可重复性：保证添加的元素按照equals()判断时，不能返回true.即：相同的元素只能添加一个。
>
> 2. **添加元素的过程**: 我们向HashSet中添加元素a,首先调用元素a所在类的hashCode()方法，计算元素a的哈希值，此哈希值接着通过某种算法计算出在HashSet底层数组中的存放位置（即为：索引位置），判断数组此位置上是否已经有元素
>
>    - **情况1**: 如果此位置上没有其他元素，则元素a添加成功, 
>
>      如果此位置上有其他元素b(或以链表形式存在的多个元素），则比较元素a与元素b的hash值：
>
>    - **情况2**: 如果hash值不相同，则元素a添加成功。如果hash值相同，进而需要调用元素a所在类的equals()方法：
>
>    - **情况3**: equals()返回true,元素a添加失败,equals()返回false,则元素a添加成功。

> 对于添加成功的情况2和情况3而言：元素a 与已经存在指定索引位置上数据以链表的方式存储。
>   jdk 7 :元素a放到数组中，指向原来的元素。 新元素占据数组位置，旧元素去链表下一节点，**头插法**
>   jdk 8 :原来的元素在数组中，指向元素a  旧元素去链表下一节点，**尾插法**
>   总结：七上八下
>
> HashSet**底层**：数组+链表的结构。

> **要求**
>
> - 向Set(主要指：HashSet、LinkedHashSet)中添加的数据，其所在的类一定要重写hashCode()和equals()
> - 重写的hashCode()和equals()尽可能保持一致性：相等的对象必须具有相等的散列码
> - 重写两个方法的小技巧：对象中用作 equals() 方法比较的 Field，都应该用来计算 hashCode 值。

##### (2) LinkedHashSet

> **概述**
>
> - LinkedHashSet作为HashSet的子类，在添加数据的同时，每个数据还维护了**两个引用**，记录此数据**前一个数据**和**后一个数据**。
> - 优点：对于频繁的遍历操作，LinkedHashSet效率高于HashSet

##### (3) TreeSet

> **概述**
>
> 1. 向TreeSet中添加的数据，要求是**相同类**的对象。
> 2. 两种排序方式：自然排序（实现Comparable接口） 和 定制排序（Comparator）
> 3. 自然排序中，比较两个对象是否相同的标准为：compareTo()返回0.不再是equals().
> 4. 定制排序中，比较两个对象是否相同的标准为：compare()返回0.不再是equals().

```java
// 样例 红黑树区域的比较
Comparator com = new Comparator() {
            //按照年龄从小到大排列
@Override
public int compare(Object o1, Object o2) {
	if(o1 instanceof User && o2 instanceof User){
			User u1 = (User)o1;
			User u2 = (User)o2;
			return Integer.compare(u1.getAge(),u2.getAge());
            }else{
                    throw new RuntimeException("输入的数据类型不匹配");
            }
    }
};
```

### 3. 双列集合

#### (1) Map 接口结构

> **接口结构**
>
> |----Map:双列数据，存储key-value对的数据   ---类似于高中的函数：y = f(x)
>
> 		|----HashMap:作为Map的主要实现类；线程不安全的，效率高；存储null的key和value
> 			
> 					|----LinkedHashMap:保证在遍历map元素时，可以按照添加的顺序实现遍历。
> 			
> 						原因：在原有的HashMap底层结构基础上，添加了一对指针，指向前一个和后一个元素。
> 			
> 						对于频繁的遍历操作，此类执行效率高于HashMap。
> 			
> 			|----TreeMap:保证按照添加的key-value对进行排序，实现排序遍历。此时考虑key的自然排序或定制排序，底层使用红黑树
> 			
> 			|----Hashtable:作为古老的实现类；线程安全的，效率低；不能存储null的key和value
> 			
> 						|----Properties:常用来处理配置文件。key和value都是String类型

> **底层结构**
>
> - 数组+链表  （jdk7及之前）
>
> - 数组+链表+红黑树 （jdk 8）

> **结构的理解**
>
> - Map中的key:无序的、不可重复的，使用Set存储所有的key  ---> key所在的类要重写equals()和hashCode() （以HashMap为例）
> - Map中的value:无序的、可重复的，使用Collection存储所有的value --->value所在的类要重写equals()
> - Map中的entry:无序的、不可重复的，使用Set存储所有的entry
> - 一个键值对：key-value构成了一个Entry对象。

> **底层原理 **
>
> **JDK7**
>
> - **实例化**：底层创建了长度是16的一维数组 Entry[] table
> - **添加数据过程**：map.put(key1,value1)
>   1. 情况一：调用 key1类的hashCode(),进行运算（通常为&预算）得到数组位置，为空添加成功
>   2. 情况二：**数组位置已经被占据**，比较key1和已经存在的一个或多个数据的哈希值，都不相同则直接添加
>   3. 情况三：**key1的哈希值遇到与key2相同**，则调用key1所在类的equals(key2)方法，不相同**添加成功**，相同则使用value1**替换**value2
> - **扩容**：当**超出临界值**(且要存放的位置非空)时，扩容。默认的扩容方式：扩容为原来容量的**2倍**，并将原有的数据**复制**过来。
>
> **JDK8**
>
> - new HashMap(): 底层没有创建一个长度为16的数组
> - 底层的数组是：Node[],而非Entry[] , Node 对Map.Entry重写
> - 首次调用put()方法时，底层创建长度为16的数组
> - 底层结构：数组+链表+红黑树。
>   - 形成链表时，七上八下（jdk7:新的元素指向旧的元素。jdk8：旧的元素指向新的元素）
>   - 当数组的某一个索引位置上的元素以链表形式存在的数据个数 > 8 且当前数组的长度 > 64时，此时此索引位置上的所数据改为使用红黑树存储。

| 名称                     | 内容                                          |
| ------------------------ | --------------------------------------------- |
| DEFAULT_INITIAL_CAPACITY | HashMap的默认容量，16                         |
| DEFAULT_LOAD_FACTOR      | HashMap的默认加载因子：0.75                   |
| threshold                | 扩容的临界值，=容量*填充因子：16 * 0.75 => 12 |
| TREEIFY_THRESHOLD        | Bucket中链表长度大于该默认值，转化为红黑树:8  |
| MIN_TREEIFY_CAPACITY     | 桶中的Node被树化时最小的hash表容量:64         |

#### (2)  Map 方法

##### a. 添加、删除、修改：

| 方法名                              | 功能                                       |
| ----------------------------------- | ------------------------------------------ |
| Object put(Object key,Object value) | 将指定key-value添加到(或修改)当前map对象中 |
| void putAll(Map m)                  | 将m中的所有key-value对存放到当前map中      |
| Object remove(Object key)           | 移除指定key的key-value对，并返回value      |
| void clear()                        | 清空当前map中的所有数据                    |

##### b. 元素查询

| 方法名                              | 功能                             |
| ----------------------------------- | -------------------------------- |
| Object get(Object key)              | 获取指定key对应的value           |
| boolean containsKey(Object key)     | 是否包含指定的key                |
| boolean containsValue(Object value) | 是否包含指定的value              |
| int size()                          | 返回map中key-value对的个数       |
| boolean isEmpty()                   | 判断当前map是否为空              |
| boolean equals(Object obj)          | 判断当前map和参数对象obj是否相等 |

##### c. 元视图遍历

| 方法名              | 功能                              |
| ------------------- | --------------------------------- |
| Set keySet()        | 返回所有key构成的Set集合          |
| Collection values() | 返回所有value构成的Collection集合 |
| Set entrySet()      | 返回所有key-value对构成的Set集合  |

```java
Map map = new HashMap();

// 遍历所有的key集：keySet()
Set set = map.keySet();
Iterator iterator = set.iterator();
while(iterator.hasNext()){
	System.out.println(iterator.next());
}

// 遍历所有的value集：values() 
Collection values = map.values();
for(Object obj : values){
	System.out.println(obj);
}

// 遍历所有的key-value entrySet()
Set entrySet = map.entrySet();
Iterator iterator1 = entrySet.iterator();
while (iterator1.hasNext()){
            Object obj = iterator1.next();
            //entrySet集合中的元素都是entry
            Map.Entry entry = (Map.Entry) obj;
            System.out.println(entry.getKey() + "---->" + entry.getValue());

}
```



##### d. 常用方法

>  **总结：常用方法**
>  * 添加：put(Object key,Object value)
>  * 删除：remove(Object key)
>  * 修改：put(Object key,Object value)
>  * 查询：get(Object key)
>  * 长度：size()
>  * 遍历：keySet() / values() / entrySet()

#### (3) TreeMap

> **要求**
>
> - 向TreeMap中添加key-value，要求key必须是由同一个类创建的对象
> - 因为要按照key进行排序：自然排序 、定制排序、自然排序

```java
 TreeMap map = new TreeMap(new Comparator() {
	@Override
	public int compare(Object o1, Object o2) {
		if(o1 instanceof User && o2 instanceof User){
			User u1 = (User)o1;
			User u2 = (User)o2;
			return Integer.compare(u1.getAge(),u2.getAge());
            }
            throw new RuntimeException("输入的类型不匹配！");
		}
});
```

#### (4) Properties

> 常用来处理配置文件。key和value都是String类型

```java
// 通过文件流读取
FileInputStream fis = null;
        try {
            Properties pros = new Properties();

            fis = new FileInputStream("jdbc.properties");
            pros.load(fis);//加载流对应的文件

            String name = pros.getProperty("name");
            String password = pros.getProperty("password");

            System.out.println("name = " + name + ", password = " + password);
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            if(fis != null){
                try {
                    fis.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }

         }
}

```

```java
// 使用ClassLoader

ClassLoader classLoader = MyClass.class.getClassLoader();
InputStream is = classLoader.getResourceAsStream("jdbc.properties");
pros.load(is);

String user = pros.getProperty("user");
String password = pros.getProperty("password");
System.out.println("user = " + user + ",password = " + password);
```



### 4. 工具类 (Collections)

> **Collections**:操作Collection、Map的工具类



#### (1) 常用方法

| 方法名                                                      | 功能                                                     |
| ----------------------------------------------------------- | -------------------------------------------------------- |
| reverse(List)                                               | 反转 List 中元素的顺序                                   |
| shuffle(List)                                               | List 集合元素进行随机排序                                |
| sort(List)                                                  | 根据元素的自然顺序对指定 List 集合元素按升序排序         |
| sort(List，Comparator)                                      | 根据指定的 Comparator 产生的顺序对 List 集合元素进行排序 |
| swap(List，int， int)                                       | 将指定 list 集合中的 i 处元素和 j 处元素进行交换         |
|                                                             |                                                          |
| Object max(Collection)                                      | 根据元素的自然顺序，返回给定集合中的最大元素             |
| Object max(Collection，Comparator)                          | 根据 Comparator 指定的顺序，返回给定集合中的最大元素     |
| Object min(Collection)                                      | 根据元素的自然顺序，返回给定集合中的最小元素             |
| Object min(Collection，Comparator)                          | 根据 Comparator 指定的顺序，返回给定集合中的最小元素     |
| int frequency(Collection，Object)                           | 返回指定集合中指定元素的出现次数                         |
| void copy(List dest,List src)                               | 将src中的内容复制到dest中                                |
| boolean replaceAll(List list，Object oldVal，Object newVal) | 使用新值替换 List 对象的所有旧值                         |

#### (2) 控制线程安全

```java
/*
        Collections 类中提供了多个 synchronizedXxx() 方法，
        该方法可使将指定集合包装成线程同步的集合，从而可以解决
        多线程并发访问集合时的线程安全问题

*/

//返回的list1即为线程安全的List
List list1 = Collections.synchronizedList(list);
```

## 十、泛型 (Generic)

### 1. 泛型的使用

#### (1) 集合中的使用泛型

```java
// ArrayList 使用泛型
ArrayList<String> list = new ArrayLsit<>();

// TreeSet 重写排序

        TreeSet<Employee> set = new TreeSet<>(new Comparator<Employee>() {
            //使用泛型以后的写法
            @Override
            public int compare(Employee o1, Employee o2) {
                MyDate b1 = o1.getBirthday();
                MyDate b2 = o2.getBirthday();

                return b1.compareTo(b2);
            }
            //使用泛型之前的写法
            //@Override
//            public int compare(Object o1, Object o2) {
//                if(o1 instanceof Employee && o2 instanceof Employee){
//                    Employee e1 = (Employee)o1;
//                    Employee e2 = (Employee)o2;
//
//                    MyDate b1 = e1.getBirthday();
//                    MyDate b2 = e2.getBirthday();
//                    //方式一：
////                    //比较年
////                    int minusYear = b1.getYear() - b2.getYear();
////                    if(minusYear != 0){
////                        return minusYear;
////                    }
////                    //比较月
////                    int minusMonth = b1.getMonth() - b2.getMonth();
////                    if(minusMonth != 0){
////                        return minusMonth;
////                    }
////                    //比较日
////                    return b1.getDay() - b2.getDay();
//
//                    //方式二：
//                    return b1.compareTo(b2);
//
//                }
////                return 0;
//                throw new RuntimeException("传入的数据类型不一致！");
//            }
        });
```

> **总结**
>
> 1. 集合接口或集合类在jdk5.0时都修改为带泛型的结构。
> 2. **注意点**：泛型的类型必须是类，不能是基本数据类型。需要用到基本数据类型的位置，拿包装类替换
> 3. 如果实例化时，没有指明泛型的类型。默认类型为java.lang.Object类型。

#### (2)  比较对象的泛型

```java
// Comparable 接口泛型的重写
public class MyComparable implement Comparable<MyClass>{
        @Override
    public int compareTo(MyClass o) {
        return this.name.compareTo(o.name);
    }
}


// Comparator接口泛型的使用

TreeSet<MyClass> set = new TreeSet<>(new Comparator<MyClass>() {
	@Override
	public int compare(MyClass o1, MyClass o2) {
		String b1 = o1.getName();
		String b2 = o2.getName();

		return b1.compareTo(b2);
}
```



### 2. 泛型类

#### (1) 创建泛型类

```java
// 创建泛型类

public class MyClass<T>{
    String name;
	T propT;
    
    // 1.创建T
    public MyClass(){
        //编译不通过
       //T[] arr = new T[10];
        
        //编译通过
        T[] arr = (T[]) new Object[10];
    }
    
    // 2.如下方法不是泛型方法
    public T getPropT(){
        return propT;
    }
    
    // 3.静态方法中不能使用类的泛型。
    
//    public static void show(T propT){
//        System.out.println(propT);
//    }
    
    // 4.异常类不能声明为泛型类
    public void show(){
        //编译不通过
//        try{
//
//
//        }catch(T t){
//
//        }

    }    
}
```

#### (2) 泛型继承问题

> 1. 类A是类B的父类，但是G<A> 和G<B>二者不具备子父类关系，二者是并列关系。
> 2. 类A是类B的父类，A<G> 是 B<G> 的父类

```java
// 情况一
List<Object> list1 = null;
List<String> list2 = new ArrayList<String>();
//编译不通过
list1 = list2;

// 情况二
AbstractList<String> list1 = null;
List<String> list2 = null;
ArrayList<String> list3 = null;
list1 = list3;
list2 = list3;
List<String> list4 = new ArrayList<>();
```



### 3. 泛型方法

```java
    public static <E>  List<E> copyFromArrayToList(E[] arr){

        ArrayList<E> list = new ArrayList<>();

        for(E e : arr){
            list.add(e);
        }
        return list;

	}
```

> **总结**
>
> 1. **泛型方法**：在方法中出现了泛型的结构，泛型参数与类的泛型参数没有任何关系。
> 2. 可以声明为静态的。原因：泛型参数是在调用方法时确定的。并非在实例化类时确定。

### 4. 通配符

#### (1) 通配符的使用

```java
// 1.遍历
void printCollection(Collection<?> c){
    for(Object e:c){
        System.out.println(e);
    }
}

// 2.是将任意元素加入到其中不是类型安全的：
// 唯一的例外是 null，它是所有类型的成员。
Collection<?> c = new ArrayList<String>();
c.add(new Object()); // 编译时错误
```

#### (2) 通配符的限制

> 1. **( ? extends A )**: G<? extends A> 可以作为G<A>和G<B>的父类，其中B是A的子类
> 2. **( ? super A )**:G<? super A> 可以作为G<A>和G<B>的父类，其中B是A的父类

```java
// 写入仍然是非法的
public void addRectangle(List<? extends Shape> shapes) {
    
	shapes.add(0, new Rectangle()); // compile-time error!
	//我们不知道它是不是 Rectangle 的父类；它可能是也可能不是一个父类，所以这里传递一个 Rectangle 不安全。

}
```

## 十一、IO流 (IO)

### 1. 文件类 (File)

```java
String fileName = "D:\\file";
File file = new File(fileName);
```

> **File类的使用**
>
>  * File类的一个对象，代表一个文件或一个文件目录(俗称：文件夹)
>  * File类声明在java.io包下
>  * File类中涉及到关于文件或文件目录的创建、删除、重命名、修改时间、文件大小等方法，并未涉及到写入或读取文件内容的操作。如果需要读取或写入文件内容，必须使用IO流来完成。
>  * 后续File类的对象常会作为参数传递到流的构造器中，指明读取或写入的"终点".
>  * **路径分隔符**：windows:\\ \  unix:/

> **IO流使用的基本顺序**
>
> 1. 造文件：File  file = new File( fileName );
>
> 2. 造流： FileInputStream fis = new FileInputStream(file);
>
> 3. 字节流读取数据：
>
>    ```java
>    byte[] buffer = new byte[1024];
>    int len;
>    while((len = file.read(buffer) != -1)){
>        String str = new String(buffer,0,len);
>    }
>    ```
>
> 4. 字符流读取数据：
>
>    ```java
>    char[] cbuf = new char[1024];
>    int len;
>    while((len = file.read(cbuf) != -1){
>        String str = new String(cbuf,0,len);
>    }
>    ```
>
> 5. 关闭文件
>
>    ```java
>    if(file != null)
>        file.close();
>    ```
>
> 

| 方法名                                   | 功能                                                         |
| ---------------------------------------- | ------------------------------------------------------------ |
| File(String filePath)                    |                                                              |
| File(File parentFile,String childPath)   |                                                              |
| File(String parentPath,String childPath) |                                                              |
| String getAbsolutePath()                 | 获取绝对路径                                                 |
| String getPath()                         | 获取路径                                                     |
| String getName()                         | 获取名称                                                     |
| String getParent()                       | 获取上层文件目录路径。若无，返回null                         |
| long length()                            | 获取文件长度（即：字节数）。不能获取目录的长度。             |
| long lastModified()                      | 获取最后一次的修改时间，毫秒值                               |
| String[] list()                          | 获取指定目录下的所有文件或者文件目录的名称数组               |
| File[] listFiles()                       | 获取指定目录下的所有文件或者文件目录的File数组               |
| boolean renameTo(File dest)              | 把文件重命名为指定的文件路径                                 |
| boolean isDirectory()                    | 判断是否是文件目录                                           |
| boolean isFile()                         | 判断是否是文件                                               |
| boolean **exists**()                     | 判断是否存在                                                 |
| boolean canRead()                        | 判断是否可读                                                 |
| boolean canWrite()                       | 判断是否可写                                                 |
| boolean isHidden()                       | 判断是否隐藏                                                 |
| boolean createNewFile()                  | 创建文件。若文件存在，则不创建，返回false                    |
| boolean mkdir()                          | 创建文件目录。如果此文件目录存在，就不创建了。如果此文件目录的上层目录不存在，也不创建。 |
| boolean mkdirs()                         | 创建文件目录。如果此文件目录存在，就不创建了。如果上层文件目录不存在，一并创建 |
| boolean delete()                         | 删除文件或者文件夹                                           |
|                                          |                                                              |

### 2. 节点流(常用)

> 1. read()的理解：返回读入的一个字符。如果达到文件末尾，返回-1
> 2. File(FileName,append): append=true 表示对原有文件的覆盖
> 3. File对应的硬盘中的文件如果不存在，在输出的过程中，会**自动创建此文件**。

#### FileInputOutputStream

```java
// 字节流版文件复制（图片、视屏文件）
public void copyFile(String srcPath,String destPath){
	FileInputStream fis = null;
    FileOutputStream fos = null; 
    try{
        File srcFile = new File(srcPath);
        File destFile = new File(destPath);
        
        fis = new FileInputStream(srcFile);
        fos = new FileOutputStream(destFile);
        
        
        byte[] buffer = new byte[1024];
        int len;
        while((len = fis.read(buffer)) != -1){
            fos.write(buffer,0,len);
        }
    }
    catch(IOException e){
        e.printStackTrace();
    }
    // 关闭文件
    finally{
        if(fis != null){
            try{
                fis.close();
            }catch (IOException e) {
               e.printStackTrace();
            }
        }
        if(fos != null){
            try {
                 fis.close();
            } catch (IOException e) {
                 e.printStackTrace();
            }
        }
            
    }
    
}
```

#### FileReadWriter

```java
// 字符版的文件复制（文本文件）
public void copyFile(String srcFileName,String destFileName){
	FileReader fr = null;
	FileWriter fw = null;
    try{
        // 可以通过文件名直接创建字符流对象
        fr = new FileReader(srcFileName);
        fw = new FileWriter(destFileName);
        
        // 数据的读入和写出操作
        char[] cbuf = new char[1024];
        int len;
        while((len = fr.read(cbuf)) != -1){
            fw.write(cbuf,0,len);
        }
    }catch(IOException e){
        e.printStackTrace();
    }
    finally{
 		try {
                if(fw != null)
                    fw.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
		try {
                if(fr != null)
                    fr.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
    }
}
```

> 实现原理：
>
> ![image-20251107153331770](https://minio.opentoolbox.cn/md-images/md/Java%20%E5%9F%BA%E7%A1%80%E4%BD%BF%E7%94%A8%2F2025_11_07_ccb367.png)
>
> 字符流输出的字节先写到缓冲区，到一定量的时候在真正的写入文件
>
> ![image-20251107153401031](https://minio.opentoolbox.cn/md-images/md/Java%20%E5%9F%BA%E7%A1%80%E4%BD%BF%E7%94%A8%2F2025_11_07_71411d.png)



### 3. 缓冲流

> 1. 作用：提供流的读取、写入的速度
>
>    提高读写速度的原因：内部提供了一个缓冲区
>
> 2. 处理流，就是“套接”在已有的流的基础上。

#### BufferedInputOutputStream

![image-20251107153415434](https://minio.opentoolbox.cn/md-images/md/Java%20%E5%9F%BA%E7%A1%80%E4%BD%BF%E7%94%A8%2F2025_11_07_e7a8b0.png)

```java
// 缓冲字节流 实现文件复制的方法
public void copyFileWithBuffered(String srcPath,String destPath){
        BufferedInputStream bis = null;
        BufferedOutputStream bos = null;

        try {
            //1.造文件
            File srcFile = new File(srcPath);
            File destFile = new File(destPath);
            //2.造流
            //2.1 造节点流
            FileInputStream fis = new FileInputStream((srcFile));
            FileOutputStream fos = new FileOutputStream(destFile);
            //2.2 造缓冲流
            bis = new BufferedInputStream(fis);
            bos = new BufferedOutputStream(fos);

            //3.复制的细节：读取、写入
            byte[] buffer = new byte[1024];
            int len;
            while((len = bis.read(buffer)) != -1){
                bos.write(buffer,0,len);
            }
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            //4.资源关闭
            //要求：先关闭外层的流，再关闭内层的流
            if(bos != null){
                try {
                    bos.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }

            }
            if(bis != null){
                try {
                    bis.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }

            }
            //说明：关闭外层流的同时，内层流也会自动的进行关闭。关于内层流的关闭，我们可以省略.
//        fos.close();
//        fis.close();
        }
}
```



#### BufferedReaderWriter

![image-20251107154824654](https://minio.opentoolbox.cn/md-images/md/Java%20%E5%9F%BA%E7%A1%80%E4%BD%BF%E7%94%A8%2F2025_11_07_7cdca1.png)

```java
// 缓冲字符流 实现文件复制的方法
public void copyFileWithBuffered(String srcPath,String destPath){
    BufferedReader br = null;
    BufferedWriter bw = null;
    try{
        // 创建文件和相应的流
        br = new BufferedReader(new FileReader(new File(srcPath)));
        bw = new BufferedWriter(new FileWriter(new File(destPath)));
        
        // 方式一：使用char[]数组
        char[] cbuf = new char[1024];
        int len;
        while((len = bw.read(cbuf)) != -1){
            bw.write(cbuf,0,len);
            // bw.flush(); 刷新缓存
        }
        
        // 方式二：使用String
        String data;
        while((data = br.readLine()) != null){
            bw.write(data);//data中不包含换行符
            bw.newLine();//提供换行的操作，跨平台
        }
    }catch(IOException e){
        e.printStackTrace();
    }finally{
        if(bw != null){
            try{
                bw.close();
            }catch(IOException e){
                e.printStackTrace();
            }
           
        }
        if(br != null){
            try{
                br.close();
            }catch(IOException e){
                e.printStackTrace();
            }
        }
    }
}
```



### 4. 转换流

> 1. 转换流：属于字符流
>
>    - InputStreamReader：将一个**字节**的输入流转换为**字符**的输入流 
>    - OutputStreamWriter：将一个**字符**的输出流转换为**字节**的输出流
>
> 2. 作用：提供字节流与字符流之间的转换
>
> 3. 解码：字节、字节数组  --->字符数组、字符串
>
>    编码：字符数组、字符串 ---> 字节、字节数组
>
> 4. 字符集
>
>    - ASCII：美国标准信息交换码。用一个字节的7位可以表示
>    - ISO8859-1：拉丁码表。欧洲码表,用一个字节的8位表示。
>    - GB2312：中国的中文编码表。最多两个字节编码所有字符
>    - GBK：中国的中文编码表升级，融合了更多的中文文字符号。最多两个字节编码
>    - Unicode：国际标准码，融合了目前人类使用的所有字符。为每个字符分配唯一的字符码。所有的文字都用两个字节来表示。
>    - UTF-8：变长的编码方式，可用1-4个字节来表示一个字符。

```java
// 文件的编码转换
public void copyFile(String srcPath,String destPath){
    // 造文件
    File srcFile = new File(srcPath);
    File destFile = new File(destPath);

    // 造流
    FileInputStream fis = new FileInputStream(srcFile);
    FileOutputStream fos = new FileOutputStream(destFile);

    // 处理流
    InputStreamReader isr = new InputStreamReader(fis,"utf-8"); //用utf-8编码格式输入
    OutputStreamWriter osw = new OutputStreamWriter(fos,"gbk"); //用gbk格式输出

    // 读取数据
    char[] cbuf = new char[1024];
    int len;
    while((len = isr.read(cbuf)) != -1){
        osw.write(cbuf,0,len);
    }

    // 关闭资源
    isr.close();
    osw.close();

}
```



### 5. 标准流

> 1. **System.in**: 标准的输入流，默认从键盘输入  **System.out**:标准的输出流，默认从控制台输出
> 2. System类的setIn(InputStream is) / setOut(PrintStream ps)方式重新指定输入和输出的流。
> 3. 

```java
// 方法一：使用Scanner实现，调用next()返回一个字符串
Scanner scanner = new Scanner(System.in);
String str = scanner.nextLine();

// 方法二：使用System.in实现。System.in  --->  转换流 ---> BufferedReader的readLine()
InputStreamReader isr = new InputStreamReader(System.in);
br = new BufferedReader(isr);
String data = br.readLine();
```



### 6. 打印流

> 字节打印流

```java
FileOutputStream fos = new FileOutputStream(new File(path1));

// 创建打印输出流,设置为自动刷新模式(写入换行符或字节 '\n' 时都会刷新输出缓冲区)
PrintStream ps = new PrintStream(fos, true);

ps.println(1222);
ps.close();
```



> 字符打印流

```java
FileWriter fos = new FileWriter(new File(path1));

// 创建打印输出流,设置为自动刷新模式(写入换行符或字节 '\n' 时都会刷新输出缓冲区)
PrintWriter pw = new PrintWriter(fos, true);

pw.println(1222);
pw.close();
```



> 将控制台数据写到文件

```java
FileOutputStream fos = new FileOutputStream(new File(path1));

PrintStream ps = new PrintStream(fos, true);
// 设置输出到文件
System.setOut(ps);
ps.println(1222);
System.out.println("控制台"); //信息输出到文件了
ps.close();
```



### 7. 数据流

```java
// 输出数据
DataOutputStream dos = new DataOutputStream(new FileOutputStream("data.txt"));
dos.writeUTF("刘建辰");
dos.flush();//刷新操作，将内存中的数据写入文件
dos.writeInt(23);
dos.flush();
dos.writeBoolean(true);
dos.flush();
dos.close();// 关闭文件


// 输入数据
String name = dis.readUTF();
int age = dis.readInt();
boolean isMale = dis.readBoolean();
```



### 8. 对象流 序列化

> 1. `ObjectInputStream` 和 `ObjectOutputStream`
> 2. 作用：用于存储和读取基本数据类型数据或对象的处理流。它的强大之处就是可以把Java中的对象写入到数据源中，也能把对象从数据源中还原回来。
> 3. 要想一个java对象是可序列化的，需要满足相应的要求
> 4. **序列化机制**: 对象序列化机制允许把内存中的Java对象转换成平台无关的二进制流，从而允许把这种二进制流持久地保存在磁盘上，或通过网络将这种二进制流传输到另一个网络节点。当其它程序获取了这种二进制流，就可以恢复成原来的Java对象。

```java
// 序列化
ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("object.dat"));

oos.writeObject(new String("我爱北京天安门"));
oos.flush();
oos.writeObject(new MyCalss(形参));
oos.flush();
if(oos != null)
    oos.close();
```

```java
// 反序列化
ObjectInputStream ois = new ObjectInputStream(new FileInputStream("object.dat"));

Object obj = ois.readObject();
String str = (String) obj;

MyCalss p = (MyCalss) ois.readObject();

if(ois != null)
    ois.close();
```

> **可序列化类的要求**
>
> 1. .需要实现接口：Serializable
> 2. 当前类提供一个全局常量：serialVersionUID
> 3. 除了当前Person类需要实现Serializable接口之外，还必须保证其内部**所有属性**也必须是**可序列化的**。（默认情况下，**基本数据类型可序列化**）
> 4. ObjectOutputStream和ObjectInputStream**不能序列化static和transient修饰的成员变量**

```java
public class MyClass implements Serializable{
    // 正长整数就行，源码中基本是负的长整数
    public static final long serialVersionUID = 475463534532L;
    @Override
    public String toString() {
        
    }
}
```

### 9. RandomAccessFile

> 1. RandomAccessFile直接继承于java.lang.Object类，实现了DataInput和DataOutput接口
>
> 2. RandomAccessFile既可以作为一个输入流，又可以作为一个输出流
>
> 3. 如果RandomAccessFile作为输出流时，写出到的文件如果不存在，则在执行过程中自动创建。
>
>    如果写出到的文件存在，则会对原有文件内容进行覆盖。（默认情况下，**从头覆盖**）
>
> 4. 可以通过相关的操作，实现RandomAccessFile“插入”数据的效果

```java
// 文件的复制
public void copyFile(String srcPath,String destPath){
    RandomAccessFile rafIn = new RandomAccessFile(new File(srcPath),"r");
    RandomAccessFile rafOut = new RandomAccessFile(new File(destPath),"rw");

    byte[] buffer = new byte[1024];
    int len;
    while((len = rafIn.read(buffer)) != -1){
        rafOut.write(buffer,0,len);
    }

    if(rafIn != null)
        rafIn.close();
    if(rafOut != null)
        rafOut.close();

}
```

```java
// 文件的数据插入
public void insertFile(String destPath,String data,int index){
    RandomAccessFile rafOut = new RandomAccessFile(destPath,"rw");
    // 将指针调到角标为3的位置
    rafOut.seek(index);
    // 保存指针index后面的所有数据到StringBuilder中
    StringBuilder builder = new StringBuilder((int) new File(destPath).length());
    byte[] buffer = new byte[1024];
    int len;
    while((len = rafOut.read(buffer)) != -1){
        builder.append(new String(buffer,0,len)) ;
    }
    // 调回指针，写入data
    rafOut.seek(index);
    rafOut.write(data.getBytes());

    // 将StringBuilder中的数据写入到文件中
    rafOut.write(builder.toString().getBytes());

    rafOut.close();
}
```



### 10. 工具类

#### Path

> **简介**
>
> 1. jdk 7.0 时，引入了 Path、Paths、Files三个类。
> 2. 此三个类声明在：java.nio.file包下。
> 3. Path可以看做是java.io.File类的升级版本。也可以表示文件或文件目录，与平台无关
>
> **用Paths实例化Path**
>
> - static Path get(String first, String … more) : 用于将多个字符串串连成路径
> - static Path get(URI uri): 返回指定uri对应的Path路径

```java
Path path1 = Paths.get("d:\\nio\\hello.txt");//new File(String filepath)
Path path2 = Paths.get("d:\\", "nio\\hello.txt");//new File(String parent,String filename);
```

| 方法名                          | 功能                                                     |
| ------------------------------- | -------------------------------------------------------- |
| String toString()               | 返回调用 Path 对象的字符串表示形式                       |
| boolean startsWith(String path) | 判断是否以 path 路径开始                                 |
| boolean endsWith(String path)   | 判断是否以 path 路径结束                                 |
| boolean isAbsolute()            | 判断是否是绝对路径                                       |
| Path getParent()                | 返回Path对象包含整个路径，不包含 Path 对象指定的文件路径 |
| Path getRoot()                  | 返回调用 Path 对象的根路径                               |
| Path getFileName()              | 返回与调用 Path 对象关联的文件名                         |
| int getNameCount()              | 返回Path 根目录后面元素的数量                            |
| Path getName(int idx)           | 返回指定索引位置 idx 的路径名称                          |
| Path toAbsolutePath()           | 作为绝对路径返回调用 Path 对象                           |
| Path resolve(Path p)            | 合并两个路径，返回合并后的路径对应的Path对象             |
| toFile()                        | 将Path转化为File类的对象                                 |
| File.toPath()                   | File--->Path的转换                                       |

#### Files

- 方法

```java
Path path1 = Paths.get("d:\\nio", "hello.txt");
Path path2 = Paths.get("atguigu.txt");

//1		Path copy(Path src, Path dest, CopyOption … how) : 文件的复制
//要想复制成功，要求path1对应的物理上的文件存在。path1对应的文件没有要求。
//		Files.copy(path1, path2, StandardCopyOption.REPLACE_EXISTING);

//2		Path createDirectory(Path path, FileAttribute<?> … attr) : 创建一个目录
//要想执行成功，要求path对应的物理上的文件目录不存在。一旦存在，抛出异常。
Path path3 = Paths.get("d:\\nio\\nio1");
//		Files.createDirectory(path3);

//3		Path createFile(Path path, FileAttribute<?> … arr) : 创建一个文件
//要想执行成功，要求path对应的物理上的文件不存在。一旦存在，抛出异常。
Path path4 = Paths.get("d:\\nio\\hi.txt");
//		Files.createFile(path4);

//4		void delete(Path path) : 删除一个文件/目录，如果不存在，执行报错
//		Files.delete(path4);

//5		void deleteIfExists(Path path) : Path对应的文件/目录如果存在，执行删除.如果不存在，正常执行结束
Files.deleteIfExists(path3);

//6		Path move(Path src, Path dest, CopyOption…how) : 将 src 移动到 dest 位置
//要想执行成功，src对应的物理上的文件需要存在，dest对应的文件没有要求。
//		Files.move(path1, path2, StandardCopyOption.ATOMIC_MOVE);

//7		long size(Path path) : 返回 path 指定文件的大小
long size = Files.size(path2);
System.out.println(size);

//8		boolean exists(Path path, LinkOption … opts) : 判断文件是否存在
System.out.println(Files.exists(path2, LinkOption.NOFOLLOW_LINKS));

//9		boolean isDirectory(Path path, LinkOption … opts) : 判断是否是目录
//不要求此path对应的物理文件存在。
System.out.println(Files.isDirectory(path1, LinkOption.NOFOLLOW_LINKS));

//10	boolean isRegularFile(Path path, LinkOption … opts) : 判断是否是文件

//11	boolean isHidden(Path path) : 判断是否是隐藏文件
//要求此path对应的物理上的文件需要存在。才可判断是否隐藏。否则，抛异常。
//		System.out.println(Files.isHidden(path1));

//12	boolean isReadable(Path path) : 判断文件是否可读
System.out.println(Files.isReadable(path1));
//13	boolean isWritable(Path path) : 判断文件是否可写
System.out.println(Files.isWritable(path1));
//14	boolean notExists(Path path, LinkOption … opts) : 判断文件是否不存在
System.out.println(Files.notExists(path1, LinkOption.NOFOLLOW_LINKS));

//15*	InputStream newInputStream(Path path, OpenOption…how):获取 InputStream 对象
InputStream inputStream = Files.newInputStream(path1, StandardOpenOption.READ);

//16	OutputStream newOutputStream(Path path, OpenOption…how) : 获取 OutputStream 对象
OutputStream outputStream = Files.newOutputStream(path1, StandardOpenOption.WRITE,StandardOpenOption.CREATE);


//17	SeekableByteChannel newByteChannel(Path path, OpenOption…how) : 获取与指定文件的连接，how 指定打开方式。
SeekableByteChannel channel = Files.newByteChannel(path1, StandardOpenOption.READ,StandardOpenOption.WRITE,StandardOpenOption.CREATE);

//18	DirectoryStream<Path>  newDirectoryStream(Path path) : 打开 path 指定的目录
Path path2 = Paths.get("e:\\teach");
DirectoryStream<Path> directoryStream = Files.newDirectoryStream(path2);
Iterator<Path> iterator = directoryStream.iterator();
while(iterator.hasNext()){
    System.out.println(iterator.next());
}

```

- 常量

| 常量名                        | 含义                                             |
| ----------------------------- | ------------------------------------------------ |
| StandardOpenOption.READ       | 表示对应的Channel是可读的。                      |
| StandardOpenOption.WRITE      | 表示对应的Channel是可写的。                      |
| StandardOpenOption.CREATE     | 如果要写出的文件不存在，则创建。如果存在，忽略   |
| StandardOpenOption.CREATE_NEW | 如果要写出的文件不存在，则创建。如果存在，抛异常 |

## 十二、反射 (reflect)

### 1. 通过反射操作对象

```java
// 1. 通过反射，创建Person类的对象
Constructor cons = clazz.getConstructor(String.class,int.class);//构造形参
Object obj = cons.newInstance("Tom", 12);
Person p = (Person) obj;


// 2.通过反射，调用对象指定的属性、方法

Field age = clazz.getDeclaredField("age");//调用属性
age.set(p,10);

Method show = clazz.getDeclaredMethod("show");//调用方法
show.invoke(p);


// 3.通过反射，可以调用Person类的私有结构的。比如：私有的构造器、方法、属性

Constructor cons = clazz.getDeclaredConstructor(String.class);//调用私有的构造器
cons.setAccessible(true);
Person p1 = (Person) cons.newInstance("Jerry");

Field name = clazz.getDeclaredField("name");//调用私有的属性
name.setAccessible(true);
name.set(p1,"HanMeimei");

Method showNation = clazz.getDeclaredMethod("showNation", String.class);
showNation.setAccessible(true);
String nation = (String) showNation.invoke(p1,"中国")// 调用函数 
```

### 2. 获取Class实例

> **关于java.lang.Class类的理解**
>
> 1. 类的加载过程：
>    -  程序经过javac.exe命令以后，会生成一个或多个字节码文件(.class结尾)。
>    - 接着我们使用java.exe命令对某个字节码文件进行解释运行。相当于将某个字节码文件
>    - 加载到内存中。此过程就称为类的加载。加载到内存中的类，我们就称为运行时类，此运行时类，就作为Class的一个实例。
> 2. Class的实例就对应着一个运行时类
> 3. 加载到内存中的运行时类，会缓存一定的时间。在此时间之内，我们可以通过不同的方式来获取此运行时类

```java
//***获取Class实例的方式***//

// 方式一：调用运行时类的属性：.class
Class clazz = MyClass.class;

// 方式二：通过运行时类的对象,调用getClass()
MyClass m = new MyClass();
Class clazz = m.getClass();

// 方式三：调用Class的静态方法：forName(String classPath)
Class clazz = CLass.forName("com.bean.MyClass");

// 方式四：使用类的加载器：ClassLoader 
ClassLoader classLoader = ReflectionTest.class.getClassLoader();
Class clazz =  classLoader.loadClass("com.bean.MyClass");
```

- Class实例可以是哪些结构的说明：

```java
Class c1 = Object.class;
Class c2 = Comparable.class;
Class c3 = String[].class;
Class c4 = int[][].class;
Class c5 = ElementType.class;
Class c6 = Override.class;
Class c7 = int.class;
Class c8 = void.class;
Class c9 = Class.class;

int[] a = new int[10];
int[] b = new int[100];
Class c10 = a.getClass();
Class c11 = b.getClass();
// 只要数组的元素类型与维度一样，就是同一个Class
System.out.println(c10 == c11);
```

### 3. ClassLoader

#### 了解加载器

> 1. **引导类加载器：**用C++编写的，是JVM自带的类 加载器，负责Java平台核心库，用来装载核心类 库。该加载器无法直接获取
> 2. **扩展类加载器：**负责jre/lib/ext目录下的jar包或 – D java.ext.dirs 指定目录下的jar包装入工作库
> 3. **系统类加载器：**负责java –classpath 或 –D  java.class.path所指的目录下的类与jar包装入工 作 ，是最常用的加载器
> 4. **自定义加载器**：自定义的加载器
> 5. **检查层级顺序：**自定义 -> 系统类  -> 扩展类 -> 引导类 

#### 获取加载器

```java
public class MyClass{
    public void ClassLoaderTest(){
        // 1. 对于自定义类，使用系统类加载器进行加载
        ClassLoader classLoader = MyClass.class.getClassLoader();
        
        // 2.调用系统类加载器的getParent()：获取扩展类加载器
        // 调用扩展类加载器的getParent()：无法获取引导类加载器
        // 引导类加载器主要负责加载java的核心类库，无法加载自定义类的。
        ClassLoader classLoader1 = classLoader.getParent();
    }
}
```

```java
// 1. 获取一个系统类加载器
ClassLoader classloader = ClassLoader.getSystemClassLoader();

// 2. 获取系统类加载器的父类加载器，即扩展类加载器
classloader = classloader.getParent();

// 3. 获取扩展类加载器的父类加载器，即引导类加载器
classloader = classloader.getParent();

// 4. 测试当前类由哪个类加载器进行加载
classloader = Class.forName("exer2.ClassloaderDemo").getClassLoader();

// 5. 测试JDK提供的Object类由哪个类加载器加载
classloader = Class.forName("java.lang.Object").getClassLoader();

// 6. 关于类加载器的一个主要方法：getResourceAsStream(String str):获取类路径下的指定文件的输入流
InputStream in = null;
in = this.getClass().getClassLoader().getResourceAsStream("exer2\\test.properties");

```

### 4. 创建运行时类对象

> **创建类的对象**：调用Class对象的newInstance()方法

```java
// 方式一： 直接调用newInstance()
// 要求: 1.类必须有一个无参数的构造器。
//     	2.类的构造器的访问权限需要足够。

Class<MyClass> clazz = MyClass.class;

MyClass obj = clazz.newInstance();
```



```java
//方式二 根据全类名获取对应的Class对象 com.java.MyClass
public MyClass getClassByClassPath(String classPath){
    
    Class clazz = Class.forName(ClassPath);
    
    // 调用指定参数结构的构造器，生成Constructor的实例
    Constructor cons = clazz.getConstructor(形参类1.class,形参类2.class);
    
    // 通过Constructor的实例创建对应类的对象，并初始化类属性
    MyClass m = (MyClass)cons.newInstance(形参数据1，形参数据2);
    return m;
    
}
```

### 5. 获取运行时类的完整结构

#### 获取类的信息

- 获取类实现的全部**接口**

```java
// 方法名： public Class<?>[] getInterfaces()
// 功能：确定此对象所表示的类或接口实现的接口。

Class[] interfaces = clazz.getInterfaces();
```

- 获取类继承的**父类**

```java
// 1.方法名： public Class<? Super T> getSuperclass()
// 功能：返回表示此 Class 所表示的实体（类、接口、基本类型）的父类的Class。
Class superclass = clazz.getSuperclass(); 

// 2. 方法名：Type getGenericSuperclass()
// 功能：获取运行时类的带泛型的父类 
// 泛型的类型： ParameterizedType
Type genericSuperclass = clazz.getGenericSuperclass();
```

- 获取泛型**父类的泛型类型**

```java
// 功能：获取运行时类的带泛型的父类的泛型

Type genericSuperclass = clazz.getGenericSuperclass();
ParameterizedType paramType = (ParameterizedType) genericSuperclass;
//获取泛型类型
Type[] actualTypeArguments = paramType.getActualTypeArguments();
```

- 获取运行时类声明的**注解**

```java
// 1. 方法名：get Annotation(Class<T> annotationClass)
// 功能：获取运行时类声明的注解
Annotation[] annotations = clazz.getAnnotations();

// 2. 方法名：getDeclaredAnnotations()
Annotation[] annotations = clazz.getDeclaredAnnotations();

```





#### 获取构造器结构(Constructor)

- 获取**构造器**

```java
// 1. 方法名： public Constructor<T>[] getConstructors()
// 功能：返回此 Class 对象所表示的类的所有public构造方法。
Constructor[] constructors = clazz.getConstructors();

// 2. 方法名： public Constructor<T>[] getDeclaredConstructors()
// 功能：返回此 Class 对象表示的类声明的所有构造方法。
Constructor[] declaredConstructors = clazz.getDeclaredConstructors();
```

- 获取**构造器属性**

```java
// 1. 取得修饰符: public int getModifiers(); 
int modifier = constructor.getModifiers();
String modifierName = Modifier.toString(modifier); // public private defult

// 2. 取得方法名称: public String getName();
String constructorName = constructor.getName();

// 3. 取得参数的类型：public Class<?>[] getParameterTypes();
Class[] parameterTypes = constructor.getParameterTypes();
```

#### 获取属性结构(Field)

- 获取属性

```java
// 1. 方法名： public Field[] getFields()
// 功能：返回此Class对象所表示的类或接口的public的Field。
Field[] fields = clazz.getFields();

// 2. 方法名： public Field[] getDeclaredFields()
// 功能：返回此Class对象所表示的类或接口的全部Field。
Field[] declaredFields = clazz.getDeclaredFields();
```

- 获取属性的内容

```java
// 1. 方法名；public int getModifiers() 
// 以整数形式返回此Field的修饰符
int modifier = field.getModifiers();
String modifierName = Modifier.toString(modifier); // public private defult


// 2. 方法名：public Class<?> getType() 
// 得到Field的属性类型
Class type = field.getType();

// 3. 方法名：public String getName() 
// 返回Field的名称。
String fieldName = field.getName();

```

#### 获取方法结构(Method)

- 获取方法

```java
// 1. 方法名：public Method[] getDeclaredMethods()
// 功能：返回此Class对象所表示的类或接口的全部方法（不包含父类中声明的方法）
Method[] declaredMethods = clazz.getDeclaredMethods();

// 2. 方法名：public Method[] getMethods()
// 功能：返回此Class对象所表示的类或接口的public的方法
Method[] methods = clazz.getMethods();

```

- 获取方法的属性

```java
// 1.  public Class<?> getReturnType() 取得全部的返回值
Class type = method.getRetrunType();
String typeName = method.getRetrunType().getName();

// 2. public Class<?>[] getParameterTypes() 取得全部的参数
Class[] parameterTypes = method.getParameterTypes();

// 3. public int getModifiers() 取得修饰符
int modifier = method.getModifiers();
String modifierName = Modifier.toString(method.getModifiers());
    
// 4. public Class<?>[] getExceptionTypes() 取得异常信息
Class[] exceptionTypes = m.getExceptionTypes();

// 5. public Annotation[] getAnnotations() 获取方法声明的注解
Annotation[] annos = method.getAnnotations();

// 6. public String getName() 获取方法名
String methodName = method.getName();
```

### 6. 调用运行时类的指定结构

#### 调用指定方法

```java
// 1. 功能： 返回此Class对象表示的类或接口的指定的public的Field。
// 方法名： public Mmethod getMethod(String name, 形参列表)
Method method = clazz.getMethod(methodName);


// 2. 功能： 返回此Class对象表示的类或接口的指定的Field。
// 方法名： public Method getDeclaredMethod(String name, 形参列表)
Method method = clazz.getDeclaredMethod(fieldName);

// 3. 功能：invoke()的返回值即为对应类中调用的方法的返回值。
//如果调用的运行时类中的方法没有返回值，则此invoke()返回null
// 方法名： Object invoke(Object obj, Object[] args)

```

```java
// 案例

Class clazz = Person.class;
Person p = (Person) clazz.newInstance();

// 1. 获取指定的某个方法
Method show = clazz.getDeclaredMethod("show", String.class);

// 2. 保证当前方法是可访问的
show.setAccessible(true);

// 3. 调用方法的invoke()，数据传入形参
Object returnValue = show.invoke(p,"CHN"); //String nation = p.show("CHN");

// 4. **********调用静态方法**********
Method showDesc = clazz.getDeclaredMethod("showDesc");
showDesc.setAccessible(true);
Object returnVal = showDesc.invoke(Person.class);
Object returnVal = showDesc.invoke(null);
```

#### 调用指定属性

- 获取指定的属性

```java
// 1. 功能： 返回此Class对象表示的类或接口的指定的public的Field。
// 方法名： public Field getField(String name)
Field field = clazz.getField(fieldName);


// 2. 功能： 返回此Class对象表示的类或接口的指定的Field。
// 方法名： public Field getDeclaredField(String name)
Field field = clazz.getDeclaredField(fieldName);
```

- 获取指定的属性的内容

```java
// 1. 功能： 取得指定对象obj上此Field的属性内容
// 方法名： public Object get(Object obj)


// 2. 功能： 设置指定对象obj上此Field的属性内容
// 方法名：public void set(Object obj,Object value) 
```

```java
// 案例
Class clazz = MyClass.class;

// 创建运行时类
MyClass myClass = (MyClass) clazz.newInstance();

// 1. 获取运行时类中指定变量名的属性
Field name = clazz.getDeclaredField("name");

// 2. 保证当前属性是可访问的
 name.setAccessible(true);

// 3. 获取、设置指定对象的此属性值
name.set(myClass,"Tom");
String myClassName = (String) name.get(myClass);
```

#### 调用指定构造器

```java
Class clazz = Person.class;
// 1.获取指定的构造器
Constructor constructor = clazz.getDeclaredConstructor(String.class);

// 2. 保证此构造器是可访问的
constructor.setAccessible(true);

// 3. 调用此构造器创建运行时类的对象
Person per = (Person) constructor.newInstance("Tom");
```
