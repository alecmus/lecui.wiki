Widgets cannot be added directly on the form; they can only be placed within containers. There are various containers in the library and we shall briefly look at each one.

## The lecui page
```C++
#include <liblec/lecui/containers/page.h>
```
The page is the only container that can be added directly to the form. Other containers and widgets can then be added to a page. To add a page to a form we need to use the page manager. Since we typically use the page manager in various places in our code it is recommended to declare a page manager member variable in our form class. The page manager class constructor only takes on parameter, a reference to the form.

We add a page to the form by calling the .add() method of the page_manager class. The .add() method takes only one parameter, the page's alias. The alias uniquely identifies the page and has to be unique. After we add the page we can add widgets to it (and/or other containers). To make the page visible we have to call the .show() method of the page_manager class and pass the page's alias to it.

```C++
#include <liblec/lecui/containers/page.h>
using namespace liblec;

class sample_form : public lecui::form {
    lecui::page_manager page_man_{ *this };

    bool on_layout(std::string& error) override {
        auto& home = page_man_.add("home");

        // add widgets to "home" page here

        page_man_.show("home");
        return true;
    }

public:
    sample_form() :
        form("Sample Form") {}
};

int main() {
    sample_form form_;
    std::string error;
    if (!form_.show(error))
        form_.message(error);
    return 0;
}
```

The code above displays the following form:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/02.PNG?raw=true" alt="screenshot" width="780"/>

Here are important facts about pages:
* Only one page can be displayed at a time using the .show() method in the page_manager class. Each time the .show() method is called the previously visible page is hidden and the new one is displayed.
* A page takes up the entire form except for the title-bar.
* When the form is resized the page is resized as well to match the form's new size.
* A page has neither a visible border nor a background.
* When widgets overlap the page's visible area scroll bars kick in automatically.

The screenshot below shows the actual position of the page on the form(red line):<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/03.PNG?raw=true" alt="screenshot" width="780"/>

Adding widgets to containers is discussed [here](https://github.com/alecmus/lecui/wiki/Adding-Widgets).

## The lecui pane
```C++
#include <liblec/lecui/containers/pane.h>
```
The pane is a simple container that makes it easy to make layouts on a page. In the code below we shall add a pane to the page called "home" and we shall set the size of the pane to 300x300 pixels.

```C++
#include <liblec/lecui/containers/page.h>
#include <liblec/lecui/containers/pane.h>
using namespace liblec;

class sample_form : public lecui::form {
    lecui::page_manager page_man_{ *this };

    bool on_layout(std::string& error) override {
        auto& home = page_man_.add("home");

        // add a pane to the "home page"
        lecui::containers::pane_builder pane_one(home, "pane_one");
        pane_one().rect().width(300.f).height(300.f);

        // add widgets to "pane_one" here

        page_man_.show("home");
        return true;
    }

public:
    sample_form() :
        form("Sample Form") {}
};

int main() {
    sample_form form_;
    std::string error;
    if (!form_.show(error))
        form_.message(error);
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
* unlike pages, the usable area in a pane is less than the size of the pane itself. This is by design for aesthetic reasons and also ensures that when pane scroll bars kick in none of the pane's contents are masked.

The screenshot below shows the actual usable area of a pane (red line):<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/05.PNG?raw=true" alt="screenshot" width="780"/>