A wrapper to make it easier to connect, send and receive data to/from thingspeak, makerchannel and dweet.
Implementation for ESP8266 boards.

##Configuration File Sample

    //For this version, the zcloud will cycle through 3 networks in sequence trying to connect
    char* ssid[]     = {"network1","network2","network3"};
    char* password[] = {"pass1","pass2","pass3"};
    
    //thingspeak channel that will be used to store data
    char* thingspeakChannelId = "thingspeakChannelId";
    
    //key maker channel if you want to ifttt 
    char* keyMakerChannel = "keyMakerChannel ";
    
    //dweet id that will be used to store data
    char* dweetThing = "dweetThing";
    
    //dweet id that will be used to read data
    char* dweetThingRead = "dweetThingRead ";


## How to update dweet:
void ZCloud::updateDweet(String tsData)

    String tsData = "isMotionDetected=";
    tsData += isMotionDetected;
    tsData += "&temperature=";
    tsData += t;
    tsData += "&humidity=";
    tsData += h;
    tsData += "&millis=";
    tsData += millis();
    zcloud.updateDweet(tsData);

##How to update thingspeak:
void ZCloud::updateThingspeak(String tsData)

    String tsData = "field1=";
    tsData += isMotionDetected;
    tsData += "&field2=";
    tsData += t;
    tsData += "&field3=";
    tsData += h;
    tsData += "&field4=";
    tsData += millis();
    zcloud.updateThingspeak(tsData);


##How to update maker channel:
bool isFirstTime - will be depreacted
String event - the string for the event
float t - not being used

void ZCloud::updateMakerChannel(bool isFirstTime, String event, float t)

    zcloud.updateMakerChannel(false, "motion_started", t);     

## Read Dweet - Under construction :)
`
    void ZCloud::retrieveDweet()`