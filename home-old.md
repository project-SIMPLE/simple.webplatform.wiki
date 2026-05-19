# Home (old)

> [!CAUTION]
> ## This documentation is outdated and kept only for archiving purpose. Please go to the up-to-date documentation available here : 
> # https://doc.project-simple.eu/

**Gama Server Middleware is a tool made for creating multiplayer games using Gama.** It requires the parallel use of Gama Server in order to function. **Gama Server Middleware** server that can **connect to Gama Server** and allows **players to play** to a **Gama modelized game**. This server can **monitor** every **connections**. Thanks to the latter, **Gama model doesn't need to manage connections** with the players, it simply needs to **implement** in the simulation the commands of **what a player can do** and indicate which **outputs need to be retrieved** at each simulation cycle.

# Table of contents
* [Home][home]
* [Launching][launching]
* [Launching V2][launchingV2]
* [Monitor webpage][monitorwebpage]
* [Monitor webpageV2][monitorwebpageV2]
* [Player side][playerside]
* [Gama side][gamaside]
* [Global overview][globaloverview]
* [Examples][examples]
* [Documents & Materials][documentsmaterials]
* [Getting Started new middleware][GettingStartedNewMiddleWare]

[home]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki
[launching]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Launching
[launchingV2]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Launching-V2
[monitorwebpage]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Monitor-webpage
[monitorwebpageV2]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Monitor-Webpage-V2
[playerside]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Player-side
[gamaside]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Gama-side
[globaloverview]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Global-overview
[examples]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Examples
[documentsmaterials]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Documents-&-Materials
[GettingStartedNewMiddleWare]: https://github.com/project-SIMPLE/GamaServerMiddleware/wiki/Getting-Started-with-the-new-version-of-the-MiddleWare

# Introduction to Gama & Gama Server

- **Gama** is an **agent-based modeling** software. It uses a special programming language called **GAML** to describe simulation sequences.
- **Gama Server** is a **server** that can launch and run simulations using a web client connecting via **Websocket**.
- **Gama Server Middleware** is able to manage external connections to **Gama** and to connect to a **Gama simulation** using **Gama Server**. 

> [!TIP]
> Before going any further, you should familiarize yourself with **Gama** and **Gama Server** in particular.
>
>For more information on **Gama**: Please see the platform [https://gama-platform.org/](https://gama-platform.org/)
>
>For more informations on **Gama Server**: Please see the platform [https://gama-platform.org/wiki/HeadlessServer](https://gama-platform.org/wiki/HeadlessServer)

# Introduction to Gama Server Middleware

The overall principle is as follows: Gama Server Middleware connects to Gama Server and acts as its **controller**. It can load **simulations**, start and stop them, as well as send requests to provide information to the simulation.

On the other hand, Gama Server Middleware creates a **Websocket server** where clients (players) can connect and access the simulation.

![Gama Server Middleware](https://github.com/project-SIMPLE/GamaServerMiddleware/assets/104212258/0537f360-0c30-41b4-9b96-74e85d6ae5c2)



