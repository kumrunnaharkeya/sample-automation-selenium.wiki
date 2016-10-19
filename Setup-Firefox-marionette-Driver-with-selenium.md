Using Firefox marionetteDriver
It is easy to switch to using the new MarionetteDriver.

Steps to switch:
1. Download the marionette driver

2. Unarchive it to a folder of your choice

3. In your code set the "webdriver.gecko.driver" property to the location of the .exe

4. Use the MarionetteDriver
 rename the file to ‘wires.exe’ and add it to your path.
 I did rename it to wires.exe, mainly to keep the code consistent so I wouldn’t have to update the code everytime I change the version of the marionette driver.
 
 But I didn’t add it to the path. I’d rather control that in the code when the option is provided.

For Firefox 47 and above my code looks like this:

`String currentDir = System.getProperty("user.dir");`

`String marionetteDriverLocation = currentDir + "/tools/marionette/wires.exe";`

`System.setProperty("webdriver.gecko.driver", marionetteDriverLocation);`

`WebDriver driver = new MarionetteDriver();`