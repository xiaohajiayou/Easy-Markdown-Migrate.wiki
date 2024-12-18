Configuration Document
======================

You can use all local features by installing the plugin through searching within VSCode.

![alt text](https://s2.loli.net/2024/12/11/vogf3ksj7l6DH1e.png)  

If you need to use an image hosting service, you must complete the relevant image bed configuration.

1.1. Image Bed Configuration
----------------------------

The plugin's upload function mainly relies on [PicGo](https://github.com/PicGo/PicGo-Core). Since the plugin integrates the necessary dependencies, you don't need to download PicGo; you just need to configure the image bed information. According to its [official documentation](https://picgo.github.io/PicGo-Core-Doc/zh/guide/config.html#%E9%BB%98%E8%AE%A4%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6), the plugin requires generating a configuration item `picBed`. For example, the specific configuration for GitHub is as follows:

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

Note: GitHub image beds are unstable in mainland China, while SM.MS can be accessed in China. (Currently, only GitHub and SM.MS image beds are supported, and other image beds are being adapted quickly. If you have any needs, please raise an issue! Please give me a star and follow to stay updated~)

### 1.1.2. SMMS Image Bed

**1.** Register for SMMS  
Go to the official website, register and log in to [SMMS](https://sm.ms/home/apitoken), and obtain the token value in the background.

**2.** Configure PicGo  
For the SMMS image bed, you only need to configure the token line.

![alt text](https://s2.loli.net/2024/12/20/W9KJunjIGvOFzfa.png)

### 1.1.1. GitHub Image Bed

To activate the GitHub image bed in the plugin, follow these steps:

**1.** You need to have a GitHub account. Registering for GitHub is self-explanatory.

**2.** Create a new repository

![](https://s2.loli.net/2024/12/11/znXV8vFiuWbZ3CR.png)  

Remember the name of the repository you created.

**3.** Generate a token for PicGo to operate your repository:

Visit: https://github.com/settings/tokens
Then click `Generate new token`.

![](https://s2.loli.net/2024/12/11/Pqxhwc3o6iRMjBG.png)  

Just check the repo box. Then scroll to the bottom of the page and click the green `Generate token` button to generate the token.

![](https://s2.loli.net/2024/12/11/eM9luIB7isJVSb2.png)  

**Note:** This token will only be displayed once after generation! You need to copy this token and store it somewhere for future use.

![](https://s2.loli.net/2024/12/11/5zwJ2hIbv8ori6X.png) 

**4.** Configure PicGo

*   Open VSCode settings (`Ctrl` + `,` or `Cmd` + `,`), find the plugin's configuration item, and modify the PicGo-related content.
*   The repository name repo should be in the format `username/repository`. For example, if I created a repository called `imagesBed`, in the plugin settings, I should set the repository name to `xiaohajiayou/imagesBed`.
*   The branch is generally the default `main`.
*   Path is the subdirectory under the remote image bed root directory. For example, if you need to create a folder called `test` to manage uploaded images, then the path should be set to `test/`.

![alt text](https://s2.loli.net/2024/12/11/zJaTKC58s1dW4Z2.png)  

Configuration is complete, and it can be used now. When you upload, you will find that new images will also be added to your repository:

![alt text](https://s2.loli.net/2024/12/11/LV7a1xg6yN8E9f3.png)  