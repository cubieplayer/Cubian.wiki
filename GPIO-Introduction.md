[GPIO](https://www.kernel.org/doc/Documentation/gpio.txt) Stands for "General Purpose Input/Output".
> General Purpose Input/Output (GPIO) is a generic pin on a integrated circuit chip whose behavior (including whether it is an input or output pin) can be controlled / programmed by the user at run time.

There are 67 GPIO pins available on cubieboard. To enable them, you needs to [modify the fex file](http://linux-sunxi.org/GPIO), and compile the kernel and driver with GPIO support, then configure them properly. Fortunately, This has been done since the third release of Cubian.
### Basic usage

***

### External links
1. [GPIO sunxi](http://linux-sunxi.org/GPIO)  