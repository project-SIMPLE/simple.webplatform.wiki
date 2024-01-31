Once you've launched the program, you can access the monitor page by connecting to ```localhost:app_port```. 

> [!NOTE]  
> ```app_port``` depends on the port you enter in ```settings.json```.

The monitor webpage has 2 pages:
- A main page called Monitor
- A settings page called Settings

# Monitor page

This page is divided into two sections: the Gama Server section and the Players section.

- The Gama Server section contains all information and actions relating to Gama Server control. 
   - You can first connect to it, if you haven't already done so, by clicking on ```Try Connection```.
   - The page includes information on the status of the simulation.
   - It also includes buttons for launching and monitoring a simulation.
To change the GAML file to be loaded for simulation, go to the Settings page.


- The Players section contains all player-related information and actions. When a player connects to the middleware via websocket (at the ```player_port```), he appears in this section, which is a kind of waiting room. When the simulation is launched, you can add players to the simulation one by one.
   - When a player is in red, it means he's disconnected.
   - Orange means he's connected to the middleware but not in the simulation. They are therefore waiting to be added.
   - Green means he's connected and in the simulation. The player can therefore play freely.

> [!NOTE]  
> To understand how to connect players to the middleware, please visit the 'Create your own gam' page.



