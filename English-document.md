Welcome to the Easy-Markdown-Migrate wiki!

1\. Development Background  
==========================

Markdown is a lightweight markup language that allows people to write documents in an easy-to-read and easy-to-write plain text format, making it very suitable for use as document drafts or notes. In daily use, the management of Markdown is generally divided into **local management** and **image bed management**. However, both methods have significant **limitations** when it comes to **file migration** scenarios.  

*   **Local Management**:  
    *   Images are usually managed in the `./images` folder in the root directory. But as the number of draft posts accumulates, the `./images` folder becomes cluttered with too many images, making it difficult to migrate individual files and their associated images, categorize posts, and achieve note migration.  
    *   When files need to be published as blog posts, local image links become invalid.  
*   **Image Bed Management**:  
    *   It is common to set up pasting of single images to automatically upload to the image bed. Although convenient to use, this can easily lead to a large accumulation of useless resources on the image bed platform.  
    *   Although this temporarily avoids local migration issues, moving image bed resources does not automatically update Markdown links, leading to more difficult image bed migration problems and potential loss of resources.  
    *   Due to the variability of popular hosting platforms and their storage capacity limitations, when it is necessary to migrate the image bed, resources still need to be downloaded to the local area, and local management cannot be avoided.  

Based on the above requirements, a tool has been developed that places management actions locally, completes **automatic linking**, and extends **image bed publishing** services. This tool automatically maintains the relationship between local `markdown` and `image`, supports the upload and download of image beds, and ensures the validity of resources in all migration scenarios. The specific features are as follows:  

*   **Local Migration**:
    
    1.  When you need to move a specified file, it supports one-click `migration` of md files and their affiliated images to the target location.  
    2.  When you need to move specified content (including `image URLs`), it supports one-click `copy/cut/paste`.    
    3.  When you need to delete a specified file, it supports one-click `discard` of md files and their affiliated images to the `.recycle` folder.  
    4.  When you need to delete specified content (including `image URLs`), it supports one-click `deletion` of content and moves affiliated images to the `.recycle/images` folder.  
*   **Image Bed Migration**:  
    
    1.  When you need to publish a specified file as a blog post, it supports one-click upload of images to the image bed and generates an `online` version of the file, where the `url` is replaced with the image bed link.  
    2.  When you need to back up network resources, it supports one-click download of images to the `./images` folder and automatically replaces them with local links.  
*   **Image Management**:  
    
    1.  When you need to check the image status, there is no need to open a renderer; it supports one-click `analysis` of the current image resources.  
    2.  When you need to move affiliated images to a specified file only, it supports one-click `migration` of affiliated images to the target location.  
    3.  When you need to convert the image `URL` format, it supports one-click relative/absolute path `conversion`.  

2\. Usage Documentation  
=======================

2.1. Local Migration Scenario
-----------------------------

1.  **File Migration** When writing daily records and essays, you often won't categorize them in advance. As the amount of written content increases, you often need to adjust the directory structure. To meet this requirement, the plugin automatically binds URL links with corresponding images to achieve one-click migration. Specifically, you first need to open the Markdown file that needs to be migrated and click the `migrate file` option (shortcut key ctrl+shift+m). ![alt text](images/migrate.gif)  
2.  **Content Migration** When drafting documents, you often adjust the content multiple times, including image adjustments. This plugin supports one-click copy, cut, paste, and delete operations through `url`. For example: You first need to open the Markdown file that needs to be migrated and click the `Copy With Content`, `Paste With Content` options (shortcut keys `ctrl+shift+c` and `ctrl+shift+v`), to achieve content (including image resources) copy and paste. ![alt text](images/copy.gif)   
3.  **Delete Content** When adjusting documents, you often need to delete excess content, including image resources. This plugin supports one-click deletion of content, including moving excess image resources in the content to the `./recycle/images` trash can. Specifically, you first need to open the Markdown file that needs to be deleted and click the `delete with images` option (shortcut key `ctrl+shift+d`). ![alt text](images/delete.gif)  
4.  **Delete File** When updating document versions, you often delete excess documents, but after deleting Markdown files, their affiliated resources are still in place. To solve this problem, this plugin supports one-click movement of files and their affiliated resources to the `./recycle` trash can. Specifically, you first need to open the Markdown file that needs to be deleted and click the `drop file to trash` option (shortcut key `ctrl+shift+d`). [images/drop.gif]![alt text](images/drop.gif)  

2.2. Image Bed Migration Scenario  
---------------------------------

1.  **Publish Blog** When the local document draft is adjusted, it is often necessary to put the document online or publish it as a blog. To facilitate traceability and archiving, this plugin supports one-click upload of the current document's images and generates a blog version of the document backup. Specifically, you first need to open the Markdown file and click the `Upload Images` option to achieve image upload and generate a blog version of the document backup. ![alt text](images/upload.gif)  
2.  **Backup Network Resources** When copying network content, image links depend on the network, and when the network is unavailable, images cannot be displayed normally. To solve this problem, this plugin supports one-click download of network resources in the file. Specifically, you first need to open the Markdown file containing network images and click the `Download Images` option to automatically download network link images to the `./images` folder under the current path and automatically update the links in the file to local connections. ![alt text](images/download.gif)  

2.3. Image Management Scenario  
------------------------------

1.  **Analyze Image Links** When writing Markdown documents, you are often in edit mode, and if you need to confirm the validity of the images, you need to open the renderer. This plugin provides one-click image analysis. Specifically, click the `Analyze Image Links` option (shortcut key ctrl+shift+a) to analyze the images in the current document and print the analysis report. ![alt text](images/analyse.gif)  
2.  **Image Migration** By default, this plugin uses the `./images` folder to store images during the migration process. If you need to adjust the image storage structure, this plugin supports one-click image migration and automatically updates image links. Specifically, you first need to select the image URLs in the Markdown file that need to be migrated and click the `move select images` option. ![alt text](images/move.gif) 
3.  **Convert Format** When inserting local resources, the URL is often an absolute path. This plugin supports one-click path format conversion. Specifically, when you select content containing URLs that need to be converted, click the `Absolute<->Relative` option to convert the image path. ![alt text](images/convert.gif)   