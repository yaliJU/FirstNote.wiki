## Int与Integer的区别
1. Integer是int的包装类，int是一种基本的数据类型。
1. Integer变量必须实例化才能用，而int不用实例化。
1. Integer需要用new在堆上创建对象的实例，而其引用存储在栈上，相当于引用通过指针指向堆上的实例对象。int类型的数据则不用new来创建变量，而是创建一个并非是引用的“自动”变量。这个变量直接存储“值”，并置于栈中。
1. Integer的默认值是null，而int的默认值是0;
## 关于Integer于int的比较
* `Integer i1=new Integer(10);
Integer i2=new Integer(10);
System.out.println(i1==i2);//false`<br>
由于new生成的Integer变量实际是对Integer对象的引用，两个Integer变量之间的比较实际上是对引用的比较，故两个变量的值永远不会相等(new生成的是两个对象，内存地址不同)

* `Integer i1=new Integer(10);
int i2=10;
System.out.println(i1==i2);//true`<br>
new生成的Integer与int比较时，只要两值相等，则结果为true(因为包装类Integer和基本数据类型int比较时，java会自动拆包装为int,然后进行比较，实际上是两个int之间的比较)

* `Integer i1=10;  Integer i2=new Integer(10);  System.out.println(i1==i2)//false`<br>
非new生成的Integer变量与new生成的Integer变量值永远不相等。给一个Integer类型复制一个int类型的时候系统会调用Integer的静态方法valueOf()，也就是说`Integer i1=10`相当于`Integer i1=Integer.valueOf(10)`。具体来看看Integer.valueOf的源码<br>
`public static Integer valueOf(int i) {        if (i >= IntegerCache.low && i <= IntegerCache.high)            return IntegerCache.cache[i + (-IntegerCache.low)];        return new Integer(i);}`<br>
在IntegerCache中cache数组初始化如下，存入了-128 - 127的值<br>
`cache = new Integer[(high - low) + 1];int j = low;for( int k = 0; k < cache.length ; k ++)    cache[k] = new Integer(j ++);`<br>
从上面我们可以知道给Interger 赋予的int数值在-128 - 127的时候，直接从cache中获取，这些cache引用对Integer对象地址是不变的，但是不在这个范围内的数字，则new Integer(i) 这个地址是新的地址，不可能一样的。
* `Integer i = 100;
Integer j = 100;
System.out.print(i == j); //true`<br>
`Integer i = 128;
Integer j = 128;
System.out.print(i == j); //false`<br>
对于两个非new生成的Integer对象，进行比较时，如果两个变量的值在区间-128到127之间，则比较结果为true，如果两个变量的值不在此区间，则比较结果为false。


