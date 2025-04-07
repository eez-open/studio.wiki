# LVGL

## What is difference between "LVGL" and "LVGL with EEZ Flow" project templates?

When creating a new LVGL project there are two main options:

![image](https://github.com/eez-open/studio/assets/449788/b9dc6d7a-f9db-4f9b-985a-e4e48e879c0b)

The difference between these templates is that one uses [EEZ Flow](https://www.envox.eu/eez-studio-docs/13-eez-flow/) and the other does not. 

With EEZ Flow you can implement basic logic of your application, like changing screens, setting widget properties and working with variables. When you decide to use EEZ Flow please note that you must link with the [eez-framework](https://github.com/eez-open/eez-framework) library.

If you don't want to use EEZ-Flow you can still define variables that can update Widget content and user actions that can be attached to event handlers. 

## How to integrate with my existing C/C++ project?

- Build the project with EEZ Studio - there is a Build icon in toolbar.

  Source files will be placed by default in folder `src/ui` relative to the your `eez-project` file. This can be changed in "Settings - Build".

- Add generated source files into your project C++ project. If EEZ Flow is used then C++ compilation is required.
- During setup, after `lv_init()`, call `ui_init()` declared in `src/ui/ui.h`
- During loop, after `lv_task_handler()` or `lv_timer_handler()`, call  `ui_tick()`

## How variables and user actions works in project **without** EEZ Flow?

Check the [native-interface-lvgl-no-flow](https://github.com/eez-open/native-interface-lvgl-no-flow) example. There is a Readme file with the explanations:

![image](https://github.com/eez-open/studio/assets/449788/a6415b6c-b2d9-4a07-85bf-c7b692d2300f)

## How native variables and native user actions works in project **with** EEZ Flow?

Check the [native-interface-lvgl-with-flow](https://github.com/eez-open/native-interface-lvgl-with-flow) example. There is a Readme file with the explanations:

![image](https://github.com/eez-open/studio/assets/449788/84c8c26c-e966-42c5-8010-2367e5eb75c4)

## What does native stand for? What's the opposite thing?

Native stands for "implemented in C or C++" - i.e. not managed/implemented by the [EEZ Flow](https://www.envox.eu/eez-studio-docs/13-eez-flow/) engine. 

We support "native variables" where get variable and set variable functions must be implemented in C or C++ by you as opposed to the flow variables where they are managed by the flow engine (still you can access these variables from your native, i.e. C or C++ code). 

Also, we support "native user actions" where action is implemented in C or C++ as opposed to the user actions that are implemented by using EEZ Flow.

## After adding a Button to the page, on clicking it the properties in general tab show only name, no field for label is there.

You need to add Label as a child to Button like this:

![image](https://github.com/eez-open/studio/assets/449788/93ca27b0-bff6-4d45-9356-4b88c32a0a65)

[lvgl_button_test.zip](https://github.com/eez-open/studio/files/15404281/lvgl_button_test.zip)

## Why I'm getting "fatal error: lvgl/lvgl.h: No such file or directory" when compiling Studio generated source files?

Depending on the build system/configuration, `lvgl.h` can be included either as `lvgl/lvgl.h` or just `lvgl.h` (when `LV_LVGL_H_INCLUDE_SIMPLE` is defined). There is an option in Settings - Build to select this for generated files:

![image](https://github.com/eez-open/studio/assets/449788/cf4a54bf-03e4-4dae-98d6-5813cbf1e0a9)

## How to fix an error "undefined reference to `native_vars`" in file `/eez/core/value.cpp`?

You are missing either `flow_def.c` or `//${eez-studio LVGL_NATIVE_VARS_TABLE_DEF}` inside that file:

![image](https://github.com/eez-open/studio/assets/449788/ee346022-2474-4fb2-9ccb-d63751e63ef9)

When you create a new "LVGL with EEZ Flow" project everything is already there. But, if you opened some old project it is possible that something is missing. Also if you converted LVGL project without EEZ Flow support by click this:

![image](https://github.com/eez-open/studio/assets/449788/d455333f-2e32-48ea-9027-1303433f1605)

then you will not have correct file templates (this is already reported [#366](https://github.com/eez-open/studio/issues/366) and [#377](https://github.com/eez-open/studio/issues/377)). So, to be sure that everything is there you can copy all the file templates from a newly created project and paste it into your project:

![copy_file_templates](https://github.com/user-attachments/assets/3c69fca6-2388-4817-b1e0-aa89d7cb0605)


## How to fix an error "ui.c:7:1: error: unknown type name 'ActionExecFunc'"?

- Make sure you do have a most recent file templates from which source code is generated - [check the previous question](https://github.com/eez-open/studio/wiki/Q&A#how-to-fix-an-error-undefined-reference-to-native_vars-in-file-eezcorevaluecpp).
- Make sure you define EEZ_FOR_LVGL, [check this](https://github.com/eez-open/eez-framework?tab=readme-ov-file#for-lvgl-users).

## Can I use EEZ Flow in my Arduino project?

Yes. You will need [eez-framework](https://github.com/eez-open/eez-framework) library. Check [#361](https://github.com/eez-open/studio/issues/361).

## I'm getting error "ImportError: Need pypng package" when building project for LVGL 9.0?

[Check this.](https://github.com/eez-open/studio/issues/311#issuecomment-1986932418)

## Why system font is not visible on my device where in Studio simulator (Run button) is visible?

You need to enable fonts in `lv_conf.h`:

![image](https://github.com/eez-open/studio/assets/449788/b34a7110-8eac-4f73-bdb2-5d331bf3f3e9)

## Why "Transform zoom" style doesn't work on my device where in Studio simulator (Run button) it works?

Not all hardware supports all the features available in LVGL. This depends on display driver capabilities and/or `lv_conf.h` settings. Please, ask the question on [LVGL forum](https://forum.lvgl.io/) about your hardware platform capabilities.

## How to get value of flow variable in my C++ code?

Let say you have flow variable called `slider_var`. In your `vars.h` file you will have:

```
enum FlowGlobalVariables {
    FLOW_GLOBAL_VARIABLE_SLIDER_VAR = 0
};
```

Here is how you can access this integer value from C++ (or INO file if you are on Arduino):

```
...

#include "ui.h"
#include "vars.h"
#include "structs.h"

...

int getSliderVar() {
    return flow::getGlobalVariable(FLOW_GLOBAL_VARIABLE_SLIDER_VAR).getInt();
}

...

```

For other C++ variable types (`bool`, `const char *`, `float` and `double`):

```
flow::getGlobalVariable(FLOW_GLOBAL_VARIABLE_MY_VAR).getBoolean();
flow::getGlobalVariable(FLOW_GLOBAL_VARIABLE_MY_VAR).getString();
flow::getGlobalVariable(FLOW_GLOBAL_VARIABLE_MY_VAR).getFloat();
flow::getGlobalVariable(FLOW_GLOBAL_VARIABLE_MY_VAR).getDouble();
```

## How to set value of integer flow variable in my C++ code?

First read [the previous question](https://github.com/eez-open/studio/wiki/Q&A#how-to-get-value-of-integer-flow-variable-in-my-c-code). 

Now, to set integer global variable use:

```
flow::setGlobalVariable(FLOW_GLOBAL_VARIABLE_SLIDER_VAR, IntegerValue(slider_var));
```

For other C++ variable types (`bool`, `const char *`, `float` and `double`):

```
flow::setGlobalVariable(FLOW_GLOBAL_VARIABLE_MY_VAR, BooleanValue(my_var));
flow::setGlobalVariable(FLOW_GLOBAL_VARIABLE_MY_VAR, StringValue(my_var));
flow::setGlobalVariable(FLOW_GLOBAL_VARIABLE_MY_VAR, FloatValue(my_var));
flow::setGlobalVariable(FLOW_GLOBAL_VARIABLE_MY_VAR, DoubleValue(my_var));
```

## How to reduce memory consumption when EEZ Flow is used?

[Check this](https://github.com/eez-open/studio/issues/277), and [check this](https://github.com/eez-open/studio/issues/706).

## Is there any ESP32 example using esp-idf?

https://github.com/eez-open/esp32-lvgl-eez-demo

## LVGL 9.x image build errors

If you are getting build errors (like: `Error generating bitmap 'ui_image_xxx.c' file: Error spawn python ENOENT
`) regarding image conversion:

![image](https://github.com/user-attachments/assets/4b249a14-a493-4e79-a13d-b6053e78cd61)

Then [check this](https://github.com/eez-open/studio/issues/311#issuecomment-1986932418) and [this](https://github.com/eez-open/studio/issues/346#issuecomment-2365164133).

## Is there a way to extract LVGL event data (for example: event code, target, user data, key, ...) using EEZ Flow?

Yes, [check this](https://github.com/eez-open/studio/issues/510).

## How can we read and write to the user properties in a native user action?

[Check this.](https://github.com/eez-open/studio/issues/527#issuecomment-2543321997)

## Video tutorial: ARDUINO IDE + ESP32 + TFT LCD Touchscreen + LVGL + EEZ Studio | Getting started EEZ Studio and ESP32

https://www.youtube.com/watch?v=4k013Crfce8

![image](https://github.com/user-attachments/assets/d9fd2250-e945-4d2e-b52d-dbef38ff8b50)

## Video tutorial: Getting Started with the 4.3-inch Capacitive-touch ESP32 Sunton Display

https://www.youtube.com/watch?v=VDcTMJfoDc8

![image](https://github.com/user-attachments/assets/0a798442-9813-4a4b-b28a-7c1cbbb917e0)

# What if there is not enough memory on my device to keep all the screens in the memory all the time?

[Check this.](https://github.com/eez-open/studio/issues/706)

# Is there support for the async native user actions?

[Check this.](https://github.com/eez-open/studio/issues/730)

# Is there any example for the M5Stack Core2 family?

A simple example of GUI on the M5-core2 family using LVGL and EEZ Studio:

https://github.com/bourdin/LVGL-PlatformIO-EEZStudio-Example

# Is there any example for the Renesas RZ/G family?

[Develop LVGL GUI applications using EEZ Studio](https://renesas-rz.github.io/rzg_hmi_sdk/latest/wiki/lvgl_develop-gui-using-eez-studio/#develop-lvgl-gui-applicaitons-using-eez-studio)

# Are LVGL groups supported?

Yes, [check this](https://github.com/eez-open/studio/issues/229).

# Dashboard

## Can I work with JSON?

Check this:

- [JSONParse](https://www.envox.eu/eez-studio-docs/action-dashboard-specific-jsonparse/)
- [JSONStringify](https://www.envox.eu/eez-studio-docs/action-dashboard-specific-jsonstringify/)

Also, new in version 0.14.0:

- [A new variable type for JSON values ...](https://github.com/eez-open/studio/issues/382)

# EEZ Framework

## Where can I download eez-framework library?

https://github.com/eez-open/eez-framework