# WM65 Launcher

> 本项目为个人使用方便，与 AI 协同制作。

WM6.5 风格的 Android 桌面启动器，包名 `com.wm65.launcher`，在 Android 14/15 上运行（Pixel 6 实机）。

当前版本：**v6.5p36（versionCode 98）**

![封面](images/cover.png)

## 截图

| 开始菜单抽屉 | 抽屉第二页 | 主屏应用列表 | 时钟天气部件 |
| --- | --- | --- | --- |
| ![](images/drawer-1.jpg) | ![](images/drawer-2.jpg) | ![](images/home-apps-1.jpg) | ![](images/clock-weather.jpg) |

| 主屏应用列表 · 第二页 | 启动器设置 | 内置便签 |
| --- | --- | --- |
| ![](images/home-apps-2.jpg) | ![](images/settings.jpg) | ![](images/notes.jpg) |

## 主要特性

- WM6.5 风格主屏：四色 P 图标、开始菜单式抽屉、A-Z 应用列表
- 抽屉标题栏内置搜索框（输入即筛，A-Z 排序）
- 竖屏 5 列，按 5 / 4 / 3 / 4 循环错落排列，少排自动居中；横屏 7 列分页翻页
- 时钟天气小部件、插件面板、消息/音乐小部件
- 通知使用权开关、双击锁屏无障碍服务、必应每日壁纸
- **内置便签**：本地 JSON 存储（SharedPreferences `wm65_notes`），不依赖任何外部记事本应用
  - 全屏卡片式编辑页：奶油纸面底色、顶部「删除 / 时间 / 分享 / 完成」
  - 单条便签可通过系统分享面板发送到任意应用
  - 列表页：头部只有便签图标 +「便签」文字，行内仅正文与时间
  - 左/右滑手势可开合便签面板

## 目录结构（反编译工程）

```
.                  apktool 工程根（apktool.yml / AndroidManifest.xml / res / smali*）
smali/            主 dex 反编译源码
smali_classes2/   第二个 dex
smali_classes3/   第三个 dex
res/              资源（values、drawable、layout 等）
```

## 构建

需要 JDK 11、apktool 2.10.0、Android SDK build-tools（zipalign / apksigner）与 android-35 平台。

```bash
# 1. 反编译原始 APK
java -jar apktool.jar d base.apk -o p9

# 2. 修改 smali / res 后重新打包
java -jar apktool.jar b p9 -o out.apk

# 3. 对齐与签名
zipalign -f 4 out.apk out_aligned.apk
apksigner sign --ks wm65.keystore --ks-pass pass:****** \
  --key-pass pass:****** --v1-signing-enabled true \
  --v2-signing-enabled true --v3-signing-enabled true \
  --out WM65桌面.apk out_aligned.apk

# 4. 校验
apksigner verify WM65桌面.apk
```

注意：apktool 打包若 `.catch` 标签缺失，可能静默产出 header 全 0 的坏 dex，构建后务必用 d8 合并三个 dex 做结构校验。

## 签名说明

本工程使用自建 keystore 签名（`CN=WM65 Mod`），与原版 `CN=WM65 Launcher` 不同，因此安装新版本前需要先卸载旧版（会清空桌面设置与本地便签）。

## 下载

- 最新 APK（v6.5p36 / 98）：[GitHub Release 下载](https://github.com/nianniannao/wm65-launcher/releases/download/v6.5p36/WM6.5.apk)

> 安装前请先卸载旧版；本地便签与桌面设置会一并清空。
>
> APK 与完整反编译源码（约 200 个 smali 文件、1.2MB）较难通过 GitHub 内容接口一次写入，如需全量源码入库请告知，可分批次推送。

## 版本历史

| 版本 | code | 说明 |
| --- | --- | --- |
| 6.5p36 | 98 | 撤掉位图二次缩放与裁切，壁纸按原始分辨率渲染，恢复高清；抽屉 5 列 / 错落列保留 |
| 6.5p35 | 97 | 修复错落列判断反向：竖屏按 5 / 4 / 3 / 4 循环，少于 5 个的排自动居中；横屏 7 列满排 |
| 6.5p34 | 96 | 修复方向判断写反导致竖屏被当成横屏、按 7 列挤压；竖屏回到 5 列、格宽 = 屏宽 / 5 |
| 6.5p33 | 95 | 加大抽屉行内边距与图标文字间距 |
| 6.5p32 | 94 | 壁纸密度缩放方案（后于 p36 撤回） |
| 6.5p29 | 91 | 修复横屏闪退：补全 createScaledBitmap 参数并加异常兜底；抽屉顶部留白与行距回退 |
| 6.5p28 | 90 | 横屏插件页最小高度试验；抽屉间距微调（后回退） |
| 6.5p27 | 89 | 竖屏抽屉间距还原到早期疏密感；横屏 7 列 / 每页 4 行 |
| 6.5p26 | 88 | 横屏插件行固定行高 |
| 6.5p25 | 87 | 页级权重与间距试验（观感不佳，已回退） |
| 6.5p24 | 86 | 横屏分页翻页；每页行数按横竖屏动态计算 |
| 6.5p22 | 84 | 横屏抽屉 7 列；旋转时重建页面 |
| 6.5p21 | 83 | 便签面板去掉「‹桌面 + 标题」整行；头部改为便签图标 +「便签」；onCreate 显式清除窗口 FLAG_SECURE（0x2000） |
| 6.5p20 | 82 | 面板标题「标签记事本」改为「便签」；应用名固定为内置便签 |
| 6.5p19 | 81 | 修复面板顶部显示「小黄条」的问题 |
| 6.5p18 | 80 | 回退列表实现，仅不再添加「未分类」控件 |
| 6.5p17 | 79 | 尝试重写列表行渲染（存在闪退，已回退） |
| 6.5p16 | 78 | 列表行渲染重写（存在闪退，已回退） |
| 6.5p15 | 77 | 隐藏列表行「未分类」标签 |
| 6.5p14 | 76 | 移除列表分类标签与筛选条（导致闪退，已回退） |
| 6.5p13 | 75 | 编辑器移除分类显示与编辑 |
| 6.5p12 | 74 | 修正页面底色透明度问题 |
| 6.5p11 | 73 | 顶栏单行 + 纸面卡片布局 |
| 6.5p10 | 72 | 顶栏两行 + 分类编辑（观感不佳，已弃用） |
| 6.5p9 | 71 | 分享按钮间距修正，设置页移除记事本入口 |
| 6.5p8 | 70 | 状态栏让位 + 牛皮纸配色 |
| 6.5p7 | 69 | 全屏卡片式便签编辑页 |
| 6.5p6 | 68 | 便签本地化 + 内置对话框 + 分享 |
| 6.5p5 | 67 | 外部便签打开逻辑通用化 |
| 6.5p4 | 66 | 候选便签应用 + openApp 通用化 |
| 6.5p3 | 65 | P 图标改回直立 |
| 6.5p2 | 64 | 倾斜 P + 去 ✕ + 搜索并入标题栏 |
| 6.5p | 63 | P 图标 + 抽屉搜索 + A-Z 排序 |
| 6.5 | 62 | 原始版本 |
