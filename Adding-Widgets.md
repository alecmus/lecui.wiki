Adding widgets to a container is a matter of using the widget's respective builder. For example, we use the label_builder for labels and the combo_box builder for comboboxes.

Widgets can be added to all the containers available in the library, with a few differences between them:

### Adding a widget to a page
To add a widget directly to a page we simply pass the reference to the page as a parameter to the widget's builder:

```C++
auto& home = _page_man.add("home");
lecui::widgets::label_builder label(home);
```

### Adding a widget to a pane
To add a widget to a pane we need to pass a reference to the pane's page as a parameter to the widget's builder. To get this reference we use the pane_builder's .get() method:

```C++
// add a pane to the "home page"
lecui::containers::pane_builder pane_one(home, "pane_one");
pane_one().rect().width(300.f).height(300.f);

// add label to "pane_one"
lecui::widgets::label_builder label(pane_one.get(), "my_label");
label()
    .text("This is a simple label and it's in a pane")
    .rect()
    .width(pane_one.get().size().get_width())
    .height(20.f);
```

Things to note:
* We use the .get() method of the pane_builder to get a reference to the pane's "page"
* When adding widgets to a container the coordinates we use are relative to that container (not the parent page, and certainly not the form). Therefore, (0, 0) refers to the top-left corner of the pane's usable area NOT the top left of the page that the pane is in, and not the top left corner of the form. This is very important to understand.
* The pane has a margin around it by design and so we do not need to add a margin ourselves like we do when adding widgets or containers to the parent page. This is why 0.f is used for both the x and y coordinates for the label.

Let's place the full code here and show how the result looks:
```C++
#include <liblec/lecui/containers/page.h>
#include <liblec/lecui/containers/pane.h>
#include <liblec/lecui/widgets/label.h>
using namespace liblec;

class sample_form : public lecui::form {
    lecui::page_manager _page_man{ *this };

    bool on_layout(std::string& error) override {
        auto& home = _page_man.add("home");

        // add a pane to the "home page"
        lecui::containers::pane_builder pane_one(home, "pane_one");
        pane_one().rect().width(300.f).height(300.f);

        // add label to "pane_one"
        lecui::widgets::label_builder label(pane_one.get(), "my_label");
        label()
            .text("This is a simple label and it's in a pane and we're going to make it long deliberately")
            .rect()
            .width(pane_one.get().size().get_width())
            .height(20.f);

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
The result:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/15.PNG?raw=true" alt="screenshot" width="780"/>

Things to note:
* The label is truncated because it's width was set  to be the same as the pane. So what happens if we choose to make it overlap the pane? Well, let's find out:
```C++
// add label to "pane_one"
lecui::widgets::label_builder label(pane_one.get(), "my_label");
label()
    .text("This is a simple label and it's in a pane and we're going to make it long deliberately")
    .rect()
    .width(500.f)
    .height(20.f);
```

The result:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/16.PNG?raw=true" alt="screenshot" width="780"/>

And there we have it: a scroll bar automatically kicks in at pane-level. Magic!

### Adding a widget to a tab pane
Widgets can be added to a tab by using the tab_builder's .get() method in much the same way they are added to regular panes:
```C++
#include <liblec/lecui/containers/page.h>
#include <liblec/lecui/containers/tab_pane.h>
#include <liblec/lecui/widgets/label.h>
using namespace liblec;

class sample_form : public lecui::form {
    lecui::page_manager _page_man{ *this };

    bool on_layout(std::string& error) override {
        auto& home = _page_man.add("home");

        // add a tab pane to the "home page"
        lecui::containers::tab_pane_builder tab_pane(home, "tab_pane");
        tab_pane().rect().width(300.f).height(300.f);

        // add tabs to "tab_pane" here
        lecui::containers::tab_builder tab_one(tab_pane, "First");

        // add label to "tab_one"
        lecui::widgets::label_builder label(tab_one.get(), "my_label");
        label()
            .text("This is a simple label. We've placed it in a tab and it is long, deliberately")
            .rect()
            .width(500.f)
            .height(20.f);

        lecui::containers::tab_builder tab_two(tab_pane, "Second");
        lecui::containers::tab_builder tab_three(tab_pane, "Third");

        // select the default tab
        tab_pane.select("First");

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
The result:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/17.PNG?raw=true" alt="screenshot" width="780"/>

The line of interest here is this one:
```C++
lecui::widgets::label_builder label(tab_one.get(), "my_label");
```
This is where we add the label to the first tab. It's important to understand that we don't add widgets to a tab pane but to a tab.