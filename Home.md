Welcome to the Nucleo-G071RB_EventCounter wiki!

> Note: If you've seen my YouTube video [How to use a Timer Callback to debounce a push button and more!](https://www.youtube.com/watch?v=o0qhmXR5LD0), the TimerCallback back has been updated to include button counting. You can always download the latest [TimerCallback.c](https://github.com/karlyamashita/common_libraries/blob/master/TimerCallback.c) [TimerCallback.h](https://github.com/karlyamashita/common_libraries/blob/master/TimerCallback.h) driver. 

This project will show you how you can use the TimerCallback.c/h driver to count button presses from a mechanical switch using GPIO EXTI. 
Part of the code has a button debounce routine. It will make sure the button has been pressed for at lease 10ms before it increments the button count.

> Even though the NUCLEO has an RC filter on the Blue button, this code will sill work even if the button you use on your own custom PCB has no filters. You can adjust the logic for logic high or low button trigger. 

For this project we will use an NUCLEO-G071RB and count the button presses. When the button is pressed and debounced, it increments a counter. When the button is released, a 1.5 (user adjustable) second timer is started. After there are no additional button presses after 1.5 seconds, the callback is called and prints the button count to the console. The rate of the button presses can be inconsistent as long as each button press are within 1.5 seconds. 

> You can use the TimerCallback in any uC just as long as you have some Systick or User a Timer peripheral to create a timer interrupt, typically every 1ms.

### Register `EventCallback`
Here we register EventCallback. We then call TimerCallbackStartEventCounter with a 1500ms timeout, which will arm the TimerCallback.
```
// PollingInit.c
 TimerCallbackRegisterOnly(&timerCallback, EventCallback);
 TimerCallbackStartEventCounter(&timerCallback, EventCallback, 1500);
```

### Debounce Blue Button
We start a timercallback to debounce the push button
```
// GPIO_Handler.c
void GPIO_IRQ_Handler(uint16_t GPIO_Pin)
{
	GPIO_PinState pinState;

	if(GPIO_Pin == Button_Pin)
	{
		pinState = HAL_GPIO_ReadPin(Button_GPIO_Port, Button_Pin);
		if(!pinState) // pressed
		{
			TimerCallbackTimerStart(&timerCallback, ButtonDebounced, 10, TIMER_NO_REPEAT);
		}
		else // released
		{
			TimerCallbackDisable(&timerCallback, ButtonDebounced);
			LED_On(GPIO_PIN_RESET); // turn off led
		}
	}
}
```
### ButtonDebounced Callback
In ButtonDebounce, we call TimerCallbackIncEventCounter. That will initiate the timeout time, then reset the timeout on each subsequent call to TimerCallbackIncEventCounter. When there is a pause, (1.5s in this case), it'll timeout and call the callback `EventCallback`. 
```
//GPIO_Handler.c
void ButtonDebounced(void)
{
	LED_On(GPIO_PIN_SET); // turn on led to indicate button has been pressed
	TimerCallbackIncEventCounter(&timerCallback, EventCallback);
}
```
### EventCallback
In EventCallback, we just retrieve the event count and print it to the console. We then rearm the event count by calling `TimerCallbackStartEventCounter`
```
// PollingRoutine.c
void EventCallback(void)
{
	char str[UART_DMA_QUEUE_DATA_SIZE] = {0};
	uint32_t eventCount = 0;

	// get event count
	TimerCallbackGetEventCounter(&timerCallback, EventCallback, &eventCount);

	// print even count captured
	sprintf(str, "Event Count= %ld", eventCount);
	UART_DMA_NotifyUser(&uart2_msg, str, strlen(str), true);

	// enable event count again
	TimerCallbackStartEventCounter(&timerCallback, EventCallback, 1500);
}
```



This is an example of pressing the button n amount of times and waiting for the timeout. The FW will print the amount of event/interrupts it counted. Here I pressed the button 2 times then waited 1.5 seconds before it printed the first count. 
<img width="453" height="148" alt="Image" src="https://github.com/user-attachments/assets/b66d43ce-3102-4b3d-92c4-be783e956ef2" /> 