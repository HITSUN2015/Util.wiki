查询项目地址
git config --get remote.origin.url

git remote show origin

git branch -vv

关于git ignore要知道，git ignore是需要上传到远端，供大家使用的。而 execlude配置是在.git/目录下，不会上传到远端，所以他是用来给本地自己用的