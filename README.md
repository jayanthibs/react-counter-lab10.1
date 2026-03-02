<h3 align="center">React Counter</h3>


This project is a React Advanced Counter application built using useState and useEffect. The counter starts at 0 and displays the current value on the screen. Users can increase or decrease the count using the Increment and Decrement buttons. They can also use the keyboard — pressing the ArrowUp key increases the count and ArrowDown decreases it.

The application includes a custom step value input, which allows the user to control how much the counter changes each time. For example, if the step is set to 5, the counter will increase or decrease by 5 instead of 1.

Every time the count changes, the new value is added to a history array, and all previous counts are displayed on the screen. There is also a Reset button that sets the counter back to 0 and clears the history.

The app automatically saves the current count to localStorage using useEffect, so the value remains even after refreshing the page. Cleanup functions are properly implemented to remove keyboard event listeners and clear timers to prevent memory leaks or unwanted behavior.

This project demonstrates state management, side effects, event handling, localStorage usage, and proper cleanup in React.