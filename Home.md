# Software Requirements

This plugin should work with all recent versions of JRiver; tested with v22 and v23. The plugin controls JRiver by using its REST based Web Service Interface. The web service is named MCWS (Media Center Web Service).

Enabling Network Control in JRiver - Important Step

The first step is to ensure that Media Network is enabled. In JRiver enable 'Use Media Network to share this library and enable DLNA' (Tools/Options/Media Network). You will need the Access Key to configure the plugin.

# Installation and Configuration

## Obtaining the Plugin

The latest released version of the plugin is available for download in the Plugin Store.

## Configuring the Plugin

Upon first installation you will be asked to configure the plugin; please see the instructions on the configuration screen for more information. You will need a fixed IP form the computer on which JRiver is installed and the Access Key.

Plugin Devices

Plex Media Server Devices

You will need to create a single Plex Media Server device for each server installation that you wish to monitor. This Indigo device will track basic information such as the number of connected clients and active sessions. Upon creating the new Indigo device, you will be presented with the device configuration screen:


Plex Media Client Devices

Plex Media Client devices allow you to monitor particular clients which connect to the Plex Media Server which you setup in the previous step. This will allow you track their current state (e.g. connected, playing, paused, disconnected) as well as obtain information about the media that they are currently playing -- such as the title, rating, artwork, etc. You can also trigger off the current state in order to setup theater scenes or turn on lights whenever the client stops for that mid-movie popcorn break!

When you create this device in Indigo it will show you a device configuration dialog, as seen below. Select the Plex Media Server and the client you wish to monitor from the list of currently-connected clients. In order for your client to appear here, it must be actively connected to the Plex Media Server. The best way to ensure it is seen is to begin playing a movie, music or TV show on the client (it may be paused).


Alternatively, if you do not care about what particular client is connected and just the connections, you may use the Plex Media Client Slot device. Instead of selecting a particular client, you tell it to monitor the first connection (Slot 1), the second connected client (Slot 2), etc. This is most often used to be able to show a control page with all of the connections to the server.

Available Device States

The plugin tracks several devices states which are updated according to the polling frequency set in Plex Media Server Device Config as seen above; both the server and client states are updated according to the update polling frequency.

Plex Media Server Device States

connectionState: track if Indigo has been able to successfully create/maintain a connection to the server
serverVersion: reports the version of the server software installed and monitored by the plugin
transcoderActiveVideoSessions: tracks the number of active transcoding sessions being processed by the server
connectedClientCount: the number of clients connected to the server (not accurate at this time)
activeSessionsCount: the number of clients actively streaming content from the server
Plex Media Client Device States

clientConnectionStatus: the current state of the client -- Connected, Not Connected, Paused, Buffering, or Playing
clientAddress: the IP address of the connected client
clientPort: the IP address on which the connected client is communicating for Plex commands
currentUser: the name of the current user logged in via the client
currentlyPlayingTitle: the title of the currently playing media (title of the movie or "Series : Episode Title" for TV shows)
currentlyPlayingSummary: the summary/description provided for the currently playing media
currentlyPlayingArtUrl: the relative URL that may be used to display the currently playing media's artwork
currentlyPlayingThumbnailUrl: the relative URL that may be used to display the currently playing media's thumbnail artwork
currentlyPlayingMediaType: the type of media currently being played -- Clip, Movie, Playlist Clip, Trailer, TV Episode or Unknown
currentlPlayingTitleYear: the release year of the currently playing title
currentlyPlayingStarRating: the "star rating" of the currently playing media
currentlyPlayingContentRating: the "content rating" of the currently playing media -- such as G, PG, PG-13, etc.
currentlyPlayingContentResolution: the resolution of the currently playing media - such as 720 or 1080
currentlyPlayingContentLengthMS: the length, in milliseconds, of the currently playing media
currentlyPlayingContentLengthOffset: the current position of the client within the currently playing media
currentlyPlayingContentPercentComplete: the current position of the client as a percentage complete
playerDeviceTitle: the name of the device which is playing this media (e.g. Roku 2 XS)
Notable Actions

Download Currently Playing Art / Download Currently Playing Art for Slot

This allows you to download the various artwork associated with the currently playing media file of a client and, optionally, define a "no artwork available" image to use when none is found (or the client is disconnected). Use with the standard configuration dialog for a description of the fields, or it may be executed via script:


via scripting

plexMediaServerManager = indigo.server.getPlugin("com.duncanware.plexMediaServerManager")
plexMediaServerManager.executeAction("downloadCurrentlyPlayingArt", <YOUR_DEVICE_ID>, props={"artElement":"art", "saveToFilename":"/Users/aashe/Pictures/CurrentlyPlayingArt.png", "noArtworkFilename":"/Users/aashe/Pictures/NoArtworkAvailablePlaceholder.png"})
Send Playback Command

This action allows sending certain playback commands to any Plex client... basic commands such as play, pause, stop, forward/back, etc. are supported by the Plex API and this plugin. Note, however that some clients do not support accepting commands from Plex or only support a subset of those available.