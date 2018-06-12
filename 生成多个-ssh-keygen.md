生成多个 ssh-keygen 一个用于自己开发活动，一个用于公司内部 git 

> step 1: 根据不同的邮箱生成 ssh key

    // github 邮箱 
    ssh-keygen -t rsa -C "yourmail@gmail.com" 
    // gitlab 邮箱 
    ssh-keygen -t rsa -C "yourmail@gmail.com" 

> **注意这里不想每次都权限验证不要输密码 不要密码 不要密码！**

这里不要无脑回车 第一个对话的时候写一个名字 例如：id_rsa_github, id_rsa_gitlab

> step 2: 在 ~/.ssh 目录下创建 config 并添加下面内容 

    # gitlab
        Host git.xxx.com // 这里填你们公司的 gitlab 网址即可
        HostName git.xxx.com  
        PreferredAuthentications publickey
        IdentityFile ~/.ssh/id_rsa_gitlab
        User xxx
    
    # github
        Host github.com
        HostName github.com
        PreferredAuthentications publickey
        IdentityFile ~/.ssh/id_rsa_github
        User tiva

> step 3: 在 gitlab 和 gitlab 账户中添加公钥

> step 4: 测试

     ssh -T git@github.com
     ssh -T git@git.xxx.com // 公司 gitlab 地址

    // 如果失败 ssh -vT 可以 debug

> step 5: 下完项目把本地的 user.email 和 user.name 改了！
