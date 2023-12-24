# Greetings and YOLO welcome to the soundshouter Wiki. 

What is the purpose of this project? Some use-cases were already described in the main repository description. In general, however, the soundshouter will shine whenever there is sound to be played in whatever scenario. Examples are:

* Play the "ultrakill" sound at your LAN party after wiping out the enemy team
* Play a "MORE BEER PLZ" sound at the bar if you ran out of liquid stock
* Play horn sound from your [maiwagen](https://www.pinterest.de/lillimelter/maiwagen/) if some drunken junks block your way
* Play a "New mail" sound if the postman delivered your mail
* And unlimited others ...

# Navigation

## For users

As the soundshouter project just started, there is no user-related documentation available yet. 

## For developers

As the project tries do adapt to a multitude of interfaces, the basic structure of calling and addressing the sound-actions is of severe importance. Therefore, the project does not aim to have a monolithic strucutre - it aims to be constructed from a soundshouter-core which provides the basic functionalities:
* Check, which sounds are available, interpret the name and category of each sound
* Sync the internal sound register based on the sound directory
* Play the sound

At the current state, the following addons are planned or considered as mandatory:
1. Web User Interface with IP connectivity to allow for playing sounds
1. Hardware Button Interface to play sounds on button press: 
    1. for Raspberry PI GPIO Buttons/Buttonpads
    1. for USB Buttons
    1. for Generic Keyboards
1. Graphical User Interface with the same functionality as the web gui
1. MQTT Interface to send status messages after each played sound
1. MQTT Interface to play sounds by Sound Index, Sound Name or channel post (select sound by posting the message in the correct subtopic)
1. Optional: Mattermost channel subscription with the same Functionalities as the MQTT Interface

Other contributions or entries in this addon list are appreciated. 







