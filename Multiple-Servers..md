Before you let others test your mod pack you need to test it yourself. To do that you need some test servers and I recommend at least five. 

## Servers
### Client Mod Test Server
The first server should just be the mod loader of your choice and no mods on the server. You will use this to isolate and test client side only mods. If your client is unable to connect to the server you’ve installed a mod that isn’t client side only. 

### Server Side Mod Only
Some mods only live on the server. You should be able to connect a clean Minecraft install with the selected mod loader to this server. If you aren’t able to connect with vanilla Minecraft with mod loader only to your server you’ve installed a mod that isn’t server only on the server. 

### Server-Client Mods
Mods that has to be installed on both client and server should live here. A vanilla Minecraft install with just the mod loader will not be able to connect to this. 

### Development Server
This server should have all the server-only mods and server-client mods installed. Here you’ll be able to connect a modded client using client-side only and server-client mods and check the general performance of all parts together. 

### Production Server
This is where you and your friends enjoy the fruits of your labor. 

## Development Process
You’d probably want to add your servers to GitHub and create snapshots each time you’ve integrated new mods. 

You’ll probably have some favorite mods that you have in a base snapshot and which you’ll mix into new mod packs. Especially when you start adding custom configurations, zenscripts, JavaScript, or DataPacks of your own the value of diligence and process increase. 

