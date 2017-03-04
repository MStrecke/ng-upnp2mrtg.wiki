**ng-upnp2mrtg** comes with two helper utilities. They can be used to find the four 
configuration strings described under [Extending](Extending.md).

# scan.py

This utility listens on the SSDP multicast port for SSDP packets.

`M-SEARCH` and `NOTIFY` packets are displayed as they arrive. Only `NOTIFY`packets are 
being parsed for the location of the description XML file.

Let it run for a while (5-10 minutes or so).

After pressing `[ENTER]` a sorted list of all locations will be displayed.
 
Here is a typical output:
 

	$ ./scan.py 
	Press [Enter] to stop!
	
	unique loc. 0, errors 0, timeouts 1
	unique loc. 0, errors 0, timeouts 2
	unique loc. 0, errors 0, timeouts 3
	...
	unique loc. 0, errors 0, timeouts 17
	unique loc. 0, errors 0, timeouts 18
	M-SEARCH * HTTP/1.1
	unique loc. 0, errors 0, timeouts 18
	NOTIFY * HTTP/1.1
	>> location: http://192.168.0.60:5000/ssdp/desc-DSM-eth1.xml
 	 > server: Synology/DSM/192.168.0.60
	unique loc. 1, errors 0, timeouts 18
	unique loc. 1, errors 0, timeouts 19
	M-SEARCH * HTTP/1.1
	unique loc. 1, errors 0, timeouts 19
	unique loc. 1, errors 0, timeouts 20
	M-SEARCH * HTTP/1.1
	unique loc. 1, errors 0, timeouts 20
	...
	[Enter]
	
	Locations found:
	================
	http://192.168.0.1:49000/igddesc.xml
	http://192.168.0.1:49000/MediaServerDevDesc.xml
	...

If you want more action on the screen use the `--verbose` switch.

# discover.py

The location URLs reported by `scan.py` can now be examined individually using `discover.py`.

The utility downloads and parses the XML files as described in [Extending](Extending.md).

Here is a typical session:

    $ ./discover.py http://192.168.0.1:49000/igddesc.xml
    
    FRITZ!Box 7490
    ==============
    
    /igdupnp/control/any
        urn:schemas-any-com:service:Any:1

    WANDevice - FRITZ!Box 7490
    ==========================
    
    /igdupnp/control/WANCommonIFC1
        urn:schemas-upnp-org:service:WANCommonInterfaceConfig:1
            GetCommonLinkProperties
                NewWANAccessType (out)
                NewLayer1UpstreamMaxBitRate (out)
                NewLayer1DownstreamMaxBitRate (out)
                NewPhysicalLinkStatus (out)
            GetTotalBytesSent
                NewTotalBytesSent (out)
            GetTotalBytesReceived
                NewTotalBytesReceived (out)
            GetTotalPacketsSent
                NewTotalPacketsSent (out)
            GetTotalPacketsReceived
                NewTotalPacketsReceived (out)
    ....

The output is organised like a tree.

* The lines beginning on the left contain `controlURLs`.
* On the first tab are `serviceTypes`.
* On the second tab are `serviceActions`.
* On the third tab are the names of the result tags...
  * followed by their direction in brackets. We can only used those marked `(out)`.

If you want to query e.g. "NewTotalBytesReceived" trace back its "path" and you get
four strings needed in `ng-upnp2mrtg`. In this example:

    /igdupnp/control/WANCommonIFC1
        urn:schemas-upnp-org:service:WANCommonInterfaceConfig:1
            GetTotalBytesReceived
                NewTotalBytesReceived

However there is much that can go wrong:
* The document is not accessible (404 not found, or from an IP not reachable from this network)
* Unexpected tags
* Unexpected XML namespace definition

For more information during troubleshooting use the `--dump` switch. This will store the downloaded
 XML files in the `/tmp` folder for further inspection.



 
 