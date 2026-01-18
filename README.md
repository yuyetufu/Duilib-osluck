# Duilib XML 属性参考手册 (完整版)

详细列出了 Duilib 中各控件的 XML 属性、类型、默认值及功能说明，并为每个控件提供了完整的 XML 调用示例。

---

## 1. 通用基础属性 (CControlUI)

所有控件均继承自 `CControlUI`，因此所有控件都支持以下属性。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **name** | string | 无 | 控件的唯一标识符（ID），用于在代码中查找控件。 |
| **text** | string | "" | 控件显示的文本内容。支持 `{\n}` 换行。 |
| **pos** | rect | 0,0,0,0 | 绝对坐标位置 (left,top,right,bottom)。通常建议使用布局管理器而非绝对定位。 |
| **float** | bool/percent | false | 是否浮动。设置为 `true` 使控件脱离布局流绝对定位；也可以设置百分比位置。 |
| **floatalign** | string | 无 | 浮动对齐方式。可选：`left`,`top`,`right`,`bottom`,`center`,`vcenter`。 |
| **padding** | rect | 0,0,0,0 | 外边距 (left,top,right,bottom)。 |
| **bkcolor** | color | 0x00000000 | 背景颜色 (ARGB 16进制，如 #FFFF0000)。 |
| **bkcolor2** | color | 0x00000000 | 背景渐变色2。 |
| **bkcolor3** | color | 0x00000000 | 背景渐变色3。 |
| **gradient** | string | 无 | 设置渐变方向。 |
| **bkimage** | string | 无 | 背景图片路径。支持属性如 `file='x.png' source='0,0,10,10' corner='2,2,2,2'`。 |
| **foreimage** | string | 无 | 前景图片路径（绘制在文字之上）。 |
| **bordersize** | rect/int | 0 | 边框宽度 (left,top,right,bottom) 或统一宽度。 |
| **bordercolor** | color | 0x00000000 | 边框颜色。 |
| **focusbordercolor** | color | 0x00000000 | 获得焦点时的边框颜色。 |
| **borderround** | size | 0,0 | 圆角大小 (width,height)。 |
| **width** | int | 0 | 控件固定宽度。 |
| **height** | int | 0 | 控件固定高度。 |
| **minwidth** | int | 0 | 最小宽度。 |
| **minheight** | int | 0 | 最小高度。 |
| **maxwidth** | int | 9999 | 最大宽度。 |
| **maxheight** | int | 9999 | 最大高度。 |
| **visible** | bool | true | 是否可见。 |
| **enabled** | bool | true | 是否启用。 |
| **mouse** | bool | true | 是否响应鼠标事件。 |
| **keyboard** | bool | true | 是否响应键盘事件。 |
| **tooltip** | string | 无 | 鼠标悬停提示文本。 |
| **userdata** | string | 无 | 用户自定义字符串数据。 |
| **menu** | bool | false | 是否启用右键菜单。 |
| **cursor** | string | arrow | 鼠标光标形状 (arrow, hand, ibeam 等)。 |

---

## 2. 容器与布局控件 (Container & Layout)

### CContainerUI (容器基类)
**文件**: `Core/UIContainer.cpp`
**继承**: `CControlUI`

所有布局控件的基类，定义了子控件管理和滚动条属性。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **inset** | rect | 0,0,0,0 | 容器内边距 (left,top,right,bottom)，即内容区域与边界的距离。 |
| **childpadding** | int | 0 | 子控件之间的间距。 |
| **hscrollbar** | bool | false | 是否启用水平滚动条。 |
| **vscrollbar** | bool | false | 是否启用垂直滚动条。 |
| **hscrollbarstyle**| string | 无 | 水平滚动条样式。 |
| **vscrollbarstyle**| string | 无 | 垂直滚动条样式。 |
| **mousechild** | bool | true | 子控件是否可以响应鼠标事件。 |
| **scrollstepsize** | int | 0 | 滚动步长。 |

**XML 示例**:
```xml
<Container width="300" height="200" inset="10,10,10,10" bkcolor="#FFFFFFFF" bordercolor="#FF000000" bordersize="1">
    <Button text="我是子控件" width="100" height="30" />
</Container>
```

---

### CVerticalLayoutUI (垂直布局)
**文件**: `Layout/UIVerticalLayout.cpp`
**继承**: `CContainerUI`

子控件从上到下垂直排列。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **sepheight** | int | 0 | 拖动分隔条的高度。设置 >0 可在底部启用拖动调整大小。 |
| **sepimm** | bool | false | 拖动分隔条时是否即时刷新布局。 |

**XML 示例**:
```xml
<VerticalLayout width="200" height="300" bkcolor="#FFEEEEEE" inset="5,5,5,5" childpadding="5">
    <Button text="按钮 1" height="30" />
    <Button text="按钮 2" height="30" />
    <!-- 自动填充剩余空间 -->
    <Label text="自动填充区域" bkcolor="#FFAAAAAA" /> 
</VerticalLayout>
```

---

### CHorizontalLayoutUI (水平布局)
**文件**: `Layout/UIHorizontalLayout.cpp`
**继承**: `CContainerUI`

子控件从左到右水平排列。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **sepwidth** | int | 0 | 拖动分隔条的宽度。设置 >0 可在右侧启用拖动调整大小。 |
| **sepimm** | bool | false | 拖动分隔条时是否即时刷新布局。 |

**XML 示例**:
```xml
<HorizontalLayout width="400" height="50" bkcolor="#FFDDDDDD" inset="5,5,5,5" childpadding="10">
    <Button text="左侧" width="80" />
    <Label text="中间文本" />
    <Button text="右侧" width="80" />
</HorizontalLayout>
```

---

### CTileLayoutUI (平铺布局)
**文件**: `Layout/UITileLayout.cpp`
**继承**: `CContainerUI`

子控件像瓷砖一样排列，支持固定列数。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **columns** | int | 1 | 列数。设置为 0 或 1 时可能根据宽度自动换行（视具体实现而定）。 |
| **itemsize** | size | 0,0 | 每个子项的固定大小 (width,height)。 |

**XML 示例**:
```xml
<TileLayout width="400" height="300" columns="3" itemsize="100,100" inset="10,10,10,10" childpadding="10">
    <Button text="Item 1" />
    <Button text="Item 2" />
    <Button text="Item 3" />
    <Button text="Item 4" />
    <Button text="Item 5" />
</TileLayout>
```

---

### CTabLayoutUI (标签页布局)
**文件**: `Layout/UITabLayout.cpp`
**继承**: `CContainerUI`

类似于卡片堆叠，同一时间只显示一个子控件。通常配合 `Option` 控件使用。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **selectedid** | int | 0 | 默认选中的子控件索引（从0开始）。 |

**XML 示例**:
```xml
<VerticalLayout>
    <HorizontalLayout height="30">
        <Option text="Tab 1" group="tabs" selected="true" bindtablayoutname="my_tab_layout" bindtabindex="0" />
        <Option text="Tab 2" group="tabs" bindtablayoutname="my_tab_layout" bindtabindex="1" />
    </HorizontalLayout>
    
    <TabLayout name="my_tab_layout" selectedid="0">
        <VerticalLayout bkcolor="#FFFF0000">
            <Label text="Page 1 Content" align="center" />
        </VerticalLayout>
        <VerticalLayout bkcolor="#FF00FF00">
            <Label text="Page 2 Content" align="center" />
        </VerticalLayout>
    </TabLayout>
</VerticalLayout>
```

---

### CChildLayoutUI (子布局加载器)
**文件**: `Layout/UIChildLayout.cpp`
**继承**: `CContainerUI`

用于加载外部 XML 文件作为子布局，实现界面模块化。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **xmlfile** | string | 无 | 外部 XML 文件的路径。 |

**XML 示例**:
```xml
<!-- 主文件 -->
<VerticalLayout>
    <Label text="Header" height="50" />
    <ChildLayout xmlfile="layouts/content_part.xml" />
    <Label text="Footer" height="50" />
</VerticalLayout>
```

---

## 3. 基础交互控件 (Basic Control)

### CLabelUI (标签)
**文件**: `Control/UILabel.cpp`
**继承**: `CControlUI`

基础文本显示控件。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **align** | string | left | 水平对齐：`left`, `center`, `right`。 |
| **valign** | string | center | 垂直对齐：`top`, `vcenter`, `bottom`。 |
| **font** | int | -1 | 字体索引（对应 global.xml 或资源管理器中的字体列表）。 |
| **textcolor** | color | 0 | 文本颜色。 |
| **disabledtextcolor** | color | 0 | 禁用状态颜色。 |
| **textpadding** | rect | 0,0,0,0 | 文本内边距。 |
| **showhtml** | bool | false | 是否启用 HTML 渲染 (支持 `<b>`, `<i>`, `<c color>`)。 |
| **endellipsis** | bool | false | 文本过长显示省略号 (...)。 |
| **wordbreak** | bool | false | 自动换行。 |

**XML 示例**:
```xml
<Label text="这是一个标签" font="0" textcolor="#FF000000" align="center" valign="vcenter" />
<Label text="{c #FF0000}红色文字{/c} 普通文字" showhtml="true" />
```

---

### CButtonUI (按钮)
**文件**: `Control/UIButton.cpp`
**继承**: `CLabelUI`

拥有多种状态图片的按钮。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **normalimage** | string | 无 | 正常状态图片。 |
| **hotimage** | string | 无 | 鼠标悬停状态图片。 |
| **pushedimage** | string | 无 | 按下状态图片。 |
| **focusedimage** | string | 无 | 获得焦点状态图片。 |
| **disabledimage** | string | 无 | 禁用状态图片。 |
| **hottextcolor** | color | 0 | 悬停文本颜色。 |
| **pushedtextcolor** | color | 0 | 按下文本颜色。 |
| **focusedtextcolor** | color | 0 | 焦点文本颜色。 |
| **bindtablayoutname**| string | 无 | 绑定 TabLayout 的名称，点击自动切换。 |
| **bindtabindex** | int | -1 | 绑定 TabLayout 的索引。 |

**XML 示例**:
```xml
<Button text="点击我" width="100" height="30" 
        normalimage="btn_normal.png" 
        hotimage="btn_hot.png" 
        pushedimage="btn_pushed.png"
        hottextcolor="#FFFF0000" />
```

---

### COptionUI (选项/单选框)
**文件**: `Control/UIOption.cpp`
**继承**: `CButtonUI`

具有选中状态的按钮，常用于单选组或复选框。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **group** | string | 无 | 分组名称。同组 Option 互斥（单选）。不设置 group 则为复选框行为。 |
| **selected** | bool | false | 初始是否选中。 |
| **selectedimage** | string | 无 | 选中状态图片。 |
| **selectedhotimage** | string | 无 | 选中且悬停状态图片。 |
| **selectedtextcolor**| color | 0 | 选中状态文本颜色。 |

**XML 示例**:
```xml
<!-- 单选组 -->
<HorizontalLayout height="30">
    <Option name="opt1" group="g1" text="选项 A" selected="true" width="60" />
    <Option name="opt2" group="g1" text="选项 B" width="60" />
</HorizontalLayout>

<!-- 复选框 (无 group) -->
<Option name="chk1" text="复选框" width="80" selectedimage="checked.png" normalimage="unchecked.png" />
```

---

### CEditUI (输入框)
**文件**: `Control/UIEdit.cpp`
**继承**: `CLabelUI`

文本输入控件。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **readonly** | bool | false | 是否只读。 |
| **password** | bool | false | 是否为密码模式。 |
| **passwordchar** | char | * | 密码掩码字符。 |
| **maxchar** | int | -1 | 最大输入字符数。 |
| **numberonly** | bool | false | 仅允许输入数字。 |
| **tipvalue** | string | 无 | 提示文本（PlaceHolder）。 |
| **tipvaluecolor** | color | 0xFFBAC0C5| 提示文本颜色。 |
| **nativebkcolor** | color | 0xFFFFFFFF| 原生编辑框背景色。 |
| **nativetextcolor** | color | 0x00000000| 原生编辑框文本色。 |

**XML 示例**:
```xml
<Edit width="200" height="30" tipvalue="请输入用户名" bordercolor="#FF888888" bordersize="1" />
<Edit width="200" height="30" password="true" tipvalue="请输入密码" />
```
[3 tools called]

# Duilib XML 属性参考手册 (第二部分)

接上文，本文档继续列出 Duilib 高级控件、列表控件及其他功能性控件的属性。

## 4. 进度与滚动控件 (Progress & Scroll)

### CProgressUI (进度条)
**文件**: `Control/UIProgress.cpp`
**继承**: `CLabelUI`

用于显示操作进度的控件。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **hor** | bool | true | 是否为水平进度条。`false` 为垂直。 |
| **min** | int | 0 | 进度最小值。 |
| **max** | int | 100 | 进度最大值。 |
| **value** | int | 0 | 当前进度值。 |
| **isstretchfore** | bool | true | 是否拉伸前景图片以适应进度。 |

**XML 示例**:
```xml
<Progress width="200" height="20" min="0" max="100" value="50" foreimage="progress_fore.png" bkimage="progress_bg.png" />
```

---

### CSliderUI (滑动条)
**文件**: `Control/UISlider.cpp`
**继承**: `CProgressUI`

允许用户通过拖动滑块选择值的控件。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **thumbimage** | string | 无 | 滑块（拇指）的普通状态图片。 |
| **thumbhotimage** | string | 无 | 滑块的热点（鼠标悬停）图片。 |
| **thumbpushedimage**| string | 无 | 滑块的按下状态图片。 |
| **thumbsize** | size | 10,10 | 滑块的大小 (width,height)。 |
| **step** | int | 1 | 步长，每次调整的增量。 |
| **sendmove** | bool | false | 拖动时是否实时发送变化事件。 |

**XML 示例**:
```xml
<Slider width="200" height="20" min="0" max="100" value="30" thumbsize="15,20" thumbimage="slider_thumb.png" />
```

---

### CScrollBarUI (滚动条)
**文件**: `Control/UIScrollBar.cpp`
**继承**: `CControlUI`

通常由容器自动创建，但也可以独立使用。拥有非常丰富的图片属性以定制外观。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **hor** | bool | false | 是否为水平滚动条。 |
| **range** | int | 100 | 滚动范围。 |
| **value** | int | 0 | 当前位置。 |
| **linesize** | int | 8 | 点击箭头的滚动步长。 |
| **showbutton1** | bool | true | 是否显示第一个按钮（上/左箭头）。 |
| **showbutton2** | bool | true | 是否显示第二个按钮（下/右箭头）。 |
| **button1normalimage**... | string | 无 | 按钮1的各状态图片 (normal, hot, pushed, disabled)。 |
| **button2normalimage**... | string | 无 | 按钮2的各状态图片。 |
| **thumbnormalimage**... | string | 无 | 滑块的各状态图片。 |
| **railnormalimage**... | string | 无 | 滑槽（滑块移动区域）的各状态图片。 |
| **bknormalimage**... | string | 无 | 背景的各状态图片。 |

**XML 示例**:
```xml
<!-- 通常在容器属性中定义样式，例如 vscrollbarstyle -->
<ScrollBar width="16" height="100" 
    button1normalimage="scrollbar_up.png" 
    button2normalimage="scrollbar_down.png" 
    thumbnormalimage="scrollbar_bar.png" 
    railnormalimage="scrollbar_rail.png" />
```

---

## 5. 高级文本控件 (Rich Text)

### CRichEditUI (富文本编辑框)
**文件**: `Control/UIRichEdit.cpp`
**继承**: `CContainerUI` (实际包装了系统的 RichEdit 控件)

支持多行、多样式文本编辑的强大控件。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **multiline** | bool | true | 是否多行模式。 |
| **readonly** | bool | false | 是否只读。 |
| **password** | bool | false | 是否密码模式。 |
| **wanttab** | bool | true | 是否接收 TAB 键输入。 |
| **wantreturn** | bool | true | 是否接收回车键换行。 |
| **wantctrlreturn** | bool | true | 是否接收 Ctrl+Enter。 |
| **transparent** | bool | true | 背景是否透明。 |
| **rich** | bool | true | 是否启用富文本特性。 |
| **font** | int | -1 | 默认字体索引。 |
| **textcolor** | color | 0 | 默认文本颜色。 |
| **textpadding** | rect | 0,0,0,0 | 文本内边距。 |
| **align** | string | left | 文本对齐方式 (`left`, `center`, `right`)。 |
| **maxchar** | int | -1 | 最大字符数。 |
| **vscrollbar** | bool | false | 强制显示垂直滚动条。 |
| **autovscroll** | bool | false | 自动显示垂直滚动条。 |
| **hscrollbar** | bool | false | 强制显示水平滚动条。 |
| **autohscroll** | bool | false | 自动显示水平滚动条。 |
| **tipvalue** | string | 无 | 提示文本 (Placeholder)。 |
| **tipvaluecolor** | color | 0xFFBAC0C5| 提示文本颜色。 |
| **tipvaluealign** | string | left | 提示文本对齐方式。 |

**XML 示例**:
```xml
<RichEdit width="300" height="200" multiline="true" vscrollbar="true" autovscroll="true" textcolor="#FF000000" tipvalue="请输入内容..." />
```

---

## 6. 列表与组合框 (List & Combo)

### CListUI (列表控件)
**文件**: `Control/UIList.cpp`
**继承**: `CVerticalLayoutUI`

显示垂直滚动的列表项，支持表头。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **header** | string | visible | 表头状态。设为 `hidden` 可隐藏表头。 |
| **headerbkimage** | string | 无 | 表头背景图片。 |
| **scrollselect** | bool | false | 滚动时是否自动选择项目。 |
| **multiselect** | bool | false | 是否允许多选。 |
| **itemfont** | int | -1 | 列表项默认字体。 |
| **itemalign** | string | left | 列表项文本对齐方式。 |
| **itemtextcolor** | color | 0 | 列表项文本颜色。 |
| **itembkcolor** | color | 0 | 列表项背景颜色。 |
| **itemaltbk** | bool | false | 是否启用隔行变色。 |
| **itemselectedtextcolor**| color | 0 | 选中项文本颜色。 |
| **itemselectedbkcolor** | color | 0xFFC1E3FF| 选中项背景颜色。 |
| **itemselectedimage** | string | 无 | 选中项背景图片。 |
| **itemhottextcolor** | color | 0 | 悬停项文本颜色。 |
| **itemhotbkcolor** | color | 0xFFE9F5FF| 悬停项背景颜色。 |
| **itemhotimage** | string | 无 | 悬停项背景图片。 |
| **itemshowrowline** | bool | false | 显示行线。 |
| **itemshowcolumnline** | bool | false | 显示列线。 |

**XML 示例**:
```xml
<List width="300" height="200" itemshowrowline="true" itemshowcolumnline="true">
    <ListHeader height="24">
        <ListHeaderItem text="姓名" width="100" />
        <ListHeaderItem text="年龄" width="50" />
        <ListHeaderItem text="地址" width="150" />
    </ListHeader>
    <ListLabelElement text="张三" />
    <ListLabelElement text="李四" />
</List>
```

---

### CComboUI (下拉框)
**文件**: `Control/UICombo.cpp`
**继承**: `CContainerUI`

点击展开下拉列表供选择。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **dropbox** | string | 无 | 下拉列表容器的属性列表 (如 `bkcolor="..."`)。 |
| **dropboxsize** | size | 0,150 | 下拉列表的大小 (width,height)。Width 为 0 时同控件宽。 |
| **normalimage** | string | 无 | 正常状态图片。 |
| **hotimage** | string | 无 | 悬停状态图片。 |
| **pushedimage** | string | 无 | 按下状态图片。 |
| **itemfont** | int | -1 | 下拉项字体。 |
| **itemtextcolor** | color | 0 | 下拉项文本颜色。 |
| **itemselectedbkcolor** | color | 0xFFC1E3FF| 下拉项选中背景色。 |
| **itemhotbkcolor** | color | 0xFFE9F5FF| 下拉项悬停背景色。 |

**XML 示例**:
```xml
<Combo width="150" height="30" dropboxsize="0,100" text="请选择">
    <ListLabelElement text="选项 A" selected="true" />
    <ListLabelElement text="选项 B" />
    <ListLabelElement text="选项 C" />
</Combo>
```

---

## 7. 树形控件 (Tree)

### CTreeViewUI (树形视图)
**文件**: `Control/UITreeView.cpp`
**继承**: `CListUI`

用于显示层级数据的树形控件。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **visiblefolderbtn** | bool | true | 是否显示展开/折叠按钮（小三角）。 |
| **visiblecheckbtn** | bool | false | 是否显示复选框。 |
| **itemminwidth** | int | 0 | 节点的最小宽度。 |
| **itemtextcolor** | color | 0 | 节点文本颜色。 |
| **itemhottextcolor** | color | 0 | 节点悬停文本颜色。 |
| **selitemtextcolor** | color | 0 | 选中节点文本颜色。 |
| **selitemhottextcolor**| color | 0 | 选中且悬停节点文本颜色。 |

### CTreeNodeUI (树节点)
**文件**: `Control/UITreeView.cpp`
**继承**: `CListContainerElementUI`

树形控件中的单个节点，可以包含子节点。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **text** | string | 无 | 节点显示的文本。 |
| **itemtextcolor** | color | 0 | 该节点文本颜色。 |
| **itemhottextcolor** | color | 0 | 该节点悬停文本颜色。 |
| **selitemtextcolor** | color | 0 | 该节点选中文本颜色。 |
| **folderattr** | string | 无 | 展开/折叠按钮的属性列表。 |
| **checkboxattr** | string | 无 | 复选框的属性列表。 |
| **itemattr** | string | 无 | 节点内容的属性列表。 |

**XML 示例**:
```xml
<TreeView width="200" height="300" visiblefolderbtn="true">
    <TreeNode text="根节点 1">
        <TreeNode text="子节点 1.1" />
        <TreeNode text="子节点 1.2" />
    </TreeNode>
    <TreeNode text="根节点 2">
        <TreeNode text="子节点 2.1" />
    </TreeNode>
</TreeView>
```

---

## 8. 高级功能控件 (Advanced)

### CActiveXUI (ActiveX 容器)
**文件**: `Control/UIActiveX.cpp`
**继承**: `CControlUI`

用于加载 ActiveX 控件。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **clsid** | string | 无 | ActiveX 控件的 CLSID (如 `{xxx-xxx...}`)。 |
| **modulename** | string | 无 | 包含 ActiveX 控件的模块 (DLL) 名称。 |
| **delaycreate** | bool | true | 是否延迟创建控件（直到首次显示）。 |

**XML 示例**:
```xml
<ActiveX clsid="{D27CDB6E-AE6D-11CF-96B8-444553540000}" width="400" height="300" />
```

### CWebBrowserUI (IE 浏览器)
**文件**: `Control/UIWebBrowser.cpp`
**继承**: `CActiveXUI`

封装了 IE 内核的浏览器控件。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **homepage** | string | 无 | 初始主页 URL。 |
| **autonavi** | bool | false | 是否自动导航到主页。 |

**XML 示例**:
```xml
<WebBrowser homepage="https://www.baidu.com" autonavi="true" width="800" height="600" />
```

### CGifAnimUI (GIF 动画)
**文件**: `Control/UIGifAnim.cpp`
**继承**: `CControlUI`

播放 GIF 动画。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **bkimage** | string | 无 | GIF 图片路径。 |
| **autoplay** | bool | true | 是否自动播放。 |
| **autosize** | bool | false | 是否根据图片大小自动调整控件大小。 |

**XML 示例**:
```xml
<GifAnim bkimage="loading.gif" autoplay="true" autosize="true" />
```

### CHotKeyUI (热键控件)
**文件**: `Control/UIHotKey.cpp`
**继承**: `CLabelUI`

用于捕获用户键盘热键输入。

| 属性名 | 类型 | 默认值 | 功能说明 |
| :--- | :--- | :--- | :--- |
| **normalimage** | string | 无 | 正常背景图。 |
| **hotimage** | string | 无 | 悬停背景图。 |
| **focusedimage** | string | 无 | 焦点背景图。 |
| **disabledimage** | string | 无 | 禁用背景图。 |
| **nativebkcolor** | color | 0xFFFFFFFF| 原生热键控件背景色。 |

**XML 示例**:
```xml
<HotKey width="100" height="30" focusedimage="hotkey_focus.png" />
```

### CDateTimeUI (日期时间)
**文件**: `Control/UIDateTime.cpp`
**继承**: `CLabelUI`

日期时间选择控件。
*(注：该控件主要继承 CLabelUI 属性，无特有 XML 属性，通常通过代码设置时间)*

**XML 示例**:
```xml
<DateTime width="120" height="30" textpadding="5,0,0,0" />
```

### CFlashUI (Flash 控件)
**文件**: `Control/UIFlash.cpp`
**继承**: `CActiveXUI`

专门用于播放 Flash (SWF)。
*(注：继承自 CActiveXUI，无特有 XML 属性，核心通过加载 Flash CLSID 实现)*

**XML 示例**:
```xml
<!-- 实际上通常直接使用 CFlashUI 类封装，XML 中可直接用 Flash 标签 -->
<Flash width="400" height="300" />
```


这是一个包含所有主要控件的综合 XML 窗口示例。你可以直接保存为 `AllControlsDemo.xml` 并在 Duilib 程序中加载它来预览效果。

为了保证预览效果，部分需要资源文件（图片/GIF）的属性被设为了默认或颜色填充，实际使用时请替换为你项目中的图片路径。

### Duilib 全控件综合演示 (AllControlsDemo.xml)

```xml
<?xml version="1.0" encoding="utf-8"?>
<Window size="900,700" caption="Duilib 全控件演示窗口" mininfo="600,400" roundcorner="5,5">
    <!-- 根布局：垂直布局，带白色背景和内边距 -->
    <VerticalLayout bkcolor="#FFFFFFFF" inset="15,15,15,15" childpadding="10">
        
        <!-- 标题栏 -->
        <HorizontalLayout height="40" bkcolor="#FF336699" inset="10,0,10,0">
            <Label text="Duilib Controls Gallery" textcolor="#FFFFFFFF" font="0" align="left" valign="vcenter" />
            <Button name="btn_close" text="X" width="30" height="30" textcolor="#FFFFFFFF" hotbkcolor="#FFEE0000" float="true" pos="850,5,0,0" />
        </HorizontalLayout>

        <!-- 主体内容：使用水平布局分为左右两列 -->
        <HorizontalLayout childpadding="15">
            
            <!-- 左侧栏：基础交互与输入 -->
            <VerticalLayout width="300" childpadding="10">
                
                <!-- 1. 基础按钮与标签 -->
                <VerticalLayout height="auto" bordersize="1" bordercolor="#FFCCCCCC" inset="10,10,10,10" childpadding="5">
                    <Label text="【基础控件】" height="20" textcolor="#FF000000" font="1" />
                    <HorizontalLayout height="30" childpadding="5">
                        <Button text="普通按钮" width="80" bkcolor="#FFEEEEEE" hotbkcolor="#FFDDDDDD" pushedbkcolor="#FFCCCCCC" />
                        <Button text="带图标按钮" width="100" normalimage="file='icon.png'" />
                        <Label text="普通文本标签" align="center" valign="vcenter" />
                    </HorizontalLayout>
                </VerticalLayout>

                <!-- 2. 选项与单选框 -->
                <VerticalLayout height="auto" bordersize="1" bordercolor="#FFCCCCCC" inset="10,10,10,10" childpadding="5">
                    <Label text="【选项/开关】" height="20" textcolor="#FF000000" font="1" />
                    <HorizontalLayout height="30">
                        <Option text="复选框 1" width="80" selected="true" />
                        <Option text="复选框 2" width="80" />
                    </HorizontalLayout>
                    <HorizontalLayout height="30">
                        <Option text="单选 A" group="radio_group" width="80" selected="true" />
                        <Option text="单选 B" group="radio_group" width="80" />
                        <Option text="单选 C" group="radio_group" width="80" />
                    </HorizontalLayout>
                </VerticalLayout>

                <!-- 3. 输入与编辑 -->
                <VerticalLayout height="auto" bordersize="1" bordercolor="#FFCCCCCC" inset="10,10,10,10" childpadding="5">
                    <Label text="【输入控件】" height="20" textcolor="#FF000000" font="1" />
                    <Edit text="普通输入框" height="30" bordercolor="#FF888888" bordersize="1" tipvalue="请输入..." />
                    <Edit password="true" height="30" bordercolor="#FF888888" bordersize="1" tipvalue="请输入密码" />
                    <RichEdit height="80" bordercolor="#FF888888" bordersize="1" multiline="true" vscrollbar="true" text="富文本编辑器\n支持多行\n支持滚动条" />
                </VerticalLayout>

                <!-- 4. 时间与热键 -->
                <VerticalLayout height="auto" bordersize="1" bordercolor="#FFCCCCCC" inset="10,10,10,10" childpadding="5">
                    <Label text="【高级输入】" height="20" textcolor="#FF000000" font="1" />
                    <HorizontalLayout height="30" childpadding="5">
                        <Label text="日期:" width="40" />
                        <DateTime width="120" />
                    </HorizontalLayout>
                    <HorizontalLayout height="30" childpadding="5">
                        <Label text="热键:" width="40" />
                        <HotKey width="120" bordercolor="#FF888888" bordersize="1" />
                    </HorizontalLayout>
                </VerticalLayout>

            </VerticalLayout> <!-- 结束左侧栏 -->

            <!-- 右侧栏：列表、树、高级展示 -->
            <VerticalLayout childpadding="10">
                
                <!-- 5. 进度与滑动 -->
                <VerticalLayout height="80" bordersize="1" bordercolor="#FFCCCCCC" inset="10,10,10,10" childpadding="5">
                    <Label text="【进度与状态】" height="20" textcolor="#FF000000" font="1" />
                    <HorizontalLayout height="20" childpadding="10">
                        <Label text="进度条:" width="50" />
                        <Progress min="0" max="100" value="65" bkcolor="#FFEEEEEE" foreimage="file='progress.png' source='0,0,1,1'" />
                    </HorizontalLayout>
                    <HorizontalLayout height="20" childpadding="10">
                        <Label text="滑块:" width="50" />
                        <Slider min="0" max="100" value="30" thumbimage="file='thumb.png'" height="20" />
                    </HorizontalLayout>
                </VerticalLayout>

                <!-- 6. 列表与下拉 -->
                <HorizontalLayout height="200" childpadding="10">
                    <!-- List -->
                    <VerticalLayout width="200" bordersize="1" bordercolor="#FFCCCCCC" inset="5,5,5,5">
                        <Label text="【列表控件】" height="20" font="1" />
                        <List header="visible" vscrollbar="true" itemshowrowline="true">
                            <ListHeader height="24" bkcolor="#FFDDDDDD">
                                <ListHeaderItem text="ID" width="40" />
                                <ListHeaderItem text="Name" width="100" />
                            </ListHeader>
                            <ListLabelElement text="001" />
                            <ListLabelElement text="002" />
                            <ListContainerElement height="24">
                                <HorizontalLayout>
                                    <Label text="003" width="40" />
                                    <Button text="操作" width="50" />
                                </HorizontalLayout>
                            </ListContainerElement>
                        </List>
                    </VerticalLayout>

                    <!-- Tree -->
                    <VerticalLayout width="150" bordersize="1" bordercolor="#FFCCCCCC" inset="5,5,5,5">
                        <Label text="【树形控件】" height="20" font="1" />
                        <TreeView vscrollbar="true" visiblefolderbtn="true">
                            <TreeNode text="根节点 A">
                                <TreeNode text="子节点 A-1" />
                                <TreeNode text="子节点 A-2" />
                            </TreeNode>
                            <TreeNode text="根节点 B">
                                <TreeNode text="子节点 B-1" />
                            </TreeNode>
                        </TreeView>
                    </VerticalLayout>

                    <!-- Combo -->
                    <VerticalLayout bordersize="1" bordercolor="#FFCCCCCC" inset="5,5,5,5">
                        <Label text="【下拉框】" height="20" font="1" />
                        <Combo text="请选择一项" height="30" bordercolor="#FF888888" bordersize="1" dropboxsize="0,100">
                            <ListLabelElement text="选项一" selected="true" />
                            <ListLabelElement text="选项二" />
                            <ListLabelElement text="选项三" />
                        </Combo>
                    </VerticalLayout>
                </HorizontalLayout>

                <!-- 7. 布局演示 (Tile & Tab) -->
                <VerticalLayout height="150" bordersize="1" bordercolor="#FFCCCCCC" inset="5,5,5,5">
                    <Label text="【Tab 布局切换】" height="20" font="1" />
                    <HorizontalLayout height="30">
                        <Option text="页面 1" group="tab_switch" selected="true" width="80" bindtablayoutname="main_tabs" bindtabindex="0" />
                        <Option text="页面 2 (Tile)" group="tab_switch" width="100" bindtablayoutname="main_tabs" bindtabindex="1" />
                        <Option text="Web 页面" group="tab_switch" width="80" bindtablayoutname="main_tabs" bindtabindex="2" />
                    </HorizontalLayout>
                    
                    <TabLayout name="main_tabs" selectedid="0" bordercolor="#FF999999" bordersize="1">
                        <!-- Tab 1 -->
                        <VerticalLayout bkcolor="#FFF0F0F0">
                            <Label text="这是第一个标签页" align="center" valign="vcenter" />
                        </VerticalLayout>
                        
                        <!-- Tab 2: TileLayout -->
                        <TileLayout columns="3" itemsize="80,40" inset="10,10,10,10" childpadding="5">
                            <Button text="Tile 1" />
                            <Button text="Tile 2" />
                            <Button text="Tile 3" />
                            <Button text="Tile 4" />
                            <Button text="Tile 5" />
                        </TileLayout>

                        <!-- Tab 3: WebBrowser -->
                        <VerticalLayout>
                            <!-- 注意：实际使用WebBrowser需要初始化ActiveX环境 -->
                            <WebBrowser autonavi="false" homepage="about:blank" />
                        </VerticalLayout>
                    </TabLayout>
                </VerticalLayout>

                <!-- 8. 其他 -->
                <HorizontalLayout height="60" bordersize="1" bordercolor="#FFCCCCCC" inset="5,5,5,5" childpadding="10">
                    <VerticalLayout>
                        <Label text="Gif 动画" height="20" />
                        <GifAnim bkimage="anim.gif" autoplay="true" />
                    </VerticalLayout>
                    <VerticalLayout>
                        <Label text="ActiveX (Flash)" height="20" />
                        <!-- 需要系统安装Flash -->
                        <Flash /> 
                    </VerticalLayout>
                </HorizontalLayout>

            </VerticalLayout> <!-- 结束右侧栏 -->
            
        </HorizontalLayout>
        
        <!-- 底部状态栏 -->
        <HorizontalLayout height="25" bkcolor="#FFEEEEEE" inset="5,0,5,0">
            <Label text="Ready" />
            <Label text="All controls initialized." align="right" />
        </HorizontalLayout>

    </VerticalLayout>
</Window>
```

### 关键点说明：

1.  **布局嵌套**：
    *   使用了 `VerticalLayout` 作为主容器，模拟常见的窗口结构（标题栏、内容区、状态栏）。
    *   使用了 `HorizontalLayout` 将内容区分割为左右两栏。
    *   使用了 `TabLayout` + `Option` (group, bindtablayoutname) 实现了标签页切换功能。

2.  **控件展示**：
    *   **基础**：展示了 Button, Label, Edit, RichEdit, Option (Checkbox/Radio)。
    *   **列表**：展示了 List (带 Header), TreeView (带子节点), Combo (下拉)。
    *   **高级**：展示了 DateTime, HotKey, Slider, Progress。
    *   **容器**：展示了 TileLayout (平铺), TabLayout (切换), WebBrowser, GifAnim。

3.  **样式属性**：
    *   `bordersize="1" bordercolor="#FFCCCCCC"`：为各个区域添加边框，便于区分。
    *   `inset="10,10,10,10"`：设置内边距，防止控件紧贴边缘。
    *   `childpadding="5"`：设置子控件之间的间隙。

你可以将此代码保存为 XML 文件，并确保 `Resources` 目录下有相应的图片文件（如 `icon.png`, `progress.png` 等，如果没有，Duilib 会绘制默认样式或留空），即可运行查看。
