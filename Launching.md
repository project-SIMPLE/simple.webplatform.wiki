First and foremost, Gama Server Middleware based on Node.js technology. It is imperative to install the latter via this link: [https://nodejs.org/](https://nodejs.org/). 

After installation, if the ```node``` command is not recognized in your environment variables, please run the commands below in the node.js console.

Cette étape n'est à réaliser qu'une seule fois lors de la première installations. Après cette étape, vous pouvez lancer le Middleware.

Afin de lancer le middleware: 
- Si vous utilisez Windows: exécutez ```start.bat```, located in the project root directory
- Si vous utilisez MacOS: exécuter ```start.sh```, located in the project root directory

When the middleware is launched, it opens several Internet ports. If these ports are already occupied by another program, you'll see this in the console. To remedy this problem, you need to change the ports used in ```settings.json```, and in particular change the problematic port.


In general, I suggest you take a look at ```settings.json``` to understand the global variables used by the middleware.