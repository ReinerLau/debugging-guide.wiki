## 再现 Bug

如 [demo](https://github.com/ReinerLau/debugging-guide/tree/main/src) 所示

<img width="546" height="42" alt="image" src="https://github.com/user-attachments/assets/1bdc2286-40a8-4149-b25f-ba0797d919e3" />

1. 在“数字1”输入框中输入 5
2. 在“数字2”输入框中输入 1
3. 点击“数字1 + 数字2”按钮
4. 期望下方显示“5 + 1 = 6”

结果显示“5 + 1 = 51”, 不符合期望效果

<img width="551" height="83" alt="image" src="https://github.com/user-attachments/assets/f8d90f7e-81f7-4c06-b0d6-8402eaa11983" />

## Sources 面板

Sources 面板专门用于调试 JavaScript, 打开 DevTools 并进入 Sources 面板, 会看到三个区域, 从左到右分别是:

- Page: 展示文件结构, 页面请求到的所有文件都列在了这里
- Code Editor: 选择 Page 中任意一个文件就可以在这里看到文件里面的内容
- Debugger: 包含各种调试 JavaScript 的工具

<img width="1840" height="1055" alt="image" src="https://github.com/user-attachments/assets/04e79e31-3bdc-47b1-a101-7b49aa176754" />

## 断点调试

从上面复现的 bug 可以初步推断问题出在点击事件上, 展开 Debugger 区域下的 Event Listener Breakpoints 项, 这里包含可以对页面进行断点监听的所有事件类型, 勾选 Mouse - click 事件, 现在触发 click 事件后页面就会暂停并在 Code Editor 中高亮事件对应函数中的第一行, 点击页面顶部的 Resume Script Execution 蓝色按钮或按 F8 页面就可以继续运行