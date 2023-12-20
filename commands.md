# Commands #



**ANALOGUE[N]** *<# OF SAMPLES>*
<ul>
Sample raw coil ([N]o local clock) & output in XML (HEX)
</ul>

**APDU** *CLA+INS+P1+P2[+LC+DATA][+LE]*
<ul>
    Transmit (HEX) ISO-7816-4 APDU to SmartCard. Return is [DATA]+<SW1>+<SW2>
</ul>


**API**
<ul>
    Switch to API mode
</ul>

**ASK** *hex uid* *fc* *rate* *repeat*
<ul>
    Emulate ASK, Field Clock in uS/100, Data Rate in RF
</ul>


<details><summary>RAW Emulation examples</summary>

EM4X02 ID '0000DC4420'
    SET MAN ON
    ASK FF800006F0949406 800 64 20

Unique ID '0DEADBEEF0'
    SET MAN ON
    ASK FFDC0A7EEEF783C0 800 64 20

</details>

**ATR**
<ul>
    Get Answer To Reset from SmartCard
</ul>

**AUTH** [HEX KEY] [BLOCK]
<ul>
    Authenticate in CRYPTO mode
</ul>

**AUTOPOT** 
<ul>
    Auto-Detect ideal POT setting(s)
</ul>

**AUTORATE**
<ul>
    Auto-Detect data rate
</ul>

**AUTORUN** [OFF | COMMAND [ARGS]]
<ul>
    Set/Show startup command
</ul>

**AUTOTAG**
<ul>
    Auto-Detect TAG type
</ul>

**BINTOHEX** *BIN*
<ul>
    Show BINARY as HEX string
</ul>

**BL**
<ul>
    Reboot in BOOTLOADER mode
</ul>

**CLI**
<ul>
    Switch to CLI mode
</ul>

**COIL** *HIGH|LOW*
<ul>
    Set emulator coil output HIGH/LOW
</ul>

**CONFIG**
<ul>
    Show current NVM config
</ul>

**CONVERT** *TAGTYPE*
<ul>
    Convert VTAG to TAGTYPE
</ul>

**CLOCKH** *HZ*
<ul>
    Enable H/W TOGGLE CLOCK (timings in Hz, max 250,000)
</ul>

**CLOCKP** *PW* *PERIOD*
<ul>
    Enable H/W PWM CLOCK (timings in uS/100, max 53,687,091)
</ul>

**CLOCKT** *PERIOD*
<ul>
    Enable H/W TOGGLE CLOCK (timings in uS/100, max 53,687,091)
</ul>

**CLONE** [HEX KEY|PWD]
<ul>
    Copy Virtual TAG to TAG (may require auth/login)
</ul>

**COPY** [TAGTYPE] [HEX KEY|PWD]
<ul>
    Copy TAG (and optionally convert) to Virtual TAG (may require auth/login)
</ul>

**DEBUG** [1-4]
<ul>
    Toggle DEBUG line state (no argument to SHOW current states)
</ul>

**DEBUGOFF** *0-4*
<ul>
    DEBUG off (LOW) (0 for ALL)
</ul>

**DEBUGON** *0-4*
<ul>
    DEBUG on (HIGH) (0 for ALL)
</ul>

**DETECT**
<ul>
    Detect external clock with READER coil
</ul>

**DOOR** *CLOSE|OPEN*
<ul>
    Close or Open DOOR RELAY
</ul>

**DUMP** *START BLOCK* [END BLOCK]
<ul>
    Read and view data block(s) (may require auth/login)
</ul>

**EMU** *UID*
<ul>
    One-shot emulate UID with current TAG config
</ul>

**EMULATOR** [BG]
<ul>
    Continuously emulate VTAG [optionally in the BackGround]
</ul>

**ENCODE** *UID* [TAGTYPE]
<ul>
    Show raw HEX UID or create VTAG for encoded UID
</ul>

**EXAMPLES**
<ul>
    Show some emulation examples
</ul>

**FSK** *HEX UID* *FC* *RATE* *SUB0* *SUB1* *REPEAT*
<ul>
   Emulate FSK,<br>
   Field Clock in uS/100,<br>
   Data Rate in RF,<br>
   Sub Carriers 0/1 in RF<br>
</ul>

**FREQUENCY**
<ul>
    Show resonant frequency of coil
</ul>

**HELP**
<ul>
    Show this help
</ul>

**HEXTOBIN** *HEX*
<ul>
    Show HEX as BINARY string
</ul>

**HITAG2-CRACK** *NR/PRN* *AR/SECRET*
<ul>
    Crack HiTag2 card crypto (SNIFF-PWM first)
</ul>

**HITAG2-KEYSTREAM** *NR/PRN* *AR/SECRET*
<ul>
    Retrieve HiTag2 card crypto keystream (SNIFF-PWM first)
</ul>

**HITAG2-READER** [KEY] [S]
<ul>
    Reader mode for crypto authenticated HiTag2 operations - S stores to NVRAM
</ul>

**HITAG2-CLEARSTOREDTAGS**
<ul>
    Clears the HiTag2 tags from NVRAM
</ul>

**HITAG2-COUNTSTOREDTAGS**
<ul>
    Displays the number of HiTag2 tags stored in NVRAM
</ul>

**HITAG2-LISTSTOREDTAGS [START] [END]
<ul>
    Displays the stored tags from START to END
</ul>

**LOAD**
<ul>
    Load config from NVM
</ul>

**LED** *1-6*
<ul>
    Toggle LED
</ul>

**LEDOFF** *0-6*
<ul>
    LED off (0 for ALL)
</ul>

**LEDON** *0-6*
<ul>
    LED on (0 for ALL)
</ul>

**LOGIN** [PWD] [BLOCK]
<ul>
    Authenticate in PASSWORD mode
</ul>

**PING**
<ul>
    Keepalive - prints 'RFIDler'
</ul>

**PINS**
<ul>
    Show wiring diagram (alias: WIRES WIRING)
</ul>

**POTS**
<ul>
    Show POT wiper settings
</ul>

**POTINC** *H|L* *1-255*
<ul>
    Increment POT
</ul>

**POTDEC** *H|L* *1-255*
<ul>
    Decrement POT
</ul>

**POTSET**[V][NV] *H|L* *0-255*
<ul>
    Set [Volts][Non Volatile] POT wiper
</ul>

**PSK1** *HEX UID* *FC* *RATE* *SUB* *REPEAT*
<ul>
    Emulate PSK1,
    Field Clock in uS/100,
    Data Rate in RF,
    Sub Carrier in RF
</ul>

**PWM** *FC* *SLEEP* *WAKE* *PW0* *PW1* *GAP* *TXRX* *RXTX*
<ul>
    Set PWM parameters for RWD commands, Field Clock in uS/100, timings in FCs
</ul>

**READ** *START BLOCK* [END BLOCK]
<ul>
    Read and store data block(s) (may require auth/login)
</ul>

**READER**
<ul>
    Go into READER mode (continuously acquire UID)
</ul>

**REBOOT**
<ul>
    Perform soft reset
</ul>

**RTC**
<ul>
    Show Real Time Clock
</ul>

**RWD** *BINARY*
<ul>
    Send binary command/data
</ul>

**SAVE**
<ul>
    Save current config to NVM
</ul>

**SELECT** [UID]
<ul>
    Send SELECT command
</ul>

**SET BIPHASE** *ON|OFF*
<ul>
    Set BiPhase encoding
</ul>

**SET BITS** *BITS*
<ul>
    Set number of data bits
</ul>

**SET FC** *PERIOD*
<ul>
    Set Field Clock in uS/100
</ul>

**SET INVERT** *ON|OFF*
<ul>
    Set data inversion
</ul>

**SET MANCHESTER** *ON|OFF*
<ul>
    Set Manchester encoding
</ul>

**SET MOD** *ASK|FSK|PSK1*
<ul>
    Set modulation scheme
</ul>

**SET PSK** *QUALITY*
<ul>
    Set minimum PSK pulse width in uS
</ul>

**SET RATE** *RATE*
<ul>
    Set Data Rate in RF (FC/bit)
</ul>

**SET REPEAT** *REPEAT*
<ul>
    Set emulation transmission repetitions
</ul>

**SET SUB0** *RATE*
<ul>
    Set Sub Carrier 0 data rate in RF (FC/bit)
</ul>

**SET SUB1** *RATE*
<ul>
    Set Sub Carrier 1 data rate in RF (FC/bit)
</ul>

**SET SYNCBITS** *BITS*
<ul>
    Set number of SYNC bits
</ul>

**SET SYNC*0-3*** *HEX*
<ul>
    Set SYNC byte 0-3
</ul>

**SET TAG** *TYPE*
<ul>
    Set parameters appropriate for TAG TYPE
</ul>

<details><summary>TAG Emulation examples</summary>

EM4X02 ID 'ABCDE12345':
    SET TAG EM4X02
    EMU ABCDE12345

Unique ID '00CAFEF00D'
    SET TAG UNIQUE
    EMU 00CAFEF00D

HID Prox26 Site Code 254 ID 00666
    SET TAG HID26
    EMU 25400666

</details>


**SET VTAG** *TYPE*
<ul>
    Set Virtual TAG TYPE
</ul>

**SNIFFER**
<ul>
    Go into SNIFFER mode (continuously sniff UID)
</ul>

**SNIFF-PWM** [MIN GAP] [MIN PULSE] [MESG GAP]
<ul>
    Sniff PWM on external clock with READER coil. Values in uS (default 12/0/0).
</ul>

**SNIFF-PWM** *C|S|L*
<ul>
    Sniff PWM (HiTag2 mode) to NVRAM - CLEAR, STORE, LIST
</ul>

**STOP**
<ul>
    Stop any running clocks
</ul>

**TAGS**
<ul>
    Show known TAG TYPES
</ul>

**TCONFIG**
<ul>
    Show TAG's config block
</ul>

**TEST-HITAG**
<ul>
   Hitag2 crypto - test correctness & timing
</ul>

**TEST-RWD** [HEX KEY|PATTERN|PWD]
<ul>
    Find ideal paramaters for RWD commands
</ul>

**TEST-SC**
<ul>
    Test ISO-7816 Smartcard (get ATR)
</ul>

**TEST-SD**
<ul>
    Test SD card (directory listing)
</ul>

**TEST-TIMER**
<ul>
    Timer tests
</ul>

**TEST-WIEGAND**
<ul>
    Wiegand loopback test
</ul>

**TEST-WIEGAND-READ** *DEBUG PIN*
<ul>
    Wiegand reader test (triggers with DEBUG_PIN_X)
</ul>

**TRESET** [PWD]
<ul>
    Reset TAG's config block to default
</ul>

**TRISTATE** *ON|OFF*
<ul>
    Switch reader circuit tri-state ON/OFF
</ul>

**TWIPE** [PWD]
<ul>
    Reset TAG contents to default (*** all data will be lost!)
</ul>

**UID**
<ul>
    Read TAG UID
</ul>

**VERSION**
<ul>
    Show firmware version
</ul>

**VTAG**
<ul>
    Show contents of Virtual TAG
</ul>

**VWRITE** *block* *hex data*
<ul>
    Write VTAG data block(s)
</ul>

**WIEGAND-LEARN**
<ul>
    Learn Wiegand input timings
</ul>

**WIEGAND-OUT** *OFF|ON*
<ul>
    Set Wiegand output OFF or ON
</ul>

**WIEGAND-READ**
<ul>
    Read Wiegand input
</ul>

**WIEGAND-WRITE** *binary*
<ul>
    Send Wiegand output
</ul>

**WIPE**
<ul>
    Wipe NVM
</ul>

**WRITE** *block* *hex data*
<ul>
    Write data block (may require login/auth)
</ul>

**WIRES**
<ul>
    Show wiring diagram (alias: WIRING PINS)
</ul>

**WIRING**
<ul>
    Show wiring diagram (alias: WIRES PINS)
</ul>

Note: '*' prepended to main prompt indicates unsaved config changes

