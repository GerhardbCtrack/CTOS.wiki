Welcome to wiki



[[NX50 Specification|<-NX50 Specification]]
<br>
These names must be unique across all CTOS based products. Before adding a setting to the NX50 project, or any derivative, the name must be checked against this list. If the setting name and abbreviation is found to be unique it must be added to this list.


= Operational settings =
{| class=wikitable border="1" cellpadding="2" cellspacing="0"
 |-
 !|Item||Name||UOM/Type||Factory Value/Default Value||Min/Max/OutOfRangeDefault||Description || Version added/removed
 |-
 |4HAR||4D Histogram Acceleromter Rate||U8||0||0/1/0||The rate at which accelerometer data is counted in the bins:<br>
 0: 5Hz accelerometer data <br>
 1: 1Hz acceleromter data
|| Added <br>NX30: Tiffany, CMonster
 |-
 |4HAX||4D Histogram Acceleromter X-axis intervals||Array: s16[24], milli-g||{-600, -500, -425, -350, -310, -275, -240, -205, -170, -135, -100, -50, 50, 100, 135, 170, 205, 240, 275, 310, 350, 425, 500, 600}||Values can be anywhere between -1000 and 1000 milli-g||These are the accelerometer values that govern the intervals into which accelerometer bin counts fall on the X axis (vehicle longitudinal axis). This list must be ordered and always 24 elements long. No zero value element allowed. Note: even though the default list is symmetrical, it will not necessarily always be symmetrical (due to the differences in acceleration and braking characteristics).|| <br>NX30: Tiffany, CMonster
 |-
 |4HAY||4D Histogram Acceleromter Y-axis intervals||Array: s16[24], milli-g||{-600, -500, -425, -350, -310, -275, -240, -205, -170, -135, -100, -50, 50, 100, 135, 170, 205, 240, 275, 310, 350, 425, 500, 600}||Values can be anywhere between -1000 and 1000 milli-g||These are the accelerometer values that govern the intervals into which accelerometer bin counts fall on the Y axis (vehicle lateral axis). This list must be ordered and always 24 elements long. No zero value element allowed. Note: this list will always be symmetrical due to this axis being used for cornering (left and right)|| <br>NX30: Tiffany, CMonster
 |-
 |4HCT||4D Histogram Cut-off Time||s32, mode/seconds||-2||-2/86399/-2||This field is used to indicate the mode of operation - which is driven by the cut-off time:<br>
 -2: Histogram recording is off<br>
 -1: Histogram recording is trip based.<br>
 0 - 86399: Time of day (seconds) the histogram will be cut (should be randomised).
|| Added <br>NX30: Tiffany, CMonster
 |-
 |4HMS||4D Histogram Minimum Speed||u8 km/h||20||0/120/20||The minimum speed at which a vehicle has to travel during histogram recording for it to be deemed interesting and thus be logged.|| Added <br>NX30: Tiffany, CMonster
 |-
 |4HMT||4D Histogram Minimum Time||u16 seconds||120||1/28800/120||Only histograms recorded for longer than this time will be logged.|| Added <br>NX30: Tiffany, CMonster
 |-
 |4HSS||4D Histogram Speed Segments||Array: s16[11], km/h||{0, 5, 25, 45, 65, 80, 95, 110, 125, 140, 160}||Values can be anywhere between 0 and the reject limit, SPDR||These are the values that govern the speed based segement sizes into which the 3D accelerometer planes fall. This list must be ordered and always 11 elements long.|| Added <br>NX30: Tiffany, CMonster
 |-
 |4HUU||4D Histogram Upload URL||String||""||Max Length 128||The URL to which the histograms will be uploaded. Uploading disabled when the URL string is empty (NULL)|| Added <br>NX30: Tiffany, CMonster
 |-
 |ACML||Alert codes Map List||Array: u16[16], alert codes||{0, 0, ....}||Values can be between 0 (no alert code mapped to that event) and the max alert code (See: [[NX50_Setting_Names#Alert Codes - ACML Setting]])||Values are the alert code mapped to that event.|| Added <br>NX30: Galore, NX55: Trompie
 |-
 |AGOU||[[Assisted GPS]] (offline) URL||String||""||Max Length 128||The URL where the Offline file can be downloaded from. <br>From NX35: This URL now also contain the filename to be downloaded||
 |-
 |AGRS||[[Assisted GPS]] (online) request string||String||"cmd=full;user=flipn@digicore.co.za;pwd=Qmukp;lat=%1$f;lon=%2$f\n"||Max Length 128||The string that is sent to the server to request the Satellite data.||
 |-
 |AGSU||[[Assisted GPS]] (online) server URL||String||"tcp://agps.u-blox.com:46434"||Max Length 128||The URL where the Assisted GPS connects to.||
 |-
 |ANxx||Authorised Number 00..04||String||||Max Length 24||Numbers that are authorised to send text SMS messages to CTOS.||
 |-
 |APFD||Area File (Preset / static) Date||u32 seconds since 01/01/1996||0||0||The date and time that the preset / static area file was created. <br>
 0: Use 0 when area file must not be used.<br>
 1: Use 1 when file date is unknown, and file MUST be downloaded from URL when lost.<br>
 x: Use the real file creation date when it is known.<br>
note: The file will be (re-)downloaded from the URL only if it's date is older than this setting.<br>
Area files with a date greater or equal to this setting will be used as it is.
|| Removed <br> NX30: Gala, NX55: Coyote
 |-
 |-
 |APFN||Area File (Preset / static) Name and URL||String||""||Max Length 128 <br> (12 in NX30: Gala, NX55: Coyote)||The name and URL of the static area file (typically used for border guard).
|| Changed to name only <br> NX30: Gala, NX55: Coyote
 |-
 |ARFD||Area File (Regular / dynamic) Date||u32 seconds since 01/01/1996||0||0||The date and time that the regular / dynamic area file was created.<br>
 See comment at APFD
|| Removed <br> NX30: Gala, NX55: Coyote
 |-
 |ASST||Attribute Switch Select Time||u32 seconds||0||0/0/0||The time from tripstart that an attribute switch change would not cause a tripend/tripstart.
|| Added<br> NX30: Ver 09, NX55: Ver 0B
 |-
 |BDAL||Bluetooth Device Address: Lysanda||String||""||Max len 13||The bluetooth address for the Lysanda device paired with this unit.||
 |-
 |BEEP||Beeper flags||u32||0x80000001||0||32 bits that enable/disable the beeper for various conditions.||
 |-
 |BMIL||Battery Monitor Internal Low Level||u32 millivolts||3500||1000/5000/3500||The voltage below which the internal battery is considered to be low.||
 |-
 |BMIT||Battery Monitor Internal Low Timeout||u32 milliseconds||3000||0||How long the internal battery voltage must remain below BMIL.||
 |-
 |BMLL||Battery Monitor Low Level||u32 millivolts||10500||1000/32000/10500||The voltage below which the vehicle battery is considered to be low.||
 |-
 |BMLT||Battery Monitor Low Timeout||u32 milliseconds||3000||0||How long the external battery voltage must remain below BMLL.||
 |-
 |BMSL||Battery Monitor Storage-mode Level||u32 milivolts||3000||0/14000/3000||The internal battery voltage below which the unit will enter storage mode to prevent roling resets.||
 |-
 |BMST||Battery Monitor Storage-mode Timeout||u16 Seconds||5||0/600/5||How long the voltage must be below BMSL before going to storage mode (seconds).||
 |-
 |BMTL||Battery Monitor Tamper Level||u32 millivolts||4000||0||The voltage below which the vehicle battery is considered to be disconnected.||
 |-
 |BMTT||Batery Monitor Tamper Timeout||u32 milliseconds||3000||0||How long the external battery voltage must remain below BMTL.||
 |-
 |BOHR||32 general purpose High Risk boolean settings||u32||||||See [[NX50 Setting Names#Boolean settings with High risk]]. <br>These are those settings that can break functionality on the mobile. The BOHR setting is usually stored in country defaults for quick recovery in case a file system error, and are not displayed on the User Interface in MaXx.|| Added<br> NX30: Ver 0E, NX55: Ver 10
 |-
 |BOOL||32 general purpose boolean settings||u32||||||See [[NX50 Setting Names#Boolean settings]].||
 |-
 |CABR||CAN Bit Rate||u16||250||0/1000/250||Bit rate of the CAN bus in kbps||Added: NX55 Trompie
 |-
 |CBIT||Client Base Identity Token||u64||0||8||The ID of the client base to which the mobile reports.||
 |-
 |CDEF||Comms Device Enabled Flags||u32||0||0/0/3||32 bits that enable/disable various comms devices. See [[#Comms Device Flags]].||
 |-
 |CFGB||Configuration Backup URL||String||"ftp://ctosbackup:ctosbackup=CB346$@ctrackCFG.com:21"||0/64/0||The URL of the repository where the backup config settings are stored to and retrieved from (usually FTP://xxx).||
 |-
 |CFGD||Configuration Date||u32 seconds since 01/01/1996||0||0||The date and time that settings were last updated. See [[CFGM - Config manager]]||
 |-
 |CFGU||Configuration URL||String||"ftp://nx50cfgu:nx50cfgu=48E0@ctrackcfg.com:21"||Max Length 64||The URL of the repository where the config settings are stored to and retrieved from (usually FTP://xxx).||
 |-
 |CILT||Check-In Lock wait Time||u16 in seconds||180||30/600/180||Max time to wait for GPS lock before sending a Check-In event (location then marked as unlocked).||
 |-
 |CIRP||Check-In Reporting Period||u16 in minutes||0||0/0/0||The periodic Check-In period. Every so often a Check-In event will be logged and sent to the base.||
 |-
 |CRCB||[[Ctrack_Compressed_Reporting_Protocol_(CCRP)|CCRP]] Client Base URL||String||""||Max Length 128||The URL where [[Ctrack_Compressed_Reporting_Protocol_(CCRP)|CCRP]] will report to||
 |-
 |CRCD||[[Ctrack_Compressed_Reporting_Protocol_(CCRP)|CCRP]] Comms Device||u8||3 (Iridium)||0/0/0||The comms device over which [[Ctrack_Compressed_Reporting_Protocol_(CCRP)|CCRP]] data will be send <br> 
  COMMS_DRIVER_SMS  = 0,
  COMMS_DRIVER_GPRS = 1,
  COMMS_DRIVER_WIFI = 2,
  COMMS_DRIVER_IRIDIUM = 3,
  COMMS_DRIVER_TETRA = 4,
 ||
 |-
 |CRRI||[[Ctrack_Compressed_Reporting_Protocol_(CCRP)|CCRP]] Recording Interval||u32 seconds||600||30/7200/600||The maximum time between [[Ctrack_Compressed_Reporting_Protocol_(CCRP)|CCRP]] records||
 |-
 |CRST||[[Ctrack_Compressed_Reporting_Protocol_(CCRP)|CCRP]] Sending Threshold||u32 seconds||100||15/512/100||The packet size where [[Ctrack_Compressed_Reporting_Protocol_(CCRP)|CCRP]] comms packets will be queued for sending||
 |-
 |DIAS||Digital Inputs Active State||u8||0||0||Indicates (low nibble), for each digital input (except panic, ign) what the active state is (0=normally open, 1=normally closed).||
 |-
 |DIF1||Digital Input 1 OFF Debounce||u16 milliseconds||2000||0||Digital input 1 OFF debounce.||
 |-
 |DIF2||Digital Input 2 OFF Debounce||u16 milliseconds||2000||0||Digital input 2 OFF debounce.||
 |-
 |DIF3||Digital Input 3 OFF Debounce||u16 milliseconds||2000||0||Digital input 3 OFF debounce.||
 |-
 |DIF4||Digital Input 4 OFF Debounce||u16 milliseconds||2000||0||Digital input 4 OFF debounce.||
 |-
 |DIF5||Digital Input 5 OFF Debounce||u16 milliseconds||2000||0||Digital input 5 OFF debounce.||
 |-
 |DIF6||Digital Input 6 OFF Debounce||u16 milliseconds||2000||0||Digital input 6 OFF debounce.||
 |-
 |DIF7||Digital Input 7 OFF Debounce||u16 milliseconds||2000||0||Digital input 7 OFF debounce.||
 |-
 |DIF8||Digital Input 8 OFF Debounce||u16 milliseconds||2000||0||Digital input 8 OFF debounce.||
 |-
 |DIMO||Digital Inputs mapping options|| u32 (bits)||0||0/0/0||Digital inputs mapping option bits: 
 bit0:  Panic input is mapped to a Digital input (and away from panic functionality) (NX12: Input1, NX30: Input3)
 bit1:  Business/ Private is mapped to a Digital input (and away from b/p functionality) (NX12: Input2)
see also [[NX50 Setting Names#EX21 settings Only]]
 ||
 |-
 |DIN1||Digital Input 1 ON Debounce||u16 milliseconds||2000||0||Digital input 1 ON debounce.||
 |-
 |DIN2||Digital Input 2 ON Debounce||u16 milliseconds||2000||0||Digital input 2 ON debounce.||
 |-
 |DIN3||Digital Input 3 ON Debounce||u16 milliseconds||2000||0||Digital input 3 ON debounce.||
 |-
 |DIN4||Digital Input 4 ON Debounce||u16 milliseconds||2000||0||Digital input 4 ON debounce.||
 |-
 |DIN5||Digital Input 5 ON Debounce||u16 milliseconds||2000||0||Digital input 5 ON debounce.||
 |-
 |DIN6||Digital Input 6 ON Debounce||u16 milliseconds||2000||0||Digital input 6 ON debounce.||
 |-
 |DIN7||Digital Input 7 ON Debounce||u16 milliseconds||2000||0||Digital input 7 ON debounce.||
 |-
 |DIN8||Digital Input 8 ON Debounce||u16 milliseconds||2000||0||Digital input 8 ON debounce.||
 |-
 |DITF||Digital Input Trip Flags||u8||0||0||Indicates, for each digital input whether it is only valid during a trip (if set) or not (if cleared).||
 |-
 |DIxx||Device Iridium||Various||||||Placeholder for Iridium device options (See below).||
 |-
 |DXxx||Device XXXX||Various||||||Placeholder for comms device options. See [[#Comms Device Settings]].||
 |-
 |DNSS||DNS Server||String||""||Max Length 16||The IP address of a DNS server to use in the absence of any network assigned DNS's.||
 |-
 |DTIO||Driver, Trailer & Immobiliser Options||u32||19||0/63/19||Various flags that control the driver, trailer and immobiliser settings. See below.||
 |-
 |DTRT||Driver tag Request Time||u32 milliseconds||30000||0||How long to ask (and beep) for the Driver tag to be presented after a trip starts, before timing out and recording a "Driver tag not presented" event.||
 |-
 |DTVS||Driver tag Validity Start Time||u32 milliseconds||15000||0||How long the driver tag remains valid after presenting a tag before the trip starts. <br>Note: This setting depends on a BOOL setting (See [[NX50 Setting Names#Boolean settings]] 0x00400000) to be set, as units which connects to a base who does not know about this setting, needs to use DTVT as always.||
 |-
 |DTVT||Driver tag Validity Time||u32 milliseconds||15000||0||How long the driver tag remains valid after a trip ends.||
 |-
 |DWAC||DBI weight accelerate||u8||10||0/255/10||DBI weight for harsh-acceleration events||
 |-
 |DWBR||DBI weight brake||u8||10||0/255/10||DBI weight for harsh-brake events||
 |-
 |DWBU||DBI weight bump||u8||10||0/255/10||DBI weight for harsh-bump events||
 |-
 |DWCO||DBI weight corner||u8||10||0/255/10||DBI weight for harsh-corner events||
 |-
 |DWOD||DBI weight odo||u8||4||0/255/4||DBI weight for added odo (driving distance)||
 |-
 |DWSP||DBI weight speed||u8||10||0/255/10||DBI weight for over-speed event||
 |-
 |ENSI||Engine Size||u16||2000||0/65535/2000||Vehicle's engine size in CC (mainly for Lysanda OBDII device)||
 |-
 |FERF||Refuelling||u16||0||0||Δ%Level[7..0], ΔTime (counts of 30 seconds)[15..8] <B>*</B>||
 |-
 |FEXU||Excussive usage||u16||0||0||Δ%Level[7..0], ΔTime (counts of 30 seconds)[15..8] <B>*</B>||
 |-
 |FFLO||Fuel flow and level options||u32||0||0||See [[#Fuel Flow and Level Options]]||
 |-
 |FLLT||Fuel low level threshold||u8||0||0||%Level Threshold to trigger fuel low level event||
 |-
 |FLSD||Fuel Level Sensor Debounce||u16||60||0/300/60||Seconds to wait before fuel monitoring starts after ignition on. Wait for sensor to settle||
 |-
 |FLTC||Fuel Level Tank Capacity||u16||60||0/1000/100||Liters. Used when fuel is measured in liters, to convert level to %||
 |-
 |FMIF||FMI Flags||u32 ||0||0/0/0||The FMI flags.
<source>
typedef union
{
  u32 AsU32;

  struct
  {
    u32 DisableImprovingBeep   :1;
    u32 DisableImprovingBanner :1;
    u32 UseNewColourScheme     :1;
    u32 HideDBILights          :1;
    u32 Spare                  :28;
  }Settings;
}FMI_FLAGS;

</source>
 |- 
 |FSES||Fuel sensor empty scale||u32 millivolts||0||0||It is the minimum scaled fuel sensor voltage (Sensor characteristic on the NX55) ||
 |-
 |FSFS||Fuel sensor full scale||u32 millivolts||0||0||It is the maximum scaled fuel sensor voltage (Sensor characteristic on the NX55)||
 |-
 |FSID||Fuel sensor ID||u16||0||0||To identifies the installed sensor. ID[7..0], Installation orientation (1 = top, 0 = bottom)[8]||
 |-
 |FSSC||Fuel sensor scalling||u32 millivolts/meter||0||0|| <math>\frac{FSFS - FSES}{Range} </math> (Sensor characteristic on the NX55)||
 |-
 |FSTH||Fuel sensor tank height||u16 centimeters||0||0||The height of the tank (Not a sensor characteristic)||
 |-
 |FTYP||Fuel type||u8 enum||0||0||Fuel type of the vehicle
 0:  UNKNOWN
 1:  PETROL
 2:  DIESEL
 3:  HYBRID_PETROL
 4:  HYBRID_DIESEL
 5:  ELECTRIC
 6:  OTHER||
 |-
 |FWVS||Freewheeling vehicle speed||u16 km/h||10||0||The speed above which freewheeling can be recorded.||
 |-
 |FWES||Freewheeling engine speed||u16 RPM||1000||0||The RPM below which freewheeling can be recorded.||
 |-
 |FWTM||Freewheeling time||u16 seconds||0||0||How long the speed must be > FWVS and RPM must be < FWES for freewheeling to occur (0 = disabled).||
 |-
 |GMLU||Google Maps Location URL||String||"Ctrack location: https://www.google.com/maps/place/%09.6f,%09.6f/@%09.6f,%09.6f,15z?hl=en"||0/144/0||The google maps URL where the last known position of the unit will be printed into. The string MUST accept 4 floating point parameters in the format "%09.6f"||Added in Trompie/Galore
 |-
 |GPSE||GPS Satellite Elevation||u16 degrees||10||0/90/10||The minimum elevation angle below which the GPS ignores sattelites.||
 |-
 |GSBM||GSM Bands Mask||u32 bitmask||0||0||This is for the SX50. The GSM bands in use is based on the type of modem hardware (if GSBM is zero). This setting can be used to override that and is a mask of bands that the modem should use. Be very careful - it can render a unit as a non-reporter if used incorreclty. See: [[SX50#SX50_GSM_bands|SX50 GSM bands]]||SX50: 01
 |-
 |GPSF||GPS Flags||u32 ||0||0/0/0||The GPS flags.
* The EasyLockDynamicPlatformUblox and StrictLockDynamicPlatformUblox platform values are used if the OverideDynamicPlatform bit is set. (Else, the default values will be used: EasyLock: Automotive, Strictlock: Portable)
* DisableHampelFilter disables the hampel filter (for speed) when set.
* DisableSpeedJumpDetection disables speed jump detection when set.
* DisablePositionalJumpDetection disables positional jump detection (longitude and latitude jumps) when set.
<source>
typedef union
{
  u32 AsU32;

  struct
  {
    u32 EasyLockDynamicPlatformUblox    :4;
    u32 StrictLockDynamicPlatformUblox  :4;
    u32 OverideDynamicPlatform          :1;
    u32 DisableHampelFilter             :1;
    u32 DisableSpeedJumpDetection       :1;
    u32 DisablePositionalJumpDetection  :1;
    u32 MinimumCNO                      :6; // Minimum CNO, range 0...63, default 15
    u32 EnableMinimumCNO                :1; // Set to TRUE to use MinimumCNO member, else default applies
    u32 DisableStaticHold               :1; // TRUE to disable the GPS's static hold functionality
    u32 DisabledGnss                    :8; // Flags to disable selected GNSS. See gpsGNSSId_t below (Only on NX35)
// Add new flags in here                :4
  }Settings;
}GPS_MODE_FLAGS;

// Do not change these. This corresponds to data from ublox datasheet.
enum
{
  UBX_DYNAMIC_PLATFORM_PORTABLE = 0,
  UBX_DYNAMIC_PLATFORM_INVALID,
  UBX_DYNAMIC_PLATFORM_STATIONARY,
  UBX_DYNAMIC_PLATFORM_PEDESTRIAN,
  UBX_DYNAMIC_PLATFORM_AUTOMOTIVE,
  UBX_DYNAMIC_PLATFORM_SEA,
  UBX_DYNAMIC_PLATFORM_AIRBORNE_1G,
  UBX_DYNAMIC_PLATFORM_AIRBORNE_2G,
  UBX_DYNAMIC_PLATFORM_AIRBORNE_4G,
  UBX_DYNAMIC_PLATFORM_MAX,               // This one is last to check validity (count of valid options)

  UBX_DYNAMIC_PLATFORM_DEFAULT_STRICT_LOCK = UBX_DYNAMIC_PLATFORM_PORTABLE,
  UBX_DYNAMIC_PLATFORM_DEFAULT_EASY_LOCK   = UBX_DYNAMIC_PLATFORM_AUTOMOTIVE,
};

// Do not change this order. This is how ublox nr their GNSS.
enum
{
  GNSS_GPS      = 0x01,   // Reserved, masked out by firmware mask
  GNSS_SBAS     = 0x02,
  GNSS_GALILEO  = 0x04,
  GNSS_BEIDOU   = 0x08,
  GNSS_IMES     = 0x10,
  GNSS_QZSS     = 0x20,   // Reserved, masked out by firmware mask (Must be enabled with GPS according to datasheet)
  GNSS_GLONASS  = 0x40,
  GNSS_SPARE    = 0x80,   // Spare bit
};

</source> 
|| Added<br> NX30: Ver 0C, NX55: Ver 0E
 |-
 |GSMB||GSM Band||u16||7||0/7/7||The band setting for the GSM modem. This is country specific, RSA uses No 5. No 7 is quad band selection, meaning all bands are scanned, but this setting prevents jamming detection from operating correctly. The number to band translation is as follows:
 0: mono-band mode 850 MHz
 1: mono-band mode 900 extended MHz (900E)
 2: mono-band mode 1800 MHz
 3: mono-band mode 1900 MHz
 4: dual-band mode 850/1900 MHz
 5: dual-band mode 900E (extended) / 1800 MHz
 6: dual-band mode 900E (extended) / 1900 MHz
 7: quad-band mode 850/900E (extended)/1800/1900 MHz
 ||
 |-
 |GSSC||GSM Service Center||String||""||0/24/0||The SMS service center to use if the SIM card has no SMSC setting.||
 |-
 |HCT1||Health Check Time 1||u32 seconds||0||0||Time of day (seconds since midnight GMT) at which to send a health check message. Since there are only 86400 seconds in a day, values above 86400 will disable health-check. However, on NX55 v10 and later the the most-significant byte is used to specify on which days the health-check should be sent. The most significant byte of HCT1 will be utilised as follows:<br>With bit 7 = 0: Bits 0-6 specifies the number of days to skip between health-checks (0 means every day, 1 means skip a day, etc.).<br>With bit 7 = 1: Bits 0-6 is a bit field representing days of the week, with bit 0 = Sunday and bit 6 = Saturday, a health-check will be sent on all the days where the bit is 1.<br>NOTE: When either skip-days or day-of-the-week is set, HCT2 is automatically disabled.||
 |-
 |HCT2||Health Check Time 2||u32 seconds||0||0||Time of day (seconds since midnight GMT) at which to send a health check message (> 86400 = disabled).||
 |-
 |HMDR||High update Mode Duration||u32 seconds||300||5/3000/300||How long to stay in High Update mode before reverting back to normal mode.||
 |-
 |HMRI||High update Mode Recording Interval||u32 seconds||300||5/7200/30||At which time intervals to record a normal position during high-update mode (0 = disabled).||
 |-
 |HMRD||High update Mode Recording Distance||u32 meters||0||0/200000/0||At which distance intervals to record a normal position during high-update mode (0 = disabled).||
 |-
 |HMPP||High update Mode Positions Per Packet||u16||2||1/10/3||How many positions to accumulate in high update mode before sending it to the base.||
 |-
 |IC2L||Inertial Crash momentum 2 detection Levels||Array: u32 x 3||{5343, 1516, 1150}||{0, 0, 0}<br>{20000, 20000, 20000}<br>{5343, 1516, 1150}||The momentum required to trigger a momentum-based crash for momentum version 2 algorithm. Structure of 3 x u32 (u32 High; u32 Medium; u32 Low)||Added SX50 v05, NX12 v07, NX30 v11, NX55 v13, NX35 v01
 |-
 |ICAS||Inertial Crash Algorithm Select||u8||0||0/3/0||
0: Use "legacy" crash detection (Force v1)<br>
1: Use "Momentum V1" crash detection<br>
2: Use "Momentum V2" crash detection. Make sure Momentum V1 settings are sent/valid since older firmware will run that algorithm when this one is chosen.<br>
3: Use Force V2 crash detection. Make sure Momentum V1 settings are sent/valid since older firmware will run that algorithm when this one is chosen.<br>
||
 |-
 |ICDH||Inertial Crash Detection Level High||u16 milli-g||6000||500 ,7000, 6000||The G-force on any axis required to trigger high crash detection - Force v1||
 |-
 |ICDL||Inertial Crash Detection Level Low||u16 milli-g||1000||500 ,7000, 1000||The G-force on any axis required to trigger low crash detection - Force v1.||
 |-
 |ICDM||Inertial Crash Detection Level Medium||u16 milli-g||3000||500 ,7000, 3000||The G-force on any axis required to trigger medium crash detection - Force v1.||
 |-
 |ICEI||Inertial Crash Enabled Inside trip||u8 bitmask||0x07||0, 0xFF, 0x07||Indicates which crash level(s) should trigger inside a trip, if any.
0x01: Low<br>
0x02: Medium<br>
0x04: High<br>
||SX50: 01
 |-
 |ICEO||Inertial Crash Enabled Outside trip||u8 bitmask||0x00||0, 0xFF, 0x00||Indicates which crash level(s) should trigger outside of a trip, if any.
0x01: Low<br>
0x02: Medium<br>
0x04: High<br>
||SX50: 01, NX12, NX30, NX55, NX35
 |-
 |ICFC||Inertial Crash Force V2 Counts||Array: u16 x 3||{3, 4, 4}||{0, 0, 0}<br>{20, 20, 20}<br>{3, 4, 4}||The minimum number of times (in a 200ms window) that the 100Hz samples must exceed the respective thresholds before a crash of the respective severity will be triggered. Structure of 3 x u16 (u16 High; u16 Medium; u16 Low)||Added SX50 v05, NX12 v07, NX30 v11, NX55 v13, NX35 v01
 |-
 |ICFL||Inertial Crash Force V2 threshold Levels||Array: u32 x 3||{5300, 2200, 1500}||{0, 0, 0}<br>{20000, 20000, 20000}<br>{5300, 2200, 1500}||The respective threshold values for Force v2 algorithm. Structure of 3 x u32 (u32 High; u32 Medium; u32 Low)||Added SX50 v05, NX12 v07, NX30 v11, NX55 v13, NX35 v01
 |-
 |ICML||Inertial Crash (Momentum-based) Detection Levels||Array: u32 x 3||{4830, 2965, 1900}||{0, 0, 0}<br>{20000, 20000, 20000}<br>{4830, 2965, 1900}||The momentum required to trigger a momentum-based crash. Structure of 3 x u32 (u32 High; u32 Medium; u32 Low) <br>'''Note: the defaults and min/max changed'''. This value should also be sent to the unit when Force V2 is selected, since older firmware will run Momentum v1 ||.
 |-
 |ICRL||Inertial Crash (Momentum-based) Rejection Levels||Array: u16 x 3||{0, 0, 0}||{0, 0, 0}<br>{2000, 2000, 2000}<br>{0, 0, 0}||G-Forces under this level are not used in the momentum-based crash calculation. Structure of 3 x u16 (u16 High; u16 Medium; u16 Low)|| Removed from SX50 v05, NX12 v07, NX30 v11, NX55 v13, NX35 v01. Do not display this on the base anymore - for ALL versions.
 |-
 |ICVM||Inertial Crash Vehicle Mass||u16 Kg||1200||10/65535/1200||The vehicle's mass to be used for momentum-based crash calculations||
 |-
 |ICW2||Inertial Crash (Momentum-based) Window Lengths set 2||Array: u16 x 3||{160, 150, 0}||{10, 10, 10}<br>{200, 200, 200}<br>{160, 150, 0}||The window period used to detect a momentum-based crash. Stucture of 3 x u16 (u16 MomentumV1; u16 MomentumV2; u16 ReservedForFutureUse)<br>
In order for older versions (with only Momentum V1) to work correctly (when MomentumV2 is enabled on a profile, Momentum V1 will be run on those units), all three values of ICWL should be set to the Momentum v1 in the ICW2 setting, and sent out to the units. || Added SX50 v05, NX12 v07, NX30 v11, NX55 v13, NX35 v01
 |-
 |ICWL||Inertial Crash (Momentum-based) Window Lengths||Array: u16 x 3||{160, 160, 160}||{10, 10, 10}<br>{200, 200, 200}<br>{160, 160, 160}||The window period used to detect a momentum-based crash. Stucture of 3 x u16 (u16 High; u16 Medium; u16 Low) <br>'''Note: the defaults and min/max changed'''. On the base this setting should not be displayed anymore, but it should still be sent to the unit - with the one value (same as ICW2[0] setting) repeated in the three fields. In fact, this value should also be sent to the unit when Force V2 is selected, since older firmware will run Momentum v1 ||.
 |-
 |IHAS||Inertial Harsh driving Acceleration Speed minimum||u16 km/h||20||0/200/20||No harsh acceleration is recorded below this speed.||
 |-
 |IHAT||Inertial Harsh driving Acceleration Threshold||u16 milli-g||500||100/1000/300||The positive G-force needed on the X-axis to trigger harsh acceleration.||.
 |-
 |IHBS||Inertial Harsh driving Brake Speed minimum||u16 km/h||20||0/200/20||The speed below which harsh braking will not be recorded.||
 |-
 |IHBT||Inertial Harsh driving Brake Threshold||u16 milli-g||500||100/1000/450||The (absolute value of the) negative G-force needed on the X-axis to trigger harsh braking.||.
 |-
 |IHCS||Inertial Harsh driving Cornering Speed minimum||u16 km/h||20||0/200/20||The speed below which harsh cornering will not be recorded.||
 |-
 |IHCT||Inertial Harsh driving Cornering Threshold||u16 milli-g||500||100/1000/500||The (absolute value of the) G-force needed on the Y-axis to trigger harsh cornering.||.
 |-
 |IHHA||Inertial Harsh driving Hyperbola for Acceleration ||float[3]: a, b, c||{0.0, 0.0, 0.0}||Default if enabled: {0.0001, 1.5, -60.0}||The parameters for the acceleration half of the hyperbolas. If 'b' is 0.0, then Tailored Harsh Events are disabled. This should be the default state for any unit (i.e. Tailored Harsh Events disabled). If enabled, the default should be as stated in the 'default' column.||Added NX30 Tiffany
 |-
 |IHHB||Inertial Harsh driving Hyperbola for Braking ||float[3]: a, b, c||{0.0, 0.0, 0.0}||Default if enabled: {0.0001, 1.9, -280.0}||The parameters for the braking half of the hyperbolas. If 'b' is 0.0, then Tailored Harsh Events are disabled. This should be the default state for any unit (i.e. Tailored Harsh Events disabled). If enabled, the default should be as stated in the 'default' column.||Added NX30 Tiffany
 |-
 |IHPS||Inertial Harsh driving bumP Speed minimum||u16 km/h||20||0/200/20||The speed below which harsh cornering will not be recorded.||
 |-
 |IHPT||Inertial Harsh driving bumP Threshold||u16 milli-g||1000||100/3000/1000||The G-force needed on the Y-axis to trigger harsh cornering.||
 |-
 |IIAT||Ignition Input Activity Time||u32 milliseconds||2000||1000/20000/2000||How long the ignition input must be ON before starting a trip.||
 |-
 |IIIT||Ignition Input Inactivity Time||u32 milliseconds||7000||1000/600000/7000||How long the ignition input must be OFF before a trip is ended.||Max changes from 20s to 600s in first SX50 release
 |-
 |IIGO||Ignition Input Gating options||u32 bitflags||0||0/0/0||Specifies which [[NX50 Setting Names#Ignition Input Gating Options|data]] (RPM, Speed, etc) is ignored while the ignition input is off.||
 |-
 |IITO||Ignition Input Timeout||u16 seconds||0||0/0/0||If ignition is the only condition keeping a trip active then it is ignored after this timeout. 0 means disabled.  Movement will start a new trip if enabled in the Start Trip conditions.||
 |-
 |IMMS||Immobiliser maximum speed||u16 km/h||5||0||The speed of the vehicle above which the immobiliser may not be activated.||
 |-
 |INFO||System Info||u8||0||0/0/0||This setting is configured by hte base and not used by CTOS. It is reported back to the base in every comms message in the PRODUCTINFO TLV.||
 |-
 |IROA||Inertial Roll-Over Angle||u8 degrees||50||40/80/50||The angle at which to trigger a roll-over/box tamper event||
 |-
 |IROI||Inertial Roll-Over Interval||float fraction of a second||0.33f||0.01/1.0/0.33||Fraction of second during which averaging for roll-over determination is done||
 |-
 |IROS||Inertial Roll-Over Speed||u8 km/h||5||0/100/5||The speed below which a box tamper is triggered, above which a roll-over is triggered||
 |-
 |ISCT||Item Source Coolant Temp||u16|| ||0/8/0||Source of engine coolant temperature data. See below||
 |-
 |ISEL||Item Source Engine Load||u16|| ||0/8/0||Source of engine load data. See below.||
 |-
 |ISTP||Item Source Throttle Position||u16|| ||0/8/0||Source of throttle position data. See below||
 |-
 |ISVD||Item Source Vehicle Distance||u16|| ||0/8/0||Source of vehicle distance (odometer) data. See below||
 |-
 |LMCF||Location Manager Crowfly correction factor||float||1.2||1/2/1.2||Crowfly-corrected distance is multiplied by this factor for more accurate correction.||
 |-
 |LMCL||Location Manager Crowfly maximum limit||u16 meters||5000||0/50000/5000||Crowfly corrected distance above this value (and between trips) are discarded.||
 |-
 |LMRP||Location Manager Roadtrack Profile||u16||0||0||The profile number that determines the road-track parameters.||
 |-
 |MBIT||MasterBase Identity Token||u64||0||8||The ID of the masterbase from which the mobile will accept incoming comms.||
 |-
 |MCCG||Modem Config Commands GSM||String||""||Max length 256||AT commands for the modem, in addition to those in the firmware. See [[NX50 Setting Names#GSM Modem Config Commands]]||
 |-
 |MCHC||Message Cost - Health Check||u16 cents||100||0/0/0||Maximum allowable cost to send a health check message.||
 |-
 |MCHD||Message Cost - Histogram Data||u16 cents||100||0/0/0||Maximum allowable cost to send a daily histogram message.|| Removed: <br>NX30 Tiffany
 |-
 |MCQS||Message Cost - Quick-Stats Data||u16 cents||100||0/0/0||Maximum allowable cost to send a quick-stats message.||
 |-
 |MCSD||Message Cost - Summary Data||u16 cents||100||0/0/0||Maximum allowable cost to send trip summary messages.||
 |-
 |MCTD||Message Cost - Tacho Data||u16 cents||100||0/0/0||Maximum allowable cost to send tacho data.||
 |-
 |MCVD||Message Cost - Verbose Data||u16 cents||100||0/0/0||Maximum allowable cost to send verbose text messages.||
 |-
 |MSIT||Movement Sensor Illegal activity Time||u16 seconds||300||1/3600/300||How many seconds of movement is required outside a trip to trigger illegal movement.||
 |-
 |MSTD||Movement Sensor Trip Duration||u16 seconds||180||10/3600/180||Minimum duration for a trip that has movement, speed or rpm, but no ign.||
 |-
 |MSTE||Movement Sensor Threshold End||u16||800||200/10000/800||Accumulated G-force below which to set movement active.||
 |-
 |MSTS||Movement Sensor Threshold Start||u16||1440||200/10000/1440||Accumulated G-force above which to set movement inactive.||
 |-
 |NMRI||Normal Mode Recording Interval||u32 seconds||300||5/7200/300||At which time intervals to record a normal position during normal mode (0 = disabled).||
 |-
 |NMRD||Normal Mode Recording Distance||u32 meters||0||0/200000/0||At which distance intervals to record a normal position during normal mode (0 = disabled).||
 |-
 |NMPP||Normal Mode Positions Per Packet||u16||26||1/50/21||How many positions to accumulate in normal mode before sending it to the base.||
 |-
 |OBDE||OBD Enable||u8||0||0/1/0||Set to 1 to enable OBD bus on SX50||Added SX50 v08 (Hirsitus)
 |-
 |ORAD||Orientation Accelerometer based discernible Deceleration||u16 milli-g||50||4/400/50||Level above which the vehicle is deemed to be decelerating enough for use in the alignment algorithm (based on accelerometer data)||Added <br> NX30: Solitaire, NX55: Coyote<br> Removed: NX30 Tiffany, CMonster
 |-
 |ORDA||Orientation gps based Discernible Acceleration||u16 cm/s per second||88||4/400/88||Level above which the vehicle is deemed to be accelerating (based on GPS data)||Added <br> NX30: Solitaire, NX55: Coyote
 |-
 |ORDD||Orientation gps based Discernible Deceleration||u16 cm/s per second||120||4/400/120||Level above which the vehicle is deemed to be decelerating (based on GPS data)||Added <br> NX30: Solitaire, NX55: Coyote<br> Removed: NX30 Tiffany, CMonster
 |-
 |ORHW||Orientation HPA speed bin Weights||array:<br>float lower<br>float middle<br>float upper||0.4<br>0.8<br>1.0||size: 12||Weights applied to the HPA accumulated accelerometer values per speed bin (faster travelling = better values)||Added <br> NX30: Solitaire, NX55: Coyote
 |-
 |ORKQ||Orientation Kalman filter Q parameter||float||0.000177f||0.0/1.0/0.000177||Kalman filter's Q parameter ||
 |-
 |ORKR||Orientation Kalman filter R parameter||float||0.1||0.0/1.0/0.1||Kalman filter's R parameter ||
 |-
 |ORKS||Orientation Kalman Settling time||u8 seconds||1||0/60/1<br>SX50: 0/60/3||Time that the Kalman filter will take to settle before filtered data will be accepted<br>Time that the Low pass filter will take to settle before filtered data will be accepted||
 |-
 |ORLT||Orientation Level Travel angle||float - degrees per second||1.5||0.01/50.0/1.5||Up/down travel angle outside of this (+- range) will be deemed not level travel||Added <br> NX30: Solitaire, NX55: Coyote
 |-
 |ORMP||Orientation Max PDOP||u8||4||1/50/4||GPS values while the truncated PDOP value is above to this setting will not be used in orientation calculation||Added <br> NX30: Solitaire, NX55: Coyote
 |-
 |ORMS||Orientation Min Satellites||u8||5||0/8/5||GPS values while the number of stats is below this setting will not be used in orientation calculation||Added <br> NX30: Solitaire, NX55: Coyote
 |-
 |ORMV||Orientation Min Speed||u16 cm/s||400||0/2000/400||GPS values while the speed is below this setting will not be used in orientation calculation||Added <br> NX30: Solitaire, NX55: Coyote
 |-
 |ORRP||Orientation Required Progress||array:<br>u16 HPA accumulation time<br>u16 VPA accumulation time||20<br>10||Size: 4||HPA and VPA accumulated accelerometer time (in seconds) required before orientation based events will get logged||Added <br> NX30: Solitaire, NX55: Coyote
 |-
 |ORSA||Orientation Straight Angle||float - degrees per second||1.0||0.1/10.0/1.0||Left/right (COG) travel angle outside of this (+- range) will be deemed not straight travel||Added <br> NX30: Solitaire, NX55: Coyote
 |-
 |ORVA||Orientation VPA Adequacy||u16||5||0/15/5||Number of bins filled before events will be triggered||Removed <br> NX30: Solitaire, NX55: Coyote
 |-
 |ORZA||Orientation fixed Z axis||u8||0||0/4/0||For fixes axis installations, which way the Z-axis faces. See [[#Fixed_Orientation_Installation]]||
 |-
 |PDDF||Peripheral disable flags||u32||0||0/0/0||Each flag represents a peripheral with 0=Enabled and 1=Disabled<br>Bit 0: Multi-tag<Br>Bit 1: IAP<br>Bit 2: Trailer application<br>Bit 3: FMI (Garmin)<br>Bit 4: RF application<br>Bit 5: DBI||Added NX55: CMonster
 |-
 |PGPS||PowerSave - GPS Off Time||u32 seconds||(2  * 60 * 60)||0/86400/7200||How long after a trip ends to turn the GPS off.||
 |-
 |PGOF||PowerSave - GSM Off Time||u32 seconds||(24 * 60 * 60)||180/86400/7200 - still allow a value of zero to keep it on indefinitely||How long after a trip ends to turn the GSM modem off. ||
 |-
 |PGON||PowerSave - GSM On Time||u32 seconds||(4 * 60 * 60)||0/86400/14400|| ||
 |-
 |PLST||PowerSave - Light Sleep Time||u32 seconds||0||0/0/0|| When sleep-mode is activeated, this is the period that will be spent in light-sleep mode. If sleep-time is less than light-sleep time then sleep-time will end light-sleep mode. If sleep-time is more than light-sleep time, then the unit will change from light-sleep mode to deep-sleep mode when this period ends.|| Added<br>NX55 - LuckyLuke (V.10)<br>NX30 - To be confirmed (>V.0C)
 |-
 |PRUN||PowerSave - Min run-time||u32 seconds|| 0 ||0/86400/0||The minimum time that the unit should run before it is possible to enter sleep mode. If set to 0 then sleep mode is disabled. ||
 |-
 |PSET||PowerSave - End Time||u32 seconds||0||0/86400/0||Seconds since midnight GMT. Power save mode only allowed between PSST and PSET. If PSST == PSET then power save is allowed at any time ||Added:<br>NX30 - V06<br>NX55 - V08
 |-
 |PSLP||PowerSave - Max sleep duration||u32 seconds||0||0/86400/7200||How long (maximum) should a sleep session last. If set to 0 then the unit sleeps until woken by other events (movement, health check time, etc). ||
 |-
 |PSST||PowerSave - Start Time||u32 seconds||0||0/86400/0||Seconds since midnight GMT. Power save mode only allowed between PSST and PSET. If PSST == PSET then power save is allowed at any time ||Added:<br>NX30 - V06<br>NX55 - V08
 |-
 |PWAB||PowerSave - Wait After Block||u16 seconds||60||0/3600/60||The time to wait after the trip ends before going to sleep. ||
 |-
 |QSCP||Quick-Stats Collection Period||u16 minutes||0||0/65535/0||The duration over which quick-stats data is collected (per message).||
 |-
 |RGAH||RPM Greenband Auxiliary High||u16||2500||0/15000/1500||The upper auxiliary limit of the greenband drivingrange. ||
 |-
 |RGAL||RPM Greenband Auxiliary Low||u16||1500||0/15000/500||The lower auxiliary limit of the greenband drivingrange. ||
 |-
 |RPMA||RPM Auxiliary limit||u16||4000||0/15000/5000||The limit to measure against for OverRPM events while the auxiliary input is active. ||
 |-
 |RPMC||RPM calibration factor||u16||333||0/10000/333||The number of pulses obtained from the RPM sensor at a constant 1000RPM over a 10 second period. ||
 |-
 |RPME||RPM End Period||u16 seconds||0||0/0/0||How long the overrev condition must be absent before the overrev status is cleared.||
 |-
 |RPMG||RPM Grace Period||u16 seconds||0||0/0/0||How long the overrev condition must be present before the overrev status is triggered.||
 |-
 |RPMH||RPM greenband high||u16||2500||0/15000/1500||The upper limit of the greenband drivingrange. ||
 |-
 |RPMI||RPM Repeat Interval||u16 seconds||0||0/0/0||How often to record interval events while the overrev status is active.||
 |-
 |RPML||RPM greenband low||u16||1500||0/15000/500||The lower limit of the greenband driving range. ||
 |-
 |RPMM||RPM Max limit||u16||3500||0/15000/4500||The limit to measure against for OverRPM events while the auxiliary input is inactive. ||
 |-
 |RPMR||RPM reject limit||u16||7500||0/15000/7500||The ceiling limit for measured RPM. ||
 |-
 |RPMS||RPM source||u16||0||0/8/0||The source of the RPM signal. See below. ||
 |-
 |RPMW||RPM Warning Limit||u16||3300||0/15000/4400||The RPM value at which a warning beep is sounded. 0 to disable. ||
 |-
 |RSBU||Rolling Speed Buffers auto-upload Url||String||""||Max 128 characters||The URL where the speed buffers must be auto-uploaded. Use blank string to disable auto-uploading. NOTE: The path on the FTP server must exit! ||
 |-
 |SAUU||Snapshot auto-upload Url||String||""||Max 128 characters||The URL where the snapshot records must be auto-uploaded. Use together with the AU flag on events. A snapshot buffer MUST also be assigned to the event in question. NOTE: The path on the FTP server must exit! ||Added to GALORE & TROMPIE
 |-
 |SMFD||Smile File Date||u32 seconds since 01/01/1996||0||0||The date and time that the smile file was created.<br> 
 See comment at APFD 
|| Removed <br> NX55: Coyote
 |-
 |SMFN||Smile File Name and URL||String||""||Max Length 128||The name and URL of the smile file.
|| Removed <br> NX55: Coyote
 |-
 |SPAC||Analog Speed calibration||u16 a/d steps||0||0/4096/0||The calibrated A2D count of the lower voltage value.||
 |-
 |SPAV||Analog Speed Values||array:<br>Lower V<br>Lower spd<br>Upper V<br>Upper spd||5,0,15,25||Size:4||The voltage vs speed values (2 points on the graph)||
 |-
 |SPDA||Speed Auxliary limit||u16 km/h||130||0/1000/130||The limit to measure against for OverSpeed events while the auxiliary input is active.||
 |-
 |SPDC||Speed calibration factor||u16||464||0/5000/464||The number of pulses obtained from the speed sensor over a distance of 100 meters (if SPDS is set to ''sensor'').||
 |-
 |SPDE||Speed End Period||u16 seconds||0||0/0/0||How long the overspeed condition must be absent before the overspeed status is cleared.||
 |-
 |SPDG||Speed Grace Period||u16 seconds||0||0/0/0||How long the overspeed condition must be present before the overspeed status is triggered.||
 |-
 |SPDI||Speed Repeat Interval||u16 seconds||0||0/0/0||How often to record interval events while the overspeed status is active.||
 |-
 |SPDM||Speed Max limit||u16 km/h||120||0/1000/120||The limit to measure against for OverSpeed events while the auxiliary input is inactive.||
 |-
 |SPDR||Speed reject limit||u16 km/h||180||0/1000/180||The ceiling limit for measured speed.||
 |-
 |SPDW||Speed Warning Limit||u16 km/h||118||0||The speed value at which a warning beep is sounded. 0 to disable.||
 |-
 |SPDS||Speed source||u16||0||0/8/0||The source of the speed signal. See below.||
 |-
 |STCT||Speed Track Change Threshold||u8 percentage||15||5/25/15||The speed change threshold (in percentage) above which positions will be logged. I.e. to log a position with current speed, the current speed must be different by at least this percentage of the previous speed.<br>Suggested text on settings field on the base:  Speed change required to track ||  Added NX30 Tiffany, CMonster
 |-
 |STDB||Speed Track Dead Band||u16 km/h||20||0/60/20||The dead band threshold for Speed Track. Most speed values under this threshold will be ignored for the purpose of Speed Track||  Added NX30 Tiffany, CMonster
 |-
 |STSW||Speed Track Scan Window width||u8 seconds||0||0/20/0||The scan width used to scan for maneuvers driving Speed Track functionality. If set to 0, speed track is disabled. If speed track is enabled, the default should be 9|| Added NX30 Tiffany, CMonster
 |-
 |STST||Speed Track Static Time||u16 seconds||30||0/1800/30||The time that the vehicle needs to have zero speed before a position will be logged on first non-zero speed value. I.e. a position will always be logged when the speed reaches zero (decelerating), but, the vehicle has to be stationary/zero speed for at least this time before (zero) position will be logged at the start of movement again.<br>Suggested text on settings field on the base: Stationary time before tracking start of movement || Added NX30 Tiffany, CMonster
 |-
 |TACI||Tachograph Recording Interval||u16 - steps of 250mS||40||1/2400/40||The interval at which to record tacho data, in steps of 250mS||
 |-
 |TDDF||Telemetry Disable Flags||u32||0||0/255/0||Disable logging of specified telemetry record. 0 Enabled, 1 Diabled<br>bit 0 - Speed<br>bit 1 - RPM<br>bit 2 - Acceleromerer<br>bit 3 - Location<br>bit 4 - Events<br>bit 5 - Disable acks||Added NX30 Telemetry branch
 |- 
 |TDLF||Telemetry Frequencies||Array {Version, Location, Speed RPM, Accelerometer}||{1, 10, 10, 10, 128}||All values are u8's||The recording frequency of each record. Note, the first value is the version. Location speed amd rpm is in 0.1Hz steps, a value of 10 means data will be logged at 1Hz. The minimum value is 1 (0.1Hz) and maximum value must be 40 (4Hz). The acceleromter have four frequencies, 1Hz, 5Hz, 25Hz and 100Hz, the 1Hz - 5Hz can be smoothed or averaged. The 25Hz and 100Hz can only be average. The MSB set specifies that average values will be used. The lower two bits specifies the frequency 0 for 1Hz, 1 for 5Hz ...||Added NX30 Telemetry branch
 |-
 |TDLU||Telemetry URL||String||""||max 128||Telemetry URL, a zero string disable data from being logged||Added NX30 Telemetry branch
 |-
 |TRSF||Trip Recording Start Flags||u16||(IGNITION,MOVEMENT,RPM)||0||The conditions that start a trip (See [[#Trip Recording Flags|Trip Recording Flags]]).||
 |-
 |TREF||Trip Recording End Flags||u16||(IGNITION,RPM,SPEED,MOVEMENT)||0||The conditions that end a trip (See [[#Trip Recording Flags|Trip Recording Flags]]).||
 |-
 |U0BR||Uart 0 Aux Baud Rate||u32||57600||4800/115200/57600||The baud rate used by auxiliry devices on Uart 0.||
 |-
 |UVCC||User Visible Call Center||String||"0860CTRACK"||0/24/0||The call center number displayed to users in a Watch message sent to their phones.||
 |-
 |UVBN||User Visible Brand Name||String||"Ctrack"||0/25/0||The brand name displayed in the watch message that is sent to user's cell phones.||
 |-
 |UVPN||User Visible Public Name||String||"Ctrackxxxx" where xx.. is serial number of unit||0/25/0||The public name used to advertise itself to other interested parties. eg. bluetooth||
 |-
 |UVTZ||User Visible Time Zone||s32||0||-43200/50400/0||The time zone in seconds, ranging from -12...+14 hours, used to calculate local time where time is communicated to a user in text messages (watch/arm/gmt messages). All other time calculations are based on GMT, only user-visible SMS's as adjusted to local time.||Added <br>NX30: Mary Ann, NX55: Oompie
 |-
 |VCAT||Vehicle category||u16||1||0/110/1||The category of the vehicle. This is checked against allowed categories in the Driver ID key before the vehicle is allowed to start. Range from 1 to 110.||
 |-
 |VCMT||Voice Call Maximum Time||u32||480||0/0/0||Sets the maximum call duration for a voice call to be active in seconds (0 = indefinite).||
 |-
 |VCPN||Voice Call Phone Number||String||""||Max Length 24||Phone number to voice dial when the Call Input activates. If empty, no call will be made.||
 |-
 |VJOB||Vehicle information - Jobcard No||String||""||0/32/0||Generic text field that is sent to the base during the registration process.||
 |-
 |VPRO||Vehicle information - Profile No||TBD||0||0|| ||
 |-
 |WAID||WiFi access point - SSID||String||""||0/32/0||The SSID string that identifies the WiFi access point (hotspot). A blank string will be overwritten on the unit by the firmware default of "CTOS <serial number">.||NX35 Diepgezet
 |-
 |WAPW||WiFi access point - password||String||"Ctrackwifi"||8/64/0||The password string for the WiFi access point (hotspot).||NX35 Diepgezet
 |-
 |XIVS||Excessive Idling vehicle speed||u16 km/h||20||0||The speed above which excessive idling should not be monitored (o = disabled). ||
 |-
 |XIES||Excessive Idling engine speed||u16 RPM||1000||0||The RPM below which the vehicle considered to be idling.||
 |-
 |XITM||Excessive Idling time||u16 seconds||250||0||The maximum time the vehicle is allowed to idle before excessive idling is recorded (0 = disabled)||
 |-
 |}
<B>Note: * The maximum counts are 120</B>

= NX35 settings Only =
{| class=wikitable border="1" cellpadding="2" cellspacing="0"
 |-
 !|Item||Name||UOM/Type||Factory Value/Default Value||Min/Max/OutOfRangeDefault||Description || Version added/removed
 |-
 |SPCA||Serial port channel assignment||Array Variable||See the default in [[UART_Manager#Setting_description|Setting Desciption]]||Values are dependent on the input enum||Serial port assignment per port [[UART_Manager#Setting_description|Setting Desciption]]||
 |-
 |PICA||Pulse Input assignment||Array: u16[3] Input channels||{PULSE_INPUT_CHANNEL_NX, PULSE_INPUT_CHANNEL_NX, PULSE_INPUT_CHANNEL_NX}||Values are dependent on the input enum||What channel should the pulse input be read from [[NX50_Setting_Names#Pulse_input_channels|Pulse Input Channels]]||
 |-
 |}

= EX21 settings Only =
{| class=wikitable border="1" cellpadding="2" cellspacing="0"
 |-
 !|Item||Name||UOM/Type||Factory Value/Default Value||Min/Max/OutOfRangeDefault||Description || Version added/removed
 |-
 |DIMO||Digital Input Mapping||u32(bits)||0||0/0/0||DIMO works together with 0x00100000 - Enable trip-attribute (business-private) switch in [[#Boolean settings]]<br>
DIMO bit 0 - controls the Panic source<br>
DIMO bit 0 = 0: use Digital Input 1 as Panic<br>
DIMO bit 1 = 0: use Remote B/P on analog input (Input 1 can then be used as generic input)<br>
(NOTE: when panic comes from Analog Input, an open line will continuously trigger Panic)<br>

DIMO bit 1 - controls B/P (Trip Attribute)<br>
B/P has 2 sources i.e. Input 3 or Remote B/P switch (connected to Analog Input)<br>
To Enable B/P set BOOL bit 0x00100000 (In MaXx it is done by enabling "Switch Installled" on Attribute screen)<br>
Then control the source of input by changing DIMO (on MaXx Digital I/O screen)<br>
DIMO bit 1 = 0: use Digital Input 3<br>
DIMO bit 1 = 1: use Remote B/P on analog input (Input 3 can then be used as generic input)<br>
 |-
 |}

= CORP mode settings =
{| class=wikitable border="1" cellpadding="2" cellspacing="0"
 |-
 !|Item||Name||UOM/Type||Factory Value/Default Value||Max Length||Description
 |-
 |CMCB||CORP Mode Client Base||String||""||128 characters||The URL of the base to report to in CORP mode. 
 |-
 |CMEK||CORP Mode Encryption Key||String||""||16 characters||If encryption is to be used for CORP comms then this specifies the encryption key and must be 16 characters. If this is empty then no encryption is used.
 |-
 |}
<B>NOTE:</B> Even though in CORP mode the unit does not report to a Ctrack base, a client base for any comms device must also be specified, being either DGCB, DFCB, DRCB or DECB. This is because the APN or SSID portion of the URL is extracted form the normal DxCB setting, while the IP/Domain and Port it extracted from the CMCB setting.<br>
<B>Thus, when creating country defaults for CORP the URL in the CMCB setting must be duplicated in the DGCB, DRCB, DFCB or DECB setting.</B>

= FTP url's =
General format:
ftp://[user[:password]@]host[:port][/][homedir][/][file][;type=x]<br>

Notes:
*The "type=x" is accepted but ignored as we only use binary transfers.<br>
*The "/" before the homedir is NOT part of the homedir! It is a separator between the host[:port] and the homedir itself. Note that to specify a root directory (which is the norm) the homdir component must be prefixed by an URL-style escaped slash (%2F) and NOT by a slash itself. Within the homedir the slash may be used to separate paths, but the first one must start with %2F. The link below explains it all.<br>
*All string parameters must have enough space for at least 64 characters + null<br>
*Domain storage must have enough space for 128 characters + null<br>
*The username and password must be escaped URL style (using %xx where xx is 00..FF) where it contains characters ':', '@', <SPACE> and '/'

See [[http://ftp.ics.uci.edu/pub/ietf/uri/draft-casey-url-ftp-00.txt]] for a
description of FTP url formats.<br>

= Speed Source (SPDS) options =
Note: Speed can not be disabled<br>
0 - GPS<br>
1 - Sensor<br>
2 - J1939 CAN<br>
3 - OBDII<br>
4 - Lysanda<br>
5 - SMILE<br>
6 - Applets<br>
7 - Analog (Linear) <br>
8 - NXP Coprocessor (Beijer CAN)<br>

= RPM Source (RPMS) options =
Items marked as RFU (Reserved for Future Use) are placeholders and are not currently implemented.<br>
0 - None (RPM Disabled)<br>
1 - Sensor<br>
2 - J1939 CAN<br>
3 - OBDII<br>
4 - Lysanda<br>
5 - SMILE<br>
6 - Applets<br>
7 - Analog (Linear, RFU)<br>
8 - NXP Coprocessor (Beijer CAN)<br>

= ISCT, ISEL, ISTP, ISVD Source options =
Item Source XX<br>
Items marked as RFU (Reserved for Future Use) are placeholders and are not currently implemented.<br>
0 - Legacy (default legacy method of obtaining the data, e.g. odo calculated from speed)<br>
1 - Sensor (RFU)<br>
2 - J1939 CAN<br>
3 - OBDII (RFU)<br>
4 - Unused<br>
5 - SMILE (RFU)<br>
6 - Applets (RFU)<br>
7 - Analog (Linear, RFU)<br>
8 - NXP Coprocessor (Beijer CAN)<br>
These source options can be overridden by a SMILE script.<br>
In the case of ISVD (Vehicle Distance) this setting is treated as "Legacy" for ALL options except No 8(NXP coprocessor).<br>
= Fixed Orientation Installation =
Provision is made to install the device in a fixed preset orientation. The unit is then told of this fixed orientation by way of the ORZA setting. The orientation must always be equal to, opposite to, or perpendicular to gravity's vector. In such an installation, orientation is not a learned process (no orientation algorithm/process is performed) and the fixed orientation values are based on the indicated direction of the Z axis. The standard Z axis is assumed to be the side of the unit where the harness enters. So for a regular fixed orientation the harness will protrude downwards. <br>
<br>
These are the options:<br>
0 - Auto/None. There is no fixed Z axis and the unit will use normal orientation algorythms and processes to determine unit orientation.<br>
1 - Forward. The unit is installed such that the wiring harness points to the front of the vehicle.<br>
2 - Rearward. The unit is installed such that the wiring harness points to the rear of the vehicle.<br>
3 - Left. The unit is installed such that the wiring harness points to the left of the vehicle.<br>
4 - Right. The unit is installed such that the wiring harness points to the right of the vehicle.<br>
<br>

= Boolean settings =
By default 'Disable OBD' should be on.
<br>
0x00000001 - Enable Intrinsic Safety Mode<br>
0x00000002 - Inhibit sending of Summary data<br>
0x00000004 - Inhibit sending of Tacho data<br>
0x00000008 - Enable Navigation output (GPS emulation mode: NMEA streaming)<br>
0x00000010 - Enable Voice polling<br>
0x00000020 - Enable Peripheral Broadcast Messages<br>
0x00000040 - Disable Panic Input<br>
0x00000080 - Enable Fatigue Mode<br>
0x00000100 - Enable 1 Hz PVT. (Set to ensure that there is no possibility of loss of data integrity when running smile)<br>
0x00000200 - When set, disable Input2 for voice functionality. Input2 can then be used as a general IO.<br>
0x00000400 - Hibernate Mode. Used to 'force' sleep, and Logging only mode when EXT power is not present.<br>
0x00000800 - Force Console Login. If set then user login is required for all levels of console commands.<br>
0x00001000 - Prevent SMS roaming.<br>
0x00002000 - Speed track: do NOT log a position packet when the speed changes state from valid to invalid or vice versa. Added: Tiffany, CMonster<br>
0x00004000 - Prevent GPRS roaming.<br>
0x00008000 - Prevent using CAN (VDHR) odo.<br>
0x00010000 - Prevent sleep mode when external power is connected.<br>
0x00020000 - Set preferred radio-access-technology (+URAT) to UMTS (for LISA modem units in Australia or other 3G dominant countries).<br>
0x00040000 - Disable CCRP Catchup<br>
0x00080000 - Enable Delayed Timestamp Correction (hold back events with an invalid time, until a time update occurs)<br>
0x00100000 - Enable trip-attribute (business-private) switch (NX35)<br>
0x00200000 - Health-Check-Only mode<br>
0x00400000 - Use DTVS Setting (For pre-trip did validity timer)<br>
0x00800000 - Allow sending of Notifications when CCRP mode is active<br>
0x01000000 - Health-Check-Only mode when external power is NOT connnected<br>
0x02000000 - Inverted IGN (0V - IGN On, 12V - IGN Off)<br>
0x04000000 - Enable Engine Run (ERS status) to be checked as well when determining excessive idling (ERS status must be active to detect excessive idling)<br>
0x08000000 - Disable voice calls during a trip.<br>

= Boolean settings with High risk =
These are those settings that can break functionality on the mobile. The BOHR setting is usually stored in country defaults for quick recovery in case a file system error, and are not displayed on the User Interface in MaXx. <br><br>
0x00000001 - Enable ignitionless driver immobilisation. (Installation implication)<br>
0x00000002 -

= Alert Codes - ACML Setting =

Events 192 - 207 are reserved for Alert code events.<br>
Any alert code in the list, can be mapped to any of these events.<br>
The ACML setting (Array of 16 codes (u16)) maps an alert code to an event. The first member in the array is for event 192, the 2nd is for event 193 ...<br>
*Note, to have nothing mapped to an event, set the code to 0 (NO Alert Code)
*Note, The event descriptors (Flags (such as SI, FE, RE, HU), Cost, Priority etc) of these events, must be setup in the EVENTS section of the config file.

Here is the list of the current Alert codes that are mappable to events:
<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Code|Description
0|Event not used (No Alert Code)
1|Lysanda disconnect
2|OBD Protocol not discovered
3|Trip Startup (pulsed)
4|Fuel sensor not responding

</tab>

= Beeper Settings =
Note: Beeper options related to recordable events are controlled by the Event Descriptor flags.<br>
0x00000001 - Driver ID<br>
0x00000002 - Log (for testing purposes. Beep when a position is logged)<br>
0x00000004 - Send (for testing purposes. Beep when event/summary/tacho is sent to base)<br>
0x00000008 - Mark (for testing purposes. Beep when base ackbnowledges reception of events/summary/tacho)<br>
0x00000010 - Alignment accumulation<br>
0x00000020 - Voice calls<br>

0x80000000 - Reset (for testing purposes. Beep after a reset/wake)

= Driver, Trailer & Immobiliser Options (DTIO) =
0x0001 - Enforced (driver is asked to present his key)<br>
0x0002 - Allowed (driver is allowed to present his key but not asked<br>
0x0004 - Allow only encrypted keys (Dallas family code 08)<br>
0x0008 - Enable trailer ID's<br>
0x0010 - Enable Immobiliser<br>
0x0020 - Send Always (Even when same tag is presented)<br>
0x0040 - Disable visual LED feedback on RF reader<br>
0x0080 - Enable time slot checking on encrypted driver keys (Only on NX35)

= Trip Recording Flags =
Note:<br>
* For Trip Start - the presence of any of the conditions below<br>
* For Trip End - the absence of ALL of the enabled conditions below<br>
<br>
0x0001 - Ignition input<br>
0x0002 - RPM<br>
0x0004 - Speed<br>
0x0008 - Movement<br>
0x0010 - Driver ID Key (only for trip end)<br>
0x0020 - Trip Attribute Change (only for end of trip)<br>

The trip start is a special case in that the trip flags meaning is duplicated in the upper byte of the 16-bit setting. The bits in the lower byte indicates which condition may start a trip. The bits in the upper byte indicates which conditions must all be present to start a trip. As an example, if a trip must be started when either the Ignition is on, or both Speed and RPM are present then the lower byte will have the Ignition bit set while the upper byte will have both the Speed and RPM bits set.<br>
<br>
The Driver ID cannot be used to start a trip. It can only be used to end a trip. So if a new driver ID is presented during a trip then the current trip will be terminated, and (due to the continued presence of the trip flags) a new trip automatically started.
= Ignition Input Gating Options =
Specifies which inputs, if any, are ignored while the ignition input is off. This is used to help prevent electrically noisy inputs from generating false rpm/speed values after the ignition has been turned off.<br>
0x0001 - RPM<br>
0x0002 - Speed (Only sensor/CAN/OBDII. GPS speed is never ignored)<br>
0x0004 - Attribute Switch<br>

= GSM Modem Config Commands =

The MCCG setting contains AT commands destined for the GSM modem. These commands will be applied when the modem starts up and whenever the command changes.

<b>Command list</b>:<br>
Config contains a list of <command><delimiter> pairs. <delimiter> for the last
command in the list is optional, and the command is treated as a standard
command (i.e. a response of OK is expected from the modem).
Total command list (including commands and delimiters) length is limited to 256 characters.

<b>Command</b>:<br>
The <command> is a string specifying the command that will be issued to the
modem. If the command contains the two consecutive \c characters (delimiter)
they need to be escaped otherwise they will be interpreted as a delimiter.
Escape them by adding another \. I.e. \\c. No other characters require escaping.
The maximum length of any single AT command (excluding delimiter) is 128 characters.

<b>Delimiter</b>:<br>
The delimiter is in the form \c with optional numeric characters following it
immediately. The numeric characters identify the type of delimiter:
    \c   Standard delimiter. The command is expected to return an OK from the modem
    \c0  Same as \c
    \c1  Indicates that no response is required from the modem.

Any other delimiter type number higher than 1 will casue the command to be
treated as a standard command.

No space is required between the <command> and the <delimiter> or between the
<delimiter> and the next <command>. If the command starts with a numeric number,
then there must be a space following the preceding delimiter so that the delimiter
and subsequent command can be distinguished from one another.

Examples:

  AT+CCID\cAT+CIMI\c0AT+CCID\c1AT+CCID\c2AT+CCID\c0
  will be interpreted as:
   AT+CCID - standard
   AT+CIMI - standard
   AT+CCID - no response required
   AT+CCID - standard
   AT+CCID - standard

  AT+CCID\c323232323232 5AT+CIMI\c0AT+COMMAND\\cWITHSLASHC\c1AT+CIMI\c2AT+CCID
  will be interpreted as:
   AT+CCID  - standard
   5AT+CIMI - standard
   AT+COMMAND\cWITHSLASHC - no response required
   AT+CIMI - standard
   AT+CCID - standard

Note: as for any string type config command, this one is also subject to
escaping when the config value is received. Therefore any \ or , characters
that form part of the command need to be escaped with a \ in order for the
desired command to be formatted as required for this functionality.
See: http://dctwiki/wiki/Configuration_Settings_Definitions#Config_file_format

Examples:

  Config string of:          AT+CCID\\cAT+CIMI\\c1AT+CCID
  Results in config setting: AT+CCID\cAT+CIMI\c1AT+CCID

  Config value of:           AT+CCID\\c323232323232 5AT+CIMI\\c0AT+COMMAND\\\\cWITHSLASHC\\c2AT+CCID
  Results in config setting: AT+CCID\c323232323232 5AT+CIMI\c0AT+COMMAND\\cWITHSLASHC\c2AT+CCID

= CTOS_Event_Descriptors = 
The Event Descriptors are explained in [[CTOS_Event_Descriptors]]

= Comms Device Settings =
== Overview ==
This table shows the settings supported by each comms device. Each setting is described in detail further down the page.
<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Item|GPRS|SMS|IRIDIUM|WIFI|TETRA|Description
xxAC|Y   |Y  |Y      |Y   |Y    |Allowed Classes
xxBF|Y   |Y  |Y      |Y   |Y    |Behaviour Flags
xxCB|Y   |Y  |       |Y   |Y    |Client Base URL
xxDC|Y   |Y  |Y      |Y   |Y    |Data Cost
xxHT|Y   |Y  |Y      |Y   |Y    |Holdoff Time
xxKT|Y   |   |       |Y   |Y    |Keepalive Time
xxOT|Y   |Y  |Y      |Y   |Y    |Off Time
xxPB|Y   |   |       |Y   |Y    |Primary Base URL
xxTT|Y   |Y  |Y      |Y   |Y    |Try Time
xxDS|    |   |Y      |    |     |Data Size
xxMM|    |Y  |Y      |    |     |Maximum Messages per day
xxFB|Y   |   |       |    |     |Fallback Base
</tab>

== Common Settings ==
These settings are common to all comms devices, even though not all devices use all settings. In addition to these each comms device may have it's own individual settings too.
<br>
<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Item|Name|UOM/Type|Factory Value|Min/Max/Default|Description
DxAC|Allowed Classes|u16|0xffffffff|0|The allowed data classes, 1 bit per class. See [[NX50 Setting Names#Classes]]
DxBF|Behaviour flags|u32|0x00000003|0|Controls device behaviour. See [[NX50_Setting_Names#Behaviour_Flags]]
DxCB|Client Base URL|String|""|Max Length 64 (see URL Length)|Where to report to. See URL rules below
DxDC|Data Cost|s16 cents|10|0/100/100|The cost of transmitting data with this device
DxDS|Data Size|s16|*Note1|*Note1|The maximum number of bytes that can be transferred in a message.
DxFB|Fallback Base|String|""|Max Length 64 (see URL Length)|Where to connect to if connection to the client base fails. Fallback is never used for Masterbase.
DxHT|Holdoff Time|u32 seconds|0|0/86400/0|Once comms fails (and possibly fallback used), how long not to use the failed device again.
DxKT|Keepalive Time|u32 seconds|540|0/86400/540|After how long silence on the device to send a keep-alive packet
DxMM|Maximum Messages per day|s32|50|0/0/0|Maximum number of messages(SMS) or bytes(GPRS/WiFi/Tetra/Iridium) that may be sent per day.
DxOT|Off Time|u32 seconds|0|0/86400/0|After how long (inactivity) to turn the device off (or stop sending keep-alives)
DxPB|Primary Base URL.|String|Country dependant|Max Length 64 (see URL Length)|See URL rules below
DxTT|Try Time|u32 seconds|300|0/86400/300|How long this device must try to connect/send before trying it's fallback APN (if any), after which it tries the next device
</tab>

<br>
DGxx - Device GPRS<br>
DSxx - Device SMS<br>
DFxx - Device Wifi<br>
DExx - Device Tetra<br>
DRxx - Device Iridium<br>
D?xx - Whatever future device<br>
<br>
'''Note1''' Default data sizes and range values for devices

<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Device|Factory Value|Min|Max|Default
SMS|140|64|140|140
GPRS|1460|140|1460|1460
WIFI|1460|140|1460|1460
TETRA|1460|140|1460|1460
IRIDIUM|340|64|340|340
</tab>
For IP based packets the highest value of 1460 was chosen as the standard MTU (1500) minus the UDP overhead (40 bytes)

== URL Rules ==
Devices that have a IP:PORT option only have a DOMAIN:PORT option as well if the interface supports DNS, and if a DNS IP is configured automatically as part of it's connection process. In addition the IP:PORT or DOMAIN:PORT can be prepended with "TCP://" or "UDP://" to force the data to be sent using the specified protocol. If no protocol prefix is specified then TCP is used.<br>
<br>
=== URL Length ===
Maximum length of URL's is 64 characters. URL length of 128 bytes is supported on NX55 F0.22.02.0F and NX30 F0.24.03.0C and later.<br>
=== URL Escaping ===
Standard URL escaping is supported on NX55 FA.22.02.0F (note the "FA") and later. NX30 todo...<br>
URL escaping allows any character in the URL to be replaced by a % sign, followed by the 2-digit hex value of the character. For example, the @ symbol can be replaced with %40. The CTOS unit will replace all escape code with the original characters before using the URL. The characters /:@% must be escaped in a URL setting as these characters are used as delimiter/separators in the URL string. The escaping of all other characters is optional.
=== GPRS ===
For GPRS devices the URL format is as follows:<br>
[protocol://][apn/user/pass@]domain:port<br>
<br>
Where:<br>
'''protocol:''' either "tcp" or "udp"<br>
'''apn/''' The Access Point Name for the GPRS connection<br>
'''user/''' The username for the APN<br>
'''pass@''' The Password for the APN<br>
<br>
If no [apn/user/pass@] is specified or if any of the fields are missing then "internet/nx/nx@" is assumed.<br>
The slash character is used as a separator to allow for APN and usernames that contain various characters. The apn, username and password may not itself contain the slash character.<br>
<br>
=== WIFI ===
For WIFI devices the URL format is as follows:<br>
[protocol://][ssid/user/pass@]domain:port<br>
<br>
Where:<br>
'''protocol:''' either "tcp" or "udp"<br>
'''ssid/''' The SSID Name for the WIFI network. This name may include wildcards in order to support multiple WIFI networks.<br>
'''user/''' The username is not used by the WiFi device and may be blank.<br>
'''pass@''' The Password for the SSID network<br>
<br>
The slash character is used as a separator to allow for SSID names and passwords that contain various characters. The SSID and password itself may not contain the slash character.<br>
<br>
=== TETRA ===
For TETRA devices the URL format is as follows:<br>
[protocol://][apn/user/pass@]domain:port<br>
<br>
Where:<br>
'''protocol:''' either "tcp" or "udp"<br>
'''apn/''' The APN is not used for TETRA. This field is ignored in the URL.<br>
'''user/''' The username for the PPP authentication.<br>
'''pass@''' The Password for the PPP authentication<br>
<br>

== Behaviour Flags ==
The behaviour flags controls various behavioural aspects of a comms device. There are 32 flags, defined as follows:<br>
0x00000001 - Turn this device on at trip start (as opposed to "when data is ready to send")<br>
0x00000002 - At Off time, only stop keep-alive packets but don't disconnect<br>
0x00000004 - Do Not Ack. When using this comms device, CTOS will not wait for a R_ACK or P_ACK to arrive from the base but rather assume an ACK immediately after sending. Typical use is for the SMS comms device.<br>
0x00000008 - Enable progressive holdoff times. Each holdoff is twice as long as the previous one, up to 24hrs max. Holdoff is reset to shortest upon successful comms.<br>
0x00000010 - Enable holdoff for all failures, not only connection failures.<br>
0x00000020 - If fallback URL communicates successfully, stay on fallback URL until next power cycle/trip end. (Only applicable to GPRS that has a fallback URL)<br>
0x00000040 - Limit daily usage to DxMM setting (if disabled then there is no daily limit).<br>
0x00000080 - Only pack data of which the cost is higher than device cost into messages, skip low-cost data (results in smaller packet size).<br>
0x00000100 - Fragmentation is allowed with this device.<br>
0x00000200 - Force the CanIdentifySender flag in driver default to NO.<br>
<br>

== Classes ==
Classes are used to distinguish between different types of data that can be sent, and to specify which data may or may not be sent with a given device. By dividing the data types into classes it is possible to control which devices may be used for given classes, and thereby use the comms devices optimally and cost effectively. As an example, bulk type of data (tacho, accident, speed buffers, etc) should not be sent over SMS because of the cost factor, and so the SMS device does not allow classes of type BULK.<br><br> The various classes are:<br>
<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Name                |Mask|Description
DATACLASS_EVENT     |0x0001|Events, Health Check, Summary, Histograms, Quickstats
DATACLASS_URGENT    |0x0002|Urgent data. Reserved for Future Use.
DATACLASS_REPLY     |0x0004|Masterbase poll reply, Clientbase poll reply, Console command replies.
DATACLASS_VERBOSE   |0x0008|Text messages for debugging and progress tracking purposes. Reserved for Future Use.
DATACLASS_BULK      |0x0010|Tacho data
DATACLASS_NET       |0x0020|Network protocol data like http, ftp, smtp, pop, etc
DATACLASS_LOSSY     |0x0040|Video and audio data. Reserved for Future Use.
DATACLASS_TRAFFIC   |0x0080|Traffic data sent periodically. Reserved for Future Use.
DATACLASS_NOTIFY    |0x0100|Notification messages (including peripheral data)
DATACLASS_REGISTER  |0x0200|MRP, PRP and CRP is allowed when this bit is set. Ignored by GPRS device (GPRS always allows registration).
DATACLASS_PERIPHERAL|0x0400|Peripheral messages, which is not channeled via notifications, direct submission.
</tab>

== Comms Device Flags ==
These flags list the comms devices in the CDEF setting. If a comms device's bit in this setting is cleared then the comms device is disabled and will not be used for any communications.<br>
0x00000001 - SMS<br>
0x00000002 - GPRS<br>
0x00000004 - WIFI<br>
0x00000008 - Iridium<br>
0x00000010 - Tetra<br>
0x00000020 - WIFI access point (hotspot)<br>

= Fuel Flow and Level Options =
<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Name|Bits|Description
Level Source|3..0|0 - None (Fuel level source disabled)<br>1 - ANA<br>2 - CAN<br>3 - OBDII<br>4 - 1-Wire (FS01)<br>5 - SMILE<br>6 - Applets<br>7 - Analog (same as 1)<br>8 - NXP Coprocessor (Beijer CAN)<br>
Environment|4|0 - Static<br>1 - Dynamic
Tank Type|5|0 - Linear<br>1 - Non-linear
Ignition|6|0 - Ignition needed<br>1 - No ignition needed
Tank Shape|7|0 - Circular<br>1 - Irregular/Undetermined
Flow Source|11..8|0 - None (Fuel flow disabled)<br>1 - Pulse Input<br>2 - CAN<br>3 - OBD II<br>4 - Lysanda<br>5 - SMILE<br>6 - Applets<br>7 - Analog(RFU)<br>8 - NXP Coprocessor (Beijer CAN)<br>
</tab>
<br>
Note: The Tank Shape (bit 7) only has meaning if the Tank Type(bit5) is set to Non-linear. For Linear tanks the Tank Shape setting is ignored.<br>
<br>
[[Fuel_Level_Installation_Setup|<-Sensor Installation Setup]]
<br>
[[Fuel_Level_Sensors#Sensor_characteristics|<-Sensor Characteristics]]
<br>
[[NX50 Specification|<-NX50 Specification]]
<br>

= Sensor principles of operation =
<br>
[[Image:Sensor principles of operation.PNG]]
<br>
<br>
<br>

= Refuel and Excessive Use principles =
<br>
[[Image:Refuel and Excessive principles.PNG]]
<br>

= Pulse input channels =
This list contains the devices that use the pulse input.<br>
<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Name|Value
PULSE_INPUT_TYPE_SPEED|0
PULSE_INPUT_TYPE_FUEL|1
PULSE_INPUT_TYPE_RPM|2
</tab>

The PICA setting is an array with the index consisting of the above devices which contains the channel which they are allowed to use when they are set to use the pulse input.<br>
<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Name|Value
PULSE_INPUT_CHANNEL_NONE|0
PULSE_INPUT_CHANNEL_NX|1
</tab>

= Comport channel assignment =
This list contains the devices that use the ports.<br>
<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Name|Value
OSA_UART_NONE|0
OSA_UART_PIL_OTA|1
OSA_UART_DOWNET|2
OSA_UART_SMILE|3
OSA_UART_PIL_FMI|4
OSA_UART_NMEA|5
OSA_UART_CONSOLE|6
OSA_UART_MAX|7
</tab>

The CPCA setting is an array with the index consisting of the below ports which contains the device which is allowed to use the port.<br>
<tab class=wikitable border="1" cellspacing="0" cellpadding="5" sep=bar head=top>
Name|Value
COMPORT_DEBUG|0
COMPORT_AUXILIARY|1
COMPORT_PERIPHERAL_1|2
</tab>

= PX300 Settings =
<br>
The PX300 settings are stored on the NX55, under the name config.px. The settings are only stored in ram on the PX300. The settings will be lost after every reset, which means the PX300 must get the settings again from the NX55 after startup. 
<br>
TODO: Add the settings
<br>

= PX400 Settings =
<br>
The PX400 gets its settings from the NX55 and store it in flash, which means the settings is saved on the PX400. The PX400 will look every minute for new settings on the NX55 for the file config.px. If the settings date differed from the date stored on the PX400 then will the unit upload the new settings and overwrite the old settings in flash. If the config.px is deleted on NX55, it will not effected the settings
stored on the PX400
<br>
TODO: Add the settings
<br>

= PXeFare Settings =
The PXeFare gets its settings from the NX55 and store it in flash, which means the settings is saved on the PXeFare. The PXeFare will look every minute for new settings on the NX55 for the file config.pxe/config.gcu. If the settings date differed from the date stored on the PXeFare then will the unit upload the new settings and overwrite the old settings in flash. If the config.pxe/config.gcu is deleted on NX55, it will not effected the settings stored on the PXeFare.
<tab class=wikitable border="1" cellpadding="2" cellspacing="0" sep=bar head=top>
 Item|Name|UOM/Type|Factory Value/Default Value|Min/Max/OutOfRangeDefault|Description | Version added/removed
 BBAL|Balance Check|U8|0|0/1/0|Enable/Disable balance check|
 BFTR|Force Trip|U8|0|0/1/0|Don't allow trip to start if there is no merchant ID or terminal ID, or if the time is not set yet or there is no PCDSETS config file|
 BMRT|Manual Route|U8|1|0/1/1|Enable/Disable manual routes|
 BPWR|Power Warning|U8|0|0/1/0|Enable/Disable power loss warning|
 BRFU|Refund|U8|0|0/1/0|Enable/Disable refunds (Credit)|
 CHIP|Churn IP|String|196.003.162.004|Max Length 16|Churning IP (File sync)|
 CHPO|Churn Port|String|9017|Max Length 16|Churning port (File sync)|
 CTCC|Card transaction currency code|u16|710|0/1000/710|Currency code to use with each transaction ([http://en.wikipedia.org/wiki/ISO_4217 ISO 4217 Wiki link)]|
 CURR|Currency|String|R|Max Length 16|Currency to display|
 CVER|Config Version|String|1|Max Length 32|Config version|
 DBCR|Card Reader Debounce Time|U32 seconds|20|0/60/20|OTI Card reader debounce time (Time to wait for next card transaction)|
 DBTX|Discount Button text|String|Discount|Max Length 10|Discount Button text associated with the discount field in the routes file|F0.33.0D.03
 FMAX|Maximum Fare|U32 cents|20000|0/20000/100|Maximum fare allowed|
 FMIN|Minimum Fare|U32 cents|0|0/20000/0|Minimum fare allowed|
 HOIP|Host IP|String|196.003.162.004|Max Length 128|Host IP| Extended to 128 from 16 from F0.33.0D.03
 HOPO|Host Port|String|9017|Max Length 16|Host Port|
 MTID|Merchant ID|String|""|Max Length 16|Merchant ID|
 NUMF|Fault Number|String|""|Max Length 32|Error screen Fault report number|
 PCDR|Card Reader Off Time|U32 seconds|60|0/3600/60|OTI Card reader switch off time|
 PSGM|Maximum Passengers|U8|100|0/100/100|Maximum number of passengers allowed on the cash screen|
 RSTO|Route select timeout|U8|15|0/99/15|Route selected timeout before the default route is selected |F0.33.0D.03
 SPDL|Lock Speed|U32 km/h|10|0/60/10|Min speed for fare to be locked (Min speed at which fare can change)|
 SPDT|Tap Speed|U32 km/h|0|0/60/0|If speed is above this threshhold, card payments cannot be made and the screen will be locked. (0 to disable)|
 SSOT|Screen switch off time|U32 seconds|180|0/1200/180|Switch off time for the screen after an ignition off|F0.33.0D.03
 SSSC|Show start screen|U8|1|0/1/1|Should the main screen (1) be shown or should we go directly to the route selection (0)|
 TITL|Title|String|Ctrack eFare|Max Length 22|Title on main trip screen (Not implemented)|
 TRHT|Trip Hold Time|U32 seconds|900|0/3600/900|Maximum time when ignition is off before route is terminated|
 </tab>
