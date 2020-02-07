# What is mahi-gui

- a small wrapper for `GLFW`, `GLAD`, and `Dear ImGui`
- other features: json, native file dialogs, coroutines, events, ImGui extension methods

## What is ImGui?

- ImGui stands for **Immediate Mode GUI**
- Immediate vs. Retained Mode (also see this [video](https://www.youtube.com/watch?v=Z1qyvQsjK5Y&feature=youtu.be)):
- Retained Mode (e.g. `Qt`, `wxwidgets`, `gtk`):
    - very object-oriented API
    - setup all widgets at compile time
    - hook up callbacks
    - you don't do the "updating"
    - pain in the butt to write, difficult to prototype quickly
    ```cpp
    Window win = new Window();
    win->add_widget(new Button("Press Me", my_button_callback));
    win->add_widget(new Slider("Slide Me", my_slider_callback));
    win->show()
    ```
    ```cpp
    void my_button_callback() {
        /// code to execute when button clicked
    }
    
    void my_slider_callback(float slider_value) {
        /// code to execute when slider value changes
    }
    ```
- Immediate Mode (e.g. `Dear ImGui`, `Nuclear`)
    - function oriented API
    - create widgets on the fly
    - no callbacks, handle GUI changes at the call site
    - you control the updating
    - simpler to write, great for rapid prototyping
    ```cpp
    float slider_value;
    // called on a regular basis
    void update() {
        if (Button("Press Me")) {
            // code to execute when button clicked
        }
        if (Slider("Slide Me", &slider_value)) {
            // code to execute when slide value changes
        }
    }
    ```
