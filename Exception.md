```
.java 源码
   ↓ javac（编译阶段）
.class 字节码
   ↓ java 启动 JVM（运行阶段）
JVM 类加载 → 字节码校验 → 解释 / JIT 编译 → 交给 CPU 执行
```

![image-20261211100444960](Exception.assets/image-20261211100444960.png)

![image-20261211100602005](Exception.assets/image-20261211100602005.png)

![image-20261211103932871](Exception.assets/image-20261211103932871.png)

反应调用运行情况，以及返回运行错误

## Exception dealing

<img src="Exception.assets/image-20261211105824221.png" alt="image-20261211105824221" style="zoom: 50%;" />

<img src="Exception.assets/image-20261211110055214.png" alt="image-20261211110055214" style="zoom: 50%;" />

```
	   try{
            System.out.println(arr[10]);//发生异常直接跳转对应处理机制
            System.out.println(2/0);
        }catch (ArrayIndexOutOfBoundsException e){
            System.out.println("索引越界");
        }catch(ArithmeticException e){
            System.out.println("算数异常");
        }
```

如果要捕获多个异常，且存在父子关系，则父类一定要写在下面

| 异常 / 错误类                   | 直接父类                  | 类型                    | 说明                               |
| :------------------------------ | :------------------------ | :---------------------- | :--------------------------------- |
| Throwable                       | Object                    | 根                      | 所有错误、异常的父类               |
| Error                           | Throwable                 | Error（unchecked）      | 系统层面严重故障，通常无法恢复     |
| VirtualMachineError             | Error                     | Error                   | JVM 内部异常父类                   |
| OutOfMemoryError                | VirtualMachineError       | Error                   | 堆内存耗尽                         |
| StackOverflowError              | VirtualMachineError       | Error                   | 方法调用栈溢出                     |
| LinkageError                    | Error                     | Error                   | 类之间链接失败                     |
| NoClassDefFoundError            | LinkageError              | Error                   | 加载时找不到类定义                 |
| UnsatisfiedLinkError            | LinkageError              | Error                   | native 库加载失败                  |
| AssertionError                  | Error                     | Error                   | assert 断言失败                    |
| Exception                       | Throwable                 | Exception               | 可尝试处理的异常                   |
| RuntimeException                | Exception                 | 运行时异常（unchecked） | 程序逻辑错误，编译不强制捕获       |
| NullPointerException            | RuntimeException          | 运行时异常              | null 上调用方法 / 访问字段         |
| IllegalArgumentException        | RuntimeException          | 运行时异常              | 方法收到不合法参数                 |
| NumberFormatException           | IllegalArgumentException  | 运行时异常              | 字符串转数字格式不对               |
| IndexOutOfBoundsException       | RuntimeException          | 运行时异常              | 下标越界父类                       |
| ArrayIndexOutOfBoundsException  | IndexOutOfBoundsException | 运行时异常              | 数组下标超出范围                   |
| StringIndexOutOfBoundsException | IndexOutOfBoundsException | 运行时异常              | 字符串 charAt 下标越界             |
| ArithmeticException             | RuntimeException          | 运行时异常              | 算术异常，例如整数除 0             |
| ClassCastException              | RuntimeException          | 运行时异常              | 强制类型转换不合法                 |
| ConcurrentModificationException | RuntimeException          | 运行时异常              | 集合遍历同时并发修改（迭代器校验） |
| UnsupportedOperationException   | RuntimeException          | 运行时异常              | 调用不支持的方法，如不可变集合 add |
| NoSuchElementException          | RuntimeException          | 运行时异常              | 容器没有元素（Iterator、Optional） |
| IOException                     | Exception                 | checked                 | IO 操作异常父类                    |
| FileNotFoundException           | IOException               | checked                 | 文件不存在或者无法打开             |
| EOFException                    | IOException               | checked                 | 提前读到流末尾                     |
| SocketException                 | IOException               | checked                 | 网络 socket 异常：断连、端口问题   |
| SQLException                    | Exception                 | checked                 | 数据库 SQL 执行异常                |
| ClassNotFoundException          | Exception                 | checked                 | Class.forName 找不到类             |
| CloneNotSupportedException      | Exception                 | checked                 | 类没有实现 Cloneable 却调用 clone  |
| InterruptedException            | Exception                 | checked                 | 线程 sleep/wait 被中断             |

#### 同时捕获多个异常

```java
try{
//            System.out.println(arr[10]);//发生异常直接跳转对应处理机制
            System.out.println(2/0);
        }
        catch(ArrayIndexOutOfBoundsException | ArithmeticException e){
            System.out.println("算数异常");
            System.out.println("索引异常");
        }
        catch(NullPointerException e){
            System.out.println("空指针异常");
        }
        catch (Exception e){
            System.out.println("索引越界");
        }
```

![image-20261211135315146](Exception.assets/image-20261211135315146.png)

![image-20261211135712335](Exception.assets/image-20261211135712335.png)

![image-20261211141435956](Exception.assets/image-20261211141435956.png)

Ctrl+Alt+T:选择语句包围当前代码

```java
//表示本方法可能会出现哪些异常
    public static int getMax(int[] arr)throws NullPointerException,ArrayIndexOutOfBoundsException{
        if(arr == null){
            throw new NullPointerException();
        } else if (arr.length == 0) {
            throw  new ArrayIndexOutOfBoundsException();
        }

        int max = arr[0];
        for (int i = 0; i < arr.length; i++) {
            if (arr[i] > max) {
                max = arr[i];
            }
        }

        return max;
    }
```

先定义方法异常声明再使用try...catch

在trycatch结构中使用throw Exception无效

出现异常中断代码运行的情形：

​	方法中使用throw Exception/try中出现异常

**tryCatch结构在try中发生异常则直接跳转到对应处理结构，但整个流程结束后结构之外代码依然可以正常运行。** 



### 自定义异常

![image-20261211155428684](Exception.assets/image-20261211155428684.png)

RuntimeException 表示由于参数错误导致的问题

Exception 提醒程序员检查本地信息



```java
public class AgeOutofBoundException extends RuntimeException {
    public AgeOutofBoundException(String message) {
        super(message);
    }

    public AgeOutofBoundException() {
        super();
    }
}
```



异常使用方法总结：

在调用方法中利用throw/throws语句定义好Exception并在主函数中使用tryCatch结果设置调用函数以及捕获后的处理



## File地址拼接/对象转换

![image-20261211165937789](Exception.assets/image-20261211165937789.png)

```java
		//字符串地址直接转为文件对象
        String str = "C:\\Users\\23348\\Pictures\\Screenshots\\屏幕截图 2026-12-11 155425.png";
        File f1 = new File(str);
        System.out.println(f1);

        //字符串末级路径拼接再转换为对象
        String parent = "C:\\Users\\23348\\Pictures\\Screenshots";
        String child = "屏幕截图 2026-12-11 105819.png";
        File f2 = new File(parent,child);
        System.out.println(f2);

        //路径符号拼接字符串地址
        File f3 = new File(parent+"\\"+child);
        System.out.println(f3);

        //父级文件对象与字符串末级地址进行拼接
        File parent2 = new File("C:\\Users\\23348\\Pictures\\Screenshots");
        String child2 = "屏幕截图 2026-12-11 155425.png";
        File f4 = new File(parent2,child2);
```



![image-20261214143326130](Exception.assets/image-20261214143326130.png)

![image-20261214143335885](Exception.assets/image-20261214143335885.png)

![image-20261214143349329](Exception.assets/image-20261214143349329.png)

![image-20261214153537247](Exception.assets/image-20261214153537247.png)

![image-20261214161131217](Exception.assets/image-20261214161131217.png)

![image-20261215171143471](Exception.assets/image-20261215171143471.png)

![image-20261215171213240](Exception.assets/image-20261215171213240.png)

![image-20261215171251556](Exception.assets/image-20261215171251556.png)

![image-20261215171624621](Exception.assets/image-20261215171624621.png)

输入：对文件的读取

输出：对文件的写入

![image-20261215172311389](Exception.assets/image-20261215172311389.png)
