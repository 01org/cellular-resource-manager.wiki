

'''CRM – Connectivity Resource Manager'''


'''Low Level Design Document'''


= {{anchor|Toc446602967}} {{anchor|Toc446602969}} Glossary =


{| style="border-spacing:0;width:5.9972in;"
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
! align=center| Acronym
! align=center| Description
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">FMMO</span>
|| <span style="color:#000000;">Flight Mode Modem Off</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">IPC</span>
|| <span style="color:#000000;">Inter Processor Communication</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">MCD</span>
|| <span style="color:#000000;">Modem Control Driver (Telephony component)</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">MCDR</span>
|| <span style="color:#000000;">Modem Core Dump Reader (Telephony component)</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">MIU</span>
|| <span style="color:#000000;">Modem Image Updater (Telephony component)</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">MUP</span>
|| <span style="color:#000000;">Modem Updater (Telephony component)</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">MUX</span>
|| <span style="color:#000000;">Multiplexing</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">NVM</span>
|| <span style="color:#000000;">Non Volatile Memory</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">RnD certificate</span>
|| <span style="color:#000000;">File used to enable/disable modem debug features</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">SAR</span>
|| <span style="color:#000000;">Anti-Rollback</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">Streamline</span>
|| <span style="color:#000000;">Component handling modem customization</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">TCS</span>
|| <span style="color:#000000;">Telephony Configuration Selector (Telephony component)</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">TLV</span>
|| <span style="color:#000000;">Type Length Value</span>
|- style="border:0.75pt solid #000001;padding-top:0in;padding-bottom:0in;padding-left:0.0799in;padding-right:0.075in;"
| align=center| <span style="color:#000000;">YMODEM</span>
|| <span style="color:#000000;">Protocol used to transmit modem core dump</span>


|-
|}
= {{anchor|Toc381952552}} {{anchor|Toc446602972}} Presentation =

== {{anchor|Toc381952553}} {{anchor|Toc446602973}} Problem statement ==

User space modem clients shall be able to:* start the modem if needed,
* be aware of modem state at any time,
* ask for a modem recovery when an issue occurs.



For debug purpose, modem users shall also be notified of modem crashes with the reason provided.== {{anchor|Toc381952554}} {{anchor|Toc446602974}} Solution ==

CRM is a middleware application handling the modem and their users.

All modem users shall register to CRM and acquire the resource when needed. Modem clients must not open a communication channel with the modem until the modem is declared up.= {{anchor|Toc446602975}} Architecture overview =

CRM goals are to supervise the modem and modem clients. UMM is used in different products, variants using different modems (discrete or not). That’s why CRM is split in several modules. Most of them are generic. Specific modules are here to handle platform/modem/hardware/logic specificities. Modules are dynamic libraries loaded at runtime according to scalability parameters.

Modules responsibilities are described in next chapters. Figure 1 represents all the modules of CRM and their high level API. It also indicates which component is designed with a FSM.


[[Image:|top]]

<div style="text-align:center;">{{anchor|Ref421275711}} {{anchor|Toc446603021}} '''Figure 1: CRM - Design overview'''</div>= {{anchor|Toc446602976}} Modules description =

== {{anchor|Toc446602977}} Client interface ==

Client interface is a dynamic library used by all CRM clients to establish the communication with CRM. This library provides an API allowing clients to receive events and send requests.

An IPC is used to transmit the messages between CRM and the library. A shared marshaller is used to package the messages.

No complex logic is present in this component.

<div style="text-align:center;">[[Image:|top]]</div>

<div style="text-align:center;">{{anchor|Toc446603022}} '''Figure 2: Client library – design overview'''</div>== {{anchor|Toc446602978}} Control ==

Control is the decision maker of CRM. It handles all events received from all modules (Client Abstraction, HAL, etc). It makes decision according to its current state and all received events. 

It handles the high level logic of the modem, in other words it decides when:* modem must be turned off
* modem firmware must be packaged
* modem must be flashed, customized
* core dump must be read
* modem must be configured



A FSM is used to implement this module logic.== {{anchor|Toc446602979}} Client abstraction ==

Client abstraction is a client request aggregator. It handles client requests such as registrations, resource acquisition, acknowledge mechanism and notifies clients of modem state and/or debug notifications.

Client abstraction receives events from all CRM clients and from the control module. According to it and its own state, it sends notifications to CRM clients and/or requests to the control module.

A new request to the control module cannot be sent until previous one has not been finished. This involves that Client abstraction has to save all client requests. Thanks to this mechanism, a filter is put in place avoiding to send useless requests to the control module.

Client abstraction as its own logic defined with a FSM.== {{anchor|Toc446602980}} HAL ==

Hardware Abstraction Layer abstracts the IPC and physical control of the modem. It also configures the MUX for platforms using such technology.

For each IPC, a dedicated HAL design and implementation is used. All compliant with the same API. A specific FSM is then defined and used.

[[Image:|top]] 

<div style="text-align:center;">{{anchor|Toc446603023}} '''Figure 3: HAL - design overview'''</div>== {{anchor|Toc446602981}} Firmware and customization elector ==

Firmware and customization elector is responsible to select the right modem firmware and provide a list of customization files (TLV files) if a modem update is on-going.

To detect a modem update (OTA use case, or manual update), this plugin uses two hashes. BLOB hash is used in OTA use case to detect a file content modification. CONFIG hash is used to detect a configuration update (new firmware or/and new list of TLV files).

Figure 4 describes how the hashes are computed and used.

Figure 5 describes the workflow between the control, the firmware elector plugin and the Android properties.

[[Image:|top]]

<div style="text-align:center;">{{anchor|Ref445381553}} {{anchor|Toc446603024}} '''Figure 4: Firmware elector - Hash computation'''</div>

[[Image:|top]]

<div style="text-align:center;">{{anchor|Ref445381557}} {{anchor|Toc446603025}} '''Figure 5: Firmware elector - Workflow'''</div>=== {{anchor|Toc446602982}} Modem firmware customization ===

Miu-app is the tool to be used to upgrade the modem firmware or to apply new TLV files. To install a new firmware or TLV files, miu-app:# Creates a folder in /system/vendor/firmware/telephony/miu
# Moves the file(s) into that folder
# Sets CONFIG Android property to “update”
# Sends an UPDATE request to CRM



== {{anchor|Toc446602983}} Modem NVM ==

Modem NVM is the module used to synchronize NVM data for flashless modems.

For premium platforms, NVM synchronization is performed by NVM server, controlled by MMB. NVM server and MMB are a single process connected to CRM via a dedicated socket.== {{anchor|Toc446602984}} Customization ==

Customization module configures the modem on the fly. This feature is called Streamline. It applies specific commands stored in files with TLV extension. Those files are signed for security reasons.

For premium platforms, TLV application is done with the MUP.== {{anchor|Toc446602985}} Modem firmware upload ==

Modem firmware upload responsibilities are multiple. For flashless modems, it prepares the firmware by injecting NVM files within in the firmware. For all modems, it uploads the firmware.== {{anchor|Toc446602986}} Core dump ==

Modem core dumps are read, stored in the filesystem and archived by this module. The plugin implements the relevant protocol.== {{anchor|Toc446602987}} Escalation ==

This modules defines the recovery strategy. It indicates to the control module if the modem reset or platform reboot is allowed.= {{anchor|Toc446602988}} Implementation details =

== {{anchor|Toc446602989}} Messages between modules ==

Short operations are performed by synchronous functions while long operations are handled by asynchronous functions. To simplify the code and to avoid concurrency, by convention, a module cannot call an asynchronous operation until the previous asynchronous request is not ended.

Results of asynchronous operations are provided by callbacks.== {{anchor|Toc446602990}} Communication between modules ==

Figure 6 describes the mechanism used to establish the communication between the modules. 

The thread module is used to start the module and to send/receive messages.

Three modules are depicted here: Control, HAL and Client abstraction. Control is the main module. It starts the other modules. It exposes callbacks used by the two other modules to notify events. Callbacks post messages. Control is notified of those events and read them.

[[Image:|top]]

<div style="text-align:center;">{{anchor|Ref427075408}} {{anchor|Toc446603026}} '''Figure 6: Communication between modules'''</div>== {{anchor|Toc446602991}} Threading model ==

A thread framework is used to communalize:* Thread creation, synchronization, destruction, clean up,
* Message handling between threads or process. Sockets are used for that purpose. Marshalling is not needed as messages are very simple.

=== {{anchor|Toc446602992}} Threads and process ===

CRM is composed of several threads and process. Main process loads all the libraries. Each library can start its own thread/process. It depends on the platform needs. A client of a module doesn’t have to know if this module has its own thread.

A process is always controlled by a thread. Those threads are here to secure the timings and process control, especially the termination.

Some threads are persistent and others are started on the fly when needed.


[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603027}} '''Figure 7: Threads and process'''</div>


=== {{anchor|Toc446602993}} Thread communication ===

Figure 8 represents how an asynchronous function starts the thread to handle this long operation and how the result of this operation is transmit.

<div style="text-align:center;">[[Image:|top]]</div>

<div style="text-align:center;">{{anchor|Ref421283123}} {{anchor|Toc446603028}} '''Figure 8: Communication between threads and process'''</div>= {{anchor|Toc446602994}} Finite-state Machines description =

Several FSMs are used in CRM. Each of them controls a specific CRM capability. The aim of using several FSM is to isolate complexity or platform specificities in it.

In this chapter, each FSM is described with two schematic:* A state diagram describing
** transition states (in blue)
** finite states (in green)
** most obvious events leading to a state transition
* A chart describing in details the actions performed according to the current state and the event received. A row represents a state. For an event, two columns are used. First one describes the action, second one the new state when the transition is completed.

== {{anchor|Toc446602995}} Client abstraction ==

<div style="text-align:center;">[[Image:|top]]</div>

<div style="text-align:center;">{{anchor|Toc446603029}} '''Figure 9: FSM - client abstraction'''</div>


== {{anchor|Toc446602996}} Control ==

<div style="text-align:center;">[[Image:|top]]</div>

<div style="text-align:center;">{{anchor|Toc446603030}} '''Figure 10: FSM – control'''</div>== {{anchor|Toc446602997}} Hardware Abstraction Layer (HAL) ==

=== {{anchor|Toc446602998}} USB like ===

[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603031}} '''Figure 11: FSM - USB HAL'''</div>

[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603032}} '''Figure 12: FSM – SOFIA HAL'''</div>


<div style="text-align:center;">[[Image:|top]]</div>

<div style="text-align:center;">{{anchor|Toc446603033}} '''Figure 13: FSM - HAL PCIe'''</div>= {{anchor|Toc446602999}} MSCs =

This chapter describes the interaction between all CRM modules regarding several use cases. This list of UC is not exhaustive, but it covers the mainstream and most known issue cases.

Each MSC represents also the state of two FSMs:* Left side: the state of the Client Abstraction module
* Right side: the state of the Control module



Events leading to the state transition are represented with dotted lines.

HAL FSM is not described here because there is a specific FSM per IPC type.== {{anchor|Toc446603000}} Boot with streamline configuration ==

[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603034}} '''Figure 14: MSC - Boot with streamline configuration'''</div>== {{anchor|Toc446603001}} AP reset ==



[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603035}} '''Figure 15: MSC - AP reset'''</div>


<div style="text-align:center;"></div>== {{anchor|Toc446603002}} BP reset ==



[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603036}} '''Figure 16: MSC - BP reset'''</div>== {{anchor|Toc446603003}} Core dump ==

[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603037}} '''Figure 17: MSC - core dump'''</div>


== {{anchor|Toc446603004}} Core dump during modem shutdown ==

[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603038}} '''Figure 18: MSC - core dump during shutdown'''</div>


== {{anchor|Toc446603005}} IPC error  ==

[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603039}} '''Figure 19: MSC - IPC error'''</div>


== {{anchor|Toc446603006}} Force shutdown ==



[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603040}} '''Figure 20: MSC - force shutdown'''</div>


== {{anchor|Toc446603007}} AP reset and FW upload failure ==



[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603041}} '''Figure 21: MSC - AP reset with FW upload failure'''</div>


<div style="text-align:center;"></div>== {{anchor|Toc446603008}} PCIE – core dump retrieval ==

[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603042}} '''Figure 22: MSC - Core dump retrieval over PCIE'''</div>== {{anchor|Toc446603009}} Escalation recovery ==

[[Image:|top]]

<div style="text-align:center;">{{anchor|Toc446603043}} '''Figure 23: MSC - Escalation recovery'''</div>


= {{anchor|Toc446603010}} Scalability =

CRM is a scalable application which runs in several platforms. Specificities are isolated in libraries compliant with the defined API. Libraries are loaded at runtime and are selected via TCS parameters.

= {{anchor|Toc446603011}} Code source =

== {{anchor|Toc446603012}} Source tree ==

CRM source code is split in different folders:* inc
** plugins: contains the headers of all plugins
** utils: contains the headers of CRM utils library. This library contains all shared code (file access, properties, logging, plugins, fsm, thread, etc).
** test: contains the headers used by unit test apps
* libs: contains the source code of several shared libraries used by CRM (utils, wakelock, test host)
* plugins: contains the source code of all plugins
* main: main of CRM
* mdmcli: CRM implementation of the client library





For each plugin, there is one folder per implementation and for each implementation, there is three folders (implementation, unit test and xml).


== {{anchor|Toc446603013}} Coding style ==

Coding style is defined in [REF 3].= {{anchor|Toc446603014}} Logs =



[[Image:|top]]= {{anchor|Toc446603015}} CRM interface =

== {{anchor|Toc446603016}} Protocol description ==

A named pipe is used between CRM and the Modem Client API. The pipe is prefixed to identify the controlled modem (first ID: 1). 

The same frame is used in both direction. Both (CRM and modem client API) use the same marshaller, which is a dynamic library.

The marshaller uses pre-allocated buffers to avoid memory fragmentation, one for reception, one for emission.

Message frame is marshalled as follows:* '''HEADER'''
** Event/Request ID:sizeof(uint32_t) bytes
** data len:sizeof(uint32_t) bytes
* '''DATA'''. Contains the content of mdm_cli_dbg_info_data_t structure declared in mdm_cli_dbg.h. This structure is used to transmit debug info to crashtool.
** '''DATA_FIX'''. These parameters are mandatory
*** Typesizeof(uint32_t) bytes
*** log_attached sizeof(uint32_t) bytes
*** nb_data_dynsizeof(uint32_t) bytes
** '''DATA_DYN'''. These fields are optional. Array of nb_data_dyn size
*** string length:sizeof(uint32_t) bytes
*** string content:length bytes

== {{anchor|Toc446603017}} List of events ==

Messages coming from to CRM to clients are called events.

typedef enum mdm_cli_event {

/* Modem is not available (can be ON electrically) */

MDM_DOWN = 1,

/* Modem is ON electrically */

MDM_ON,

/* Modem is running */

MDM_UP,

/* Modem is out of service */

MDM_OOS,

/* Those two events need to be acknowledge by the clients if registered to

<nowiki>* them */</nowiki>

MDM_COLD_RESET,

MDM_SHUTDOWN,

/* Messages after MDM_DBG_INFO are pass through messages */

MDM_DBG_INFO,

MDM_NUM_EVENTS,

} mdm_cli_event_t;== {{anchor|Toc446603018}} List of requests ==

Messages coming from clients to CRM are called requests.

typedef enum crm_request {

CRM_CONNECT = 1,

CRM_ACQUIRE,

CRM_RELEASE,

CRM_RESET,

CRM_APPLY_UPDATE,

CRM_BACKUP_PRODUCTION,

CRM_ACK_COLD_RESET

CRM_ACK_SHUTDOWN

CRM_NUM_REQUESTS,

} crm_request_t;= {{anchor|Toc446603019}} Module details =

== {{anchor|Toc446603020}} HAL SoFIA ==

Figure 24 represents the interactions between the HAL SoFIA and the kernel space.

HAL SoFIA uses a generic UEVENT netlink to be notified of device events. It then filters the events and checks the modem state when the event is modem related. Modem state is provided by a SYSFS entry. Modem is also controlled by the same SYSFS.

A vmodem node is used to flash the modem.

MVPIPE nodes are used to push modem customization commands (streamline) and to ping the modem.

[[Image:|top]]

<div style="text-align:center;">{{anchor|Ref428266149}} {{anchor|Toc446603044}} '''Figure 24: HAL SOFIA'''</div>














<div style="text-align:center;">'''END OF DOCUMENT'''</div>