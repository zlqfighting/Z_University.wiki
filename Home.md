1. * 2020.12.23
## 计算器思想梳理
### 1.画Gui页面
A.先设计一个500*200的窗体
B.在窗体中添加两个pannel
C.在第一个pannel中加入两个组件（一个文本域组件和一个清除按钮）
D.在第二个pannel中加入一个4*4的网格布局管理器
E.然后向这个布局个管理器中添加16个按钮（0-9，.+-*/=）
### 2.监听器
监听器主要运用在0-9个数字、小数点、运算符和清除键上
### 3.功能
主要是进行加减乘除和清零
A.进行除法运算的时候需要进行判断除数是否为0
B.清零时一次清除文本域中的所有数
### 4.运算思想
使用两个栈，栈1进行存储数据并将当前的数据显示在文本域中，栈2进行存储运算符，先比较当前的符号与栈顶运算符的优先级，若优先级相同则取出栈1中的两个数并进行运算，然后将结果重新存入栈1中，并将结果显示在文本域中，删除栈2 top的符号后将当前的符号存入栈2.若当前优先级比栈顶优先级高则将现在的运算符存入栈2中，并将此运算符后的数据和栈1中栈顶数据提取出来，进行当前运算符的运算。
* 2020.12.26
## 会议后的不足
1. 没有退格键
2.没有考虑最佳的用户体验
3.没有考虑到从文本域中获取的数据是字符串不能直接进行计算
## 功能实现过程中的问题及解决
## 1.JFrame(框架)中添加和设置JPanel(面板)的方法
Swing 程序用JFrame 对象实现了它们的窗口。JFrame 类是AWT Frame 类的一个子类。它还加入了一些Swing 所独有的特性。与 Frame 的使用十分相似。唯一的区别在于，你不能将组件加入到JFrame中。你可以或者将组件加入到JFrame 的content pane(内容面板) 中，或者提供一个新的content pane(内容面板)。
对JFrame添加组件有两种方式：
1. 用 getContentPane ()方法获得JFrame的内容面板，再对其加入组件：frame. getContentPane ().add(childComponent)
2.建立一个Jpanel或JDesktopPane之类的中间容器，把组件添加到容器中，用setContentPane()方法把该容器置为JFrame的内容面板：
　　　　JPanel contentPane = new JPanel();
　　　　//把其它组件添加到Jpanel中;
　　　　frame.setContentPane(contentPane);
　　　　//把contentPane对象设置成为frame的内容面板 
## 2.布局管理器之间的区别
https://www.cnblogs.com/langtianya/archive/2012/12/19/2824344.html
1. FlowLayout  
把控件按照顺序一个接一个由左向右的水平放置在容器中，一行放不下，就放到下一行

2. 2BorderLayout
将整个容器划分成东南西北中五个方位来放置控件，放置控件时需要指定控件放置的方位
3.  BoxLayout
可以指定在容器中是否对控件进行水平或者垂直放置，比 FlowLayout 要更为灵活
 Panel panel=new JPanel(); 
 BoxLayout layout=new BoxLayout(panel, BoxLayout.X_AXIS); 
 panel.setLayout(layoout); 
4. GridLayout
将整个容器划分成一定的行和一定的列，可以指定控件放在某行某列上
5. GridBagLayout
是 Swing 当中最灵活也是最复杂的布局管理器，可对控件在容器中的位置进行比较灵活的调整
## 3.怎样获取按键上的字符
ActionEvent中的方法getActionCommand()  ；
 public String getActionCommand() ；
这个方法返回的是事件源组件的“命令” ， 这个“命令” 实际上就是事件源组件上的“Label（标签）字符串” ，
比如：Button bt = new Button("按钮1") ；
那么如果我们为这个按钮添加了一个点击事件监听器的话（ActionListener），那么在public void actionPerformed(ActionEvent e)方法中，
如果调用getActionCommand（）方法的话，返回的就是“按钮1” ；
作用：
用途1：如果我们为多个可点击的组件注册了相同的事件监听器（ActionListener）的话，我们就可以
           使用    e.getActionCommand（） 来区分到底是哪个组件被单击了（当然要保证这些组件的标签有互不相同的字符串），但是
           e.getSource() 同样可以做到 ；
用途2：通过此方法返回同一个组件能够产生的几个命令之一。
           例如，单个按钮可以在“显示详细信息”和“隐藏详细信息”之间切换。在所有情况下，源对象和事件都将是相同的 ， 使用getSource（）不能够去区分，
           但命令字符串将会标识出实际对应的动作。
## 4.java中栈的创建和使用
JAVA Stack类：
栈是Vector的一个子类，它实现了一个标准的后进先出的栈，栈本身最重要的就是 push 和 pop. 堆栈只定义了默认构造函数，用来创建一个空栈。堆栈除了包括由Vector定义的所有方法，也定义了自己的一些方法 Stack() 除了由Vector定义的所有方法，自己也定义了一些方法：
 序号方法描述
 1. boolean empty() 测试堆栈是否为空。
2.   Object peek( ) 查看堆栈顶部的对象，但不从堆栈中移除它。 
3.  Object pop( ) 移除堆栈顶部的对象，并作为此函数的值返回该对象。
4.  Object push(Object element) 把项压入堆栈顶部。 
5.  int search(Object element) 返回对象在堆栈中的位置，以 1 为基数。 用栈Stack 创建对象（类型不同） Stack<Integer> stack = new Stack<>(); Stack<Character> stack = new Stack<>();
## 6.StringString类型变量与double类型变量的区别
java语言中，String类型变量转换成double类型有如下几种：
Double.parseDouble(String)
Double.valueOf(String).doubleValue()
例如zhiString a = "123.45"，然后double b = Double.parseDouble(a)，则b值为dao123.45。
ava语言中double类型转化bai为String类型：
double b = 123.45;
String a = String.valueOf(b);
转换过程中可能出现转换失败的可能，最好处理一下异常。
## 会议后的工作
1. 重新设计了前台页面，增加了退格键，考虑了用户体验
2. 实现了退格键和清除键的功能
3. 对小数点进行了处理（小数点只能输入一次，文本域中第一个数据不能为小数点）
4. 文本域中可以输入多位数
## 未能解决的问题
1. 数字输入结束后不能清除
2. 不确定输入的数是否存入在了数据栈中
3. 不能实现运算