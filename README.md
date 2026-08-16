# ROS 2 Humble Installation on Ubuntu 22.04 (VirtualBox)

This repository documents the installation and verification of **ROS 2 Humble Hawksbill** on **Ubuntu 22.04.5 LTS**, running as a virtual machine on a Windows host via Oracle VirtualBox. It was completed as part of the Robotics & Industrial AI (ROS) track of the SmartMethods Full Stack Robotics Engineer training program.

## Environment

|Component     |Detail                              |
|--------------|------------------------------------|
|Host OS       |Windows                             |
|Virtualization|Oracle VirtualBox                   |
|Guest OS      |Ubuntu 22.04.5 LTS (Jammy Jellyfish)|
|ROS Version   |ROS 2 Humble Hawksbill              |
|RAM           |4096 MB                             |
|CPU           |4 cores                             |
|Virtual Disk  |30 GB (VDI, dynamically allocated)  |

## Installation Steps

1. **Created a new virtual machine** in Oracle VirtualBox with the Ubuntu 22.04.5 desktop ISO, 4096 MB RAM, 4 CPU cores, and a 30 GB dynamically allocated virtual disk.
1. **Installed Ubuntu 22.04.5 LTS** inside the VM (erasing only the virtual disk — the host system was untouched).
1. **Installed VirtualBox Guest Additions** for proper display resolution and performance.
1. **Updated the base system**:
   
   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```
1. **Installed prerequisites and enabled the Universe repository**:
   
   ```bash
   sudo apt install software-properties-common curl -y
   sudo add-apt-repository universe
   ```
1. **Added the ROS 2 apt repository and signing key**:
   
   ```bash
   sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
   echo "deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu jammy main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
   sudo apt update
   ```
1. **Installed ROS 2 Humble Desktop**:
   
   ```bash
   sudo apt install ros-humble-desktop -y
   ```
1. **Configured the environment** to source ROS automatically in every new terminal:
   
   ```bash
   echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
   source ~/.bashrc
   ```
1. **Verified the installation**:
   
   ```bash
   echo $ROS_DISTRO
   # humble
   ```
1. **Tested inter-node communication** using the built-in talker/listener demo nodes (see [Verification](#verification)).

## Problem Encountered

The first installation attempt was made on **Ubuntu 24.04.4 LTS (Noble)**. When installing `ros-humble-desktop`, `apt` reported dependency resolution errors and several required packages could not be installed.

Checking the ROS 2 compatibility matrix confirmed that **ROS 2 Humble officially targets Ubuntu 22.04 (Jammy)**, not 24.04 (Noble) — which is instead the target for ROS 2 Jazzy. Based on this, a fresh virtual machine was provisioned with Ubuntu 22.04.5 LTS to match the required environment, and the installation was repeated successfully with no dependency issues.

## Verification

Running the demo publisher/subscriber nodes in two separate terminals confirmed that ROS 2 communication was working correctly:

**Terminal 1 — Talker**

```bash
ros2 run demo_nodes_cpp talker
# [INFO] [talker]: Publishing: 'Hello World: N'
```

**Terminal 2 — Listener**

```bash
ros2 run demo_nodes_py listener
# [INFO] [listener]: I heard: [Hello World: N]
```

The listener received messages matching the talker’s sequence numbers in real time, confirming a working ROS 2 Humble installation.

## Screenshots

All screenshots are in the [`screenshots/`](./screenshots) folder:

|#|File            |Description                                                                                                                  |
|-|----------------|-----------------------------------------------------------------------------------------------------------------------------|
|1|`vm.png`        |VirtualBox VM configuration (`Ubuntu 22.04 ROS2`)                                                                            |
|2|`os-check.png`  |`lsb_release -a` output — Ubuntu 22.04.5 LTS / jammy                                                                         |
|3|`ros-humble.png`|Completed `ros-humble-desktop` installation, `echo $ROS_DISTRO` output (humble), and `ros2 run demo_nodes_cpp talker` running|
|4|`listener.png`  |`ros2 run demo_nodes_py listener` receiving messages                                                                         |

## Conclusion

ROS 2 Humble was successfully installed and verified on Ubuntu 22.04.5 LTS running in Oracle VirtualBox. The initial OS/ROS version mismatch on Ubuntu 24.04 was diagnosed and resolved by aligning the guest OS with ROS 2 Humble’s supported target (Jammy), and the setup was confirmed working end-to-end via the talker/listener demo.

-----

# تثبيت ROS 2 Humble على Ubuntu 22.04 (عبر VirtualBox)

هذا المستودع يوثّق عملية تثبيت والتحقق من **ROS 2 Humble Hawksbill** على **Ubuntu 22.04.5 LTS**، اللي اشتغلت كجهاز افتراضي على جهاز Windows عبر Oracle VirtualBox. أُنجزت هذي المهمة ضمن مسار الروبوتات والذكاء الاصطناعي الصناعي (ROS) من برنامج SmartMethods التدريبي لشهادة Full Stack Robotics Engineer.

## البيئة

|العنصر                 |التفاصيل                            |
|-----------------------|------------------------------------|
|نظام الجهاز المضيف     |Windows                             |
|أداة الأجهزة الافتراضية|Oracle VirtualBox                   |
|النظام الضيف           |Ubuntu 22.04.5 LTS (Jammy Jellyfish)|
|إصدار ROS              |ROS 2 Humble Hawksbill              |
|الذاكرة (RAM)          |4096 MB                             |
|المعالج (CPU)          |4 أنوية                             |
|القرص الافتراضي        |30 GB (VDI، تخصيص ديناميكي)         |

## خطوات التثبيت

1. **إنشاء جهاز افتراضي جديد** بـ Oracle VirtualBox باستخدام نسخة Ubuntu 22.04.5 desktop، بذاكرة 4096 MB، 4 أنوية معالج، وقرص افتراضي 30GB بتخصيص ديناميكي.
1. **تثبيت Ubuntu 22.04.5 LTS** داخل الجهاز الافتراضي (المسح شمل فقط القرص الافتراضي — الجهاز المضيف الحقيقي لم يتأثر إطلاقًا).
1. **تثبيت VirtualBox Guest Additions** لتحسين دقة الشاشة والأداء.
1. **تحديث النظام الأساسي**:
   
   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```
1. **تثبيت المتطلبات الأساسية وتفعيل مستودع Universe**:
   
   ```bash
   sudo apt install software-properties-common curl -y
   sudo add-apt-repository universe
   ```
1. **إضافة مستودع ROS 2 ومفتاح التوقيع الرسمي**:
   
   ```bash
   sudo curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
   echo "deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu jammy main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
   sudo apt update
   ```
1. **تثبيت ROS 2 Humble Desktop**:
   
   ```bash
   sudo apt install ros-humble-desktop -y
   ```
1. **إعداد البيئة** لتشغيل ROS تلقائيًا في كل تيرمنال جديد:
   
   ```bash
   echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
   source ~/.bashrc
   ```
1. **التحقق من التثبيت**:
   
   ```bash
   echo $ROS_DISTRO
   # humble
   ```
1. **اختبار التواصل بين العقد (nodes)** باستخدام عقدتي talker وlistener التجريبيتين (انظر [التحقق](#التحقق)).

## المشكلة اللي واجهتها

المحاولة الأولى للتثبيت كانت على **Ubuntu 24.04.4 LTS (Noble)**. عند تثبيت `ros-humble-desktop`، ظهرت أخطاء بحل تبعيات الحزم (dependency errors) ولم يتمكن `apt` من تثبيت عدد من الحزم المطلوبة.

بعد مراجعة جدول توافق إصدارات ROS 2، تبيّن أن **ROS 2 Humble مخصص رسميًا لنظام Ubuntu 22.04 (Jammy)**، وليس 24.04 (Noble) — الذي يستهدفه إصدار ROS 2 Jazzy بدلاً من ذلك. بناءً على هذا التشخيص، تم إنشاء جهاز افتراضي جديد بنظام Ubuntu 22.04.5 LTS ليطابق البيئة المطلوبة، وأُعيد التثبيت بنجاح دون أي مشاكل بالتبعيات.

## التحقق

تشغيل عقدتي الناشر/المشترك (publisher/subscriber) التجريبيتين في تيرمنالين منفصلين أكد أن التواصل عبر ROS 2 يعمل بشكل صحيح:

**تيرمنال 1 — Talker**

```bash
ros2 run demo_nodes_cpp talker
# [INFO] [talker]: Publishing: 'Hello World: N'
```

**تيرمنال 2 — Listener**

```bash
ros2 run demo_nodes_py listener
# [INFO] [listener]: I heard: [Hello World: N]
```

الـ listener استقبل الرسائل بنفس أرقام التسلسل اللي أرسلها الـ talker في الوقت الفعلي، مما يؤكد نجاح تثبيت ROS 2 Humble.

## لقطات الشاشة

كل الصور موجودة بمجلد [`screenshots/`](./screenshots):

|#|الملف           |الوصف                                                                                                        |
|-|----------------|-------------------------------------------------------------------------------------------------------------|
|1|`vm.png`        |إعدادات الجهاز الافتراضي بـ VirtualBox (`Ubuntu 22.04 ROS2`)                                                 |
|2|`os-check.png`  |نتيجة `lsb_release -a` — Ubuntu 22.04.5 LTS / jammy                                                          |
|3|`ros-humble.png`|اكتمال تثبيت `ros-humble-desktop`، نتيجة `echo $ROS_DISTRO` (humble)، وتشغيل `ros2 run demo_nodes_cpp talker`|
|4|`listener.png`  |تشغيل `ros2 run demo_nodes_py listener` واستقبال الرسائل                                                     |

## الخلاصة

تم تثبيت ROS 2 Humble والتحقق منه بنجاح على Ubuntu 22.04.5 LTS بتشغيل داخل Oracle VirtualBox. التعارض الأولي بين إصدار النظام وROS على Ubuntu 24.04 تم تشخيصه وحله عن طريق مطابقة النظام الضيف مع الإصدار المدعوم رسميًا من ROS 2 Humble (Jammy)، وتم التأكد من عمل الإعداد بالكامل عبر اختبار talker/listener.