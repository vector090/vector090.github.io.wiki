使用
====

1.  搜索文件的时候，搜索词最好长于三个或四个字符，尤其是对于中文，否则的话搜索结果可能不符合期望。

2.  ownCloud自带回收站功能，这意味着无论是从Web端删除文件还是通过客户端删除文件（例如Folder
    Sync设置了Sync
    deletion），被删除的文件都可以在回收站找到。如果对误删除很在意的话，还可以设置回收站永远不自动清空。

3.  文件支持版本号！意味着不用担心文件被误修改或者误删除了。

4.  照片/视频：照片是直接有Gallery插件、按目录来展示图片的。视频也直接支持浏览器内播放。（要播放音乐的话，也有个Music插件，亲测可用）。照片同步，可以用Folder
    Sync设置，不过更方便的是用QuickPic本身支持的云设置。总而言之是比ownCloud自己的Android
    App强：那个货，几乎每次上传文件都卡顿。

    1.  支持多个用户之间共享文件夹和文件。所以各自拍的照片可以有选择的互相传阅了。

    2.  奇葩的是，即使设置了只读共享，共享出去的文件夹居然能被对方改名（也可以移动），不过也只体现在对方那里是新名字，自己这边看到的还是原先的名字。而且自己这边改名，对方看到也依然是共享时的名字。看来是共享时就拷贝了一份名字。

5.  Contacts、Calendar：直接用Android自身的同步来设置。（刷别的ROM比如某米的被阉割掉了这个功能，就悲催了）

6.  Task：安卓上的App安装略显麻烦，而且感觉不太可靠，实在有需要再研究。现在用todo.txt并且用git和Folder
    Sync同步，已经足够好用了。

7.  ownNote：支持富文本，可以作为代替Evernote的备选。但是没有搜索功能。差评。

8.  Document: 在线编辑Office文档。按需安装。

9.  Bookmark：如果已经使用了Chrome+XMarks来同步书签，那么Bookmark这个插件可以无视。

10. 总体使用方式建议：

    1.  手机备份照片：用QuickPic时，里面设置的ownCloud地址填局域网地址，这样即使在手机使用共享WIFI热点时也不至于会消耗流量去做同步，仅在局域网的情况下才做同步。

    2.  手机备份任意文件夹：用Folder Sync，设置思路同上。

    3.  远程Web访问：选个DDNS服务（例如f3322.net或者花生壳等），这样在需要访问云空间的时候，在浏览器上通过域名就能访问到。

    4.  远程用客户端软件访问：同上，因为不担心流量的问题，所以用域名即可。

 

安装搭建
========

1.  依赖环境：基本上就按照
    [这里](<https://doc.owncloud.org/server/9.0/admin_manual/installation/source_installation.html#example-installation-on-ubuntu-14-04-lts-server>)
    写的来，安装apache2，mariadb，一堆php组件。

    1.  [配置apache](<https://doc.owncloud.org/server/9.0/admin_manual/installation/source_installation.html#apache-web-server-configuratio>)；

    2.  建议[启用SSL](<https://doc.owncloud.org/server/9.0/admin_manual/installation/source_installation.html#enabling-ssl>)，因为需要远程访问时要保护数据安全。

2.  ownCloud本身：下载最新的包，解压为 /var/www/owncloud ，然后设置该有的权限。

3.  打开 http://localhost/owncloud，就可以
    [配置数据库](<https://doc.owncloud.org/server/9.0/admin_manual/installation/installation_wizard.html#data-directory-location>)
    和初始用户密码了。（在mariadb下创建用户，需要用Linux下的root用户无密码登入，然后
    [创建owncloud数据库用户](<https://doc.owncloud.org/server/9.0/admin_manual/configuration_database/linux_database_configuration.html#configuring-a-mysql-or-mariadb-database>)
    ）

4.  这样下来就可以使用了。

5.  （可选项）为提高性能，配个缓存吧，Redis比较流行，按[这样](<https://doc.owncloud.org/server/9.0/admin_manual/configuration_server/caching_configuration.html#id4>)配。（注意如果走unix
    socket的话，redis.conf里写的权限得设置正确，懒的话直接777）

6.  为了有些自动任务能执行，最好用crontab来[设置可靠的cron](<https://doc.owncloud.org/server/9.0/admin_manual/configuration_server/background_jobs_configuration.html#cron>)。

7.  性能优化的tip，参见
    [这里](<https://doc.owncloud.org/server/9.0/go.php?to=admin-performance>)。

8.  安全方面的tip，参加
    [这里](<https://doc.owncloud.org/server/9.0/go.php?to=admin-security>)。

9. 自己总结的性能优化技巧：既然是私有云，而且很多是照片，在生成图片缩略图的时候比较费CPU，而且如果是共享照片目录给其他用户（比如父母等），那么其他用户在查看这些图片目录时又要生成一次缩略图，比较不经济，所以优化手段是：把每个用户的owncloud/data/$USER/thumnails目录统一拷贝到外边一个公共目录，然后链接覆盖回各个用户，这样就可以共享同一套缩略图了。

 

（吐槽：官方文档写的太离散，就不能一个地方走完，非得跳来跳去晕掉。）

 

维护
====

1.  云文件：云端文件都是以原始文件形式存放在/var/www/owncloud/data/\$USER目录下，因此管理非常容易（比如手工备份/迁移，或者从别的网盘导出内容后直接灌到这下面）。

2.  Contacts、Calendar等基本应用，数据是存在MySQL里。ownCloud本身就有个OwnBackup插件可以进行自动备份，可以使用（或者自己想写个定期dump
    MySQL的脚本也不难）。有了这两个东西，就可以既不依赖谷歌的同步服务，又不需要依赖第三方联系人/日历同步应用（例如蜡笔同步、中华万年历等）了，不过如果要处理重复联系人的时候，还是要靠蜡笔同步之类比较方便。
    ——在用虚拟机试验ownCloud的时候，一次非法关机，就把MySQL的Innodb给搞挂了。MySQL太不放心。

 

 

操作系统方面
============

1.  为了使用和维护方便，采用Ubuntu
    Desktop。配好系统、装好软件后可以修改grub改为启动后进入文本模式，进一步省电（16.04里是用systemd来管理服务了，所以只改/etc/default/grub还不管用，可能还得[改掉systemd的default模式](<https://www.digitalocean.com/community/tutorials/systemd-essentials-working-with-services-units-and-the-journal>)。有需要再研究）。

2.  为避免掉电导致的数据损坏问题，设置上电池低电时Hibernate或Power
    off。启用Hibernate的方法谷歌可见（Ubuntu官网也有说明）。

3.  闲时如何让硬盘休眠，减少功耗、节约电能：

    1.  减少系统里不必要的定时任务 （本身就不多）

    2.  [据说频繁启动关闭休眠会造成硬盘损坏](<http://forum.ubuntu.org.cn/viewtopic.php?t=84829>)，怕了，算了不搞这个优化也罢。

 
