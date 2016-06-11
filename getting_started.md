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

把它保存为 `helloworld.c` 或其它类似名称，然后用你的编译器编译它。


（待续...）