Before you let others test your mod pack you need to test it yourself. To do that you need some test servers and I recommend at least five. 

## Servers
### A - Server Side mods only
Some mods only live on the server. You should be able to connect a clean Minecraft install with the selected mod loader to this server. If you aren’t able to connect with vanilla Minecraft with mod loader only to your server you’ve installed a mod that isn’t server only on the server.

### B - Client Mods
The first server should just be the mod loader of your choice and no mods on the server. You will use this to isolate and test client side only mods. If your client is unable to connect to the server you’ve installed a mod that isn’t client side only. 

### C - Server-Client Mods
Mods that has to be installed on both client and server should live here. A vanilla Minecraft install with just the mod loader will not be able to connect to this. 

### D - Integration
This server should have all the server-only mods and server-client mods installed. Here you’ll be able to connect a modded client using client-side only and server-client mods and check the general performance of all parts together as well as create your configuration.

### E - Distribution
This is where you have your finished mod pack for distribution.

### Optional
You’d probably want to add your servers to GitHub and create snapshots each time you’ve integrated new mods. 

You should create branches for different situations. For example, you might have some quality-of-life mods you always want to use with any server. With different branches, you can create as many mixin-mod packs as you want, and then you can merge them into your main mod pack after sufficient testing.

You should keep rigid documentation, at least a spreadsheet with all mods you've tested, which branch they all live in, and which mods you have rejected. 

Often you'll discover that some mods have overlapping functionality, or that a larger mod has all the features of a smaller. Make sure to make a note of that in your spreadsheet.
