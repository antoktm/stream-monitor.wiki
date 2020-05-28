The stream-monitor includes a web page that mainly serves as an example on how the resulting XMLs may be visualized. Because of this, the way it displayed may or may not satisfy your monitoring needs. The development of the web interface will follow the directions of the project maintainer's current workplace. Please keep this in mind before requesting features for the web interface.

# UDP monitoring interface
## Dashboard
![UDP Monitoring Dashboard](https://1.bp.blogspot.com/-mhsSHsx4avs/Xs8nTtMrBUI/AAAAAAAA0GA/Y2BG_1S06T4O3XhZMDKuzqBLyW6jdhVTQCLcBGAsYHQ/s640/UDPWeb.png) 

The screenshot shows the UDP monitoring web interface. The top-most header will show the monitoring node name. The first section of the page reads information from the node's monitoring status XML (default: `servicestat.xml`). The rest of the section will show individual channel status, read from the compiled XML (default: `chstat.xml`).

On the UDP monitoring, the information displayed on each channel are : channel name, number of profiles, continuity rate, and total bitrate of all profiles. If the box of each channel clicked, it will show the details of that particular channel.

## Details
![UDP Monitoring Details](https://1.bp.blogspot.com/-bqPBfOpAK1Q/Xs8rTu5fqPI/AAAAAAAA0GQ/_eA3Fcw0VuA8xXqTqfNkd8W8TMwd6JL8wCLcBGAsYHQ/s640/UDPDetails.png)

The details page shows detailed information of the channel. If there are more than 1 profiles, each profile will be seperated in different sections, with their own bitrate, continuity rate, and PID table.

# HLS Monitoring Interface
## Dashboard
![HLS Monitoring Dashboard](https://1.bp.blogspot.com/-FLRr3KVW9os/Xs8tNa5E3cI/AAAAAAAA0Gc/vdeHyva6I_gWNn90nzHYXV1fiksY2sBJwCLcBGAsYHQ/s640/HLSWeb.png)

The HLS dashboard is mostly the same with the UDP dashboard. The differences is that the channel status information includes : buffering time instead of continuity rate.

## Details
![HLS Monitoring Details](https://1.bp.blogspot.com/-HaffYeHTpHI/Xs8tNp_xpBI/AAAAAAAA0Gg/-DFI_BmJPcs55H4cokTvJ4YXJ-1qI5SVgCLcBGAsYHQ/s640/HLSDetails.png)

The details page shows all the monitored properties in table. Buffer time will be non-zero if a segment download time needed exceeds the segment duration. Downloaded segment shows how many segments successfully downloaded.