#使用
1. 搜索的时候，搜索词最好长于三个或四个字符，尤其是对于中文，否则的话搜索结果可能不符合期望。
1. 

#搭建和维护
1. 关于云文件：云端文件都是以原始文件形式存放在/var/www/owncloud/data/$USER目录下，因此管理非常容易（比如手工备份/迁移，或者从别的网盘导出内容后直接灌到这下面）。
1. 关于Contacts、Calendar等基本应用，数据是存在MySQL里。ownCloud本身就有个OwnBackup插件可以进行备份，可以尝试使用（如果需要，自己写个定期dump MySQL数据的脚本也不难）。
1. 关于ownNote：支持富文本，可以作为代替Evernote的备选。但是没有搜索功能。差评。
1. 关于Bookmark：如果已经使用了Chrome+XMarks来同步书签，那么Bookmark这个插件可以无视。