# 准备环境
1.openshift账号以及一个DIY环境（Do-It-Yourself 0.1 Cartridge），您可以使用RHC或者WEB控制台。
                        
https://openshift.redhat.com/app/console/application_type/cart!diy-0.1
                   
2.使用PUTTY或者XSHELL生成密钥，并且连接openshift-DIY环境。
# 编译安装
进入临时文件目录，clone代码。您也可以仅下载/上传nginx.sh文件，该脚本会自动下载代码。
              
`cd /tmp`
       
`git clone https://github.com/ACGunion/openshift-php7.git php7`
                
进入代码目录，执行安装脚本。
                 
`cd php7`
           
`chmood 755 nginx.sh`
               
`./nginx.sh`
            
接下来脚本会自动执行编译安装全部程序。编译过程长达一个小时，编译过程中请勿断开SSH连接，若中断则需要重新编译。

# 配置文件
...