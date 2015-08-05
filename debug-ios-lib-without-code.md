## How to debug your iOS framework or library, without the source code of the app?

### Who might be interested in this?
1. you works on a framework or library, which is not open source. so need to deliver the binary to the customer.</br>
   作为独立第三方库的作者，你并不开源代码，所以需要以二进制形式发布库。
2. the customer reports a tough bug to you, which may be a crash, a leak, or something wrong, but cannot be repro-ed in your demo code.</br>
   你的客户报了一个很棘手的bug，没准是个crash/leak，百思不得其解，也没法在你自己的demo工程里复现。
3. let's debug your code, which is linked into the app, without the access to the code of your customer.</br>
   这种情况下，你可以考虑在你客户的app上调试库的代码，而无需他app的任何代码。

### Platform:
iOS only

### How?
1. make a DEBUG build of the framework.</br>
   编译一个DEBUG版的库。
2. let your customer link the DEBUG build into its app, and send you the IPA and dSYM.</br>
   让客户将DEBUG库链接进他的app，并将IPA和dSYM文件发给你。
3. install the IPA into your device. </br>
   将IPA安装到你的设备上。</br>
   (optionally) you need the provision from the customer, if your device is NOT jail-broken.</br>
   如果你的设备未越狱，你还需要从客户那获得对应的provision文件。
4. launch the app on the device.</br>
   在设备上启动app。
5. open the framework project with XCode, then attach to the process of the app. </br>
   在XCode里打开你的工程，点击"Debug"->"Attach to Process"。</br>
   (have a rest) it would take a few minutes...</br>
   别急，attach比较耗时。
6. pause the process</br>
   暂停进程。
7. in the lldb command window, type "add-dsym /.../(path-to-dSYM-file)/app.dSYM"</br>
   在命令行窗口里，输入"add-dsym /.../(dSYM路径)/app.dSYM"</br>
8. set any break-points you need</br>
   在你需要的代码行设置断点。
9. resume the process, try to repro the bug, and have a good luck :)</br>
   恢复进程，尝试复现bug，应该就能发现问题所在:)

