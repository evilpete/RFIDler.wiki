# Commands #

---

**ANALOGUE[N]** *<# OF SAMPLES>*
<ul>
Sample raw coil ([N]o local clock) & output in XML (HEX)
</ul><br>

**APDU** *CLA+INS+P1+P2[+LC+DATA][+LE]*
<ul>
    Transmit (HEX) ISO-7816-4 APDU to SmartCard. Return is [DATA]+<SW1>+<SW2>
</ul><br>


**API**
<ul>
    Switch to API mode
</ul><br>

**ASK** *hex uid* *fc* *rate* *repeat*
<ul>
Amplitude Shift Keying<br><br>
    Emulate ASK, Field Clock in uS/100, Data Rate in RF

<details><summary>RAW Emulation examples</summary>

EM4X02 ID '0000DC4420'

    SET MAN ON
    ASK FF800006F0949406 800 64 20


Unique ID '0DEADBEEF0'

    SET MAN ON
    ASK FFDC0A7EEEF783C0 800 64 20

</details>
</ul><br>

**ATR**
<ul>
    Get Answer To Reset from SmartCard
</ul><br>

**AUTH** *[hex key] [block]*
<ul>
    Authenticate in CRYPTO mode
</ul><br>

**AUTOPOT** 
<ul>
    Auto-Detect ideal POT setting(s)
</ul><br>

**AUTORATE**
<ul>
    Auto-Detect data rate
</ul><br>

**AUTORUN** [OFF | COMMAND [ARGS]]
<ul>
    Set/Show startup command
</ul><br>

**AUTOTAG**
<ul>
    Auto-Detect TAG type
</ul><br>

**BINTOHEX** *BIN*
<ul>
    Show BINARY as HEX string
</ul><br>

**BL**
<ul>
    Reboot in BOOTLOADER mode
</ul><br>

**CLI**
<ul>
    Switch to CLI mode
</ul><br>

**COIL** *high|low*
<ul>
    Set emulator coil output HIGH/LOW
</ul><br>

**CONFIG**
<ul>
    Show current NVM config
</ul><br>

**CONVERT** *TAGTYPE*
<ul>
    Convert VTAG to TAGTYPE

<details><summary>Tag Types</summary>

"NONE",
    "ASKRAW",
    "FSK1RAW",
    "FSK2RAW",
    "PSK1RAW",
    "PSK2RAW",
    "PSK3RAW",
    "HITAG1",
    "HITAG2",
    "EM4X02",
    "Q5",
    "HID26",
    "INDALA64",
    "INDALA224",
    "UNIQUE",
    "FDXB",
    "T55X7",
    "AWID26",
    "EM4X05",
    "TAMAGOTCHI",
    "HDX",
    "PAXTON",
</details>

</ul><br>

**CLOCKH** *HZ*
<ul>
    Enable H/W TOGGLE CLOCK (timings in Hz, max 250,000)
</ul><br>

**CLOCKP** *PW* *PERIOD*
<ul>
    Enable H/W PWM CLOCK (timings in uS/100, max 53,687,091)
</ul><br>

**CLOCKT** *PERIOD*
<ul>
    Enable H/W TOGGLE CLOCK (timings in uS/100, max 53,687,091)
</ul><br>

**CLONE** [HEX KEY|PWD]
<ul>
    Copy Virtual TAG to TAG (may require auth/login)
</ul><br>

**COPY** [TAGTYPE] [HEX KEY|PWD]
<ul>
    Copy TAG (and optionally convert) to Virtual TAG (may require auth/login)
<details><summary>Tag Types</summary>

"NONE",
    "ASKRAW",
    "FSK1RAW",
    "FSK2RAW",
    "PSK1RAW",
    "PSK2RAW",
    "PSK3RAW",
    "HITAG1",
    "HITAG2",
    "EM4X02",
    "Q5",
    "HID26",
    "INDALA64",
    "INDALA224",
    "UNIQUE",
    "FDXB",
    "T55X7",
    "AWID26",
    "EM4X05",
    "TAMAGOTCHI",
    "HDX",
    "PAXTON",
</details>

</ul><br>

**DEBUG** [1-4]
<ul>
    Toggle DEBUG line state (no argument to SHOW current states)
</ul><br>

**DEBUGOFF** *0-4*
<ul>
    DEBUG off (LOW) (0 for ALL)
</ul><br>

**DEBUGON** *0-4*
<ul>
    DEBUG on (HIGH) (0 for ALL)
</ul><br>

**DETECT**
<ul>
    Detect external clock with READER coil
</ul><br>

**DOOR** *CLOSE|OPEN*
<ul>
    Close or Open DOOR RELAY
</ul><br>

**DUMP** *START BLOCK* [END BLOCK]
<ul>
    Read and view data block(s) (may require auth/login)
</ul><br>

**EMU** *UID*
<ul>
    One-shot emulate UID with current TAG config
</ul><br>

**EMULATOR** [BG]
<ul>
    Continuously emulate VTAG [optionally in the BackGround]
</ul><br>

**ENCODE** *UID* [TAGTYPE]
<ul>
    Show raw HEX UID or create VTAG for encoded UID

<details><summary>Tag Types</summary>

"NONE",
    "ASKRAW",
    "FSK1RAW",
    "FSK2RAW",
    "PSK1RAW",
    "PSK2RAW",
    "PSK3RAW",
    "HITAG1",
    "HITAG2",
    "EM4X02",
    "Q5",
    "HID26",
    "INDALA64",
    "INDALA224",
    "UNIQUE",
    "FDXB",
    "T55X7",
    "AWID26",
    "EM4X05",
    "TAMAGOTCHI",
    "HDX",
    "PAXTON",
</details>

</ul><br>

**EXAMPLES**
<ul>
    Show some emulation examples
</ul><br>

**FSK** *HEX UID* *FC* *RATE* *SUB0* *SUB1* *REPEAT*
<ul>
Frequency Shift Keying<br><br>
   Emulate FSK,<br>
   Field Clock in uS/100,<br>
   Data Rate in RF,<br>
   Sub Carriers 0/1 in RF<br>
</ul><br>

**FREQUENCY**
<ul>
    Show resonant frequency of coil
</ul><br>

**HELP**
<ul>
    Show this help
</ul><br>

**HEXTOBIN** *hex*
<ul>
    Show HEX as BINARY string
</ul><br>

**HITAG2-CRACK** *NR/PRN* *AR/SECRET*
<ul>
    Crack HiTag2 card crypto (SNIFF-PWM first)
</ul><br>

**HITAG2-KEYSTREAM** *NR/PRN* *AR/SECRET*
<ul>
    Retrieve HiTag2 card crypto keystream (SNIFF-PWM first)
</ul><br>

**HITAG2-READER** [key] [s]
<ul>
    Reader mode for crypto authenticated HiTag2 operations - S stores to NVRAM
</ul><br>

**HITAG2-CLEARSTOREDTAGS**
<ul>
    Clears the HiTag2 tags from NVRAM
</ul><br>

**HITAG2-COUNTSTOREDTAGS**
<ul>
    Displays the number of HiTag2 tags stored in NVRAM
</ul><br>

**HITAG2-LISTSTOREDTAGS** *[start] [end]*
<ul>
    Displays the stored tags from START to END
</ul><br>

**LOAD**
<ul>
    Load config from NVM
</ul><br>

**LED** *1-6*
<ul>
    Toggle LED
</ul><br>

**LEDOFF** *0-6*
<ul>
    LED off (0 for ALL)
</ul><br>

**LEDON** *0-6*
<ul>
    LED on (0 for ALL)
</ul><br>

**LOGIN** [PWD] [BLOCK]
<ul>
    Authenticate in PASSWORD mode
</ul><br>

**PING**
<ul>
    Keepalive - prints 'RFIDler'
</ul><br>

**PINS**
<ul>
    Show wiring diagram (alias: WIRES WIRING)
</ul><br>

**POTS**
<ul>
    Show POT wiper settings
</ul><br>

**POTINC** *H|L* *1-255*
<ul>
    Increment POT
</ul><br>

**POTDEC** *H|L* *1-255*
<ul>
    Decrement POT
</ul><br>

**POTSET**[V][NV] *H|L* *0-255*
<ul>
    Set [Volts][Non Volatile] POT wiper
</ul><br>

**PSK1** *HEX UID* *FC* *RATE* *SUB* *REPEAT*
<ul>
    Emulate PSK1,
    Field Clock in uS/100,
    Data Rate in RF,
    Sub Carrier in RF

<details><summary>PSK1 examples</summary>
Indala (encrypted):

    SET MAN OFF
    PSK1 000000025AA9A2B074F113A4645E20B7A792B831DD3C58D27A727B2B 800 32 2 20

</details>
</ul><br>


**PWM** *FC* *SLEEP* *WAKE* *PW0* *PW1* *GAP* *TXRX* *RXTX*
<ul>
    Set PWM parameters for RWD commands, Field Clock in uS/100, timings in FCs
</ul><br>

**READ** *START BLOCK* [END BLOCK]
<ul>
    Read and store data block(s) (may require auth/login)
</ul><br>

**READER**
<ul>
    Go into READER mode (continuously acquire UID)
</ul><br>

**REBOOT**
<ul>
    Perform soft reset
</ul><br>

**RTC**
<ul>
    Show Real Time Clock
</ul><br>

**RWD** *BINARY*
<ul>
    Send binary command/data
</ul><br>

**SAVE**
<ul>
    Save current config to NVM
</ul><br>

**SELECT** [UID]
<ul>
    Send SELECT command
</ul><br>

**SET BIPHASE** *on|off*
<ul>
    Set BiPhase encoding
</ul><br>

**SET BITS** *BITS*
<ul>
    Set number of data bits
</ul><br>

**SET FC** *PERIOD*
<ul>
    Set Field Clock in uS/100
</ul><br>

**SET INVERT** *on|off*
<ul>
    Set data inversion
</ul><br>

**SET MANCHESTER** *on|off*
<ul>
    Set Manchester encoding
</ul><br>

**SET MOD** *ASK|FSK|PSK1*
<ul>
    Set modulation scheme

* ASK - Amplitude Shift Keying, also known as OOK or On/Off Keying
* FSK - Frequency Shift Keying
* PSK - Phase Shift Keying

</ul><br>

**SET PSK** *QUALITY*
<ul>
    Set minimum PSK pulse width in uS
</ul><br>

**SET RATE** *RATE*
<ul>
    Set Data Rate in RF (FC/bit)
</ul><br>

**SET REPEAT** *REPEAT*
<ul>
    Set emulation transmission repetitions
</ul><br>

**SET SUB0** *RATE*
<ul>
    Set Sub Carrier 0 data rate in RF (FC/bit)
</ul><br>

**SET SUB1** *RATE*
<ul>
    Set Sub Carrier 1 data rate in RF (FC/bit)
</ul><br>

**SET SYNCBITS** *BITS*
<ul>
    Set number of SYNC bits
</ul><br>

**SET SYNC*0-3*** *HEX*
<ul>
    Set SYNC byte 0-3
</ul><br>

**SET TAG** *type*
<ul>
    Set parameters appropriate for TAG TYPE

<details><summary>Tag Types</summary>

"NONE",
    "ASKRAW",
    "FSK1RAW",
    "FSK2RAW",
    "PSK1RAW",
    "PSK2RAW",
    "PSK3RAW",
    "HITAG1",
    "HITAG2",
    "EM4X02",
    "Q5",
    "HID26",
    "INDALA64",
    "INDALA224",
    "UNIQUE",
    "FDXB",
    "T55X7",
    "AWID26",
    "EM4X05",
    "TAMAGOTCHI",
    "HDX",
    "PAXTON",
</details>

<details><summary>TAG Emulation examples</summary>

EM4X02 ID 'ABCDE12345':<br>

    SET TAG EM4X02
    EMU ABCDE12345

Unique ID '00CAFEF00D'

    SET TAG UNIQUE
    EMU 00CAFEF00D

HID Prox26 Site Code 254 ID 00666

    SET TAG HID26
    EMU 25400666

</details>
</ul><br>

**SET VTAG** *type*
<ul>
    Set Virtual TAG TYPE

<details><summary>Tag Types</summary>

"NONE",
    "ASKRAW",
    "FSK1RAW",
    "FSK2RAW",
    "PSK1RAW",
    "PSK2RAW",
    "PSK3RAW",
    "HITAG1",
    "HITAG2",
    "EM4X02",
    "Q5",
    "HID26",
    "INDALA64",
    "INDALA224",
    "UNIQUE",
    "FDXB",
    "T55X7",
    "AWID26",
    "EM4X05",
    "TAMAGOTCHI",
    "HDX",
    "PAXTON",
</details>
</ul><br>

**SNIFFER**
<ul>
    Go into SNIFFER mode (continuously sniff UID)
</ul><br>

**SNIFF-PWM** [MIN GAP] [MIN PULSE] [MESG GAP]
<ul>
    Sniff PWM on external clock with READER coil. Values in uS (default 12/0/0).
</ul><br>

**SNIFF-PWM** *C|S|L*
<ul>
    Sniff PWM (HiTag2 mode) to NVRAM - CLEAR, STORE, LIST
</ul><br>

**STOP**
<ul>
    Stop any running clocks
</ul><br>

**TAGS**
<ul>
    Show known TAG TYPES
</ul><br>

**TCONFIG**
<ul>
    Show TAG's config block
</ul><br>

**TEST-HITAG**
<ul>
   Hitag2 crypto - test correctness & timing
</ul><br>

**TEST-RWD** [HEX KEY|PATTERN|PWD]
<ul>
    Find ideal paramaters for RWD commands
</ul><br>

**TEST-SC**
<ul>
    Test ISO-7816 Smartcard (get ATR)
</ul><br>

**TEST-SD**
<ul>
    Test SD card (directory listing)
</ul><br>

**TEST-TIMER**
<ul>
    Timer tests
</ul><br>

**TEST-WIEGAND**
<ul>
    Wiegand loopback test
</ul><br>

**TEST-WIEGAND-READ** *DEBUG PIN*
<ul>
    Wiegand reader test (triggers with DEBUG_PIN_X)
</ul><br>

**TRESET** [PWD]
<ul>
    Reset TAG's config block to default
</ul><br>

**TRISTATE** *ON|OFF*
<ul>
    Switch reader circuit tri-state ON/OFF
</ul><br>

**TWIPE** [PWD]
<ul>
    Reset TAG contents to default (*** all data will be lost!)
</ul><br>

**UID**
<ul>
    Read TAG UID
</ul><br>

**VERSION**
<ul>
    Show firmware version
</ul><br>

**VTAG**
<ul>
    Show contents of Virtual TAG
</ul><br>

**VWRITE** *block* *hex data*
<ul>
    Write VTAG data block(s)
</ul><br>

**WIEGAND-LEARN**
<ul>
    Learn Wiegand input timings
</ul><br>

**WIEGAND-OUT** *OFF|ON*
<ul>
    Set Wiegand output OFF or ON
</ul><br>

**WIEGAND-READ**
<ul>
    Read Wiegand input
</ul><br>

**WIEGAND-WRITE** *binary*
<ul>
    Send Wiegand output
</ul><br>

**WIPE**
<ul>
    Wipe NVM
</ul><br>

**WRITE** *block* *hex data*
<ul>
    Write data block (may require login/auth)
</ul><br>

**WIRES**
<ul>
    Show wiring diagram (alias: WIRING PINS)
</ul><br>

**WIRING**
<ul>
    Show wiring diagram (alias: WIRES PINS)
</ul>


---

Note: '*' prepended to main prompt indicates unsaved config changes

