For this exploration, a Node-RED server is being run under Fedora 31 Workstation Edition on an Oracle VirtualBox VM. The VM is bridged to the local network, so the browser is run from the host machine, or any other machine on the local network. Only USB ports on the VM host machine are available for serial connections.

Important configuration settings:

For Node-RED to access the Arduino and serial board connection, the vm user (running node-red) needs to be added to the dialout group.

```sh
sudo usermod -a -G dialout «username»
```

To quickly access Arduino (or other microcontroller) boards that are typically accessed through serial (USB) connections, an entry in the VirtualBox USB Filters is helpful. Anything that is identified (and enabled) there will automatically connect connect when Node-RED is started, or when the board is plugged in to a USB port. This is most useful for boards that have a stable sketch.

To be able to upload a new sketch to the attached Arduino board (from the VirtualBox host machine), the VirtualBox ¦ Devices ¦ USB menu can be used to stop the VM from locking the serial port, then grab it again after uploading is done. This can be done without stopping node-red, or starting and stopping the Arduino IDE. Node-red reports an error in both the console and debug sidebar that the serial port closed unexpectedly, but when it is enabled again, it is found and reopened automatically, and any flow using it picks up new data. Without any additional intervention.

To enable easy publishing of exploration content, node-red is configured to use project folders. In settings.js

```js
    editorTheme: {
        projects: {
            enabled: true
        }
    }
```

## Future Ideas

* use vpn to access the server from anywhere on the Internet
* set up proper security
* separate access to the «dashboard» ui and the editor.

