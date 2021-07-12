Asynchronous event driven programming is at the heart of the lecui library. All widgets have various events that can be handled, e.g. the click event.

To add an event handler to a widget we need to pass a lambda function to the relevant event property.

```C++
lecui::widgets::label_builder label(home);
label()
    .text("This is a simple label")
    .rect({ 10.f, home.size().width - 10.f, 10.f, 30.f })
    .events().action = [this]() { message("Label event handler called!"); };
```

Here we have added an action handler to the label. According to the [embedded XML documentation](https://github.com/alecmus/lecui/blob/master/widgets/widget.h) the handler is called when either the space bar or enter key is pressed, or if the widget is clicked.

The result:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/20.PNG?raw=true" alt="screenshot" width="500"/>

Things to note:
* Action handlers are added through the .events() property
* Action handlers are lambda functions
* When a widget has no action handler it is <em>static</em>, i.e. it will not respond to mouse movements, tab key nativation etc. After an event handler it added the widget comes alive and becomes <em>active</em>, responding to input.