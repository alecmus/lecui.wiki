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

The diagram below shows the actual position of the page on the form by using a red line:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/03.PNG?raw=true" alt="screenshot" width="780"/>

Adding widgets to containers is discussed [here](https://github.com/alecmus/lecui/wiki/Adding-Widgets).