最近运维同学为了提高安全性，用Google Authenticator对服务器加了双重认证，此后登录服务器需要先输入动态密码，在输入服务器密码。Google Authenticator相当于软token，对他了解的同学可以看下这篇文章：[谷歌验证 (Google Authenticator) 的实现原理是什么？](https://www.zhihu.com/question/20462696)。

运维同学的出发点是好的，但是我原来写的各种自动登录服务器的脚本统统失效了。蛋疼的是我现在登录服务器的流程变成了：

1. 掏手机（我的是iPhone）
2. 解锁，指纹识别经常失效，可能需要解锁*3
3. 打开Authenticator客户端，等待Verification Code更新大概1s
4. 记住Verification Code，然后到Mac端输入
5. 输入服务器密码，登录...

原本我只执行自己搞的一个命令就完事了，由于我经常需要登录各种不同的服务器，这种方式对工作效率的影响是可想而知的。

目前Google官方的客户端只有Android和iOS的，于是开始找找看有没有针对PC，发现有个针对Windows系统的WinAuth支持Google Authenticator，我无论工作、在家基本都用Mac，所以这个WinAuth我是没法用了，后来在GitHub上找到一个MacAuthenticator的工具，下载下来试用了一下基本能用，至少Mac端可以得到Verification Code不需要依赖手机了，但是依然解决不了效率问题，而且那个工具居然没法退出...

没个顺手的工具，看来还得我亲手开发个了。