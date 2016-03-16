# Lotus Notes Processing
* Currently FreeEed supports two options for processing of Lotus databases

## 1.) Windows and Notes
* You should run under windows
* You should have installed Lotus Designer 8.5.3 (as free software)
* Add the path to Lotus Notes directory in your system path
* You should be ready to go, just process your NSF files

## 2.) External processing
* Setup your external processing application, more info you can find here: [https://github.com/markkerzner/FreeEedEx/wiki](https://github.com/markkerzner/FreeEedEx/wiki)
* Configure your FreeEed player to point to it using this property: ep_endpoint
* Now your FreeEed player, will send the NSF files to this machine, for external processing, and will return the results to you.