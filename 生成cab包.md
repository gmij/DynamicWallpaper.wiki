制作windows主题包过程中，踩了个坑，一开始只知道这东西是个压缩包，所以直接把deskthemepack后辍就改成了zip，然后就正常提取其中的主题等文件了，等文件格式各方面都搞定后，发现个很严重的问题，怎么把新的资源，写回到cab文件中？

查询后，主流的是下面两个方案：
1. makecab.exe
2. cabarc.exe

经尝试，确实都可以，但是makecab要导入一个子目录下的所有文件，特别麻烦，所以改用cabarc来做打包了。 可以使用如下命令：

cabarc -r -p N target.cab *.*

其中

-r是表示递归下级目录

-p是表示保持目录结构

同时，这个命令的参数顺序，不能乱，一定是cabarc -r -p N 这样的顺序，如果变成cabarc N -r -p 将会报错。 

Usage: CABARC [options] command cabfile [@list] [files] [dest_dir]

在解决了打包问题后， 想着用进程的方式唤醒来打包，总感觉不是那么靠谱，有没有其它的方案可行呢？

于是，先后尝试了最熟悉的dotnetzip， 以及微软自带的压缩库，aspose.zip等， 但无一另外的失败了，打出来的cab格式，总是有些奇怪的问题。

最后，在微软官方资料上，找到了一份相对有效的资料：https://social.msdn.microsoft.com/Forums/en-US/1b6d3cbe-22ba-450b-b48f-b5d4a2644ae4/how-to-create-cab-files-in-c?forum=windowsmobiledev

对的，使用MSFTCompression.Core.Cab，直接在.net中集成即可(这个包是.NET Core 3.1的类库)，且可以直接添加一个目录。完美。

![image](https://github.com/gmij/DynamicWallpaper/assets/22893579/41fa6e92-a89b-4b14-a48b-7b5fcb9c42e7)



