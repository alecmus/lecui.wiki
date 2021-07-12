### Form Size
```C++
#include <liblec/lecui/controls.h>
```
To manipulate the form's size we need to use the dimensions class. It's found in the controls.h header. According to the [embedded XML documentation](https://github.com/alecmus/lecui/blob/master/controls.h), the best place to do this manipulation is in an override of the on_initialize() method.
```C++
bool on_initialize(std::string& error) override {
    lecui::dimensions dim_(*this);
    dim_.set_size({ 500, 300 });
    dim_.set_minimum({ 200, 200 });
    return true;
}
```
This makes a form with a size of 500x300 pixels. When the form is resized, the minimum allowed size if 200x200 pixels. If we do not specify this minimum size the library sets a default for us. It is recommended that you set this explicitly for maximum control over your design.

It is generally a good idea to declare an in-class variable for this manipulation as shown in the code below.
```C++
#include <liblec/lecui/controls.h>
#include <liblec/lecui/containers/page.h>
#include <liblec/lecui/widgets/label.h>
using namespace liblec;

class sample_form : public lecui::form {
    lecui::page_manager page_man_{ *this };

bool on_initialize(std::string& error) override {
    lecui::dimensions dim_(*this);
    dim_.set_size({ 500, 300 });
    dim_.set_minimum({ 200, 200 });
    return true;
}

    bool on_layout(std::string& error) override {
        auto& home = page_man_.add("home");

        lecui::widgets::label_builder label(home);
        label()
            .text("This is a simple label")
            .rect({ 10.f, home.size().width - 10.f, 10.f, 30.f });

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
<img src="https://github.com/alecmus/files/blob/master/liblec/lecui/tutorial/18.PNG?raw=true" alt="screenshot" width="500"/>
