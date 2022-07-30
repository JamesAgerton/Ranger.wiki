# Requirements
* Must animate to indicate hovered/selected
* Must animate to indicate pressed
* Must have an event dispatcher (on unpressed)
* Should receive Nav_Accept interface calls

# Results
![ButtonGif](https://user-images.githubusercontent.com/47922967/181863291-5ab51226-32da-44b9-ae22-38e7748c0937.gif)
## Animation
The post it note effect is achieved by placing an image in a horizontal box with the button. The button is transform sheered to appear like it is peeled up, and different events add or subtract from that sheer amount. The dropshadow is a simple image object with a transparent black brush. The flat left image is adjusted to match the style of the button so no matter what you set the button to look like, it matches on the left part.

![Button_Hierarchy](https://user-images.githubusercontent.com/47922967/181863979-569aaf66-32f7-4f31-b8eb-42a5690adfb1.PNG)

## Event Dispatcher
An event dispatcher allows other widgets to have an event, much like events for default buttons. This way, I can call that dispatcher whenever something happens in the widget (like the button being pressed) and a parent widget can respond to that.