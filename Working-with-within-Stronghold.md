Working with data contained within Stronghold can cause some things to be more difficult; however, it is possible to speed up some aspects.

## FastX

### Getting to Stronghold

FastX requires instructions to figure out where you want it to connect. You need to follow a couple of steps before you can begin to set it up (**NB**: I am doing this for Mac, PC users need to follow different instructions)

 1. Set up normal SSH access according to the instructions [here](https://cs.brown.edu/about/system/connecting/ssh/)
 2. Download the [FastX Desktop Client](https://www.brown.edu/information-technology/software/catalog/fastx)
 3. Run FastX. Click the plus sign at the top right to add a new connection configuration. You’ll be presented with two options, “ssh” and “gateway”. Select ssh.

    You'll then be presented with a form, for which you should fill out as follows:

    Name = \<whatever you want\>\
    Host = fastx-cluster.cs.brown.edu \
    Port = 22 \
    User = \<yourCSLogin\>\
    sci = \<leave blank\>

    You should then click "Save".

    These steps will allow you to connect to Brown University CS Department computers. We need to do something slightly different to connect to Stronghold. 

4. Again, run FastX. Click the plus sign at the top right to add a new connection configuration. You’ll be presented with two options, “ssh” and “gateway”. Select ssh.

    Name = URSA Stronghold \
    Host = ursa.stronghold.brown.edu \
    Port = 2201 \
    User = \<yourCSLogin\>\
    sci = \<leave as is\>

    You should then click "Save".

You'll now have a profile for URSA Stronghold. When you click on this profile, you'll be prompted for your password and for two-factor authentication. You should then be able to hit the plus button in the upper right-hand corner (tooltip should say "Start new session"). Hit that plus button and select `ursa-lnx1`. You should now be connected to URSA Stronghold!

### Starting up FastX, quickly

Users can only interact with Stronghold by using FastX. You can set up a shortcut to start-up FastX using the [Apptivate](http://www.apptivateapp.com/) service on MacOS. I personally set mine to <kbd>CMD</kbd> + <kbd>SHFT</kbd> + <kbd>X</kbd>.
