### 1. 查看与连接设备


```

adb devices               查看已连接设备


adb devices -l           显示更详细的设备信息


adb start-server       启动 ADB 服务


adb kill-server          停止 ADB 服务


adb kill-server
adb start-server       重启 ADB 服务


```

常见设备状态：

| 状态             | 含义                 |
| -------------- | ------------------ |
| `device`       | 设备已正常连接            |
| `unauthorized` | 手机尚未允许 USB 调试授权    |
| `offline`      | 设备已连接，但通信异常        |
| `无设备`          | 驱动、数据线或 USB 调试存在问题 |

### 2. 无线连接设备
==手机和电脑需要处于同一网络==
```
# 先通过 USB 连接设备，然后开启 TCP 模式
adb tcpip 5555

# 查看设备的 IP 地址
adb shell ip addr show <wlan0>

# 连接设备
adb connect <192.168.1.100:5555>

# 查看连接结果
adb devices

# 断开指定设备
adb disconnect <192.168.1.100:5555>

# 断开所有无线设备
adb disconnect

adb usb      恢复USB模式
```

### 3. 进入 Android Shell
```
# 进入指定设备终端
adb -s <设备名称> shell

# 直接执行一条命令
adb shell <ls /sdcard>

# 查看当前用户
adb shell whoami

# 查看系统属性
adb shell getprop

# 查看 Android 版本
adb shell getprop ro.build.version.release

# 查看 SDK 版本
adb shell getprop ro.build.version.sdk

# 查看设备型号
adb shell getprop ro.product.model

# 查看设备品牌
adb shell getprop ro.product.brand

# 查看设备 CPU 架构
adb shell getprop ro.product.cpu.abi

exit    退出Shell
```

### 4. 安装与卸载 APK
(略)


### 5. 查询应用包名
```
# 查看所有应用包名
adb shell pm list packages

# 查看当前焦点窗口对应的包名和Activity 
adb shell "dumpsys window | grep -E 'mCurrentFocus|mFocusedApp'"

# 查看系统应用
adb shell pm list packages -s

# 直接按后缀全盘扫描（过滤权限报错噪音）
adb shell "find /system /vendor /product /system_ext /oem /odm /preload /data -name '*.apk' 2>/dev/null"

# 搜索包含指定关键词的包名
adb shell pm list packages | grep <packages name>

# 实用技巧：在车机上打开目标 App，直接获取当前前台应用的包名 
adb shell dumpsys activity activities | grep -E "mResumedActivity|topResumedActivity"

# 查某个包名对应的 APK 路径
adb shell pm path <包名>

# 拉取单个 APK
adb pull /system/priv-app/CarControl/xxx.apk ./xxx.apk
```


### 6. 启动和停止应用
(略)





### 7. 提取系统的固件信息
```
# 绝大多数安卓分区位于 `/dev/block/` 目录下，普通用户权限无法直接读取，必须提权

# 搜索 by-name 目录的实际位置 find /dev/block -name "by-name"
find /dev/block -name "by-name"

# 根据上一步查到的路径列出所有分区（以下是常见路径示例） 
ls -la /dev/block/by-name 
# 或 
ls -la /dev/block/bootdevice/by-name



实际提取时，重点关注以下常见分区：

- **`boot` / `init_boot`**：包含内核与启动镜像（最常提取，用于 Root 修补或救砖备份）。
    
- **`recovery`**：恢复模式分区。
    
- **`system` / `vendor` / `product` / `odm`**：系统和厂商驱动核心固件。较新的安卓车机通常会将这几个分区合并打包在一个名为 **`super`** 的动态大分区中。
    
- **`vbmeta`**：启动校验分区。




注：**A/B 双槽位检查**：如果列出的分区带有 `_a` 和 `_b` 后缀（例如 `boot_a`、`boot_b`），先执行以下命令确认当前正在运行的是哪个槽位，避免提取到旧版本固件：

getprop ro.boot.slot_suffix

_验证方法：_ 终端清晰列出每个分区名对应的块设备指向（例如 `boot` 指向 `/dev/block/mmcblk0p15` 或 `/dev/block/sda15`），且能确定当前活跃的槽位后缀。



注：执行 dd 命令时，if= 代表输入源（车机分区），of= 代表输出目标（保存的镜像文件）。如果将两者写反，会直接覆写车机底层分区导致车机变砖无法开机。执行回车前请务必二次核对！



### 通过 ADB 管道直接流式写入电脑
adb exec-out "dd if=/dev/block/by-name/boot 2>/dev/null" > boot.img

# 若需要通过 su 提权执行： adb exec-out "su -c 'dd if=/dev/block/by-name/boot 2>/dev/null'" > boot.img



**查看车机原分区的精确大小与 SHA256 值**
adb shell "su -c 'blockdev --getsize64 /dev/block/by-name/boot && sha256sum /dev/block/by-name/boot'"







```














### 8 导出Android日志
```
# logcat导出日志
adb logcat -v threadtime > xxx.txt
```



### 9
(略)

### 10. 查看日志
```
abd logcat      实时查看日志
adb logcat -c   清空日志
adb logcat *:E   只查看错误日志
```








































