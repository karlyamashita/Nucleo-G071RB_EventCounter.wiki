Welcome to the Nucleo-G071RB_EventCounter wiki!

This project will show you how you can use the TimerCallback library to count events/interrupts like a GPIO EXTI. A callback is called after the first trigger/event and no more trigger/event has occurred after a set amount of time.

For this project we will use an NUCLEO-G071RB and count the button presses. After there is a pause for 1.5 seconds with no button presses, the callback is called and prints the event count to the console.

  