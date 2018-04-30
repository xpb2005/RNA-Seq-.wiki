# tail(选项)(参数)

# 选项
# --retry：即是在tail命令启动时，文件不可访问或者文件稍后变得不可访问，都始终尝试打开文件。使用此选项时需要与选项“——follow=name”连用；
# -c<N>或——bytes=<N>：输出文件尾部的N（N为整数）个字节内容；
# -f<name/descriptor>或；--follow<nameldescript>：显示文件最新追加的内容。“name”表示以文件名的方式监视文件的变化。“-f”与“-fdescriptor”等效；
# -F：与选项“-follow=name”和“--retry"连用时功能相同；
# -n<N>或——line=<N>：输出文件的尾部N（N位数字）行内容。
# --pid=<进程号>：与“-f”选项连用，当指定的进程号的进程终止后，自动退出tail命令；
# -q或——quiet或——silent：当有多个文件参数时，不输出各个文件名；
# -s<秒数>或——sleep-interal=<秒数>：与“-f”选项连用，指定监视文件变化时间隔的秒数；
# -v或——verbose：当有多个文件参数时，总是输出各个文件名；
# --help：显示指令的帮助信息；
# --version：显示指令的版本信息。
# 如果表示字节或行数的N值之前有一个”+”号，则从文件开头的第N项开始显示，而不是显示文件的最后N项。

# 实例
# tail file （显示文件file的最后10行）
# tail +20 file （显示文件file的内容，从第20行至文件末尾）
# tail -c 10 file （显示文件file的最后10个字符）

cut(选项)(参数)

 

 
选项

-b：仅显示行中指定直接范围的内容；

-c：仅显示行中指定范围的字符；

-d：指定字段的分隔符，默认的字段分隔符为“TAB”；

-f：显示指定字段的内容；

-n：与“-b”选项连用，不分割多字节字符；

--complement：补足被选择的字节、字符或字段；

--out-delimiter=<字段分隔符>：指定输出内容是的字段分割符；

--help：显示指令的帮助信息；

--version：显示指令的版本信息。
 

参数

文件：指定要进行内容过滤的文件。


实例

1.例如有一个学生报表信息，包含No、Name、Mark、Percent：

cat test.txt

No Name Mark Percent
01 tom 69 91
02 jack 71 87
03 alex 68 98

 

使用 -f 选项提取指定字段：

cut -f 1 test.txt
结果：
No
01
02
03

cut -f2,3 test.txt
结果：
Name Mark
tom 69
jack 71
alex 68
 

--complement 选项提取指定字段之外的列（打印除了第二列之外的列）：

cut -f2 --complement test.txt
结果：
No Mark Percent
01 69 91
02 71 87
03 68 98

# sort命令将文件的每一行作为一个单位，相互比较，比较原则是从首字符向后，依次按ASCII码值进行比较，最后将他们按升序输出。
具体见https://www.cnblogs.com/zhangsubai/p/6861697.html

head  [参数]   【文件】

命令功能

head用来显示档案的开头至标准输出当中，默认head命令打印其相应文件的开头10行。

命令参数

-q    隐藏文件名

-v    显示文件名

-c   显示字节数

-n 显示的行数

使用实例

显示文件的前100个字节


head -c -100  filename 显示除了最后n个字节以外的其他内容

head -n 5   filename   显示文档中的前5行

head -n -5 filename   显示文件除了最后n行以外的其他内容

# tr命令用法见https://www.cnblogs.com/wangkangluo1/archive/2012/05/31/2528059.html
# grep命令用法见http://linux.51yip.com/search/grep
# xargs命令用法见http://man.linuxde.net/xargs  or    https://blog.csdn.net/yangshangwei/article/details/52666202