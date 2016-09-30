A slide set is also available here: [CRM presentation](https://github.com/01org/cellular-resource-manager/blob/master/docs/CRM%20presentation.odp)

# Presentation

## Problem statement
User space modem clients shall be able to:
- start the modem if needed,
- be aware of modem state at any time,
- ask for a modem recovery when an issue occurs.

For debug purpose, modem users shall also be notified of modem crashes
with the reason provided.

## Solution
CRM is a middleware application handling the modem and their users.

All modem users shall register to CRM and acquire the resource when
needed. Modem clients must not open a communication channel with the
modem until the modem is declared up.

# Architecture overview
CRM goals are to supervise the modem and modem clients. CRM is used in
different products, variants using different modems (discrete or not).
That’s why CRM is split in several modules. Most of them are generic.
Specific modules are here to handle platform/modem/hardware/logic
specificities. Modules are dynamic libraries loaded at runtime according
to scalability parameters.

Modules responsibilities are described in next chapters. Figure 1
represents all the modules of CRM and their high level API. It also
indicates which component is designed with a FSM.

![Figure 1: Design overview](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/architecture%20overview.png)
<p align="center">
Figure 1: Design overview
</p>

# Modules description
## Client interface
Client interface is a dynamic library used by all CRM clients to
establish the communication with CRM. This library provides an API
allowing clients to receive events and send requests.

An IPC is used to transmit the messages between CRM and the library. A
shared marshaller is used to package the messages.

No complex logic is present in this component.
![Client library - design overview](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/Client%20library%20-%20design%20overview.png)
<p align="center">
Figure 2: Client library - design overview
</p>

## Control
Control is the decision maker of CRM. It handles all events received
from all modules (Client Abstraction, HAL, etc). It makes decision
according to its current state and all received events.

It handles the high level logic of the modem, in other words it decides
when:
- modem must be turned off
- modem firmware must be packaged
- modem must be flashed, customized
- core dump must be read
- modem must be configured

A FSM is used to implement this module logic.

## Client abstraction
Client abstraction is a client request aggregator. It handles client
requests such as registrations, resource acquisition, acknowledge
mechanism and notifies clients of modem state and/or debug
notifications.

Client abstraction receives events from all CRM clients and from the
control module. According to it and its own state, it sends
notifications to CRM clients and/or requests to the control module.

A new request to the control module cannot be sent until previous one
has not been finished. This involves that Client abstraction has to save
all client requests. Thanks to this mechanism, a filter is put in place
avoiding to send useless requests to the control module.

Client abstraction as its own logic defined with a FSM.

## HAL
Hardware Abstraction Layer abstracts the IPC and physical control of the
modem. It also configures the MUX for platforms using such technology.

For each IPC, a dedicated HAL design and implementation is used. All
compliant with the same API. A specific FSM is then defined and used.

![HAL - design overview](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/HAL%20-%20design%20overview.png)
<p align="center">
Figure 3: HAL - design overview
</p>

## Firmware and customization elector
Firmware and customization elector is responsible to select the right
modem firmware and provide a list of customization files (TLV files) if
a modem update is on-going.

To detect a modem update (OTA use case, or manual update), this plugin
uses two hashes. BLOB hash is used in OTA use case to detect a file
content modification. CONFIG hash is used to detect a configuration
update (new firmware or/and new list of TLV files).

Figure 4 describes how the hashes are computed and used.

Figure 5 describes the workflow between the control, the firmware
elector plugin and the Android properties.

![Firmware elector - Hash computation](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/Firmware%20elector%20-%20Hash%20computation.png)
<p align="center">
Figure 4: Firmware elector - Hash computation
</p>

![Firmware elector - Workflow](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/Firmware%20elector%20-%20Workflow.png)
<p align="center">
Figure 5: Firmware elector - Workflow
</p>

##  Modem firmware customization
Miu-app is the tool to be used to upgrade the modem firmware or to apply
new TLV files. To install a new firmware or TLV files, miu-app:

1. Creates a folder in /system/vendor/firmware/telephony/miu
2. Moves the file(s) into that folder
3. Sets CONFIG Android property to “update”
4. Sends an UPDATE request to CRM

## Modem NVM
Modem NVM is the module used to synchronize NVM data for flashless
modems.

For premium platforms, NVM synchronization is performed by NVM server,
controlled by MMB. NVM server and MMB are a single process connected to
CRM via a dedicated socket.

## Customization
Customization module configures the modem on the fly. This feature is
called Streamline. It applies specific commands stored in files with TLV
extension. Those files are signed for security reasons.

For premium platforms, TLV application is done with the MUP.

## Modem firmware upload
Modem firmware upload responsibilities are multiple. For flashless
modems, it prepares the firmware by injecting NVM files within in the
firmware. For all modems, it uploads the firmware.

## Core dump
Modem core dumps are read, stored in the filesystem and archived by this
module. The plugin implements the relevant protocol.

## Escalation
This modules defines the recovery strategy. It indicates to the control
module if the modem reset or platform reboot is allowed.

# Implementation details
## Messages between modules
Short operations are performed by synchronous functions while long
operations are handled by asynchronous functions. To simplify the code
and to avoid concurrency, by convention, a module cannot call an
asynchronous operation until the previous asynchronous request is not
ended.

Results of asynchronous operations are provided by callbacks.

## Communication between modules
Figure 6 describes the mechanism used to establish the communication
between the modules.

The thread module is used to start the module and to send/receive
messages.

Three modules are depicted here: Control, HAL and Client abstraction.
Control is the main module. It starts the other modules. It exposes
callbacks used by the two other modules to notify events. Callbacks post
messages. Control is notified of those events and read them.

![Communication between modules](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/Communication%20between%20modules.png)
<p align="center">
Figure 6: Communication between modules
</p>

## Threading model
A thread framework is used to communalize:
- Thread creation, synchronization, destruction, clean up,
- Message handling between threads or process. Sockets are used for that purpose. Marshalling is not needed as messages are very simple.

###  Threads and process
CRM is composed of several threads and process. Main process loads all
the libraries. Each library can start its own thread/process. It depends
on the platform needs. A client of a module doesn’t have to know if this
module has its own thread.

A process is always controlled by a thread. Those threads are here to
secure the timings and process control, especially the termination.

Some threads are persistent and others are started on the fly when
needed.

![Threads and process](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/Threads%20and%20process.png)
<p align="center">
Figure 7: Threads and process
</p>

###  Thread communication
Figure 8 represents how an asynchronous function starts the thread to
handle this long operation and how the result of this operation is
transmit.

![Communication between threads and process](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/Communication%20between%20threads%20and%20process.png)
<p align="center">
Figure 8: Communication between threads and process
</p>

# Finite-state Machines description
Several FSMs are used in CRM. Each of them controls a specific CRM
capability. The aim of using several FSM is to isolate complexity or
platform specificities in it.

In this chapter, each FSM is described with two schematic:
- 
  - transition states (in blue)
  - finite states (in green)
  - most obvious events leading to a state transition
- a chart describing in details the actions performed according to the
  current state and the event received. A row represents a state. For
  an event, two columns are used. First one describes the action,
  second one the new state when the transition is completed.

## Client abstraction

![FSM - client abstraction](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/FSM%20-%20client%20abstraction.png)
<p align="center">
Figure 9: FSM - client abstraction
</p>

## Control

![FSM - Control](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/FSM%20-%20control.png)
<p align="center">
Figure 10: FSM - Control
</p>

##Hardware Abstraction Layer (HAL)
###  USB like
![FSM - USB HAL](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/FSM%20-%20USB%20HAL.png)
<p align="center">
Figure 11: FSM - USB HAL
</p>

![FSM - SOFIA HAL](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/FSM%20-%20SOFIA%20HAL.png)
<p align="center">
Figure 12: FSM - SOFIA HAL
</p>

![FSM - HAL PCIe](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/FSM%20-%20HAL%20PCIe.png)
<p align="center">
Figure 13: FSM - HAL PCIe
</p>

# MSCs
This chapter describes the interaction between all CRM modules regarding
several use cases. This list of UC is not exhaustive, but it covers the
mainstream and most known issue cases.

Each MSC represents also the state of two FSMs:
- left side: the state of the Client Abstraction module
- right side: the state of the Control module

Events leading to the state transition are represented with dotted
lines.

HAL FSM is not described here because there is a specific FSM per IPC
type.

## Boot with streamline configuration
![MSC - Boot with streamline configuration](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/MSC%20-%20Boot%20with%20streamline%20configuration.png)
<p align="center">
Figure 14: MSC - Boot with streamline configuration
</p>

## AP reset
![MSC - AP reset](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/MSC%20-%20AP%20reset.png)
<p align="center">
Figure 15: MSC - AP reset
</p>

## BP reset
![MSC - BP reset](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/MSC%20-%20BP%20reset.png)
<p align="center">
Figure 16: MSC - BP reset
</p>

## Core dump
![MSC - core dump](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/MSC%20-%20core%20dump.png)
<p align="center">
Figure 17: MSC - core dump
</p>

### Core dump during modem shutdown
![](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/core%20dump%20during%20shutdown.png)
<p align="center">
Figure 18: MSC - core dump during shutdown
</p>

## IPC error
![MSC - IPC error](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/MSC%20-%20IPC%20error.png)
<p align="center">
Figure 19: MSC - IPC error
</p>

## Force shutdown
![MSC - force shutdown](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/MSC%20-%20force%20shutdown.png)
<p align="center">
Figure 20: MSC - force shutdown
</p>

## AP reset and FW upload failure
![MSC - AP reset with FW upload failure](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/MSC%20-%20AP%20reset%20with%20FW%20upload%20failure.png)
<p align="center">
Figure 21: MSC - AP reset with FW upload failure
</p>

## PCIE – core dump retrieval
![MSC - Core dump retrieval over PCIE](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/MSC%20-%20Core%20dump%20retrieval%20over%20PCIE.png)
<p align="center">
Figure 22: MSC - Core dump retrieval over PCIE
</p>

## Escalation recovery
![MSC - Escalation recovery](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/MSC%20-%20Escalation%20recovery.png)
<p align="center">
Figure 23: MSC - Escalation recovery
</p>

# Scalability
CRM is a scalable application which runs in several platforms.
Specificities are isolated in libraries compliant with the defined API.
Libraries are loaded at runtime and are selected via TCS parameters.

# Code source

## Source tree
CRM source code is split in different folders:
- inc
 - plugins: contains the headers of all plugins
 - utils: contains the headers of CRM utils library. This library contains all shared code (file access, properties, logging, plugins, fsm, thread, etc).
 - test: contains the headers used by unit test apps
- libs: contains the source code of several shared libraries used by CRM (utils, wakelock, test host)
- plugins: contains the source code of all plugins
- main: main of CRM
- mdmcli: CRM implementation of the client library

For each plugin, there is one folder per implementation and for each
implementation, there is three folders (implementation, unit test and
xml).

# CRM interface
## Protocol description
A named pipe is used between CRM and the Modem Client API. The pipe is
prefixed to identify the controlled modem (first ID: 1).

The same frame is used in both direction. Both (CRM and modem client
API) use the same marshaller, which is a dynamic library.

The marshaller uses pre-allocated buffers to avoid memory fragmentation,
one for reception, one for emission.

Message frame is marshalled as follows:

- **HEADER**
 - event/request ID: sizeof(uint32_t) bytes
 - data len: sizeof(uint32_t) bytes
- **DATA**. Contains the content of mdm_cli_dbg_info_data_t structure declared in mdm_cli_dbg.h.
             This structure is used to transmit debug info to crashtool.
 - **DATA_FIX**. These parameters are mandatory
    - type: sizeof(uint32_t) bytes
    - log_attached: sizeof(uint32_t) bytes
    - nb_data_dyn: sizeof(uint32_t) bytes
 - **DATA_DYN**. These fields are optional. Array of nb_data_dyn size
    - string length: sizeof(uint32_t) bytes
    - string <content length> bytes

## List of events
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
        /* Those two events need to be acknowledge by the clients if registered to them */
        MDM_COLD_RESET,
        MDM_SHUTDOWN,
        /* Messages after MDM_DBG_INFO are pass through messages */
        MDM_DBG_INFO,
        MDM_NUM_EVENTS,
    } mdm_cli_event_t;

## List of requests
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
    } crm_request_t;

# Module details
## HAL SoFIA
Figure 24 represents the interactions between the HAL SoFIA and the
kernel space.

HAL SoFIA uses a generic UEVENT netlink to be notified of device events.
It then filters the events and checks the modem state when the event is
modem related. Modem state is provided by a SYSFS entry. Modem is also
controlled by the same SYSFS.

A vmodem node is used to flash the modem.

MVPIPE nodes are used to push modem customization commands (streamline)
and to ping the modem.

![HAL Sofia](https://github.com/01org/cellular-resource-manager/blob/master/docs/img/HAL%20SOFIA.png)
<p align="center">
Figure 24: HAL Sofia
</p>

# Glossary
| Acronym           | Description                                            |
|-------------------|--------------------------------------------------------|
| FMMO              | Flight Mode Modem Off                                  |
| IPC               | Inter Processor Communication                          |
| MCD               | Modem Control Driver (Telephony component)             |
| MCDR              | Modem Core Dump Reader (Telephony component)           |
| MIU               | Modem Image Updater (Telephony component)              |
| MUP               | Modem Updater (Telephony component)                    |
| MUX               | Multiplexing                                           |
| NVM               | Non Volatile Memory                                    |
| RnD certificate   | File used to enable/disable modem debug features       |
| SAR               | Anti-Rollback                                          |
| Streamline        | Component handling modem customisation                 |
| TCS               | Telephony Configuration Selector (Telephony component) |
| TLV               | Type Length Value                                      |
| YMODEM            | Protocol used to transmit modem core dump              |
