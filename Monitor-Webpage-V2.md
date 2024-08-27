# Pages

Once you've launched the program, you can access **the monitor** page by connecting to ```localhost:5173```. 

The **monitor webpage** has 2 main pages:
- A main page called **Selector Simulation**
- A settings page called **Simulation Manager**

> [!NOTE]  
> If you click on the Simple logo it will redirect you to the Selector Simulation page 

# Selector Simulation page 

This page is our current main page and is divided into **four** sections: the **Select simulation section**, the **HeadSet connected section**, the **Launch Selected Simulation section**, the **Get Simulations Informations section**.
  
- In the **Select simulation section**, it displays all the simulations in the form of cards identified by his splashscreen image. By clicking on it, 
    you access to the simulation Manager page to the specific simulation.
- In the **HeadSet connected section**, it shows the differents headsets connected to the middleware with his id, status; green if its connected, grey 
  when it is in waiting for the connection, 2 buttons; one for deleting the headset and to restart it
- In the **Launch Selected Simulation section**, it will be possible to launch a simuluation from a path that we will enter in the form.
- In the **Get Simulations Informations section**, there is a button which will display in the console browser the list of the simulation detected by 
    the app. It will mainly be used for debug. 

# Simulation Manager page 

This page contains all the informtion and actions the launched simulation. In fact we can see :

- the connection state toward Gama 
   - if not created, it will display "Try Connection" a grey button, click on it to connect Gama to the Middleware
- the simulation state 
- button for launch, pause, resume the simulation 
- button for ending the simulation 
- The **HeadSet connected section**, it shows the differents headsets connected to the middleware with his id, status; green if its connected, grey 
  when it is in waiting for the connection, 2 buttons; one for deleting the headset and to restart it



