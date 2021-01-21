2021.1.15
1. **文件读取方式**https://www.cnblogs.com/lovebread/archive/2009/11/23/1609122.html
* 1、按字节读取文件内容
* 2、按字符读取文件内容
* 3、按行读取文件内容
* 4、随机读取文件内容
 
`    /**
     * 以行为单位读取文件，常用于读面向行的格式化文件
     */

    public static void readFileByLines(String fileName) {

        File file = new File(fileName);

        BufferedReader reader = null;

        try {

            System.out.println("以行为单位读取文件内容，一次读一整行：");

            reader = new BufferedReader(new FileReader(file));

            String tempString = null;

            int line = 1;

            // 一次读入一行，直到读入null为文件结束

            while ((tempString = reader.readLine()) != null) {

                // 显示行号
                System.out.println("line " + line + ": " + tempString);

                line++;

            }

            reader.close();

        } catch (IOException e) {

            e.printStackTrace();

        } finally {

            if (reader != null) {

                try {

                    reader.close();

                } catch (IOException e1) {
             }}} }
`
2021.1.19
1.**Java中向上取整，向下取整**

向上取整用Math.ceil(double a)

向下取整用Math.floor(double a)

2.**字符串匹配**
匹配的方法
Java在字符串中查找匹配的子字符串
* 具体匹配：

1.indexOf()函数 https://www.cnblogs.com/gzggyy/p/3148610.html
 *  int indexOf(String str) ：返回第一次出现的指定子字符串在此字符串中的索引。
*   int indexOf(String str, int startIndex)：从指定的索引处开始，返回第一次出现的指定子字符串在此字符串中的索引
*   int lastIndexOf(String str) ：返回在此字符串中最右边出现的指定子字符串的索引
*   int lastIndexOf(String str, int startIndex) ：从指定的索引处开始向后搜索，返回在此字符串中最后一次出现的指定子字符串的索引

* 模糊匹配：

2.使用正则表达式
https://www.w3cschool.cn/regexp/x9hf1pq9.html

3.split()方法

**3.list嵌套**
`List<List<Integer>> a=new ArrayList<List<Integer>>();

        List<Integer> b=new ArrayList<Integer>();

        b.add(1);

        b.add(2);

        b.add(3);

        System.out.println(b);

        List<Integer> c=new ArrayList<Integer>();

        c.add(1);

        c.add(2);

        c.add(3);

        System.out.println(c);

        a.add(b);

        a.add(c);

        System.out.println(a);

//输出
[1, 2, 3]
[1, 2, 3]
[[1, 2, 3], [1, 2, 3]]

`

**1.arraycopy**https://www.cnblogs.com/shoshana-kong/p/9260204.html
public static void arraycopy(Object src, int srcPos, Object dest, int destPos, int length)

代码解释:

　　* Object src : 原数组
*    int srcPos : 从元数据的起始位置开始
* 　　Object dest : 目标数组
* 　　int destPos : 目标数组的开始起始位置
* 　　int length  : 要copy的数组的长度 