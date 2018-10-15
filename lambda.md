## lambda argument_list: expression
### argument_list
* a, b
* a=1, b=2
* *args
* **kwargs
* a, b=1, *args
* 空
### expression
* 1
* None
* a + b
* sum(a)
* 1 if a >10 else 0

### 下面是一些lambda函数示例：
* lambda x, y: x*y；函数输入是x和y，输出是它们的积x*y
* lambda:None；函数没有输入参数，输出是None
* lambda *args: sum(args); 输入是任意个数的参数，输出是它们的和(隐性要求是输入参数必须能够进行加法运算)
* lambda **kwargs: 1；输入是任意键值对参数，输出是1