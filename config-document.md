1\. Configuration Document  
==========================

Install the plugin through the [Plugin Marketplace](https://marketplace.visualstudio.com/vscode) or by searching within VSCode to use all local management features.     
![alt text](images/image.png)    
If you need to use image bed upload, you need to complete the relevant image bed configuration.  

1.1. Image Bed Configuration  
----------------------------

The plugin's upload functionality mainly relies on [PicGo](https://github.com/PicGo/PicGo-Core). Since the plugin integrates the necessary dependencies, you do not need to download PicGo; you just need to configure the image bed information. According to its [official documentation](https://picgo.github.io/PicGo-Core-Doc/zh/guide/config.html target=), the plugin needs to generate the configuration item `picBed`, for example, the specific GitHub configuration is as follows:  

```json

    {
      "picBed": {
        "uploader": "github", // Represents the current default image bed as SM.MS,
        "github": {
          "repo": "", // Repository name, format is username/reponame
          "token": "", // GitHub token
          "path": "", // Custom storage path, such as img/
          "customUrl": "", // Custom domain name, note to add http:// or https://
          "branch": "" // Branch name, default is main
        }
      },
      "picgoPlugins": {} // Reserved for plugins
    }
```

### 1.1.1. GitHub Image Bed  

To activate the GitHub image bed in the plugin, the specific process is as follows:  

**1.** First, you need to have a GitHub account. Registering for GitHub should be self-explanatory.  

**2.** Create a new repository  

![](https://pic.molunerfinn.com/picgo/docs/create_new_repo.png)  

Note the repository name you choose. 

**3.** Generate a token for PicGo to operate your repository:  

Visit: https://github.com/settings/tokens  

Then click `Generate new token`.  

![](https://pic.molunerfinn.com/picgo/docs/generate_new_token.png)  

Check the repo box. Then scroll to the bottom of the page and click the green `Generate token` button to create the token.  

![](https://pic.molunerfinn.com/picgo/docs/20180508210435.png)  

**Note:** This token will only be displayed once after generation! You need to copy this token and save it elsewhere for future use.  

![](https://pic.molunerfinn.com/picgo/docs/copy_token.png)  

**4.** Configure PicGo  

*   Open VSCode settings (`Ctrl` + `,` or `Cmd` + `,`), find the plugin's configuration item, and modify the relevant PicGo content.  
*   The repository name `repo` format is `username/repository`, for example, if I created a repository called `imagesBed`, the repository name I need to set in the plugin settings is `xiaohajiayou/imagesBed`.  
*   The branch is generally the default `main`.  
*   The `path` is a subdirectory under the remote image bed root directory, for example, if you need to create a folder called `test` to manage uploaded images, then set the `path` to `test/`.      
![alt text](images/image-1.png)  

With this, the configuration is complete and ready to use. When you upload, you will notice that your repository will also have new images:    
![alt text](images/image-2.png)  
