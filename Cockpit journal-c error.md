1. Open xpipe to Helix on the Nuc
2. Nav to /etc/cockpit/cockpit.conf
3. Open in VS Codeium and edit 
4. BindAddress=127.0.0.1 - Have this point to the desired IP address you want to make it accessible from other machines on the network.
5. Restart cockpit.socket (systemctl restart cockpit.socket)