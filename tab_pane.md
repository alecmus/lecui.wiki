```C++
#include <liblec/lecui/containers/tab_pane.h>
```
The tab pane is a container much like the [pane](https://github.com/alecmus/lecui/wiki/pane) except that it contains tabs that allow switching content within the same space. In the code below we shall add a tab pane to the page called "home" and we shall set the size of the tab pane to 300x300 pixels.

```C++
#include <liblec/lecui/containers/page.h>
#include <liblec/lecui/containers/tab_pane.h>
using namespace liblec;

class sample_form : public lecui::form {
    lecui::page_manager page_man_{ *this };

    bool on_layout(std::string& error) override {
        auto& home = page_man_.add("home");

        // add a tab pane to the "home page"
        lecui::containers::tab_pane_builder pane_one(home, "tab_pane");
        pane_one().rect().width(300.f).height(300.f);

        // add tabs to "tab_pane" here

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
* The tab pane is added using the tab_pane_builder.
* The tab_pane_builder class takes two parameters: the container to place the pane in and the unique alias of the pane.

The code above displays the following form:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/06.PNG?raw=true" alt="screenshot" width="780"/>

Here are important facts about tab panes:
* tab panes, by default, share the same appearance as [panes](https://github.com/alecmus/lecui/wiki/pane) with one important difference: they have another smaller pane above them for tabs, as seen in the screenshot.
* just like regular [panes](https://github.com/alecmus/lecui/wiki/pane), the usable area in a tab-pane is less than the size of the pane itself.
* widgets cannot be added directly to the tab pane, they can only be added to tabs.

To add tabs, we use the tab_builder.

```C++
#include <liblec/lecui/containers/page.h>
#include <liblec/lecui/containers/tab_pane.h>
using namespace liblec;

class sample_form : public lecui::form {
    lecui::page_manager page_man_{ *this };

    bool on_layout(std::string& error) override {
        auto& home = page_man_.add("home");

        // add a tab pane to the "home page"
        lecui::containers::tab_pane_builder tab_pane(home, "tab_pane");
        tab_pane().rect().width(300.f).height(300.f);

        // add tabs to "tab_pane" here
        lecui::containers::tab_builder tab_one(tab_pane, "First");
        lecui::containers::tab_builder tab_two(tab_pane, "Second");
        lecui::containers::tab_builder tab_three(tab_pane, "Third");

        // select the default tab
        tab_pane.select("First");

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
1. The tab is added using the tab_builder (note that the tab_pane_builder is for <em>tab panes</em> but the tab_builder is for <em>tabs</em>).
2. The tab_builder takes two parameters: the tab pane and the name of the tab.

The code above displays the following form:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/07.PNG?raw=true" alt="screenshot" width="780"/>

3. By default, none of the tabs are selected. To set the tab that is selected by default we need to use the .select() method of the tab_pane_builder class. The method takes only one parameter: the name of the tab.
4. Tabs don't use aliases they use names because, unlike aliases, the tab's name is the text that is actually displayed on the tab.

The screenshot below shows the actual usable area of each tab (red line). The reason for this is as explained for regular [panes](https://github.com/alecmus/lecui/wiki/pane):<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/08.PNG?raw=true" alt="screenshot" width="780"/>

Widgets can then be added to each of the tabs the same way they are added to any container. Also note that other containers can be added as well to virtually any depth that the computer's memory allows.

Adding widgets to containers is discussed [here](https://github.com/alecmus/lecui/wiki/Adding-Widgets).