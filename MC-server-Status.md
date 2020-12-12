You might be wondering how to add your MC servers status in place of the default. 
This is fairly simple but requires your MC server to have a domain name, which you can get from Namecheap for around $10 a year.

Open your config.yml and locate the server status module

Next, replace the default servers with the server domain of choice. For me that's

Server_One_URL: "https://api.minetools.eu/ping/terrestrialmc.net"
Server_One_Query_URL: "https://api.minetools.eu/ping/terrestrialmc.net"

Replace "terrestrialmc.net" with your domain name.