# 单片机引脚功能总表

一个单文件的静态网页，用来查 STM32F103C8T6、STM32F407VET6、MSPM0G3507 的引脚定义和复用功能。

![预览](preview.png)

## 功能

- 右上角切换三款单片机：STM32F103C8T6 / STM32F407VET6 / MSPM0G3507
- 搜索引脚号、引脚名、功能名（如 `PA9`、`USART1_TX`、`CAN`、`ADC3`、`68`）
- 按外设筛选，不同芯片的筛选按钮自动适配
- 深色 / 浅色主题切换，并记住上次的选择
- 全局背景图（50% 透明度），深浅色主题下保持可读
- 整屏固定布局，只有表格区域滚动，适合长期开着查资料

## 文件

```
index.html    网站本体（HTML + CSS + JS 全部内联，无依赖）
bg.jpg        全局背景图（页面中以 50% 透明度显示）
README.md     本说明
preview.png   预览图
```

双击 `index.html` 即可在本地使用。也可以直接部署到 GitHub Pages 等任何静态托管。

## 数据说明

| 型号 | 封装 | 引脚数 | 数据来源 |
| --- | --- | --- | --- |
| STM32F103C8T6 | LQFP48 | 48 | ST DS5319 Rev 20，复用参考 RM0008 |
| STM32F407VET6 | LQFP100 | 100 | ST DS8626 Rev 10，复用参考 RM0090 |
| MSPM0G3507 | LQFP-64 (PM) | 64 | TI SLASEX6C，数字复用由 PINCM.PF 选择 |

MSPM0G3507 这里按 LaunchPad 常见的 LQFP-64（PM）封装整理。如果你的板子是 48 脚（PT）封装，需要按对应封装补一份引脚表。

## 发布到 GitHub Pages

### 方式一：网页上传（不用命令行）

1. 打开 https://github.com/new ，新建一个仓库，比如 `mcu-pin-tables`，选 **Public**，不要勾选初始化 README。
2. 进入空仓库，点 **uploading an existing file**，把 `index.html`、`README.md`、`preview.png` 三个文件拖进去，点 **Commit changes**。
3. 进入仓库 **Settings → Pages**，Source 选 **Deploy from a branch**，Branch 选 **main**、目录选 **/(root)**，点 **Save**。
4. 等 1～2 分钟，访问：

   `https://<你的GitHub用户名>.github.io/mcu-pin-tables/`

### 方式二：命令行推送

在本目录执行（把 `<用户名>` 换成你自己的 GitHub 用户名）：

```bash
git init -b main
git add .
git commit -m "Add MCU pin tables"
git remote add origin https://github.com/<用户名>/mcu-pin-tables.git
git push -u origin main
```

如果提示没有配置身份，先执行：

```bash
git config user.name "你的名字"
git config user.email "你的邮箱"
```

推送完成后，同样在 **Settings → Pages** 里把 Source 设为 `main` 分支根目录。

### 方式三：放进现有仓库

比如放进 `learning_notes` 仓库的 `stm32-pins/mcu-table/` 目录，访问地址就是：

`https://ian-cyy.github.io/learning_notes/stm32-pins/mcu-table/`

## 维护数据

页面数据在 `index.html` 的 `<script>` 里：

- `PINS_F103`、`PINS_F407`、`PINS_MSPM0`：三颗芯片的引脚数组
- `MCUS`：型号名称、封装信息、筛选按钮配置

每个引脚对象的字段：

```js
{
  n: 10,                 // 引脚号
  nm: "PA0",             // 引脚名
  ty: "I/O",             // 类型
  cat: "GPIO",           // 分类：GPIO / SPEC / PWR / DBG
  ds: "GPIO / WKUP",     // 复位后功能
  af: { UART: ["USART2_CTS"], TIM: ["TIM2_CH1_ETR"] },  // 复用功能分组
  ad: "ADC12_IN0",       // 模拟 / 附加功能
  no: "……"               // 注意事项
}
```

改完保存刷新即可，不需要构建工具。
