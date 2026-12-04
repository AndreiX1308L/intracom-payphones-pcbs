# Main Board

This is a overview of all the info about the main board found in the phone itself. All of the info below comes from a single board (the board present in the photos); other revisions of the board may come with other components installed.

The main board is responsible with the majority of the functions of the phone. Apart from card reading and verification, which is done by the SAM board, the phone does all the rest of the processing (making and receiving calls, display output and keypad input handling etc.)

Both sides of the board are conformally coated. Under heat (soldering temperatures, so above 150-200 °C) it behaves and smells like glue.

**WARNING!** If you are thinking of cleaning the boards, avoid hard scrubbing with a hard bristle brush or similar. Isopropyl alcohol may also damage the coating This can damage the conformal coating 

The board has 4 layers, ordered from top to bottom:
1. Top layer
2. Middle grounding layer
3. Middle layer / Internal signal layer
4. Bottom layer

## Top side

The top side is where almost all the components are, this includes both active and passive components

# Components

### The main components of the board are:

- U200: CPU, Motorola M68HC11D0CFM2
- U201: ZMD U6264ASG, 64-kilobit SRAM
- U202: "Intracom" labeled chip manufactured by Sharp, with part number D06-000-37

#### EEPROMs:

 - U203: Atmel AT29C020, used for the phone firmware
 - U204: Atmel AT24C256, used for the phone settings

### Various other active components are also present on the board, many from Phillips (now Nexperia), such as:

- U600, U601: ST LM246, Quad OP-AMP (2 present on the board)
- U701, U552: Harris Semiconductor CA3046M, NPN Transistor Array (2 present on the board)
- U703: CML FX631, Low-Voltage SPM Detector

#### Nexperia

- U103: HEF4538BT, Dual precision monostable multivibrator
- U206, U405: HEF4066BT, Quad single-pole single-throw analog switch (2 present on the board)
- U207: HEF4053BT, Triple single-pole double-throw analog switch
- U300, U301, U304: HEF4094BT, 8-stage shift-and-store register (3 present on the board)
- U302, U303: HEF4021BT, 8-bit static shift register (2 present on the board)
- U400: HEF40106BT, Hex inverting Schmitt trigger
- U402: HEF4077BT, Quad 2-input EXCLUSIVE-NOR gate
- U404: PCF8583, Clock and calendar with 240 x 8-bit RAM
- U407: HEF4051BT, 8-channel analog multiplexer/demultiplexer
- U408, U501: HEF4093BT, Quad 2-input NAND Schmitt trigger (2 present on the board)
- U409: HEF4082BT, Dual 4-input AND gate
- U550: PCD3311CT, DTMF/Modem/Musical-tone generator
- U602: 74HC4046AD, PLL with VCO
- U700: 34017A, Telephone Tone Ringer
- U702: HEF4060BT, 14-stage ripple-carry binary counter/divider and oscillator
- U705: HEF4017BT, 5-stage Johnson decade counter
- U951: 74HC4051D, 8-channel analog multiplexer/demultiplexer

## Bottom side

Here we can only find passive components (capacitors and resistors).


More info will be added, like jumpers, connector pinouts
