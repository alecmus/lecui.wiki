Asynchronous event driven programming is at the heart of the lecui library. There are various kinds of events that can be handled.

## Widget Events
All widgets have various events that can be handled, e.g. the click event.

To add an event handler to a widget we need to pass a lambda function to the relevant event property.

```C++
auto& label = widgets::label::add(home);
label
    .text("This is a simple label")
    .rect(rect()
        .left(10.f)
        .right(home.size().get_width() - 10.f)
        .top(10.f)
        .bottom(30.f))
    .events().action = [this]() { message("Label event handler called!"); };
```

Here we have added an action handler to the label. According to the [embedded XML documentation](https://github.com/alecmus/lecui/blob/master/widgets/widget.h) the handler is called when either the space bar or enter key is pressed, or if the widget is clicked.

The result:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/20.PNG?raw=true" alt="screenshot" width="377"/>

Things to note:
* Action handlers are added through the .events() property
* Action handlers are lambda functions
* When a widget has no action handler it is <em>static</em>, i.e. it will not respond to mouse movements, tab key navigation etc. After an event handler it added the widget comes alive and becomes <em>active</em>, responding to input.

## Form Events
The form class has various events for which handlers can be defined.

### caption event
The caption event is called when the form's caption receives an action (a click, enter key or space bar). The event is set through the .caption member in the form_events class.
```C++
events().caption = [this]() { message("Form caption clicked!"); };
```

### drop_files event
The drop_files event is called when files are dropped on the form through a drag and drop operation from the operating system's file system. Refer to either the lecui [html documentation](https://alecmus.github.io/lecui) or the [in-code XML documentation](https://github.com/alecmus/lecui/blob/master/form.h) for more details.
```C++
events().drop_files = [this](const std::string& file) { message("Receiving file: " + file); };
```
The drop_files handler has only one parameter, the full path to the file.

The result:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/21.PNG?raw=true" alt="screenshot" width="399"/>

### receive_data event
The receive_data event is called when data is sent from another lecui app using the .send_data() method in the instance_manager class.
```C++
events().receive_data = [this](const std::string& data) { message("Data received: " + data); };
```
The result:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/22.PNG?raw=true" alt="screenshot" width="408"/>

For other events refer to the [html documentation](https://alecmus.github.io/lecui) or the [in-code XML documentation](https://github.com/alecmus/lecui/blob/master/form.h)