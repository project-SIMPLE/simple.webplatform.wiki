Once you've launched the program, you can access **the monitor** page by connecting to ```localhost:app_port```. 

> [!NOTE]  
> ```app_port``` depends on the port you enter in ```settings.json```.

The **monitor webpage** has 2 pages:
- A main page called **Monitor**
- A settings page called **Settings**

# Monitor page

This page is divided into **two** sections: the **Gama Server section** and the **Players section**.

- The **Gama Server section** contains all information and actions relating to **Gama Server** control. 
   - You can first **connect** to it, if you haven't already done so, by clicking on ```Try Connection```.
   - The page includes **information on the status** of the simulation.
   - It also includes **buttons** for **launching and monitoring** a simulation.
To change the **GAML file** to be **loaded** for simulation, go to the Settings page.


- The **Players section** contains all **player-related information** and actions. When a player connects to the **middleware** via **websocket** (at the ```player_port```), he appears in this section, which is a kind of **waiting room**. When the simulation is **launched**, you can add players to the simulation one by one.
   - When a player is in **red**, it means he's **disconnected**.
   - **Orange** means he's connected to the middleware but not in the simulation. They are therefore **waiting** to be added.
   - **Green** means he's connected and in the simulation. The player can therefore play freely.

> [!NOTE]  
> To understand how to connect players to the **middleware**, please visit the **'Create your own gam'** page.

# Settings page

The **settings page** is simply a page for **modifying ```settings.json```** values. Moreover, when you click on **Load & Reset button**, it will **restart** all middleware **servers and connectors** in order to change the **connection ports** (if any have been modified).

## Settings for Gama Server

**The parameters** included in this section relate to the **connection and management** of **Gama Server**.

- **Ip adress** contains the address of Gama Server (ipv4 format of 'localhost' if Gama Server and the middleware are running on the same device)

> [!TIP]  
> You shoud run **Gama Server** and **Gama Server Middleware** on the **same device**, and use if you want the monitor webpage on a **different device** in the **same sub-network**. In that case, Ip address would contain **'localhost'**.

- **Websocket port** contains the port of Gama Server.

> [!IMPORTANT]  
> When **Gama Server** is **launched**, you can view the port used by **Gama Server** for the **Websocket connection** in the console or in the **settings** (in the case of Gama Server GUI). It is important to enter this **port number** in the **websocket port variable** in the middleware. Without it, the middleware **won't be able** to connect properly to Gama Server.

- **Model file path** is the variable containing the **access path** to the **GAML model** you wish to **load**. 
- **Model file type** is used to indicate whether the model path is **absolute or relative** to the project folder.

> [!TIP]
> I **recommend** putting all GAML models in the **```models``` folder**.

- **Experiment name** contains the name of the **experiment** of you model you want to **load**.






