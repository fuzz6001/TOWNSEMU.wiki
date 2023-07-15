v20230420

# Primary Command
## HELP|HLP|H|?
  Print help.
## QUIT|Q
  Quit.
## RESET
  Reset the virtual machine.
## RUN|RUN EIP|RUN CS:EIP
  Run.  Can specify temporary break point.
## FREQ frequency_in_MHz
  Change frequency.  Minimum 1MHz.
## CDLOAD filename
  Load CD-ROM image.
## CDOPENCLOSE
  Virtually open and close the internal CD-ROM drive.
## CDEJECT
  Eject CD
## CDDASTOP
  Stop CDDA
## CDDAMUTE/MUTECDDA
  Mute CDDA
## CDDAUNMUTE/UNMUTECDDA
  Unmute CDDA
## CDCACHE
  Cache CD binary.  It may consume large memory (as much as the CD image).
## GAMEPORT i device
  Connect (or disconnect) device to game port i.
  Type GAMEPORT to list device options.
## SCSICD0LOAD
## SCSICD1LOAD
## SCSICD2LOAD
## SCSICD3LOAD
## SCSICD4LOAD
## SCSICD5LOAD
## SCSICD6LOAD
  Load SCSI CD-ROM drive.
## FD0LOAD filename
## FD1LOAD filename
  Load FD image.  The number 0 or 1 is the drive number.
## FD0EJECT
## FD1EJECT
  Eject FD.
## FD0WP
## FD1WP
  Write protect floppy disk.
## FD0UP
## FD1UP
  Write un-protect floppy disk.
## PAUSE|PAU
  Pause VM.
## XMODEMTOVM filename
  File transfer to the VM with XMODEM.  Type this command first,
  then start XMODEM in FM TOWNS application.
## XMODEMFROMVM filename
  File transfer from the VM with XMODEM (CheckSum).  Start XMODEM in FM TOWNS application,
  and then type this command.
## XMODEMCRCFROMVM filename
  File transfer from the VM with XMODEM (CRC).  Start XMODEM in FM TOWNS application,
  and then type this command.
## XMODEMCLR
  Cancel XMODEM file transfer.
## T
  Trace.  Run one instruction.
## INTERRUPT INTNum
  Inject interrupt.  Same as CPU Instruction INT INTNum.  INTNum is hexadecimal.
  For example, INTERRUPT 4B will work same as INT 4BH.
## EXCEPTION Type
  Intentionally cause an exception.
  Type can be GENERAL, PAGEFAULT, or DIVISION.
## MKMEMFILTER byteData
  Make memory filter.  Memory filter caches physical addresses that has the given value.
## UPDMEMFILTER byteData
  Update memory filter.  Physical addresses that does not have the given value
  are deleted from the memory filter.
## UPDMEMFILTER INCREASE|DECREASE|DIFFERENT|SAME
  Update memory filter.
  INCREASE(INC) keeps bytes that have increased, unsigned.
  DECREASE(DEC) keeps bytes that have decreased, unsigned.
  DIFFERENT(DIFF) keeps bytes that have changed.
  SAME(EQUAL,EQU) keeps bytes that have not changed.
## FIND bytedata
  Find byte sequence in main RAM and VRAM.
  bytedata can be written like 01020304 for 32-bit value.
  Also can be mixed like 88 6809 0a0B0C.
  If you type only six digits, it is taken as 24-bit value.
## FINDS string
  Find a string in main RAM and VRAM.
## FINDCALLER offset
  Find JMP rel8, JMP rel, CALL rel, CALLF, Jcc instructions within the current CS
  that jump to the given offset.
  Currently it will miss indirect jump/call.
## DBLOG filename
  Start debug logging.
## CDBLOG filename
  Close debug logging.
## ADTR SEG:OFFSET
  Translate address to linear address and physical address.
## U addr
  Unassemble (disassemble)
## U16 addr
  Unassemble (disassemble) as 16-bit operand size
## U32 addr
  Unassemble (disassemble) as 32-bit operand size
## ADDSYM SEG:OFFSET label
  Add a symbol.  An address can have one symbol,label,data label, or data, and one comment.
  If a symbol is added to an address that already has a symbol, label, or data label,
  the address's label, or data label will be overwritten as a symbol.
## ADDLAB|ADDLABEL SEG:OFFSET label
  Add a label.  An address can have one symbol,label, or data label, or data and one comment.
  If a symbol is added to an address that already has a symbol, label, or data label,
  the address's label, or data label will be overwritten as a label.
## ADDDLB|ADDDATALABEL SEG:OFFSET label
  Add a data label.  An address can have one symbol,label, or data label, or data and one comment.
  If a symbol is added to an address that already has a symbol, label, or data label,
  the address's label, or data label will be overwritten as a data label.
## ADDREM|ADDCMT SEG:OFFSET label
  Add a comment.  An address can have one symbol,label, or data label, and one comment.
## DEFRAW SEG:OFFSET label numBytes
  Define raw data bytes.  Disassembler will take this address as raw data.
## IMMISIO CS:EIP
  Take Imm operand of the address as IO-port address in disassembly.
## IMMISSYM CS:EIP
## IMMISLAB CS:EIP
  Take Imm operand as label in disassembly.
## IMMISASC/IMMISASCII/IMMISCHR/IMMISCHAR CS:EIP
  Take Imm operand as ASCII code in disassembly.
## OFFSETISLAB CS:EIP
## OFFISLAB CS:EIP
## OFSISLAB CS:EIP
  Take address offset as label in disassembly.
## DELSYM SEG:OFFSET label
  Delete a symbol.  A symbol and comment associated with the address will be deleted.
## SYM <SEG>
  Print symbol table.  Can specify segment.
## SYMLAB <SEG>
  Print jump label and procedures in the symbol table.  Can specify segment.
## SYMPROC <SEG>
  Print procedures in the symbol table.  Can specify segment.
## SYMFIND <SEG> wildcard
  Keyword search in the symbol table.  Segment is optional.
  Keyword can use wildcard.
## IMPORTEXPSYM filename.exp
  Import .EXP symbol table.
  An .EXP file may or may not have a symbol table.
  Only P3-format .EXP binary can carry a symbol table.
## WAIT
  Wait until VM becomes PAUSE state.
## RET|RTS
  Run until return from the current procedure.
  Available only when call-stack is enabled.
## ENA feature|ENABLE feature
  Enable a feature.
## DIS feature|DISABLE feature
  Disable a feature.
## PRINT info|PRI info|P info
## DUMP info|DM info
  Print/Dump information.
## MEMDUMP or MD seg:address
## MEMDUMP or MD seg:address wid hei step
## MEMDUMP or MD seg:address wid hei step 1/0
  Memory Dump.  If you enter wid,hei,step it will dump non-16x16 columns.
  If you enter 1/0, you can control to show or hide ASCII dump.
## CALC formula
  Caluclate a value.
## ASC string
  Show ASCII code of the characters in the string.
## CHR ASCIICode ASCIICode ASCIICode ...
  Show characters of ASCII code.
## BP EIP|BRK EIP
## BP CS:EIP|BRK CS:EIP
  Add a break point.
## BPPC EIP|BRK EIP passCount
## BPPC CS:EIP passCount
  Add a break point with pass count
  Majority of the numbers specified in the parameters are hexadecimal, but
  The number here (passCount) is a decimal number.
## MP EIP|BRK EIP
## MP CS:EIP|BRK CS:EIP
## MPSF EIP|BRK EIP
## MPSF CS:EIP|BRK CS:EIP
  Add a monitor-only break point.  At a monitor-only break point, the VM will print
  the status, but will not stop the execution.
  MPSF will only show CS:EIP when it passes the monitor point.
## BC Num
  Delete a break point.
  Num is the number printed by PRINT BRK.
  BC * to erase all break points.
## BCW
  Delete wildcard (CS) break points.
## BL
  List break points.
## BRKON
  Break on event.
## CBRKON
  Clear break-on event.
## TYPE characters
  Send keyboard codes.
## KEYBOARD keyboardMode
  Select TRANSLATE or DIRECT mode.
  TRANSLATE or TRANS mode (TRANSLATE1 or TRANS1) will be good for typing commands, but
  cannot sense key release correctly.
  TRANS1 will make virtual BREAK+ESC from physical ESC.
  TRANS2 will make virtual ESC from physical ESC.
  TRANS3 will make virtual BREAK from physical ESC.
  DIRECT mode is good for games, but affected by the keyboard layout.
  US keyboard cannot type some of the characters.
## LET register value
  Load a register value.
## EMB seg:offset data
## EMW seg:offset data
## EMD seg:offset data
## EMS seg:offset data
  Edit memory byte/word/dword/string respectively.
## REPLACE hexadecimal-data hexadecimal-data
  Replace in main memory.
## SAVEMEMDUMP filename seg:offset length
  Save memory dump.  Seg, offset, and length are in hexadecimal.
## CRTCPAGE 1|0 1|0
  Turn on/off display page.
## CMOSLOAD filename
  Load CMOS.
## CMOSSAVE filename
  Save CMOS.
## SAVEHIST filename.txt
  Save CS:EIP Log to file.
## SAVEEVT filename.txt
  Save Event Log to file.
## LOADEVT filename.txt
  Load Event Log.
## PLAYEVT
  Playback Event Log.
## STOPEVT
  Stop Playback Event Log.
## SS filename.png
## SS filename.png 0|1
  Save a screenshot.
  If 0 or 1 is specified after the file name,
  it will save a screenshot of the specified layer.
## SVL filename.png 0|1
  Save a VRAM layer. 0|1 
  It will save entire layer, not just visible part on the monitor.
  In single-layer mode, you don't have to specify 0|1.
## QSS
  Quick Screen Shot.  File name is automatically given.
  File is saved in the quick-screenshot directory.
  Optionally, can specify page 0 or 1 as a parameter.
## QSSDIR dir
  Specify quick-screenshot directory.
## QSAVE
## QLOAD
  Save/Load machine state to/from the pre-specified file name.
  File name needs to be specified by -QUICKSAVESTATE option.
## SAVESTATE fileName
  Save machine state
## LOADSTATE fileName
  Load machine state
## SAVESTATEAT CS:EIP filename
  Save machine state at specific CS:EIP to the specified file.
  File will be overwritten if CS:EIP passes the same location multiple times.
      SAVESTATEAT 0:0 ""
  to cancel schedule.
## DOSSEG 01234
  Set Real-Mode MSDOS segment in hexa-decimal.
  Default value is 1679h (Towns OS V2.1L20 IO.SYS).
  The value is used for DM DOS MCB and DM DOS SYSVARS
  Most likely, MSDOS segment is:
    1064h in TownsOS V1.1 L20
    0FC0h in TownsOS V1.1 L30
    1679h in TownsOS V2.1 L20
## SAVEKEYMAP filename.txt
## LOADKEYMAP filename.txt
  Save/Load key-mapping in a text file.
## STARTFMPCMREC
## ENDFMPCMREC
## SAVEFMPCMREC filename.wav
  Start/End/Save FM and PCM audio recording.
## HOST2VM hostFileName vmFileName
  Schedule Host to VM file transfer.
  File will be transferred when FTCLIENT.EXP is executed.

## VM2HOST vmFileName hostFileName
  Schedule VM to Host file transfer.
  File will be transferred when FTCLIENT.EXP is executed.

## FMVOL volume
  Set FM (YM2612) volume.  0 to 8192.  Default value is 4096.
## FMCH 0/1 0/1 0/1 0/1 0/1 0/1
  Enable/Disable YM2612 channels.
## PCMVOL volume
  Set PCM (RF5C68) volume.  0 to 8192.  Default value is 4096.
## PCMCH 0/1 0/1 0/1 0/1 0/1 0/1 0/1 0/1
  Enable/Disable PCM channels.
## LOADWAV filename
## SENDWAV filename
  Send wave to PCM sampling register.
## SAVEWAVRAM filename
  Save binary dump of the wave RAM.
## AUTOSHOT port button interval
  Configure auto shot.  Interval=0 disables the auto shot.
  Interval is in milliseconds.
  Specify button=0 for A button.

## CD/CHDIR directory
## LS/DIR
## PWD
  Directory commands.

# Features that can be enabled|disabled
## CMDLOG
  Command log.  Saved to CMD.LOG.
## AUTODISASM
  Disassemble while running.
## AUTODISASMR
  Disassemble while running with register dump.
Registers are EAX EBX ECX EDX ESI EDI EBP ESP EFLAGS DS ES FS GS SS
## IOMON iopotMin ioportMax
  IO Monitor.
  ioportMin and ioportMax are optional.
  Can specify multiple range by enabling IOMON multiple times.
## SCSIMON
   SCSI command monitor.
## EVENTLOG
  Event Log.
## DEBUGGER
## DEBUG
  Debugger.
## AUTOVXD
  Auto-Annotate Windows 3.1 VxD Call.
## MOUSEINTEG
  Mouse Integration.
## YM2612LOG
  YM2612 register-write log. (Previous log is cleared)
## FDCMON
  FDC monitor.
## CDCMON
  CDC monitor.
## VXDMON
  Windows 3.1 VxD Monitor.

# Information that can be printed
## CALLSTACK|CST
  Call Stack
## SYM
  Symbol table
## HIST
  Log of CS:EIP.  Can specify number of steps.  Same as HIST command.
## GDT
  Protected-Mode Global Descriptor Table
## LDT
  Protected-Mode Local Descriptor Table
## IDT
  Protected-Mode Interrupt Descriptor Table
## TSS
  Task State Segment
## TSSIOMAP
  I/O Map in Task State Segment
## RIDT
  Real-mode Interrupt Descriptor Tables
## SEGREG
  Segment-register details
## BREAKPOINT|BRK
  Break Points
## STATUS|STATE|STA|S
  Current status.  Same as STA command.
## PIC
  Pilot-In-Command. No!  Programmable Interrupt Controller.
## DMA|DMAC
  DMA Controller.
## FDC
  Floppy Disk Controller.
## SCSI
  SCSI Controller.
## CRTC
  CRTC.
## HRCRTC
  High-Res CRTC.
## PALETTE
  PALETTE.
## HRPALETTE
  High-Res PALETTE.
## TIMER
  Interval Timer (i8253)
## MEM
  Memory Settings
## CMOS addr
  CMOS RAM
## CDROM
  CD-ROM Status.
## SCHED
  Device call-back schedule.
## SPRITE
  Sprite status.
## SPRITEAT x y
  Status of the sprite at coordinate x y.
  x and y are in decimal, not in hexadecimal.
## SPRPAL paletteIndex
  Sprite Palette
## SPRPTN4 patternIndex
  Sprite Pattern as 4-bit Sprite.
## SPRPTN16 patternIndex
  Sprite Pattern as 16-bit Sprite.
## MOUSE
  Mouse status.
## YM2612LOG
  YM2612 register-write log.
## MEMFILTER
  Memory filter addresses.
## DOS SYSVAR
## DOS BUF
## DOS MCB
## DOS SFT
## DOS CDS
## DOS DPB
## DOS FNP
## DOS PSP
## DOS TMPDIRENT
  DOS info.  Need to set DOSSEG unless DOSSEG is 1679.
## WHEREIAM
  If map-X and map-Y expression is defined, print X and Y coordinate.
## INSTHIST
  Instruction histogram.  Only available when the debugger is enabled.
## DR
  CPU debug registers.
## TEST
  CPU TEST registers.

# Event that can break
## ICW1
## ICW4
## DMACREQ
## FDCCMD
## CDCCMD
## CDCCMD cmdValueInHex
## CDCDEI
## CDCDATAREADY
## INT n
## INT n AH=hh
## INT n AX=hhhh
## FOPEN fileNameWildCard
  Break when fopen,fcreate with the given file name.
## RDCVRAM
## WRCVRAM
## RDFMRVRAM
## WRFMRVRAM
## IOR ioport
## IOW ioport
## VRAMR
## VRAMW
## VRAMRW
## LBUTTONUP
## LBUTTONDOWN
## RETKEY
## RETURNKEY
## SCSICMD
## SCSIDMA
## MEMREAD physAddr
## MEMWRITE addr
## MEMWRITE addr DATA=byteData
## MEMWRITE addr D=byteData
## BEEP
## PROTECTEDMODE
  Entering protected mode.
## REALMODE
  Entering real-address mode.
## VM86MODE
  Entering VM86 mode.
## VXDCALL
## VXDCALL VxDId
## VXDCALL VxDId SvdNum
  Windows 3.1 VxD service call.
## CST depth
  When the call stack depth exceeds the threshold.
