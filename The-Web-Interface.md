The stream-monitor includes a web page that mainly serves as an example on how the resulting XMLs may be visualized. Because of this, the way it displayed may or may not satisfy your monitoring needs. The development of the web interface will follow the directions of the project maintainer's current workplace. Please keep this in mind before requesting features for the web interface.

# UDP monitoring interface

![UDP Monitoring Web Interface](https://1.bp.blogspot.com/-mhsSHsx4avs/Xs8nTtMrBUI/AAAAAAAA0GA/Y2BG_1S06T4O3XhZMDKuzqBLyW6jdhVTQCLcBGAsYHQ/s640/UDPWeb.png) 

The screenshot shows the UDP monitoring web interface. The top-most header will show the monitoring node name. The first section of the page reads information from the node's monitoring status XML. The rest of the section will show individual channel status, read from the compiled XML (default: `chstat.xml`).

On the UDP monitoring, the information displayed on each channel are : channel name, number of profiles, continuity rate, and total bitrate of all profiles.