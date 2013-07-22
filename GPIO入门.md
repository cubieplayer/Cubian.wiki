[GPIO](https://www.kernel.org/doc/Documentation/gpio.txt)的意思是"通用输入输出接口"。
> GPIO是在集成电路上的一个可在运行时被用户编程控制的引脚。

在Cubieboard上一共有67个GPIO引脚。 要启用它们，你需要编译支持GPIO的内核和相关驱动,并用sunxi-tools工具(源代码地址https://github.com/linux-sunxi/sunxi-tools/ 相关使用说明:http://linux-sunxi.org/Sunxi-tools)修改/boot/script.bin文件,script.bin是机器友好的二进制文件,我们可以用sunxi-tools的bin2fex命令将script.bin转换成文本文件编辑,完成后再用fex2bin转换回script.bin文件并重启系统即可,其中各种fex功能定义请参考http://linux-sunxi.org/Fex_Guide#FEX_Description 和 http://linux-sunxi.org/GPIO  建议定义的针脚名称和实际的2个引出针排u14,和u15的针脚定义一致,方便编程和外接设备。 幸运的是， 这些事情都在Cubian第三版中完成了。

### 入门

***
要使用GPIO，首先你需要知道引脚在那里。我已经做好了一副图。你将会在图上找到引脚代码，我们使用这个代码来激活相应的引脚。  建议修改针脚定义图和script.bin文件,使针脚名称和实际一致.
[![GPIO 引脚图](https://raw.github.com/cubieplayer/static_files/gh-pages/images/gpio_defination_small.jpg)](https://raw.github.com/cubieplayer/static_files/gh-pages/images/gpio_defination_large.jpg "点击放大")  
现在我们想激活PG9这个GPIO引脚。 从图中我们知道引脚代码是17。  
* 首先，我们需要激活引脚  
```text
cubie@Cubian:~$ echo 17 > /sys/class/gpio/export
cubie@Cubian:~$ ls /sys/class/gpio/
export  gpio17_pg9  gpiochip1  unexport
```
这代表我们已经成功激活PG9这个GPIO引脚。   
* 接下来，我们需要配置引脚的工作模式。一个GPIO引脚可以工作在 **输入模式** 或 **输出模式** 下。现在，我们想让 **PG9** 工作在输出模式。  
```text
cubie@Cubian:~$ echo out > /sys/class/gpio/gpio17_pg9/direction
```
你现在应该可以获取引脚的值了。    
```text
cubie@Cubian:~$ cat /sys/class/gpio/gpio17_pg9/value 
0
```
这就是说引脚默认是在 **LOW** 的状态.  
![GPIO PG9 Low status](https://raw.github.com/cubieplayer/static_files/gh-pages/images/gpio_pg9_low.gif)  
* 现在，你可以轻易控制引脚是 **LOW** 或者 **HIGH** 的状态了.要使引脚到 **HIGH** ，执行
```text
cubie@Cubian:~$ echo 1 > /sys/class/gpio/gpio17_pg9/value 
```
![GPIO PG9 Low status](https://raw.github.com/cubieplayer/static_files/gh-pages/images/gpio_pg9_high.gif)    
另外，要使引脚工作在输入模式, 执行
```text
echo in > /sys/class/gpio/gpio17_pg9/direction
```

### 延伸阅读
1. [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation)
2. [Inputs](http://www.thebox.myzen.co.uk/Tutorial/Inputs.html)