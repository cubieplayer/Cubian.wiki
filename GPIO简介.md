[GPIO](https://www.kernel.org/doc/Documentation/gpio.txt)的意思是"通用输入输出接口"。
> GPIO是在集成电路上的一个可在运行时被用户编程控制的引脚。

在Cubieboard上一共有67个GPIO引脚。 要启用它们，你需要[修改fex文件](http://linux-sunxi.org/GPIO)， 并编译支持GPIO的内核和相关驱动, 然后正确的配置它们。 幸运的是， 这些事情都在Cubian第三版中完成了。

### Basic usage

***
To use GPIO,the first thing you need to know is where to find those pins. I made a map for you. You will find a PIN number in the map which we use to activate the GPIO.  
[![GPIO Pins Map](https://raw.github.com/cubieplayer/static_files/gh-pages/images/gpio_defination_small.jpg)](https://raw.github.com/cubieplayer/static_files/gh-pages/images/gpio_defination_large.jpg "click to enlarge")  
Let's say we want to activate the GPIO named PG9. From the map we know it's PIN number is 17.  
* First, we need to activate the GPIO  
```text
cubie@Cubian:~$ echo 17 > /sys/class/gpio/export
cubie@Cubian:~$ ls /sys/class/gpio/
export  gpio17_pg9  gpiochip1  unexport
```
This indicates we activates the GPIO PIN PG9 successfully.  
* Then configure the working model.A GPIO pin can works in **input model** or **outpt model**.Now we want **PG9** working at output model.  
```text
cubie@Cubian:~$ echo out > /sys/class/gpio/gpio17_pg9/direction
```
You should be able to get the value now.  
```text
cubie@Cubian:~$ cat /sys/class/gpio/gpio17_pg9/value 
0
```
It told you the pin is in **LOW** status by default.  
![GPIO PG9 Low status](https://raw.github.com/cubieplayer/static_files/gh-pages/images/gpio_pg9_low.gif)  
* Now, you are able to control the pin to **LOW** or **HIGH** easily.To change to **HIGH**, just execute
```text
cubie@Cubian:~$ echo 1 > /sys/class/gpio/gpio17_pg9/value 
```
![GPIO PG9 Low status](https://raw.github.com/cubieplayer/static_files/gh-pages/images/gpio_pg9_high.gif)    
To change the pin to input model, just execute
```text
echo in > /sys/class/gpio/gpio17_pg9/direction
```

### Further Reading
1. [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation)
2. [Inputs](http://www.thebox.myzen.co.uk/Tutorial/Inputs.html)