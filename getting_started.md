# 快速上手

本文会介绍 LCUI 的基本用法，以便快速上手。这里假定你已经安装好了 LCUI ，并且能够配置应用程序的相关编译参数，否则请先阅读《[安装](install)》。

## 一个最小的应用

``` c

#include <LCUI_Build.h>
#include <LCUI/LCUI.h>
#include <LCUI/gui/widget.h>
#include <LCUI/gui/widget/textview.h>

int main( int argc, char **argv )
{
        LCUI_Widget root, txt;

        LCUI_Init();
        root = LCUIWidget_GetRoot();
        txt = LCUIWidget_New( "textview" );
        TextView_SetText( txt, "Hello, World!" );
        Widget_Append( root, txt );
        return LCUI_Main();
}

```

把它保存为 `helloworld.c` 或其它类似名称，然后用你的编译器编译它，编译成功后运行输出的可执行文件，你会看到如下的效果：

![运行效果](http://lcui.lc-soft.io/static/images/wiki/getting_started_step_1.png)

那么，这些代码是什么意思呢？

- 开头两行引入了 `LCUI_Build.h` 和 `LCUI/LCUI.h`，这两个头文件中主要包含了 LCUI 应用程序必要的相关参数、数据结构定义以及常用函数声明。
- 接着又引入了 `LCUI/gui/widget.h` 和 `LCUI/gui/widget/textview.h`，这两个头文件是属于图形界面相关的，在 LCUI 中，组成图形界面的基本元素是部件（widget），你也可以将其理解为控件（Control）， `widget.h` 包含了部件相关的通用操作函数，而 `textview.h` 包含了预置的文本显示（textview）部件的相关操作函数。
- 在 main() 函数中，定义了两个类型为 `LCUI_Widget` 的变量，用于保存后面将要用到的部件。
- 调用 LCUI_Init() 函数初始化 LCUI，LCUI 大部分功能都必须在初始化后才能使用。
- 调用 LCUIWidget_GetRoot() 函数获取根级部件，在 LCUI 中，只有根级部件内的部件才能显示在屏幕上。
- 调用 LCUIWidget_New() 函数创建一个类型为 `textview` 的部件，并用 `txt` 变量保存。
- 调用 TextView_SetText() 函数指定 textview 部件所显示的文本，注意，该函数的第二个参数（字符串）的编码方式必须是 UTF-8，否则非英文字符可能会显示成乱码。
- 在部件创建完后，需要调用 Widget_Append() 函数将它追加到根级部件上，以让 LCUI 能够处理并将它显示在屏幕上。
- 最后，调用 LCUI_Main() 函数进入 LCUI 的主循环，执行后续产生的各种任务，顺便让程序保持运行。

## 改进视觉效果

以上程序主要实现了简单的文本显示，接下来将介绍如何调整文字的位置、大小、颜色。

``` c
#include <LCUI_Build.h>
#include <LCUI/LCUI.h>
#include <LCUI/gui/widget.h>
#include <LCUI/gui/widget/textview.h>

int main( int argc, char **argv )
{
        LCUI_Widget root, txt;

        LCUI_Init();
        root = LCUIWidget_GetRoot();
        txt = LCUIWidget_New( "textview" );
        TextView_SetTextAlign( txt, SV_CENTER );
        TextView_SetText( txt, "[size=18px]Hello, World![/size]" );
        SetStyle( txt->custom_style, key_margin_top, 25, px );
        SetStyle( txt->custom_style, key_margin_left, 25, px );
        SetStyle( txt->custom_style, key_padding_top, 25, px );
        SetStyle( txt->custom_style, key_border_width, 1, px );
        SetStyle( txt->custom_style, key_border_color, RGB( 0, 0, 0 ), color );
        Widget_Resize( txt, 200, 100 );
        Widget_Append( root, txt );
        return LCUI_Main();
}
```

在原有的代码上补充了几行代码，运行效果如下：

![运行效果](http://lcui.lc-soft.io/static/images/wiki/getting_started_step_2.png)

继续讲解代码：
- TextView_SetTextAlign() 函数是属于 TextView 部件的，用于设置文本对齐方式，对齐方式有：靠左（SV_LEFT）、居中（SV_CENTER）、靠右（SV_RIGHT），SV 是样式值（Style Value）的缩写。
- `[size=18px]` 表示的是将字体的大小设置为 18 像素。TextView 部件默认支持样式标签，但当前支持的样式标签只有 `[size]` 和 `[color]`，你可以直接在文本内使用它们来设置简单的样式。
- 调用 SetStyle() 为部件设置外边距、内边距和边框，上外边距和左外边距都为 25 像素，上内边距为 25 像素，边框线的宽度为 1 像素，颜色为纯黑。
- SetStyle() 是一个宏，主要用于简化部件样式表的修改操作，感兴趣的话可以查看它的定义。每个部件都有四张样式表：style（当前应用的样式）、inherited_style（继承过来的样式）、custom_style（自定义样式）、cached_style（缓存的样式），style 表是由 inherited_style 和 custom_style 这两张样式表合并而成的，通常为部件添加额外的样式只需要修改 custom_style，而其它三张表是由 LCUI 负责生成的，即使手动修改它的内容也会很快还原。
- 调用 Widget_Resize() 调整部件的尺寸为 200 x 100。

（待续...）