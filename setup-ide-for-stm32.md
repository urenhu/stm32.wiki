1. install ellipse with cdt
2. install node, to manage embedded c tool for eclips
   download latest version from https://nodehttps://nodejs.org/en/js.org/en/ 
3. confirm from command console where you can run xpm 
  $ npm
4. install xmp from using npm
  $ npm config set proxy http://gateway.xx.zscaler.net:9480 
  $ npm config set https-proxy http://gateway.xx.zscaler.net:9480 
  $ npm install --global xpm
  $ xpm --version
    0.5.0

5. xpack manager to install arm cross build tool
  $ xpm install --global @gnu-mcu-eclipse/arm-none-eabi-gcc