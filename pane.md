```C++
#include <liblec/lecui/containers/pane.h>
```
The pane is a simple container that makes it easy to make layouts on a page. In the code below we shall add a pane to the page called "home" and we shall set the size of the pane to 300x300 pixels.

```C++
#include <liblec/lecui/containers/page.h>
#include <liblec/lecui/containers/pane.h>
using namespace liblec;

class sample_form : public lecui::form {
    lecui::page_manager _page_man{ *this };

    bool on_layout(std::string& error) override {
        auto& home = _page_man.add("home");

        // add a pane to the "home page"
        lecui::containers::pane_builder pane_one(home, "pane_one");
        pane_one().rect().width(300.f).height(300.f);

        // add widgets to "pane_one" here

        _page_man.show("home");
        return true;
    }

public:
    sample_form() :
        form("Sample Form") {}
};

int main() {
    sample_form form;
    std::string error;
    if (!form.show(error))
        form.message(error);
    return 0;
}
```

Things to note:
1. The pane is added using the pane_builder
2. The pane_builder class takes two parameters: the container to place the pane in and the unique alias of the pane.
3. The pane properties are modified using the () overload, which is a terse way of calling the .specs() method of the pane_builder class.
These two lines of code do exactly the same thing except that the first is more terse, and hence preferred:
```C++
pane_one().rect().width(300.f).height(300.f);
pane_one().specs().rect().width(300.f).height(300.f);
```
4. The () overload and the .specs() method of the pane_builder return <em>a reference to the pane specs</em>.

The code above displays the following form:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/04.PNG?raw=true" alt="screenshot" width="780"/>

Here are important facts about panes:
* panes, by default, have a feint background and light border. These can be manipulated as desired.
* unlike pages, the default usable area in a pane is less than the size of the pane itself (less by 10pixels all-round), as specified in the default value set for the content_margin parameter in the pane_builder constructor. This is by design for aesthetic reasons and also ensures that when pane scroll bars kick in none of the pane's contents are masked with default settings. To change the usable area set the content_margin to what you desire. For example, to make use all the space just set the parameter to 0.

```C++
lecui::containers::pane_builder pane_one(home, "pane_one", 0.f);
```

The screenshot below shows the actual usable area of a pane (red line) when using the defaults:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/05.PNG?raw=true" alt="screenshot" width="780"/>

Adding widgets to containers is discussed [here](https://github.com/alecmus/lecui/wiki/Adding-Widgets).

### Changing a pane's appearance
Changing a pane's appearance is as simple as editing its properties. For example, to change the background color of the pane to white we can do this:
```C++
pane_one().color_fill(lecui::color()
   .red(255)
   .green(255)
   .blue(255));
```
or, alternatively
```C++
pane_one().color_fill()
   .red(255)
   .green(255)
   .blue(255)
   .alpha(255);
```
Note that we do not need to specify the alpha value in the former as we're creating a new color object and all color objects are initialized with an opaque alpha channel (set to 255).

Adding that single line of code results in this form:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/10.PNG?raw=true" alt="screenshot" width="780"/>

To see all the properties that can be modified refer to the lecui [html documentation](https://alecmus.github.io/lecui) or the [in-code XML documentation for panes](https://github.com/alecmus/lecui/blob/master/containers/pane.h).