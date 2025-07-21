Welcome to the Nucleo-G071RB_EventCounter wiki!

The TimerCallback library has been updated to count events/triggers. 

This project will show you how you can use the TimerCallback library to count events/interrupts like a GPIO EXTI. A callback is called after the first trigger/event and no more trigger/event has occurred after a set amount of time.

For this project we will use an NUCLEO-G071RB and count the button presses. After there is a pause for 1.5 seconds with no button presses, the callback is called and prints the event count to the console.

Also, part of the code has a button debounce routine. It will make sure the button has been pressed for at lease 10ms before it increments the event count.

This is an example of pressing the button n amount of times and waiting for the timeout. Then the FW will print the amount of event/interrupts it counted.  
<img width="453" height="148" alt="Image" src="https://github.com/user-attachments/assets/b66d43ce-3102-4b3d-92c4-be783e956ef2" /> 