<h1>Welcome to the SEG2105_Project wiki!</h1>
<p>I am very happy to see your interest in my final project for Introduction to Software Engineering course taught by Dr. Timothy Lethbridge at the University of Ottawa! For my final project in the course, I chose to implement Simple Chat program as a GUI oriented program. Simple Chat relies on <i>Object Server-Client Framework.</i> Originally, the program had server and client consoles. Since users are more comfortable using Graphical programs over console-based, the goal of my project is to provide an effective GUI version of Simple Chat</p>

<h2>Requirements</h2>
<ol>
  <li>
    User starts the server with nickname, IP address, and port number of their choice.
  </li>
  <li>
    User sends a message to another user. He/She should see their message in the chat box
  </li>
  <li>
    Anyone who uses the software can logout and login back without need to close the program. 
  </li>
  <li>
    Every message that appears in the chat box must have identify the sender (client or the webmaster who is controlling the server)
  </li>
  <li>
    Webmaster of the server is obliged to ensure that clients are safe from harassment. Webmaster can warn the offender to desist from such behaviour or have him/her kicked from the network.
  </li>

</ol>

<h2>Software architecture</h2>
<h3>Description of operation and types of patterns used</h3>
<p>My Simple Chat project uses Client-Server architecture pattern. Server program starts to listen at the user-defined port for any incoming connections. Server accepts connection requests from the clients; receives messages from one client; sends messages to all clients connected; and handles disconnections. This pattern is known as Peer-to-Peer pattern. On the other hand, clients will initiate the connections; send and receive messages; and disconnect from the server.</p>

<h3>Organization of the project</h3>
<p>The important aspect of the project is the Object Client Server Framework. Currently, Simple Chat is using AbstractServer, AbstractClient, and ConnectionToClient classes. All three and other unused classes of OCSF are located in <i>ocsf</i> folder. To access full documentation for OCSF, please follow <a href="http://www.site.uottawa.ca/school/research/lloseng/supportMaterial/ocsf/doc/">this link.</a></p>
<p>The main source code is located in <i>simplechat1</i> folder. Furthermore, there are additional folders that are needed by ClientGUI.java and ServerGUI.java, main classes for client and server, respectively. One note: Beware of ChatIF interface! It defines an abstract display() method. You may need to override it if you are maing changes to the user interface!</p>

<h3>Hints on modifying</h3>
<p>Here are some tips on modifying. When modifying GUI in order to add additional functionality, please try not to cram all GUI code in <i>ClientGUI.java</i> and/or <i>ServerGUI.java</i> There is an anomaly in my version that forces user to re-login despite being already logged in.
Another useful tip would be to check if OCSF supplied in this project has features that you want to utilize. I would like to remind you that OCSF is not mine. It is rather property of University of Ottawa. Please check with them for any modifying of OCSF.</p>

<pre>
What should description contain
At least one design diagram (class diagram, state diagram, package diagram, component diagram, etc.). Code generation from the diagram is optional, but encouraged, and will result in bonus marks. If you include a class or state diagram, use a tool such as Umple to create it; don't draw by hand, and include any textual original for the diagram even if you are not generating the code for the system from the diagram.
</pre>

<h2>Test cases</h2>

