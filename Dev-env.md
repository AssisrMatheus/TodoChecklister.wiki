To create TodoChecklister I'm using [VSCode](https://code.visualstudio.com/) with the following extensions:

- [vscode-lua](https://marketplace.visualstudio.com/items?itemName=trixnz.vscode-lua)
- [vscode-lua-format](https://marketplace.visualstudio.com/items?itemName=Koihik.vscode-lua-format)
- [WoW Bundle](https://marketplace.visualstudio.com/items?itemName=Septh.wow-bundle)
- [XML Tools](https://marketplace.visualstudio.com/items?itemName=DotJoshJohnson.xml)
- [EmmyLua](https://marketplace.visualstudio.com/items?itemName=tangzx.emmylua)

## How to set up [EmmyLua](https://emmylua.github.io/) on VS Code
> The steps are for Windows 10 operating systems, but if you know how to set up environment variables in it you can get it to work on other SOs as well.

EmmyLua is a language server(which uses lsp: language server protocol). It is a running server on your computer that analyzes your file and gives your IDE important information. The [EmmyLua](https://marketplace.visualstudio.com/items?itemName=tangzx.emmylua) extension depends on [JAVA SE SDK](https://www.oracle.com/technetwork/java/javase/downloads) installed, `JAVA_HOME` set to the installation folder of your sdk, and the SDK's `/bin` folder set up on your path.

If you don't know how to do it, follow this simple tutorial:

- First, you have to install the [JAVA SE SDK](https://www.oracle.com/technetwork/java/javase/downloads). While installing, make sure to write down your installation folder somewhere(in my case, `C:\Program Files\Java\jdk-13\`)  
    ![Java SDK Installation path](https://i.imgur.com/6hL59Hh.png)
- Now, you have to set up an environment variable with the name `JAVA_HOME` pointing to the path you have just installed java to.  

    **If you have a different operating system, [this website](https://www3.ntu.edu.sg/home/ehchua/programming/howto/JDK_Howto.html) might help you**  

    Windows 10:  
    - Press the <kbd>⊞ Win</kbd> button and start typing "env" and select the "Edit the system environment variables" item.   
    - It should open a window that look like this   
        ![Windows "system environment" settings](https://i.imgur.com/qo3a695.png)
    - Click on `Environment Variables...` button, right in the bottom. A new window should appear.   
    - This window have two `New...` buttons. We will have to click on both of them, one at a time.  
    - Click on any of the `New...` buttons and add the path you've installed your SDK to.  
    ![Setting up JAVA_HOME](https://imgur.com/YHk7Gi9.png)  
    - Now, click on the **OTHER** `New...` button and do the same thing.  
- It is also recommended adding the SDK's `/bin`(C:\Program Files\Java\jdk-13\ **bin** ) folder to your path.  

    **If you have a different operating system, [this website](https://www3.ntu.edu.sg/home/ehchua/programming/howto/JDK_Howto.html) might help you**  


    - On that same window, look for a variable named `Path`(in the top and bottom sides):  
        ![Path variable](https://i.imgur.com/GZLTDve.png) 
    - With the `Path` line selected, click on `Edit...` button and add `YOUR_SDK_FOLDER`\bin in a new line:  
![Adding value to path](https://i.imgur.com/uaMwjOt.png)
    - Repeat the same process clicking on the other `Edit...` button for the other `Path`.  
- Confirm by click `OK` in every window.  
- Install [EmmyLua extension](https://marketplace.visualstudio.com/items?itemName=tangzx.emmylua)
- **Restart VSCode** and if it's still not working. Restart your computer.
- It should now be working!! 🎉 🎉 🎉 