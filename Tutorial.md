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
    win.add_widget(new Button("Press Me", my_button_callback));
    win.add_widget(new Slider("Slide Me", my_slider_callback));
    win.show()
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
        if (GuiButton("Press Me")) {
            // code to execute when button clicked
        }
        if (GuiSlider("Slide Me", &slider_value)) {
            // code to execute when slide value changes
        }
    }
    ```

# Example: Converting an Existing Console Application

First, download and run the [OpenWrist Simulator](https://github.com/mahilab/mahi-gui-tut/releases/download/V1.0/OpenWristSim.zip).

```cpp
int main(int argc, char *argv[]) {
    register_ctrl_handler(my_handler);
    int j = 0;                // joint we will tune (0,1,2)
    double kp = 10;           // proportional gain
    double kd = 1;            // derivative gain
    OpenWrist ow;             // OpenWrist interface
    ow.set_enabled(true);     // enable it
    Timer timer(hertz(1000)); // loop timer @ 1000 Hz
    Time t = Time::Zero;      // loop elapsed time
    // trajectory we will tune against
    Waveform traj(Waveform::Square, seconds(2), 30 * DEG2RAD);
    // control loop
    while (!g_stop) {
        double q  = ow.get_position(j);      // current position
        double qd = ow.get_velocity(j);      // current velocity
        double q_ref = traj(t);              // target position
        std::vector<double> Tau  ={0,0,0};   // axis torques {0,0,0}
        Tau[j] = kp * (q_ref - q) - kd * qd; // PD torque
        ow.set_torques(Tau);                 // set all joint torques
        t = timer.wait();                    // wait the end of the loop
    }
    return 0;    
}
```

We need to recompile each time we tune a parameter. We could make it work through console input, but this would be a big pain in the ass.

Desirables:
- Toggle robot enable/disable
- Change joint axis
- Adjust Kp/Kd realtime
- Track other waveforms
- Plot actual/reference positions

## Step 0: Add mahi-gui to Your Project
```shell
git submodule add https://github.com/mahilab/mahi-gui
```
`CMakeLists.txt`
```cmake
add_subdirectory(mahi-gui) 
add_executable(tuner_gui tuner_gui.cpp OpenWrist.hpp OpenWrist.cpp)
target_link_libraries(tuner_gui MEL::MEL mahi::gui)
```

## Step 1: Make a GUI Window

`tuner_gui.cpp`
```cpp
#include <mahi/gui.hpp>
#include <MEL/Core.hpp>
#include <MEL/Math.hpp>
#include "OpenWrist.hpp"
#include <thread>
#include <mutex>

using namespace mahi::gui;
using namespace mel;

class PdTuner : public Application {
public:
    /// Constructor
    PdTuner() : Application(500,500,"PD Tuner") 
    {  
        ImGui::DisableViewports();
    }
    /// Override update from Application, called once per frame (~60 Hz)
    void update() override
    {  
        ImGui::BeginFixed("PD Tuner", {0,0}, {500,500}, ImGuiWindowFlags_NoTitleBar);
        // ...
        ImGui::End();
    }
};

int main(int argc, char const *argv[])
{
    PdTuner tuner;
    tuner.run();
    return 0;
}
```

## Step 2: Add Necessary Member Variables from Console App

```cpp
// Member Variables
OpenWrist ow;
Timer timer = Timer(hertz(1000)); 
Time t = Time::Zero;      
bool enabled = false;
int j = 0;
double kp = 10;
double kd = 1;
Waveform traj = Waveform(Waveform::Square, seconds(2), 30 * DEG2RAD);
```

## Step 3: Create Interface and Hook Up Variables

```cpp
void update() override
{ 
    
    ImGui::BeginFixed("PD Tuner", {0,0}, {500,500}, ImGuiWindowFlags_NoTitleBar);
    if (ImGui::Checkbox("Enable", &enabled))
        ow.set_enabled(enabled);
    ImGui::SliderInt("Joint", &j, 0, 2);
    ImGui::DragDouble("Kp",&kp,0.1f,0,100);
    ImGui::DragDouble("Kd",&kd,0.01f,0,10);    
    if (ImGui::RadioButton("Square", traj.type == Waveform::Square))
        traj.type = Waveform::Square;
    ImGui::SameLine();
    if (ImGui::RadioButton("Sin", traj.type == Waveform::Sin))
        traj.type = Waveform::Sin;
    ImGui::End();
}
```

## Step 4: Add a Plot

```cpp
// Member Variables
...
ImGui::PlotInterface plot;
std::vector<ImGui::PlotItem> items;
```

```cpp
PdTuner() : Application(500,500,"PD Tuner") 
{  
    ImGui::DisableViewports();
    plot.xAxis.minimum = 0;   plot.xAxis.maximum = 10;
    plot.yAxis.minimum = -50; plot.yAxis.maximum = 50;
    items.resize(2);
    items[0].color = Grays::Gray50;
    items[0].data.reserve(20000);
    items[1].color = Blues::DeepSkyBlue;
    items[1].data.reserve(20000);
}
```

We probably want a rolling plot, so add a small helper function:

```cpp
void roll_point(ImGui::PlotItem& item, Time t, double rads) {
    float tmod = fmod(t.as_seconds(), 10);
    float degs = rads * mel::RAD2DEG;
    if (!item.data.empty() && tmod < item.data.back().x)
        item.data.clear();
    item.data.push_back({tmod, degs});
}
```

```cpp
void update() override {
    ...
    items[1].color = j == 0 ? Reds::Crimson : j == 1 ? Greens::Chartreuse : Blues::DeepSkyBlue;
    ImGui::Plot("Position", plot, items);
    ImGui::End();
}
```

## Step 5.1: Add In Control (The Wrong Way)
```cpp
void update() override
{ 
    double q  = ow.get_position(j);      // current position
    double qd = ow.get_velocity(j);      // current velocity
    double q_ref = traj(t);              // target position
    std::vector<double> Tau = {0,0,0};   // axis torques {0,0,0}
    Tau[j] = kp * (q_ref - q) - kd * qd; // PD torque
    ow.set_torques(Tau);                 // set all joint torques
    t = timer.wait();                    // wait the end of the loop
    roll_point(items[0], t, q_ref);
    roll_point(items[1], t, q);
    ...
}
```

## Step 5.2: Add In Control (The Almost Right Way)

We want our control code to run in parallel with out GUI code, but way faster. So, put it in a thread:

```cpp
// Member Variables
...
std::thread control_thread;
std::atomic_bool stop = false;
```

```cpp
void control_loop() {
    while(!stop) {
        double q  = ow.get_position(j);
        double qd = ow.get_velocity(j);
        double q_ref = traj(t);
        double tau = kp * (q_ref - q) - kd * qd;
        std::vector<double> Tau(3,0);
        Tau[j] = tau;
        ow.set_torques(Tau);
        roll_point(items[0], t, q_ref);
        roll_point(items[1], t, q);
        t = timer.wait();
    }
}
```

```cpp
PdTuner() : Application(500,500,"OpenWrist GUI") {
    ...
    control_thread = std::thread(&PdTuner::control_loop, this);
}
```

```cpp
~PdTuner() {
    stop = true;
    control_thread.join();
}
```

## Step 5.3: Add in Control (The Right Way)

This may appear to work and be correct, but we have committed a cardinal sin: not protecting shared data! Move data or use a mutex to protect shared variables:

```cpp
// Member Variables
...
std::mutex mtx;
```

```cpp
void control_loop() {
    /// move these variables here so we don't have to worry about them
    Timer timer = Timer(hertz(1000)); 
    Time t = Time::Zero;    
    while(!stop) {
        mtx.lock();
        double q  = ow.get_position(j);
        ...
        roll_point(items[1], t, q);
        mtx.unlock();
        t = timer.wait(); // DO NOT LOCK YOUR TIMER, YOU'LL STARVE UPDATE
    }
}
```

```cpp
void update() override
{ 
    mtx.lock();
    ImGui::BeginFixed("PD Tuner", {0,0}, {500,500}, ImGuiWindowFlags_NoTitleBar);
    ...
    ImGui::End();
    mtx.unlock();
}
```

One last thing: I used mutex.lock/unlock explicitly here, but you should always prefer using std::lock_guard! Instead of this ...

```cpp
mtx.lock()
// protected region
mtx.unlock();
```
Do this ...
```cpp
{
    std::lock_guard<std::mutex> lock(mtx);
    // protected region, mutex locked with lock goes out of scope
}
```

## Step 6: Disable the Console and Add an Icon (Because Why Not)

```cpp
#define MAHI_GUI_NO_CONSOLE // define this before including mahi-gui
#include <mahi/gui.hpp>
...
```

For the icon:

- Make `ow.ico` from `ow.png` with an [online converter](https://www.icoconverter.com/)
- Add a file called `ow.rc` with the following contents:

    ```
    GLFW_ICON               ICON            "ow.ico"
    ```
- Add `ow.rc` as a source file in your `CMakeLists.txt`:
    ```cmake
    add_executable(control_gui control_gui.cpp OpenWrist.hpp OpenWrist.cpp ow.rc)
    ```

# Bringing It All Together
`CmakeLists.txt`
```cmake
cmake_minimum_required(VERSION 3.0.0)
project(mahiguitut VERSION 0.1.0)

find_package(MEL REQUIRED) # MEL
add_subdirectory(mahi-gui) # mahi-gui

# console tuner
add_executable(tuner_console tuner_console.cpp OpenWrist.hpp OpenWrist.cpp)
target_link_libraries(tuner_console MEL::MEL)

# gui tuner
add_executable(tuner_gui tuner_gui.cpp OpenWrist.hpp OpenWrist.cpp ow.rc)
target_link_libraries(tuner_gui MEL::MEL mahi::gui)
```
`tuner_gui.cpp`
```cpp
#define MAHI_GUI_NO_CONSOLE
#include <mahi/gui.hpp>
#include <MEL/Core.hpp>
#include <MEL/Math.hpp>
#include "OpenWrist.hpp"
#include <thread>
#include <mutex>

using namespace mahi::gui;
using namespace mel;

class PdTuner : public Application {
public:
    /// Constructor
    PdTuner() : Application(500,500,"PD Tuner") 
    { 
        ImGui::DisableViewports();
        plot.xAxis.minimum = 0;   plot.xAxis.maximum = 10;
        plot.yAxis.minimum = -50; plot.yAxis.maximum = 50;
        items.resize(2);
        items[0].color = Grays::Gray50;
        items[0].data.reserve(20000);
        items[1].color = Blues::DeepSkyBlue;
        items[1].data.reserve(20000);
        control_thread = std::thread(&PdTuner::control_loop, this);
    }

    void roll_point(ImGui::PlotItem& item, Time t, double rads) {
        float tmod = fmod(t.as_seconds(), 10);
        float degs = rads * mel::RAD2DEG;
        if (!item.data.empty() && tmod < item.data.back().x)
            item.data.clear();
        item.data.push_back({tmod, degs});
    }

    ~PdTuner() {
         stop = true;
         control_thread.join();
     }

    /// Override update from Application, called once per frame
    void update() override
    { 
        std::lock_guard<std::mutex> lock(mtx);
        ImGui::BeginFixed("PD Tuner", {0,0}, {500,500}, ImGuiWindowFlags_NoTitleBar);
        if (ImGui::Checkbox("Enable", &enabled))
            ow.set_enabled(enabled);
        ImGui::SliderInt("Joint", &j, 0, 2);
        ImGui::DragDouble("Kp",&kp,0.1f,0,100);
        ImGui::DragDouble("Kd",&kd,0.01f,0,10);    
        if (ImGui::RadioButton("Square", traj.type == Waveform::Square))
            traj.type = Waveform::Square;
        ImGui::SameLine();
        if (ImGui::RadioButton("Sin", traj.type == Waveform::Sin))
            traj.type = Waveform::Sin;
        items[1].color = j == 0 ? Reds::Crimson : j == 1 ? Greens::Chartreuse : Blues::DeepSkyBlue;
        ImGui::Plot("Position", plot, items);
        ImGui::End();
    }

    void control_loop() {
        Timer timer = Timer(hertz(1000)); 
        Time t = Time::Zero;    
        while(!stop) {
            {
                std::lock_guard<std::mutex> lock(mtx);
                double q  = ow.get_position(j);
                double qd = ow.get_velocity(j);
                double q_ref = traj(t);
                double tau = kp * (q_ref - q) - kd * qd;
                std::vector<double> Tau(3,0);
                Tau[j] = tau;
                ow.set_torques(Tau);
                roll_point(items[0], t, q_ref);
                roll_point(items[1], t, q);
            }
            t = timer.wait();
        }
    }

    // Member Variables
    OpenWrist ow;    
    bool enabled = false;
    int j = 0;
    double kp = 10;
    double kd = 1;
    Waveform traj = Waveform(Waveform::Square, seconds(2), 30 * DEG2RAD);
    ImGui::PlotInterface plot;
    std::vector<ImGui::PlotItem> items;
    std::thread control_thread;
    std::atomic_bool stop = false;
    std::mutex mtx;
};

int main(int argc, char const *argv[])
{
    PdTuner tuner;
    tuner.run();
    return 0;
}
```