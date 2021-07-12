Adding widgets to a container is a matter of using the widget's respective builder. For example, we use the label_builder for labels and the combo_box builder for comboboxes.

Widgets can be added to all the containers available in the library, with a few differences between them:

### Adding a widget to a page
To add a widget directly to a page we simply pass the reference to the page as a parameter to the widget's builder:

```C++
auto& home = page_man_.add("home");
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
    .rect({ 0.f, pane_one.get().size().width, 0.f, 20.f });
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
    lecui::page_manager page_man_{ *this };

    bool on_layout(std::string& error) override {
        auto& home = page_man_.add("home");

        // add a pane to the "home page"
        lecui::containers::pane_builder pane_one(home, "pane_one");
        pane_one().rect().width(300.f).height(300.f);

        // add label to "pane_one"
        lecui::widgets::label_builder label(pane_one.get(), "my_label");
        label()
            .text("This is a simple label and it's in a pane and we're going to make it long deliberately")
            .rect({ 0.f, pane_one.get().size().width, 0.f, 20.f });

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
The result:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/15.PNG?raw=true" alt="screenshot" width="780"/>

Things to note:
* The label is truncated because it's width was set  to be the same as the pane. So what happens if we choose to make it overlap the pane? Well, let's find out:
```C++
// add label to "pane_one"
lecui::widgets::label_builder label(pane_one.get(), "my_label");
label()
    .text("This is a simple label and it's in a pane and we're going to make it long deliberately")
    .rect({ 0.f, 500.f, 0.f, 20.f });
```

The result:<br/><br/>
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/16.PNG?raw=true" alt="screenshot" width="780"/>

And there we have it: a scroll bar automatically kicks in at pane-level. Magic!