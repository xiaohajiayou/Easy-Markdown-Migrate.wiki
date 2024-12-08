
# 1. 配置文档  
通过[插件市场](https://marketplace.visualstudio.com/vscode)或vscode内搜索的方式，安装插件即可使用本地管理所有功能。     
![alt text](images/image.png)  
如需要使用图床上传，需要完成相关图床配置。     
## 1.1. 图床配置  
插件上传功能主要依赖[PicGo](https://github.com/PicGo/PicGo-Core)，由于插件集成了相关依赖，您无需下载PicGo，只需配置图床信息即可。根据其[官方文档](https://picgo.github.io/PicGo-Core-Doc/zh/guide/config.html#%E9%BB%98%E8%AE%A4%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)，插件需要生成配置项`picBed`，例如github配置具体如下：
```json
{
  "picBed": {
    "uploader": "github", // 代表当前的默认上传图床为 SM.MS,
    "github": {
      "repo": "", // 仓库名，格式是username/reponame
      "token": "", // github token
      "path": "", // 自定义存储路径，比如img/
      "customUrl": "", // 自定义域名，注意要加http://或者https://
      "branch": "" // 分支名，默认是main
    }
  },
  "picgoPlugins": {} // 为插件预留
}

```

### 1.1.1. GitHub图床  
为了在插件中启动github图床，具体流程如下：  
   
**1.** 首先你得有一个GitHub账号。注册GitHub就不用我多言。     

**2.** 新建一个仓库  

![](https://pic.molunerfinn.com/picgo/docs/create_new_repo.png)

记下你取的仓库名。     

**3.** 生成一个token用于PicGo操作你的仓库：  

访问：https://github.com/settings/tokens

然后点击`Generate new token`。     

![](https://pic.molunerfinn.com/picgo/docs/generate_new_token.png)

把repo的勾打上即可。然后翻到页面最底部，点击`Generate token`的绿色按钮生成token。     

![](https://pic.molunerfinn.com/picgo/docs/20180508210435.png)

\*\*注意：\*\*这个token生成后只会显示一次！你要把这个token复制一下存到其他地方以备以后要用。     

![](https://pic.molunerfinn.com/picgo/docs/copy_token.png)

**4.** 配置PicGo  
-  打开VSCode设置（`Ctrl` + `,` 或 `Cmd` + `,`），找到插件的配置项，修改picgo相关内容即可
- 仓库名repo的格式是`用户名/仓库`，比如我创建了一个叫做`imagesBed`的仓库，在插件的设置里我要设定的仓库名就是`xiaohajiayou/imagesBed`。     
- 分支一般默认`main`。     
- path为远端图床根目录下的子目录，比如需要创建一个叫做`test`的文件夹来管理上传图片，那么path就设定为`test/`。     
![alt text](images/image-1.png)

至此配置完毕，已经可以使用了。当你上传的时候，你会发现你的仓库里也会增加新的图片了：
![alt text](images/image-2.png)
