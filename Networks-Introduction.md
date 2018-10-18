

<p><p><H1>What is a network?</H1>

<p>It's a communication system between different autonomous devices where they interact in distinct ways sharing information with each other
   
<p><p><H1>Network's elements</H1>

<p>We can appreciate them in Picture 1 

![Picture 1](https://github.com/julianfelipe27/University/blob/master/Networks/Cmap-4%20(1).jpg)
<p><H6>Picture 1</H6>
<p>There are some components and characteristics that are common in whatever network like:

<p>Client: Who has access to sharing resources by a server in a network 
<p>Media: The way in what a network is connecting
<p>Resources: Everything that the server provides and it is used by  the clients 
<p>Server: Who provides the resources in a network




<p><p><H1>Classification and types of networks</H1>


<p>Networks could be classified according to their geographical distance in the next ways:

<p>Local Area Network (LAN): Network connections done in spaces that are no much long, in limited spaces.
<p>Wide Area NetWork (WAN): Network connections that cover a longer distance than LAN connections, although it means frequent communication errors and less speed.
<p>Metropolitan Area Network (MAN): Network connections that are able to cover the full area of a city or a campus.  
<p><p><H1>Components of network's structure</H1>

<p><p>We can see that exist different typologies of a network:
<p>Bus: This has a principal segment where all devices are connected (Picture 2)

![Picture 2](https://github.com/julianfelipe27/University/blob/master/Networks/Hbus.jpg)
<p><H6>Picture 2</H6>


<p>Star: Devices are connected to a principal device called "concentrator" where the transmissions go trought (Picture 3)

![Picture 3](https://github.com/julianfelipe27/University/blob/master/Networks/Star.png)

<p><center><H6>Picture 3</H6>

<p>Ring: Involves all nodes in the transmission of requests and messages (Picture 4)

![Picture 4](https://github.com/julianfelipe27/University/blob/master/Networks/Ring.png)	
<p><H6>Picture 4</H6>


<p><p><H1>¿How to works a network?</H1>


<p>For the operation of a network there must be a couple of important elements that allow the communication of the devices present in it, such as:

<p>Nodes: It can represented by different ways of hardware, for example, computers, printers, routers etc.  
<p>Links: It are related to the way in which nodes manage to communicate, it can be through cables or wireless signals.

<p>The links are the ones that connect to each of the nodes which can be send and receive information and different virtual resources. Nevertheless certain problems may arise at the moment that a request has place into the network, to avoid this a interchange of information should has characteristics like, security, reliability and opportunity.

<p>Networks can be classified by their operation in two, point by point or based on a server.  

![Picture 7](https://github.com/julianfelipe27/University/blob/master/Networks/Cmap-6.jpg)

<p><p><H1>More information about networks</H1>

<p>Networks can make connections to different networks anywhere, in a process know it like internetworking, 
which covers a series of concepts that you have probably heard, for example:

<p>Protocols: Rules and procedures to communicate, equivalent to communication protocols (IP, UDP, TCP etc.).
<p>Reference Model: It is one that allows defining the scope and architecture of a system (OSI Picture 5).

<p><H2>¿How to works a protocol?</H2>

![Picture 6](https://github.com/julianfelipe27/University/blob/master/Networks/Cmap-5.jpg)

<p>Some examples of protocols could be:

<p><a href="Networks-Introduction/#important-definitions" >-TCP Protocol(RFC 4614)</a>
<p>Each machine that supports TCP has a TCP transport entity, either a procedure of
library, a user process or (the most common) part of the kernel. In all cases, it manages flows.
TCP and interacts with the IP layer. A TCP entity accepts user data from local processes,
Divide them into fragments that do not exceed 64 KB (in practice, there are usually 1460 bytes of data
to adjust them at one time. Ethernet with the IP and TCP headers), and send each piece as a
independent IP datagram. When data containing TCP data reaches a machine, it
they pass to the TCP entity, which reconstructs the original byte streams.
<p><H1>TCP Service</H1>

![](https://github.com/julianfelipe27/University/blob/master/Networks/Captura.PNG)
<p>All TCP connections are full duplex and point-to-point. Full duplex means that traffic can
Go in both directions at the same time. Point to point means that each connection has exactly
two terminal points. TCP does not support multicasting or broadcasting.

![](https://github.com/julianfelipe27/University/blob/master/Networks/Captura2.PNG)

<p><a href="Networks-Introduction/#important-definitions" >-UDP Protocol</a>
<p><a href="Networks-Introduction/#important-definitions" >-IP Protocol</a>
<p><a href="Networks-Introduction/#important-definitions" >-ICMP Protocol</a>
<p><a href="Networks-Introduction/#important-definitions" >-TELNET Protocol</a>
<p><a href="Networks-Introduction/#important-definitions" >-FTP Protocol</a>

<p><H2>Networks based on levels</H2>
<p>Network based on levels refers to the network is divided into some levels in which communication and exchange of information is treated in different ways to understand in a better way how works a network. 

![Picture 5](https://github.com/julianfelipe27/University/blob/master/Networks/OSI_Model_v1.svg.png)
<p><H6>Picture 5</H6>
   
The communication between the OSI levels is level to level by the receptor and the transmitter

<p><b>Physical level</b>
<p> It is the first level of OSI Model, it establish the physical circuit for the information is able to move through it. The unit information that is managed are the bits. The information that could be  sended through a physical channel is limited.

<p><H5>Some media transmission</H5>
<p>It is exist different systems of transmission, for example:
<p>-Guided (copper cable, optical fiber)

<p><b>The coaxitial cable</b> 
<p>It is a media transmission that has a better armor and bandwidth that can cover greater distances

![](https://github.com/julianfelipe27/University/blob/master/Networks/coaxconstr.jpg)

<p><b>Media magnetics</b>

One of the most common ways to transport data from one computer to another is to store them on tape
magnetic or removable media (for example, rewritable DVDs), physically transporting the tape or
Discs to the target machine and read them again.

<p><b>Twisted pair</b>

<p>A twisted pair consists of two insulated copper wires, so
Overall, 1 mm thick. The cables are twisted in a helical shape, just like a molecule
of DNA. The braiding is due to the fact that the cables are parallel to a simple antenna. When they are braided
the cables, the waves of different cables are canceled and the cable radiates less effectively. For the
In general, a signal is transmitted as the difference in voltage between the two wires in the pair

![](https://github.com/julianfelipe27/University/blob/master/Networks/twisted%20pair.jpg)

<p><b>Electric lines</b>
<p> This lines transport energy to houses and they are distributed by the cabling inside a house toward the electric outlets. The electric cabling was designed to distribute electric signal, therefore it is difficult to think in a network connected by this transmission media. The electric signal that are sended to the cabling are of 50 Hz to 60 Hz, then the cable attenuate all the other signals.

![](https://github.com/julianfelipe27/University/blob/master/Networks/electric%20%20lines.PNG)

<p><b>The optical fiber</b> 

<p>It other transmission media
<p> Fiber optic is used for long distance transmission in backbone networks, LAN networks
of high speed (although until now copper has always been able to catch up) and access to the Internet
high speed as FTTH (Fiber To The Home). An optical transmission system has three key components: the light source, the transmission medium and the detector. This system would have some light rays missing if it does not exist a physical fundament.
-Multimode fiber
-Monomodo fiber

<p><H5>Fiber cables</H5>
<p>They are similars to coaxial cables, except in the twisted

![](https://github.com/julianfelipe27/University/blob/master/Networks/fiber%20cables.PNG)

![](https://github.com/julianfelipe27/University/blob/master/Networks/Fibreoptic.jpg)
<p>-Wireless (terrestral radio)

<p>Whatever wireless connection is based in the foundament of electromagnetic spectrum.

<p><H5>Radiotransmission</H5>

This waves are simply of generate, they could travel with a high speed and penetrate buildings. Also they could travel in whatever direction. If there are low frequencies then the waves can be pass obstacles easier, althought they lose power (loss of trajectory). High frequencies do that the waves bounce with obstacles, then the power is less.

![](https://github.com/julianfelipe27/University/blob/master/Networks/radiotransmision.jpg)

<p><H5>Microwave transmission</H5>

<p>Above 100 MHz, the waves travel in a straight line and, as a consequence, can focus on a narrow beam. Because the waves travel in a straight line it is necessary that the towers are aligned, if they are too separated it is necessary the use of repeaters. This waves can not penetrate buildings in a right way. (Fade by multi trajectories)
<p>Uses:
<p>-Telephonic connections
<p>-TV distribution
<p>-etc.

<p><H5>Infrared transmission</H5>

<p>They are used for the short scope communication, example:
<p>-TV remote control
<p>-Video recorders

<p>This waves do not penetrate solid objects.

<p><H5>Transmission by light waves</H5>

![](https://github.com/julianfelipe27/University/blob/master/Networks/light%20waves.PNG)

<p>-Satellite 
<p><b>Data link level</b>
<p>It is the second level of OSI, it is responsible for providing an error-free transmission and access to the communications medium. The unit information that is managed are the frames

<p><H6>Bridges</H6>

<p>Bridges are devices located in this level that help to the redirection of the frames. They are used to for connect LAN networks. Reason of its uses:
<p>Corporations sometimes have LAN networks that work independently by departaments, then probably can arise the need of
interchange a resource or something with other LAN network, bridges are very useful for this.
<p>Other issue can be the distance between buildings, then each build has its own LAN network and it is cheaper.
<p>   

<p><b>Network level</b>
<p>It is the third level of OSI, it is responsible for the addressing of messages and the conversion of addresses and logical names to physical addresses. The unit information that is managed are the datagrams.
<p><b>Transport level</b>
<p>It is the fourth level of OSI, its main responsibility is to establish, control and release transport connections, which are end-to-end connections between communication systems. The unit information that is managed are the packets or segments.
 
<p><b>Session level</b>
<p>It is the fifth level of OSI, at this level it is established and ended the communication relation in a ordered way, it is known like session management service.

<p><b>Presentation level</b>
<p>It is the second last level of OSI model, the main characteristic of this level is that it controls the format data. Also translation of data between a networking service and an application; including character encoding, data compression and encryption/decryption.
<p><b>Application level</b>
<p>It is the last leve in OSI model, it is the only one which can interact with the user. It responsible for carrying  the network services to the final user.

<p><H1>About the Internet</H1>
<p>It is a big communication network that use the TCP/IP protocol for data transport. One of the most important service that it provides is the WWW (World Wide Web) that allows the perfmonce of queries to hipertext files. 

<p><H2>¿What is a Firewall?</H2>
<p>It is a part of a network that is responsible of block the unauthorized access to it. For example it can control the access of people that has access to Internet for security.

![](https://github.com/julianfelipe27/University/blob/master/Networks/Firewall.png)

<p><H2>¿What is a Proxy Server?</H2>
It is a server that acts as an intermediary in the interchange of informantion between another server and a client, acting like a extra server that receive the petition of the client and it returns a response made by the original server.

<p><H2>IP Direction</H2>
It is a numbers serie through which a device is able to identify self in a network, for example a router has an IP direction that uses to connect to Internet, it is necessary for the communication and the localization of a device in the network.
Actually the fourth version of <a href="Networks-Introduction/#important-definitions" >IP Protocol</a> is the most used by companies, for this the IP number if formed by 32 bits that are organized in octets; each one is represented by its decimal value, in a range between 0-255, just like this:
<p><b>198.1.198.215</b> 
<p>
<p><b>Classes</b></p>
The management of IP directions is based in an old scheme called Classful Addressing, in which the directions were grouped in FIVE different classes (It's important to know about what is a <a href="Networks-Introduction/#important-definitions" >Network Mask)</a>:

<p>A Class (Prefix 8): Is used to networks that have a big group of hosts-  Allows the addressing of 16.777.214 Devices - 127 Networks (1-126).
<p>B Class (Prefix 16): Is used to medium networks - 65.534 Devices -16.384 Networks (128-191)
<p>C Class (Prefix 24): Is used to small LAN networks - 254 Devices - 2.097.152 Networks (192-223) (It is the most used currently).
<p>D Class: Multicast communication, betweent hosts into a network.
<p>E Class: This kind of directions are used for experiments and are available for its general use.                     

<p><H2>What is <a href="Networks-Introduction/#important-definitions">DNS </a></H2>
<p>It was invented in 1984 that allows to the network users use easy names to remember, instead the IP number. In general terms, DNS is a distribuited database that provides a hierarchical names system to identify the devices in a network.

<p><b>¿How it works?</b>
 
![](https://github.com/julianfelipe27/University/blob/master/Networks/dns.png)
<p><H6>Picture 9</H6>


![](https://github.com/julianfelipe27/University/blob/master/Networks/f05tk01.jpg)
<H6>Picture 10</H6>


<p><H2>Client/Server</H2>
<p>It`s a scheme or architecture for the interchange of information in a network, where the client request services and the server is in charge of provides such server. This divides the communication process in:
<p>-A client, a PC with a GUI
<p>-A server, where are de databases and applications
<p>-Server and client get connection through a netwrok, it must be guaranteed

<p><H6>Client process</H6>
<p> The responsabilities of client process are:
<p>- GUI Management
<p>- Data validation
<p>- Sending requests to the server 
<p>- Interface between the user and the application
<p>- Local resources management at the user station

<p><H6>Server process</H6>
<p>The responsabilities of server process are:
<p>-Reception of requests
<p>-Execution of requests
<p>-Dispatch of request

<p>Examples of Client/Server architecture:
<p>-Printing servers
<p>-Files servers
<p>-Data servers
<p>-Groupware servers
<p>-Web servers

<p><H4>Client-Server architecture kinds</H4>

<p><H6>Two tiers architecture</H6>
<p>The client process do a direct communication with the server process. Consist of 2 computers 
<p>It divides in 2 software entities or levels: Application client code and Database server

![](https://github.com/julianfelipe27/University/blob/master/Networks/cs-images-2-tier.gif)

<p><H6>Three tiers architecture</H6>
<p>This introduce an agent between both process, and it divides in three entities: Presentation layer, Funcionality layer, Data logic layer

![](https://github.com/julianfelipe27/University/blob/master/Networks/cs-images-3-tier.gif)
<p>The functions of the agent are the next: 
<p>-Acts like monitor of the request amount, limiting it
<p>-Transports requests to the servers
<p>-Collect results
<p>-Returns the response to the client
<p><H6>n-tiers architecture</H6>

<p>For this case, the services that the client requires are spread in various servers, which that could be directly accesed or through another server, at this moment it doesn't act like server, it's a client of the other server

<p><H5>Advantages and disadvantages of client/server architecture</H5>
<p><H6>Advantages:</H6>
<p>-Open system: client/server offers to organizations the possibility of deliver the processing and the data through its networks
<p>-Heterogeneity: client/server allows the localization and selection of compute resources according with the user needs
<p>-Interoperability: the key components of the system work together
<p>-Scalability: whatever key element could be repacling when it is necessary that the processing increase or decrease
<p>-Adaptability: it could be adapted a new technology to the system
<p><H6>Disadvantages:</H6>
<p>-It could be that this architecture doesn't be the correct solution for a kind of application
<p>-It generate unexpected costs, it could be that the systems be most expensive to operate, different to others.
<p><H2>Client/Server interaction
<p>To be possible the communication between a server and a client it is important to take on count some elements:
<p>-Open system: client/server offers to organizations the possibility of deliver the processing and the data through its networks
<p>-Know the origin and destination of the messages that the client and the server interchange between them (IP)
<p>-It should be possible to identify which process is the indicated to receive the sended message
<p>-It is important to define if the communication that is required should be reliable or not 
<p>-It is the case that be needed use a protocol, it neccesary to establish a communication channel
<p>-It should defines if the communication will be only between a client and a server, else if is necessary that the server be able to works concurrently
 
<p><H3>¿What is a port?

<p>It is a number between 0 and 65536 that allows to identify a process in a computer. This numbers help to the message for its correct arrived to the indicated process.

<p>-Universal assignation
<p>-Dynamic assignation

<p><H3>¿What is a socket?

<p>A socket its a network connector. It is an extreme between a communication link between 2 programs that are executing in the network. It is associated with a port number, for that TCP or UDP can identify the application where the data have been sended. An application create a socket when specifies  three elements: IP of the machine, the port that the application uses, and the kind of service (UDP or TCP)

<p><H3>

<p style="color:#FF0000";><H3>Important Definitions</H3></p>

<p>Communication Protocol: Rules that provides to a system of communication the possibility of share information.
<p>Datagram: Data packages of most minimal size in a network.
<p>Domain Name System (DNS): System or Protocol that is able to translate hostnames into IP numbers.
<p>File Transfer Protocol (FTP): Protocol that searches transfer data in a reliable and efficient way.
<p>Host: Device or system that acts like a node in a network.
<p><a id="#1">Internet</a> Protocol (IP): Protocol NCO that allows release a packet from a source to a destination.
<p>Interface: It refers to a group of components that are able to communicate with each other in different levels for give different functionalities to a system.
<p>Network Mask: IP number that allows to a network know what devices are connected to it, at the same network
<p>Port: Interface through which different data can be sent and received.
<p>Servers Cluster: It is when many devices with different IP directions are associated to the same DNS. 
<p>Topology: Geometric pattern formed by the connections between devices into a network.
<p>Transmission Control Protocol (TCP): It is a network protocol on transport level that guarantee the arrived of packages. 
<p>User Datagram Protocol (UDP): It is a network protocol of the transport level that doesn´t guarantee the arrived of packages, although is faster than TCP.

<p style="color:#FF0000";><H3><b>Java Classes that provides network functions (And Methods)</b></H3></p>

<p><H4>InetAdress</H4>
It is the class that is used for the IP management, it is not necessary for the programmer to be responsible for the management of the network level.

<p><b>Factory Methods</b>:
The factory methods of a class are static methods that return an instance of the same class.

static InetAdrdres getLocalHost( ) throws UnknownHostException: returns a InetAddress object corresponding to the local machine. It can be simply the loopback direction.

static InetAdrdres getByName(String host) throws UnknownHostException: returns a InetAddress object for the specified host at the parameter host. It can be specified by its name or IP direction.
 
static InetAdrdres[ ] getAllByName(String host) throws UnknownHostException: returns an array of InetAddress objects corresponding to each one of the known IP directions by the specified host name. 

<p><b>No static Methods</b>:
<p>byte[ ] getAddress( ): returns an array of bytes corresponding to the IP direction represented by this object. (To convert the bytes in decimal values it can use the function 0xff & array[index])

<p>String getHostName( ): returns the name of the host represented by this InetAddress object.

<p>boolean isMulticastAddress( ): allows know if the object represents  a IP direction multicast.

<p>String toString( ): returns a string that contains the given name and its IP direction.

<p>boolean equals(Object otherHost): returns true if the InetAddress object above the method that is invoked has the same IP direction that the other host specified in the parameter. 

There is a prove with this methods and its outputs (JAVA):

![](https://github.com/julianfelipe27/University/blob/master/Networks/codigo1.PNG)

![](https://github.com/julianfelipe27/University/blob/master/Networks/codigo2.PNG)


this code generate the next outputs, respectively:



![](https://github.com/julianfelipe27/University/blob/master/Networks/salida1.PNG)

![](https://github.com/julianfelipe27/University/blob/master/Networks/output2.PNG)

<p><H4>Socket Class</H4>

<p>This class is designed to communicate with a server and allows start the interchange protocol of information

<p><H3>Constructors</H3>

<p>Socket( String machine, int portnumber): throws IOException
<p>Socket( InetAdress direction, int portnumber): throws IOException
<p>Socket( String machine, int portnumber, InetAdress localDirection, int localPort): throws IOException
<p>Socket( InetAdress direction, int portnumber, InetAdress localDirection, int localPort): throws IOException

<p><H3>Instance Methods</H3>

<p>InputStream getInputStream(): throws IOException
<p>OutputStream getOutputStream(): throws IOException
<p>void close(): throws IOException
<p>InetAdress getInetAdress() 
<p>int getPort() 
<p>InetAdress getLocalAdress()
<p>int getLocalPort()
<p>String toString() 
 
<p><H4>Server Socket Class</H4>

This class is designed to listen and wait util the clients get connection, for provides the services that they require inmediattely


<b><H3>Bibliographic references</H3>
