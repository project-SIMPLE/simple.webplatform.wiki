This program comprises several classes that are instantiated only once. When the program is launched, index.js is executed and creates a Controller instance described in controller.js. It is this controller that will instantiate all the other components, which are each of the classes.

- Model: It contains all the global variables of the program. The status of Gama Server, of the Players and the settings variables.
- Gama Connector: this class opens a websocket client and handle connection with Gama Server. It handles reception and sending of messages to it.
- Player Server: this class creates a websocket server that manage players connetions
- Monitor Server: this class opens a websocket server and sends all the information that is displayed on the monitor webpage. It also handles intructions given by the monitor webpage.
- App Server: this class creates an HTTP server that sends to clients all the webpage needed. It is mainly the monitor webpage but it cas also be player webpage if needed.
