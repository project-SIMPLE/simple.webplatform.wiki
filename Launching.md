# Installation requirements: node.js
- **First and foremost,** Gama Server Middleware based on **Node.js** technology. It is imperative to install the latter via this link: [https://nodejs.org/](https://nodejs.org/). 

> [!TIP]
> After installation, if the ```node``` command is not recognized in **your environment variables**, please run the commands below in the **node.js console**.

This step only needs to be carried out once during the first installation. After this step, you can **launch the Middleware.**

# Launching Gama Server Middleware

- **To start the middleware:**


   - If you're using **Windows**: run ``start.bat``, located in the project root directory.

   - If you're using **MacOS**: run ``start.sh``, located in the project root directory.


> [!CAUTION]
> When the middleware is launched, it opens several **internet ports**. If these ports are **already occupied** by another program, you'll see this in the console. To remedy this problem, you need to **change the ports** used in ```settings.json```, and in particular change the problematic port.


> [!TIP]
> In general, I suggest you take a look at **```settings.json```** to understand the **global variables** used by the middleware.

