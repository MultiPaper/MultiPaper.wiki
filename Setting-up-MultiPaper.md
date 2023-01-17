Download MultiPaper and MultiPaper-Master from [multipaper.io](https://multipaper.io)
Place your worlds inside the directory being used for MultiPaper-Master
Start the MultiPaper-Master by either:
   - Standalone: `java -jar multipaper-master.jar <port> [optionalProxyPort]`
   - BungeeCord plugin: Set the port in `plugins/MultiPaperProxy/config.yml`
In each MultiPaper server:
   - Run the server once the generate the config file `multipaper.yml`
   - Put the name of the server used in BungeeCord's config.yml in bungeecordName
      - If you're not using BungeeCord, just make it some unique identifier
      - eg. `survival1`
   - Put the address and port of the MultiPaper-Master in `multipaperMasterAddress`
      - eg. `localhost:35353`
   - Enter the port for your local peer-to-peer server in `externalServerPort`
      - Leave this as `0` for it to automatically choose a port for you
      - This value can be different for each server
      - Other servers are let known of your port via MultiPaper-Master